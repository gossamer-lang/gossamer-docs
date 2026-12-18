# Migrating from Java to Gossamer

Java and Gossamer share static types, generics, interfaces, and threads you
start from ordinary code. Gossamer has no classes, no inheritance, no `null`,
and no exceptions: data is a `struct` or an `enum`, behaviour shared across
types is a `trait`, a missing value is an `Option<T>`, and a failure is a
`Result<T, E>`. Concurrency is goroutines and channels, not OS threads.

## Quick Map

<div class="quick-map" markdown>

| Concept | Java | Gossamer |
| --- | --- | --- |
| Immutable binding | `final var x = 5;` | `let x = 5` |
| Mutable binding | `var x = 5;` | `let mut x = 5` |
| Number types | `int`, `long`, `double` | `i32`, `i64`, `f64`; a bare integer literal is `i64` |
| Functions | `static int f(int x) { return x + 1; }` | `fn f(x: i64) -> i64 { x + 1 }` |
| Loops | `for (int i = 0; i < n; i++)`, `for (var x : xs)` | `for i in 0..n`, `for x in xs` |
| Equality | `a.equals(b)`; `==` compares references | `a == b` compares values, for strings, collections and structs alike |
| Collections | `List.of(1, 2)`, `Map.of("a", 1)`, `Set.of(1)` | `#[1, 2]`, `{"a": 1}`, `#{1}` |
| Lambdas | `x -> x + 1` | <code>&#124;x&#124; x + 1</code> |
| Conditional expression | `c ? a : b` | `if c { a } else { b }` |
| Pattern matching | `switch (x) { case A a -> ...; }` | `match x { ... }` |
| Records | `record User(String name, int age) {}` | `struct User { name: String, age: i64 }` |
| Constructing a value | `new User("Ada", 36)` | `User { name: "Ada", age: 36 }` |
| Shared read-only value | `static final Config CONFIG` every class reads | `Frozen<Config>`: `Frozen::new(config)`; copies are cheap and read-only |
| Sealed hierarchies | `sealed interface Shape permits Circle, Rect` | `enum Shape { Circle(f64), Rect { w: f64, h: f64 } }` |
| Interfaces | `interface Area { double area(); }` | `trait Area { fn area(&self) -> f64 }` |
| Inheritance | `class Dog extends Animal` | None: a trait for shared behaviour, a field for shared data |
| Static members | `User.of(name)` | An associated function, `User::of(name)` |
| Bounded generics | `<T extends Comparable<T>>` | `<T: Ord>` |
| Missing value | `null`, `Optional<T>` | `Option<T>` |
| Exceptions | `throws IOException`, `try` / `catch` | `Result<T, E>` with `?` or `match` |
| Cleanup | `try (var r = open()) { ... }` | `defer r.close()`, or `impl Drop` |
| Threads | `executor.submit(() -> work())` | <code>spawn(&#124;&#124; work())</code> inside a `cohort { }` |
| Futures | `future.get()` | `handle.join()` |
| String formatting | `String.format("%s is %d", name, age)` | `f"{name} is {age}"` |
| Build | `mvn package`, `gradle build` | `gos build` |
| Test | `mvn test`, `gradle test` | `gos test` |

</div>

Entry files may omit `fn main`. Bare statements at file scope become an
implicit `fn main()`.

## Syntax At A Glance

Gossamer drops the semicolons, the parentheses around conditions, and the
`new` keyword. Types follow names, and a block's last expression is its value,
so `return` is only for leaving early. Commas separate items on one line;
newlines separate them in a multiline list.

```java
public record User(String name, boolean active) {}

static String describe(User user) {
    if (user.active()) {
        return user.name() + " (active)";
    }
    return user.name();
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

Fields are read directly (`user.name`), with no generated accessors. Named
structs use keyed braces; tuple structs and tuple enum variants use
parentheses.

## Values, Not References

Every Java object variable is a reference, so two names can see one object.
In Gossamer, assignment and argument passing copy the value:

```java
var a = new ArrayList<>(List.of(1, 2));
var b = a;
b.add(3);   // a is [1, 2, 3] too
```

<!-- output: #[1, 2]\n#[1, 2, 3] -->
```gos
let a = #[1, 2]
let mut b = a
b.push(3)
println(f"{a}")
println(f"{b}")
```

Passing a collection copies nothing a callee only reads. A function that must
change its caller's value takes `&mut T`, and the call site writes `&mut` too:

```gos
fn add_default(tags: &mut Vec<String>) {
    tags.push("new")
}

fn main() {
    let mut tags = #["java"]
    add_default(&mut tags)
    println(f"{tags}")
}
```

For one large value that many places read (configuration, a lookup table),
`Frozen<T>` shares a single read-only copy, as an immutable object passed
around in Java does.

## String Formatting

`String.format` and string concatenation become `f"..."` strings. Any
expression goes inside the braces, and a format spec follows a `:`:

```java
var line = String.format("%s is %d (%.2f)", user.name(), user.age(), ratio);
var size = items.size() + " items";
```

<!-- fragment -->
```gos
let line = f"{user.name} is {user.age} ({ratio:.2})"
let size = f"{items.len()} items"
```

`{}` renders any value, including collections and structs, the way a record's
`toString()` does; `{:?}` quotes strings. `{{` and `}}` write braces, and
`f"""..."""` is the multiline form, like a Java text block.

## Classes To Structs And Traits

A class's fields become a `struct`, and its methods go in the struct's body.
A method that reads the value takes `&self`; one that changes it takes
`&mut self`. Static factories become associated functions, called with `::`.

```java
public class Counter {
    private int count;

    public static Counter startingAt(int n) {
        var c = new Counter();
        c.count = n;
        return c;
    }

    public void increment() { count++; }
    public int count() { return count; }
}
```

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

An interface becomes a `trait`, and default methods carry over:

```java
interface Greeter {
    String name();
    default String greet() { return "hello, " + name(); }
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

There is no inheritance. Behaviour two types have in common is a trait both
implement; data they have in common is a struct each keeps as a field. Generic
code names the traits it needs, `fn largest<T: Ord>(xs: [T]) -> T`, where
Java writes `<T extends Comparable<T>>`. There is no `dyn` dispatch: where
Java holds a `List<Shape>` of mixed classes, Gossamer holds a `Vec<Shape>` of
one enum.

## Sealed Interfaces To Enums

A Java 21 sealed hierarchy with a pattern `switch` is an enum with `match`:

```java
sealed interface Shape permits Circle, Rect {}
record Circle(double r) implements Shape {}
record Rect(double w, double h) implements Shape {}

static double area(Shape s) {
    return switch (s) {
        case Circle c -> Math.PI * c.r() * c.r();
        case Rect r -> r.w() * r.h();
    };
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

`match` is exhaustive, so adding a variant makes every `match` that misses it
a compile error. Java's ordinary `enum` becomes a fieldless enum, and
`Suit.HEARTS.ordinal()` becomes `Suit::Hearts as u8`.

## Null And Optional To Option

There is no `null`. A value that may be absent is an `Option<T>`, and the
compiler makes every reader handle `None`:

```java
Optional<User> found = users.stream().filter(u -> u.age() > 30).findFirst();
String name = found.map(User::name).orElse("nobody");
```

<!-- fragment -->
```gos
let found = users.iter().find(|u| u.age > 30)
let name = found.map(|u| u.name).unwrap_or("nobody")

if let Some(u) = found {
    println(f"found {u.name}")
}
```

`let Some(u) = found else { return }` leaves early when the value is absent,
where Java writes an `if (x == null) return;` guard.

## Exceptions To Result

A method that `throws` becomes a function returning `Result<T, E>`, and `?`
passes a failure to the caller, as an undeclared rethrow does:

```java
static Config readConfig(String path) throws IOException {
    var text = Files.readString(Path.of(path));
    return Config.parse(text);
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
```

`panic` is for broken invariants only, like an `AssertionError`. A
try-with-resources block becomes `defer`, which runs at every exit of its
block, or a struct with `impl Drop`, whose `drop` runs when the last
reference goes.

## Streams To Collection Methods

`map` and `filter` on a `Vec` return a `Vec`, so a stream pipeline that ends
in `toList()` is a plain method chain. `iter()` makes the chain lazy, like
`stream()`, and ends with a terminal such as `sum`, `count`, or `collect`:

```java
var names = users.stream()
    .filter(u -> u.active())
    .map(User::name)
    .toList();
int total = orders.stream().mapToInt(Order::cents).sum();
```

<!-- fragment -->
```gos
let names = users.filter(|u| u.active).map(|u| u.name)
let total = orders.iter().map(|o| o.cents).sum()
```

`Collectors.groupingBy` is a loop over a map: `counts.inc(key)` counts, and
`groups.or_insert(key, #[]).push(v)` collects. `parallelStream()` becomes
`par_map`, `par_filter`, and `par_sum`, whose answers do not depend on the
machine.

## Threads To Goroutines

A goroutine is far cheaper than a Java platform thread, closer to a virtual
thread. `cohort { }` is the structured scope: it joins every goroutine spawned
inside it on every exit, and the first failure cancels the rest. Outside
`main`, a `spawn` sits inside one (GT0086).

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    var a = executor.submit(() -> fetch("one"));
    var b = executor.submit(() -> fetch("two"));
    System.out.println(a.get() + " " + b.get());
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

A `BlockingQueue` between producer and consumer is a channel. Closing it, or
dropping the last sender, ends the consumer's loop:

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
replaces a `synchronized` block around shared fields; `update` runs its
closure under the lock. `AtomicLong` is `sync::AtomicI64`, and
`CountDownLatch` is `sync::WaitGroup`.

```gos
use std::{errors, sync::MutexCell}

fn count_words(lines: Vec<String>) -> Result<i64, errors::Error> {
    let total = MutexCell::new(0)
    cohort {
        for line in lines {
            spawn(|| total.update(|t| t + line.split_whitespace().len()))
        }
    }?
    Ok(total.get())
}

fn main() {
    println(f"{count_words(#["a b", "c"]).unwrap_or(0)}")
}
```

## Integer Overflow And Wrapping Arithmetic

Java's `int` and `long` arithmetic wraps silently on overflow, and
`Math.addExact` / `Math.multiplyExact` throw instead. Gossamer's plain `+`,
`-`, and `*` behave like the `Exact` forms on every tier and in every
profile, release builds included: an overflow panics. Code that relies on
wrapping (hashes, `hashCode` combinations, pseudo-random generators) ports to
the wrapping operators, which wrap at the declared width everywhere.

| Java | Gossamer |
| --- | --- |
| `a + b`, `a - b`, `a * b` (wrapping) | `a +% b`, `a -% b`, `a *% b` |
| `Math.addExact(a, b)` | `a + b` (panics on overflow) |
| `Math.addExact` inside `try` | `a.checked_add(b)`, an `Option` |
| `(byte) x` | `x as% i8`; a plain `as` panics when the value does not fit |
| `h = 31 * h + x` | `h = 31 *% h +% x` |
| `int`, `long`, `byte` | `i32`, `i64`, `i8` |

```gos
fn string_hash(text: String) -> i32 {
    let mut h: i32 = 0
    for b in text.bytes() { h = 31 *% h +% b as i32 }
    h
}

fn main() {
    println(f"{string_hash("hello")}")
}
```

This agrees with Java's `String.hashCode()` for ASCII text. Compound forms
`+%=`, `-%=`, and `*%=` exist as well.

## Visibility

Gossamer has three visibilities, declared per item, per method, and per
struct field.

| Annotation | Reachable from |
| --- | --- |
| none | the declaring module and its descendants |
| `pub(package)` | every module of the declaring package |
| `pub` | anything that depends on the package |

A **package** is one `project.toml`; a **module** is a directory under `src/`.
`pub` is `public`, and `pub(package)` is closest to a module-internal
`public` type that `module-info.java` does not export. No annotation is
narrower than Java's package-private default: it covers one module and the
modules nested inside it. There is no `protected`, because there is no
inheritance. A struct with any private field can only be built by the module
that declares it, which replaces a private constructor.

## Standard Library Map

| Java | Gossamer |
| --- | --- |
| `Files.readString(path)` | `fs::read_to_string(path)` |
| `Files.readAllBytes(path)` | `fs::read(path)` |
| `Files.writeString(path, s)` | `fs::write(path, s.as_bytes())` |
| `System.getenv("X")` | `env::var("X")` |
| `System.exit(1)` | `process::exit(1)` |
| `System.out.println(x)` | `println(x)` |
| `new ProcessBuilder(cmd).start()` | `process::run(cmd, args)`, or `Command::new(cmd)` |
| `Pattern.compile(p)` | `regex::compile("literal")`, or `regex::new(pattern)?` for one built at run time |
| `s.strip()` | `s.trim()` |
| `s.toUpperCase()` | `s.to_uppercase()` |
| `Integer.parseInt(s)` | `s.to_i64()`, an `Option<i64>` |
| `new ArrayList<>()`, `List.of(...)` | `#[]`, `#[...]`, a `Vec`; `let mut` to change it |
| `new int[n]` | `#[0; n]`, a `Vec` of `n` zeros |
| `new HashMap<>()`, `Map.of(k, v)` | `{}`, `{key: value}`, a `Map` |
| `new TreeMap<>()` | `BTreeMap::new()` |
| `new HashSet<>()`, `Set.of(...)` | `#{...}`, a `Set`, or `BTreeSet` for sorted order |
| `ArrayDeque` as queue | `Queue::from([a, b])`, `push`, and FIFO `pop` |
| `ArrayDeque` as stack | `Stack::from([a, b])`, `push`, and LIFO `pop` |
| `PriorityQueue` | `MinHeap::from([...])`, or `MaxHeap::from([...])` |
| `Collections.sort(xs)`, `xs.sort(comparator)` | `xs.sort()`, <code>xs.sort_by_key(&#124;p&#124; p.age)</code> |
| `BigInteger`, `BigDecimal` | `math::big::Int`, `math::Decimal` |
| `HttpClient.send(request, ...)` | `http::get(url, #[])`, or `http::Client::new()` |
| `HttpServer.create(addr, 0)` | `http::serve(addr, handler)` |
| Jackson `writeValueAsString(v)` / `readValue` | `json::encode(v)?` / `json::decode::<T>(text)?` |
| `@JsonProperty("key")` / `@JsonIgnore` | `#[rename("key")]` / `#[skip]` |
| `Instant.now()`, `Duration.ofMillis(n)` | `time::Instant::now()`, `Duration::from_millis(n)` |
| `AtomicLong` | `sync::AtomicI64` |
| `ReentrantLock` | `sync::Mutex::new()`; `let guard = m.lock()` |
| `CountDownLatch(n)` | `sync::WaitGroup::new()` |
| JUnit `@Test` | `#[test]` in a `#[cfg(test)] mod tests` |
