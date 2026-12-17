# Files and data

Reading a file is one call; parsing JSON, YAML, TOML, or CSV into your own
types is one more. This page covers the common cases. Each module's full
list of functions is in the [standard library reference](stdlib.md).

## Files

`fs::read_to_string(path)` reads text, `fs::read(path)` reads bytes, and
`fs::write(path, bytes)` creates or replaces a file. Each answers a
`Result`:

```gossamer
use std::{errors, fs}

fn main() -> Result<(), errors::Error> {
    let dir = fs::TempDir::new("notes")?
    let path = f"{dir.path()}/todo.txt"
    fs::write(path, "buy milk\ncall Ada\n".as_bytes())?
    for line in fs::read_to_string(path)?.lines() {
        println(f"- {line}")
    }
    Ok(())
}
```

A `TempDir` removes itself and everything in it when the last reference to
it goes. `fs::read_dir(dir)` lists a folder; each entry already carries
`is_file`, `size`, and `path`, so there is no need to ask again.
`fs::walk_dir` visits a whole tree, and `fs::copy_dir` and `fs::move` copy
or move one, across file systems too.

## Large files

`bufio::Reader` reads a file a line at a time, so a large log never sits in
memory whole. `bufio::Writer` collects small writes into larger ones, and
writes what it holds when it is flushed, when its last reference goes, and
when the program exits:

<!-- output: 2 lines mention ERROR -->
```gossamer
use std::{bufio, errors, fs}

fn main() -> Result<(), errors::Error> {
    let dir = fs::TempDir::new("logs")?
    let path = f"{dir.path()}/app.log"
    let mut out = bufio::Writer::new(fs::File::create(path)?)
    for line in #["ok start", "ERROR disk", "ok retry", "ERROR again"] {
        out.write(line + "\n")?
    }
    out.flush()?
    let mut reader = bufio::Reader::new(fs::File::open(path)?)
    let mut errors = 0
    while let Some(line) = reader.read_line()? {
        if line.contains("ERROR") { errors += 1 }
    }
    println(f"{errors} lines mention ERROR")
    Ok(())
}
```

## JSON into your own types

`json::decode::<T>(text)` checks the text against a type and answers it.
Declare only the fields you read, since unknown keys are ignored. A missing
field or a value of the wrong type is an `Err` that names where it is:

<!-- output: Oslo -3.5\ncurrent.temp_c: expected f64, found string -->
```gossamer
use {std::errors, std::encoding::json}

struct Current {
    temp_c: f64
}

struct Weather {
    city: String
    current: Current
}

fn main() -> Result<(), errors::Error> {
    let w = json::decode::<Weather>("{\"city\": \"Oslo\", \"current\": {\"temp_c\": -3.5}, \"source\": \"x\"}")?
    println(f"{w.city} {w.current.temp_c}")
    match json::decode::<Weather>("{\"city\": \"Oslo\", \"current\": {\"temp_c\": \"cold\"}}") {
        Ok(_) => println("decoded")
        Err(e) => println(f"{e}")
    }
    Ok(())
}
```

`json::encode(value)` writes the JSON text back, keeping the fields in the
order they are declared. Attributes adjust the mapping:

| Attribute | Effect |
| --- | --- |
| `#[rename("tempC")]` on a field | reads and writes the key `tempC` |
| `#[rename_all("camelCase")]` on a type | renames every field |
| `#[skip]` on a field | never read or written |
| `#[default]`, `#[default(value)]` on a field | the value used when the key is missing |
| `#[tag("type")]` on an enum | the variant is named by a `type` key inside the object |

A field of type `Option<T>` reads a missing key or `null` as `None`.
`Option<Option<T>>` tells the two apart, which an update request needs:
`None` for absent, `Some(None)` for `null`. A key that appears twice in one
object is an error unless you say which value stands, with
`duplicate_keys: json::DuplicateKeys::UseFirst` or `UseLast`. The `yaml` and
`toml` modules have the same `decode` and `encode`.

## JSON of unknown shape

`json::parse(text)` answers a `json::Value` to walk. `get` and `at` answer
`Option`s, and `json::pointer(doc, "/a/b/0")` reaches a nested value in one
step:

<!-- output: Grace -->
```gossamer
use {std::errors, std::encoding::json}

fn main() -> Result<(), errors::Error> {
    let doc = json::parse("{\"users\": [{\"name\": \"Ada\"}, {\"name\": \"Grace\"}]}")?
    if let Some(name) = json::pointer(doc, "/users/1/name") {
        println(json::as_str(name).unwrap_or(""))
    }
    Ok(())
}
```

## Streams of JSON

A file with one JSON value per line, or a large export, reads one value at a
time with `json::Decoder`:

<!-- output: 3 events, 6 in total -->
```gossamer
use {std::{errors, fs}, std::encoding::json}

struct Event {
    kind: String
    n: i64
}

fn main() -> Result<(), errors::Error> {
    let dir = fs::TempDir::new("events")?
    let path = f"{dir.path()}/events.ndjson"
    fs::write(path, "{\"kind\": \"a\", \"n\": 1}\n{\"kind\": \"b\", \"n\": 2}\n{\"kind\": \"a\", \"n\": 3}\n".as_bytes())?
    let mut decoder = json::Decoder::new(fs::File::open(path)?)
    let mut count = 0
    let mut total = 0
    while let Some(text) = decoder.next_text()? {
        let event = json::decode::<Event>(text)?
        count += 1
        total += event.n
    }
    println(f"{count} events, {total} in total")
    Ok(())
}
```

## CSV

`csv::read(text)` answers the records as rows of strings, and
`csv::write(rows)` writes them back with quoting where a field needs it:

<!-- output: Ada is 36\nGrace is 45 -->
```gossamer
use {std::errors, std::encoding::csv}

fn main() -> Result<(), errors::Error> {
    let rows = csv::read("name,age\nAda,36\nGrace,45\n")?
    for row in rows.iter().skip(1) {
        println(f"{row[0]} is {row[1]}")
    }
    Ok(())
}
```

## Images

`image::decode(bytes)` reads a PNG, JPEG, or GIF into an `Image`, which can
be resized and encoded again. Every image is limited to a number of pixels,
so a small file that claims to be enormous is refused instead of filling
memory; `image::set_max_pixels(n)` changes the limit:

```gossamer
use std::{errors, fs, image}

fn thumbnail(path: String) -> Result<Vec<u8>, errors::Error> {
    let img = image::decode(fs::read(path)?)?
    let small = img.resize(128, 128 * img.height() / img.width())?
    small.encode_png()
}

fn main() {
    match thumbnail("photo.jpg") {
        Ok(png) => println(f"{png.len()} bytes")
        Err(e) => eprintln(f"{e}")
    }
}
```
