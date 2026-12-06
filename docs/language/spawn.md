# `lang::spawn`

Status: experimental

Goroutine spawn: `spawn(f)` -> `JoinHandle<T>`, `.join()` -> `Result<T, String>`. The child attaches to the `cohort { }` the call is written inside, which every `spawn` outside `main` must have (GT0086), so nothing is detached and nothing is attached by accident.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`spawn(f)` runs `f` in a new goroutine and returns a handle. `join()` waits
for the goroutine and returns its result, or `Err` with the panic message if
it panicked:

<!-- output: 5050 -->
```gossamer
fn main() -> Result<(), String> {
    let task = spawn(|| (1..=100).sum())
    println(task.join()?)
    Ok(())
}
```

Outside `main`, each `spawn` must sit inside a [`cohort { }`](cohort.md),
which waits for its goroutines before it ends (GT0086).

A spawned closure takes a snapshot of the variables it uses when it starts.
Assigning to one inside the goroutine is GT0114: return the value through
`join()`, a [channel](channel.md), or a `sync::MutexCell`. In `main`, a
handle you bind with `let` must be joined (GL0065); call `spawn` without a
binding for a task meant to run on its own.
