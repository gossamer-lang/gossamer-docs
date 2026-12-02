# Learn Gossamer

These pages teach the language in order. Each one builds on the pages
before it, so read them top to bottom the first time through.

| Page | You learn |
|---|---|
| [Values and variables](basics.md) | `let`, numbers, text, booleans, constants |
| [Control flow](control_flow.md) | `if`, `while`, `for`, `loop`, `match`, `break`, `defer` |
| [Functions](functions.md) | Parameters, return values, named arguments, closures, <code>&#124;&gt;</code> |
| [Strings](strings.md) | `f"..."` strings, format specs, text methods |
| [Collections](collections.md) | `Vec`, arrays, maps, sets, iteration, sorting |
| [Structs and enums](structs_enums.md) | Your own types, methods, tuples |
| [Pattern matching](patterns.md) | `match`, destructuring, `if let`, `let ... else` |
| [Traits and generics](traits_generics.md) | Shared behavior, type parameters, operators |
| [Errors](errors.md) | `Option`, `Result`, `?`, panics |
| [Modules and projects](modules.md) | Files, `use`, `pub`, `project.toml`, dependencies |
| [Values and memory](memory.md) | How values copy, `&mut`, cleanup, weak references, arenas |
| [Concurrency](concurrency.md) | Goroutines, `cohort`, channels, shared state |
| [Testing](testing.md) | `#[test]`, assertions, `gos test` |
| [Going further](going_further.md) | Compile-time code, C and Rust, SIMD |

## Running the examples

Every example on these pages is a complete program. Save one to a file and
run it:

```sh
gos run example.gos
```

A file can hold plain statements with no `fn main`, which is handy for
short scripts. The examples here use `fn main` when they also declare
functions or types.

The [playground](https://gossamer-lang.org/playground/) runs the same code
in your browser, and the [tour](https://gossamer-lang.org/tour/) walks
through the language one runnable lesson at a time.

## Coming from another language

If you already know Rust, Go, Python, Kotlin, or F#, the
[migration guides](../migration/rust.md) map what you know onto Gossamer.
Read them alongside these pages.
