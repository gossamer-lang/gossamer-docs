# `lang::tuples`

Status: experimental

Fixed-length group of values whose element types may differ: `(a, b)` builds one, `t.0` reads an element, `let a, b = pair` and `(k, v)` patterns destructure, and tuples compare, hash, order, and render by their elements.
