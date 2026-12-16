# trace-gos

Distributed tracing in the W3C trace-context format. A `Tracer` hands out
spans and keeps each one that ends. A span crosses to another service as a
`traceparent` header, so both ends of a request land in one trace, and an
ended span exports as the JSON an OpenTelemetry (OTLP/HTTP) collector accepts.

```toml
[dependencies]
"github.com/gossamer-lang/trace-gos" = { git = "https://github.com/gossamer-lang/trace-gos", tag = "v0.1.0" }
```

```gossamer
use trace
```

It needs Gossamer 0.86.0 or newer.

## Spans

```gossamer
use trace

fn main() {
    let tracer = trace::Tracer::new()
    let mut span = tracer.start_span("GET /cart")
    span.set_attribute("http.method", "GET")
    span.set_status(trace::SpanStatus::Ok)
    let ended = span.end()
    println(ended.to_otlp_json())
}
```

A span carries a name, attributes, a status and its start time. Setting an
attribute again replaces its value. `end()` records the span with the tracer
that started it and returns the finished record, an `EndedSpan`.

| Status | Meaning |
|---|---|
| `SpanStatus::Unset` | Nothing was reported; a new span has this status |
| `SpanStatus::Ok` | The work succeeded |
| `SpanStatus::Error(message)` | The work failed, and why |

## Across Services

The calling service sends its span's context as a `traceparent` header. The
service that receives the header starts its own span as a child of it:

```gossamer
use trace

fn handle(tracer: trace::Tracer, traceparent: String) {
    let mut span = match trace::SpanContext::parse_traceparent(traceparent) {
        Some(parent) => tracer.start_span_with_parent("load cart", parent)
        None => tracer.start_span("load cart")
    }
    span.set_attribute("cart.items", "3")
    let _ = span.end()
}

fn main() {
    let tracer = trace::Tracer::new()
    let request = tracer.start_span("GET /cart")
    handle(tracer, request.context().to_traceparent())
    let _ = request.end()
    println(f"{tracer.ended_spans().len()} spans")
}
```

`parse_traceparent` returns `None` for a malformed header, an all-zero
identifier, or a version other than `00`. A child span is sampled when its
parent is.

## Exporting

A `Tracer` is a shared handle: every copy of it, and every span it starts,
records into one list, from any goroutine. `ended_spans()` reads that list.
`drain_ended_spans()` also empties it, for a program that sends spans in
batches:

<!-- fragment -->
```gossamer
let mut exporter = tracer
for span in exporter.drain_ended_spans() {
    println(span.to_otlp_json())
}
```

`to_otlp_json()` returns one span object. A collector takes spans inside an
OTLP request body (`resourceSpans`, `scopeSpans`, `spans`), which the program
builds and sends. A tracer keeps every ended span until it is drained, so a
long-running server drains it regularly.

## Used By

[web-gos](../web/index.md) records one span per HTTP request with it, through
`web::tracing`.

## Source

<https://github.com/gossamer-lang/trace-gos>
