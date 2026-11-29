# `std::crypto::insecure`

Status: experimental

Legacy / broken hashes (MD5, SHA-1). Compat only - never use for new code.

## Items

| Item | Signature | Description |
|---|---|---|
| `md5` | `fn md5(data: Vec<u8>) -> Vec<u8>` | One-shot MD5. |
| `sha1` | `fn sha1(data: Vec<u8>) -> Vec<u8>` | One-shot SHA-1. |
| `md5_hex` | `fn md5_hex(data: Vec<u8>) -> String` | One-shot MD5, hex-encoded. |
| `sha1_hex` | `fn sha1_hex(data: Vec<u8>) -> String` | One-shot SHA-1, hex-encoded. |
| `hmac_sha1` | `fn hmac_sha1(key: Vec<u8>, message: Vec<u8>) -> Vec<u8>` | `hmac_sha1(key, message) -> Vec<u8>`: HMAC-SHA1, for TOTP (RFC 6238) and older APIs that require it. Check a tag with `verify_hmac_sha1`. |
| `hmac_sha1_hex` | `fn hmac_sha1_hex(key: Vec<u8>, message: Vec<u8>) -> String` | `hmac_sha1_hex(key, message) -> String`: HMAC-SHA1 as lowercase hex. |
| `verify_hmac_sha1` | `fn verify_hmac_sha1(key: Vec<u8>, message: Vec<u8>, tag: Vec<u8>) -> bool` | `verify_hmac_sha1(key, message, tag) -> bool`: whether `tag` is the HMAC-SHA1 of the message, compared in constant time. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
