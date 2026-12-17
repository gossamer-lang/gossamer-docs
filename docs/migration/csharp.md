# Migrating from C# to Gossamer

C# and Gossamer share static types, generics, records, lambdas, pattern
matching, string interpolation, and collection pipelines. Gossamer has no
classes, no inheritance, no `null`, and no exceptions: data is a `struct` or
an `enum`, behaviour shared across types is a `trait`, a missing value is an
`Option<T>`, and a failure is a `Result<T, E>`. Concurrency is goroutines and
channels instead of `async` / `await` over `Task`.

## Quick Map

<div class="quick-map" markdown>

| Concept | C# | Gossamer |
| --- | --- | --- |
| Binding | `var x = 5;` never reassigned | `let x = 5` |
| Mutable binding | `var x = 5;` reassigned later | `let mut x = 5` |
| Number types | `int`, `long`, `double` | `i32`, `i64`, `f64`; a bare integer literal is `i64` |
| Functions | `int F(int x) => x + 1;` | `fn f(x: i64) -> i64 { x + 1 }` |
| Default and named arguments | `void Greet(string name, string greeting = "hello")`, `Greet("Ada", greeting: "hi")` | `fn greet(name: String, greeting: String = "hello")`, `greet("Ada", greeting: "hi")` |
| Loops | `for (int i = 0; i < n; i++)`, `foreach (var x in xs)` | `for i in 0..n`, `for x in xs` |
| Collection expressions | `List<int> xs = [1, 2];` | `#[1, 2]`, a `Vec`; `[1, 2]` is a fixed-size array |
| Dictionaries and sets | `new Dictionary<string, int> { ["a"] = 1 }`, `new HashSet<int> { 1 }` | `{"a": 1}`, `#{1}` |
| Tuples | `var (q, r) = DivRem(7, 2);` | `let q, r = div_rem(7, 2)` |
| Lambdas | `x => x + 1` | <code>&#124;x&#124; x + 1</code> |
| Conditional expression | `c ? a : b` | `if c { a } else { b }` |
| Switch expression | `x switch { 1 => "one", _ => "many" }` | `match x { 1 => "one", _ => "many" }` |
| Records | `record User(string Name, int Age);` | `struct User { name: String, age: i64 }` |
| Constructing a value | `new User("Ada", 36)` | `User { name: "Ada", age: 36 }` |
| Nondestructive mutation | `u with { Age = 37 }` | `User { age: 37, ..u }` |
| Shared read-only value | `static readonly Config Config` every class reads | `Frozen<Config>`: `Frozen::new(config)`, shared by count |
| Interfaces | `interface IArea { double Area(); }` | `trait Area { fn area(&self) -> f64 }` |
| Inheritance | `class Dog : Animal` | None: a trait for shared behaviour, a field for shared data |
| Closed hierarchies | `abstract record Shape;` with derived records | `enum Shape { ... }` |
| Nullable types | `string?`, `??`, `?.` | `Option<String>`, `unwrap_or`, `map` |
| Exceptions | `try` / `catch` | `Result<T, E>` with `?` or `match` |
| Disposal | `using var f = File.OpenRead(p);` | `defer f.close()`, or `impl Drop` |
| LINQ | `xs.Where(p).Select(f)` | `xs.filter(p).map(f)` |
| Tasks | `await Task.Run(() => Work())` | <code>spawn(&#124;&#124; work()).join()</code> |
| Waiting for tasks | `await Task.WhenAll(a, b)` | `cohort { ... }` |
| Cancellation | `CancellationToken` | A cancelled `cohort`; `runtime::cohort_cancelled()` |
| String interpolation | `$"{name} is {age}"` | `f"{name} is {age}"` |
| Format specifiers | `$"{ratio:F2}"`, `$"{n,8}"` | `f"{ratio:.2}"`, `f"{n:>8}"` |
| Checked arithmetic | `checked(a + b)` | `a + b` - every plain operator is checked |
| Unchecked arithmetic | `unchecked(a * b)` | `a *% b` |
| Build | `dotnet build` | `gos build` |
| Test | `dotnet test` | `gos test` |

</div>

Entry files may use top-level statements, as a C# `Program.cs` does: bare
statements at file scope become the body of an implicit `fn main()`.

## Syntax At A Glance

Gossamer drops the semicolons, the parentheses around conditions, and the
`new` keyword. Types follow names, names are `snake_case` for functions and
fields, and a block's last expression is its value. Commas separate items on
one line; newlines separate them in a multiline list.

```csharp
public record User(string Name, bool Active);

static string Describe(User user) =>
    user.Active ? $"{user.Name} (active)" : user.Name;

var user = new User("Ada", true);
Console.WriteLine(Describe(user));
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

Fields are read directly. There are no properties: a computed value is a
method, `user.display_name()`, and a field whose value must stay valid is
private, with a method that checks it on the way in.

## Values, Not References

A C# `class` is a reference type, so two names can see one object, while a
`struct` is copied. Every Gossamer type behaves like a C# `struct` from the
reader's side: assignment and argument passing give a value of its own, and
copying a large collection costs nothing until one side writes it.

```csharp
var a = new List<int> { 1, 2 };
var b = a;
b.Add(3);   // a is [1, 2, 3] too
```

<!-- output: #[1, 2]\n#[1, 2, 3] -->
```gos
let a = #[1, 2]
let mut b = a
b.push(3)
println(f"{a}")
println(f"{b}")
```

A `ref` parameter is `&mut T`, spelled at the call site as C# spells `ref`:

```gos
fn add_default(tags: &mut Vec<String>) {
    tags.push("new")
}

fn main() {
    let mut tags = #["csharp"]
    add_default(&mut tags)
    println(f"{tags}")
}
```

There is no `out`: a function with two results answers a tuple,
`let quotient, remainder = div_rem(7, 2)`.

## Interpolated Strings

`$"..."` becomes `f"..."`. Any expression goes inside the braces, and a
format spec follows the first `:`. The .NET specifiers map onto Rust-style
ones:

| C# | Gossamer |
| --- | --- |
| `$"{x:F2}"` | `f"{x:.2}"` |
| `$"{n:D5}"` | `f"{n:05}"` |
| `$"{n:X}"` | `f"{n:X}"` |
| `$"{n,8}"` / `$"{n,-8}"` | `f"{n:>8}"` / `f"{n:<8}"` |
| `$"{{"` | `f"{{"` |
| `$"""..."""` raw string | `f"""..."""` |

`{}` renders any value, collections and structs included, the way a record's
`ToString()` does; `{:?}` quotes strings.

## Records And Classes To Structs

A positional record is a struct, and `with` is struct update syntax:

```csharp
public record User(string Name, int Age);
var u = new User("Ada", 36);
var older = u with { Age = 37 };
```

<!-- output: Ada 37 -->
```gos
struct User {
    name: String
    age: i64
}

let u = User { name: "Ada", age: 36 }
let older = User { age: 37, ..u }
println(f"{older.name} {older.age}")
```

Records and Gossamer structs both compare by value. A class's methods go in
the struct's body; a method that reads the value takes `&self`, one that
changes it takes `&mut self`, and a `static` factory is an associated
function called with `::`:

```gos
struct Counter {
    count: i64

    fn starting_at(n: i64) -> Counter { Counter { count: n } }
    fn increment(&mut self) { self.count += 1 }
}

fn main() {
    let mut c = Counter::starting_at(5)
    c.increment()
    println(f"{c.count}")
}
```

A field may declare a default, `retries: i64 = 3`, which a literal that leaves
the field out takes, as a C# property initializer does.

## Interfaces To Traits

An interface becomes a `trait`, and default interface methods carry over.
Implementations are written beside the type rather than in its declaration:

```csharp
interface IGreeter {
    string Name { get; }
    string Greet() => $"hello, {Name}";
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

Generic constraints read the same way: `where T : IComparable<T>` is
`where T: Ord`. There is no inheritance and no `dyn` dispatch: where C# holds
a `List<Shape>` of derived classes, Gossamer holds a `Vec<Shape>` of one
enum. Operator overloading is a trait too: `impl Add for Money`.

## Pattern Matching

A C# `switch` expression over a closed set of records is an enum with
`match`, and the compiler proves every case is covered:

```csharp
abstract record Shape;
record Circle(double R) : Shape;
record Rect(double W, double H) : Shape;

static double Area(Shape s) => s switch {
    Circle c => Math.PI * c.R * c.R,
    Rect { W: var w, H: var h } => w * h,
    _ => throw new ArgumentException(),
};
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

No discard arm is needed, and adding a variant makes every `match` that
misses it a compile error. Relational and `or` patterns, guards, and list
patterns carry over: `0..=9 => ..`, `1 | 2 => ..`, `n if n > 0 => ..`,
`[first, ..rest] => ..`.

## Nullable Types To Option

There is no `null`. `T?` is `Option<T>`, and the compiler makes every reader
handle `None`:

```csharp
int? len = name?.Length;
string display = name ?? "anonymous";
if (name is string n) Console.WriteLine($"hello, {n}");
```

<!-- fragment -->
```gos
let len = name.map(|s| s.len())
let display = name.unwrap_or("anonymous")
if let Some(n) = name {
    println(f"hello, {n}")
}
```

`let Some(n) = name else { return }` leaves early when the value is absent,
and `?` on an `Option` inside a function answering `Option` is the `?.`
chain.

## Exceptions To Result

A method that throws becomes a function answering `Result<T, E>`, and `?`
passes a failure to the caller:

```csharp
static Config ReadConfig(string path) {
    var text = File.ReadAllText(path);
    return Config.Parse(text);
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

A `try` / `catch` that recovers is a `match`, and a `TryParse` pattern is an
`Option`:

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

`panic` is for broken invariants only. A `using` declaration becomes `defer`,
which runs at every exit of its block, or a struct with `impl Drop`, whose
`drop` runs when the last reference goes, as `Dispose` does.

## LINQ To Collection Methods

`map` and `filter` on a `Vec` answer a `Vec`, so a query that ends in
`ToList()` is a plain method chain. `iter()` makes the chain lazy, like an
`IEnumerable`, and ends with a terminal such as `sum`, `count`, `any`, or
`collect`:

```csharp
var names = users.Where(u => u.Active).Select(u => u.Name).ToList();
var total = orders.Sum(o => o.Cents);
var top = users.OrderByDescending(u => u.Score).Take(3).ToList();
```

<!-- fragment -->
```gos
let names = users.filter(|u| u.active).map(|u| u.name)
let total = orders.iter().map(|o| o.cents).sum()
let mut ranked = users
ranked.sort_by_key(|u| Reverse(u.score))
let top = ranked.iter().take(3).collect()
```

| LINQ | Gossamer |
| --- | --- |
| `Select` / `Where` | `map` / `filter` |
| `SelectMany` | `flat_map` |
| `First(p)` / `FirstOrDefault(p)` | `find(p)`, an `Option` |
| `Any` / `All` / `Count` | `any` / `all` / `count` |
| `Aggregate(seed, f)` | `fold(seed, f)` |
| `Zip` / `Skip` / `Take` | `zip` / `skip` / `take` |
| `OrderBy(k)` | `sort_by_key(k)`, stable like `OrderBy` |
| `ToDictionary(k, v)` | a loop filling a `{}` map |
| `AsParallel().Select(f)` | `par_map(f)` |

## Async To Goroutines

Gossamer has no `async` or `await`, so there are no colored functions: any
function can block on I/O, and the scheduler runs other goroutines meanwhile.
`spawn` starts work and answers a handle whose `join()` is the `await`.
`cohort { }` is `Task.WhenAll` with structure: it joins every goroutine spawned
inside it on every exit, and the first failure cancels the rest. Outside
`main`, a `spawn` sits inside one (GT0086).

```csharp
async Task Gather() {
    var a = Task.Run(() => Fetch("one"));
    var b = Task.Run(() => Fetch("two"));
    await Task.WhenAll(a, b);
    Console.WriteLine($"{a.Result} {b.Result}");
}
```

```gos
use std::errors

fn fetch(name: String) -> String { name.to_uppercase() }

fn gather() -> Result<(), errors::Error> {
    cohort {
        let a = spawn(|| fetch("one"))
        let b = spawn(|| fetch("two"))
        println(f"{a.join()?} {b.join()?}")
    }
}

fn main() {
    if let Err(e) = gather() { eprintln(f"{e}") }
}
```

A `CancellationToken` is the cohort itself: when one goroutine fails, or a
`cohort(timeout: ms)` header runs out, the rest are cancelled, a pending
`recv` answers `None`, and `sleep` returns early. Long computation polls
`runtime::cohort_cancelled()`. A `Channel<T>` from
`System.Threading.Channels` is a channel:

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

State goroutines change together lives in one `sync::MutexCell<T>`, which
replaces a `lock` statement around shared fields; `update` runs its closure
under the lock. `Interlocked.Increment` is `sync::AtomicI64`'s `fetch_add`,
and `ConcurrentDictionary` is `sync::Map`.

## Integer Overflow And Wrapping Arithmetic

C# arithmetic is `unchecked` by default and wraps silently; a `checked`
context throws `OverflowException` instead. Gossamer's plain `+`, `-`, and
`*` are always checked, on every tier and in every profile, release builds
included: an overflow panics. Code that relies on wrapping (hashes,
`GetHashCode` combinations, pseudo-random generators) ports to the wrapping
operators, which wrap at the declared width everywhere.

| C# | Gossamer |
| --- | --- |
| `a + b` (unchecked) | `a +% b` |
| `checked(a + b)` | `a + b` (panics on overflow) |
| `checked` inside `try` | `a.checked_add(b)`, an `Option` |
| `(byte)x` | `x as% u8`; a plain `as` panics when the value does not fit |
| `int`, `long`, `byte`, `ulong` | `i32`, `i64`, `u8`, `u64` |
| `decimal` | `math::Decimal` |

```gos
fn combine(h: i32, x: i32) -> i32 {
    h *% 31 +% x
}

fn main() {
    println(f"{combine(i32::MAX, 1)}")
}
```

Compound forms `+%=`, `-%=`, and `*%=` exist as well.

## Visibility

Gossamer has three visibilities, declared per item, per method, and per
struct field.

| Annotation | Reachable from |
| --- | --- |
| none | the declaring module and its descendants |
| `pub(package)` | every module of the declaring package |
| `pub` | anything that depends on the package |

A **package** is one `project.toml`, the unit an assembly is in .NET; a
**module** is a directory under `src/`. `pub` is `public`, `pub(package)` is
`internal`, and no annotation is closest to `private`, widened to the module
and the modules nested inside it. There is no `protected`, because there is
no inheritance. A struct with any private field can only be built by the
module that declares it, which replaces a private constructor.

## Standard Library Map

| .NET | Gossamer |
| --- | --- |
| `File.ReadAllText(path)` | `fs::read_to_string(path)` |
| `File.ReadAllBytes(path)` | `fs::read(path)` |
| `File.WriteAllText(path, s)` | `fs::write(path, s.as_bytes())` |
| `Environment.GetEnvironmentVariable("X")` | `env::var("X")` |
| `Environment.Exit(1)` | `process::exit(1)` |
| `Console.WriteLine(x)` | `println(x)` |
| `Process.Start(cmd, args)` | `process::run(cmd, args)`, or `Command::new(cmd)` |
| `new Regex(p)` | `regex::compile("literal")`, or `regex::new(pattern)?` for one built at run time |
| `s.Trim()` | `s.trim()` |
| `s.ToUpper()` | `s.to_uppercase()` |
| `int.TryParse(s, out var n)` | `s.to_i64()`, an `Option<i64>` |
| `new List<T>()`, `[a, b]` | `#[]`, `#[a, b]`, a `Vec`; `let mut` to change it |
| `new int[n]` | `#[0; n]`, a `Vec` of `n` zeros |
| `new Dictionary<K, V>()` | `{}`, `{key: value}`, a `Map` |
| `SortedDictionary` | `BTreeMap::new()` |
| `HashSet<T>` | `#{...}`, a `Set`, or `BTreeSet` for sorted order |
| `Queue<T>` / `Stack<T>` | `Queue::from([..])` / `Stack::from([..])` |
| `PriorityQueue<T, P>` | `MinHeap::from([...])`, or `MaxHeap::from([...])` |
| `BigInteger` | `math::big::Int` |
| `HttpClient.GetStringAsync(url)` | `http::get(url, #[])`, or `http::Client::new()` |
| ASP.NET minimal API `app.MapGet` | `http::router::Router::new().get(path, handler)` |
| `JsonSerializer.Serialize(v)` / `Deserialize<T>` | `json::encode(v)?` / `json::decode::<T>(text)?` |
| `[JsonPropertyName("key")]` / `[JsonIgnore]` | `#[rename("key")]` / `#[skip]` |
| `DateTimeOffset.UtcNow`, `TimeSpan.FromMilliseconds(n)` | `time::Time::now()`, `Duration::from_millis(n)` |
| `Stopwatch.StartNew()` | `time::Instant::now()` |
| `Interlocked`, `long` counters | `sync::AtomicI64` |
| `lock (o) { ... }` | `sync::MutexCell<T>`; <code>update(&#124;mut v&#124; { ..; v })</code> |
| `SemaphoreSlim(n)` | `sync::Semaphore::new(n)` |
| xUnit `[Fact]` | `#[test]` in a `#[cfg(test)] mod tests` |
