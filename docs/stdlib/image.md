# `std::image`

Status: experimental

RGBA8 images as values, with PNG, JPEG, and GIF decoding, PNG and JPEG encoding, and Lanczos-3 resizing, all under one pixel limit.

## Items

| Item | Signature | Description |
|---|---|---|
| `Image` | `type Image` | An image: its size and RGBA8 pixels, row by row, copied and shared like any value. `Image::new(width, height)?` (transparent), `Image::filled(width, height, color)?`, and `Image::from_rgba(width, height, pixels)?` build one; `width()`, `height()`, `pixels()`, `pixel(x, y)` (an `Option<Rgba>`), `set_pixel(x, y, color)` (panics outside the image), `resize(width, height)?` (Lanczos-3 on premultiplied alpha), `encode_png()?`, and `encode_jpeg(quality: 90)?` (1 through 100; alpha drawn over black) work on it. |
| `Rgba` | `type Rgba` | One pixel's colour: `Rgba { r, g, b, a }`, each a `u8`. |
| `decode` | `fn decode(bytes: Vec<u8>) -> Result<image::Image, errors::Error>` | `decode(bytes) -> Result<Image, errors::Error>`: a PNG, JPEG, or GIF (a GIF's first frame, on its logical screen). The error names what failed: bytes of no known format, the codec's message, or a size past the pixel limit, checked before the pixels are allocated. |
| `set_max_pixels` | `fn set_max_pixels(limit: i64) -> Result<(), errors::Error>` | `set_max_pixels(limit) -> Result<(), errors::Error>`: the most pixels a decoded or built image may hold, 178 956 970 unless set (Pillow's threshold), so a small file claiming a huge image is refused instead of filling memory. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

## Handle API and codec behavior

`new`, `filled`, and `decode_base64` return opaque nonzero `i64` image
handles. Pixels are packed `0xRRGGBBAA`; `pixel` returns `-1` out of bounds,
and `set_pixel` returns `false` out of bounds. Invalid dimensions and malformed
or unsupported base64 input return handle `0` without panicking.

`encode_png_base64` is lossless for RGBA8. `encode_jpeg_base64` accepts quality
`1..=100`; JPEG composites alpha against black and returns opaque decoded
pixels. The API has VM, forced-Cranelift-JIT, and LLVM-native output parity,
with malformed-input coverage in `image_png_jpeg_round_trip_and_invalid_input_match_native`.

See `examples/image_png_jpeg.gos` and `benchmarks/perf/image_png_jpeg.gos` for
consumer and benchmark workloads.
