# `std::crypto::xwing`

Status: experimental

Post-quantum hybrid key encapsulation: X-Wing, ML-KEM-768 combined with X25519, secure while either holds. The way to agree a key that must stay secret against a future quantum computer.

## Items

| Item | Signature | Description |
|---|---|---|
| `keypair` | `fn keypair() -> Result<(Vec<u8>, Vec<u8>), errors::Error>` | `keypair() -> Result<(Vec<u8>, Vec<u8>), errors::Error>`: a fresh keypair `(decapsulation key, encapsulation key)`. The decapsulation key is its 32-byte seed; the 1216-byte encapsulation key is the one to publish. |
| `encapsulate` | `fn encapsulate(encapsulation_key: Vec<u8>) -> Result<(Vec<u8>, xwing::SharedSecret), errors::Error>` | `encapsulate(encapsulation_key) -> Result<(Vec<u8>, SharedSecret), errors::Error>`: a shared secret for the key's holder and the 1120-byte ciphertext that carries it. A key that is not 1216 bytes, or not a valid ML-KEM-768 key, is an `Err`. |
| `decapsulate` | `fn decapsulate(decapsulation_key: Vec<u8>, ciphertext: Vec<u8>) -> Result<xwing::SharedSecret, errors::Error>` | `decapsulate(decapsulation_key, ciphertext) -> Result<SharedSecret, errors::Error>`: the secret the ciphertext carries. A key or ciphertext of the wrong length is an `Err`; a tampered ciphertext answers an unrelated secret, not an error, so a peer learns nothing from the failure. |
| `SharedSecret` | `type SharedSecret` | A secret a key agreement or an encapsulation produced: `hkdf_sha256(salt, info, length)?` and `hkdf_sha384(salt, info, length)?` derive keys from it, and `raw_bytes()` answers the bytes for a protocol that needs them. Printing one shows no bytes. |
