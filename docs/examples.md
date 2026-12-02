# Examples

Short, complete programs. Each one runs as written with `gos run`.

## Count words

Read a file, count each word, and print the most common ones:

```gossamer
use std::{env, fs}

fn main() {
    let path = env::args().first().unwrap_or("README.md")
    let text = match fs::read_to_string(path) {
        Ok(text) => text
        Err(e) => {
            eprintln(f"cannot read {path}: {e}")
            return
        }
    }
    let mut counts = {}
    for word in text.to_lowercase().split_whitespace() {
        counts.inc(word)
    }
    let mut pairs = counts.iter().collect::<Vec<(String, i64)>>()
    pairs.sort_by_key(|pair| Reverse(pair.1))
    for (word, n) in pairs.iter().take(5) {
        println(f"{n:>5} {word}")
    }
}
```

## A web server

```gossamer
use {std::http, std::http::router}

fn hello(request: http::Request) -> Result<http::Response, http::Error> {
    Ok(http::Response::text(200, f"hello from {request.path}"))
}

fn main() -> Result<(), http::Error> {
    let routes = router::Router::new()
        .get("/", hello)
        .get("/health", |_r| Ok(http::Response::text(200, "ok")))
    println("listening on http://localhost:8080")
    http::serve("0.0.0.0:8080", routes)
}
```

Run it and visit `http://localhost:8080/`.

## Work in parallel

Check many numbers for primality across every core:

<!-- output: 9592 primes below 100000 -->
```gossamer
fn is_prime(n: i64) -> bool {
    if n < 2 {
        return false
    }
    let mut d = 2
    while d * d <= n {
        if n % d == 0 {
            return false
        }
        d += 1
    }
    true
}

fn main() {
    let primes = (0..100_000).par_filter(|n| is_prime(n))
    println(f"{primes.len()} primes below 100000")
}
```

## Typed JSON

<!-- output: ada is 36\n{"name":"ada","age":37} -->
```gossamer
use std::encoding::json

struct Person {
    name: String
    age: i64
}

fn main() -> Result<(), json::Error> {
    let mut p = json::decode::<Person>("{\"name\": \"ada\", \"age\": 36}")?
    println(f"{p.name} is {p.age}")
    p.age += 1
    println(json::encode(p)?)
    Ok(())
}
```

## More in the repository

The [`examples/`](https://github.com/gossamer-lang/gossamer/tree/main/examples)
directory holds about a hundred programs. Some good places to start:

| File | Shows |
|---|---|
| `control_flow.gos` | Loops, conditions, and `match` |
| `errors.gos` | `Result`, `?`, and wrapping errors |
| `data_structures.gos` | Lists, maps, sets, and the other collections |
| `function_piping.gos` | The <code>&#124;&gt;</code> operator |
| `concurrency.gos` | Goroutines and channels |
| `structured_concurrency.gos` | `cohort` blocks |
| `par_map_mandelbrot.gos` | Parallel collections |
| `file_io.gos` | Reading and writing files |
| `cli_args.gos` | Command-line flags with `std::flag` |
| `json_structs.gos` | JSON with serde attributes |
| `web_server.gos` | An HTTP server with routes |
| `http_client.gos` | Calling a REST API |
| `grep.gos` | A small Unix-style tool |
| `testing.gos` | Tests and assertions |
| `projects/web_service/` | A full project with modules and tests |
