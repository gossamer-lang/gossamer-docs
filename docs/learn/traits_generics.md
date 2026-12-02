# Traits and generics

## Traits

A trait names behavior that several types can share. It lists method
signatures, and it can give a method a default body:

<!-- output: ada has 120 points\nADA HAS 120 POINTS -->
```gossamer
trait Describe {
    fn describe(&self) -> String

    fn shout(&self) -> String {
        self.describe().to_uppercase()
    }
}

struct Player {
    name: String
    score: i64
}

impl Describe for Player {
    fn describe(&self) -> String {
        f"{self.name} has {self.score} points"
    }
}

fn main() {
    let p = Player { name: "ada", score: 120 }
    println(p.describe())
    println(p.shout())
}
```

An `impl Describe for Player` block holds exactly the trait's methods, with
the trait's signatures.

You can also list the traits a type implements after its name, and write the
methods in the body:

```gossamer
trait Area {
    fn area(&self) -> f64
}

struct Square: Area {
    side: f64

    fn area(&self) -> f64 {
        self.side * self.side
    }
}

fn main() {
    println(Square { side: 3.0 }.area())
}
```

## Generic functions

A type parameter in angle brackets lets one function work with many types.
A bound such as `T: Describe` says what the type must support:

<!-- output: ada has 1 points; bo has 2 points -->
```gossamer
trait Describe {
    fn describe(&self) -> String
}

struct Player {
    name: String
    score: i64
}

impl Describe for Player {
    fn describe(&self) -> String {
        f"{self.name} has {self.score} points"
    }
}

fn describe_all<T: Describe>(items: [T]) -> String {
    items.map(|item| item.describe()).join("; ")
}

fn main() {
    let team = #[Player { name: "ada", score: 1 }, Player { name: "bo", score: 2 }]
    println(describe_all(team))
}
```

Join several bounds with `+`: `T: Describe + Ord`. For long bounds, move them
to a `where` clause after the signature.

The compiler makes a separate copy of a generic function for each type you
call it with. Generic code runs as fast as code written for one type.

## Generic types

Structs and enums take type parameters too:

<!-- output: 1 hello -->
```gossamer
struct Pair<A, B> {
    first: A
    second: B
}

fn main() {
    let p = Pair { first: 1, second: "hello" }
    println(f"{p.first} {p.second}")
}
```

`Option<T>`, `Result<T, E>`, and `Vec<T>` are generic types you already
know.

## Operators

Implement an operator trait to use the operator on your type:

<!-- output: V2 { x: 4, y: 6 } -->
```gossamer
struct V2 {
    x: i64
    y: i64
}

impl Add for V2 {
    fn add(&self, other: V2) -> V2 {
        V2 { x: self.x + other.x, y: self.y + other.y }
    }
}

fn main() {
    println(V2 { x: 1, y: 2 } + V2 { x: 3, y: 4 })
}
```

`Sub`, `Mul`, `Div`, `Neg`, `Index`, and the others follow the same shape.
`==` works on every type without an impl; it compares field by field. `<`
needs `#[derive(PartialOrd, Ord)]` or an `impl Ord`.

## Custom printing

`{}` already prints every type. Implement `Display` to choose your own
text:

<!-- output: 3/4 -->
```gossamer
struct Fraction {
    top: i64
    bottom: i64
}

impl Display for Fraction {
    fn fmt(&self) -> String {
        f"{self.top}/{self.bottom}"
    }
}

fn main() {
    println(Fraction { top: 3, bottom: 4 })
}
```

## Your own iterators

Implement `Iterator` and your type works in `for` loops and gets every
iterator method:

<!-- output: 3 2 1  -->
```gossamer
struct Countdown {
    n: i64
}

impl Iterator for Countdown {
    type Item = i64

    fn next(&mut self) -> Option<i64> {
        if self.n == 0 {
            return None
        }
        self.n -= 1
        Some(self.n + 1)
    }
}

fn main() {
    let countdown = Countdown { n: 3 }
    for n in countdown {
        print(f"{n} ")
    }
    println("")
}
```

[Built-in traits](../language/builtin_traits.md) lists every trait the
compiler knows about.

Next: [Errors](errors.md).
