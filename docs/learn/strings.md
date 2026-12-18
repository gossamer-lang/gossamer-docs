# Strings

Gossamer has one string type, `String`. A literal like `"hello"` is already a
`String`, so there is no `.to_string()` step.

## Building text

An `f"..."` string fills each `{...}` with the value of the expression inside
it. Any expression works, including method calls:

<!-- output: Ada has 3 tasks\nAda has 3 tasks -->
```gossamer
let name = "Ada"
let tasks = #["write", "test", "ship"]
println(f"{name} has {tasks.len()} tasks")

let joined = name + " has " + f"{tasks.len()}" + " tasks"
println(joined)
```

`+` joins two strings into a new one. To build long text in a loop, append
with `+=`.

`println`, `print`, and `format` also take a template with `{}` slots, filled
in order:

<!-- output: 3 of 10 -->
```gossamer
println("{} of {}", 3, 10)
```

## Format specs

Put a spec after a `:` inside the braces to control the layout:

<!-- output: [3.14] [   42] [42   ] [00042] [ff] [101] [+5] -->
```gossamer
let pi = 3.14159
let n = 42
println(f"[{pi:.2}] [{n:>5}] [{n:<5}] [{n:05}] [{255:x}] [{5:b}] [{5:+}]")
```

| Spec | Meaning |
|---|---|
| `.2` | Two digits after the decimal point |
| `>5` `<5` `^5` | Right-, left-, or center-align in 5 columns |
| `*>8` | Pad with `*` instead of spaces |
| `05` | Pad a number with zeros to 5 digits |
| `x` `b` `o` `e` | Hex, binary, octal, scientific |
| `+` | Always show the sign |
| `?` | Debug form: quotes strings, so empty text and stray spaces show |

To write a literal brace, double it: `{{` and `}}`.

## Printing any value

`{}` prints any value, including collections, structs, and enums, in the
same form you would write to build it. The exception is an `Option` or a
`Result` on its own: `{}` refuses it. Take the value out first, or write
`{x:?}` to show `Some(..)` or `None`. Inside a collection, an `Option` prints
as usual:

<!-- output: #[1, 2] {"ada": 1} #[Some("x")] (3, 4) -->
```gossamer
let scores = { "ada": 1 }
let point = (3, 4)
println(f"{#[1, 2]} {scores} {#[Some("x")]} {point}")
```

## Multi-line strings

A `"""` string spans several lines. Each line loses the indentation of the
closing `"""`, so the text can sit indented in your code:

<!-- output: roses are red\nviolets are blue -->
```gossamer
fn main() {
    let poem = """
    roses are red
    violets are blue
    """
    println(poem)
}
```

`f"""..."""` works the same way and fills in `{...}` values.

## Common methods

<!-- output: hi!\nHELLO\ntrue\ntrue\nJello\n#["a", "b", "c"]\nx-y -->
```gossamer
println("  hi ".trim() + "!")
println("hello".to_uppercase())
println("hello".contains("ell"))
println("hello".starts_with("he"))
println("hello".replace("h", "J"))
println("a,b,c".split(","))
println(#["x", "y"].join("-"))
```

A method returns a new string. It never changes the string you call it on, so
use what it returns: `let clean = raw.trim()`.

## Characters and bytes

A string is UTF-8 text. `len()`, indexing, and `for` work in characters
(Unicode scalar values). `byte_len()` counts bytes:

<!-- output: 5 6 é\nh é l l o  -->
```gossamer
let word = "héllo"
println(f"{word.len()} {word.byte_len()} {word[1]}")
for c in word {
    print(f"{c} ")
}
println("")
```

Some methods, such as `substring` and `byte_at`, take byte offsets instead.
Do not mix the two kinds of position.

## Turning text into numbers

`to_i64`, `to_f64`, and `to_bool` return an `Option`. You get `None` when the
text is not a valid number:

<!-- output: Some(42)\nNone\n0 -->
```gossamer
println("{:?}", "42".to_i64())
println("{:?}", "forty".to_i64())
println("forty".to_i64().unwrap_or(0))
```

[Errors](errors.md) shows other ways to handle the `None` case.

## More

The [`strings`](../stdlib/strings.md), [`unicode`](../stdlib/unicode.md), and
[`regex`](../stdlib/regex.md) modules cover searching, splitting, character
classes, and regular expressions.
