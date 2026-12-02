# `lang::while_let`

Loop that drains while a pattern matches.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`while let pattern = value { ... }` repeats its body as long as the pattern
matches, re-evaluating `value` before each pass:

<!-- output: 3 2 1  -->
```gossamer
let mut stack = #[1, 2, 3]
while let Some(top) = stack.pop() {
    print(f"{top} ")
}
println("")
```

It is the usual way to drain a channel: `while let Some(v) = rx.recv()` ends
once the channel is closed and empty.
