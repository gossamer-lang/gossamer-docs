# `std::hash::adler32`

Adler-32 checksums. They catch accidental corruption; anyone can change data and its checksum together, so they prove nothing about tampering (use `crypto::hmac`).

## Items

| Item | Signature | Description |
|---|---|---|
| `checksum` | `fn checksum(data: Vec<u8>) -> u32` | Adler-32 checksum of a byte slice. |
| `checksum_string` | `fn checksum_string(text: String) -> u32` | Adler-32 checksum of a String. |
| `update` | `fn update(seed: u32, data: Vec<u8>) -> u32` | Continues an Adler-32 from a running value over more bytes. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
