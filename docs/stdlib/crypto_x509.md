# `std::crypto::x509`

Status: experimental

X.509 certificate parsing.

## Items

| Item | Signature | Description |
|---|---|---|
| `CertInfo` | `type CertInfo` | Inspected fields of an X.509 certificate. |
| `self_signed` | `fn self_signed(common_name: String, dns_names: Vec<String>, days: i64 = 365, is_ca: bool = false, client: bool = false, extensions: Vec<x509::Extension> = #[]) -> Result<(String, String), errors::Error>` | A self-signed certificate and its fresh P-256 key as `(cert_pem, key_pem)`: a CA with `is_ca: true`, else a TLS server (or with `client: true`, client) certificate for `dns_names`, valid for `days`. |
| `issue` | `fn issue(ca_cert_pem: String, ca_key_pem: String, common_name: String, dns_names: Vec<String>, days: i64 = 365, is_ca: bool = false, client: bool = false, extensions: Vec<x509::Extension> = #[]) -> Result<(String, String), errors::Error>` | A certificate a CA signs, with its fresh P-256 key, as `(cert_pem, key_pem)`. |
| `csr` | `fn csr(common_name: String, dns_names: Vec<String>) -> Result<(String, String), errors::Error>` | A certificate signing request and its fresh P-256 key, as `(csr_pem, key_pem)`. |
| `revocation_list` | `fn revocation_list(ca_cert_pem: String, ca_key_pem: String, revoked: Vec<String>, days: i64 = 7) -> Result<String, errors::Error>` | A certificate revocation list the CA signs, naming each certificate in `revoked` (PEM), valid for `days`. |
| `sign_csr` | `fn sign_csr(csr_pem: String, ca_cert_pem: String, ca_key_pem: String, days: i64 = 365, client: bool = false) -> Result<String, errors::Error>` | The certificate a CA signs for a signing request, after checking the request's signature; it keeps the request's names and key. |
| `parse_pem` | `fn parse_pem(pem: String) -> Result<x509::Certificate, errors::Error>` | Parses one PEM-encoded certificate. |
| `verify_server_certificate_with_crls` | `fn verify_server_certificate_with_crls(chain_pem: String, roots_pem: String, hostname: String, crl_pem: String) -> Result<(), errors::Error>` | Fail-closed TLS server-chain, hostname, and CRL verification. |
| `Extension` | `type Extension` | A certificate extension: `oid` (dotted decimal), `critical`, and `value`, its DER bytes. `x509::extensions(cert_pem)` reads them in certificate order; `self_signed` and `issue` take `extensions:` to write custom ones, each checked: a well-formed OID, a value of exactly one DER element, and no OID twice in a certificate (one the generator writes, such as the subject alternative names, included). |
| `extensions` | `fn extensions(cert_pem: String) -> Result<Vec<x509::Extension>, errors::Error>` | `extensions(cert_pem) -> Result<Vec<Extension>, errors::Error>`: the certificate's extensions, standard and custom, in order. |
| `private_key_pkcs8` | `fn private_key_pkcs8(pem: String) -> Result<String, errors::Error>` | `private_key_pkcs8(pem) -> Result<String, errors::Error>`: the key as a PKCS#8 `PRIVATE KEY` PEM, read from PKCS#8 or from the legacy forms OpenSSL writes: PKCS#1 `RSA PRIVATE KEY` and SEC1 `EC PRIVATE KEY` (P-256, P-384). |
| `private_key_der` | `fn private_key_der(pem: String) -> Result<Vec<u8>, errors::Error>` | `private_key_der(pem) -> Result<Vec<u8>, errors::Error>`: the same key as PKCS#8 DER. |
| `decrypt_private_key` | `fn decrypt_private_key(pem: String, password: String) -> Result<String, errors::Error>` | `decrypt_private_key(pem, password) -> Result<String, errors::Error>`: the PKCS#8 PEM inside an `ENCRYPTED PRIVATE KEY`. Only PBES2 opens (PBKDF2-HMAC-SHA256 or scrypt, with AES-128-CBC or AES-256-CBC); a PBES1 key (DES, RC2, MD5) is refused with an error naming its scheme. |
| `public_key_spki` | `fn public_key_spki(pem: String) -> Result<String, errors::Error>` | `public_key_spki(pem) -> Result<String, errors::Error>`: the key as an SPKI `PUBLIC KEY` PEM, read from SPKI, PKCS#1 `RSA PUBLIC KEY`, or a `CERTIFICATE`. |
| `public_key_der` | `fn public_key_der(pem: String) -> Result<Vec<u8>, errors::Error>` | `public_key_der(pem) -> Result<Vec<u8>, errors::Error>`: the same key as SPKI DER. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

## Private-root verification contract

`verify_server_certificate_with_crls` is the portable PKI verification API on
the VM, Cranelift JIT, and LLVM AOT tiers. `chain_pem` contains one or more
PEM `CERTIFICATE` blocks with the server leaf first and each intermediate after
it. `roots_pem` contains one or more private trust anchors. The root is not
included in `chain_pem` unless a deployment deliberately supplies it as an
intermediate.

`hostname` must be a valid DNS name or IP address accepted by Rustls. The
verifier checks the peer name, server-auth extended-key usage, the complete
chain, and the current wall-clock validity period. The time source is the host
clock at verification time.

`crl_pem` must contain PEM `X509 CRL` blocks for every non-root issuer whose
revocation status is needed. The verifier rejects empty or malformed CRL input,
an unknown revocation status, an expired CRL, a revoked certificate, a bad CRL
signature, an invalid chain, a hostname mismatch, and every parsing error. An
`Err(errors::Error)` is therefore a denial, never a soft warning.

System roots are not part of this contract. The API does not retrieve AIA
intermediates, CRLs, or OCSP responses; applications own transport, refresh,
caching, and any broader policy. It does not issue certificates, create CSRs,
or integrate key stores or HSMs.

## TLS host configuration

Rust-hosted TLS constructors remain host APIs rather than Gossamer source
items. `tls::client_config_with_crls` accepts optional private roots plus
server CRLs. `tls::server_config_with_client_auth` configures mTLS with client
roots, and `tls::server_config_with_client_auth_and_crls` adds fail-closed
client-certificate revocation checking. Use those constructors when wiring a
real Rust TLS connection, and use the public source API above when a
Gossamer program receives peer PEM material. See
`examples/x509_private_ca_peer_verify.gos` for the source-level flow.
