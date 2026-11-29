# `std::os`

Status: experimental

Operating-system identity.

## Items

| Item | Signature | Description |
|---|---|---|
| `family` | `fn family() -> String` | Returns "unix" or "windows" for the running OS family. |
| `arch` | `fn arch() -> String` | Returns the target CPU architecture (e.g. "x86_64"). |
| `hostname` | `fn hostname() -> Result<String, errors::Error>` | `hostname() -> Result<String, errors::Error>`: the machine's host name, as Go's `os.Hostname`. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
