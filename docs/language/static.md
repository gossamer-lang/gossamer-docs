# `lang::static`

Status: experimental

Module-level mutable or immutable static slot. A `static mut` is read and written only inside `unsafe { }` (GT0132); state goroutines share lives in a synchronized `static` such as `sync::AtomicI64`.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

A `static` is one value shared by the whole program. Goroutines share it
safely when its type synchronizes itself, such as an atomic:

<!-- output: 2 -->
```gossamer
use std::sync

static HITS: sync::AtomicI64 = sync::AtomicI64::new(0)

fn main() {
    HITS.fetch_add(1)
    HITS.fetch_add(1)
    println(HITS.load())
}
```

Prefer a `const` for a fixed value, and a `sync::MutexCell` passed to the
goroutines that need it for other shared state.
