# `std::http::cookie`

Status: experimental

RFC 6265 Cookie header parsing and Set-Cookie values.

## Items

| Item | Signature | Description |
|---|---|---|
| `parse_cookie_header` | `fn parse_cookie_header(header: String) -> Vec<(String, String)>` | `parse_cookie_header(header: String) -> Vec<(String, String)>` - the (name, value) pairs of a Cookie request header. |
| `serialize` | `fn serialize(name: String, value: String) -> String` | `serialize(name: String, value: String) -> String` - the Set-Cookie header value for one cookie. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
