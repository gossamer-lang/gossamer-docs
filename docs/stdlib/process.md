# `std::process`

Status: experimental

Process control and child processes.

## Items

| Item | Signature | Description |
|---|---|---|
| `Command` | `type Command` | Builder for a child process: `Command::new(program)` then `arg` / `args`, `env` / `env_remove` / `env_clear`, `dir`, `stdin` / `stdout` / `stderr` (a `Stdio`), `new_process_group`, and on POSIX `new_session` and `controlling_terminal(fd)`; `spawn() -> Result<Child, errors::Error>`, `output() -> Result<Output, errors::Error>` (stdout and stderr read at once, so neither pipe stalls the child), and `status() -> Result<i64, errors::Error>`. Rust's `std::process::Command`, Go's `exec.Cmd`. |
| `Stdio` | `type Stdio` | Where a child's standard stream goes: `Stdio::Inherit` (this process's), `Stdio::Null`, `Stdio::Piped` (read or written through the `Child`), or `Stdio::File(f)` for an open `fs::File`. |
| `Child` | `type Child` | A running child: `id`, `write_stdin` / `write_stdin_bytes` / `close_stdin`, `read_line` / `read_stdout` / `read_stderr` and the `read_stdout_line` / `read_stderr_line` / `read_stdout_chunk(max)` / `read_stderr_chunk(max)` forms (each stream may be drained from its own goroutine), `wait`, `wait_timeout(ms)`, `kill`, and on POSIX `signal(sig)` and `kill_group(sig)` for a child started in its own process group or session. A child that has ended answers 128 plus the signal number when a signal ended it. |
| `run` | `fn run(program: String, args: Vec<String>) -> Result<process::Output, errors::Error>` | One-shot: runs a program with args, captures stdout/stderr plus the exit code. |
| `run_in` | `fn run_in(program: String, args: Vec<String>, dir: String, env: Vec<(String, String)>) -> Result<process::Output, errors::Error>` | run_in(program, args, dir, env): the same one-shot run with the child's working directory and environment supplied. An empty dir inherits the caller's; the env pairs override the inherited environment rather than replacing it, so a caller sets the two variables it cares about without restating PATH. |
| `look_path` | `fn look_path(name: String) -> Option<String>` | `look_path(name) -> Option<String>`: the file a program name resolves to, as Go's `exec.LookPath` and Python's `shutil.which` answer it. A name holding a path separator is checked as written; any other is searched for in each `PATH` directory in order, skipping empty entries. Unix requires a file this process may execute; Windows tries each `PATHEXT` extension (`.COM;.EXE;.BAT;.CMD` when unset), after the name as written when it has an extension. `None` when nothing matches. |
| `exec` | `fn exec(program: String, args: Vec<String>) -> Result<(), errors::Error>` | `exec(program, args) -> Result<(), errors::Error>`: hands this process to the program, found on `PATH`, and answers only when it cannot be started. On Unix the process image is replaced (`execvp`): the process id, the parent, the streams, and the signals sent to the process pass to the program. Windows runs the program on this process's streams and ends this process with its exit code. Buffered output is written first; pending `defer`s and exit hooks do not run. Go's `syscall.Exec`, Python's `os.execvp`. |
| `run_inherit` | `fn run_inherit(program: String, args: Vec<String>) -> Result<i64, errors::Error>` | `run_inherit(program, args) -> Result<i64, errors::Error>`: runs the program on this process's own standard input, output, and error - a terminal included - and answers its exit code once it ends (128 plus the signal number for one a signal ended on Unix). The goroutine parks meanwhile. Go's `exec.Cmd.Run` with `os.Stdin`, `os.Stdout`, and `os.Stderr` attached. |
| `spawn` | `fn spawn(program: String, args: Vec<String>) -> Result<i64, errors::Error>` | Spawns a child process and returns its PID. |
| `spawn_piped` | `fn spawn_piped(program: String, args: Vec<String>) -> Result<process::Child, errors::Error>` | Spawns a child with piped stdin/stdout; returns Result<Child, errors::Error>. The Child's write_stdin / close_stdin / read_line / read_stdout / wait / kill methods drive it interactively. |
| `kill` | `fn kill(pid: i64) -> bool` | Sends SIGKILL (or equivalent) to a Child. |
| `exit` | `fn exit(code: i64) -> !` | Ends the process with the given status code after unwinding the calling goroutine, so the deferred expressions pending in each of its frames run first; `abort()` ends it at once. |
| `id` | `fn id() -> i64` | Returns the current process ID. |
| `abort` | `fn abort() -> !` | Aborts the current process without unwinding. |
| `signal` | `fn signal(pid: i64, signum: i64) -> bool` | Sends a signal to a process by PID (POSIX). |
| `kill_group` | `fn kill_group(pid: i64) -> bool` | Sends a signal to a process group (POSIX). |
| `wait_timeout` | `fn wait_timeout(pid: i64, ms: i64) -> i64` | Waits for a child with a timeout (POSIX). |
| `pipeline_run` | `fn pipeline_run(commands: Vec<String>) -> Result<process::Output, errors::Error>` | Runs a shell-tokenised pipeline and returns captured stdout/stderr plus the final exit code. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
