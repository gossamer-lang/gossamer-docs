# `std::strings`

Status: experimental

Shell words and byte offsets. Every other text operation is a `String` method, such as `s.trim()` or `s.strip_prefix(p)`.

## Items

| Item | Signature | Description |
|---|---|---|
| `shell_split` | `fn shell_split(text: String) -> Result<Vec<String>, errors::Error>` | `shell_split(text) -> Result<Vec<String>, errors::Error>`: splits `text` into words as a POSIX shell does (Python's `shlex.split`): single and double quotes and backslashes; an unclosed quote is an error. |
| `shell_quote` | `fn shell_quote(word: String) -> String` | `shell_quote(word) -> String`: `word` quoted so a POSIX shell reads it back as one word (Python's `shlex.quote`). |
| `shell_join` | `fn shell_join(words: [String]) -> String` | `shell_join(words) -> String`: the words quoted and joined with spaces, a command line a shell splits back into `words`. |
| `byte_find` | `fn byte_find(text: String, needle: String | char) -> Option<i64>` | Byte offset of the first match, in the unit `substring`, `slice`, and `byte_at` take; `find` answers a scalar index instead. |
| `byte_rfind` | `fn byte_rfind(text: String, needle: String | char) -> Option<i64>` | Byte offset of the last match. |
| `byte_offset` | `fn byte_offset(text: String, char_index: i64) -> Option<i64>` | `byte_offset(text, char_index) -> Option<i64>`: where a scalar index (a `find` answer) starts in bytes; one past the last scalar answers the byte length. |
| `char_index` | `fn char_index(text: String, byte_offset: i64) -> Option<i64>` | `char_index(text, byte_offset) -> Option<i64>`: the scalar index starting at a byte offset, or `None` inside a scalar or past the end. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
