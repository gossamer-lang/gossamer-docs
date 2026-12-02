# Running programs

## The everyday commands

| Command | What it does |
|---|---|
| `gos run file.gos` | Run a file at once on the VM |
| `gos run` | Run the project you are in |
| `gos run --native file.gos` | Build a native binary and run it |
| `gos build` | Build a native binary |
| `gos build --release` | Build an optimized native binary |
| `gos check file.gos` | Type-check without running |
| `gos test` | Run the tests |
| `gos fmt file.gos` | Format the code |
| `gos lint .` | Run the linter |
| `gos` | Start the REPL |
| `gos -e 'println(1 + 2)'` | Run a one-line program |

Arguments after the file go to your program unchanged, including ones that
look like options. Put options for `gos run` before the file.

[Toolchain](toolchain.md) lists every command and option.

## Three ways to run the same code

| | Starts | Speed | Use it for |
|---|---|---|---|
| `gos run` | At once | VM, with a JIT for hot code | Editing and rerunning |
| `gos run --native` | After a build | Native | Programs that must run fast while you develop, such as GUIs |
| `gos build --release` | You ship the file | Fully optimized native | Releases |

A program prints the same output on all three. You can develop on the VM and
ship the native binary without surprises.

### How --native builds

`gos run --native` keeps its builds up to date in the background:

1. When a release build of the current code exists, it starts that.
2. Otherwise it builds a debug binary, rebuilding only the modules you
   changed, and starts it.
3. It then builds the release binary in the background for the next run.

Build errors print and the program does not start. Build warnings go to
`build.log` beside the binary. Builds live in `.gos-cache/run/` inside a
project, or in your user cache for a file outside one. Compiled libraries are
shared across projects, so a library is compiled once per machine.
`gos cache` shows the cache, and `gos cache --prune --scope all` empties it.

Without LLVM installed, `gos run --native` prints a note and runs on the VM.

## Entry files

A project's program starts in `src/main.gos`, or the file `[project] entry`
names in `project.toml`.

An entry file may skip `fn main` and hold statements at the top level. They
become the body of `main`, so a one-line `println("hi")` file is a complete
program. See [Top-level statements](language/top_level_statements.md).

## Restarting a service on change

`gos watch` runs a project and restarts it when you save. It checks each edit
first, so a broken edit leaves the last working version running. It stops the
old process, waits for its port to free up, and starts the new one. In-memory
state and open connections do not survive a restart, so use it for
development only.

## Environment variables

| Variable | Effect |
|---|---|
| `NO_COLOR`, `CLICOLOR_FORCE` | Turn colored output off or on |
| `GOS_CACHE_TRIM` | How often to trim build caches: `never`, `always`, or an interval like `12h` (daily by default) |
| `GOS_CACHE_MAX_BYTES`, `GOS_CACHE_MAX_AGE_DAYS` | What a trim keeps |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | The command failed, such as a compile error |
| 2 | Bad command-line arguments |
| 101 | The program panicked |
