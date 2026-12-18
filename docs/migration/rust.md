# Migrating from Rust to Gossamer

Gossamer deliberately feels Rust-shaped: `fn`, `struct`, `enum`,
`impl`, `trait`, `match`, modules, attributes, and `Result<T, E>` all
look familiar. The important differences are ownership, borrowing,
concurrency, and which Rust features are intentionally absent.

## Quick Map

<div class="quick-map" markdown>

| Concept | Rust | Gossamer |
| --- | --- | --- |
| Functions | `fn add(a: i64, b: i64) -> i64 { a + b }` | The same |
| Structs and literals | `Point { x: 1, y: 2 }` | The same, without the trailing `;` |
| Vectors | `vec![1, 2]` | `#[1, 2]`; `gos check --fix` rewrites `vec!` |
| Maps and sets | `HashMap::from([("a", 1)])`, `HashSet::from([1])` | `{"a": 1}`, `#{1}`; `BTreeMap` and `BTreeSet` keep their names |
| Strings | `&str`, `String`, `"a".to_string()` | `String` only; a literal already is one |
| Formatting | `format!("{name}: {}", x)` | `f"{name}: {x}"` |
| Printing | `println!("{x}")` | `println(x)` - no `!` on any call |
| Display | `impl fmt::Display for P` to print | Not needed: `{}` renders any value; `impl Display` only overrides |
| Tuple destructuring | `let (a, b) = pair;` | `let a, b = pair` |
| Read-only parameters | `fn total(xs: &[i64])`, `total(&v)` | `fn total(xs: [i64])`, `total(v)` - nothing is copied for a read |
| Mutable borrows | `fn grow(xs: &mut Vec<i64>)`, `grow(&mut v)` | The same |
| Clones | `let b = a.clone();` | `let b = a` - assignment copies |
| Shared mutable state | `Rc<RefCell<T>>` | A plain value; `sync::MutexCell<T>` between goroutines |
| Shared read-only state | `Arc<Config>` | `Frozen<Config>`: `Frozen::new(config)` |
| Closures | `move |x| x + n` | <code>&#124;x&#124; x + n</code> - captures need no `move` |
| Lifetimes | `fn first<'a>(xs: &'a [T]) -> &'a T` | None to write |
| Iteration | `for x in xs.iter() { *x }` | `for x in xs { x }` |
| Indexing | `xs[i as usize]` | `xs[i]` with any integer type |
| Trait objects | `Vec<Box<dyn Shape>>` | `Vec<Shape>` of an enum, or a generic `T: Shape`; `dyn` is GP0061 |
| Recursive types | `enum List { Cons(i64, Box<List>), Nil }` | `enum List { Cons(i64, List), Nil }` |
| Async | `async fn`, `.await` | Not supported (GP0061): a blocking call pauses only its goroutine |
| Scoped threads | `std::thread::scope(|s| ..)` | `cohort { }` with <code>spawn(&#124;&#124; ..)</code> |
| Wrapping arithmetic | `x.wrapping_add(y)` | `x +% y`; `gos check --fix` rewrites it |
| Checked arithmetic | `x.checked_add(y)`, `x.saturating_sub(y)` | The same |
| Truncating casts | `x as u8` | `x as% u8`; a plain `as` panics when the value does not fit |
| Fallible conversion | `u8::try_from(x)` | `x.try_into()`, the target from the use site |
| Derives | `#[derive(Clone, Hash, Serialize)]` | Automatic; derive only `Debug`, `Default`, `PartialEq`, `Eq`, `PartialOrd`, `Ord` |
| Modules | `mod util;`, `use crate::util::add;` | A file is a module: `use util::add` |
| Embedded files | `include_str!("page.html")` | `comptime { fs::read_to_string("page.html").unwrap() }` |
| Weak references | `Weak` captured by hand to break a cycle | <code>[weak o] &#124;&#124; ..</code> in the closure |
| Tooling | `cargo build`, `cargo test`, `cargo fmt`, `cargo add` | `gos build`, `gos test`, `gos fmt`, `gos add` |

</div>

Entry files may omit `fn main`. Bare statements at file scope become an
implicit `fn main()`.

## Syntax At A Glance

Rust and Gossamer use the same brackets but different separators. A
semicolon only separates two statements on one line; a trailing semicolon is
an error. A list on one line needs commas. A list spread over several lines
puts one item per line, without commas; commas there still parse, to ease
migration, but `gos fmt` removes them.

```rust
struct User {
    name: String,
    active: bool,
}
let user = User { name: "Ada".into(), active: true };
```

```gos
struct User {
    name: String
    active: bool
}

fn rename(
    user: User
    name: String
) -> User {
    User {
        name
        active: user.active
    }
}

enum Lookup {
    Found {
        index: i64
        user: User
    }
    Missing(String)
}

let user = User { name: "Ada", active: true } // one line needs commas
```

Named structs use braces with field names. Tuple structs and tuple enum
variants use parentheses, and enum variants with named fields use braces.
Collections, structs and tuples are read in different ways:

```rust
let first = &users[0];
let enabled = pair.1;
let cached = by_name.get("Ada"); // Option<&User>
```

<!-- fragment -->
```gos
let users = #[user, rename(user, "Grace")]
let first = users[0]              // Vec/array index; traps if out of bounds
let initial = first.name[0]       // String index is a char (a Unicode scalar)
let pair = (first.name, first.active)
let enabled = pair.1              // tuple field
let mut by_name: Map<String, User> = {}
by_name.insert(first.name, first)
let cached = by_name.get("Ada")   // Map lookup returns Option<V>
let found = Lookup::Found {
    index: 0
    user: cached.unwrap()
}
```

## Collection Literals

Use `#[a, b]` for `Vec<T>`, `[a, b]` or `[value; N]` for fixed arrays,
`{key: value}` and `{}` for `Map<K, V>`, and `#{a, b}` for `Set<T>`. Where the
expected type is `BTreeSet<T>`, the same literal builds an ordered set.
Queues, stacks, deques, and heaps are built through their type with `new()` or
`from(#[...])`. A Rust `vec![...]` is Gossamer's `#[a, b]`, and a Rust
`[a, b]` array keeps its spelling. Rust's `HashMap`, `HashSet`, `VecDeque`, and `BinaryHeap`
spellings are not accepted - each container has exactly one name.

```gos
let values = #[1, 2, 3]
let fixed = [1, 2, 3]
let map = { "ada": 36, "grace": 37 }
let empty: Map<String, i64> = {}
let set = #{ "parse", "lower" }
let ordered: BTreeSet<String> = #{ "lower", "parse" }
let queue = Queue::from([1, 2, 3])
let stack = Stack::from([1, 2, 3])
let deque = Deque::from([1, 2, 3])
let max_heap = MaxHeap::from([1, 2, 3])
let min_heap = MinHeap::from([1, 2, 3])
let pair = (1, "two")
```

## Formatting And Interpolated Strings

Rust's `format!` family has no `!` here: `format`, `println`, `print`,
`eprintln`, and `panic` are ordinary calls with the same `{}` and `{:spec}`
placeholders. An `f"..."` string can interpolate any expression, with an
optional format spec. Rust's inline captures work unchanged, and positional
arguments move into the string:

```rust
let line = format!("{name} is {age} years old");
println!("{:>8} {:.2} {:?}", user.name, ratio, tags);
```

<!-- fragment -->
```gos
let line = f"{name} is {age} years old"
println(f"{user.name:>8} {ratio:.2} {tags:?}")
```

A placeholder can contain any expression, such as `f"{xs.len()} items"`
or `f"{a + b:>8}"`. The format spec starts at the first `:` outside the
expression's brackets; the `::` in a path does not count. `{{` and `}}` write braces, `f"""..."""`
interpolates a multiline string, and `{:+}` / `{:e}` format a sign and an
exponent as in Rust.

## Values Instead Of Ownership

There is no move, no borrow checker, and no lifetime. Assignment and
argument passing copy a value, and the copy is free: nothing is duplicated
until one side changes it.

<!-- output: #[1, 2]\n#[1, 2, 3] -->
```gos
let a = #[1, 2]
let mut b = a
b.push(3)
println(f"{a}")
println(f"{b}")
```

`a` is still usable after `let b = a`, and changing `b` leaves `a` alone,
so code rarely needs `clone()`. Parameters are passed by value too, and a
function cannot change its caller's variables. Write `&[T]` and `&T`
parameters as plain `[T]` and `T`, and drop the `&` in `f(&x)` (GP0055;
`gos check --fix` removes it). The only reference is `&mut T`. It lets a
function change the caller's value, and the call site writes `&mut`, as in
Rust:

```gos
fn add_default(tags: &mut Vec<String>) {
    tags.push("new")
}

fn main() {
    let mut tags = #["rust"]
    add_default(&mut tags)
    println(f"{tags}")
}
```

When a call passes `&mut` to an element, as in `f(&mut grid[i], ..)`, no
other argument of that call may use `grid` (GT0153). Use `Frozen<T>` where
Rust uses `Arc<T>` for read-only data such as configuration: every copy
points at the same value. A struct with `impl Drop` behaves like a handle:
copies refer to the same value, and `drop` runs once, when the last copy is
gone.

## Traits

Traits are nominal and implemented explicitly:

```gos
trait Area {
    fn area(&self) -> f64
}

struct Circle { r: f64 }

impl Area for Circle {
    fn area(&self) -> f64 { 3.14159 * self.r * self.r }
}

fn total<T: Area>(xs: [T]) -> f64 {
    let mut out = 0.0
    for x in xs {
        out += x.area()
    }
    out
}
```

A trait-qualified call names the implementation explicitly, as in Rust:
`Area::area(circle)`. Operator traits take one impl per right-hand type,
so `impl Mul<f64> for Vec2` sits beside `impl Mul for Vec2`, each with an
optional `type Output`.

Rust puts every method in an `impl` block. A Gossamer type can also
declare methods inside its body, as Swift and C# do: put the main API there
and keep `impl` blocks for traits and extensions. Both forms compile to the
same program:

```gos
trait Area {
    fn area(&self) -> f64
}

struct Circle {
    r: f64

    fn unit() -> Circle { Circle { r: 1.0 } }
    fn grown(&self) -> Circle { Circle { r: self.r + 1.0 } }
}

impl Area for Circle {
    fn area(&self) -> f64 { 3.14159 * self.r * self.r }
}
```

`gos fix --rewriter impl-into-type-body` converts existing `impl` blocks, and
`--rewriter type-body-into-impl` converts them back. See
[where methods go](../language/impl.md#where-methods-go).

`unsafe` appears only around foreign code: `unsafe extern "C" { .. }`
declares C functions and `unsafe { }` calls them. See
[unsafe extern](../language/unsafe_extern.md).

## Derives And Value Operations

Gossamer has six derives: `Debug`, `Default`, `PartialEq`, `Eq`,
`PartialOrd` and `Ord`.

```gos
#[derive(Debug, PartialEq, Eq)]
struct User {
    name: String
    age: i64
}
```

Ordering works as in Rust: a struct or enum sorts, takes `<`, or keys a
`BTreeMap` only with `#[derive(PartialOrd, Ord)]` or an `impl Ord`
(GT0143, and `gos check --fix` adds the derive). Equality is automatic.

Do not port Rust derives mechanically. `Clone`, `Copy`, `Hash`,
`Serialize`, and `Deserialize` are automatic rather than derived, and
writing them reports GT0025. A field can declare a default
(`retries: i64 = 3`), used when a struct literal leaves the field out. A
struct whose fields all have defaults builds as `T {}` or `T::default()`
without a derive (adding `#[derive(Default)]` there triggers lint GL0061).
On any other struct, `#[derive(Default)]` needs a zero value for every field
without a declared default (GP0062). Typed serde is `json::encode(v)` and
`json::decode::<T>(text)` (the target can also come from a `let`), with
`yaml::` and `toml::` forms of both; `#[rename("key")]`, `#[skip]`,
`#[default]`, `#[default(value)]`, `#[rename_all("camelCase")]`, and an
enum's `#[tag("type")]` replace the `#[serde(..)]` attributes. As in
`serde_json`, struct fields are written in declaration order (`sort: true`
sorts them by key), enums are externally tagged by default, and a `char`
is a one-character string:

```rust
#[derive(Serialize, Deserialize)]
struct User {
    name: String,
    #[serde(rename = "years")]
    age: i64,
}
let text = serde_json::to_string(&user)?;
let back: User = serde_json::from_str(&text)?;
```

<!-- fragment -->
```gos
use std::encoding::json

struct User {
    name: String
    #[rename("years")]
    age: i64
}
let text = json::encode(user)?
let back: User = json::decode(text)?
```

Any value except a table, closure, or handle can be a `Map` key or a `Set`
element: integers, floats, strings, tuples, arrays, `Vec`s, structs, and
enums, compared by value. Unlike Rust, floats can be keys. They compare by
IEEE total order, so `-0.0` and `0.0` are different keys, and a NaN key can
be found again.

## Async Code

Rust:

```rust
let response = reqwest::get(url).await?;
```

Gossamer:

```gos
use std::{errors, http}

fn fetch(url: String) -> Result<String, errors::Error> {
    let response = http::get(url, #[])?
    Ok(response.body)
}
```

A blocking call pauses only the goroutine that makes it, so there is no
async runtime to choose and no split between async and ordinary functions.

Outside `main`, a `spawn` must sit inside a `cohort { }` block in the same
function (GT0086). Like `std::thread::scope`, the block waits for every
goroutine it started, however it exits, and returns the first failure as
its `Err`:

```gos
use std::{errors, http}

fn fetch_both(a: String, b: String) -> Result<(), errors::Error> {
    cohort {
        let first = spawn(|| http::get(a, #[]))
        let second = spawn(|| http::get(b, #[]))
        println(f"{first.join()??.status} {second.join()??.status}")
    }
}
```

`join()` returns a `Result` that says whether the goroutine finished, and
the second `?` unwraps the `Result` from `http::get`.

## Collections And Pipelines

Rust iterator chains port as written, without the `*` dereferences:
`iter()` returns a lazy iterator, adapters stay lazy, and a terminal such
as `collect()` or `sum()` ends the chain. A type with `impl Iterator for T` gains the same adapters and
terminals, and `collect()` into `Result<Vec<T>, E>` or `Option<Vec<T>>`
stops at the first failure, as in Rust.

```rust
let total: i64 = xs.iter()
    .filter(|n| **n % 2 == 0)
    .map(|n| n * n)
    .sum();
let parsed: Result<Vec<i64>, _> = words.iter().map(|w| w.parse()).collect();
```

<!-- fragment -->
```gos
let total = xs.iter().filter(|n| n % 2 == 0).map(|n| n * n).sum()
let parsed: Option<Vec<i64>> = words.iter().map(|w| w.to_i64()).collect()
```

Transforming a sequence is a method chain, as in Rust. The pipe operator
`|>` chains free functions, which have no receiver to call methods on. A
function name receives the value as its only argument; a closure says which
argument the value goes in.

<!-- fragment -->
```gos
let total = xs.filter(|n| n % 2 == 0).sum_by(|n| n * n)
```

Mutating collection helpers such as `push`, `sort`, `insert`, and
`remove` stay as methods.

## Integer Overflow And Wrapping Arithmetic

Plain `+`, `-`, and `*` panic on overflow at the declared width on every
tier and in every profile - including `gos build --release`, where Rust's
default wraps. There is no counterpart to `overflow-checks = false`: where
wrapping is the intent - hashes, checksums, pseudo-random generators - say
so with an operator. The `wrapping_*` methods do not exist: a call reports
GT0087, and `gos check --fix` rewrites it to the operator.

| Rust | Gossamer |
| --- | --- |
| `a.wrapping_add(b)` | `a +% b` |
| `a.wrapping_sub(b)` | `a -% b` |
| `a.wrapping_mul(b)` | `a *% b` |
| `a = a.wrapping_mul(b)` | `a *%= b` (also `+%=`, `-%=`) |
| `Wrapping<u32>` | a plain `u32` combined with `+%`, `-%`, `*%` |
| `checked_*`, `overflowing_*`, `saturating_*` | Same names and results. |

```rust
fn fnv1a(data: &[u8]) -> u32 {
    let mut hash: u32 = 2166136261;
    for &b in data {
        hash ^= b as u32;
        hash = hash.wrapping_mul(16777619);
    }
    hash
}
```

```gos
fn fnv1a(data: String) -> u32 {
    let mut hash: u32 = 2_166_136_261
    for b in data.bytes() {
        hash ^= b as u32
        hash *%= 16_777_619
    }
    hash
}
```

The operators wrap at the operands' declared width on every tier and in
every profile, so `gos run` and a release binary produce the same hash.
They bind like the operators they wrap: `a *% b +% c` is `(a *% b) +% c`.
Unary `-`, `!`, and `<<` already wrap at the declared width without a
separate spelling. A signed `MIN / -1` panics, as it does in Rust;
`x.checked_div(y)` returns `None` instead.

## Visibility

Gossamer has three visibilities, and they are declared per item, per method,
and per struct field.

| Annotation | Reachable from |
| --- | --- |
| none | the declaring module and its descendants |
| `pub(package)` | every module of the declaring package |
| `pub` | anything that depends on the package |

A **package** is the unit of distribution: one `project.toml`, one project id.
A **module** is a directory under `src/`. A module nested inside another is a
**module descendant**, and visibility flows inward only: a descendant reaches
its ancestors' private items, never the reverse.

```gossamer
// src/money/mod.gos
pub struct Amount {
    pub currency: String
    cents: i64                     // private representation
}

impl Amount {
    pub fn new(currency: String, cents: i64) -> Amount {
        Amount { currency, cents }
    }
    pub fn cents(&self) -> i64 { self.cents }
    fn normalize(&self) -> i64 { self.cents }   // private helper
}

pub(package) fn round_trip(a: Amount) -> i64 { a.normalize() }
```

A `pub` type can have private methods and private fields, and a struct with
a private field can only be built by the module that declares it. A `use`
only shortens a name; it does not change who can see it.

Coming from Rust this is nearly the same model. `pub(package)` is
Gossamer's `pub(crate)`, and it is the only restricted form: `pub(crate)`,
`pub(super)`, and `pub(in path)` are rejected with a diagnostic naming
`pub(package)`.

## Standard Library Map

| Rust | Gossamer |
| --- | --- |
| `std::fs::read_to_string(path)` | `fs::read_to_string(path)` |
| `std::fs::read(path)` | `fs::read(path)` |
| `std::fs::write(path, data)` | `fs::write(path, data)` |
| `std::env::args()` | `env::args()` |
| `std::env::var(name).ok()` | `env::var(name)` |
| `std::process::Command::new(p).arg(a)` | `Command::new(p).arg(a)`, or `process::run(p, args)` |
| `std::process::exit(code)` | `process::exit(code)` |
| `Path::join` | `path::join(base, part)` |
| `Arc<T>` of read-only shared state (`State<Arc<AppState>>`) | `Frozen<T>`: `Frozen::new(state)`. Copies are cheap and read-only. |
| `Arc<Mutex<T>>` holding state | `sync::MutexCell<T>`; <code>update(&#124;mut v&#124; { ..; v })</code> changes it under the lock, and a panic inside leaves the old value instead of poisoning |
| `std::sync::Mutex` | `sync::Mutex`; `let guard = m.lock()` unlocks at the end of its block |
| `std::time::Duration::from_millis` | `time::Duration::from_millis` |
| `reqwest::blocking::get(url)` | `http::get(url, #[])` |
| `serde_json::to_string(&v)` / `from_str` | `json::encode(v)?` / `json::decode::<T>(text)?` |
| `Regex::new("literal")` | `regex::compile("literal")`, checked while compiling |
| `Regex::new(pattern)?` for a run-time pattern | `regex::new(pattern)?` |
| `crc32fast::hash(bytes)` | `hash::crc32::checksum(bytes)`, a `u32` |
| `std::io::Error` from `std::fs` | `io::Error` from every `fs` function |
