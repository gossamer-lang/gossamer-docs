# sqlx-gos

Typed queries over a `std::database::sql` driver, as Go's sqlx is over
`database/sql`. Rows decode into plain structs, statements are values
rendered for the database underneath, and migrations are declared once for
every driver.

```toml
[dependencies]
"github.com/gossamer-lang/sqlx-gos" = { git = "https://github.com/gossamer-lang/sqlx-gos", tag = "v0.1.0" }
"terndb.db/terndb" = { git = "https://github.com/gossamer-lang/terndb", tag = "v0.5.0" }
```

```gossamer
use {sqlx, sqlx::query}
```

It needs Gossamer 0.93.0 or newer. Built-in dialects cover
[terndb](https://github.com/gossamer-lang/terndb), the embedded database, and
PostgreSQL through [pgsql-gos](https://github.com/gossamer-lang/pgsql-gos).

## Queries

A `Db` is generic over its driver, so a query calls the driver's own methods
with nothing in between: the driver is chosen while compiling, and named once.

```gossamer
use {std::errors, sqlx, sqlx::query, terndb::driver}

type Db = sqlx::Db<driver::Driver>

#[derive(Default)]
struct User {
    id: i64
    name: String
    email: Option<String>
}

fn main() -> Result<(), errors::Error> {
    let mut db: Db = sqlx::open(driver::Driver {}, driver::NAME, "data")?
    db.execute("CREATE TABLE IF NOT EXISTS users (id INT64 PRIMARY KEY, name TEXT, email TEXT)", #[])?
    let id = sqlx::insert(&mut db, query::insert("users").set("name", "ann"))?
    let user = sqlx::one::<User>(&mut db, query::select("users").where_eq("id", id))?
    println(f"{user.id} {user.name}")
    Ok(())
}
```

A struct a row decodes into derives `Default`: a field no column names keeps
its default. A field takes the column of its name, read as the field's
declared type (the integers, floats, `bool`, `String`, `Vec<u8>`, and an
`Option` of each). A field of another type, such as a time or an enum, is
decoded from the column's text.

| Function | Runs | Returns |
|---|---|---|
| `sqlx::all::<T>(&mut db, q)` | a select | every row as a `T` |
| `sqlx::one::<T>(&mut db, q)` | a select | the one row, or an error |
| `sqlx::optional::<T>(&mut db, q)` | a select | `Some` row or `None` |
| `sqlx::count(&mut db, q)` | a count | the count |
| `sqlx::exec(&mut db, q)` | an update or a delete | the rows changed |
| `sqlx::insert(&mut db, q)` | an insert | the new row's id |
| `sqlx::insert_uuid(&mut db, q)` | an insert into a `UuidId` table | the new row's UUIDv7 |
| `sqlx::atomic(&mut db, f)` | `f` in a transaction | `f`'s value, committed on `Ok` |

`sqlx::query` builds statements: `select`, `count`, `insert`, `update`,
`delete` and `raw`, with `where_eq`, `set`, `order_by`, `order_by_desc` and
`limit`. `OR` and `LIKE` are offered only where the dialect has them.

## Fixed SQL

A statement written once runs as fixed SQL:
`sqlx::fetch_one::<T>(&mut db, text, args)` (and `fetch_all`,
`fetch_optional`) sends `text` as written, in the driver's own placeholders.
The builder renders such text while compiling, so a query of fixed shape costs
nothing to build:

<!-- fragment -->
```gossamer
const BY_ID: String = comptime { query::select("users").where_eq("id", 0).sql(sqlx::dialect::terndb()) }

let user = sqlx::fetch_one::<User>(&mut db, BY_ID, #[sql::Value::Int(id)])?
```

## Pools

`sqlx::pool(driver, name, url, size)` shares up to `size` connections between
goroutines. `sqlx::worker_pool(driver, name, url)` keeps idle connections per
worker thread with no bound, for connections that cost little to hold. A `Db`
a pool hands out goes back when its last copy goes, and one `sqlx::open` made
closes then.

<!-- fragment -->
```gossamer
let p = sqlx::pool(driver::Driver {}, driver::NAME, "data", 8)?
let mut db = p.acquire()?
```

## Migrations

Tables, columns, indexes and unique constraints are declared once and created
on every driver. Each migration has an id unique across the program, and
`migrate::run` records each one it applies in `sqlx_migrations`:

```gossamer
use {
    std::errors
    sqlx
    sqlx::migrate::{Migration, Step, Type, column}
    terndb::driver
}

fn migrations() -> Vec<Migration> {
    #[
        Migration {
            id: "users.0001_initial"
            steps: #[Step::CreateTable("users", #[column("id", Type::Id), column("name", Type::Text), column("email", Type::Text)])]
        }
        Migration { id: "users.0002_unique_email", steps: #[Step::Unique("users", #["email"])] }
    ]
}

fn main() -> Result<(), errors::Error> {
    let mut db = sqlx::open(driver::Driver {}, driver::NAME, "data")?
    let applied = sqlx::migrate::run(&mut db, migrations())?
    println(f"applied {applied.len()} migrations")
    Ok(())
}
```

| Step | What it does |
|---|---|
| `CreateTable(table, columns)` | Creates a table when it does not exist |
| `DropTable(table)` | Drops a table |
| `AddColumn(table, column)` | Adds a column, NULL in the rows already there |
| `DropColumn(table, column)` | Drops a column |
| `CreateIndex(table, column)`, `DropIndex(table, column)` | An index over one column |
| `Unique(table, columns)`, `DropUnique(table, columns)` | No two rows with the same values in these columns |
| `Raw(driver, sql)` | SQL for one driver, skipped on the others |

Keys are 64-bit row ids by default (`Type::Id`). `Type::UuidId` declares a
UUIDv7 key instead, which `sqlx::insert_uuid` makes before the insert.

## Other Drivers

`sqlx::dialect` has the built-in `terndb` and `postgres` dialects. A
third-party driver registers its own with `sqlx::dialect::register`, and is
ready when `sqlx::conformance::run` passes on it.

## Used By

[Gossamer Wings](https://gossamer-lang.github.io/gossamer-wings/), the web
framework, runs its views' queries and its apps' migrations through sqlx.

## Source

<https://github.com/gossamer-lang/sqlx-gos>
