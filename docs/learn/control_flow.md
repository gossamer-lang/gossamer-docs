# Control flow

## if and else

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

The condition must be a `bool`. There are no parentheses around it, and the
braces are required.

`if` is an expression, so it can produce a value. Both branches must then
produce the same type:

<!-- output: not hot -->
```gossamer
let temp = 22
let label = if temp > 30 { "hot" } else { "not hot" }
println(label)
```

Combine conditions with `&&`, `||`, and `!`. `&&` and `||` stop as soon as
the answer is known.

## while

`while` repeats its body as long as the condition holds:

<!-- output: 3\n2\n1 -->
```gossamer
let mut n = 3
while n > 0 {
    println(n)
    n -= 1
}
```

## for

`for` walks over anything you can iterate: a range, a collection, or an
iterator.

<!-- output: 0 1 2 \n1 2 3  -->
```gossamer
for i in 0..3 {
    print(f"{i} ")
}
println("")
for i in 1..=3 {
    print(f"{i} ")
}
println("")
```

`0..3` counts 0, 1, 2. `1..=3` includes its end, so it counts 1, 2, 3.

Loop over a collection directly. You do not call `.iter()` first:

<!-- output: ada\ngrace -->
```gossamer
let names = #["ada", "grace"]
for name in names {
    println(name)
}
```

To change the elements, loop over `&mut` of the list. `*n` reads and
writes the element:

<!-- output: #[2, 4, 6] -->
```gossamer
let mut numbers = #[1, 2, 3]
for n in &mut numbers {
    *n *= 2
}
println(numbers)
```

`enumerate` gives you each position along with the value:

<!-- output: 0: ada\n1: grace -->
```gossamer
let names = #["ada", "grace"]
for (i, name) in names.enumerate() {
    println(f"{i}: {name}")
}
```

## loop

`loop` runs until you `break` out of it. `break` can carry a value, which
becomes the value of the whole `loop`:

<!-- output: 8 -->
```gossamer
let mut n = 0
let first_square_over_50 = loop {
    n += 1
    if n * n > 50 {
        break n
    }
}
println(first_square_over_50)
```

## break and continue

`break` leaves the loop. `continue` skips to the next pass:

<!-- output: 1 3 5  -->
```gossamer
for x in 1..=6 {
    if x % 2 == 0 {
        continue
    }
    print(f"{x} ")
}
println("")
```

To leave an outer loop from inside an inner one, give the outer loop a label
and name it in the `break`:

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

## match

`match` compares a value against patterns, top to bottom, and runs the first
arm that fits:

<!-- output: B -->
```gossamer
let score = 87
let grade = match score {
    90..=100 => 'A'
    80..=89 => 'B'
    70..=79 => 'C'
    _ => 'F'
}
println(grade)
```

A `match` must cover every possible value. `_` matches anything, so it often
comes last. Each arm sits on its own line, with no comma between arms.

An arm can add a condition with `if`:

<!-- output: negative -->
```gossamer
fn describe(n: i64) -> String {
    match n {
        0 => "zero"
        n if n < 0 => "negative"
        1..=9 => "small"
        _ => "large"
    }
}

fn main() {
    println(describe(-4))
}
```

[Pattern matching](patterns.md) covers patterns in depth.

## if let and while let

When you only care about one pattern, `if let` is shorter than a `match`.
It runs its body when the pattern fits:

<!-- output: found 8 -->
```gossamer
let numbers = #[3, 5, 8, 9]
if let Some(n) = numbers.find(|n| n % 2 == 0) {
    println(f"found {n}")
}
```

Add more conditions with `&&`:

<!-- output: big -->
```gossamer
let reading = Some(12)
if let Some(x) = reading && x > 10 {
    println("big")
}
```

`while let` loops as long as the pattern fits. This drains a stack:

<!-- output: 3 2 1  -->
```gossamer
let mut stack = #[1, 2, 3]
while let Some(top) = stack.pop() {
    print(f"{top} ")
}
println("")
```

## let ... else

`let ... else` binds a value when the pattern fits and runs the `else`
block when it does not. The `else` block must leave the function or loop,
with `return`, `break`, `continue`, or a panic:

<!-- output: 8080\n80 -->
```gossamer
fn port(text: String) -> i64 {
    let Some(n) = text.to_i64() else {
        return 80
    }
    n
}

fn main() {
    println(port("8080"))
    println(port("not a number"))
}
```

This keeps the main path of a function flat instead of nested.

## return

A function returns the value of its last expression. Use `return` to leave
early:

<!-- output: Some(8) -->
```gossamer
fn first_even(xs: [i64]) -> Option<i64> {
    for x in xs {
        if x % 2 == 0 {
            return Some(x)
        }
    }
    None
}

fn main() {
    println("{:?}", first_even(#[3, 5, 8, 9]))
}
```

## defer

`defer` schedules an expression to run when the current block ends, however
it ends: normally, through `return`, `break`, `?`, or a panic. Several
`defer`s run last first.

<!-- output: open\nwork\nclose -->
```gossamer
fn main() {
    println("open")
    defer println("close")
    println("work")
}
```

Use it to put cleanup right next to the setup it undoes.
