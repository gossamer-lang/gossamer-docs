# `std::tls`

Status: experimental

Rustls-backed TLS support: `ServerConfig` for `http::serve_tls_config`, `http::serve_tls` for a single certificate, and `net::TcpStream` TLS upgrades (`start_tls`, `start_tls_ca`, `start_tls_identity` with a client certificate, `start_tls_insecure`).

## Items

| Item | Signature | Description |
|---|---|---|
| `ServerConfig` | `type ServerConfig` | A live TLS server configuration for `http::serve_tls_config`: `ServerConfig::new(cert_pem, key_pem, client_ca: Option<String> = None, client_auth_optional: bool = false)` (a client CA requires each client to present a certificate it signed, unless `client_auth_optional`), `add_sni(host, cert_pem, key_pem)` (the certificate a client naming `host` sees), and `reload(cert_pem, key_pem)` (replaces the default certificate). A running server reads the configuration for each connection, so a reload or a new SNI certificate reaches the next handshake without a restart. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

## Key exchange

Every TLS connection Gossamer opens or accepts offers the post-quantum hybrid
`X25519MLKEM768` first, and uses a classical exchange with a peer that does not
support it. That covers `http::serve_tls` and `http::serve_tls_config`,
`http::get` and the other clients, `net::TcpStream::start_tls` and its
variants, and `gos fetch` and `gos publish`. Traffic recorded today stays
secret even against a future quantum computer. A program sets nothing to get
this. To agree a key yourself, use `crypto::xwing`.
