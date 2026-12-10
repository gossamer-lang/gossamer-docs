# Testing

## Writing a test

Put tests in a `mod tests` block at the bottom of the file they test, marked
`#[cfg(test)]` so they stay out of normal builds. Mark each test function with
`#[test]`:

```gossamer
pub fn area(width: i64, height: i64) -> i64 {
    width * height
}

#[cfg(test)]
mod tests {
    use super::area

    #[test]
    fn area_multiplies_the_sides() {
        assert_eq(area(2, 3), 6)
    }

    #[test]
    fn square_area_is_side_squared() {
        assert(area(4, 4) == 16, "a 4 by 4 square")
    }
}
```

`assert(condition)` fails the test when the condition is false.
`assert_eq(actual, expected)` fails when the two differ and shows both
values. Both take an optional message as a last argument.

Name a test for the behavior it checks, so a failure explains itself.

## Running tests

```sh
gos test
```

Inside a project, `gos test` finds every test under `src/`. Pass a file or
directory to test only that, and `--run PATTERN` to run only tests whose names
match:

```sh
gos test src/geometry.gos
gos test --run area
```

`gos test --native` runs the same tests, doc tests included, as native
executables built like `gos build` builds them. That tests the code you ship,
not just the code `gos run` runs.

```
  PASS area_multiplies_the_sides (1 assertion, 3ms)
  PASS square_area_is_side_squared (1 assertion, 3ms)
test: 2 passed, 0 failed, 2 assertion(s), ...
```

A test must check something. One that makes no assertion fails, unless it
returns a `Result` and reaches `Ok`:

<!-- fragment -->
```gossamer
#[test]
fn config_loads() -> Result<(), errors::Error> {
    let text = fs::read_to_string("testdata/config.json")?
    let config = json::decode::<Config>(text)?
    assert_eq(config.port, 8080)
    Ok(())
}
```

`?` works inside such a test, which keeps tests that read files short.

## Examples in comments

A fenced code block in the comment above an item runs as a test too:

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

The example in your documentation stays correct, because `gos test` fails
when it breaks.

## Integration tests

Tests that use your project from the outside, the way another project would,
go in a `tests/` directory beside `src/`. `gos test tests/` runs them.

## Benchmarks

Mark a function with `#[bench]` and run `gos bench` to time it.

[`std::testing`](../stdlib/testing.md) has `check`, `check_eq`, and `check_ok`,
which report a failure as an `Err` instead of stopping the test.
