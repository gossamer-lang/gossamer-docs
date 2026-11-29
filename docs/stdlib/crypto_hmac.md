# `std::crypto::hmac`

Status: experimental

HMAC-SHA-256 keyed MACs.

## Items

| Item | Signature | Description |
|---|---|---|
| `sha256_mac` | `fn sha256_mac(key: Vec<u8>, message: Vec<u8>) -> Vec<u8>` | HMAC-SHA-256 over a message. |
| `sha256_hex` | `fn sha256_hex(key: Vec<u8>, message: Vec<u8>) -> String` | HMAC-SHA-256 over a message, hex-encoded. |
| `sha384_mac` | `fn sha384_mac(key: Vec<u8>, message: Vec<u8>) -> Vec<u8>` | `sha384_mac(key, message) -> Vec<u8>`: the 48-byte HMAC-SHA-384 of a message. Check a tag with `verify_sha384`, which compares in constant time, not with `==`. |
| `sha384_hex` | `fn sha384_hex(key: Vec<u8>, message: Vec<u8>) -> String` | `sha384_hex(key, message) -> String`: the HMAC-SHA-384 as lowercase hex. |
| `sha512_mac` | `fn sha512_mac(key: Vec<u8>, message: Vec<u8>) -> Vec<u8>` | `sha512_mac(key, message) -> Vec<u8>`: the 64-byte HMAC-SHA-512 of a message. Check a tag with `verify_sha512`, which compares in constant time, not with `==`. |
| `sha512_hex` | `fn sha512_hex(key: Vec<u8>, message: Vec<u8>) -> String` | `sha512_hex(key, message) -> String`: the HMAC-SHA-512 as lowercase hex. |
| `sha3_256_mac` | `fn sha3_256_mac(key: Vec<u8>, message: Vec<u8>) -> Vec<u8>` | `sha3_256_mac(key, message) -> Vec<u8>`: the 32-byte HMAC-SHA3-256 of a message. Check a tag with `verify_sha3_256`, which compares in constant time, not with `==`. |
| `sha3_256_hex` | `fn sha3_256_hex(key: Vec<u8>, message: Vec<u8>) -> String` | `sha3_256_hex(key, message) -> String`: the HMAC-SHA3-256 as lowercase hex. |
| `sha3_512_mac` | `fn sha3_512_mac(key: Vec<u8>, message: Vec<u8>) -> Vec<u8>` | `sha3_512_mac(key, message) -> Vec<u8>`: the 64-byte HMAC-SHA3-512 of a message. Check a tag with `verify_sha3_512`, which compares in constant time, not with `==`. |
| `sha3_512_hex` | `fn sha3_512_hex(key: Vec<u8>, message: Vec<u8>) -> String` | `sha3_512_hex(key, message) -> String`: the HMAC-SHA3-512 as lowercase hex. |
| `verify_sha256` | `fn verify_sha256(key: Vec<u8>, message: Vec<u8>, tag: Vec<u8>) -> bool` | `verify_sha256(key, message, tag) -> bool`: whether `tag` is the HMAC of the message, compared in constant time so the comparison reveals nothing about a forged tag. |
| `verify_sha384` | `fn verify_sha384(key: Vec<u8>, message: Vec<u8>, tag: Vec<u8>) -> bool` | `verify_sha384(key, message, tag) -> bool`: whether `tag` is the HMAC of the message, compared in constant time so the comparison reveals nothing about a forged tag. |
| `verify_sha512` | `fn verify_sha512(key: Vec<u8>, message: Vec<u8>, tag: Vec<u8>) -> bool` | `verify_sha512(key, message, tag) -> bool`: whether `tag` is the HMAC of the message, compared in constant time so the comparison reveals nothing about a forged tag. |
| `verify_sha3_256` | `fn verify_sha3_256(key: Vec<u8>, message: Vec<u8>, tag: Vec<u8>) -> bool` | `verify_sha3_256(key, message, tag) -> bool`: whether `tag` is the HMAC of the message, compared in constant time so the comparison reveals nothing about a forged tag. |
| `verify_sha3_512` | `fn verify_sha3_512(key: Vec<u8>, message: Vec<u8>, tag: Vec<u8>) -> bool` | `verify_sha3_512(key, message, tag) -> bool`: whether `tag` is the HMAC of the message, compared in constant time so the comparison reveals nothing about a forged tag. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
