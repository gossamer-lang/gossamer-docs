# Functions

## Declaring a function

<!-- output: 12 -->
```gossamer
fn area(width: i64, height: i64) -> i64 {
    width * height
}

fn main() {
    println(area(3, 4))
}
```

Each parameter has a name and a type. `-> i64` is the return type. The last
expression in the body is the return value, so you do not write `return`
unless you leave early. A function that returns nothing leaves out the
arrow.

## Scripts without main

A program's entry file can skip `fn main` and hold plain statements. They
run top to bottom:

<!-- output: 6 -->
```gossamer
fn double(n: i64) -> i64 { n * 2 }

println(double(3))
```

A file uses one style or the other. Once it has top-level statements, it
cannot also declare `fn main`.

## Parameters are values

A function gets its own copy of every argument. Changing it inside the
function does not change the caller's value:

<!-- output: 3\n#[1, 2] -->
```gossamer
fn count_with_one_more(mut xs: Vec<i64>) -> i64 {
    xs.push(1)
    xs.len()
}

fn main() {
    let items = #[1, 2]
    println(count_with_one_more(items))
    println(items)
}
```

`mut` on a parameter lets the function change its own copy. A parameter
without `mut` copies nothing: the function reads the caller's storage.

To let a function change the caller's value, take `&mut` and write `&mut` at
the call too:

<!-- output: #[1, 2, 0] -->
```gossamer
fn add_zero(xs: &mut Vec<i64>) {
    xs.push(0)
}

fn main() {
    let mut items = #[1, 2]
    add_zero(&mut items)
    println(items)
}
```

The `&mut` at the call tells the reader that `items` may change.

## Named arguments and defaults

A parameter can have a default value. A call can leave it out, or name any
argument:

<!-- output: 6\n24\n1 -->
```gossamer
fn volume(width: i64, height: i64 = 2, depth: i64 = 1) -> i64 {
    width * height * depth
}

fn main() {
    println(volume(3))
    println(volume(3, depth: 4))
    println(volume(width: 1, height: 1))
}
```

Positional arguments come first, then named ones. A default must be known
when the program compiles: a literal, a constant, an enum variant, or a
struct built from those.

## Closures

A closure is a function without a name. Write its parameters between bars:

<!-- output: 16\n#[2, 4, 6] -->
```gossamer
let square = |n: i64| n * n
println(square(4))

let doubled = #[1, 2, 3].map(|n| n * 2)
println(doubled)
```

A closure can use the variables around it. When it changes one, the change
is visible outside:

<!-- output: 6 -->
```gossamer
let mut total = 0
#[1, 2, 3].for_each(|n| total += n)
println(total)
```

When a function already does what the callback needs, pass its name instead
of a closure: `names.for_each(println)` or `inputs.map(Point::parse)`.

## The pipe operator

`x |> f` means `f(x)`. A chain of pipes reads left to right, in the order the
steps run:

<!-- output: 11 -->
```gossamer
fn double(x: i64) -> i64 { x * 2 }
fn add(a: i64, b: i64) -> i64 { a + b }

fn main() {
    let n = 5 |> double |> |v| add(1, v)
    println(n)
}
```

A step that takes more than one argument is a closure: `|v| add(1, v)`
receives the value in `v`.

Use pipes for free functions. Methods already chain with a dot:
`text.trim().to_lowercase()`.

## Recursion

A function can call itself:

<!-- output: 120 -->
```gossamer
fn factorial(n: i64) -> i64 {
    if n <= 1 { 1 } else { n * factorial(n - 1) }
}

fn main() {
    println(factorial(5))
}
```

The stack grows as needed, so deep recursion is limited by memory, not by a
fixed frame count.

Next: [Strings](strings.md).
