# Migrating from Python to Gossamer

Python code ports cleanly once three habits change: types are checked
before the program runs, a missing value is an `Option<T>` rather than
`None` of any type, and a failure is a `Result<T, E>` the caller handles
rather than an exception it may forget. In exchange, scripts start in
milliseconds with `gos run` and build to one native binary with
`gos build`.

## Quick Map

<div class="quick-map" markdown>

| Concept | Python | Gossamer |
| --- | --- | --- |
| Binding | `x = 5` | `let x = 5` |
| Rebinding | `x = 5` then `x += 1` | `let mut x = 5` then `x += 1` |
| Functions | `def add(a: int, b: int) -> int: return a + b` | `fn add(a: i64, b: i64) -> i64 { a + b }` |
| Default and keyword arguments | `def greet(name, greeting="hello")`, `greet("Ada", greeting="hi")` | `fn greet(name: String, greeting: String = "hello")`, `greet("Ada", greeting: "hi")` |
| Lambdas | `lambda x: x + 1` | <code>&#124;x&#124; x + 1</code> |
| Conditional expression | `a if c else b` | `if c { a } else { b }` |
| Boolean operators | `and`, `or`, `not` | `&&`, `||`, `!` |
| Truthiness | `if items:` | `if !items.is_empty()` - only a `bool` is a condition |
| Lists | `[1, 2, 3]` | `#[1, 2, 3]`, a `Vec`; `[1, 2, 3]` is a fixed-size array |
| Dicts | `{"a": 1}`, `{}` | `{"a": 1}`, `{}`, a `Map` |
| Sets | `{1, 2}`, `set()` | `#{1, 2}`, `#{}` |
| Tuples | `(1, "a")` | `(1, "a")` |
| Unpacking | `a, b = b, a` | `a, b = b, a`; `let a, b = pair` binds |
| Ranges | `range(10)`, `range(1, 11)` | `0..10`, `1..=10` |
| Loops with an index | `for i, x in enumerate(xs):` | `for (i, x) in xs.iter().enumerate() { }` |
| Dict iteration | `for k, v in d.items():` | `for (k, v) in d { }` |
| Membership | `x in xs`, `k in d` | `xs.contains(x)`, `d.contains_key(k)` |
| Length | `len(xs)` | `xs.len()` |
| Slicing | `xs[1:3]`, `xs[1:]`, `xs[-1]` | `xs[1..3]`, `xs[1..]`, `xs.last()` (an `Option`) |
| Comprehensions | `[n * n for n in xs if n > 0]` | `xs.filter(|n| n > 0).map(|n| n * n)` |
| Data classes | `@dataclass class User: name: str; age: int` | `struct User { name: String, age: i64 }` |
| Constructing a value | `User("Ada", 36)` | `User { name: "Ada", age: 36 }` |
| Copy with a change | `replace(user, age=37)` | `User { age: 37, ..user }` |
| Missing value | `None`, `Optional[str]` | `Option<String>`: `Some(v)` or `None` |
| Exceptions | `raise`, `try` / `except` | `Result<T, E>`, with `?` or `match` |
| Union dispatch | `isinstance(shape, Circle)` | `match shape { Shape::Circle(r) => .. }` |
| Context managers | `with open(p) as f:` | `defer f.close()`, or a type with `impl Drop` |
| F-strings | `f"{name} is {age:>3}"` | `f"{name} is {age:>3}"` |
| Printing | `print(x)` | `println(x)` |
| Integer division | `7 // 2`, `-7 // 2` is `-4` | `7 / 2`, `-7 / 2` is `-3` (toward zero); `div_euclid` floors |
| Remainder | `-7 % 2` is `1` | `-7 % 2` is `-1`; `rem_euclid` matches Python |
| Powers | `2 ** 10`, `x ** 0.5` | `2.pow(10)`, `x.sqrt()`; `**` is GP0061 |
| Shared read-only value | a module-level config every function reads | `Frozen<Config>`: `Frozen::new(config)`; copies are cheap and read-only |
| Tasks | `asyncio.create_task(work())` | <code>spawn(&#124;&#124; work())</code> inside a `cohort { }` |
| Waiting for tasks | `await asyncio.gather(a(), b())` | `cohort { }` with a `spawn` for each |
| Entry point | `if __name__ == "__main__":` | statements at the top of the entry file, or `fn main()` |
| Packages | `pip install`, `pyproject.toml` | `gos add`, `project.toml` |

</div>

## Syntax At A Glance

Blocks use braces instead of indentation, and statements end at the end of
the line. Parameters and fields carry types; a local's type is inferred. A
block's last expression is its value, so `return` is only for leaving early.
Commas separate items on one line; newlines separate them in a multiline
list.

```python
@dataclass
class User:
    name: str
    active: bool

def describe(user: User) -> str:
    if user.active:
        return f"{user.name} (active)"
    return user.name

user = User(name="Ada", active=True)
print(describe(user))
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

As in a Python script, an entry file may hold statements at the top level;
they become the body of an implicit `fn main()`.

## Values, Not References

Assigning a list in Python gives a second name for the same list. In
Gossamer, assignment and argument passing copy the value, so a function
cannot change a caller's list by surprise:

```python
a = [1, 2]
b = a
b.append(3)   # a is [1, 2, 3] too
```

<!-- output: #[1, 2]\n#[1, 2, 3] -->
```gos
let a = #[1, 2]
let mut b = a
b.push(3)
println(f"{a}")
println(f"{b}")
```

Copying is cheap: nothing is duplicated until one side writes. A function
that is meant to change its caller's value takes `&mut`, and the call site
says so:

```gos
fn add_default(tags: &mut Vec<String>) {
    tags.push("new")
}

fn main() {
    let mut tags = #["python"]
    add_default(&mut tags)
    println(f"{tags}")
}
```

## F-Strings

Python's f-strings port almost unchanged. A placeholder can contain any
expression, with the format specs Python uses:

```python
print(f"{user.name} is {user.age}")
print(f"{ratio:.2f} {count:>6} {mask:08b} {user!r}")
print(f"{len(items)} items")
```

<!-- fragment -->
```gos
println(f"{user.name} is {user.age}")
println(f"{ratio:.2} {count:>6} {mask:08b} {user:?}")
println(f"{items.len()} items")
```

Inside a placeholder, Python spellings change with the rest of the
language: `len(items)` is `items.len()`, `.2f` is `.2`, and `{x=}` has no
counterpart. `{:?}` does the job of `!r`. `{}` renders any value, including
lists, dicts and structs, so there is no `__str__` to write unless you
want to override it with `impl Display`. An `Option` is the exception: take
the value out first, or write `{name:?}` to show `Some(..)` or `None`.

## Lists, Dicts, And Sets

| Python | Gossamer |
| --- | --- |
| `xs = []`, `xs.append(x)` | `let mut xs = #[]`, `xs.push(x)` |
| `xs.pop()` | `xs.pop()`, an `Option` |
| `xs.insert(0, x)`, `del xs[i]` | `xs.insert(0, x)`, `xs.remove(i)` |
| `xs.sort()`, `sorted(xs)` | `xs.sort()` sorts in place; sort a copy for `sorted` |
| `sorted(xs, key=len, reverse=True)` | `xs.sort_by_key(|s| Reverse(s.len()))` |
| `max(xs)`, `sum(xs)` | `xs.iter().max()` (an `Option`), `xs.iter().sum()` |
| `max(a, b)` | `a.max(b)` |
| `", ".join(words)` | `words.join(", ")` |
| `s.split(",")` | `s.split(",")` |
| `zip(a, b)` | `a.iter().zip(b.iter())` |
| `d[k]` | `d[k]`, which stops the program when `k` is missing |
| `d.get(k)`, `d.get(k, 0)` | `d.get(k)` (an `Option`), `d.get(k).unwrap_or(0)` |
| `d.setdefault(k, [])` | `d.or_insert(k, #[])` |
| `Counter(words)` | a loop with `counts.inc(word)` |
| `collections.deque` | `Deque`, or `Queue` for first-in first-out |
| `heapq` | `MinHeap`, or `MaxHeap` |
| `sorted(set(xs))` | `BTreeSet`, which keeps its items in order |

Every sort is stable, as Python's is. A dict keeps insertion order in
Python; a `Map` does not promise any order, so sort the keys, or use
`collections::IndexMap` for insertion order and `BTreeMap` for key order.

## Comprehensions And Generators

There are no comprehensions (GP0061). `map` and `filter` on a `Vec` answer
a `Vec`, and a range is already an iterator, so a comprehension becomes a
short chain:

```python
squares = [n * n for n in xs if n > 0]
total = sum(n * n for n in range(1, 11) if n % 2 == 0)
```

```gos
let xs = #[3, -1, 4]
let squares = xs.filter(|n| n > 0).map(|n| n * n)
let total = (1..=10).filter(|n| n % 2 == 0).map(|n| n * n).sum()
println(f"{squares} {total}")
```

`xs.iter()` makes a chain lazy, like a generator expression. Collecting into
`Option<Vec<T>>` stops at the first `None`, which replaces a comprehension
followed by a check:

<!-- output: None -->
```gos
let words = #["1", "2", "x"]
let parsed: Option<Vec<i64>> = words.iter().map(|w| w.to_i64()).collect()
println(f"{parsed:?}")
```

A generator function with `yield` becomes a struct with
`impl Iterator`, whose `next` returns the next value or `None`; it then
works in `for` and with every chain method.

## Classes

A class that holds data is a `struct`, and its methods go in the struct's
body. A method that reads the value takes `&self`; one that changes it takes
`&mut self`. A `@staticmethod` or `@classmethod` constructor is an
associated function, called with `::`:

```python
class Counter:
    def __init__(self, start=0):
        self.count = start

    def increment(self):
        self.count += 1
```

```gos
struct Counter {
    count: i64 = 0

    fn starting_at(n: i64) -> Counter { Counter { count: n } }
    fn increment(&mut self) { self.count += 1 }
}

fn main() {
    let mut c = Counter {}
    c.increment()
    let d = Counter::starting_at(10)
    println(f"{c.count} {d.count}")
}
```

There is no inheritance and no duck typing. Behaviour several types share is
a `trait` that each implements by name. A value that is one of several
shapes is an `enum`:

<!-- fragment -->
```gos
enum Event {
    Click(i64, i64)
    Message(String)
    Closed
}

match event {
    Event::Click(x, y) => println(f"click {x} {y}")
    Event::Message(text) => println(text)
    Event::Closed => println("closed")
}
```

`match` must cover every variant, so adding one makes the compiler list each
place that needs to handle it. `__eq__` and `__lt__` are not written by
hand: structs compare by value, and `#[derive(PartialOrd, Ord)]` makes one
sortable.

## Option Instead Of None

`None` is not a value of every type. A value that may be absent is an
`Option<T>`, and the compiler makes each reader handle the `None` case:

```python
name = user.get("name")
display = name or "anonymous"
if name is not None:
    print(f"hello, {name}")
```

<!-- fragment -->
```gos
let name = user.get("name")
let display = name.unwrap_or("anonymous")
if let Some(n) = name {
    println(f"hello, {n}")
}
```

`let Some(n) = name else { return }` leaves early when the value is absent.

## Result Instead Of Exceptions

A function that can fail says so in its return type, and `?` passes the
failure to its caller, as an uncaught exception would:

```python
def read_config(path):
    text = Path(path).read_text()
    return parse_config(text)

try:
    cfg = read_config(path)
except OSError as e:
    log(e)
    cfg = default_config()
```

<!-- fragment -->
```gos
use std::{errors, fs}

fn read_config(path: String) -> Result<Config, errors::Error> {
    let text = fs::read_to_string(path)?
    parse_config(text)
}

let cfg = match read_config(path) {
    Ok(v) => v
    Err(e) => {
        eprintln(f"config error: {e}")
        default_config()
    }
}
```

`int(s)` raising `ValueError` becomes `s.to_i64()` returning `None`. Reserve
`panic` for a broken invariant, the way an `assert` is used.

## Numbers

Python has one unbounded `int` and one `float`. Gossamer integers have a
fixed width (`i64` unless you say otherwise), and `+`, `-`, and `*` stop the
program when a result does not fit, instead of growing. Integer and float
arithmetic do not mix: write `1.0 + x`, or convert with `as`.

Three operators behave differently on negative numbers:

| Python | Gossamer |
| --- | --- |
| `-7 // 2` is `-4` (floors) | `-7 / 2` is `-3` (toward zero); `(-7).div_euclid(2)` is `-4` |
| `-7 % 2` is `1` | `-7 % 2` is `-1`; `(-7).rem_euclid(2)` is `1` |
| `round(2.5)` is `2` (to even) | `(2.5).round()` is `3` (away from zero) |

Test oddness with `n % 2 != 0`; `n % 2 == 1` misses negative odd numbers,
and the compiler reports it (GL0064). For integers past 64 bits use `i128`,
or `math::big::Int` past 128; `decimal.Decimal` is `math::Decimal`, and
`fractions.Fraction` is `math::Rational`.

A hash written in Python masks by hand to stay in 32 bits. In Gossamer the
type is the mask, and the wrapping operators `+%`, `-%`, and `*%` wrap at it:

```python
def fnv1a(data: bytes) -> int:
    h = 2166136261
    for b in data:
        h = ((h ^ b) * 16777619) & 0xFFFFFFFF
    return h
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

## Strings And Bytes

`String` is UTF-8. `s.len()`, `s[i]`, and `for c in s` count characters
(Unicode scalars), as Python's `len(s)` and `s[i]` do; `s.byte_len()`,
`s.byte_at(i)`, and `s.bytes()` work in bytes, like `s.encode()`. Do not mix
the two. `bytes` is `Vec<u8>`, and strings cannot be changed in place:
`s.replace(old, new)` returns a new string, as in Python.

```gos
use std::{errors, fs}

fn main() -> Result<(), errors::Error> {
    fs::write("message.txt", "héllo".as_bytes())?
    let text = fs::read_to_string("message.txt")?
    let raw: Vec<u8> = fs::read("message.txt")?
    println(f"{text.len()} characters, {raw.len()} bytes")
    fs::remove_file("message.txt")?
    Ok(())
}
```

## Concurrency

There is no `async` or `await` (GP0061), so no function needs a second
color. A call that waits on the network or a file blocks only its
goroutine, and goroutines run in parallel on every core, with no global
interpreter lock. A `cohort { }` is `asyncio.gather` and a `TaskGroup` in
one: it joins every goroutine spawned in it on every exit and returns the
first failure, which cancels the rest. Outside `main`, a `spawn` sits inside
one (GT0086).

```python
async def fetch_both(a, b):
    async with asyncio.TaskGroup() as tg:
        first = tg.create_task(fetch(a))
        second = tg.create_task(fetch(b))
    return first.result(), second.result()
```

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
the second `?` unwraps the `Result` from `http::get`. A `queue.Queue` between producers and a
consumer is a channel; closing it ends the consumer's loop:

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

CPU-heavy loops need no `multiprocessing`: `xs.par_map(f)` spreads the work
over every core, and its answer does not depend on the machine.

## Visibility

Gossamer has three visibilities, and they are declared per item, per method,
and per struct field.

| Annotation | Reachable from |
| --- | --- |
| none | the declaring module and its descendants |
| `pub(package)` | every module of the declaring package |
| `pub` | anything that depends on the package |

A **package** is one `project.toml`; a **module** is a file, or a directory
under `src/`. Python's `_name` is a convention the interpreter does not
enforce; here an item without `pub` cannot be reached from outside its
module, and reaching for it is a compile error. Anything another module
needs is marked `pub` or `pub(package)`.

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
}
```

A struct with any private field can only be built by the module that
declares it, so `Amount::new` is the one way in.

## Standard Library Map

| Python | Gossamer |
| --- | --- |
| `Path(p).read_text()` | `fs::read_to_string(p)` |
| `Path(p).read_bytes()` | `fs::read(p)` |
| `Path(p).write_text(s)` | `fs::write(p, s.as_bytes())` |
| `os.listdir(p)`, `os.walk(p)` | `fs::read_dir(p)`, `fs::walk_dir(p, f)` |
| `os.path.join(a, b)` | `path::join(a, b)` |
| `tempfile.TemporaryDirectory()` | `fs::TempDir::new("prefix")` |
| `os.environ.get("X")` | `env::var("X")`, an `Option` |
| `sys.argv` | `env::args()` |
| `argparse` | `flag` |
| `sys.exit(1)` | `process::exit(1)` |
| `subprocess.run(["git", "status"])` | `process::run("git", #["status"])` |
| `print(x, file=sys.stderr)` | `eprintln(x)` |
| `json.dumps(v)` / `json.loads(s)` | `json::encode(v)?` / `json::decode::<T>(s)?` |
| `json.loads(s)` of unknown shape | `json::parse(s)?`, then `get` and `at` |
| `re.compile(r"\d+")` | `regex::compile("\\d+")`, checked while compiling |
| `re.compile(pattern)` for a pattern built at run time | `regex::new(pattern)?` |
| `csv.reader(f)` | `csv` |
| `datetime.now()` | `time::Time::now()` |
| `time.time()` | `time::unix_ms()` |
| `time.sleep(0.5)` | `time::sleep(500)`, in milliseconds |
| `random.randrange(1, 7)` | `rand::range(rng, 1, 7)` with `std::math::rand` |
| `random.choice(xs)`, `random.shuffle(xs)` | `rand::choose(rng, xs)`, `rand::shuffle(rng, &mut xs)` |
| `statistics.mean(xs)`, `median`, `stdev` | `math::mean(xs)`, `math::median(xs)`, `math::stdev(xs)` |
| `hashlib.sha256(b).hexdigest()` | `crypto::sha256::hex(b)` |
| `uuid.uuid4()` | `uuid::v4()` |
| `zlib.crc32(b)` | `hash::crc32::checksum(b)`, a `u32` |
| `requests.get(url)` | `http::get(url, #[])` |
| `http.server`, Flask route | `http::serve(addr, handler)`, `http::router` |
| `logging` | `slog` |
| `unittest`, `pytest` | `#[test]` functions, run by `gos test` |
