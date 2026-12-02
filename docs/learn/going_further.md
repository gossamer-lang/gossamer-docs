# Going further

You now know the core of the language. This page introduces the features you
will reach for less often, and points to where each one is covered in full.

## Running code while compiling

A `comptime fn` or `comptime { }` block runs while the program compiles. Its
result goes into the program as a constant:

<!-- output: 832040 -->
```gossamer
comptime fn fib(n: i64) -> i64 {
    if n < 2 { n } else { fib(n - 1) + fib(n - 2) }
}

const FIB_30: i64 = comptime { fib(30) }

fn main() {
    println(FIB_30)
}
```

`typeInfo::<T>()` lists a type's fields, so compile-time code can generate
per-field logic such as serializers. See [Comptime](../language/comptime.md).

## Code for one platform

`#[cfg(...)]` keeps an item only when building for a matching target:

```gossamer
#[cfg(target_os = "windows")]
fn config_dir() -> String { "AppData" }

#[cfg(not(target_os = "windows"))]
fn config_dir() -> String { ".config" }

fn main() {
    println(config_dir())
}
```

`#[cfg(feature = "name")]` does the same for features declared in
`project.toml`. See [cfg](../language/cfg.md).

## Calling C and Rust

`unsafe extern "C" { ... }` declares C functions, and `unsafe { }` calls them.
See [Foreign functions](../language/unsafe_extern.md).

A project can also include a Rust crate and call it like a Gossamer module.
See [Calling Rust](../rust_bindings.md).

## SIMD

`Simd<T, N>` holds a fixed number of numbers and does arithmetic on all of
them in one step, with the same results on every platform. See
[SIMD](../language/simd.md).

## Ways to run a program

`gos run` starts a program at once on the bytecode VM, which compiles hot
code as it runs. `gos build --release` makes an optimized native binary.
`gos run --native` runs that binary directly. Every program prints the same
output in all three, so you develop with one and ship the other. See
[Running programs](../running.md).

## Where to go next

- [Examples](../examples.md): complete programs.
- [Standard library](../stdlib/index.md): every module, with its functions
  and types.
- [Language reference](../language/index.md): one page per language
  feature, with the details these pages skip.
- [Toolchain](../toolchain.md): every `gos` command.
