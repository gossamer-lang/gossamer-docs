# Pattern matching

A pattern describes the shape of a value. `match`, `if let`, `while let`,
`let`, `for`, and function parameters all take patterns.

## Matching values

<!-- output: weekend\nweekday -->
```gossamer
fn kind(day: String) -> String {
    match day {
        "sat" | "sun" => "weekend"
        _ => "weekday"
    }
}

fn main() {
    println(kind("sun"))
    println(kind("mon"))
}
```

| Pattern | Matches |
|---|---|
| `42`, `"text"`, `'c'`, `true` | That exact value |
| `1..=9` | A value in the range |
| <code>a &#124; b</code> | Either pattern |
| `_` | Anything, without naming it |
| `name` | Anything, and binds it to `name` |
| `n @ 1..=9` | A value in the range, bound to `n` |

A `match` checks arms top to bottom and must cover every case. An arm that an
earlier arm already covers is an error, because it can never run.

## Guards

`if` after a pattern adds a condition:

<!-- output: big even -->
```gossamer
let n = 40
let text = match n {
    n if n > 10 && n % 2 == 0 => "big even"
    n if n > 10 => "big odd"
    _ => "small"
}
println(text)
```

## Taking values apart

Patterns can reach inside structs, tuples, and enums and name the parts:

<!-- output: on the x axis at 3\ncircle of radius 2 -->
```gossamer
struct Point {
    x: i64
    y: i64
}

enum Shape {
    Circle { radius: i64 }
    Square(i64)
}

fn main() {
    let p = Point { x: 3, y: 0 }
    match p {
        Point { x: 0, y: 0 } => println("origin")
        Point { x, y: 0 } => println(f"on the x axis at {x}")
        Point { x, y } => println(f"at {x}, {y}")
    }

    let s = Shape::Circle { radius: 2 }
    match s {
        Shape::Circle { radius } => println(f"circle of radius {radius}")
        Shape::Square(side) => println(f"square of side {side}")
    }
}
```

### Slices

A slice pattern matches a list by its length and items. `..rest` collects
whatever is left:

<!-- output: empty\none: 7\n1 then 2 more -->
```gossamer
fn describe(xs: [i64]) -> String {
    match xs {
        [] => "empty"
        [only] => f"one: {only}"
        [first, ..rest] => f"{first} then {rest.len()} more"
    }
}

fn main() {
    println(describe(#[]))
    println(describe(#[7]))
    println(describe(#[1, 2, 3]))
}
```

## Patterns outside match

`let` and `for` take patterns too:

<!-- output: 1 2\na=1\nb=2 -->
```gossamer
let a, b = (1, 2)
println(f"{a} {b}")
for (key, value) in #[("a", 1), ("b", 2)] {
    println(f"{key}={value}")
}
```

So does a function parameter:

<!-- output: 11 -->
```gossamer
fn dot((a, b): (i64, i64), (c, d): (i64, i64)) -> i64 {
    a * c + b * d
}

fn main() {
    println(dot((1, 2), (3, 4)))
}
```

A pattern after `let` or `for` must always match. For a pattern that might
not match, use `if let`, `while let`, or `let ... else` from
[Control flow](control_flow.md#if-let-and-while-let).

## Naming variants

Inside a `match`, a single name that is a variant, a struct, or a constant
matches that value. Any other name binds a new variable. To use variant names
without the enum prefix, import them. A file's `use` lines come before its
other items:

<!-- output: stop -->
```gossamer
use Light::*

enum Light {
    Red
    Yellow
    Green
}

fn action(light: Light) -> String {
    match light {
        Red => "stop"
        Yellow => "slow"
        Green => "go"
    }
}

fn main() {
    println(action(Red))
}
```

Next: [Traits and generics](traits_generics.md).
