# web-gos

The web-application layer over Gossamer's `std::http`. `std::http` has the
server, the router, middleware, cookies, forms, multipart bodies, server-sent
events, static files, WebSockets and health checks. `web` adds what an
application builds on top of them.

```toml
[dependencies]
"github.com/gossamer-lang/web-gos" = { git = "https://github.com/gossamer-lang/web-gos", tag = "v0.3.0" }
```

```gossamer
use web::{jwt, session}
```

It needs Gossamer 0.94.12 or newer.

| Module | What it does |
|---|---|
| `web::session` | Session cookies, signed (readable, tamper-proof) or sealed with AES-256-GCM, or server-side sessions behind a `Backend` |
| `web::csrf` | Cross-site request forgery checks: a signed double-submit token and an origin check |
| `web::jwt` | JSON Web Tokens: HS256/384/512, ES256 and EdDSA, with expiry, issuer and audience checks |
| `web::jwks` | JSON Web Key Sets: an identity provider's public keys, fetched and refreshed, and tokens checked against the key their `kid` names |
| `web::oidc` | Signing in with another site: OpenID Connect discovery, the authorization code flow with PKCE, and ID token checks |
| `web::totp` | One-time codes from authenticator apps (RFC 6238), and the `otpauth://` link they scan |
| `web::qr` | QR codes as inline SVG |
| `web::validate` | Field validation that reports every problem at once, nested structs included, and a password rule |
| `web::form` | HTML forms bound to a struct, with what was typed and each field's errors kept for showing the form again |
| `web::mail` | Email over SMTP (STARTTLS or implicit TLS), and console and folder mailers for development |
| `web::throttle` | Failure counts over a sliding window, per key |
| `web::proxy` | The client's address and the site's URL behind a trusted reverse proxy |
| `web::mcp` | MCP servers for agents: tools, resources and prompts over stdio or Streamable HTTP, and JSON Schema from a type |
| `web::tracing` | A handler wrapper that records one span per request with the `trace` library |
| `web::h3` | HTTP/3 over QUIC: a server that takes the same handlers as `std::http`, and a client (with the `h3` feature) |
| `web::base64url` | The unpadded URL-safe base64 that tokens and cookies carry |
| `web::i18n` | The language a browser asks for out of those a site has, one typed catalog of messages per language, and dates written in seven languages |
| `web::media` | Uploads: a file's type, read from its bytes, a size limit per kind, and responses that answer range requests |
| `web::feed` | Atom feeds |
| `web::markdown` | Markdown to HTML that is safe whoever wrote it |

The package carries a Rust binding for JWT signatures, JSON Web Keys, the
HMAC-SHA-1 that authenticator apps use, and QR codes, which `gos` builds with
Cargo the first time a program uses it, so a Rust toolchain must be
installed.

Application state needs no library: build the router from closures that
capture the pool, the cache and the configuration, and each handler reads
what it captured.

## Sessions and Tokens

A login returns a signed session cookie and a bearer token. A route reads the
session back, and another checks the token:

```gossamer
use {std::errors, std::http, std::http::middleware, std::http::router, web::{jwt, session}}

const SESSION_KEY: [u8; 32] = [7; 32]
const TOKEN_KEY: [u8; 32] = [9; 32]

fn store() -> session::Store { session::Store { key: SESSION_KEY.to_vec() } }

fn login(r: http::Request) -> Result<http::Response, errors::Error> {
    let token = jwt::sign_hs("HS256", f"{{\"sub\":\"{r.body}\"}}", TOKEN_KEY.to_vec())?
    session::save(store(), http::Response::text(200, token), r.body)
}

fn me(r: http::Request) -> Result<http::Response, errors::Error> {
    match session::load(store(), r) {
        Ok(user) => Ok(http::Response::text(200, user))
        Err(_) => Ok(http::Response::text(401, "no session"))
    }
}

fn order(r: http::Request) -> Result<http::Response, errors::Error> {
    if !middleware::bearer_ok(r, |token| jwt::verify_hs(token, "HS256", TOKEN_KEY.to_vec(), 0).is_ok()) {
        return Ok(http::Response::text(401, "unauthorized"))
    }
    Ok(http::Response::text(200, "order 42"))
}

fn main() -> Result<(), errors::Error> {
    let app = router::Router::new().post("/login", login).get("/me", me).get("/orders/42", order)
    http::serve("127.0.0.1:8080", app)
}
```

