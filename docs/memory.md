# Memory model

This page describes how Gossamer stores and frees values. For a gentler
introduction, read [Values and memory](learn/memory.md) first.

Gossamer frees memory with reference counting that the compiler inserts. A
value is freed when its last reference goes away. There is no tracing
garbage collector and no pause. There are no lifetime annotations; the one
borrowing rule is the lexical rule for `&mut` described below.

## Values

Assignment and argument passing copy the value. After `let b = a`, changing
`b` never changes `a`. This is true of every type except the shared handles
described under [Drop](#drop-and-shared-handles) and
[`Frozen`](#frozen-values) values, whose copies all read one value.

Scalars (`bool`, `char`, the integers, the floats) are stored inline. So is a
non-recursive enum: its tag sits beside its fields, with no heap node and no
count. `String`, `Vec`, maps, sets, structs, closures, and recursive enums
live on the heap and are reference counted.

A copy that is only read uses the same storage: a `let` binding or a
parameter that is only read adds a reference and copies nothing. A writable
copy, such as `let mut b = a` or a `mut` parameter, gets separate storage,
nested collections included. When the compiler proves that the original is not used
again, the writable copy takes over its storage instead (see
[Uniqueness](#uniqueness)).

A `Vec`, map, or set copies on write: a copy shares the storage until one side
writes. Copying one costs the same whatever its size. Copying a struct costs
one count per counted field, never the fields' contents.

## Frozen values

`Frozen<T>` is one value that many places read and nothing writes. Copying
it is cheap however big the value is: it only adds to a count. Use it for
configuration every request reads, or a table many goroutines read. Read fields and call `&self` methods
directly; `.get()` copies the value out. Writing through it is `GT0159`. See
[Frozen values](language/frozen_values.md).

## &mut references

`&mut x` gives exclusive access to `x`. A parameter of type `&mut T` writes
through to the caller, and the call site writes `&mut` too:
`sort_in_place(&mut items)`. `&mut` is the only reference. A
`&T` type is an error (`GP0054`), and so is `&x` in an expression
(`GP0055`). Passing or binding a value does not copy it, so write `T` and
`x`. `*x` reads through a `&mut` reference; on a value it is `GT0154`.
`gos check --fix` removes the `&` and the `*`, except where removing a `&`
would change the output: in `let b = &a`, if the code then changes `a` and
uses `b`, `b` would keep the old value.

A named `&mut` reference lasts until the end of its block. While it is
active, reach the value only through the reference:

<!-- output: [0, 2] -->
```gossamer
fn main() {
    let mut xs = [1, 2]
    {
        let r = &mut xs
        r[0] = 0
    }
    println(xs)
}
```

Reading `xs` inside the inner block, while `r` is active, is `GT0053`. Close
the block, as above, to use `xs` again. A reference cannot cross into another
goroutine.

## When values are freed

- **At the last use.** The compiler inserts retains and releases, and a
  liveness pass releases a value after its last use rather than at the end of
  the function. A large structure does not hold memory while unrelated code
  runs.
- **Non-atomic counts by default.** A value used by one goroutine is counted
  without atomic instructions. It switches to atomic counting only when it
  reaches another goroutine.
- **Cycles.** On the compiled tiers, a cycle collector reclaims reference
  cycles. It runs from allocation pressure, measured in allocations rather
  than time, and on demand through `runtime::collect_cycles()`. The bytecode
  VM does not collect cycles. A closure stored in the value it captures is a
  cycle that is never freed (`GL0063`); capture the value weakly with
  `[weak x] || ...`.
- **Weak references.** `x.downgrade()` returns a `Weak<T>` that does not keep
  its referent alive. `w.upgrade()` returns `Some` while the referent exists
  and `None` after. The referent stays alive until the function that took the
  weak returns, so `upgrade()` returns the same on every tier.

## Drop and shared handles

A struct that implements `Drop` is a shared handle. After `let b = a`, both
names refer to the same value: a change through one shows through the other,
and `drop` runs once, when the last reference is gone. Copying a handle only
adds to a count. Use `Drop` for cleanup; for a value many places read and
nothing changes, use [`Frozen`](#frozen-values). A binding holding a handle
lives to the end of its block. `let _guard = lock()` keeps the handle for the
block, and `let _ = lock()` releases it at once. Cloning a handle is
`GT0146`.

## Uniqueness

The compiled tiers prove, per function, which values have exactly one holder.
Nothing changes in what a program computes, but two costs disappear:

- **A copy becomes a move.** When `a` has one holder and is not read again,
  `let b = a` hands `b` the storage instead of copying it.
- **The last use hands over its reference.** Storing a value in a field, a
  container, or a return value at its last use moves the reference instead
  of adding one and later releasing the old one.

Storing a value somewhere and reading the original again, capturing it in a
closure, sending it to another goroutine, writing it to a global, or holding
a reference to it all defeat the proof. The program then copies and counts as
usual. To see what the compiler removed:

```sh
gos build --release --uniqueness-report src/main.gos
```

## Layout

- A recursive enum's heap node has an 8-byte header. An enum with at most four
  variants keeps its tag in the pointer's spare bits, so a two-child tree node
  takes 24 bytes, or 16 inside an arena.
- A struct packs its narrow fields together:
  `struct Cell { alive: bool, next: bool, neighbors: Vec<(i64, i64)> }` takes
  16 bytes.
- A `Vec` created with a small known capacity keeps its header and elements in
  one allocation.

## Arenas

An `arena { }` block allocates from a region and frees the whole region when
the block exits, on every path out of it:

<!-- fragment -->
```gossamer
for _ in 0..1000 {
    arena {
        let tree = build_tree(16)
        total += check(tree)
    }
}
```

- Allocation is a pointer bump.
- Freeing is one step for the whole region, with no walk over the objects.
- Retain and release do nothing for values in the region.
- Arenas nest, and the regions of finished arenas are reused.

Nothing allocated in the block may be used after it ends. The block is a
statement and produces no value. The compiler rejects (`GM0003`) any value
from the block that would escape it: one assigned to an outer binding, pushed
into an outer container, sent on a channel, returned, passed out with
`break`, or captured by a closure or goroutine that outlives the block. The check can reject a correct
program, but it never accepts an escaping one.

Use an arena for work that builds data, reads it, and throws it all away. Let
the block compute a number or a string, and build anything that must survive
outside the block. `runtime::arena_push()` and `runtime::arena_pop()` are the
unchecked low-level form.

## Shared state between goroutines

State that several goroutines change together belongs in one
`sync::MutexCell<T>`. `update(|v| ...)` changes a copy under the lock and
stores it when the closure returns, so a panic leaves the old value in place
and the lock free. A `sync::Mutex` guards a section of code, not a value.

The [concurrency memory model](design/memory_model.md) defines what
goroutines can observe of each other's writes.
