# Migrating from TypeScript to Gossamer

TypeScript and Gossamer share type inference, generics, arrow-style closures,
discriminated unions, template strings, and array methods like `map` and
`filter`. Gossamer's types are checked when the program is compiled and hold
when it runs: there is no `any`, no `as` cast that skips a check, and no
`undefined`. Types are nominal, so a value has the type it was built as, not
any type its shape happens to match. Failures are `Result<T, E>` values, and
concurrency is goroutines and channels on every core, not one event loop.

## Quick Map

<div class="quick-map" markdown>

| Concept | TypeScript | Gossamer |
| --- | --- | --- |
| Constant binding | `const x = 5;` | `let x = 5` |
| Mutable binding | `let x = 5;` | `let mut x = 5` |
| Functions | `function f(x: number): number { return x + 1; }` | `fn f(x: i64) -> i64 { x + 1 }` |
| Arrow functions | `(x) => x + 1` | <code>&#124;x&#124; x + 1</code> |
| Loops | `for (let i = 0; i < n; i++)`, `for (const x of xs)` | `for i in 0..n`, `for x in xs` |
| Arrays | `const xs = [1, 2]; xs.push(3);` | `let mut xs = #[1, 2]`, `xs.push(3)`; `[1, 2]` is a fixed-size array |
| Maps and sets | `new Map([["a", 1]])`, `new Set([1])` | `{"a": 1}`, `#{1}` |
| Equality | `a === b` compares objects by reference | `a == b` compares values, for strings, collections and structs alike |
| Destructuring | `const [q, r] = divmod(7, 2);` | `let q, r = divmod(7, 2)` |
| Default and named arguments | `function greet(name: string, greeting = "hello")`, an options object | `fn greet(name: String, greeting: String = "hello")`, `greet("Ada", greeting: "hi")` |
| Object types | `interface User { name: string; age: number }` | `struct User { name: String, age: i64 }` |
| Object literals | `{ name: "Ada", age: 36 }` | `User { name: "Ada", age: 36 }` |
| Spread update | `{ ...u, age: 37 }` | `User { age: 37, ..u }` |
| Shared read-only value | `Readonly<Config>` every module imports | `Frozen<Config>`: `Frozen::new(config)`. Copies cost one count. |
| Discriminated unions | `type Shape = { kind: "circle"; r: number } | ...` | `enum Shape { Circle(f64), Rect { w: f64, h: f64 } }` |
| Narrowing | `switch (s.kind) { case "circle": ... }` | `match s { Shape::Circle(r) => ... }` |
| Methods shared by types | an `interface` with methods | `trait Area { fn area(&self) -> f64 }` |
| Optional values | `T | undefined`, `x?: T` | `Option<T>` |
| Optional chaining | `user?.address?.city` | `?` on an `Option`, or `map` |
| Nullish coalescing | `name ?? "anonymous"` | `name.unwrap_or("anonymous")` |
| Errors | `throw`, `try` / `catch` | `Result<T, E>` with `?` or `match` |
| Promises | `await fetch(url)` | `http::get(url, #[])` - a call that blocks its goroutine only |
| Concurrent awaits | `await Promise.all([a(), b()])` | `cohort { }` with a `spawn` for each |
| Template literals | `` `${name} is ${age}` `` | `f"{name} is {age}"` |
| Numbers | `number` | `i64` or `f64`, and the other widths |
| Big integers | `bigint`, `10n` | `i128`, or `math::big::Int` past 128 bits |
| Modules | `import { add } from "./util"` | `use util::add` |
| Exports | `export function add` | `pub fn add` |
| Packages | `npm install`, `package.json` | `gos add`, `project.toml` |
| Build | `tsc`, a bundler | `gos build`, one native binary |
| Test | `vitest`, `jest` | `gos test` |

</div>

Entry files may use top-level statements, as a script does: bare statements
at file scope become the body of an implicit `fn main()`.

## Syntax At A Glance

Gossamer drops the semicolons and the parentheses around conditions. Types
follow names as in TypeScript, but a function's parameters always carry
them, and functions and fields are `snake_case`. A block's last expression is
its value, so `return` is only for leaving early. Commas separate items on
one line; newlines separate them in a multiline list.

```typescript
interface User {
  name: string;
  active: boolean;
}

function describe(user: User): string {
  return user.active ? `${user.name} (active)` : user.name;
}

const user: User = { name: "Ada", active: true };
console.log(describe(user));
```

