# Migrating from Kotlin to Gossamer

Kotlin and Gossamer share null-safe habits, expression-oriented
control flow, lambdas, and pattern-style branching. Gossamer is not
JVM-hosted and does not use exceptions or `suspend`; it uses explicit
`Option<T>`, `Result<T, E>`, goroutines, and channels.

## Quick Map

<div class="quick-map" markdown>

| Concept | Kotlin | Gossamer |
| --- | --- | --- |
| Immutable binding | `val x = 5` | `let x = 5` |
| Mutable binding | `var x = 5` | `let mut x = 5` |
| Functions | `fun add(a: Int, b: Int): Int = a + b` | `fn add(a: i64, b: i64) -> i64 { a + b }` |
| Default and named arguments | `fun greet(name: String, greeting: String = "hello")`, `greet("Ada", greeting = "hi")` | `fn greet(name: String, greeting: String = "hello")`, `greet("Ada", greeting: "hi")` |
| Lambdas | `{ x: Int -> x + 1 }`, `xs.map { it * 2 }` | <code>&#124;x&#124; x + 1</code>, <code>xs.map(&#124;x&#124; x * 2)</code> - no implicit `it` |
| Conditional expression | `if (c) a else b` | `if c { a } else { b }` |
| Pattern matching | `when (x) { 1, 2 -> "low"; in 3..9 -> "mid"; else -> "high" }` | `match x { 1 | 2 => "low", 3..=9 => "mid", _ => "high" }` |
| Inclusive ranges | `1..10`, `1 until 10` | `1..=10`, `1..10` - Gossamer's `..` stops before its end |
| Data classes | `data class User(val name: String, val age: Int)` | `struct User { name: String, age: i64 }` |
| Constructing a value | `User("Ada", 36)` | `User { name: "Ada", age: 36 }` |
| Copy with a change | `u.copy(age = 37)` | `User { age: 37, ..u }` |
| Shared read-only value | a `val` holding config that every request reads | `Frozen<Config>`: `Frozen::new(config)`; copies are cheap and read-only |
| Sealed classes | `sealed class Outcome` with subclasses | `enum Outcome { Win(String), Loss(String), Draw }` |
| Companion objects | `companion object { fun local() = ... }` | An associated function: `Connection::local()` |
| Singletons | `object Registry` | A `static` of a `sync` type, or a value passed in |
| Extension functions | `fun String.shout() = uppercase() + "!"` | A free function, often piped: `s |> shout` |
| Nullable types | `String?` | `Option<String>` |
| Safe calls | `name?.length`, `name?.let { greet(it) }` | `name.map(|s| s.len())`, `if let Some(n) = name { greet(n) }` |
| Elvis operator | `name ?: "anonymous"` | `name.unwrap_or("anonymous")` |
| Exceptions | `try` / `catch`, `runCatching` | `Result<T, E>` with `?` or `match` |
| Launching work | `launch { work() }` | <code>spawn(&#124;&#124; work())</code> |
| Awaiting a result | `async { fetch() }.await()` | <code>spawn(&#124;&#124; fetch()).join()</code> |
| Structured concurrency | `coroutineScope { ... }` | `cohort { ... }` |
| String templates | `"$name is ${user.age}"` | `f"{name} is {user.age}"` |
| Number types | `Int` (32-bit), `Long`, `Double` | `i32`, `i64`, `f64`; a bare integer literal is `i64` |
| Collections | `listOf(1, 2)`, `mapOf("a" to 1)`, `setOf(1)` | `#[1, 2]`, `{"a": 1}`, `#{1}` |
| Build | `gradle build` | `gos build`, one native binary |

</div>

## Syntax At A Glance

Kotlin uses semicolons optionally and commas in parameter lists, data classes,
and collection literals. Gossamer accepts semicolons only as same-line
statement separators and rejects trailing semicolons. Commas are required in a
delimited list on one line; newlines separate items in a multiline list.
Multiline commas are accepted for migration, but `gos fmt` removes them.

```kotlin
data class User(
    val name: String,
    val active: Boolean,
)
val user = User(name = "Ada", active = true)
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

Named structs use keyed braces. Tuple structs and tuple enum variants use
parentheses. Collection and product access stays explicit:

```kotlin
val first = users[0]
val enabled = pair.second
val cached = byName["Ada"] // User?
```

<!-- fragment -->
```gos
let users = #[user, rename(user, "Grace")]
let first = users[0]              // List/Vec index; traps if out of bounds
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

## String Templates To Interpolated Strings

A Kotlin string template becomes an `f"..."` string. Both `$name` and
`${expr}` become `{..}`, and a placeholder takes a format spec after a `:`,
so `String.format` inside a template is not needed:

```kotlin
val line = "${user.name} is ${user.age} (${String.format("%.2f", ratio)})"
val size = "${items.size} items"
```

<!-- fragment -->
```gos
let line = f"{user.name} is {user.age} ({ratio:.2})"
let size = f"{items.len()} items"
```

`{}` renders any value, including collections and structs, the way a data
class's `toString()` does; `{:?}` quotes strings and shows structure. `{{`
and `}}` write braces, and `f"""..."""` is the multiline form.

## Null Safety To Option

Kotlin:

```kotlin
val len = name?.length
val display = name ?: "anonymous"
val forced = name!!.uppercase()
```

Gossamer:

<!-- fragment -->
```gos
let len = name.map(|s| s.len())
let display = name.unwrap_or("anonymous")
let forced = name.unwrap().to_uppercase()

if let Some(n) = name {
    println(f"hello, {n}")
}
```

`None` only exists inside `Option<T>`. It is not a universal null.

## Data Classes To Structs

```kotlin
data class User(val name: String, val age: Int)
val u = User("Ada", 36)
val older = u.copy(age = 37)
```

```gos
struct User {
    name: String
    age: i64
}

let u = User { name: "Ada", age: 36 }
let older = User { age: 37, ..u }
```

Named structs use braces. Tuple-like parentheses are for enum tuple
variants and tuple structs, not ordinary named structs.

## Sealed Classes To Enums

```kotlin
sealed class Outcome
data class Win(val message: String) : Outcome()
data class Loss(val message: String) : Outcome()
object Draw : Outcome()
```

<!-- fragment -->
```gos
enum Outcome {
    Win(String)
    Loss(String)
    Draw
}

match outcome {
    Outcome::Win(message) => println(message)
    Outcome::Loss(message) => eprintln(message)
    Outcome::Draw => println("draw")
}
```

`match` is exhaustive, so adding a new enum variant forces call sites to
handle it.

## Exceptions To Result

Kotlin:

```kotlin
fun readConfig(path: String): Config {
    val text = File(path).readText()
    return parseConfig(text)
}
```

Gossamer:

<!-- fragment -->
```gos
use std::{errors, fs}

fn read_config(path: String) -> Result<Config, errors::Error> {
    let text = fs::read_to_string(path)?
    parse_config(text)
}
```

Use `match` when a caller should recover locally:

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

## Collections

Kotlin collection chains port as method chains. `map` and `filter` on a
`Vec` return a `Vec`, as Kotlin's list operations do; `iter()` makes the
chain lazy, like `asSequence()`. Collecting into `Option<Vec<T>>` stops at
the first `None`, which replaces `mapNotNull` plus a size check.

```kotlin
val total = listOf(1, 2, 3, 4)
    .filter { it % 2 == 0 }
    .sumOf { it * it }
val parsed = words.map { it.toIntOrNull() }
```

```gos
let total = #[1, 2, 3, 4].iter().filter(|n| n % 2 == 0).map(|n| n * n).sum()
let words = #["1", "2"]
let parsed: Option<Vec<i64>> = words.iter().map(|w| w.to_i64()).collect()
```

A sequence transformation is a method chain, as in Kotlin. The pipe operator
`|>` composes free functions, which have no receiver to chain from: a bare
callable takes the value as its only argument, and a closure names the slot
it fills.

```gos
let total = #[1, 2, 3, 4].filter(|n| n % 2 == 0).sum_by(|n| n * n)
```

Mutating operations stay method-shaped:

```gos
let mut xs = #[3, 1, 2]
xs.sort()
xs.push(4)
```

## Coroutines To Goroutines

```kotlin
fun main() = runBlocking {
    val result = async { fetchData(url) }
    println(result.await())
}
```

<!-- fragment -->
```gos
let tx, rx = channel()

spawn(|| {
    tx.send(fetch_data(url))
    tx.close()
})

if let Some(result) = rx.recv() {
    println(result)
}
```

Structured concurrency is `cohort { }`, Kotlin's `coroutineScope`: it joins
every goroutine spawned in it on every exit, and its value is the first
failure, which cancels the rest. Outside `main`, a `spawn` sits inside one
(GT0086). `async` / `await` are declined keywords (GP0061); a `spawn` returns
a handle whose `join()` is the await.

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

For fan-out and fan-in over a channel, `sync::WaitGroup` also works:

<!-- fragment -->
```gos
let wg = sync::WaitGroup::new()
let tx, rx = channel()

for url in urls {
    wg.add(1)
    let tx = tx.clone()
    spawn(|| {
        defer wg.done()
        tx.send(http::get(url, #[]))
    })
}

spawn(|| {
    wg.wait()
    tx.close()
})

while let Some(result) = rx.recv() {
    handle(result)
}
```

## Associated Functions

Kotlin companion factories become associated functions:

```gos
struct Connection { host: String }

impl Connection {
    pub fn local() -> Connection {
        Connection { host: "localhost" }
    }
}

const DEFAULT_PORT: i64 = 5432
```

## Integer Overflow And Wrapping Arithmetic

Kotlin's `Int` and `Long` arithmetic wraps silently on overflow, and
`Math.addExact` / `Math.multiplyExact` throw instead. Gossamer's plain `+`,
`-`, and `*` behave like the `Exact` forms on every tier and in every
profile, release builds included: an overflow panics. Code that relies on
the JVM's wrapping (hashes, `hashCode` combinations, pseudo-random
generators) ports to the wrapping operators, which wrap at the declared
width everywhere. There is no switch that makes every plain operator wrap:
wrapping is written where it is intended.

| Kotlin | Gossamer |
| --- | --- |
| `a + b`, `a - b`, `a * b` (wrapping) | `a +% b`, `a -% b`, `a *% b` |
| `Math.addExact(a, b)` | `a + b` (panics on overflow) |
| `Math.addExact` inside `try` | `a.checked_add(b)`, an `Option` |
| `h = 31 * h + x` | `h = 31 *% h +% x` |
| `Int`, `Long` | `i32`, `i64` |

```kotlin
fun nextSeed(seed: Long): Long = seed * 6364136223846793005L + 1442695040888963407L

fun stringHash(bytes: ByteArray): Int {
    var h = 0
    for (b in bytes) h = 31 * h + b
    return h
}
```

```gos
fn next_seed(seed: i64) -> i64 {
    seed *% 6_364_136_223_846_793_005 +% 1_442_695_040_888_963_407
}

fn string_hash(text: String) -> i32 {
    let mut h: i32 = 0
    for b in text.bytes() { h = 31 *% h +% b as i32 }
    h
}
```

A Kotlin `Byte` is signed while `text.bytes()` yields `u8`, so the two hashes
agree for ASCII text. Compound forms `+%=`, `-%=`, and `*%=` exist as well.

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
change anything: a `use` only shortens a name, and visibility depends on
where the name is used.

Coming from Kotlin: `pub(package)` is `internal`, `pub` is
`public`, and no annotation is closer to `private` than to Kotlin's default -
Kotlin defaults to public, Gossamer defaults to private. There is no
`protected`, because there is no inheritance.

## Standard Library Map

| Kotlin / JVM | Gossamer |
| --- | --- |
| `File(path).readText()` | `fs::read_to_string(path)` |
| `File(path).readBytes()` | `fs::read(path)` |
| `File(path).writeText(s)` | `fs::write(path, s.as_bytes())` |
| `System.getenv("X")` | `env::var("X")` |
| `ProcessBuilder(cmd, *args).start()` | `process::run(cmd, args)`, or `Command::new(cmd)` |
| `System.exit(0)` | `process::exit(0)` |
| `println(x)` | `println(x)` |
| `Regex(pattern)` | `regex::compile("literal")`, or `regex::new(pattern)?` for a pattern built at run time |
| `s.trim()` | `s.trim()` |
| `s.uppercase()` | `s.to_uppercase()` |
| `s.toInt()` / `s.toIntOrNull()` | `s.to_i64()`, an `Option<i64>` |
| `listOf(...)`, `mutableListOf(...)` | `#[...]`, a `Vec`; `let mut` to change it |
| `arrayOf(...)` | `[...]`, a fixed array |
| `mapOf(k to v)` | `{key: value}` or `{}` for an empty `Map` |
| `setOf(...)` | `#{...}` for `Set`, or typed `BTreeSet` |
| `ArrayDeque` as queue | `Queue<i64>` from `Queue::from([a, b])`, `push`, and FIFO `pop` |
| `ArrayDeque` as stack | `Stack<i64>` from `Stack::from([a, b])`, `push`, and LIFO `pop` |
| `ArrayDeque` as deque | `Deque<i64>` with explicit front/back methods |
| `PriorityQueue` | `MinHeap::from([...])`, or `MaxHeap::from([...])` for max-first order |
| `OkHttp` / `Ktor HttpClient` | `http::Client::new()` or `http::get(url, #[])` |
| `ktor server { ... }` | `http::serve(addr, handler)` |
| `Json.encodeToString(v)` / `decodeFromString` | `json::encode(v)?` / `json::decode::<T>(text)?` |
| `@SerialName("key")` / `@Transient` | `#[rename("key")]` / `#[skip]` |
| `CRC32().apply { update(b) }.value` | `hash::crc32::checksum(b)`, a `u32` |
| `kotlinx.coroutines.launch` | `spawn(|| { ... })` |
| `AtomicReference<T>` / `MutableStateFlow<T>` | `sync::MutexCell<T>`; <code>update(&#124;mut v&#124; { ..; v })</code> replaces it under one lock |
| `Mutex()` | `sync::Mutex::new()`; `mutex.withLock { }` is `let guard = m.lock()` |
| `CountDownLatch(n)` | `sync::WaitGroup::new()` |
