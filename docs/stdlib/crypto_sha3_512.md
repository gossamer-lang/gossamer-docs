# `std::crypto::sha3_512`

Status: experimental

SHA3-512 hashing (FIPS 202).

## Items

| Item | Signature | Description |
|---|---|---|
| `digest` | `fn digest(data: Vec<u8>) -> Vec<u8>` | Returns the 64-byte SHA3-512 digest of an input. |
| `hex` | `fn hex(data: Vec<u8>) -> String` | Returns the SHA3-512 digest as lowercase hex. |
