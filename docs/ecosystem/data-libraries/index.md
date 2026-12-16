# Data libraries

Two packages build on `std::database::sql`, the standard library's database
interface:

| Package | Import | Role |
|---|---|---|
| [sqlx](../sqlx/index.md) (`sqlx-gos`) | `use sqlx` | Typed queries over any `std::database::sql` driver: rows decode into structs, statements render for the database's dialect, and migrations are declared once for every driver. |
| [pgsql](../pgsql/index.md) (`pgsql-gos`) | `use pgsql_gos as pgsql` | A PostgreSQL driver written in Gossamer, with no libpq: queries, transactions, COPY, LISTEN/NOTIFY and pooling, on its own or as the `postgres` driver of `std::database::sql`. |

## How they fit

```mermaid
flowchart TB
    app["Application<br/>use sqlx"]
    sqlx["sqlx-gos<br/>typed queries and migrations"]
    sql["std::database::sql<br/>the driver interface"]
    pgsql["pgsql-gos<br/>the postgres driver"]
    terndb["terndb<br/>an embedded database"]
    server["PostgreSQL server"]

    app --> sqlx
    sqlx --> sql
    sql --> pgsql
    sql --> terndb
    pgsql --> server
```

A program that wants typed queries depends on `sqlx` and one driver, and names
the driver once, when it opens the database. sqlx's built-in dialects cover
PostgreSQL through pgsql-gos and [terndb](https://github.com/gossamer-lang/terndb),
an embedded database written in Gossamer. pgsql-gos is also usable on its own,
through its own API or straight through `std::database::sql`.
