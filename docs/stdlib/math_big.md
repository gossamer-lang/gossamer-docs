# `std::math::big`

Status: experimental

Arbitrary-precision integers (num-bigint).

## Items

| Item | Signature | Description |
|---|---|---|
| `Int` | `type Int` | Arbitrary-precision signed integer. |
| `Uint` | `type Uint` | Arbitrary-precision unsigned integer. |
| `factorial` | `fn factorial(n: i64) -> big::Uint` | Computes n! as an Int. |
| `int_from_str` | `fn int_from_str(text: String) -> Result<big::Int, errors::Error>` | Parses a decimal string into an Int. |
| `int_from_i64` | `fn int_from_i64(value: i64) -> big::Int` | Converts an i64 into an Int. |
| `int_div` | `fn int_div(a: big::Int, b: big::Int) -> Result<big::Int, errors::Error>` | Truncated quotient of two Ints. |
| `int_rem` | `fn int_rem(a: big::Int, b: big::Int) -> Result<big::Int, errors::Error>` | Remainder of two Ints. |
| `uint_from_str` | `fn uint_from_str(text: String) -> Result<big::Uint, errors::Error>` | Parses a decimal string into a Uint. |
| `uint_from_u64` | `fn uint_from_u64(value: u64) -> big::Uint` | Converts a u64 into a Uint. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
