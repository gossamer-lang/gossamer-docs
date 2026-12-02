# Install

Gossamer is pre-release. For now you build `gos` from source.

## Build from source

You need [Rust](https://rustup.rs) and a C linker (`cc`, `gcc`, or `clang`).
The repository pins its Rust version, and `rustup` installs it on the first
build.

```sh
git clone https://github.com/gossamer-lang/gossamer
cd gossamer
cargo build --workspace --release
```

`target/release/gos` is the whole toolchain in one file. Copy it onto your
`PATH`:

```sh
install -m 0755 target/release/gos /usr/local/bin/gos
gos --version
```

On macOS, re-sign the binary after you move it, or the system kills it at
launch with `Killed: 9`:

```sh
codesign --force --sign - /usr/local/bin/gos
```

## Run your first program

Save this as `hello.gos`:

<!-- output: hello, world -->
```gossamer
println("hello, world")
```

and run it:

```sh
gos run hello.gos
```

For anything bigger than one file, start a project:

```sh
gos new example.com/hello --path hello
cd hello
gos run
```

You should see `hello from hello`. Next, read
[Learn Gossamer](learn/index.md).

## Native builds need LLVM

`gos run`, `gos test`, and the REPL need only `gos`. `gos build` also needs
LLVM 18 or newer (`opt`, `llc`, and `clang`):

```sh
sudo apt-get install -y llvm clang    # Debian, Ubuntu
brew install llvm@22                  # macOS
sudo port install llvm-22             # macOS, MacPorts
pkg install llvm22                    # FreeBSD
pacman -S mingw-w64-x86_64-llvm       # Windows, from MSYS2
```

`gos env` shows which LLVM tools `gos` found. It looks in this order:

1. `GOS_LLVM_OPT`, `GOS_LLC`, and `GOS_LLVM_CLANG`, each the full path of one
   tool.
2. An LLVM bundled next to `gos`, in `llvm/bin/` or `lib/gossamer/llvm/bin/`.
3. The host's LLVM, newest first, from `opt-22` down to `opt-18`, then `opt`.

## Platforms

`gos` runs on Linux (x86_64 and aarch64, including Raspberry Pi OS 64-bit),
macOS on Apple silicon, Windows x86_64, and FreeBSD x86_64. Each of these is
tested on every tier: the bytecode VM, the JIT, and native builds.
Statically linked Linux musl binaries are also supported. See
[Supported targets](supported_targets.md) for the full list.

To build for the musl targets, rebuild `gos` with the `musl` feature:

```sh
cargo build --workspace --release -p gossamer-driver --features musl
```

## Editor support

Plugins for VS Code, Vim, Neovim, Helix, Emacs, Sublime Text, and Zed live in
[gossamer-editor-support](https://github.com/gossamer-lang/gossamer-editor-support).
Each one uses `gos lsp` for errors, hover, completion, go to definition, and
rename.
