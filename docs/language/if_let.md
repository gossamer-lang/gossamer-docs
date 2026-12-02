# `lang::if_let`

Single-variant pattern sugar.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`if let pattern = value { ... }` runs its body when the pattern matches, with
the pattern's names bound. An `else` branch runs when it does not:

<!-- output: no even number -->
```gossamer
let numbers = #[3, 5, 9]
if let Some(n) = numbers.find(|n| n % 2 == 0) {
    println(f"found {n}")
} else {
    println("no even number")
}
```

Chain more conditions, or more patterns, with `&&`:

<!-- output: big -->
```gossamer
let reading = Some(12)
if let Some(x) = reading && x > 10 {
    println("big")
}
```

Use `if let` for one pattern, and [`match`](match.md) when several cases
matter.
