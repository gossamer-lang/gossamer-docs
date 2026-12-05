# `std::crypto::ecdh`

Status: experimental

Key agreement over X25519 (RFC 7748), P-256, and P-384 with static or ephemeral keys, answering a `SharedSecret` meant for HKDF. A future quantum computer could recover a secret agreed this way from a recorded exchange; `crypto::xwing` agrees one that stays secret.

## Items

| Item | Signature | Description |
|---|---|---|
| `x25519_keypair` | `fn x25519_keypair() -> Result<(Vec<u8>, Vec<u8>), errors::Error>` | `x25519_keypair() -> Result<(Vec<u8>, Vec<u8>), errors::Error>`: a fresh X25519 keypair `(secret, public)`. Both are 32 bytes. Keep it for a static key or use it once for an ephemeral one. |
| `x25519` | `fn x25519(secret: Vec<u8>, peer_public: Vec<u8>) -> Result<ecdh::SharedSecret, errors::Error>` | `x25519(secret, peer_public) -> Result<SharedSecret, errors::Error>`: the X25519 shared secret with a peer. An all-zero result (a small-order peer key) is an `Err`. Derive keys from it with `hkdf_sha256` / `hkdf_sha384`. |
| `p256_keypair` | `fn p256_keypair() -> Result<(Vec<u8>, Vec<u8>), errors::Error>` | `p256_keypair() -> Result<(Vec<u8>, Vec<u8>), errors::Error>`: a fresh P-256 keypair `(secret, public)`. The secret is the scalar and the public key its uncompressed SEC1 point, the form a peer sends. Keep it for a static key or use it once for an ephemeral one. |
| `p256` | `fn p256(secret: Vec<u8>, peer_public: Vec<u8>) -> Result<ecdh::SharedSecret, errors::Error>` | `p256(secret, peer_public) -> Result<SharedSecret, errors::Error>`: the P-256 shared secret with a peer. A peer key that is not a point on the curve is an `Err`. Derive keys from it with `hkdf_sha256` / `hkdf_sha384`. |
| `p384_keypair` | `fn p384_keypair() -> Result<(Vec<u8>, Vec<u8>), errors::Error>` | `p384_keypair() -> Result<(Vec<u8>, Vec<u8>), errors::Error>`: a fresh P-384 keypair `(secret, public)`. The secret is the scalar and the public key its uncompressed SEC1 point, the form a peer sends. Keep it for a static key or use it once for an ephemeral one. |
| `p384` | `fn p384(secret: Vec<u8>, peer_public: Vec<u8>) -> Result<ecdh::SharedSecret, errors::Error>` | `p384(secret, peer_public) -> Result<SharedSecret, errors::Error>`: the P-384 shared secret with a peer. A peer key that is not a point on the curve is an `Err`. Derive keys from it with `hkdf_sha256` / `hkdf_sha384`. |
| `SharedSecret` | `type SharedSecret` | A secret a key agreement or an encapsulation produced: `hkdf_sha256(salt, info, length)?` and `hkdf_sha384(salt, info, length)?` derive keys from it, and `raw_bytes()` answers the bytes for a protocol that needs them. Printing one shows no bytes. |
