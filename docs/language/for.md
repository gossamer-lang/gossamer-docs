# `lang::for`

Iterator-driven loop.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`for x in xs` walks any collection, a range, or an iterator, binding each
element in turn. A loop over a collection walks the value it held when the
loop began, as a `let` copy of it would, so a body that changes the
collection changes it afterwards rather than changing which elements the loop
visits:

```gossamer
fn main() {
    let mut xs = #[1, 2, 2, 3]
    for x in xs {
        if x == 2 && let Some(at) = xs.iter().position(|y| y == x) {
            let _ = xs.remove(at)
        }
    }
    println(xs)  // #[1, 3]
}
```

## Changing the elements

`for x in &mut xs` binds a `&mut` to each element of a `Vec`, a fixed array, a
slice, or a window (`&mut xs[1..4]`), so the body changes the elements in
place, whatever type they hold:

```gossamer
struct Player {
    name: String
    scores: Vec<i64>
}

fn main() {
    let mut numbers = #[1, 2, 3]
    for n in &mut numbers { *n *= 10 }
    println(numbers)  // #[10, 20, 30]

    let mut players = #[Player { name: "Ada", scores: #[] }]
    for p in &mut players { p.scores.push(7) }
    println(players[0].scores)  // #[7]
}
```

A tuple or struct pattern binds a `&mut` to each part it names:

```gossamer
fn main() {
    let mut pairs = #[(1, 2), (3, 4)]
    for (a, b) in &mut pairs { *b += *a }
    println(pairs)  // #[(1, 3), (3, 7)]
}
```

A map, a set, and a `String` give a loop their elements to read, so `&mut` of
one there is [`GT0161`](../toolchain/diagnostics.md#gt0161). Write a map's
values by key:

```gossamer
fn main() {
    let mut stock = { "pear": 1, "plum": 4 }
    for name in stock.keys() { stock[name] += 1 }
    println(stock["plum"])  // 5
}
```
