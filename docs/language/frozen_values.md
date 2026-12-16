# `lang::frozen_values`

Status: experimental

`Frozen<T>` shares one read-only value. `Frozen::new(v)` makes one, a copy costs one count, fields and `&self` methods read it in place, and `.get()` copies it out. Writing through it is GT0159.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

Every binding gets its own value: after `let b = a`, changing `b` leaves `a`
alone. Copying a big value field by field adds up when many places hold it,
like a server's configuration in every request. `Frozen<T>` fixes that: all
holders share one value, and nobody writes it.

- `Frozen::new(v)` makes one.
- A copy costs one count. Struct fields, collections, arguments, closures, and
  goroutines can all hold the same value cheaply.
- Read fields and call `&self` methods directly: `site.name`,
  `site.settings.port`, `site.urls.resolve(path)`.
- `site.get()` returns a copy of the whole value, which you can change.
- `{}` prints the value, and `==` compares values.
- You can't write through one. Assigning a field, calling a mutating method,
  or taking `&mut` of a field is [`GT0159`](../toolchain/diagnostics.md#gt0159).

<!-- output: wings route 1 -->
```gossamer
struct Urls {
    routes: Vec<String>

    fn resolve(&self, path: String) -> i64 {
        for i in 0..self.routes.len() {
            if self.routes[i] == path {
                return i
            }
        }
        -1
    }
}

struct Site {
    name: String
    urls: Urls
}

struct Ctx {
    site: Frozen<Site>
    path: String
}

fn view(ctx: Ctx) -> String {
    f"{ctx.site.name} route {ctx.site.urls.resolve(ctx.path)}"
}

fn main() {
    let site = Frozen::new(Site { name: "wings", urls: Urls { routes: #["/", "/a"] } })
    // Each request costs one count, not a copy of the site.
    let ctx = Ctx { site, path: "/a" }
    println(view(ctx))
}
```

A frozen map or list reads in place, without a copy and without a lock:
`f[k]` and `f.get(k)` read a frozen map, `f[i]` a frozen list, and reading
methods such as `len`, `is_empty`, `contains`, and `contains_key` work as they
do on the value itself, and a `for` loop walks it, or a sequence held in a
field below it (`for route in site.routes`), in place. Any number of goroutines
read one at once.

<!-- output: 443\n80\n0\nbob\n2\nada bob -->
```gossamer
fn main() {
    let ports = Frozen::new({ "http": 80, "https": 443 })
    println(ports["https"])
    println(ports.get("http").unwrap_or(0))
    println(ports.get("ftp").unwrap_or(0))
    let names = Frozen::new(#["ada", "bob"])
    println(names[1])
    println(names.len())
    let mut seen = #[]
    for name in names {
        seen.push(name)
    }
    println(seen.join(" "))
}
```

To change one, copy it, change the copy, and freeze it again:

<!-- output: 8080 80 -->
```gossamer
struct Config {
    port: i64
}

fn main() {
    let config = Frozen::new(Config { port: 80 })
    let mut next = config.get()
    next.port = 8080
    let updated = Frozen::new(next)
    println(f"{updated.port} {config.port}")
}
```

Use `Frozen` for values that don't change. For a value goroutines update
together, use [`sync::MutexCell`](../stdlib/sync.md). For cleanup when the
last reference goes, use `impl Drop`.

See [Memory model](../memory.md#frozen-values).
