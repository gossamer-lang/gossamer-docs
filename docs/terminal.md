# Terminal programs

`std::term` tells whether a program talks to a terminal, how large the
terminal is, and switches it to raw mode for an editor or a game.
`std::process` runs other programs, and `std::os::signal` delivers signals.

## Is this a terminal?

Write colour and progress bars only to a terminal. Piped into a file or
another program, write plain lines:

<!-- output: plain -->
```gossamer
use std::term

fn main() {
    if term::is_terminal(term::STDOUT) {
        println("\u{1b}[1mbold\u{1b}[0m")
    } else {
        println("plain")
    }
}
```

`term::size()` answers `(columns, rows)`. To fit text in a column, measure it
with `unicode::str_width(s)`, which counts a wide character such as `中` as
two columns, not with `s.len()`.

## Passwords

`term::read_password(prompt)` writes the prompt to standard error and reads
one line without echoing it:

```gossamer
use std::{errors, term}

fn main() -> Result<(), errors::Error> {
    let secret = term::read_password("Password: ")?
    println(f"read {secret.len()} characters")
    Ok(())
}
```

## Raw mode

In raw mode, each key arrives as soon as it is pressed, without echo or line
editing. `term::enter_raw()` answers a `RawMode`; `restore()` puts the
terminal back, and the program also restores it when it ends by any path, a
panic included. `term::read_input(timeout_ms)` answers the bytes typed within
the timeout:

```gossamer
use std::{errors, term}

fn main() -> Result<(), errors::Error> {
    let mode = term::enter_raw()?
    print("press any key (q quits)\r\n")
    loop {
        let keys = term::read_input(100)?
        if keys.contains(b'q') {
            break
        }
        if !keys.is_empty() {
            print(f"{keys}\r\n")
        }
    }
    mode.restore()
    Ok(())
}
```

Raw mode also stops the terminal turning `\n` into a new line at the left
edge, so print `\r\n`. `term::resized()` reports whether the window changed
size since the last call; `signal::on(signal::SIGWINCH)` wakes a goroutine
when it does. When standard input is a pipe, open `/dev/tty` with
`fs::File::open` and pass the file to these functions to reach the terminal.

## Cleanup at exit

`runtime::at_exit(f)` runs `f` when the program ends, whether `main`
returns, `process::exit` is called, or a panic ends it, so a program that
hides the cursor or switches to the alternate screen can always switch back:

<!-- output: working\nshow cursor -->
```gossamer
use std::runtime

fn main() {
    runtime::at_exit(|| println("show cursor"))
    println("working")
}
```

## Running other programs

`process::run(program, args)` runs a program without a shell and answers its
exit status and output. `Command` sets its environment, directory, and
pipes, and `process::look_path(name)` finds a program on the `PATH`:

```gossamer
use {std::{errors, process}, std::process::{Command, Stdio}}

fn main() -> Result<(), errors::Error> {
    let Some(git) = process::look_path("git") else {
        eprintln("git is not installed")
        process::exit(1)
    }
    let out = Command::new(git).arg("--version").stdout(Stdio::Piped).output()?
    print(out.stdout)
    Ok(())
}
```

`process::run_inherit` gives the child the terminal itself, which an editor
or a pager needs. `process::exec` replaces the current program with another.
To split a command line the way a shell does, use `strings::shell_split`,
and quote an argument for a shell with `strings::shell_quote`.

## Arguments

`env::args()` answers the arguments after the program name. `std::flag`
parses options:

```gossamer
use std::{env, errors, flag}

fn main() -> Result<(), errors::Error> {
    let mut flags = flag::Set::new("greet")
    let name = flags.string("name", "world", "who to greet")
    let loud = flags.bool("loud", false, "shout")
    let rest = flags.parse(env::args())?
    let line = f"hello, {*name} ({rest.len()} more arguments)"
    println(if *loud { line.to_uppercase() } else { line })
    Ok(())
}
```

Each definition answers a cell that holds the flag's value once `parse` has
run; read it with `*`. `parse` answers the arguments that are not flags, and
`--help` prints every flag with its description.
