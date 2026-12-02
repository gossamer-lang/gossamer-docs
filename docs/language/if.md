# `lang::if`

Conditional expression.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`if condition { ... } else { ... }` runs one branch. The condition is a
`bool`, written without parentheses, and the braces are required.

<!-- output: mild -->
```gossamer
let temp = 22
if temp > 30 {
    println("hot")
} else if temp > 15 {
    println("mild")
} else {
    println("cold")
}
```

`if` is an expression. With an `else`, it produces the value of the branch
that ran, and both branches must have the same type:

<!-- output: odd -->
```gossamer
let n = 7
let parity = if n % 2 == 0 { "even" } else { "odd" }
println(parity)
```

An `if` without `else` produces `()`. For matching a pattern, see
[`if let`](if_let.md).
