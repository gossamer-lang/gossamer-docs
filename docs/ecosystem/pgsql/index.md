# pgsql-gos

A PostgreSQL driver written entirely in Gossamer. It speaks the PostgreSQL
protocol (version 3.0) over a TCP or Unix socket, with no libpq and no Rust
binding: the message framing, SASL authentication, the extended query
protocol, COPY, LISTEN/NOTIFY and the type codec are all Gossamer code.

```toml
[dependencies]
"github.com/gossamer-lang/pgsql-gos" = { git = "https://github.com/gossamer-lang/pgsql-gos", tag = "v0.2.0" }
```

```gossamer
use pgsql_gos as pgsql
```

It needs Gossamer 0.93.0 or newer, and works with PostgreSQL 15 to 19.

## Queries

```gossamer
use {std::errors, pgsql_gos as pgsql}

fn main() -> Result<(), errors::Error> {
    let mut db = pgsql::connect("host=/var/run/postgresql dbname=app")?
    defer db.close()

    let _ = db.execute(
        "INSERT INTO people (name, age) VALUES ($1, $2)"
        #[pgsql::text("Ada"), pgsql::int(36)]
    )?
    for row in db.query("SELECT name, age FROM people ORDER BY name", #[])? {
        println("{} is {}", row.text_of("name")?, row.i64_of("age")?)
    }
    Ok(())
}
```

A call with parameters prepares its statement the first time and caches it by
its SQL text, so repeating a query takes one round trip. When a migration
changes what a cached statement returns, the driver prepares it again and
retries the call.

`query_one`, `query_opt` and `query_value` read one row or one value;
`query_raw` with `next_row` streams a result too large to hold at once; and
`query_json` renders rows as JSON objects keyed by column name, which
`json::decode::<T>` turns into structs.

## Connecting

Both libpq formats work, a keyword string and a URI. A parameter left out
falls back to its `PG*` environment variable, then to libpq's default:

<!-- fragment -->
```gossamer
pgsql::connect("host=localhost port=5432 user=me password=secret dbname=app")?
pgsql::connect("postgres://me:secret@localhost/app?sslmode=require")?
pgsql::connect("host=a.example.com,b.example.com dbname=app target_session_attrs=read-write")?
```

`sslmode` works as in libpq, and SCRAM-SHA-256 authentication binds to the TLS
channel when the server offers it. `connect_timeout` limits connecting,
`socket_timeout` each read or write after that, and `statement_timeout` sets
the server's own limit on a query.

## Through `std::database::sql`

The driver registers with the standard SQL interface as `postgres`, which is
how [sqlx](../sqlx/index.md) and [Gossamer
Wings](https://gossamer-lang.github.io/gossamer-wings/) use it:

```gossamer
use {std::{database::sql, errors}, pgsql_gos as pgsql}

fn main() -> Result<(), errors::Error> {
    pgsql::driver::register()
    let mut db = sql::open("postgres", "host=/var/run/postgresql dbname=app")?
    let mut rows = db.query("SELECT id FROM people WHERE name = $1", [sql::Value::Text("Ada")])?
    while let Some(row) = rows.next_row()? {
        println("{}", row.get_i64("id")?)
    }
    rows.close()?
    db.close()
}
```

Placeholders are PostgreSQL's `$1`, `$2`. Transactions with an isolation
level, `copy_in` / `copy_out` and `listen` / `poll_notification` all work
through it, and `sql::pool_open` shares connections between goroutines.

`driver::Pipelined { sessions: n }` is the same driver for a server many
goroutines query at once. Its connections share `n` sessions per server, and
the statements waiting for a session go out together, one write and one read
per batch. A transaction, a copy or a listener gets a session to itself until
it ends.

## Transactions

<!-- fragment -->
```gossamer
let mut tx = db.transaction()?
let _ = db.execute("UPDATE accounts SET balance = balance - $1 WHERE id = $2", #[pgsql::int(10), pgsql::int(1)])?
let point = db.savepoint(&mut tx)?
if db.execute(risky, #[]).is_err() {
    db.rollback_to(point)?
}
db.commit(&mut tx)?
```

`begin_with` sets the isolation level, `READ ONLY` and `DEFERRABLE`. As
PostgreSQL requires, a failed statement makes the rest of its transaction fail
until a rollback, so a step that may fail goes behind a savepoint.

## COPY and LISTEN / NOTIFY

<!-- fragment -->
```gossamer
let rows = #[#[pgsql::text("Ada"), pgsql::int(36)], #[pgsql::text("Grace"), pgsql::int(45)]]
let _ = db.copy_in_rows("COPY people (name, age) FROM STDIN", rows)?
let lines = db.copy_out_lines("COPY people TO STDOUT")?

db.listen("orders")?
db.notify("orders", "order 42 shipped")?
if let Some(n) = db.poll_notification(5_000)? {
    println(f"{n.channel}: {n.payload}")
}
```

`copy_in_rows` escapes each row in COPY's text format. `copy_in_begin`,
`copy_in_write_rows` and `copy_in_end` send a load too large for memory in
chunks, and `copy_out_begin` with `copy_out_line` reads one back line by line.
A notification that arrives during another call is queued, not lost.

## Errors

A failed call reports `[SQLSTATE] message`, with the server's detail and hint.
The SQLSTATE stays the same across server versions and languages, and wrapping
an error keeps it:

<!-- fragment -->
```gossamer
match db.execute(insert, params) {
    Ok(n) => n
    Err(e) if pgsql::unique_violation(e) => 0
    Err(e) => return Err(errors::wrap(e, "saving the person"))
}
```

`sqlstate_of`, `unique_violation`, `foreign_key_violation`,
`not_null_violation`, `retryable` and `in_error_class` classify an error.

## Concurrency

A connection runs one request at a time, so every call takes `&mut`. Give
each goroutine its own connection; `pgsql::limit_open(url, n)` bounds how many
exist across goroutines, and `pgsql::pool_open(url, n)` reuses connections
within one goroutine. To reuse connections across goroutines, open them
through `std::database::sql` with `sql::pool_open`, or use
`driver::Pipelined`.

## Not supported

- GSSAPI and SSPI authentication.
- Client certificates (`sslcert` / `sslkey`), which the TLS support in
  `std::net` cannot present.
- `~/.pgpass` and `PGPASSFILE`: pass the password, or set `PGPASSWORD`.

The [README](https://github.com/gossamer-lang/pgsql-gos#readme) covers every
value type, the wire formats, streaming, portals, pooling and the test suites.
