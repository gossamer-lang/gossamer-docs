# `lang::channel`

Status: experimental

Typed channel via `std::sync::channel`.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`channel()` from `std::sync` returns a `Sender` and a `Receiver`. `send`
passes a value to the other side, which gets a value of its own. `recv`
waits for the next value and returns `None` once the channel is closed and
empty:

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

The channel also closes when its last `Sender` goes away. A send to a channel
with no `Receiver` left completes at once and drops the value; `try_send`
returns whether the value was taken. Wait on several channels at once with
[`select`](select.md).
