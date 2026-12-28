# Web servers

`std::http` serves HTTP/1.1 and HTTP/2 from the standard library. A handler
is a function from a request to a response. Each request runs on its own
goroutine, so a handler can block on a database or another service without
holding up the rest.

## Routes

`http::router` matches the method and path, and `{name}` in a pattern
captures part of the path. A handler returns
`Result<http::Response, http::Error>`, so `?` works inside it:

```gossamer
use {std::{errors, http}, std::http::router}

fn hello(r: http::Request) -> Result<http::Response, http::Error> {
    let name = r.path_value("name")
    let agent = r.header_value("User-Agent")
    Ok(http::Response::text(200, f"hello, {name} ({agent})"))
}

fn health(_r: http::Request) -> Result<http::Response, http::Error> {
    Ok(http::Response::json(200, "{\"ok\": true}"))
}

fn main() -> Result<(), errors::Error> {
    let routes = router::Router::new()
        .get("/hello/{name}", hello)
        .get("/health", health)
    http::serve("127.0.0.1:8080", routes)?
    Ok(())
}
```

`r.header_value(name)` reads a header whatever its case and returns `""`
when it is absent. `r.query_value(name)` returns the first decoded value of a
query parameter as an `Option`, and `r.query_pairs` holds all of them.
`r.body` is the request body as text.

## Server settings

`http::serve` keeps every default. Build an `http::Server` to set timeouts
and body limits, to bind port 0 and read back the address, or to respond to a
handler's panic yourself:

```gossamer
use {std::{errors, http}, std::http::router}

fn page(_r: http::Request) -> Result<http::Response, http::Error> {
    Ok(http::Response::text(200, "ok"))
}

fn main() -> Result<(), errors::Error> {
    let server = http::Server::new()
        .read_header_timeout_ms(5_000)
        .on_panic(|r, p| http::Response::text(500, f"{r.path} failed: {p.message}"))
    server.listen("127.0.0.1:0")?
    println(f"listening on {server.addr()}")
    server.serve(router::Router::new().get("/", page))?
    Ok(())
}
```

Without `on_panic`, a handler that panics gets a plain `500`, and the server
keeps serving. The hook reads the panic's `message` and `backtrace`, which
suits a development error page. A development server that stops and serves
again with new code sets `.reloadable(true)`.

## HTTPS

`http::serve_tls(addr, cert_pem, key_pem, handler)` serves one certificate.
`tls::ServerConfig` adds client certificates, several certificates chosen by
host name, and certificates replaced while the server runs:

```gossamer
use {std::{errors, fs, http, tls}, std::http::router}

fn page(_r: http::Request) -> Result<http::Response, http::Error> {
    Ok(http::Response::text(200, "secure"))
}

fn main() -> Result<(), errors::Error> {
    let cert = fs::read_to_string("cert.pem")?
    let key = fs::read_to_string("key.pem")?
    let client_ca = fs::read_to_string("clients.pem")?
    let config = tls::ServerConfig::new(cert, key, client_ca: Some(client_ca))?
    http::serve_tls_config("0.0.0.0:8443", config, router::Router::new().get("/", page))?
    Ok(())
}
```

HTTP/2 is negotiated automatically over TLS. One `http::Server` can take
both `listen(addr)` and `listen_tls(addr, config)` and serve both from a
single `serve(handler)`.

## WebSockets

`websocket::upgrade` turns one request's connection into a WebSocket and
hands it to a value with a `handle` method, while the server goes on serving
other requests:

```gossamer
use {std::{errors, http}, std::http::websocket}

struct Echo {}

impl Echo {
    fn handle(&self, ws: websocket::Conn) {
        while let Ok(message) = websocket::recv(ws) {
            let _ = websocket::send_text(ws, f"echo: {message}")
        }
    }
}

struct Site {}

impl http::Handler for Site {
    fn serve(&self, r: http::Request) -> http::Response {
        if r.path == "/ws" && websocket::is_websocket_upgrade(r) {
            return match websocket::upgrade(r, Echo {}) {
                Ok(response) => response
                Err(e) => http::Response::text(400, f"{e}")
            }
        }
        http::Response::text(200, "connect to /ws")
    }
}

fn main() -> Result<(), errors::Error> {
    http::serve("127.0.0.1:8080", Site {})?
    Ok(())
}
```

## HTML templates

`html::template` uses Go's template syntax and escapes each value for where
it lands: text, an attribute, a URL, or a script. A field missing from the data
is an error, not an empty string:

<!-- output: <h1>Tom &amp; Jerry</h1><a href="/users/tom%20and%20jerry">profile</a> -->
```gossamer
use {std::errors, std::html::template::Template}

struct Page {
    name: String
    slug: String
}

fn main() -> Result<(), errors::Error> {
    let t = Template::parse("<h1>{{.name}}</h1><a href=\"/users/{{.slug}}\">profile</a>")?
    println(t.render(Page { name: "Tom & Jerry", slug: "tom and jerry" })?)
    Ok(())
}
```

Keep a page's HTML in its own `.html` file, and read it while compiling with
`comptime { fs::read_to_string("page.html").unwrap() }` so the binary carries
it. The path is relative to the source file. To read from another folder of the
project, start the path with `env::project_dir()`, which returns the folder
that holds `project.toml` while the program compiles.

## What is not in the standard library

Sessions, CSRF checks, JWTs, form validation, and an ORM live in packages.
[web](ecosystem/web/index.md) adds those on top of `std::http`, and
[Gossamer Wings](https://gossamer-lang.github.io/gossamer-wings/) is a
full-stack framework built on it.
