# Values and memory

Gossamer frees each value as soon as nothing uses it. You never free memory
by hand or write lifetimes, and the program never pauses for a garbage
collector. This page covers the few rules you need to know.

## Every value is your own

Assigning a value or passing it to a function gives the receiver its own
value. Changing one never changes the other:

<!-- output: #[1, 2] #[1, 2, 3] -->
```gossamer
let a = #[1, 2]
let mut b = a
b.push(3)
println(f"{a} {b}")
```

This holds for numbers, strings, collections, structs, and enums alike.

Copying a large collection on every assignment would be slow, so Gossamer
copies only when it has to. A name that only reads the value shares the
original storage, so passing a list to a function that reads it costs
nothing. A copy happens when a `let mut` or `mut` name gets the value, and
even that is skipped when the original is never used again.

`clone()` exists for the rare case where you want a second value from one you
still plan to change. Passing a value twice never needs it.

## Sharing one value

Put a value that many places read and nothing changes, like a server's
settings, in a `Frozen`. All copies read the same value, and each copy costs
one count:

<!-- output: 8080 8080 -->
```gossamer
struct Settings {
    port: i64
    hosts: Vec<String>
}

fn port_of(settings: Frozen<Settings>) -> i64 {
    settings.port
}

let settings = Frozen::new(Settings { port: 8080, hosts: #["a", "b"] })
let copy = settings
println(f"{port_of(copy)} {settings.port}")
```

You can't write through a `Frozen` value. To change one, call `.get()`,
change the copy, and freeze it again. See
[Frozen values](../language/frozen_values.md).

## Changing the caller's value

`&mut` is the one way for a function to change a value it was given. You
write it in the signature and at the call:

<!-- output: Counter { hits: 2 } -->
```gossamer
struct Counter {
    hits: i64
}

fn record(c: &mut Counter) {
    c.hits += 1
}

fn main() {
    let mut c = Counter { hits: 0 }
    record(&mut c)
    record(&mut c)
    println(c)
}
```

A parameter is either a plain value or `&mut`. A function that only reads
takes the value itself; there is no read-only `&` parameter.

## When memory is freed

Gossamer counts how many places hold each value. When the count drops to
zero, the value is freed on the spot. You can tell exactly when that happens,
which matters for things like files and connections.

A type that implements `Drop` gets a `drop` method that runs at that moment.
Such a type is a shared handle: assigning it shares the one value instead of
copying it, and `drop` runs once, when the last holder goes away:

<!-- output: using db\nreleased db\ndone -->
```gossamer
struct Connection {
    name: String
}

impl Drop for Connection {
    fn drop(&mut self) {
        println(f"released {self.name}")
    }
}

fn main() {
    {
        let conn = Connection { name: "db" }
        let same = conn
        println(f"using {same.name}")
    }
    println("done")
}
```

A generic type or an enum cannot implement `Drop`. Give it a
`runtime::Guard` instead: the guard runs its closure when the last holder of
the value goes away:

<!-- output: running\nreleased the lock file\ndone -->
```gossamer
use std::runtime

enum Job {
    Running(runtime::Guard)
    Idle
}

fn main() {
    {
        let job = Job::Running(runtime::Guard::new(|| println("released the lock file")))
        match job {
            Job::Running(_) => println("running")
            Job::Idle => println("idle")
        }
    }
    println("done")
}
```

## Cycles and weak references

Two values that hold each other form a cycle, and counting alone cannot
free them. The common case is a closure stored in the value it uses, such as
a button that refers to itself in its click handler. That cycle is never
freed, so capture the value weakly instead:

<!-- output: clicked save -->
```gossamer
struct Button {
    label: String
    on_click: Option<Fn() -> String> = None
}

fn main() {
    let mut b = Button { label: "save" }
    b.on_click = Some([weak b] || match b {
        Some(button) => f"clicked {button.label}"
        None => "gone"
    })
    if let Some(handler) = b.on_click {
        println(handler())
    }
}
```

Inside the closure, `b` is an `Option`: `Some` while the button exists,
`None` after it is gone. The linter warns you (`GL0063`) when a closure
creates this kind of cycle.

For data structures, `x.downgrade()` gives a `Weak` handle and `w.upgrade()`
turns it back into an `Option`.

## Arenas

An `arena { }` block allocates everything inside it from one region and frees
the whole region when the block ends. Use it for a large group of short-lived
values, such as a tree you build, measure, and throw away:

<!-- output: 6 -->
```gossamer
fn main() {
    let mut total = 0
    arena {
        let xs = #[1, 2, 3]
        total = xs.sum()
    }
    println(total)
}
```

Nothing created inside the arena may escape it. The compiler rejects code
that tries (`GM0003`). Plain values such as numbers can leave, as `total` does
here.

You rarely need an arena. Write the code without one first, and add it when
profiling shows that allocation is the bottleneck.

## More

[Memory model](../memory.md) describes the reference counting, the cycle
collector, and how each part of the runtime handles memory.
