# `std::text::template`

Status: experimental

Plain-text templates (Go `text/template` style) with no escaping, for configuration, code generation, and mail bodies: `{{ .field }}`, `{{ if }}`/`{{ else }}`, `{{ range }}`, and pipelines. Emit HTML through `html::template`.

## Items

| Item | Signature | Description |
|---|---|---|
| `Template` | `type Template` | A parsed template, rendered any number of times from any goroutine: `Template::parse(source, missing_key: MissingKey = MissingKey::Error)?` (a syntax error names its line and column), then `t.render(data)?`, where `data` is any value with a JSON form (a struct, a map, a `json::Value`), with no escaping. |
| `MissingKey` | `type MissingKey` | What a field or key the data does not hold renders as: `MissingKey::Error` (the default) answers an `Err` naming its path, `MissingKey::Empty` renders nothing there, as Go's default does. A field that holds `null` (an `Option` that is `None`) renders empty under both. |
| `render` | `fn render<T>(source: String, data: T) -> Result<String, errors::Error>` | `render(source, data) -> Result<String, errors::Error>`: parses `source` and renders it once against `data`, a missing field being an `Err`. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

## The template language

Templates follow Go's `text/template`, and render the same on every tier.

| Write | For |
|---|---|
| `{{.name}}`, `{{.post.author.name}}` | A field of the data, or of a field |
| `{{.}}` | The current value |
| `{{$}}`, `{{$.title}}` | The top of the data, from inside `range` or `with` |
| `{{$n := len .items}}`, `{{$n = 2}}` | Declare or set a variable, scoped to the block that declares it |
| `{{if .a}}..{{else if .b}}..{{else}}..{{end}}` | A choice. Empty text, zero, false, an empty list or map, and null are false |
| `{{range .items}}..{{end}}` | Each item, with `.` set to it |
| `{{range $i, $item := .items}}..{{end}}` | Each item with its position (a map gives its key) |
| `{{range .items}}..{{else}}..{{end}}` | The `else` part when there is nothing to walk |
| `{{with .author}}..{{else}}..{{end}}` | A block with `.` set to a value, or the `else` part when it is empty |
| `{{define "name"}}..{{end}}`, `{{template "name" .}}` | Named templates |
| `{{block "name" .}}..{{end}}` | `template` where it stands, its body the default a `define` of the name replaces |
| `{{/* comment */}}` | A comment |
| `{{- .x -}}` | Trim the white space before or after the action |

A pipeline passes a value to a call as its last argument: `{{.name | printf "%q"}}`
is `{{printf "%q" .name}}`, and parentheses group a call inside an action:
`{{if gt (len .items) 1}}`.

Functions:

| Function | Answers |
|---|---|
| `eq a b`, `ne a b` | Whether two values are equal, or not; `eq a b c` is true when `a` equals any of the others |
| `lt`, `le`, `gt`, `ge` | Comparisons of numbers or text |
| `and a b`, `or a b`, `not a` | Logic, answering the value that decided |
| `len x` | The length of a list, map, or text |
| `index x k ..` | The item at a position or key, through each index in turn |
| `slice x i j` | Part of a list or text |
| `print`, `println`, `printf` | Values as text, as Go's `fmt` writes them |
| `html`, `js`, `urlquery` | A value escaped for HTML, JavaScript, or a query string |

`printf` takes the verbs `%v %s %q %d %f %e %g %t %x %X %o %b %c %%`, the
flags `-`, `+`, `0`, and a space, a width, and a precision: `%-6s`, `%03d`,
`%.2f`. A value with no verb of its kind writes as Go does, `%!d(text)`.

A value writes as Go's `%v` writes it: a number or text as it is, a list as
its items separated by spaces, and an object, a struct or a map, as
`map[key:value ...]`.

<!-- output: 0: bolts  x040 for Ada\n1: nuts   x002 for Ada\nseveral\nno tags\nfirst: "bolts"\nmap[name:nuts qty:2] -->
```gossamer
use std::text::template

struct Item {
    name: String
    qty: i64
}

struct Order {
    customer: String
    items: Vec<Item>
    rush: bool
    tags: Vec<String>
}

fn main() {
    let order = Order {
        customer: "Ada"
        items: #[Item { name: "bolts", qty: 40 }, Item { name: "nuts", qty: 2 }]
        rush: false
        tags: #[]
    }
    let source = """
    {{- $who := .customer -}}
    {{range $i, $item := .items}}{{$i}}: {{printf "%-6s x%03d" $item.name $item.qty}} for {{$who}}
    {{end -}}
    {{if .rush}}rush{{else if gt (len .items) 1}}several{{else}}one{{end}}
    {{range .tags}}{{.}}{{else}}no tags{{end}}
    {{with index .items 0}}first: {{.name | printf "%q"}}{{end}}
    {{index .items 1}}
    """
    match template::render(source, order) {
        Ok(text) => println(text)
        Err(e) => println(f"error: {e}")
    }
}
```

A field the data does not hold is an `Err` naming its path, unless the
template is parsed with `MissingKey::Empty`.
