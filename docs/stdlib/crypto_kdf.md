# `std::crypto::kdf`

Status: experimental

Password-based key-derivation functions.

## Items

| Item | Signature | Description |
|---|---|---|
| `hkdf_sha256` | `fn hkdf_sha256(ikm: Vec<u8>, salt: Vec<u8>, info: Vec<u8>, length: i64) -> Result<Vec<u8>, errors::Error>` | HKDF-SHA256 (RFC 5869): `length` bytes derived from input key material, a salt, and context info; at most 8160 bytes. |
| `hkdf_sha512` | `fn hkdf_sha512(ikm: Vec<u8>, salt: Vec<u8>, info: Vec<u8>, length: i64) -> Result<Vec<u8>, errors::Error>` | HKDF-SHA512 (RFC 5869); at most 16320 bytes. |
| `pbkdf2_sha256` | `fn pbkdf2_sha256(password: Vec<u8>, salt: Vec<u8>, iterations: i64, length: i64) -> Vec<u8>` | PBKDF2-HMAC-SHA256 KDF. |
| `scrypt_interactive` | `fn scrypt_interactive(password: Vec<u8>, salt: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | scrypt with the standard interactive parameters. |
| `argon2id_hash` | `fn argon2id_hash(password: Vec<u8>) -> Result<String, errors::Error>` | Argon2id PHC-format password hash. |
| `argon2id_verify` | `fn argon2id_verify(password: Vec<u8>, phc: String) -> Result<bool, errors::Error>` | Verifies a password against an Argon2id PHC string. |
| `hkdf_sha384` | `fn hkdf_sha384(ikm: Vec<u8>, salt: Vec<u8>, info: Vec<u8>, length: i64) -> Result<Vec<u8>, errors::Error>` | `hkdf_sha384(ikm, salt, info, length) -> Result<Vec<u8>, errors::Error>`: `length` bytes of key material derived with HKDF-SHA384 (RFC 5869). |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