`session::Store` keeps its cookie signed by default. `session::encrypted(key)`
seals it with a 32-byte key, so the client can neither read nor change it. The
cookie is sent only over HTTPS unless the store sets `secure: false`.

## Identity Providers and Authenticator Apps

`web::jwks` checks a token an identity provider issued against the provider's
published keys. The keys are fetched on first use, kept for the response's
`max-age`, and fetched again when a token names a key the set lacks:

<!-- fragment -->
```gossamer
use web::jwks

let keys = jwks::Remote::new("https://login.example.com/.well-known/jwks.json")
let expect = jwks::Expect { issuer: "https://login.example.com/", audiences: #["https://api.example.com"] }
let claims = keys.verify(token, expect)?
```

A key verifies only the algorithms of its type (RSA keys RS256 to RS512, P-256
keys ES256, Ed25519 keys EdDSA), and HMAC tokens are refused.

`web::oidc` signs a visitor in with another site. Keep `state`, `nonce` and the
PKCE verifier in the session, send the visitor to `authorize_url`, then
exchange the code the provider sends back:

<!-- fragment -->
```gossamer
use web::{jwks, oidc}

let p = oidc::discover("https://accounts.google.com")?
let pkce = oidc::pkce()?
let state = oidc::random_token()?
let nonce = oidc::random_token()?
let to = oidc::authorize_url(p, oidc::AuthRequest { client_id, redirect_uri, scopes: #["openid", "email"], state, nonce, code_challenge: pkce.challenge })
// ... at redirect_uri, after checking the returned state:
let tokens = oidc::exchange(p, oidc::Client { id: client_id, secret }, code, redirect_uri, pkce.verifier)?
let claims = oidc::verify_id_token(jwks::Remote::new(p.jwks_uri), tokens.id_token, p.issuer, client_id, nonce)?
```

A provider without OpenID Connect (GitHub) is an `oidc::Provider` with its
endpoints filled in; read the user with `oidc::userinfo(p, tokens.access_token)`.

`web::totp` makes and checks authenticator app codes. `verify` returns the
time step a code matched; keep the last one and refuse a code whose step is
not later, so each code works once. `web::qr` draws the setup link:

<!-- fragment -->
```gossamer
use web::{qr, totp}

let secret = totp::new_secret()?
let image = qr::svg(totp::uri(secret, "Example", "ada@example.com"))?
if let Some(step) = totp::verify(secret, code, time::now() / 1000) { .. }
```

## Validation

A type implements `Validate`, and its `validate` collects one `FieldError` per
broken rule, keyed by the field's dotted path. A handler then reports every
problem with a request at once:

```gossamer
use web::validate

struct Signup {
    name: String
    age: i64
}

impl validate::Validate for Signup {
    fn validate(&self) -> Result<(), validate::Errors> {
        let mut errors = validate::Errors::new()
        if self.name == "" {
            errors.add("name", validate::FieldError::new("name", "must not be empty", "required"))
        }
        if self.age < 13 {
            errors.add("age", validate::FieldError::new("age", "must be 13 or older", "min"))
        }
        errors.into_result()
    }
}

fn main() {
    let signup = Signup { name: "", age: 9 }
    match signup.validate() {
        Ok(()) => println("ok")
        Err(errors) => println(errors.collect())
    }
}
```

## MCP Servers

`web::mcp` serves tools, resources and prompts to agents over the Model Context
Protocol. A tool has a name, a description, the JSON Schema of its arguments,
and the function that runs a call. `mcp::schema::<T>()` writes the schema of a
struct:

```gossamer
use {std::errors, std::encoding::json, web::mcp}

struct Add {
    a: i64
    b: i64
}

fn add(args: json::Value) -> mcp::ToolResult {
    match json::from_value::<Add>(args) {
        Ok(input) => mcp::ToolResult { text: f"{input.a + input.b}" }
        Err(e) => mcp::ToolResult { text: f"{e}", is_error: true }
    }
}

fn main() -> Result<(), errors::Error> {
    let server = mcp::Server {
        name: "calculator"
        version: "1.0.0"
        tools: #[mcp::Tool { name: "add", description: "Adds two integers", input_schema: mcp::schema::<Add>(), run: add }]
    }
    server.serve_stdio()
}
```

A tool's failure is a result with `is_error` set, which the agent reads. A
JSON-RPC error means the request itself was wrong.

