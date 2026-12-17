# Migrating from Go to Gossamer

Gossamer keeps Go's practical concurrency model: goroutines,
channels, `select`, and `defer` are first-class. The surface syntax is
closer to Rust, so the largest migration cost is mechanical syntax plus
more explicit types and errors.

## Quick Map

<div class="quick-map" markdown>

| Concept | Go | Gossamer | Notes |
| --- | --- | --- | --- |
| Functions | `func add(a, b int) int { return a + b }` | `fn add(a: i64, b: i64) -> i64 { a + b }` | The last expression is the value; `return` leaves early. |
| Variables | `x := 5`, then `x++` | `let mut x = 5`, then `x += 1` | `let x = 5` when it never changes. |
| Multiple results | `q, r := divmod(7, 2)` | `let q, r = divmod(7, 2)` | The function answers a tuple, `-> (i64, i64)`. |
| Counting loops | `for i := 0; i < n; i++` | `for i in 0..n` | `0..=n` includes `n`. |
| Ranging | `for i, x := range xs` | `for (i, x) in xs.iter().enumerate()` | `for x in xs` when the index is not needed. |
| Switch | `switch x { case 1, 2: ... default: ... }` | `match x { 1 | 2 => .., _ => .. }` | `match` is an expression, and must cover every case. |
| Structs | `type Point struct { X, Y int }` | `struct Point { x: i64, y: i64 }` | |
| Struct literals | `Point{X: 1, Y: 2}`, `Point{1, 2}` | `Point { x: 1, y: 2 }` | Every field by name. |
| Zero values | `Config{}` with zero fields | `Config {}` when every field declares a default | A field default: `port: i64 = 8080`. |
| Methods | `func (p Point) Norm() float64` | `fn norm(&self) -> f64` in the struct's body | `&mut self` for a pointer receiver that writes. |
| Pointers | `*Config` passed to write through | `&mut Config`, spelled at the call: `f(&mut cfg)` | There is no `nil` pointer. |
| Shared read-only value | `*Config` every handler reads | `Frozen<Config>`: `Frozen::new(cfg)` | Writing through one is a compile error. |
| Interfaces | `type Reader interface { Read([]byte) int }` | `trait Reader { fn read(&mut self, buf: &mut [u8]) -> i64 }` | Implemented by name: `impl Reader for File`. |
| Sum types | an interface plus a type switch | `enum Msg { Data(String), Quit }` and `match` | The compiler checks every variant is handled. |
| Errors | `if err != nil { return err }` | `let v = f()?` | `?` passes an `Err` to the caller. |
| Wrapping errors | `fmt.Errorf("saving: %w", err)` | `errors::wrap(err, "saving")` | `errors::is(err, needle)` is `errors.Is`. |
| Missing values | `v, ok := m["k"]` | `m.get("k")`, an `Option` | `if let Some(v) = m.get("k") { .. }`. |
| Goroutines | `go work()` | <code>spawn(&#124;&#124; work())</code> | Inside a `cohort { }` outside `main`; `go expr` is GP0061 with this rewrite. |
| Wait groups | `errgroup.Group`, `sync.WaitGroup` | `cohort { }` | Joins every goroutine; the first failure cancels the rest. |
| Channels | `ch := make(chan int)` | `let tx, rx = channel()` | A sender and a receiver handle. |
| Sending | `ch <- v` | `tx.send(v)` | |
| Receiving | `for v := range ch` | `while let Some(v) = rx.recv()` | `None` means the channel is closed. |
| Deferred calls | `defer f.Close()` | `defer f.close()` | Runs at every exit of its block, panics included. |
| Formatting | `fmt.Sprintf("%s is %d", name, age)` | `f"{name} is {age}"` | See Formatting below. |
| String building | `strings.Builder` | `let mut s = String::with_capacity(n)`, `s += part` | |
| Slices | `xs := []int{1, 2}`, `append(xs, 3)` | `let mut xs = #[1, 2]`, `xs.push(3)` | `xs.extend(ys)` is `append(xs, ys...)`. |
| Slice with capacity | `make([]int, 0, 16)` | `Vec::<i64>::with_capacity(16)` | A `[T]` parameter takes a `Vec`, an array, or a slice. |
| Subslices | `xs[1:3]` | `xs[1..3]` | A read is a copy; `&mut xs[1..3]` writes through. |
| Maps | `map[string]int{"k": 1}`, `make(map[string]int)` | `{"k": 1}`, `{}` | |
| Sets | `map[string]struct{}` | `#{"a", "b"}` | `BTreeSet` keeps its items in order. |
| Queues and stacks | a slice used as a queue or stack | `Queue::from([1, 2])`, `Stack::from([1, 2])` | `pop` takes from the front of a `Queue`, the top of a `Stack`. |
| Heaps | `container/heap` with a `Less` method | `MinHeap::from([..])`, `MaxHeap::from([..])` | `push`, `pop`, `peek`. |
| Generics | `func Max[T cmp.Ordered](a, b T) T` | `fn max<T: Ord>(a: T, b: T) -> T` | |
| Visibility | an uppercase name | `pub` | See Visibility below. |

</div>

Entry files may use top-level statements. Items are hoisted, and bare
statements become the body of an implicit `fn main()`.

## Syntax At A Glance

Go permits implicit statement termination but still uses commas in multiline
composite literals. Gossamer permits semicolons only between same-line
statements and uses a stricter layout rule:
commas separate items on one line, while newlines separate items in a
multiline delimited list. Legacy multiline commas parse, but `gos fmt` removes
them.

```go
type User struct {
    Name   string
    Active bool
}
user := User{Name: "Ada", Active: true}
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

Named structs require keyed braces. Parentheses construct tuple structs and
tuple enum variants. Collection and field access is explicit:

```go
first := users[0]
enabled := pair.Enabled
cached, ok := byName["Ada"]
```

<!-- fragment -->
```gos
let users = #[user, rename(user, "Grace")]
let first = users[0]              // slice/Vec index; traps if out of bounds
let initial = first.name[0]       // String index is a char; byte_at(i) is the byte
let pair = (first.name, first.active)
let enabled = pair.1
let mut by_name: Map<String, User> = {}
by_name.insert(first.name, first)
let cached = by_name.get("Ada")   // Map lookup returns Option<V>
let found = Lookup::Found {
    index: 0
    user: cached.unwrap()
}
```

## Formatting And Interpolated Strings

`fmt` verbs become placeholders. An `f"..."` string interpolates the
expression in each placeholder, and `format`, `println`, and `eprintln` fill
`{}` placeholders in order:

| Go | Gossamer |
| --- | --- |
| `fmt.Sprintf("%s is %d", name, age)` | `f"{name} is {age}"` |
| `fmt.Printf("%d items\n", len(xs))` | `println(f"{xs.len()} items")` |
| `%v` | `{}` |
| `%+v`, `%#v`, `%q` | `{:?}` |
| `%5.2f`, `%-8s`, `%08d` | `{:5.2}`, `{:<8}`, `{:08}` |
| `%x`, `%b`, `%o`, `%e` | `{:x}`, `{:b}`, `{:o}`, `{:e}` |
| `%+d` | `{:+}` |

A placeholder takes a spec after its first top-level `:`:
`f"{total / n:.2}"`. `{}` renders any value,
nested collections and structs included, so there is no `Stringer` to write;
`impl Display for T { fn fmt(&self) -> String }` overrides it.

## Errors

Go usually returns `(value, error)`. Gossamer uses `Result<T, E>`:

```go
data, err := os.ReadFile("config.toml")
if err != nil {
    return err
}
fmt.Println(len(data))
```

```gos
use std::{errors, fs}

fn run() -> Result<(), errors::Error> {
    let data = fs::read("config.toml")?
    println("{}", data.len())
    Ok(())
}
```

Use `Option<T>` for values that may be absent. There is no nil pointer.

## Interfaces And Traits

Go interfaces are structural. A type satisfies an interface when it has
the right methods. Gossamer traits are nominal, so the conformance is
explicit:

```gos
use std::errors

trait Writer {
    fn write(&mut self, data: [u8]) -> Result<i64, errors::Error>
}

struct Buffer { data: Vec<u8> }

impl Writer for Buffer {
    fn write(&mut self, data: [u8]) -> Result<i64, errors::Error> {
        for b in data {
            self.data.push(b)
        }
        Ok(data.len() as i64)
    }
}
```

Generic bounds use `T: Trait`. There are no runtime trait objects (`dyn` is
GP0061); use generics or a closed `enum` plus `match`. A type with
`impl Iterator for T` works in `for` and gains `map`, `filter`, `take`,
`collect`, and the other adapters, as a Go iterator function does not.

## Concurrency

Channels are created with `channel::<T>()`. `channel()` and
`channel(0)` are unbuffered, `channel(n)` is bounded, and
`channel::unbounded()` is explicitly unbounded.

```gos
use std::sync::channel

let tx, rx = channel::<i64>()

spawn(|| {
    defer tx.close()
    for n in 0..3 {
        tx.send(n)
    }
})

while let Some(n) = rx.recv() {
    println("{n}")
}
```

In any function other than `main`, a `spawn` sits inside a `cohort { }`
(GT0086). The block is Go's `errgroup.Group` and `sync.WaitGroup` in one: it
joins every goroutine spawned in it on every exit, and its value is the first
failure, which cancels the rest.

```gos
use std::{errors, http}

fn fetch_both(a: String, b: String) -> Result<(), errors::Error> {
    cohort {
        let first = spawn(|| http::get(a, #[]))
        let second = spawn(|| http::get(b, #[]))
        let _ = first.join()
        let _ = second.join()
    }
}
```

`select` is Go-shaped, with Go's `v, ok := <-rx` spelled as the
`Option` the receive answers:

<!-- fragment -->
```gos
select {
    Some(v) = rx.recv() => println("got {v}")
    None = rx.recv() => println("closed")
    tx.send(42) => println("sent")
    default => println("would block")
}
```

## HTTP

Handlers implement `http::Handler` and return `Result<http::Response,
http::Error>` when they can fail:

```gos
use std::http

struct App { }

impl http::Handler for App {
    fn serve(&self, r: http::Request) -> Result<http::Response, http::Error> {
        if r.path == "/bytes" {
            return Ok(http::Response {
                status: 200
                body: [65, 0, 66]
                content_type: "application/octet-stream"
            })
        }
        Ok(http::Response::text(200, "hello\n"))
    }
}

fn main() {
    if let Err(e) = http::serve("127.0.0.1:8080", App { }) {
        eprintln("serve failed: {e}")
    }
}
```

`http::get(url, headers)` returns `Result<http::Response,
errors::Error>`. Pass `#[]` when there are no headers.

## SQL

`std::database::sql` is Go's `database/sql`: one interface, with drivers
registered at startup. No driver ships in the standard library. The
[pgsql](../ecosystem/pgsql/index.md) package registers PostgreSQL as
`postgres`, and [sqlx](../ecosystem/sqlx/index.md) adds typed queries and
migrations on top:

<!-- fragment -->
```gos
use {std::{database::sql, errors}, pgsql_gos as pgsql}

fn count_users() -> Result<i64, errors::Error> {
    pgsql::driver::register()
    let mut db = sql::open("postgres", "host=/var/run/postgresql dbname=app")?
    let mut rows = db.query("SELECT id FROM users", [])?
    defer rows.close()
    let mut count = 0
    while let Some(_row) = rows.next_row()? {
        count += 1
    }
    Ok(count)
}
```

`sql::pool_open` is the shared `*sql.DB` many goroutines query through, and
`sql::register_native` registers a driver written in Gossamer.

## Collections And Pipelines

Gossamer keeps ordinary loops for side effects and early returns.
Transformations chain on the collection: `map` and `filter` on a `Vec`
answer a `Vec`, and `iter()` makes the chain lazy.

```gos
let xs = #[1, 2, 3, 4, 5]
let total = xs.iter().filter(|n| n % 2 == 0).map(|n| n * n).sum()
let words = #["3", "x"]
let parsed: Option<Vec<i64>> = words.iter().map(|w| w.to_i64()).collect()
```

Collecting into `Option<Vec<T>>` or `Result<Vec<T>, E>` stops at the first
`None` or `Err`, which replaces Go's loop with an early `return err`. A
sequence transformation that would be a loop with an accumulator in Go is a
method chain:

```gos
let total = #[1, 2, 3, 4, 5].filter(|n| n % 2 == 0).sum_by(|n| n * n)
```

## Integer Overflow And Wrapping Arithmetic

Go integers wrap silently on overflow. Gossamer's plain `+`, `-`, and `*`
do not: they panic on overflow on every tier and in every profile, release
builds included. Code that relies on Go's wrapping - hashes, checksums,
pseudo-random generators, `counter++` on a `uint8` - ports to the wrapping
operators, which wrap at the declared width everywhere. There is no switch
that makes every plain operator wrap: wrapping is written where it is
intended.

| Go | Gossamer |
| --- | --- |
| `a + b`, `a - b`, `a * b` (wrapping) | `a +% b`, `a -% b`, `a *% b` |
| `h *= 16777619` | `h *%= 16_777_619` (also `+%=`, `-%=`) |
| `counter++` on a `uint8` at 255 | `counter +%= 1` |
| `uint32(b)` | `b as u32` |

```go
func fnv1a(data []byte) uint32 {
    hash := uint32(2166136261)
    for _, b := range data {
        hash ^= uint32(b)
        hash *= 16777619
    }
    return hash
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

Keep plain operators where overflow would be a bug: the panic reports it
where Go would hand back a wrapped value. `^`, `<<`, `>>`, `&`, and `|` need
no special spelling.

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

A `pub` type may keep private methods and private fields, so a struct with any
private field can only be built by the module that declares it. Importing does
not widen anything: a `use` is a spelling convenience, and visibility is
decided by where the name is used.

Coming from Go, the biggest change is that visibility is
declared, not inferred from capitalization. `Amount` and `amount` are equally
public or private depending on the `pub` you write. Go's package-level
visibility maps to `pub(package)`; Go has no equivalent of `pub`, because a
Go package's exported surface is exported to everyone.

## Common Ports

| Go | Gossamer |
| --- | --- |
| `os.ReadFile(path)` | `fs::read(path)` |
| `os.ReadFile` as text | `fs::read_to_string(path)` |
| `os.WriteFile(path, data, 0644)` | `fs::write(path, data)`, with `data` a `Vec<u8>` |
| `os.Getenv("NAME")` | `env::var("NAME")` |
| `os.Args` | `env::args()` |
| `exec.Command(name, args...).Run()` | `process::run(name, args)` |
| `strings.TrimSpace(s)` | `s.trim()` |
| `strconv.Atoi(s)` | `s.to_i64()`, an `Option<i64>` |
| `time.Sleep(500 * time.Millisecond)` | `time::sleep(500)`, or `time::sleep(Duration::from_millis(500))` |
| `sync.WaitGroup` | `sync::WaitGroup` |
| `json.Marshal(v)` / `json.Unmarshal` | `json::encode(v)?` / `json::decode::<T>(text)?` |
| struct tag `json:"years"` / `json:"-"` | field attribute `#[rename("years")]` / `#[skip]` |
| `regexp.MustCompile("literal")` | `regex::compile("literal")`, checked while compiling |
| `regexp.Compile(pattern)` | `regex::new(pattern)?` |
| `crc32.ChecksumIEEE(b)` | `hash::crc32::checksum(b)`, a `u32` |
| `time.Time` | `time::Time`, which keeps its UTC offset |
| `errgroup.Group` | `cohort { }` |
| `net/http` server | `std::http` |
| WebSocket handler | `std::http::websocket` |
| SSE handler | `std::http::sse` |
