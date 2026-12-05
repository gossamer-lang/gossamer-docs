# `lang::question_mark`

Short-circuit Result / Option propagation operator.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`expr?` unwraps a `Result` or an `Option`. On `Ok(v)` or `Some(v)` it produces
`v`. On `Err(e)` or `None` it returns from the enclosing function right away,
which must return the same kind of value:

<!-- output: Ok(7)\nErr(not a number: x) -->
```gossamer
use std::errors

fn parse(text: String) -> Result<i64, errors::Error> {
    text.to_i64().ok_or(errors::new(f"not a number: {text}"))
}

fn add_both(a: String, b: String) -> Result<i64, errors::Error> {
    Ok(parse(a)? + parse(b)?)
}

fn main() {
    println("{:?}", add_both("3", "4"))
    println("{:?}", add_both("3", "x"))
}
```

When the function's error type differs, `?` converts the error through an
`impl From`. See [Errors](../learn/errors.md).
