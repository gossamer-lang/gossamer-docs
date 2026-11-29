# `std::text::template`

Status: experimental

Plain-text templates (Go `text/template` style) with no escaping, for configuration, code generation, and mail bodies: `{{ .field }}`, `{{ if }}`/`{{ else }}`, `{{ range }}`, and pipelines. Emit HTML through `html::template`.

## Items

| Item | Signature | Description |
|---|---|---|
| `Template` | `type Template` | A parsed template, rendered any number of times from any goroutine: `Template::parse(source, missing_key: MissingKey = MissingKey::Error)?` (a syntax error names its line and column), then `t.render(data)?`, where `data` is any value with a JSON form (a struct, a map, a `json::Value`), with no escaping. |
| `MissingKey` | `type MissingKey` | What a field or key the data does not hold renders as: `MissingKey::Error` (the default) answers an `Err` naming its path, `MissingKey::Empty` renders nothing there, as Go's default does. A field that holds `null` (an `Option` that is `None`) renders empty under both. |
| `render` | `fn render<T>(source: String, data: T) -> Result<String, errors::Error>` | `render(source, data) -> Result<String, errors::Error>`: parses `source` and renders it once against `data`, a missing field being an `Err`. |
