# `std::time`

Status: experimental

Wall-clock and monotonic time facilities.

## Items

| Item | Signature | Description |
|---|---|---|
| `Ticker` | `type Ticker` | A channel that receives the tick count every interval, counted from when the ticker was made so ticks do not drift (Go's `time.Ticker`): `Ticker::new(interval)`, `recv()`, `channel()` for `select`, `stop()`. A tick nobody is waiting for is dropped. The ticker stops when its last reference goes. |
| `Instant` | `type Instant` | A monotonic clock reading in nanoseconds: `now()`, `elapsed()`, `elapsed_ms()`, `duration_since(earlier)`, `later - earlier` answering the `Duration` between them, `+` / `-` a `Duration`, and ordering. |
| `Duration` | `type Duration` | A span of nanoseconds: `from_nanos` / `from_micros` / `from_millis` / `from_secs` / `from_secs_f64`, the matching `as_*` accessors, `+`, `-`, and ordering. |
| `SystemTime` | `type SystemTime` | Wall-clock point-in-time. |
| `CivilTime` | `type CivilTime` | The calendar fields of an instant read in a location: `year`, `month` (1-12), `day`, `hour`, `minute`, `second`, `nanosecond`, `offset_seconds` (east of UTC), and `weekday` (0 is Monday). `Location::civil(unix_ms)` answers one; `Location::resolve(civil)` reads the date and time fields alone, so a literal may leave `nanosecond`, `offset_seconds`, and `weekday` out (each defaults to 0). |
| `CivilResolution` | `type CivilResolution` | What `Location::resolve(civil)` finds for a wall-clock time: `Unique(unix_ms)`, `Gap` (a time the zone skips, as at a spring-forward change), or `Fold(earlier_ms, later_ms)` (a time the zone repeats). |
| `Location` | `type Location` | Immutable IANA or fixed-offset time-zone location: `lookup(name)` (an IANA name, or `"Local"`), `local()` (the zone the system runs in: `TZ`, then the platform setting, else UTC), `utc()`, `fixed(offset_seconds)`; `name()`, `civil(unix_ms)`, `resolve(civil)`. |
| `Time` | `type Time` | A wall-clock instant with the location it is read in: `now()`, `from_unix` / `from_unix_ms` / `from_unix_nanos`, `parse_rfc3339` (keeps the written offset), `format_rfc3339`, `format(layout)` (strftime directives, as `time::parse` reads them), `civil()`, `in_location` / `utc`, `add_date(years, months, days)` (moves the calendar date and keeps the time of day, refusing a time the change of date skips or repeats), `+` / `-` a `Duration` (elapsed time), and `a - b` answering the `Duration` between two instants. |
| `sleep` | `fn sleep(ms: i64) -> ()` | Suspends the current goroutine for a `Duration`, or for an integer count of milliseconds. |
| `after` | `fn after(d: time::Duration) -> Receiver<i64>` | A `Receiver` that yields once after `Duration`, so a deadline composes with `select` and `while let` the way any other channel does. |
| `sleep_ctx` | `fn sleep_ctx(ctx: context::Context, ms: i64) -> bool` | Sleeps unless the context fires first; false when it cancelled the wait. |
| `__sleep_ns` | `builtin __sleep_ns` | Internal: suspends the current goroutine for a nanosecond count; the lowering of `sleep` and `sleep_ctx`. |
| `__sleep_ns_ctx` | `builtin __sleep_ns_ctx` | Internal: context-aware nanosecond sleep; the lowering of `sleep_ctx` that wakes early when the context fires. |
| `now` | `fn now() -> i64` | Wall-clock milliseconds since the Unix epoch; `Instant::now()` reads the monotonic clock. |
| `format_rfc3339` | `fn format_rfc3339(ms: i64) -> Result<String, errors::Error>` | Formats a `SystemTime` in RFC 3339 (`YYYY-MM-DDTHH:MM:SSZ`). |
| `format_in` | `fn format_in(layout: String, unix_ms: i64, location: time::Location) -> Result<String, errors::Error>` | Formats an instant in an explicit civil-time location. |
| `parse` | `fn parse(layout: String, text: String, location: Option<time::Location> = None) -> Result<time::Time, errors::Error>` | `parse(layout, text, location: Option<Location> = None)` reads `text` by the strftime directives of `layout` (`%Y-%m-%d %H:%M:%S %z`, `%d/%m/%Y`, `%Q` for an IANA zone name, `%s` for Unix seconds) and answers the `Time` it names. A parsed offset or zone name decides the instant; without one the civil time is read in `location`, or UTC, and a time that location's clock skips or repeats is an error. `Time::format(layout)` writes with the same directives. |
| `add_date` | `fn add_date(unix_ms: i64, location: time::Location, years: i64, months: i64, days: i64) -> Result<i64, errors::Error>` | Adds calendar units and rejects ambiguous or nonexistent results. |
| `parse_rfc3339` | `fn parse_rfc3339(text: String) -> Result<i64, errors::Error>` | Parses an RFC 3339 timestamp into a `SystemTime`. |
| `freeze` | `fn freeze(ms: i64) -> ()` | `freeze(ms)` - pin the wall clock at `ms` since the epoch, so a test over anything time-dependent - a token's expiry, a rate-limit window, a cache's TTL - reads a clock it controls. The monotonic clock and `sleep` are untouched: this pins what the program is told the time is, not how long anything takes. |
| `advance` | `fn advance(ms: i64) -> i64` | `advance(ms) -> i64` - move a frozen wall clock forward and answer the new reading. Freezes at the current reading first when it is not already frozen. |
| `unfreeze` | `fn unfreeze() -> ()` | `unfreeze()` - return to the real wall clock. |
| `is_frozen` | `fn is_frozen() -> bool` | `is_frozen() -> bool` - whether the wall clock is pinned. |
| `now_ms` | `fn now_ms() -> i64` | Wall-clock milliseconds since the Unix epoch. |
| `now_nanos` | `fn now_nanos() -> i64` | Wall-clock nanoseconds since the Unix epoch. |
| `unix_ms` | `fn unix_ms() -> i64` | Current Unix time in milliseconds. |
| `monotonic_ms` | `fn monotonic_ms() -> i64` | Monotonic clock reading in milliseconds. |
| `monotonic_nanos` | `fn monotonic_nanos() -> i64` | Monotonic clock reading in nanoseconds. |
| `since_ms` | `fn since_ms(start_ms: i64) -> i64` | Milliseconds elapsed since an earlier monotonic reading. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

## Time zones

On Unix a zone's rules come from the system's zoneinfo (`TZDIR`, then
`/usr/share/zoneinfo`), so they update with the operating system rather than
with each Gossamer release. Windows and wasm use a copy bundled with the
runtime.

<!-- fragment -->
```gossamer
let paris = Location::lookup("Europe/Paris")?
let here = Location::local()
```

`Location::local()` reads `TZ` as POSIX specifies, rule strings included:
`TZ='<+0330>-3:30'` is +03:30. A `TZ` that names no readable zone means UTC,
as in POSIX and Go. Without `TZ` it is the platform's setting, else UTC.

A program carries the zones it names in string literals
(`Location::lookup("Europe/Paris")` above) and uses them only where the host
has no zoneinfo, as in a `scratch` or distroless image; the host's own rules
win wherever it has them. `tzdata` under `[project]` in `project.toml` chooses
what is carried:

| `tzdata` | Carries |
|---|---|
| `"named"` (default) | The zones the program spells in string literals. |
| `"all"` | The whole database, for zone names read at run time, as Go's `time/tzdata`. |
| `"none"` | Nothing; every zone comes from the host. |

Where the host has no zoneinfo, `Location::local()` reads a `TZ` that names a
carried zone.
