# `std::sync`

Status: experimental

Synchronisation primitives beyond channels. State goroutines share and change together lives in a `MutexCell`; `Mutex` guards code. See https://gossamer-lang.org/docs/stdlib/mutex_cell/.

## Items

| Item | Signature | Description |
|---|---|---|
| `Pool` | `type Pool` | Idle values kept for reuse, sharded by worker thread: `Pool::new()`; `get()` answers one from the calling worker's shard, or another's, or `None` when every shard is empty, and `put(v)` returns one to the caller's shard. A pool never drops what it holds, so it suits connections. |
| `Semaphore` | `type Semaphore` | A weighted counting semaphore: `Semaphore::new(n)`; `acquire(weight = 1)` waits for that many permits and answers a `Permit`, `try_acquire(weight = 1)` answers `None` at once when they are not free, `size()`. The permits go back when the last reference to the `Permit` goes, so an early `return` or `?` cannot leak one. |
| `Permit` | `type Permit` | Permits a `Semaphore` handed out, given back when the last reference goes: `weight()`. |
| `Channel` | `type Channel` | Bidirectional channel handle. |
| `Sender` | `type Sender` | The sending end of a channel: `send(v)`, `close()`. |
| `Receiver` | `type Receiver` | The receiving end of a channel: `recv() -> Option<T>` waits for a value, `None` once it is closed and drained; `try_recv() -> Option<T>` answers at once, `None` when nothing is queued. |
| `Mutex` | `type Mutex` | Mutual-exclusion lock: `lock()` / `unlock()` around the code it guards. It owns no value; state that goroutines change together belongs in a `MutexCell` (https://gossamer-lang.org/docs/stdlib/mutex_cell/). |
| `RwLock` | `type RwLock` | A value of any type that many goroutines read at once and one at a time writes: `RwLock::new(v)`. `read()` returns a copy and `write(v)` replaces the value. `with_read(|v| ..)` runs the closure while other readers may run too and returns what it returns. `with_write(|mut v| { ..; v })` runs the closure alone and stores what it returns; if the closure panics, the value stays as it was. Use it over `MutexCell` when reads far outnumber writes. |
| `MutexCell` | `type MutexCell` | A value of any type several goroutines reach, every write taken under one lock that readers share while no write runs: the place for state that must change together. Build with `MutexCell::new(v)`; read a copy with `get` or read in place with `with`, which other readers may run beside, replace with `set`, and read-modify-write with `update(|mut v| { ..; v })`, which runs the callback on a copy under the lock and stores what it answers only when it returns, so a panic inside leaves the old value and the lock free. `x.set(x.get() + 1)` takes the lock twice and loses a write made in between (`GL0066`). When to use it over `Mutex` and `RwLock`: https://gossamer-lang.org/docs/stdlib/mutex_cell/. |
| `Once` | `type Once` | One-shot initialisation latch: `call(f)` runs `f` the first time and answers whether this call ran it. |
| `WaitGroup` | `type WaitGroup` | Counts goroutines and waits for them to finish: `add(n)`, `done()`, `wait()`, and `wait_ctx(ctx)`, which answers whether the group finished before `ctx` ended. |
| `Barrier` | `type Barrier` | Synchronisation barrier across goroutines: `wait()` returns once every party has arrived. |
| `AtomicI64` | `type AtomicI64` | Atomic 64-bit signed integer. Build with `AtomicI64::new(v)`; `load()`, `store(v)`, `compare_exchange(current, new)` (stores `new` and answers true when the value was `current`), `fetch_add(v)` and `fetch_sub(v)` (answer the value before the change). |
| `AtomicI32` | `type AtomicI32` | Atomic 32-bit signed integer. Build with `AtomicI32::new(v)`; `load()`, `store(v)`, `compare_exchange(current, new)` (stores `new` and answers true when the value was `current`), `fetch_add(v)` and `fetch_sub(v)` (answer the value before the change). |
| `AtomicU64` | `type AtomicU64` | Atomic 64-bit unsigned integer. Build with `AtomicU64::new(v)`; `load()`, `store(v)`, `compare_exchange(current, new)` (stores `new` and answers true when the value was `current`), `fetch_add(v)` and `fetch_sub(v)` (answer the value before the change). |
| `AtomicBool` | `type AtomicBool` | Atomic boolean. Build with `AtomicBool::new(v)`; `load()`, `store(v)`, `compare_exchange(current, new)` (stores `new` and answers true when the value was `current`). |
| `Map` | `type Map` | A map of any key and value types that goroutines share: `sync::Map::new()`, then `insert(k, v)` or `set(k, v)`, `get(k) -> Option<V>` (a copy of the value), `remove(k)`, `contains_key`, `len`, `is_empty`, `keys()`, and `update(k, |v| ..)`, which replaces one value with what the closure returns. Reads run at the same time and each write runs alone; an `update` whose closure panics leaves the map as it was. `sync::Map` with no type arguments maps `String` to `String`. |
| `channel` | `fn channel<T>(capacity: i64) -> sync::Channel<T>` | Creates a typed channel, returning (Sender, Receiver). |
| `channel_unbounded` | `fn channel_unbounded<T>() -> sync::Channel<T>` | Creates an explicit unbounded typed channel, returning (Sender, Receiver). |
| `shield` | `fn shield<T>(f: Fn() -> T) -> T` | Runs a callable in a cohort exempt from cancellation and answers its value: a cancel landing on an enclosing cohort does not reach the work inside. The shielded region is still counted and still drained. |
| `with_timeout` | `fn with_timeout<T>(f: Fn() -> T, ms: i64) -> Result<T, errors::Error>` | Runs a callable on a child of a cohort bounded by a millisecond deadline, answering `Ok(value)` when it finished inside the bound and `Err` naming the bound when it did not. Cancellation is cooperative: a child that reaches no cancellation point runs on and is named in the cohort's drain report. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

## RwLock: many readers, one writer

`sync::RwLock<T>` keeps one value of any type. Many goroutines can read it at
the same time; a write waits until no one is reading and runs alone.

```gossamer
use std::sync::RwLock

fn main() {
    let routes: RwLock<Map<String, String>> = RwLock::new({ "/": "home" })
    let _ = routes.with_write(|mut table| {
        table.insert("/about", "about")
        table
    })
    let count = routes.with_read(|table| table.len())
    println(f"{count} routes")
    println(routes.read()["/about"])
}
```
<!-- output: 2 routes\nabout -->

- `RwLock::new(v)` builds the lock around `v`.
- `read()` returns a copy of the value, and `write(v)` replaces it.
- `with_read(|v| ..)` runs the closure while other readers may run too, and
  returns what the closure returns.
- `with_write(|mut v| { ..; v })` runs the closure alone and stores what it
  returns. If the closure panics, the value stays as it was.

Use an `RwLock` when reads far outnumber writes, such as a routing table or a
configuration that changes rarely. When most accesses write, a `MutexCell` is
faster.

## sync::Map: a map goroutines share

`sync::Map<K, V>` takes any key type a map takes and any value type. Reads run
at the same time and each write runs alone.

```gossamer
use std::{errors, sync}

fn count(words: Vec<String>, seen: sync::Map<String, i64>) -> Result<(), errors::Error> {
    cohort {
        for word in words {
            spawn(|| {
                if seen.update(word, |n| n + 1).is_none() {
                    let _ = seen.insert(word, 1)
                }
            })
        }
    }
}

fn main() {
    let seen: sync::Map<String, i64> = sync::Map::new()
    let _ = seen.insert("go", 0)
    let _ = count(#["go", "go", "stop"], seen)
    println(f"{seen.get("go").unwrap_or(0)} {seen.get("stop").unwrap_or(0)}")
}
```
<!-- output: 2 1 -->

- `sync::Map::new()` builds an empty map. With no type arguments, a
  `sync::Map` maps `String` to `String`.
- `insert(k, v)` and `set(k, v)` store a value and return the one it
  replaced, if any. `remove(k)` returns the value it removed.
- `get(k)` returns a copy of the value, or `None`.
- `update(k, |v| ..)` replaces one value with what the closure returns, and
  returns it; `None` when the key is absent. If the closure panics, the map
  stays as it was.
- `contains_key(k)`, `len()`, `is_empty()`, and `keys()` read the map.
