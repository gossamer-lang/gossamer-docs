# Modules and projects

## Starting a project

`gos new` creates a project:

```sh
gos new example.com/hello --path hello
cd hello
gos run
```

You get this layout:

```
hello/
├── project.toml
└── src/
    └── main.gos
```

`project.toml` names the project and lists its dependencies:

```toml
[project]
id = "example.com/hello"
version = "0.1.0"
gossamer-version = "^v0.87.0"

[dependencies]
```

The `id` is a domain-style name that makes the project unique. `gos run`,
`gos test`, and `gos build` find `project.toml` on their own when you run them
inside the project.

## A file is a module

Every `.gos` file under `src/` is a module named after the file. Add
`src/geometry.gos`:

<!-- fragment -->
```gossamer
// Area of a rectangle.
pub fn area(width: i64, height: i64) -> i64 {
    width * height
}

fn unit() -> i64 { 1 }
```

and use it from `src/main.gos`:

<!-- fragment -->
```gossamer
use geometry::area

fn main() {
    println(f"area: {area(3, 4)}")
}
```

There is no `mod` line to write. The file's place in `src/` declares the
module.

A directory with a `mod.gos` file is a module too, and the files inside it are
its submodules: `src/shapes/mod.gos` is `shapes`, and `src/shapes/circle.gos`
is `shapes::circle`.

## Visibility

Items are private to their module unless you mark them:

| Marker | Visible to |
|---|---|
| (none) | The module and the modules inside it |
| `pub(package)` | Every module in the same project |
| `pub` | Everyone, including projects that depend on yours |

In the example above, `main.gos` can call `area` but not `unit`. Fields and
methods take the same markers.

## use

`use` brings a name into scope. Name everything you use from another module:

<!-- fragment -->
```gossamer
use std::{env, fs}
use geometry::area
```

Group several imports in one `use` with braces. Standard library paths start
with `std::`. A few things need no import at all: `println`, `Option`,
`Result`, `Vec`, `String`, the collection types, and the other names in the
[prelude](../prelude.md).

From inside a module, `crate::` starts a path at the project root and
`super::` starts one level up.

## Dependencies

Add a dependency with `gos add`:

```sh
gos add example.org/textkit@1.2.0
```

That writes an entry under `[dependencies]`. Import it by its last name
segment: `use textkit`. A `-` in the name becomes `_`, so `pretty-print` is
`use pretty_print`.

A version like `1.2.0` pins that exact version. `^1.2.0` accepts it or any
later one.

## Libraries

A project with `src/lib.gos` instead of `src/main.gos` is a library. Other
projects depend on it and use its `pub` items. Create one with
`gos new example.com/textkit --template lib`.

[Writing libraries](../libraries.md) covers the full `project.toml`,
features, publishing, and registries.

Next: [Values and memory](memory.md).
