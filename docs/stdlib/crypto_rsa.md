# `std::crypto::rsa`

Status: experimental

RSA signatures over SHA-256: PKCS#1 v1.5 (`RS256`) and PSS (`PS256`), with keys in PEM. Keys are imported, not generated.

## Items

| Item | Signature | Description |
|---|---|---|
| `sign_pkcs1_sha256` | `fn sign_pkcs1_sha256(secret_pem: String, message: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | Signs with RSASSA-PKCS1-v1_5 and SHA-256 (`RS256`) under a PKCS#8 or PKCS#1 PEM private key. |
| `encrypt_oaep_sha256` | `fn encrypt_oaep_sha256(public_pem: String, plaintext: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | Encrypts with RSAES-OAEP (SHA-256 and MGF1-SHA-256, empty label) under a `PUBLIC KEY` or `RSA PUBLIC KEY` PEM; the plaintext may be at most the modulus length less 66 bytes. |
| `decrypt_oaep_sha256` | `fn decrypt_oaep_sha256(secret_pem: String, ciphertext: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | Decrypts an RSAES-OAEP SHA-256 ciphertext under a PKCS#8 or PKCS#1 PEM private key, blinded so its timing does not depend on the key. |
| `sign_pss_sha256` | `fn sign_pss_sha256(secret_pem: String, message: Vec<u8>) -> Result<Vec<u8>, errors::Error>` | Signs with RSASSA-PSS, SHA-256, and MGF1-SHA-256 (`PS256`). |
| `verify_pkcs1_sha256` | `fn verify_pkcs1_sha256(public_pem: String, message: Vec<u8>, signature: Vec<u8>) -> Result<(), errors::Error>` | Verifies an RSASSA-PKCS1-v1_5 SHA-256 signature under a `PUBLIC KEY` or `RSA PUBLIC KEY` PEM (2048 to 8192 bits). |
| `verify_pss_sha256` | `fn verify_pss_sha256(public_pem: String, message: Vec<u8>, signature: Vec<u8>) -> Result<(), errors::Error>` | Verifies an RSASSA-PSS SHA-256 signature (2048 to 8192 bits). |
| `public_key_pem` | `fn public_key_pem(secret_pem: String) -> Result<String, errors::Error>` | The `PUBLIC KEY` (SubjectPublicKeyInfo) PEM of an RSA private key. |
| `generate` | `fn generate(bits: i64 = 3072) -> Result<(String, String), errors::Error>` | `generate(bits: i64 = 3072) -> Result<(String, String), errors::Error>`: a fresh RSA keypair `(secret PKCS#8 PEM, public SPKI PEM)` with e = 65537. `bits` is 2048, 3072, or 4096. Sign with PSS (`sign_pss_sha256`) unless a peer needs PKCS#1 v1.5. |
