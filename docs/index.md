# Gossamer documentation

Gossamer is a statically typed language with Rust-style syntax and Go-style
goroutines. It frees memory automatically, with no garbage-collector pauses.
`gos run` starts a program in milliseconds, and `gos build` turns the same
code into a fast native binary.

<!-- output: sum of evens: 70 -->
```gossamer
let nums = #[4, 8, 15, 16, 23, 42]
let evens = nums.filter(|n| n % 2 == 0)
println(f"sum of evens: {evens.sum()}")
```

## Start here

1. [Install](install.md) the `gos` toolchain.
2. Work through [Learn Gossamer](learn/index.md), from values and control flow
   to concurrency and testing.
3. Browse the [examples](examples.md) and the
   [standard library](stdlib/index.md).

Prefer to try it first? The [tour](https://gossamer-lang.org/tour/) and the
[playground](https://gossamer-lang.org/playground/) run in your browser.

## Coming from another language

Each guide maps what you know onto Gossamer:
[Rust](migration/rust.md), [Go](migration/go.md),
[Python](migration/python.md), [Kotlin](migration/kotlin.md),
[F#](migration/fsharp.md).

## What is in these docs

| Section | Covers |
|---|---|
| [Learn](learn/index.md) | The language, one topic at a time |
| [Guides](examples.md) | Libraries, calling C and Rust, debugging, deployment |
| [Reference](language/index.md) | Every language feature, the memory model, the standard library |
| [Toolchain](toolchain.md) | Every `gos` command, lints, diagnostics, targets |
| [Ecosystem](ecosystem/index.md) | Windowing and GUI libraries |

## Project links

- Source: [gossamer-lang/gossamer](https://github.com/gossamer-lang/gossamer)
- Language specification: [`SPEC.md`](https://github.com/gossamer-lang/gossamer/blob/main/SPEC.md)
- Security policy: [`SECURITY.md`](https://github.com/gossamer-lang/gossamer/blob/main/SECURITY.md)
- For AI assistants: [`SKILL.md`](https://github.com/gossamer-lang/gossamer/blob/main/SKILL.md)
  teaches a model to write idiomatic Gossamer. `gos skill-prompt` prints it.