A resource is a document at a URI, and its `read` runs each time an agent reads
it. A `{name}` in the URI makes it a template, and `read` gets what the name
matched. A prompt is a message a person picks by name in their client, with
arguments they fill in:

```gossamer
use {std::errors, web::mcp}

struct Topic {
    topic: String
}

fn note(captures: Vec<(String, String)>) -> Result<mcp::Contents, mcp::Refusal> {
    match captures[0].1 {
        "1" => Ok(mcp::Contents::Text("Moths fly at night."))
        _ => Err(mcp::Refusal::NotFound)
    }
}

fn outline(arguments: Vec<(String, String)>) -> Result<Vec<mcp::Message>, mcp::Refusal> {
    Ok(#[mcp::Message { role: mcp::Role::User, text: f"Outline a note about {arguments[0].1}" }])
}

fn main() -> Result<(), errors::Error> {
    let server = mcp::Server {
        name: "notes"
        version: "1.0.0"
        resources: #[mcp::Resource { uri: "notes://{id}", name: "note", description: "One note", read: note }]
        prompts: #[mcp::Prompt { name: "outline", description: "Outlines a note", arguments: mcp::arguments::<Topic>(), get: outline }]
    }
    server.serve_stdio()
}
```

`mcp::Contents::Binary` returns bytes, such as an image.

`mcp::http_handler(server_for)` serves the same protocol over Streamable HTTP
inside `std::http`. It builds the server for each request, so what an agent
may use can depend on who the caller is. It keeps no sessions, so several
processes can serve one endpoint. A web page of another site gets a 403 unless
`trusted_origins` lists it.

The server speaks MCP `2026-07-28` and the versions before it.

## Languages

Each language has a TOML file of messages that decodes into one struct, so a
file missing a message stops the site at startup:

```gossamer
use {std::errors, web::i18n}

struct Messages {
    hello: String
}

fn main() -> Result<(), errors::Error> {
    let catalogs = i18n::catalogs::<Messages>(#[("en", "hello = \"Hello\""), ("de", "hello = \"Hallo\"")], "en")?
    let locale = i18n::negotiate("fr, de;q=0.8", catalogs.locales()).unwrap_or("en")
    println(catalogs.get(locale).hello)
    Ok(())
}
```

`i18n::load::<Messages>("locales", "en")` reads a folder with one
`<language>.toml` each. `i18n::long_date` writes a date as a language does:
`March 5, 2024`, `5. März 2024`, `5 de marzo de 2024`.

## Uploads

`media::accept` names what an uploaded file is from its first bytes, never from
what the upload claims, and checks it against its kind's size limit. `media::respond`
sends a stored file back whole or in the range a browser asks for, reading only
the bytes it sends:

<!-- fragment -->
```gossamer
let kind = media::accept(r.raw_body, media::Limits {})
let file = media::File { content_type, size, etag: id }
media::respond(r, file, |start, count| read(id, start, count))
```

Images, audio, video and PDF are accepted. SVG is not, since it can carry
script.

## Feeds and Markdown

`feed::respond(feed)` responds with an Atom feed. `markdown::render(text)`
returns HTML for the common core of Markdown plus GitHub's tables, task lists
and strikethrough. HTML in the text is shown as text, and links keep only
relative, `http`, `https`, `mailto` and `tel` addresses, so it is safe for text
from anyone.

## Tracing and HTTP/3

`tracing::traced(tracer, handler)` wraps a handler so each request records a
span with the [trace](../trace/index.md) library. The
span continues the caller's trace from its `traceparent` header, and the
response carries the span's own `traceparent` back.

<!-- fragment -->
```gossamer
let tracer = trace::Tracer::new()
http::serve(addr, tracing::traced(tracer, handler))?
```

`web::h3` needs a QUIC stack, so it is left out unless the dependency asks for
it:

```toml
"github.com/gossamer-lang/web-gos" = { git = "https://github.com/gossamer-lang/web-gos", tag = "v0.3.0", features = ["h3"] }
```

`h3::serve(addr, cert, key, handler)` serves HTTP/3 with the same handlers as
`std::http`, and `h3::Client::new()` makes HTTP/3 requests. Every server and
client shares one QUIC runtime thread, and a request reaches its handler on a
goroutine of the serving program.

## Used By

[Gossamer Wings](https://gossamer-lang.github.io/gossamer-wings/), the web
framework, builds its development tools for agents on `web::mcp`.

## Source

<https://github.com/gossamer-lang/web-gos>
