# `lang::let`

Immutable binding.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`let name = value` binds a name to a value for the rest of the block. The
name cannot be assigned again; use [`let mut`](let_mut.md) for that.

<!-- output: Ada 36 -->
```gossamer
let name = "Ada"
let age: i64 = 36
println(f"{name} {age}")
```

The type is inferred from the value. Write `name: Type` to state it.

A `let` takes a pattern that always matches, so it can unpack tuples and
structs: `let a, b = pair`, `let Point { x, y } = p`. For a pattern that may
not match, write `let pattern = value else { ... }`, where the `else` block
must leave the function or loop:

<!-- output: 80 -->
```gossamer
fn port(text: String) -> i64 {
    let Some(n) = text.to_i64() else {
        return 80
    }
    n
}

fn main() {
    println(port("http"))
}
```
