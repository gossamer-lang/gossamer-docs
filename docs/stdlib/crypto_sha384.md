# `std::crypto::sha384`

Status: experimental

SHA-384 hashing (FIPS 180-4).

## Items

| Item | Signature | Description |
|---|---|---|
| `digest` | `fn digest(data: Vec<u8>) -> Vec<u8>` | Returns the 48-byte SHA-384 digest of an input. |
| `hex` | `fn hex(data: Vec<u8>) -> String` | Returns the SHA-384 digest as lowercase hex. |
