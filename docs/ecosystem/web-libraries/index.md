# Web libraries

One package adds what a web program needs beyond `std::http`:

| Package | Import | Role |
|---|---|---|
| [Web](../web/index.md) (`web-gos`) | `use web` | The web-application layer: sessions, CSRF checks, JSON Web Tokens, validation, MCP servers for agents, languages, uploads, feeds, Markdown, request tracing and HTTP/3. |

## How it fits

```mermaid
flowchart TB
    app["Web application<br/>use web"]
    wings["Gossamer Wings<br/>a framework on web and sqlx"]
    web["web-gos<br/>use web"]
    trace["trace-gos<br/>request tracing"]
    http["std::http<br/>the server and the client"]

    app --> web
    wings --> web
    web --> http
    web --> trace
```

`web` works with the handlers `std::http` serves: a session, a CSRF check or a
token is a call inside a handler, not a framework around it. Its request
tracing uses [trace](../trace/index.md), and its HTTP/3 server and client run
on a Rust binding.

[Gossamer Wings](https://gossamer-lang.github.io/gossamer-wings/), a web
framework in the shape of Django, is built on `web` and
[sqlx](../sqlx/index.md), with terndb or PostgreSQL underneath.