```gos
struct User {
    name: String
    active: bool
}

fn describe(user: User) -> String {
    if user.active { f"{user.name} (active)" } else { user.name }
}

let user = User { name: "Ada", active: true }
println(describe(user))
```

An object literal names its type, `User { .. }`, because there is no
structural matching: a `User` and an `Admin` with the same fields are
different types. A field may declare a default, `retries: i64 = 3`, which a
literal that leaves it out takes, as an optional property with a fallback
does.

## Values, Not References

Every TypeScript object and array variable is a reference, so two names can
see one object. In Gossamer, assignment and argument passing copy the value:

```typescript
const a = [1, 2];
const b = a;
b.push(3); // a is [1, 2, 3] too
```

<!-- output: #[1, 2]\n#[1, 2, 3] -->
```gos
let a = #[1, 2]
let mut b = a
b.push(3)
println(f"{a}")
println(f"{b}")
```

Passing a collection copies nothing a callee only reads, and a callee cannot
change what its caller holds. A function that must change its caller's value
takes `&mut T`, and the call site writes `&mut` too:

```gos
fn add_default(tags: &mut Vec<String>) {
    tags.push("new")
}

fn main() {
    let mut tags = #["typescript"]
    add_default(&mut tags)
    println(f"{tags}")
}
```

`let` without `mut` is deeper than `const`: a `const` array can still be
pushed to, while a Gossamer binding without `mut` cannot change at all.

## Template Literals To Interpolated Strings

`` `${expr}` `` becomes `f"{expr}"`. Any expression goes inside the braces,
and a format spec follows the first `:`, so `toFixed` and `padStart` are not
needed:

```typescript
const line = `${user.name} is ${user.age} (${ratio.toFixed(2)})`;
const id = String(n).padStart(5, "0");
```

<!-- fragment -->
```gos
let line = f"{user.name} is {user.age} ({ratio:.2})"
let id = f"{n:05}"
```

`{}` renders any value, including collections and structs, where TypeScript
prints `[object Object]` or needs `JSON.stringify`; `{:?}` quotes strings.
`f"""..."""` is the multiline form.

## Discriminated Unions To Enums

A union tagged by a `kind` field is an enum. Each variant carries its own
data, and `match` both narrows and checks that every variant is handled,
which TypeScript does with a `never` check:

```typescript
type Shape =
  | { kind: "circle"; r: number }
  | { kind: "rect"; w: number; h: number };

function area(s: Shape): number {
  switch (s.kind) {
    case "circle": return Math.PI * s.r * s.r;
    case "rect": return s.w * s.h;
  }
}
```

```gos
use std::math

enum Shape {
    Circle(f64)
    Rect { w: f64, h: f64 }
}

fn area(s: Shape) -> f64 {
    match s {
        Shape::Circle(r) => math::PI * r * r
        Shape::Rect { w, h } => w * h
    }
}

fn main() {
    println(f"{area(Shape::Circle(1.0)):.2}")
}
```

A union of string literals, `type Mode = "fast" | "safe"`, is a fieldless
enum, `enum Mode { Fast, Safe }`, and a TypeScript `enum` maps the same way.

## Interfaces With Methods To Traits

An interface that describes data becomes a `struct`. One that describes
behaviour becomes a `trait`, implemented by name rather than by shape:

```typescript
interface Greeter {
  name(): string;
  greet(): string;
}
```

```gos
trait Greeter {
    fn name(&self) -> String
    fn greet(&self) -> String { f"hello, {self.name()}" }
}

struct User {
    name: String
}

impl Greeter for User {
    fn name(&self) -> String { self.name }
}

fn main() {
    println(User { name: "Ada" }.greet())
}
```

A class's fields become a struct and its methods go in the struct's body: a
method that reads the value takes `&self`, one that changes it takes
`&mut self`, and a `static` method is an associated function called with
`::`. There is no inheritance; a trait carries shared behaviour and a field
carries shared data. Generic bounds read alike: `<T extends Comparable>` is
`<T: Ord>`.

## Undefined To Option

There is no `undefined` or `null`. A value that may be absent is an
`Option<T>`, and the compiler makes every reader handle `None`, where
TypeScript relies on `strictNullChecks`:

```typescript
const len = name?.length;
const display = name ?? "anonymous";
if (name !== undefined) console.log(`hello, ${name}`);
```

<!-- fragment -->
```gos
let len = name.map(|s| s.len())
let display = name.unwrap_or("anonymous")
if let Some(n) = name {
    println(f"hello, {n}")
}
```

