# `lang::break`

Exit the innermost loop, optionally with a value.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`break` ends the innermost loop. Inside a [`loop`](loop.md), `break value`
also gives the loop its value.

A label names an outer loop, so `break 'label` can end it from inside an inner
one:

<!-- output: 2 x 6 -->
```gossamer
'search: for a in 1..10 {
    for b in 1..10 {
        if a * b == 12 {
            println(f"{a} x {b}")
            break 'search
        }
    }
}
```

Pending [`defer`](../learn/control_flow.md#defer) expressions in the loop body
run as `break` leaves it.
