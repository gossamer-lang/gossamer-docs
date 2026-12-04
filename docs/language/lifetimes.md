# Lifetimes (declined)

Explicit lifetime annotations and a borrow checker - declined permanently (SPEC 17.5). References have implicit lexical lifetimes ending at the closing brace, and the lexical `&mut` check is the intended ceiling.

The compiler rejects the spelling with a diagnostic that names the alternative; SPEC section 17.5 lists every declined feature.
