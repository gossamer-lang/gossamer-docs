# `lang::defer`

Status: experimental

`defer expr` runs `expr` at every exit of its block - its end, `return`, `break`, `continue`, `?` - and when a panic unwinds through it, last registered first; `process::exit` runs the pending defers of the goroutine that calls it.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

A `defer` statement registers its expression with the block it is written in.
The expression does not run where it is written; it runs when control leaves
that block, however it leaves. Several defers in one block run in the reverse
of the order they were registered, so cleanup unwinds the setup that came
before it.

```gossamer
fn work(n: i64) -> i64 {
    defer println("leaving work")
    if n < 0 {
        return -1
    }
    defer println("second defer runs first")
    n * 2
}

fn main() {
    println(work(3))
    println(work(-1))
}
```

```text
second defer runs first
leaving work
6
leaving work
-1
```

A `defer` only registers once control reaches it: `work(-1)` returns before
the second `defer`, so only the first runs.

## Exits that run defers

Every way out of the block runs what it registered: falling off its end, a
`return`, a `break` or `continue` that leaves it, a `?` that propagates an
error, and a panic unwinding through it. A defer registered after the `?` that
fails never ran, so it does not run:

```gossamer
use std::{errors, fs}

fn first_line(path: String) -> Result<String, errors::Error> {
    let text = fs::read_to_string(path)?
    defer println("read done")
    Ok(text.lines().first().unwrap_or(""))
}

fn main() {
    match first_line("/no/such/file") {
        Ok(line) => println(line)
        Err(e) => println(f"failed: {e.message()}")
    }
}
```

```text
failed: not found: /no/such/file
```

`process::exit` runs the pending defers of the goroutine that calls it before
the process ends; `process::abort` runs none.

## What a defer sees

The deferred expression reads its captures when it runs, not when it is
registered, so it sees the final value of a variable the block went on to
change.

```gossamer
fn main() {
    let mut x = 1
    defer println(f"x is {x}")
    x = 5
    println("body done")
}
```

```text
body done
x is 5
```

