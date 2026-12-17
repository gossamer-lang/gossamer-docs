# Learn Gossamer

These pages teach the language in order. Each one builds on the pages
before it, so read them top to bottom the first time through.

<div class="gos-steps-wrap" markdown>
<ol class="gos-steps" markdown>
<li markdown="span">[Values and variables](basics.md)<span>`let`, numbers, text, booleans, constants</span></li>
<li markdown="span">[Control flow](control_flow.md)<span>`if`, `while`, `for`, `loop`, `match`, `break`, `defer`</span></li>
<li markdown="span">[Functions](functions.md)<span>Parameters, return values, named arguments, closures, <code>&#124;&gt;</code></span></li>
<li markdown="span">[Strings](strings.md)<span>`f"..."` strings, format specs, text methods</span></li>
<li markdown="span">[Collections](collections.md)<span>`Vec`, arrays, maps, sets, iteration, sorting</span></li>
<li markdown="span">[Structs and enums](structs_enums.md)<span>Your own types, methods, tuples</span></li>
<li markdown="span">[Pattern matching](patterns.md)<span>`match`, destructuring, `if let`, `let ... else`</span></li>
<li markdown="span">[Traits and generics](traits_generics.md)<span>Shared behavior, type parameters, operators</span></li>
<li markdown="span">[Errors](errors.md)<span>`Option`, `Result`, `?`, panics</span></li>
<li markdown="span">[Modules and projects](modules.md)<span>Files, `use`, `pub`, `project.toml`, dependencies</span></li>
<li markdown="span">[Values and memory](memory.md)<span>How values copy, `&mut`, cleanup, weak references, arenas</span></li>
<li markdown="span">[Concurrency](concurrency.md)<span>Goroutines, `cohort`, channels, shared state</span></li>
<li markdown="span">[Testing](testing.md)<span>`#[test]`, assertions, `gos test`</span></li>
<li markdown="span">[Going further](going_further.md)<span>Compile-time code, C and Rust, SIMD</span></li>
</ol>
</div>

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

If you already know Rust, C++, Python, TypeScript, Go, Java, Kotlin, or C#,
the [migration guides](../migration/rust.md) map what you know onto Gossamer.
Read them alongside these pages.
