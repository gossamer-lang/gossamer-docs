# `lang::loop`

Unconditional loop with `break value`.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`loop { ... }` repeats its body until a `break`. `break value` ends the loop
and makes `value` the value of the whole `loop` expression:

<!-- output: 8 -->
```gossamer
let mut n = 0
let first = loop {
    n += 1
    if n * n > 50 {
        break n
    }
}
println(first)
```

## while

`while condition { ... }` repeats its body as long as the condition holds:

<!-- output: 3 2 1  -->
```gossamer
let mut n = 3
while n > 0 {
    print(f"{n} ")
    n -= 1
}
println("")
```

A `while` loop produces `()`. Use `loop` with `break value` when the loop
computes a result, [`for`](for.md) to walk a range or a collection, and
[`while let`](while_let.md) to loop while a pattern matches.
