# `lang::doctest`

Status: experimental

Fenced code in `//` doc comments runs under `gos test`.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

Gossamer documents an item with the `//` comments directly above it. A fenced
code block in those comments runs as a test under `gos test`:

<!-- fragment -->
```gossamer
// Area of a rectangle.
//
// ```
// assert_eq(geometry::area(2, 3), 6)
// ```
pub fn area(width: i64, height: i64) -> i64 {
    width * height
}
```

A fence with no language tag, or tagged `gos` or `gossamer`, runs. A fence
tagged with another language is skipped. See [Testing](../learn/testing.md).
