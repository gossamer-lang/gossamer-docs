# `std::crypto::ecdsa`

Status: experimental

ECDSA over the NIST P-256 curve.

## Items

| Item | Signature | Description |
|---|---|---|
| `keypair_pem` | `fn keypair_pem() -> Result<(String, String), errors::Error>` | Generates (secret_pem, public_pem) for a fresh P-256 keypair. |
| `sign_pem` | `fn sign_pem(secret_pem: String, message: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | Signs a message with a PKCS#8-PEM-encoded P-256 secret key. |
| `verify_pem` | `fn verify_pem(public_pem: String, message: Vec<u8>, signature: Vec<u8>) -> Result<(), errors::Error>` | Verifies a DER-encoded signature against an SPKI-PEM public key. |
| `sign_fixed_pem` | `fn sign_fixed_pem(secret_pem: String, message: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | `sign_fixed_pem(secret_pem, message) -> Result<Vec<u8>, errors::Error>`: a P-256 signature in the fixed `r || s` form JWT (ES256) and WebAuthn use. |
| `verify_fixed_pem` | `fn verify_fixed_pem(public_pem: String, message: Vec<u8>, signature: Vec<u8>) -> Result<(), errors::Error>` | `verify_fixed_pem(public_pem, message, signature) -> Result<(), errors::Error>`: `Ok` when the fixed-form P-256 signature verifies. |
| `der_to_fixed` | `fn der_to_fixed(signature: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | `der_to_fixed(signature) -> Result<Vec<u8>, errors::Error>`: a DER P-256 signature as `r || s`. |
| `fixed_to_der` | `fn fixed_to_der(signature: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | `fixed_to_der(signature) -> Result<Vec<u8>, errors::Error>`: an `r || s` P-256 signature as DER. |
| `p384_keypair_pem` | `fn p384_keypair_pem() -> Result<(String, String), errors::Error>` | `p384_keypair_pem() -> Result<(String, String), errors::Error>`: a fresh P-384 keypair `(secret PKCS#8 PEM, public SPKI PEM)`. |
| `p384_sign_pem` | `fn p384_sign_pem(secret_pem: String, message: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | `p384_sign_pem(secret_pem, message) -> Result<Vec<u8>, errors::Error>`: a DER ECDSA P-384 / SHA-384 signature with RFC 6979 deterministic nonces. |
| `p384_verify_pem` | `fn p384_verify_pem(public_pem: String, message: Vec<u8>, signature: Vec<u8>) -> Result<(), errors::Error>` | `p384_verify_pem(public_pem, message, signature) -> Result<(), errors::Error>`: `Ok` when the DER signature verifies. |
| `p384_sign_fixed_pem` | `fn p384_sign_fixed_pem(secret_pem: String, message: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | `p384_sign_fixed_pem(secret_pem, message) -> Result<Vec<u8>, errors::Error>`: a P-384 signature in the fixed `r || s` form JWT (ES384) and WebAuthn use. |
| `p384_verify_fixed_pem` | `fn p384_verify_fixed_pem(public_pem: String, message: Vec<u8>, signature: Vec<u8>) -> Result<(), errors::Error>` | `p384_verify_fixed_pem(public_pem, message, signature) -> Result<(), errors::Error>`: `Ok` when the fixed-form P-384 signature verifies. |
| `p384_der_to_fixed` | `fn p384_der_to_fixed(signature: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | `p384_der_to_fixed(signature) -> Result<Vec<u8>, errors::Error>`: a DER P-384 signature as `r || s`. |
| `p384_fixed_to_der` | `fn p384_fixed_to_der(signature: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | `p384_fixed_to_der(signature) -> Result<Vec<u8>, errors::Error>`: an `r || s` P-384 signature as DER. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
