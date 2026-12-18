# Migrating from C++ to Gossamer

C++ and Gossamer share value types, deterministic destruction, generics
resolved at compile time, operator overloading, and a native binary at the
end of the build. Gossamer frees memory by reference counting, so there are
no `new` / `delete`, no smart pointers to choose between, no move semantics,
and no dangling references. There is no undefined behaviour to avoid: an
overflow, an out-of-bounds index, or a cast that does not fit stops the
program with a message instead. Failures are `Result<T, E>` values, not
exceptions.

## Quick Map

<div class="quick-map" markdown>

| Concept | C++ | Gossamer |
| --- | --- | --- |
| Constant binding | `const auto x = 5;` | `let x = 5` |
| Mutable binding | `auto x = 5;` | `let mut x = 5` |
| Functions | `int f(int x) { return x + 1; }` | `fn f(x: i64) -> i64 { x + 1 }` |
| Default arguments | `void greet(std::string name, std::string greeting = "hello")` | `fn greet(name: String, greeting: String = "hello")`, also named: `greet("Ada", greeting: "hi")` |
| Loops | `for (int i = 0; i < n; ++i)`, `for (const auto& x : xs)` | `for i in 0..n`, `for x in xs` |
| Collections | `std::vector<int>{1, 2}`, `std::unordered_map<std::string, int>{{"a", 1}}` | `#[1, 2]`, `{"a": 1}` |
| Equality | `bool operator==(const P&) const = default;` | Automatic: structs compare by value |
| Lambdas | `[&](int x) { return x + n; }` | <code>&#124;x&#124; x + n</code> - captures need no list |
| Structs | `struct Point { double x, y; };` | `struct Point { x: f64, y: f64 }` |
| Construction | `Point{1.0, 2.0}` | `Point { x: 1.0, y: 2.0 }` |
| Constructors | `Point(double x, double y)` | An associated function, `Point::new(x, y)` |
| Destructors | `~File()`, RAII | `impl Drop`, or `defer` for one scope |
| Heap ownership | `std::unique_ptr<T>`, `std::shared_ptr<T>` | A plain `T`; counting is automatic |
| Weak references | `std::weak_ptr<T>` | `x.downgrade()`, or `[weak o]` in a closure |
| Read-only parameters | `const T&` | `T` - nothing is copied for a read |
| Out parameters | `T&` | `&mut T`, written at the call too: `f(&mut x)` |
| Shared read-only value | `std::shared_ptr<const Config>` | `Frozen<Config>`: `Frozen::new(config)` |
| Templates | `template <typename T>` | `fn f<T>(x: T)` |
| Concepts | `template <std::totally_ordered T>` | `<T: Ord>` |
| Virtual dispatch | `virtual double area() = 0;` | `trait Area { fn area(&self) -> f64 }`, and an `enum` for mixed collections |
| Tagged unions | `std::variant` + `std::visit` | `enum` + `match` |
| Optional values | `std::optional<T>` | `Option<T>` |
| Errors | `throw`, `std::expected<T, E>` | `Result<T, E>` with `?` |
| Formatting | `std::format("{} is {}", name, age)` | `f"{name} is {age}"` |
| Threads | `std::jthread`, `std::async` | <code>spawn(&#124;&#124; work())</code> inside a `cohort { }` |
| Locks | `std::mutex` around shared fields | `sync::MutexCell<T>` |
| Compile-time code | `constexpr`, `consteval` | `const`, `comptime { }`, `comptime fn` |
| Headers and namespaces | `#include`, `namespace` | A file is a module: `use geometry::Point` |
| Build | CMake, `make` | `gos build`, `project.toml` |

</div>

Entry files may omit `fn main`. Bare statements at file scope become an
implicit `fn main()`.

## Syntax At A Glance

Gossamer drops the semicolons, the parentheses around conditions, and the
header and source split. Types follow names, and a block's last expression
is its value, so `return` is only for leaving early. Commas separate items on
one line; newlines separate them in a multiline list.

```cpp
struct User {
    std::string name;
    bool active;
};

std::string describe(const User& user) {
    return user.active ? user.name + " (active)" : user.name;
}

int main() {
    User user{"Ada", true};
    std::cout << describe(user) << '\n';
}
```

```gos
struct User {
    name: String
    active: bool
}

fn describe(user: User) -> String {
    if user.active { f"{user.name} (active)" } else { user.name }
}

fn main() {
    let user = User { name: "Ada", active: true }
    println(describe(user))
}
```

Construction names every field. A field may declare a default,
`retries: i64 = 3`, which a literal that leaves it out takes, as a default
member initializer does.

## Values, Copies, And References

Gossamer values behave like C++ values with copy-on-write storage:
assignment copies, and copying a large vector costs nothing until one side
changes it. There is nothing to `std::move`, and no
copy constructor to write.

```cpp
std::vector<int> a{1, 2};
auto b = a;
b.push_back(3);   // a is still {1, 2}
```

<!-- output: #[1, 2]\n#[1, 2, 3] -->
```gos
let a = #[1, 2]
let mut b = a
b.push(3)
println(f"{a}")
println(f"{b}")
```

A parameter is by value and copies nothing the function only reads, so
`const T&` becomes plain `T`. `&mut T` is the one reference: it writes back to
the caller, and the call site writes `&mut` too. There is no `const T&`, no raw
pointer outside `unsafe` foreign calls, and no way to hold a reference past
the call that received it.

```gos
fn add_default(tags: &mut Vec<String>) {
    tags.push("new")
}

fn main() {
    let mut tags = #["cpp"]
    add_default(&mut tags)
    println(f"{tags}")
}
```

## Memory And Destruction

Every heap value is reference counted, like a `std::shared_ptr` the compiler
manages, and freed the moment its last reference goes, with no collector
pause. Cycles that counting cannot free are reclaimed by
`runtime::collect_cycles()`; a closure stored in the value it captures
breaks the cycle with `[weak o]`. `arena { }` bump-allocates a graph and frees
it all at the block's exit, as a monotonic memory resource does.

RAII carries over. A struct with `impl Drop` is a handle: copies share one
value, and `drop` runs once, when the last reference goes:

```gos
struct TempLog {
    name: String

    fn open(name: String) -> TempLog {
        println(f"open {name}")
        TempLog { name }
    }
}

impl Drop for TempLog {
    fn drop(&mut self) {
        println(f"close {self.name}")
    }
}

fn main() {
    let _log = TempLog::open("build")
    println("working")
}
```

For cleanup tied to one scope rather than one value, `defer expr` runs when
its block exits in any way, including `return`, `?`, and a panic. Several
`defer`s run in reverse order.

## Templates And Concepts To Generics And Traits

Generics are monomorphised, as templates are, but a generic body is checked
once against its bounds rather than at each instantiation. A concept becomes
a trait bound, and an interface with `virtual` methods becomes a `trait`:

```cpp
template <std::totally_ordered T>
T largest(const std::vector<T>& xs) {
    return *std::max_element(xs.begin(), xs.end());
}
```

```gos
fn largest<T: Ord>(xs: [T]) -> T {
    let mut best = xs[0]
    for x in xs {
        if x > best { best = x }
    }
    best
}

fn main() {
    println(f"{largest(#[3, 9, 4])}")
}
```

Const generics carry over: `template <std::size_t N>` is
`fn sum<const N: usize>(xs: [i64; N]) -> i64`. There is no specialization, no
SFINAE, and no `dyn` dispatch: where C++ holds a
`std::vector<std::unique_ptr<Shape>>` of derived classes, Gossamer holds a
`Vec<Shape>` of one enum. Operators are traits: `impl Add for Vec2` writes
`operator+`, and `impl Index` writes `operator[]`.

## Variants To Enums

`std::variant` with `std::visit` is an enum with `match`. Each variant names
its data, and the compiler proves every variant is handled:

```cpp
struct Circle { double r; };
struct Rect { double w, h; };
using Shape = std::variant<Circle, Rect>;

double area(const Shape& s) {
    return std::visit(overloaded{
        [](const Circle& c) { return std::numbers::pi * c.r * c.r; },
        [](const Rect& r) { return r.w * r.h; },
    }, s);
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
    println(f"{area(Shape::Rect { w: 2.0, h: 3.0 })}")
}
```

An `enum class` is a fieldless enum, and `static_cast<int>(Suit::Hearts)` is
`Suit::Hearts as u8`. Recursive enums need no `std::unique_ptr`:
`enum Tree { Leaf(i64), Node(Tree, Tree) }` works as written.

## Exceptions And Optional To Result And Option

A function that throws becomes one returning `Result<T, E>`, as
`std::expected` does, and `?` passes a failure to the caller without
unwinding:

```cpp
Config read_config(const std::string& path) {
    std::ifstream in(path);
    if (!in) throw std::runtime_error("cannot open " + path);
    std::stringstream text;
    text << in.rdbuf();
    return parse_config(text.str());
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

`std::optional<T>` is `Option<T>`: `value_or(d)` is `unwrap_or(d)`, and
`if let Some(v) = opt { .. }` replaces `if (opt) { *opt }`. `panic` is for
broken invariants only, like `assert` or `std::terminate`.

## Undefined Behaviour Becomes A Checked Stop

What C++ leaves undefined, Gossamer checks on every tier and in every
profile, release builds included:

| C++ | Gossamer |
| --- | --- |
| Signed overflow, undefined | `a + b` panics; `a +% b` wraps; `a.checked_add(b)` returns `Option` |
| Unsigned wraparound | `a +% b`, written where it is meant |
| `v[i]` out of range | `v[i]` panics; `v.get(i)` returns `Option` |
| `static_cast<uint8_t>(x)` truncating | `x as% u8`; a plain `as` panics when the value does not fit |
| Shift by the width or more | Panics; `<<%` / `>>%` take the amount modulo the width |
| Division by zero | Panics; `a.checked_div(b)` returns `Option` |
| Use after free, dangling reference | Cannot be written |
| Data race | `spawn` captures a snapshot; shared state goes through `sync` types |

```gos
fn fnv1a(text: String) -> u32 {
    let mut h: u32 = 2_166_136_261
    for b in text.bytes() {
        h = (h ^ b as u32) *% 16_777_619
    }
    h
}

fn main() {
    println(f"{fnv1a("hello"):x}")
}
```

`std::uint32_t` is `u32`, `int64_t` is `i64`, and `__int128` is `i128`.

## Threads To Goroutines

A goroutine is far cheaper than a `std::thread`: start one per task, not one
per core. `cohort { }` is the structured scope, like a group of
`std::jthread`s that join at its end: it joins every goroutine spawned inside
it on every exit, and the first failure cancels the rest, where C++ passes a
`std::stop_token`. Outside `main`, a `spawn` sits inside one (GT0086).

```cpp
auto a = std::async(std::launch::async, fetch, "one");
auto b = std::async(std::launch::async, fetch, "two");
std::cout << a.get() << ' ' << b.get() << '\n';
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

A spawned closure takes a snapshot of what it captures, so goroutines cannot
race on a plain variable. State they change together lives in one
`sync::MutexCell<T>`: `update` runs its closure on a copy under the lock and
stores it when the closure returns, so a panic mid-change leaves the value as
it was. `std::atomic<int64_t>` is `sync::AtomicI64`, a condition-variable
queue is a channel, and `std::latch` is `sync::WaitGroup`.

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

`par_map`, `par_filter`, and `par_sum` replace `std::execution::par`
algorithms, with answers that do not depend on the machine.

## Calling C

C libraries are reached directly, as from C++, through an `extern "C"` block
whose calls sit inside `unsafe { }`. `gos bindgen --c lib.h` writes the
declarations for a header, `#[repr(C)]` lays a struct out as C does, and
`[native] sources = [..]` in `project.toml` compiles C files the package
carries. `#[export]` on a function makes a C symbol, so a C++ program can call
Gossamer through an `extern "C"` declaration.

```gos
unsafe extern "C" {
    fn abs(n: i32) -> i32
}

fn main() {
    let n = unsafe { abs(-4) }
    println(f"{n}")
}
```

C++ APIs with classes and templates need a C wrapper first, as they do from
any language without a C++ front end.

## Visibility

Gossamer has three visibilities, declared per item, per method, and per
struct field.

| Annotation | Reachable from |
| --- | --- |
| none | the declaring module and its descendants |
| `pub(package)` | every module of the declaring package |
| `pub` | anything that depends on the package |

A **package** is one `project.toml`, the unit a library target is in CMake;
a **module** is a file, or a directory under `src/`. A private field is
`private`, a struct with any private field can only be built by the module
that declares it, and there is no `protected` or `friend`. An item without
`pub` is like a function in an anonymous namespace, widened to the module
and the modules nested inside it.

## Standard Library Map

| C++ | Gossamer |
| --- | --- |
| `std::vector<T>` | `Vec<T>`, `#[a, b]` |
| `std::array<T, N>` | `[T; N]`, `[a, b]` |
| `std::span<T>` | a `[T]` parameter, or `&mut [T]` to write through |
| `std::string`, `std::string_view` | `String` - one string type |
| `std::unordered_map<K, V>` | `Map<K, V>`, `{key: value}` |
| `std::map<K, V>` | `BTreeMap<K, V>` |
| `std::unordered_set<T>` / `std::set<T>` | `Set<T>`, `#{...}` / `BTreeSet<T>` |
| `std::deque<T>` | `Deque<T>` |
| `std::queue<T>` / `std::stack<T>` | `Queue<T>` / `Stack<T>` |
| `std::priority_queue<T>` (largest first) | `MaxHeap<T>`; `MinHeap<T>` for smallest first |
| `std::pair`, `std::tuple` | `(a, b)`; `let a, b = pair` |
| `std::sort`, `std::stable_sort` | `xs.sort()` - every sort is stable |
| `std::ranges::views::filter | transform` | `xs.iter().filter(p).map(f)` |
| `std::accumulate` | `xs.iter().fold(init, f)`, or `sum()` |
| `std::ifstream` whole file | `fs::read_to_string(path)` |
| `std::ofstream << s` | `fs::write(path, s.as_bytes())` |
| `std::getline(file, line)` | `bufio::Reader::new(file)` and `read_line` |
| `std::filesystem::directory_iterator` | `fs::read_dir(path)` |
| `std::getenv("X")` | `env::var("X")`, an `Option` |
| `std::exit(1)` | `process::exit(1)` |
| `std::cout << x << '\n'` | `println(x)` |
| `std::regex` | `regex::compile("literal")`, or `regex::new(pattern)?` |
| `std::stoll(s)` | `s.to_i64()`, an `Option<i64>` |
| `std::chrono::steady_clock::now()` | `time::Instant::now()` |
| `std::this_thread::sleep_for(ms)` | `time::sleep(Duration::from_millis(n))` |
| `std::mt19937`, `std::uniform_int_distribution` | `rand::range(rng, lo, hi)` from `std::math::rand` |
| `std::mutex` | `sync::Mutex::new()`; `let guard = m.lock()` |
| `std::shared_mutex` | `sync::RwLock<T>` |
| `std::counting_semaphore` | `sync::Semaphore::new(n)` |
| Catch2 / GoogleTest `TEST` | `#[test]` in a `#[cfg(test)] mod tests` |
