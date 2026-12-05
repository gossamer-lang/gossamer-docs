# `std::http::multipart`

Status: experimental

RFC 7578 multipart/form-data parser.

## Items

| Item | Signature | Description |
|---|---|---|
| `Part` | `type Part` | One field or file entry from a multipart body. |
| `parse` | `fn parse(body: [u8], boundary: String) -> Vec<http::multipart::Part>` | `parse(body: [u8], boundary: String) -> Vec<Part>` - the parts of a multipart body, each with its `name`, `filename`, `content_type`, and `content`. |
| `boundary` | `fn boundary(content_type: String) -> String` | `boundary(content_type: String) -> String` - the boundary a multipart Content-Type header names, for `parse`. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
