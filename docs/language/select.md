# `lang::select`

Status: experimental

Channel multiplex select expression.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`select { ... }` waits until one of its arms can proceed, then runs that arm.
A receive arm binds what `recv()` returns, an `Option`:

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

- A `default =>` arm runs at once when no other arm is ready.
- A `time::after(Duration::from_millis(n))` arm acts as a timeout.
- When several arms are ready, `select` picks one of them.
