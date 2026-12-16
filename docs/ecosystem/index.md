# Ecosystem

Libraries built for Gossamer that live outside the standard library. Each
is its own package with its own release, and each page here is that
package's documentation.

## GUI

Native desktop programs. [GUI libraries](gui-libraries/index.md) shows how the
packages, their Rust cores and SDL 3 fit together.

| Package | Import | What it is |
|---|---|---|
| [GUI](gui/index.md) (`gui-gos`) | `use gui` | The toolkit applications use: an Elm-style application loop, widgets, commands, dialogs, themes, localization, accessibility, and modules for a terminal, docking, printing, charts, a scene canvas, an image viewer and a media player. |
| [GUI engine](gui-engine/index.md) (`gui-engine-gos`) | `use gui_engine` | The toolkit's engine, written in Rust: layout, text shaping, painting, the widget state and the platform services `gui` calls. Applications reach it through `gui`. |
| [Windowing](windowing/index.md) (`windowing-gos`) | `use windowing` | Native windows, input, the event loop and desktop services over SDL 3. It is usable on its own by programs that draw for themselves. |

## Web

Web programs beyond `std::http`. [Web libraries](web-libraries/index.md) shows
how `web`, `trace` and Gossamer Wings fit together.

| Package | Import | What it is |
|---|---|---|
| [Web](web/index.md) (`web-gos`) | `use web` | The web-application layer: sessions, CSRF checks, JSON Web Tokens, validation, MCP servers for agents, languages, uploads, feeds, Markdown, request tracing and HTTP/3. |

## Data

Databases through `std::database::sql`. [Data libraries](data-libraries/index.md)
shows how sqlx, its drivers and the databases fit together.

| Package | Import | What it is |
|---|---|---|
| [sqlx](sqlx/index.md) (`sqlx-gos`) | `use sqlx` | Typed queries over a `std::database::sql` driver: rows decode into structs, statements render for the database's dialect, and migrations are declared once for every driver. |
| [pgsql](pgsql/index.md) (`pgsql-gos`) | `use pgsql_gos as pgsql` | A PostgreSQL driver written in Gossamer, with no libpq: queries, transactions, COPY, LISTEN/NOTIFY and pooling, on its own or as the `postgres` driver of `std::database::sql`. |

## Utility

Packages any program can use. [Utility libraries](utility-libraries/index.md)
says where each is used.

| Package | Import | What it is |
|---|---|---|
| [trace](trace/index.md) (`trace-gos`) | `use trace` | Distributed tracing: spans, the W3C `traceparent` header that joins services into one trace, and OTLP JSON for a collector. `web` uses it to trace requests. |
