---
hide:
  - navigation
---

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

<div class="gos-cards gos-cards--3" markdown>
[**1. Install**<span>Build the `gos` toolchain and run your first program.</span>](install.md){ .gos-card data-section="get-started" }
[**2. Learn**<span>The language in order, from values and control flow to concurrency and testing.</span>](learn/index.md){ .gos-card data-section="learn" }
[**3. Build**<span>Complete example programs to read, run, and change.</span>](examples.md){ .gos-card data-section="get-started" }
</div>

Prefer to try it first? The [tour](https://gossamer-lang.org/tour/) and the
[playground](https://gossamer-lang.org/playground/) run in your browser.

## Coming from another language

Each guide maps what you know onto Gossamer:

<div class="gos-cards gos-cards--langs" markdown>
[**Rust**<span>Same syntax, no borrow checker.</span>](migration/rust.md){ .gos-card .gos-card--compact data-section="coming-from" }
[**C++**<span>RAII without the UB.</span>](migration/cpp.md){ .gos-card .gos-card--compact data-section="coming-from" }
[**Python**<span>Scripts with types and speed.</span>](migration/python.md){ .gos-card .gos-card--compact data-section="coming-from" }
[**TypeScript**<span>Unions become enums.</span>](migration/typescript.md){ .gos-card .gos-card--compact data-section="coming-from" }
[**Go**<span>Goroutines, plus enums and `?`.</span>](migration/go.md){ .gos-card .gos-card--compact data-section="coming-from" }
[**Java**<span>Classes become structs and traits.</span>](migration/java.md){ .gos-card .gos-card--compact data-section="coming-from" }
[**Kotlin**<span>Sealed classes become enums.</span>](migration/kotlin.md){ .gos-card .gos-card--compact data-section="coming-from" }
[**C#**<span>Records, LINQ, and Tasks.</span>](migration/csharp.md){ .gos-card .gos-card--compact data-section="coming-from" }
</div>

## Everything else

<div class="gos-cards gos-cards--2x2" markdown>
[**Guides**<span>Libraries, parallel code, calling C and Rust, debugging, deployment.</span>](libraries.md){ .gos-card data-section="guides" }
[**Reference**<span>Every language feature, the memory model, and the standard library.</span>](language/index.md){ .gos-card data-section="reference" }
[**Toolchain**<span>Every `gos` command, the lints, diagnostics, and targets.</span>](toolchain.md){ .gos-card data-section="toolchain" }
[**Ecosystem**<span>Libraries for desktop programs, the web, data and tracing.</span>](ecosystem/index.md){ .gos-card data-section="ecosystem" }
</div>

## Project links

- Source: [gossamer-lang/gossamer](https://github.com/gossamer-lang/gossamer)
- Language specification: [`SPEC.md`](https://github.com/gossamer-lang/gossamer/blob/main/SPEC.md)
- Security policy: [`SECURITY.md`](https://github.com/gossamer-lang/gossamer/blob/main/SECURITY.md)
- For AI assistants: [`SKILL.md`](https://github.com/gossamer-lang/gossamer/blob/main/SKILL.md)
  teaches a model to write idiomatic Gossamer. `gos skill-prompt` prints it.