An index or a key that may be missing says so in its type: `xs.get(i)` and
`m.get(k)` return an `Option`, while `xs[i]` stops the program when `i` is
out of bounds instead of returning `undefined`. `let Some(n) = name else {
return }` leaves early when the value is absent.

## Exceptions To Result

A function that throws becomes a function returning `Result<T, E>`, and `?`
passes a failure to the caller. The failure is part of the signature, so a
caller cannot forget it, as it can forget to `catch`:

```typescript
function readConfig(path: string): Config {
  const text = fs.readFileSync(path, "utf8");
  return parseConfig(text);
}
```

<!-- fragment -->
```gos
use std::{errors, fs}

fn read_config(path: String) -> Result<Config, errors::Error> {
    let text = fs::read_to_string(path)?
    parse_config(text)
}
```

A `try` / `catch` that recovers is a `match`:

<!-- fragment -->
```gos
let cfg = match read_config(path) {
    Ok(v) => v
    Err(e) => {
        eprintln(f"config error: {e}")
        default_config()
    }
}
let port = text.to_i64().unwrap_or(8080)
```

`parseInt` returning `NaN` becomes `to_i64()` returning `None`.

## JSON Without Casts

`JSON.parse(text) as User` trusts the text. `json::decode::<User>(text)`
checks it: a missing field or a wrong type is an `Err` naming the path, so a
value of type `User` always holds a `User`. Unknown keys are ignored, and a
field takes `#[rename("key")]` for a name that is not `snake_case`.

```gos
use std::{encoding::json, errors}

struct Weather {
    city: String
    #[rename("tempC")]
    temp_c: f64
}

fn main() -> Result<(), errors::Error> {
    let w = json::decode::<Weather>("{\"city\": \"Oslo\", \"tempC\": -3.5}")?
    println(f"{w.city}: {w.temp_c}")
    println(json::encode(w)?)
    Ok(())
}
```

## Array Methods

`map` and `filter` on a `Vec` return a `Vec`, as they do on an array, so
chains port directly. `iter()` makes a chain lazy and ends with a terminal
such as `sum`, `count`, `any`, or `collect`; `reduce` with a seed is `fold`:

```typescript
const names = users.filter((u) => u.active).map((u) => u.name);
const total = orders.reduce((sum, o) => sum + o.cents, 0);
users.sort((a, b) => b.score - a.score);
```

<!-- fragment -->
```gos
let names = users.filter(|u| u.active).map(|u| u.name)
let total = orders.iter().fold(0, |sum, o| sum + o.cents)
users.sort_by_key(|u| Reverse(u.score))
```

| TypeScript | Gossamer |
| --- | --- |
| `xs.length` | `xs.len()` |
| `xs.find(p)` | `xs.iter().find(p)`, an `Option` |
| `xs.some(p)` / `xs.every(p)` | `xs.iter().any(p)` / `xs.iter().all(p)` |
| `xs.flatMap(f)` | `xs.iter().flat_map(f).collect()` |
| `xs.includes(x)` | `xs.contains(x)` |
| `xs.slice(1, 3)` | `xs[1..3]` |
| `xs.join(", ")` | `xs.join(", ")` |
| `[...a, ...b]` | `a.iter().chain(b.iter()).collect()` |
| `new Map()`, `new Set()` | `{}`, `#{}` |

Sorting is stable, as `Array.prototype.sort` is.

## Promises To Goroutines

There is no `async` or `await`. A call that waits on the network or a file
blocks only its goroutine, and the scheduler runs the others meanwhile,
so no function needs a different color. `spawn` starts work and returns a
handle whose `join()` is the `await`. `cohort { }` is `Promise.all` with
structure: it joins every goroutine spawned inside it on every exit, and the
first failure cancels the rest. Outside `main`, a `spawn` sits inside one
(GT0086).

```typescript
async function gather(): Promise<void> {
  const [a, b] = await Promise.all([fetchName("one"), fetchName("two")]);
  console.log(`${a} ${b}`);
}
```

```gos
use std::errors

fn fetch_name(name: String) -> String { name.to_uppercase() }

fn gather() -> Result<(), errors::Error> {
    cohort {
        let a = spawn(|| fetch_name("one"))
        let b = spawn(|| fetch_name("two"))
        println(f"{a.join()?} {b.join()?}")
    }
}

fn main() {
    if let Err(e) = gather() { eprintln(f"{e}") }
}
```

