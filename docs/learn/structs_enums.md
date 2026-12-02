# Structs and enums

## Structs

A struct groups named fields into one value:

<!-- output: Point { x: 1.5, y: 2.0 }\n1.5 -->
```gossamer
struct Point {
    x: f64
    y: f64
}

fn main() {
    let p = Point { x: 1.5, y: 2.0 }
    println(p)
    println(p.x)
}
```

Fields go one per line, with no commas. `{}` prints a struct in the form you
would write to build it.

When a variable has the same name as a field, write the name once:
`Point { x, y }`.

### Default values

A field can declare a default. A literal that leaves the field out gets the
default:

<!-- output: Player { name: "ada", score: 0 } -->
```gossamer
struct Player {
    name: String
    score: i64 = 0
}

fn main() {
    println(Player { name: "ada" })
}
```

### Methods

Put a type's main methods in its body, after the fields. A method takes
`&self` to read the value or `&mut self` to change it. A function without
`self` is called on the type, like `Player::new`:

<!-- output: 120 true -->
```gossamer
struct Player {
    name: String
    score: i64 = 0

    fn new(name: String) -> Player {
        Player { name }
    }

    fn add_points(&mut self, points: i64) {
        self.score += points
    }

    fn is_leader(&self) -> bool {
        self.score >= 100
    }
}

fn main() {
    let mut p = Player::new("ada")
    p.add_points(120)
    println(f"{p.score} {p.is_leader()}")
}
```

You can also add methods in a separate `impl` block:

```gossamer
struct Celsius {
    degrees: f64
}

impl Celsius {
    fn to_fahrenheit(&self) -> f64 {
        self.degrees * 9.0 / 5.0 + 32.0
    }
}

fn main() {
    println(Celsius { degrees: 100.0 }.to_fahrenheit())
}
```

Both spellings mean the same thing. Keep the core of a type in its body, and
use `impl` blocks for trait implementations and optional extras.

### Tuple structs

A tuple struct has fields without names. Read them by position:

<!-- output: 4.5 -->
```gossamer
struct Meters(f64)

fn main() {
    let d = Meters(4.5)
    println(d.0)
}
```

## Tuples

A tuple groups a fixed number of values, which can have different types.
Unpack one with a list of names:

<!-- output: x 3\nx 3 -->
```gossamer
let pair = ("x", 3)
println(f"{pair.0} {pair.1}")
let name, count = pair
println(f"{name} {count}")
```

A function can return a tuple to hand back more than one value. Swap two
variables with `a, b = b, a`.

## Enums

An enum is a value that is one of several variants. A variant can carry data:

<!-- output: 3.14159\n6\n0 -->
```gossamer
enum Shape {
    Circle(f64)
    Rect { w: f64, h: f64 }
    Empty
}

fn area(s: Shape) -> f64 {
    match s {
        Shape::Circle(r) => 3.14159 * r * r
        Shape::Rect { w, h } => w * h
        Shape::Empty => 0.0
    }
}

fn main() {
    println(area(Shape::Circle(1.0)))
    println(area(Shape::Rect { w: 2.0, h: 3.0 }))
    println(area(Shape::Empty))
}
```

`match` makes you handle every variant. Add a variant later and the compiler
points at every `match` that needs a new arm.

An enum can refer to itself, which is how you build lists and trees:

```gossamer
enum List {
    Cons(i64, List)
    Nil
}

fn sum(list: List) -> i64 {
    match list {
        List::Cons(head, rest) => head + sum(rest)
        List::Nil => 0
    }
}

fn main() {
    println(sum(List::Cons(1, List::Cons(2, List::Nil))))
}
```

### Option and Result

Two enums are built in, and you will see them everywhere:

- `Option<T>` is `Some(value)` or `None`. Use it for a value that might be
  missing.
- `Result<T, E>` is `Ok(value)` or `Err(error)`. Use it for an operation that
  can fail.

[Errors](errors.md) covers both.

## Type aliases and new types

`type` gives an existing type a second name. The two are interchangeable:

```gossamer
type Grid = Vec<Vec<i64>>

fn main() {
    let g: Grid = #[#[1, 2], #[3, 4]]
    println(g[1][0])
}
```

`newtype` makes a distinct type with the same representation. The compiler
then stops you from mixing, say, a user ID with an order ID. Convert with
`.into()`:

<!-- output: 7 -->
```gossamer
newtype UserId = i64

fn main() {
    let id: UserId = 7.into()
    println(id)
}
```

## Deriving traits

`#[derive(...)]` asks the compiler to write common behavior for a type:

```gossamer
#[derive(PartialOrd, Ord)]
struct Version {
    major: i64
    minor: i64
}

fn main() {
    let a = Version { major: 1, minor: 2 }
    let b = Version { major: 1, minor: 10 }
    println(a < b)
}
```

`PartialOrd` and `Ord` compare fields in the order you declared them. You can
also derive `Debug`, `Default`, `PartialEq`, and `Eq`. Copying, equality,
hashing, and printing work without a derive.

Next: [Pattern matching](patterns.md).
