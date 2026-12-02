# Values and variables

## Hello, world

<!-- output: hello, world -->
```gossamer
println("hello, world")
```

`println` prints a line. It is always in scope, so you do not import it.

## Comments

```gossamer
// A comment runs to the end of the line.

// Comments right above an item document it.
// `gos doc` and editor hovers show this text.
fn answer() -> i64 { 42 }

/* A block comment
   can span lines. */
fn main() {
    println(answer())
}
```

## Variables

`let` gives a value a name. The name cannot change what it holds.

<!-- output: Ada is 36 -->
```gossamer
let name = "Ada"
let age = 36
println(f"{name} is {age}")
```

Add `mut` when you need to change the value later:

<!-- output: 3 -->
```gossamer
let mut count = 0
count += 1
count += 2
println(count)
```

Use `let` by default. Reach for `let mut` only when the value has to change.
Write `count += 1`, not `count = count + 1`.

## Types

Gossamer is statically typed. The compiler works out most types for you, and
you write one when you want to be explicit:

```gossamer
fn main() {
    let a = 10 // i64
    let b = 2.5 // f64
    let c: u8 = 255 // an explicit type
    let d = true // bool
    let e = 'x' // char, one Unicode character
    let f = "text" // String
    println(f"{a} {b} {c} {d} {e} {f}")
}
```

| Kind | Types |
|---|---|
| Signed integers | `i8` `i16` `i32` `i64` `i128` `isize` |
| Unsigned integers | `u8` `u16` `u32` `u64` `u128` `usize` |
| Floating point | `f32` `f64` |
| Other | `bool` `char` `String` |

A whole-number literal is an `i64` unless the context asks for another
integer type. A literal with a decimal point is an `f64`.

## Numbers

<!-- output: 3\n3.5\n-1\n1000000 -->
```gossamer
println(7 / 2)
println(7.0 / 2.0)
println(-7 % 3)
println(1_000_000)
```

Integer division drops the remainder. `%` keeps the sign of the left side,
so test for an odd number with `n % 2 != 0`.

Write hex, binary, and octal with `0x`, `0b`, and `0o`. Underscores make long
numbers readable.

### Overflow

`+`, `-`, and `*` stop the program with a panic when the result does not fit
the type. If you want the result to wrap around instead, say so with `+%`,
`-%`, or `*%`:

<!-- output: 4 -->
```gossamer
let x: u8 = 250
println(x +% 10)
```

### Converting between number types

`as` converts one number type to another. It panics if the value does not
fit. `as%` keeps the low bits instead:

<!-- output: 3.6\n44 -->
```gossamer
let age = 36
println(age as f64 / 10.0)
println(300 as% u8)
```

Both sides of `+`, `<`, or `==` must have the same type. Convert one side
first: `small as i64 < big`.

### Comparing floats

Floats are approximate. Compare a computed float within a tolerance, not with
`==`:

<!-- output: true -->
```gossamer
let sum = 0.1 + 0.2
println((sum - 0.3).abs() < 1e-9)
```

## Constants

A `const` is a value fixed when the program compiles. Name it in
`SCREAMING_SNAKE_CASE` and give its type:

<!-- output: 100 -->
```gossamer
const MAX_USERS: i64 = 100

fn main() {
    println(MAX_USERS)
}
```

## Printing

`println` takes any value. To mix values into text, use an `f"..."` string,
which fills each `{...}` with the expression inside it:

<!-- output: 3 items cost 7.50 -->
```gossamer
let count = 3
let price = 2.5
println(f"{count} items cost {count as f64 * price:.2}")
```

The part after `:` is a format spec. `.2` prints two decimal places. The
[Strings](strings.md) page covers the rest.

Next: [Control flow](control_flow.md).
