# `std::database::sql`

Status: experimental

Driver-pluggable SQL database access. No driver ships in the box; bring your own (Postgres, MySQL, SQLite, ...) by registering one at startup.

## Items

| Item | Signature | Description |
|---|---|---|
| `Driver` | `trait Driver` | A driver written in Gossamer. Associated types `Conn`, `Stmt`, and `Rows`; required `open`, `prepare`, `execute` (answers an `ExecResult`), `query`, `columns`, and `next_row`. `close`, `close_stmt`, `close_rows`, and `ping` default to doing nothing; `begin(&mut conn, IsolationLevel)`, `commit`, `rollback`, `set_busy_timeout`, `copy_in`, `copy_out`, `listen`, `unlisten`, and `poll_notification` default to an error saying the driver does not support them. A statement carries what it needs from its connection. Drivers written in Rust register through the runtime's own trait instead. |
| `register_native` | `fn register_native<D: database::sql::Driver>(name: String, driver: D) -> ()` | `register_native(name, driver)` registers a value implementing `Driver` under `name`, which `open` then reaches. Its connections, statements, and result sets are kept apart, so a slow call on one does not hold up the others; an error a driver answers is reported as `sql: driver NAME: MESSAGE`. |
| `ExecResult` | `type ExecResult` | What `Driver::execute` answers: `rows_affected`, and `last_insert_id` (`None` by default) for the row id the statement assigned. |
| `drivers` | `fn drivers() -> Vec<String>` | Lists every currently-registered driver name. |
| `open` | `fn open(driver: String, url: String) -> Result<database::sql::Conn, errors::Error>` | Opens a database connection by driver name + URL. |
| `Conn` | `type Conn` | Open database connection. `prepare`, `execute`, `query`, `query_each`, `begin`, `begin_with`, `ping`, `set_busy_timeout`, `interrupt`, `copy_in`, `copy_out`, `listen`, `unlisten`, `poll_notification`, `last_insert_id`, `close` (closing sweeps any cursors still open on the connection). `last_insert_id` answers the row id the most recent execute on the connection assigned, through it or a statement or transaction on it, and `None` once an execute assigns none. `copy_*`, `listen`, `unlisten`, and `poll_notification` answer an error on a driver without them. |
| `Tx` | `type Tx` | Active transaction. `commit`, `rollback`, `execute`, `execute_params`, `query`, `savepoint`, `release_savepoint`, `rollback_to_savepoint`, and `last_insert_id`, the connection's. |
| `Stmt` | `type Stmt` | Prepared statement. `execute`, `query`, `close`. |
| `Rows` | `type Rows` | Result-set cursor. `next_row`, `columns`, `close` (idempotent). Advancing frees the previous Row; a full drain reclaims everything. For early exits, `defer rows.close()`. |
| `Row` | `type Row` | Current row inside a `Rows` walk; valid until the cursor advances or closes. Typed `get_i64`, `get_f64`, `get_bool`, `get_text`, `get_blob` plus `get_opt_*`, `is_null`, and `width` (its column count). |
| `Value` | `type Value` | Bound or fetched value. Null / Bool / Int / Float / Text / Blob. |
| `IsolationLevel` | `type IsolationLevel` | Default / ReadUncommitted / ReadCommitted / RepeatableRead / Serializable. Passed to `Conn::begin_with`. |
| `Error` | `type Error` | Driver error. `Error::driver(driver, msg)` builds one; `Error::PoolExhausted` and `Error::Cancelled` are variants. |
| `Pool` | `type Pool` | Connection pool from `pool_open` / `pool_open_with`. `acquire` (blocks up to the acquire timeout), `live`, `idle`, `close_idle`. Cheap to clone. |
| `PoolConfig` | `type PoolConfig` | Pool tuning: `min`, `max`, `idle_timeout`, `max_lifetime`, `acquire_timeout`, `statement_cache`. Fluent `with_*` builders. |
| `PooledConn` | `type PooledConn` | Connection checked out from a `Pool`; returned on drop. |
| `Select` | `type Select` | Fluent SELECT builder. `Select::new(table).columns([..]).where_eq(col, sql::Value::Int(...))...render() -> String`; `.params()` returns the bound parameters. Emits Postgres-style `$N` placeholders. |
| `migrate_up` | `fn migrate_up(conn: database::sql::Conn, dir: String) -> Result<i64, errors::Error>` | Applies pending forward-only schema migrations from a directory of `<version>_<slug>.sql` files. `migrate::up(&mut conn, dir)` is an equivalent namespaced spelling. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
