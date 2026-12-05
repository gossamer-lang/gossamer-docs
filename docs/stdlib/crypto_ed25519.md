# `std::crypto::ed25519`

Ed25519 digital signatures. A classical signature, sound today; a large quantum computer could forge one, so a signature that must stay valid for decades calls for ML-DSA (FIPS 204), which std does not offer yet.

## Items

| Item | Signature | Description |
|---|---|---|
| `keypair` | `fn keypair() -> Result<(Vec<u8>, Vec<u8>), errors::Error>` | Generates a fresh Ed25519 keypair from the host CSPRNG, answered as `(secret, public)`. |
| `sign` | `fn sign(secret: Vec<u8>, message: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | Signs a message with a 32-byte secret key. |
| `verify` | `fn verify(public: Vec<u8>, message: Vec<u8>, signature: Vec<u8>) -> Result<(), errors::Error>` | Verifies a 64-byte signature against a 32-byte public key. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
