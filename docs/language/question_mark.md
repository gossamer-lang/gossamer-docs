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

## Inside a closure

A closure that declares a `Result` return type returns from itself, not from
the function around it, and converts the error through `From` the same way:

<!-- output: 42\nnot a number: x -->
```gossamer
use std::errors

struct Failure {
    reason: String
}

impl From<errors::Error> for Failure {
    fn from(e: errors::Error) -> Failure {
        Failure { reason: e.message() }
    }
}

fn parse(text: String) -> Result<i64, errors::Error> {
    text.to_i64().ok_or(errors::new(f"not a number: {text}"))
}

fn main() {
    let double = |text: String| -> Result<i64, Failure> {
        let n = parse(text)?
        Ok(n * 2)
    }
    for text in ["21", "x"] {
        match double(text) {
            Ok(n) => println(n)
            Err(f) => println(f.reason)
        }
    }
}
```
