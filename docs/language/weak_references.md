# `lang::weak_references`

Status: experimental

`Weak<T>` downgrade/upgrade handles. `downgrade` pins its referent for the scope that took it and aggregate stores copy, so a weak never observes a member of a reference cycle and `upgrade` answers the same on every tier whenever cycles are collected.

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

`x.downgrade()` returns a `Weak<T>` that refers to `x` without keeping it
alive. `w.upgrade()` returns `Some` while the value exists and `None` after.

A closure captures a value weakly with `[weak name]`. Inside the closure,
`name` is an `Option`. This is how a value stores a closure that refers back
to it without forming a cycle:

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

See [Memory model](../memory.md#when-values-are-freed).
