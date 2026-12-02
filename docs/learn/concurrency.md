# Concurrency

Gossamer runs work at the same time with goroutines: lightweight tasks that
the runtime spreads over your CPU cores. You can start thousands of them.
Goroutines talk through channels or through shared cells that lock for you.

Any function can run in a goroutine. There is no `async` or `await`, and no
special kind of function to write.

## spawn and join

`spawn` starts a goroutine and returns a handle. `join()` waits for it and
gives back its result:

<!-- output: 5050 -->
```gossamer
fn sum_to(n: i64) -> i64 {
    (1..=n).sum()
}

fn main() {
    let task = spawn(|| sum_to(100))
    match task.join() {
        Ok(total) => println(total)
        Err(message) => println(f"the task panicked: {message}")
    }
}
```

`join()` returns `Err` when the goroutine panicked.

## cohort: goroutines that finish together

Outside `main`, a `spawn` must sit inside a `cohort { }` block. The cohort
waits for every goroutine started in it before the block ends, so no task
outlives the code that started it. When one task fails, the cohort cancels
the others and returns the first error:

<!-- output: ONE TWO -->
```gossamer
use std::errors

fn fetch(name: String) -> Result<String, errors::Error> {
    Ok(name.to_uppercase())
}

fn fetch_both() -> Result<(), errors::Error> {
    cohort {
        let a = spawn(|| fetch("one"))
        let b = spawn(|| fetch("two"))
        println(f"{a.join()??} {b.join()??}")
    }
}

fn main() {
    if let Err(e) = fetch_both() {
        println(f"failed: {e}")
    }
}
```

The first `?` handles a panicked task, and the second handles an error the
task returned.

A cohort can take options: `cohort(timeout: 500) { ... }` cancels its tasks
after 500 milliseconds. Cancellation is cooperative. A cancelled task stops at
its next channel receive or sleep, and its `defer`s run.

## Channels

A channel carries values from one goroutine to another. `channel()` returns a
sending end and a receiving end:

<!-- output: 6 -->
```gossamer
use std::sync::channel

fn main() {
    let tx, rx = channel()
    spawn(|| {
        for i in 1..=3 {
            tx.send(i)
        }
        tx.close()
    })
    let mut total = 0
    while let Some(v) = rx.recv() {
        total += v
    }
    println(total)
}
```

`recv()` returns `None` once the channel is closed and empty, which ends the
`while let` loop.

`select` waits on several channels at once and runs the arm for whichever is
ready first:

<!-- output: ping -->
```gossamer
use std::sync::channel

fn main() {
    let tx, rx = channel::<String>()
    spawn(|| tx.send("ping"))
    select {
        Some(msg) = rx.recv() => println(msg)
        None = rx.recv() => println("closed")
    }
}
```

Add a `default =>` arm to continue when nothing is ready, or a
`time::after(...)` arm for a timeout.

## Shared state

A goroutine takes a snapshot of the variables it uses when it starts.
Assigning to one of them inside the goroutine is an error (`GT0114`). Send
results back through `join()` or a channel, or keep shared state in a
`MutexCell`:

<!-- output: 5 -->
```gossamer
use std::sync::MutexCell

fn main() {
    let counter = MutexCell::new(0)
    let task = spawn(|| counter.update(|n| n + 5))
    let _ = task.join()
    println(counter.get())
}
```

`update` runs its function under a lock and stores the result. If the
function panics, the old value stays and the lock is released. Always
change a cell through `update`. Writing `cell.set(cell.get() + 1)` can lose
updates from other goroutines.

For a single shared counter, an atomic is simpler:
`static HITS: sync::AtomicI64 = sync::AtomicI64::new(0)`.

## Parallel collections

For data-parallel work you do not need goroutines at all. `par_map`,
`par_filter`, `par_sum`, and `par_reduce` split a collection across your
cores:

<!-- output: 338350 -->
```gossamer
let squares = (1..=100).par_map(|n| n * n)
println(squares.sum())
```

The callback must not change anything outside itself. The result is the same
on every machine. See [Parallel collections](../parallel.md).

## More

[`cohort`](../language/cohort.md) covers cohort options and cancellation, and
[`std::sync`](../stdlib/sync.md) lists locks, atomics, wait groups, and
semaphores.

Next: [Testing](testing.md).
