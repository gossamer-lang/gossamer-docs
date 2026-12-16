# Utility libraries

Packages any program can use, whatever it is built for:

| Package | Import | Role |
|---|---|---|
| [trace](../trace/index.md) (`trace-gos`) | `use trace` | Distributed tracing: spans, the W3C `traceparent` header that joins services into one trace, and OTLP JSON for a collector. |

## Where it is used

`trace` depends only on the standard library. [Web](../web/index.md) uses it
to trace each request, and any other program, a worker or a command-line tool,
can start spans of its own and send them to the same collector.
