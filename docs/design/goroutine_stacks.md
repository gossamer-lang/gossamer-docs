# Goroutine stack model

Every goroutine runs on its own stackful coroutine
([`gossamer-coro`](https://docs.rs/corosensei) over `corosensei`),
scheduled M:N across a small pool of worker threads. This note explains
how those stacks are sized and grown, and why Gossamer continues a full
stack on a second one rather than copying it, as Go does.

## How a goroutine stack works

A goroutine of a compiled program starts on a **slot**: 512 KiB of address
space beside other slots, with a guard page at the low end. Slots are carved
from arenas of 64 MiB, mapped once and kept. A program that sets
`GOSSAMER_GOROUTINE_STACK=N`, a library build, and every platform but Linux,
macOS and the BSDs reserve a whole stack per goroutine instead, as `main`
does (see below).

- **Lazy commit.** The operating system backs a slot with physical pages
  only as frames touch them. A goroutine that waits a few calls deep holds
  one or two pages.
- **Shared page tables.** Four slots share one page-table page, and all the
  slots of an arena share one mapping. A goroutine costs about 1 KiB of page
  tables and no mapping of its own, so the number of goroutines is bounded
  by memory, not by address space or by the system's mapping limit.
- **The stack never moves.** A frame keeps its address for as long as it
  lives. Nothing relocates a live stack.

### Continuing on a large stack

A slot keeps 256 KiB in reserve. Compiled code checks the room left when it
enters a function that could use the slot up: one that calls itself, directly
or through others, one a function pointer or the runtime can reach, and one
at the end of a long chain of calls. The check reads the thread's stack limit
and compares it with the stack pointer. Functions that only call downward in
a short chain carry no check.

When the check finds the stack pointer below the limit, the call runs again
on a **large stack**: address space for the whole stack limit (1 GiB, or half
the memory the program may use where that is less), committed a page at a
time. The function's frame on the slot waits for the answer. Nothing on a
large stack checks again, so recursion past the limit reaches its guard page
and reports `GX0008`, as it does on `main`.

Three kinds of code take the large stack as soon as they are entered on a
slot, without comparing anything:

- a function whose own frame is large (an array of thousands of elements
  held by value), because its frame cannot be made before a check;
- a function that calls C or a Rust binding, because that code checks
  nothing and may need more than the reserve;
- runtime code that walks a value as deep as the program built it (dropping,
  comparing, hashing or printing a nested value), once the slot runs low.

A goroutine that waits while it is on a large stack keeps that stack until
the call returns. Each worker thread keeps one large stack ready, so a call
that crosses the limit again and again maps nothing.

### `main` and the guard

`main` runs on a stack reserved whole: address space for the stack limit with
a guard page at the low end. A byte-budget recursion guard is armed at the
shallow entry point of each goroutine and travels with it across worker
threads. The bytecode VM consults it on every call, so runaway recursion
there reports `GX0008` before it can reach the guard page. Compiled recursion
that runs out of a large stack reaches the guard page, where the installed
handler reports the same `GX0008` and exits with the same status.

## Why not copyable stacks (Go's approach)

Go starts each goroutine with a tiny (KB-scale) stack and **grows it by
copying**: when a function prologue detects the stack is about to
overflow, the runtime allocates a larger stack, copies the live frames
into it, and rewrites every pointer that referred into the old stack.
This gives Go the best-in-class combination of tiny initial stacks and
unbounded growth, and the ability to shrink stacks back down.

That power has a price Gossamer would have to pay in full, and the
price is much higher here than in Go:

- **Precise stack maps.** Copying a stack means finding and rewriting
  every pointer into it. That requires the compiler to emit precise
  stack maps (which slots hold pointers at every safepoint) for both the
  Cranelift and LLVM backends. Gossamer manages memory with reference
  counting plus arenas, not a tracing garbage collector, so it has
  **no existing stack-map infrastructure to reuse** - it would be built
  from scratch, twice.
- **Native FFI actively fights stack relocation.** Gossamer has
  first-class native bindings (`[rust-bindings]`, the `gos_rt_*` ABI).
  If a goroutine calls into native code that holds a pointer into the
  Gossamer stack, relocating that stack under the call corrupts it. Go
  survives this by switching to a system stack for the duration of a
  cgo call and never moving stacks mid-FFI; Gossamer would have to
  replicate that escape hatch, and it would interact with the M:N
  scheduler and the coroutine stacks in subtle ways.
- **Three tiers, one meaning.** A feature must behave identically on the
  bytecode VM, the Cranelift JIT, and the LLVM AOT backend. The VM does
  not use the machine stack for Gossamer frames the way native code does
  (its frames are heap-backed, and deep recursion there is a clean
  depth-guarded `GX0008` rather than a hardware overflow). "Grow the stack by
  copying frames" is three different problems across the three tiers,
  and unifying them is awkward.

Short stacks that continue on a large one sidestep all three: no stack maps,
no FFI pinning problem (no frame ever moves, and foreign code runs on the
large stack), and the VM keeps its own frames as before.

## Tradeoffs

| Property | Copyable stacks (Go) | Slots that continue (Gossamer) |
|---|---|---|
| Cheap idle goroutines | Best (KB-scale minimum) | Good (one or two pages, about 1 KiB of page tables) |
| Deep recursion | Yes (grows unbounded) | Yes (up to the stack limit) |
| Stack maps required | Yes (large, per-backend) | No |
| Safe with native FFI | Needs a system-stack escape hatch | Yes (foreign code runs on the large stack) |
| Cost in compiled code | A check in most functions | A check in functions that can recurse or be reached through a pointer |
| A call that crosses the limit in a loop | Free after the copy | Switches stacks on each crossing |

A goroutine's floor is a page, not the few hundred bytes a copied stack can
shrink to, and a call that sits exactly at the limit switches stacks each
time it is made. Copyable stacks would win on both, at the price of stack
maps in two backends.
