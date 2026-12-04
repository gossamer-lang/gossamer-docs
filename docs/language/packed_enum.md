# `lang::packed_enum`

Status: experimental

`packed enum` stores a fieldless enum in the smallest byte-aligned integer that holds every variant's discriminant, in a vector, an array, a struct field, and a map value; a value in a register is still a word.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

A fieldless enum is a discriminant and nothing else. `packed enum` asks for
that discriminant to be stored at the smallest width that holds every
variant: one byte for up to 256 variants. A vector of five million cells then
takes five million bytes.

```gossamer
packed enum Cell {
    Empty
    Wall
    Door
}

fn main() {
    let mut grid: Vec<Cell> = #[Cell::Empty; 6]
    grid[2] = Cell::Wall
    grid[5] = Cell::Door
    let walls = grid.filter(|c| c == Cell::Wall).len()
    println(f"{grid} {walls} {Cell::Door as u8}")
}
```

```text
#[Empty, Empty, Wall, Empty, Empty, Door] 1 2
```

The width applies wherever the value is stored: a `Vec`, a fixed array, a
struct field, a map value. A value in a local or passed to a function is
still a whole word, so arithmetic on `as u8` and comparisons cost nothing
extra.

A `packed enum` has no payloads; an enum whose variants carry fields is laid
out by its fields.
