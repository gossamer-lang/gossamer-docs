# `std::crypto::sha3_256`

Status: experimental

SHA3-256 hashing (FIPS 202).

## Items

| Item | Signature | Description |
|---|---|---|
| `digest` | `fn digest(data: Vec<u8>) -> Vec<u8>` | Returns the 32-byte SHA3-256 digest of an input. |
| `hex` | `fn hex(data: Vec<u8>) -> String` | Returns the SHA3-256 digest as lowercase hex. |
