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

Each part's `content` is the exact bytes the body carried between its headers
and the next boundary: a file part keeps every byte, NUL and bytes above 127
included, on every tier. Read text fields with `String::from_utf8(part.content)`
and keep file parts as bytes.

<!-- output: file a.bin #[0, 255, 128, 10] -->
```gossamer
use std::http::multipart

fn main() {
    let mut body: Vec<u8> = "--XX\r\nContent-Disposition: form-data; name=\"file\"; filename=\"a.bin\"\r\nContent-Type: application/octet-stream\r\n\r\n".bytes()
    body.extend(#[0u8, 255u8, 128u8, 10u8])
    body.extend("\r\n--XX--\r\n".bytes())
    let parts = multipart::parse(body, multipart::boundary("multipart/form-data; boundary=XX"))
    println(f"{parts[0].name} {parts[0].filename} {parts[0].content}")
}
```

In a handler, parse `r.raw_body`, the request's exact bytes, with the boundary
of its `content-type` header: `multipart::parse(r.raw_body, multipart::boundary(r.header_value("content-type")))`.
