# Cryptography

`std::crypto` covers hashing, message authentication, encryption,
signatures, key exchange, and password storage, with each function named
for the algorithm it runs. Pick the task below, not the algorithm; each
section names the right one.

## Hashing

`crypto::sha256::hex(bytes)` returns the digest as hex, and `digest`
returns its bytes. SHA-384, SHA-512, SHA3, and BLAKE3 have the same shape.
MD5 and SHA-1 live in `crypto::insecure`, for old formats only.

<!-- output: 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824 -->
```gossamer
use std::crypto::sha256

fn main() {
    println(sha256::hex("hello".bytes()))
}
```

## Passwords

Never store a password or its plain hash. `crypto::password::hash` returns
an Argon2id string that holds its own salt and settings, and `verify`
compares in constant time:

<!-- output: true false -->
```gossamer
use {std::errors, std::crypto::password}

fn main() -> Result<(), errors::Error> {
    let stored = password::hash("correct horse battery")?
    let good = password::verify("correct horse battery", stored)?
    let bad = password::verify("wrong", stored)?
    println(f"{good} {bad}")
    Ok(())
}
```

When `password::needs_rehash(stored)` is true, the settings have grown
stronger since it was made: hash the password again at the next sign-in.

## Signing a message

An HMAC proves a message came from someone who holds a shared key. Check a
tag with `verify_sha256`, which takes the same time however much of the tag
matches, never with `==`:

<!-- output: true -->
```gossamer
use std::crypto::hmac

fn main() {
    let key = "server secret".bytes()
    let tag = hmac::sha256_mac(key, "user=ada".bytes())
    println(f"{hmac::verify_sha256(key, "user=ada".bytes(), tag)}")
}
```

Ed25519 signs with a secret key that only you hold, and anyone with the
public key can check it; `verify` returns `Ok` for a good signature:

<!-- output: true -->
```gossamer
use {std::errors, std::crypto::ed25519}

fn main() -> Result<(), errors::Error> {
    let secret, public = ed25519::keypair()?
    let signature = ed25519::sign(secret, "release 1.0".bytes())?
    println(f"{ed25519::verify(public, "release 1.0".bytes(), signature).is_ok()}")
    Ok(())
}
```

## Encrypting data

`crypto::aead` encrypts and authenticates in one step: opening fails if a
single byte was changed. Every message needs a fresh 12-byte nonce, which
travels with the ciphertext:

<!-- output: meet at noon -->
```gossamer
use {std::errors, std::crypto::{aead, rand}}

fn main() -> Result<(), errors::Error> {
    let key = rand::bytes(32)?
    let nonce = rand::bytes(12)?
    let sealed = aead::chacha20_poly1305_seal(key, nonce, "meet at noon".bytes(), #[])?
    let opened = aead::chacha20_poly1305_open(key, nonce, sealed, #[])?
    println(String::from_utf8(opened)?)
    Ok(())
}
```

## Agreeing a key

Two parties who exchange public keys can derive the same secret, which
nobody watching the exchange learns. `crypto::xwing` combines ML-KEM-768
with X25519, so the secret stays safe even against a future quantum
computer. The shared secret prints as `SharedSecret(..)`, never its bytes;
derive the keys you use from it with HKDF:

<!-- output: true -->
```gossamer
use {std::errors, std::crypto::xwing}

fn main() -> Result<(), errors::Error> {
    let decap_key, encap_key = xwing::keypair()?
    let ciphertext, sender_secret = xwing::encapsulate(encap_key)?
    let receiver_secret = xwing::decapsulate(decap_key, ciphertext)?
    let a = sender_secret.hkdf_sha256(#[], "session".bytes(), 32)?
    let b = receiver_secret.hkdf_sha256(#[], "session".bytes(), 32)?
    println(f"{a == b}")
    Ok(())
}
```

`crypto::ecdh` offers X25519, P-256, and P-384 alone, for protocols that
name them.

## Random values

`crypto::rand::bytes(n)` reads the operating system's secure random source:
use it for keys, nonces, and tokens. `math::rand` is a fast, seedable
generator for simulations and games, and must not be used for secrets.

## Certificates

`crypto::x509` parses certificates, makes self-signed ones for tests,
issues certificates from a CA you hold, and builds signing requests and
revocation lists. `tls::ServerConfig` serves them; see
[web servers](web.md#https).
