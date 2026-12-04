# `lang::const`

Status: experimental

Compile-time constant binding. Integer initializers evaluate in their declared type at every step, so an overflow, a division by zero, or an out-of-range shift is GT0134, and a constant index past a fixed array's end is GT0133.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`const NAME: Type = value` declares a value the compiler computes once. The
type is required, and the value must be known while compiling: literals,
other constants, arithmetic on them, and [`comptime`](comptime.md) blocks.

<!-- output: 86400 -->
```gossamer
const SECONDS_PER_DAY: i64 = 24 * 60 * 60

fn main() {
    println(SECONDS_PER_DAY)
}
```

Name constants in `SCREAMING_SNAKE_CASE`. A constant used as a pattern
matches that value.
