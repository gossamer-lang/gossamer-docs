# `std::crypto::mlkem`

Status: experimental

ML-KEM-768 and ML-KEM-1024 key encapsulation (FIPS 203), answering a `SharedSecret` meant for HKDF. For a key exchange, `crypto::xwing` combines ML-KEM-768 with X25519.

## Items

| Item | Signature | Description |
|---|---|---|
| `keypair_768` | `fn keypair_768() -> Result<(Vec<u8>, Vec<u8>), errors::Error>` | `keypair_768() -> Result<(Vec<u8>, Vec<u8>), errors::Error>`: a fresh ML-KEM-768 keypair `(decapsulation key, encapsulation key)`; the decapsulation key is its 64-byte seed. |
| `encapsulate_768` | `fn encapsulate_768(encapsulation_key: Vec<u8>) -> Result<(Vec<u8>, mlkem::SharedSecret), errors::Error>` | `encapsulate_768(encapsulation_key) -> Result<(Vec<u8>, SharedSecret), errors::Error>`: a shared secret for the key's holder and the ciphertext that carries it. `crypto::xwing` combines ML-KEM-768 with X25519 for a hybrid exchange. |
| `decapsulate_768` | `fn decapsulate_768(decapsulation_key: Vec<u8>, ciphertext: Vec<u8>) -> Result<mlkem::SharedSecret, errors::Error>` | `decapsulate_768(decapsulation_key, ciphertext) -> Result<SharedSecret, errors::Error>`: the secret the ciphertext carries. A tampered ciphertext answers an unrelated secret, not an error (FIPS 203 implicit rejection). |
| `keypair_1024` | `fn keypair_1024() -> Result<(Vec<u8>, Vec<u8>), errors::Error>` | `keypair_1024() -> Result<(Vec<u8>, Vec<u8>), errors::Error>`: a fresh ML-KEM-1024 keypair `(decapsulation key, encapsulation key)`; the decapsulation key is its 64-byte seed. |
| `encapsulate_1024` | `fn encapsulate_1024(encapsulation_key: Vec<u8>) -> Result<(Vec<u8>, mlkem::SharedSecret), errors::Error>` | `encapsulate_1024(encapsulation_key) -> Result<(Vec<u8>, SharedSecret), errors::Error>`: a shared secret for the key's holder and the ciphertext that carries it. `crypto::xwing` combines ML-KEM-768 with X25519 for a hybrid exchange. |
| `decapsulate_1024` | `fn decapsulate_1024(decapsulation_key: Vec<u8>, ciphertext: Vec<u8>) -> Result<mlkem::SharedSecret, errors::Error>` | `decapsulate_1024(decapsulation_key, ciphertext) -> Result<SharedSecret, errors::Error>`: the secret the ciphertext carries. A tampered ciphertext answers an unrelated secret, not an error (FIPS 203 implicit rejection). |
| `SharedSecret` | `type SharedSecret` | A secret a key agreement or an encapsulation produced: `hkdf_sha256(salt, info, length)?` and `hkdf_sha384(salt, info, length)?` derive keys from it, and `raw_bytes()` answers the bytes for a protocol that needs them. Printing one shows no bytes. |
