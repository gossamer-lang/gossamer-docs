# `std::html`

Status: experimental

HTML escaping, and parsing into a document tree, CSS selection, and tokens.

## Items

| Item | Signature | Description |
|---|---|---|
| `escape` | `fn escape(text: String) -> String` | Escapes HTML metacharacters (, <, >, ", '). |
| `unescape` | `fn unescape(text: String) -> String` | Resolves HTML entities back to their characters. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
