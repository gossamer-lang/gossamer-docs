# Dates and times

`std::time` keeps two kinds of time apart. A `Duration` with an `Instant`
measures how long something took, and is unaffected by changes to the
clock. A `Time` is a moment on the calendar, read in a time zone.

## Measuring

<!-- output: fast enough -->
```gossamer
use std::time

fn main() {
    let start = time::Instant::now()
    let mut total = 0
    for n in 0..1_000 { total += n }
    let took = start.elapsed()
    if took < time::Duration::from_secs(1) && total > 0 {
        println("fast enough")
    }
}
```

`time::sleep(ms)` pauses the current goroutine only. `time::Ticker::new(d)`
delivers a tick every `d`, read with `while let Some(n) = ticker.recv()`,
and `time::after(d)` is a timeout arm in a `select`.

## Calendar time

`time::Time::now()` is the current moment. `format` and `time::parse` use
strftime directives (`%Y-%m-%d %H:%M`), and a `Time` keeps the offset it was
written with:

<!-- output: 2024-06-01 08:00 -0400\n2024-06-01T12:00:00Z -->
```gossamer
use {std::errors, std::time}

fn main() -> Result<(), errors::Error> {
    let t = time::parse("%Y-%m-%d %H:%M %z", "2024-06-01 08:00 -0400")?
    println(t.format("%Y-%m-%d %H:%M %z")?)
    println(t.utc().format_rfc3339()?)
    Ok(())
}
```

`Time::parse_rfc3339` and `format_rfc3339` read and write the form APIs and
JSON use.

## Time zones

`time::Location::lookup("Europe/Paris")` finds a zone by its IANA name, and
`t.in_location(zone)` reads the same moment there:

<!-- output: 14:00 CEST in Paris, 08:00 EDT in New York -->
```gossamer
use {std::errors, std::time}

fn main() -> Result<(), errors::Error> {
    let t = time::Time::parse_rfc3339("2024-06-01T12:00:00Z")?
    let paris = t.in_location(time::Location::lookup("Europe/Paris")?)
    let new_york = t.in_location(time::Location::lookup("America/New_York")?)
    println(f"{paris.format("%H:%M %Z")?} in Paris, {new_york.format("%H:%M %Z")?} in New York")
    Ok(())
}
```

Zones come from the system's time zone database. A program also carries
every zone named in a string literal, so it works in a container with no
database. `tzdata = "all"` under `[project]` carries every zone, for names
read at run time.

## Adding days and months

A day on the calendar is not always 24 hours: a daylight-saving change makes
one 23 or 25. `t.add_date(years, months, days)` moves the date and keeps the
time of day. Adding a `Duration` of whole days moves by elapsed hours, and
the compiler points out that difference (GL0069):

<!-- output: 2024-03-11 09:00 EDT -->
```gossamer
use {std::errors, std::time}

fn main() -> Result<(), errors::Error> {
    let zone = time::Location::lookup("America/New_York")?
    let t = time::parse("%Y-%m-%d %H:%M", "2024-03-10 09:00", location: Some(zone))?
    println(t.add_date(0, 0, 1)?.format("%Y-%m-%d %H:%M %Z")?)
    Ok(())
}
```

`add_date` returns an `Err` when the new date lands on a time the zone skips
or repeats, rather than guessing.
