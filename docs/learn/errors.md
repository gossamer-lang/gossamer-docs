# Errors

Gossamer has no exceptions. A function that can fail says so in its return
type, and the caller decides what to do.

## Option: a value that might be missing

`Option<T>` is either `Some(value)` or `None`:

<!-- output: Some(2)\n0\nSome(4) -->
```gossamer
let names = #["ada", "bo", "cy"]
println(names.position(|n| n == "cy"))

let missing: Option<i64> = None
println(missing.unwrap_or(0))
println(Some(3).map(|n| n + 1))
```

Handle an `Option` with `match`, `if let`, `let ... else`, or one of its
methods:

| Method | Gives you |
|---|---|
| `unwrap_or(d)` | The value, or `d` when it is `None` |
| `map(f)` | `Some(f(value))`, or `None` |
| `is_some()`, `is_none()` | Whether a value is there |
| `unwrap()` | The value, or a panic when it is `None` |

## Result: an operation that can fail

`Result<T, E>` is either `Ok(value)` or `Err(error)`. The `errors` module
gives you a ready-made error type:

<!-- output: Ok(36)\nerror: not a number: abc -->
```gossamer
use std::errors

fn parse_age(text: String) -> Result<i64, errors::Error> {
    let Some(n) = text.to_i64() else {
        return Err(errors::new(f"not a number: {text}"))
    }
    Ok(n)
}

fn main() {
    println(parse_age("36"))
    match parse_age("abc") {
        Ok(age) => println(f"age {age}")
        Err(e) => println(f"error: {e}")
    }
}
```

## Passing errors up with ?

`?` after a `Result` returns the error from the current function right away.
On success it gives you the value inside:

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
    println(add_both("3", "4"))
    println(add_both("3", "x"))
}
```

`?` works on an `Option` too, inside a function that returns an `Option`.

## Adding context

`errors::wrap` puts a message around an error. Printing the result shows the
whole chain, so you can see where the failure started:

```gossamer
use std::{errors, fs}

fn load(path: String) -> Result<String, errors::Error> {
    fs::read_to_string(path).map_err(|e| errors::wrap(e, f"reading {path}"))
}
```

`err.message()` returns only the outermost message. `errors::is(err, text)`
checks whether any error in the chain mentions `text`.

## Your own error types

Any type can be an error. An enum lets the caller match on what went wrong:

<!-- output: too short: 2 -->
```gossamer
enum PasswordError {
    TooShort(i64)
    NoDigit
}

fn check(password: String) -> Result<(), PasswordError> {
    if password.len() < 8 {
        return Err(PasswordError::TooShort(password.len()))
    }
    if !password.chars().any(|c| c.is_ascii_digit()) {
        return Err(PasswordError::NoDigit)
    }
    Ok(())
}

fn main() {
    match check("ab") {
        Ok(()) => println("ok")
        Err(PasswordError::TooShort(n)) => println(f"too short: {n}")
        Err(PasswordError::NoDigit) => println("needs a digit")
    }
}
```

Implement `From` to let `?` convert one error type into another as it passes
the error up.

## Panics

A panic stops the current goroutine. In `main`, it ends the program with exit
code 101. Out-of-range indexes, integer overflow, division by zero, and
`unwrap()` on `None` all panic.

Call `panic("message")` yourself when the program reaches a state that should
be impossible. Use a panic for bugs, and a `Result` for problems the caller
can handle, such as a missing file or bad input.

A `defer` still runs while a panic unwinds, so cleanup happens either way.

Next: [Modules and projects](modules.md).
