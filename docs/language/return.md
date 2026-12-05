# `lang::return`

Status: experimental

Exit the enclosing function with a value; a `return` at the end of a line returns nothing, and a statement after one that never completes is GT0135.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

A function returns the value of its last expression, so `return` is only
needed to leave early:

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
    println("{:?}", first_even(#[3, 5, 8]))
}
```

`return` with nothing after it on the line returns `()`. Code after a
`return` in the same block can never run, and the compiler reports it.
Pending `defer` expressions run as the function returns.
