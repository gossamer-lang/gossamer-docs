# MutexCell: state goroutines change together

`sync::MutexCell<T>` owns one value of any type and takes its lock on every
access: alone for a write, shared with other readers for a read. When goroutines share state that must change together, keep
that state in a `MutexCell`. A `sync::Mutex` guards a section of code and
owns no value.

```gossamer
use std::sync::MutexCell

let hits = MutexCell::new(0)
let _ = hits.update(|n| n + 1)
println(hits.get())
```

## Which tool to reach for

| You have | Reach for |
|---|---|
| A value goroutines read and change, whose parts must change together | `sync::MutexCell<T>` |
| A section of code only one goroutine may run at a time, such as writing one file | `sync::Mutex` |
| A value that many goroutines read and few write | `sync::RwLock<T>` |
| A single counter or flag | `sync::AtomicI64`, `AtomicBool`, and the other atomics |
| Values one goroutine hands to another | a channel |

## The API

- `MutexCell::new(v)` builds the cell around `v`.
- `get()` answers a copy of the value.
- `set(v)` replaces the value.
- `update(f)` runs `f` on a copy under the lock, stores what `f` answers,
  and answers it.
- `with(f)` runs `f` on the value and answers what `f` answers, without
  changing the value. Other `with` calls run at the same time; an `update`
  or `set` waits for them, and new readers wait for a waiting `update`.

Copying a cell, passing it to a function, or capturing it in a spawned
closure gives every holder the same value; a `MutexCell` is a handle.

## `update` commits the copy only when the closure returns

`update` hands the closure a copy of the value and stores what the closure
answers once it returns. Until then no other goroutine sees the change, so a
reader never finds the value half updated.

A panic inside the closure stores nothing. The value stays the one the
update began with, and the lock goes back free, so the next goroutine reads
the old value and carries on. A `MutexCell` never poisons.

<!-- output: posted: 50 50\nrefused: true\nafter the panic: 50 50 -->
```gossamer
use std::sync::MutexCell

struct Ledger {
    debits: i64
    credits: i64
}

fn post(ledger: MutexCell<Ledger>, amount: i64) -> Ledger {
    ledger.update(|mut l| {
        l.debits += amount
        if amount > 100 {
            panic("refused")
        }
        l.credits += amount
        l
    })
}

fn main() {
    let ledger = MutexCell::new(Ledger { debits: 0, credits: 0 })
    let posted = post(ledger, 50)
    println(f"posted: {posted.debits} {posted.credits}")
    let worker = spawn(|| post(ledger, 500))
    println(f"refused: {worker.join().is_err()}")
    let l = ledger.get()
    println(f"after the panic: {l.debits} {l.credits}")
}
```

The refused posting added its debit to the copy and then panicked, so the
copy never reached the cell: debits and credits still match.

A `Mutex` released while a panic unwinds is poisoned instead, because the
code it guarded may have left something half written, and every later
`lock()` panics. State that must change together belongs in a `MutexCell`
for exactly this reason.

## Why `x.set(x.get() + 1)` loses writes

`get` takes the lock, reads, and releases it. `set` takes the lock again and
writes. Between the two another goroutine can write, and the `set` then
overwrites that write with a value computed from stale data:

<!-- fragment -->
```gossamer
// Two locks: a write another goroutine makes between them is lost.
let n = counter.get()
counter.set(n + 1)
```

One `update` takes the lock once for the read and the write, so eight
goroutines that each add 500 always reach 4000:

<!-- output: 4000 -->
```gossamer
use {std::errors, std::sync::MutexCell}

fn count(counter: MutexCell<i64>) -> Result<(), errors::Error> {
    cohort {
        for _ in 0..8 {
            spawn(|| {
                for _ in 0..500 {
                    let _ = counter.update(|n| n + 1)
                }
            })
        }
    }
}

fn main() -> Result<(), errors::Error> {
    let counter = MutexCell::new(0)
    count(counter)?
    println(counter.get())
    Ok(())
}
```

`gos check` reports `x.set(x.get() + 1)` on one cell as `GL0066`.

## Do not wrap a cell in a `Mutex`

A `MutexCell` takes its own lock on every call. A `Mutex` held around
nothing but a cell's calls only adds a second lock that every goroutine must
also take, in the same order, to stay clear of a deadlock. Do the whole
change in one `update` instead; `gos check` reports the pattern as
`GL0070`.
