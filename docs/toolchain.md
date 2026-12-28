# Toolchain

`gos` is the whole toolchain: compiler, runner, formatter, linter, test
runner, package manager, REPL, and language server. Run `gos help COMMAND` for
every option of a command.

## Running and building

| Command | What it does |
|---|---|
| `gos run [FILE] [ARGS]` | Run on the bytecode VM, which compiles hot code with a JIT |
| `gos run --native [FILE]` | Run the native binary `gos build` makes, rebuilding as needed |
| `gos build [FILE]` | Build a native binary with LLVM |
| `gos build --release` | Build an optimized binary |
| `gos check [FILE]` | Type-check without running; `--fix` applies suggested fixes |
| `gos watch [PATH]` | Restart a development service when its source changes |
| `gos -e 'CODE'` | Run a one-line program |
| `gos parse FILE` | Print the syntax tree |

With no file, each command uses the project you are in. See
[Running programs](running.md) for how the three ways of running compare.

### Build options

| Option | Effect |
|---|---|
| `--release` | Full optimization |
| `--target TRIPLE` | Build for another target; see [Supported targets](supported_targets.md) |
| `-g` | Keep debug information and the full symbol table |
| `--frame-pointers` | Link a runtime built with frame pointers, so profiles follow stacks into it |
| `--size-report` | Show what takes up space in the binary |
| `--uniqueness-report` | Show the copies and reference counts the compiler removed |
| `--pgo-collect FILE` / `--pgo-profile FILE` | Build for, or with, profile-guided optimization |

`GOS_SYMBOL_ORDER=FILE` lists functions, hottest first, for a Linux or macOS
build to lay out together, so startup touches fewer pages.

`gos check` caches its results, so a second run over unchanged files is
instant. `GOS_NO_CACHE=1` turns the cache off.

## Code quality

| Command | What it does |
|---|---|
| `gos fmt [--check] [PATH]` | Format code the one standard way |
| `gos lint [--fix] [--deny-warnings] [PATH]` | Run the [lints](toolchain/lints.md) |
| `gos lint --explain NAME` | Explain one lint |
| `gos explain CODE` | Explain a diagnostic code, such as `GT0001` |
| `gos doc [FILE]` | List items and their docs; `--html OUT` writes a page |
| `gos fix [PATH]` | Apply source migrations between toolchain versions |

`gos fix --list` shows the available migrations. Three rewrites run only when
you name them with `--rewriter`: `impl-into-type-body` moves a type's
standalone `impl` blocks into its body, `type-body-into-impl` moves them back,
and `fields-take-literal-defaults` turns a value every literal repeats into
the field's default.

## Testing

| Command | What it does |
|---|---|
| `gos test [PATH]` | Run `#[test]` functions and examples in doc comments |
| `gos test --run PATTERN` | Run only matching tests |
| `gos test --native` | Run the tests as native executables, built like `gos build` |
| `gos test --race` | Report data races between goroutines |
| `gos test --fuzz` | Fuzz every `#[fuzz]` function |
| `gos test --format junit` | Write the results as JUnit XML for a CI system |
| `gos bench [PATH]` | Time `#[bench]` functions |

A test that makes no assertion fails, unless it returns a `Result` and reaches
`Ok`. `gos bench` reports nanoseconds per operation and tunes the iteration
count for each benchmark on its own. See [Testing](learn/testing.md).

## Projects and packages

| Command | What it does |
|---|---|
| `gos new ID [--path DIR]` | Create a project |
| `gos new ID --template KIND` | Create a `bin`, `lib`, `service`, `workspace`, or `binding` project |
| `gos init ID` | Write a `project.toml` in the current directory |
| `gos add SPEC` | Add a dependency, `name` or `name@version` |
| `gos remove ID` | Remove a dependency |
| `gos update` | Update dependencies within their version ranges |
| `gos tidy` | Drop unused dependencies and tidy `project.toml` |
| `gos fetch` | Download dependency sources into the cache |
| `gos vendor` | Copy dependency sources into `./vendor/` |
| `gos bindgen FILE` | Generate a Rust binding crate, or C declarations with `--c` |
| `gos audit` | Check dependencies against known advisories |