`Promise.race` is `cohort(policy: Policy::Race)`, and an `AbortSignal` with a
timeout is `cohort(timeout: ms)`. Goroutines run in parallel on every core,
so CPU-heavy work needs no worker threads. A stream of values between tasks
is a channel; closing it ends the consumer's loop:

<!-- output: 3 -->
```gos
use std::sync::channel

fn main() {
    let tx, rx = channel()
    spawn(|| {
        for n in 1..3 { tx.send(n) }
        tx.close()
    })
    let mut total = 0
    while let Some(v) = rx.recv() { total += v }
    println(f"{total}")
}
```

Because goroutines truly run at once, state they change together lives in
one `sync::MutexCell<T>`; `update` runs its closure under the lock.

## Numbers

TypeScript has one `number`, a 64-bit float, so integers are exact only up
to 2^53 and `0.1 + 0.2` is not `0.3`. Gossamer separates integers from
floats: an integer literal is an `i64`, `1.5` is an `f64`, and `i32`, `u8`,
and the other widths exist for exact sizes. Integer `+`, `-`, and `*` panic
on overflow on every tier and profile, and `/` on integers rounds toward
zero, as `Math.trunc(a / b)` does.

| TypeScript | Gossamer |
| --- | --- |
| `Math.floor(a / b)` on integers | `a.div_euclid(b)` for a positive `b`; `a / b` rounds toward zero |
| `a % b` | `a % b`, the sign of `a`; `a.rem_euclid(b)` for `0..b` |
| `x | 0`, `Math.imul(a, b)` | `x as% i32`, `a *% b` on `i32` |
| `Number.MAX_SAFE_INTEGER` | `i64::MAX`, with no gap |
| `2 ** 10` | `2.pow(10)`; `**` is GP0061 |
| `10n ** 30n` | `math::big::Int`, or `i128` when it fits |
| `0.1 + 0.2 === 0.3` | `math::Decimal` for exact decimals |
| `Number(x)` on an integer | `x as f64` |

Mixing an integer and a float is a compile error, `1 + 2.5` included; write
`1.0 + 2.5`, or convert with `as`.

## Modules And Visibility

A file is a module, and `use` imports from it; there is no default export.
Items are private unless marked, where TypeScript exports nothing unless
marked, so the habits match.

| Annotation | Reachable from |
| --- | --- |
| none | the declaring module and its descendants |
| `pub(package)` | every module of the declaring package |
| `pub` | anything that depends on the package |

A **package** is one `project.toml`, as an npm package is one
`package.json`; a **module** is a file, or a directory under `src/`. Fields
are private unless marked `pub`, which replaces a `private` class field, and
a struct with any private field can only be built by the module that
declares it.

## Standard Library Map

| TypeScript / Node | Gossamer |
| --- | --- |
| `fs.readFileSync(p, "utf8")` | `fs::read_to_string(p)` |
| `fs.readFileSync(p)` | `fs::read(p)` |
| `fs.writeFileSync(p, s)` | `fs::write(p, s.as_bytes())` |
| `process.env.X` | `env::var("X")`, an `Option` |
| `process.argv` | `env::args()` |
| `process.exit(1)` | `process::exit(1)` |
| `console.log(x)` | `println(x)` |
| `console.error(x)` | `eprintln(x)` |
| `child_process.execFileSync(cmd, args)` | `process::run(cmd, args)` |
| `new RegExp(p)` | `regex::compile("literal")`, or `regex::new(pattern)?` for one built at run time |
| `s.trim()` | `s.trim()` |
| `s.toUpperCase()` | `s.to_uppercase()` |
| `s.split(",")` | `s.split(",")` |
| `parseInt(s)` | `s.to_i64()`, an `Option<i64>` |
| `JSON.stringify(v)` / `JSON.parse(t)` | `json::encode(v)?` / `json::decode::<T>(t)?` |
| `fetch(url)` | `http::get(url, #[])`, or `http::Client::new()` |
| Express `app.get(path, handler)` | `http::router::Router::new().get(path, handler)` |
| `setTimeout(f, ms)` | `spawn(|| { time::sleep(Duration::from_millis(ms)); f() })` |
| `setInterval(f, ms)` | `time::Ticker::new(d)`, `while let Some(n) = t.recv()` |
| `Date.now()` | `time::unix_ms()` |
| `performance.now()` | `time::Instant::now()` |
| `crypto.randomUUID()` | `uuid::v4()` |
| `createHash("sha256").update(b).digest("hex")` | `crypto::sha256::hex(b)` |
