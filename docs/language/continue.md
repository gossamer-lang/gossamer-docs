# `lang::continue`

Skip to the next iteration of the innermost loop.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`continue` ends the current pass of the innermost loop and starts the next
one. `continue 'label` does the same for a labeled outer loop.

<!-- output: 1 3 5  -->
```gossamer
for x in 1..=6 {
    if x % 2 == 0 {
        continue
    }
    print(f"{x} ")
}
println("")
```
