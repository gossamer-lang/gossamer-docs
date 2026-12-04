# `lang::cfg`

Status: experimental

Conditional compilation attribute, resolved for the target a build produces (`gos build --target`, `gos check --target`) rather than the host; `feature = "name"` reads the declaring package's `[features]`, and `#[cfg]` applies to a `use` too.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`#[cfg(...)]` keeps an item, or a `use`, only when its condition holds for
the target being built:

```gossamer
#[cfg(target_os = "windows")]
fn config_dir() -> String { "AppData" }

#[cfg(not(target_os = "windows"))]
fn config_dir() -> String { ".config" }

fn main() {
    println(config_dir())
}
```

| Condition | True when |
|---|---|
| `target_os = "linux"` | Building for that operating system |
| `target_arch = "aarch64"` | Building for that CPU architecture |
| `unix`, `windows` | Building for that platform family |
| `test` | Running under `gos test` |
| `feature = "name"` | The package's feature is enabled |
| `all(..)`, `any(..)`, `not(..)` | Combinations of the above |

Conditions describe the target, so `gos build --target` and
`gos check --target` see the declarations of that platform.