### Publishing

| Command | What it does |
|---|---|
| `gos publish [--dry-run]` | Sign and upload the project to a registry |
| `gos yank` | Withdraw a published version |
| `gos login` / `gos logout` | Save or remove a registry token |
| `gos owner` | Manage who may publish a project |
| `gos keygen` | Create a signing key |
| `gos registry serve` | Run a registry from a directory |

See [Writing libraries](libraries.md).

## Caches

| Command | What it does |
|---|---|
| `gos cache` | Show the caches and their sizes |
| `gos cache --prune` | Remove old entries; `--scope all` includes the shared caches |
| `gos cache --clear` | Empty the caches |
| `gos clean` | Remove the front-end and IR caches; `--all` removes more |

Build commands trim the shared caches in the background once a day. A trim
removes entries unused for 30 days and the least recently used ones past
20 GiB, and never touches a directory a running build is using.
`GOS_CACHE_TRIM`, `GOS_CACHE_MAX_AGE_DAYS`, and `GOS_CACHE_MAX_BYTES` change
those limits.

## Serving files

`gos serve [DIR]` serves a directory over HTTP, like `python -m http.server`:

```sh
gos serve                     # the current directory at http://127.0.0.1:8000/
gos serve site --port 3000    # ./site on port 3000
gos serve --bind 0.0.0.0      # reachable from other machines
```

A directory's `index.html` is its page; a directory without one is listed. It
has no TLS and no access control, so use it for development only. In
production, serve files from your program with `http::static_files`.

## Other commands

| Command | What it does |
|---|---|
| `gos env` | Show the toolchain's setup, including the LLVM tools it found |
| `gos feature-status` | Show which features are stable and which are experimental |
| `gos completion SHELL` | Print a shell completion script |
| `gos skill-prompt` | Print the skill card for AI models |

## REPL

`gos`, or `gos repl`, starts an interactive session. Declarations and `let`
bindings persist from one input to the next. Tab completes names, paths, and
methods, and Enter keeps reading until the braces close.

| Command | What it does |
|---|---|
| `%help` | List commands |
| `%info NAME` (`%i`) | Show a type, function, or module; `*` matches patterns, as in `%i *trim*` |
| `%explain NAME` (`%e`) | Show a binding's type and methods; `--details` adds examples |
| `%bindings` (`%b`) | List bindings |
| `%declarations` (`%d`) | List declarations |
| `%history` (`%h`) | Show input history |
| `%drop NAME` | Remove a binding or declaration |
| `%reset` (`%r`) | Clear everything |
| `%quit` (`%q`) | Exit; Ctrl-D works too |

## Editors

`gos lsp` is a language server. Editors start it for you; plugins for VS Code,
Vim, Neovim, Helix, Emacs, Sublime Text, and Zed live in
[gossamer-editor-support](https://github.com/gossamer-lang/gossamer-editor-support).

It analyzes the whole project, including files you have not opened, and
provides errors as you type, hover, signature help, go to definition, find
references, rename, completion, symbol search, inlay type hints, semantic
highlighting, formatting, and quick fixes.

## AI agents

`gos mcp` is a [Model Context Protocol](https://modelcontextprotocol.io)
server that lets AI coding agents use the toolchain directly. Add it to
Claude Code with:

```sh
claude mcp add gossamer -- gos mcp
```

or to any MCP client with:

```json
{ "mcpServers": { "gossamer": { "command": "gos", "args": ["mcp"] } } }
```

| Tool | What it does |
|---|---|
| `check`, `lint`, `fix` | Report problems and apply fixes |
| `execute`, `build`, `test` | Run programs and tests, with a time limit |
| `fmt`, `doc`, `explain` | Format code, list items, explain a diagnostic |
| `hover`, `definition`, `references`, `workspace_symbols` | Navigate code |
| `audit`, `feature_status` | Check dependencies and feature stability |

`check`, `execute`, `fmt`, `doc`, `lint`, and `fix` accept source text in
place of a file path. The server also offers the
[skill card](https://github.com/gossamer-lang/gossamer/blob/main/SKILL.md),
a summary of idiomatic Gossamer for models, which `gos skill-prompt` prints.
