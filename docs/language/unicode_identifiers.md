# `lang::unicode_identifiers`

Status: experimental

Identifiers follow UAX #31 (matches Rust 2024).

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->

A name may use letters from any script, as in Rust. A name that mixes scripts,
such as `is_аdmin` with a Cyrillic `а`, or that looks the same as another name
in the file, is GP0071, so look-alike names cannot hide in code review.
