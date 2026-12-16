# Ecosystem

Libraries built for Gossamer that live outside the standard library. Each
is its own package with its own release, and each page here is that
package's documentation.

## Desktop applications

Three packages stack to build native desktop programs:

| Package | Import | What it is |
|---|---|---|
| [GUI](gui/index.md) (`gui-gos`) | `use gui` | The toolkit applications use: an Elm-style application loop, widgets, commands, dialogs, themes, localization, accessibility, and modules for a terminal, docking, printing, charts, a scene canvas, an image viewer and a media player. |
| [GUI engine](gui-engine/index.md) (`gui-engine-gos`) | `use gui_engine` | The toolkit's engine, written in Rust: layout, text shaping, painting, the widget state and the platform services `gui` calls. Applications reach it through `gui`. |
| [Windowing](windowing/index.md) (`windowing-gos`) | `use windowing` | Native windows, input, the event loop and desktop services over SDL 3. It is usable on its own by programs that draw for themselves. |

An application depends on `gui`; `gui` brings in the engine and windowing.
A program that only needs windows and input depends on `windowing` alone.
[GUI libraries](gui-libraries/index.md) diagrams how the packages, their
Rust cores, SDL 3 and the Gossamer toolchain fit together.

## Web

| Package | Import | What it is |
|---|---|---|
| [Web](web/index.md) (`web-gos`) | `use web` | The web-application layer over `std::http`: sessions, CSRF checks, JSON Web Tokens, validation, MCP servers for agents, languages, uploads, feeds, Markdown, request tracing and HTTP/3. |

[Gossamer Wings](https://gossamer-lang.github.io/gossamer-wings/), a web
framework in the shape of Django, is built on `web` and `sqlx`, with terndb or
PostgreSQL underneath.

## Data

| Package | Import | What it is |
|---|---|---|
| [sqlx](sqlx/index.md) (`sqlx-gos`) | `use sqlx` | Typed queries over a `std::database::sql` driver: rows decode into structs, statements render for the database's dialect, and migrations are declared once for every driver. |
| [pgsql](pgsql/index.md) (`pgsql-gos`) | `use pgsql_gos as pgsql` | A PostgreSQL driver written in Gossamer, with no libpq: queries, transactions, COPY, LISTEN/NOTIFY and pooling, on its own or as the `postgres` driver of `std::database::sql`. |

## Utility

| Package | Import | What it is |
|---|---|---|
| [trace](trace/index.md) (`trace-gos`) | `use trace` | Distributed tracing for any program: spans, the W3C `traceparent` header that joins services into one trace, and OTLP JSON for a collector. `web` uses it to trace requests. |
