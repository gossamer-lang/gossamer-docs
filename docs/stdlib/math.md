# `std::math`

Status: experimental

Mathematical constants and f64 functions (Go's math package shape).

## Items

| Item | Signature | Description |
|---|---|---|
| `mean` | `fn mean(xs: [f64]) -> Option<f64>` | `mean(xs) -> Option<f64>`: the arithmetic mean, with a compensated sum; `None` for no data. |
| `median` | `fn median(xs: [f64]) -> Option<f64>` | `median(xs) -> Option<f64>`: the middle value, or the mean of the two middle values; `None` for no data. |
| `variance` | `fn variance(xs: [f64]) -> Option<f64>` | `variance(xs) -> Option<f64>`: the sample variance (divides by n - 1), two-pass; `None` below two values. |
| `stdev` | `fn stdev(xs: [f64]) -> Option<f64>` | `stdev(xs) -> Option<f64>`: the sample standard deviation. |
| `pvariance` | `fn pvariance(xs: [f64]) -> Option<f64>` | `pvariance(xs) -> Option<f64>`: the population variance (divides by n). |
| `pstdev` | `fn pstdev(xs: [f64]) -> Option<f64>` | `pstdev(xs) -> Option<f64>`: the population standard deviation. |
| `quantiles` | `fn quantiles(xs: [f64], n: i64 = 4) -> Option<Vec<f64>>` | `quantiles(xs, n = 4) -> Option<Vec<f64>>`: the n - 1 cut points dividing the data into n groups, Python's exclusive method; `None` below two values. |
| `erf` | `fn erf(x: f64) -> f64` | `erf(x) -> f64`: the error function. |
| `erfc` | `fn erfc(x: f64) -> f64` | `erfc(x) -> f64`: the complementary error function, `1 - erf(x)` without its cancellation. |
| `gamma` | `fn gamma(x: f64) -> f64` | `gamma(x) -> f64`: the gamma function; exact for whole numbers up to 21, NaN at zero and the negative integers. |
| `lgamma` | `fn lgamma(x: f64) -> f64` | `lgamma(x) -> f64`: the natural logarithm of the absolute value of the gamma function. |
| `factorial` | `fn factorial(n: i64) -> i64` | `factorial(n) -> i64`: n!, panicking past `i64::MAX`. |
| `comb` | `fn comb(n: i64, k: i64) -> i64` | `comb(n, k) -> i64`: the number of ways to choose k of n without order. |
| `perm` | `fn perm(n: i64, k: i64) -> i64` | `perm(n, k) -> i64`: the number of ways to choose k of n in order. |
| `Complex` | `type Complex` | A complex number of two `f64` parts: `Complex::new(re, im)`, `from_polar(r, theta)`, `+ - * /` and unary `-`, `==`, `abs` (the modulus), `arg`, `conj`, `exp`, `ln`, `sqrt`, `powf`. Prints as `1+2i`. |
| `Decimal` | `type Decimal` | Exact decimal number (`0.1 + 0.2 == 0.3`): `Decimal::parse(text)` (a `Result`), `Decimal::from_i64(n)`, `+ - * /` and unary `-`, comparison and ordering, `round(digits)` and `div_scaled(other, digits)` rounding half to even, `abs`, `is_zero`, `to_f64`; `/` keeps 28 digits after the point. Prints in its shortest exact form. |
| `Rational` | `type Rational` | Exact rational number: `Rational::new(numerator, denominator)` over `big::Int`s, `from_i64`, `from_int`, `from_decimal`, `from_f64(x)` (the float's exact value; an `Err` for NaN and the infinities), and `Rational::parse(text)`, which reads `"3/4"`, `"-3/4"`, and decimal text such as `"1.25"` (a `Result`). `+ - * /` and unary `-`, comparison and ordering, `numerator()` and `denominator()` (lowest terms, the denominator positive; both grow without bound under arithmetic), `abs`, `recip`, `is_zero`, `is_integer`, and `to_f64`, the nearest float with ties to even. A zero denominator, from `new`, `/`, or `recip`, panics as integer division by zero does. Prints as `n/d`, or `n` when the denominator is 1. |
| `PI` | `const PI` | Archimedes' constant π. |
| `E` | `const E` | Euler's number e. |
| `SQRT_2` | `const SQRT_2` | √2. |
| `LN_2` | `const LN_2` | Natural log of 2. |
| `LN_10` | `const LN_10` | Natural log of 10. |
| `PHI` | `const PHI` | Golden ratio φ. |
| `INF` | `const INF` | Positive infinity. |
| `NAN` | `const NAN` | Not-a-number value. |
| `abs` | `fn abs(x: f64) -> f64` | Absolute value of x. |
| `sqrt` | `fn sqrt(x: f64) -> f64` | Square root. |
| `cbrt` | `fn cbrt(x: f64) -> f64` | Cube root. |
| `floor` | `fn floor(x: f64) -> f64` | Largest integer ≤ x. |
| `ceil` | `fn ceil(x: f64) -> f64` | Smallest integer ≥ x. |
| `round` | `fn round(x: f64) -> f64` | Nearest integer, half away from zero. |
| `trunc` | `fn trunc(x: f64) -> f64` | Integer part of x. |
| `sin` | `fn sin(x: f64) -> f64` | Sine (radians). |
| `cos` | `fn cos(x: f64) -> f64` | Cosine (radians). |
| `tan` | `fn tan(x: f64) -> f64` | Tangent (radians). |
| `asin` | `fn asin(x: f64) -> f64` | Arcsine (radians). |
| `acos` | `fn acos(x: f64) -> f64` | Arccosine (radians). |
| `atan` | `fn atan(x: f64) -> f64` | Arctangent (radians). |
| `atan2` | `fn atan2(y: f64, x: f64) -> f64` | Four-quadrant arctangent of y/x. |
| `exp` | `fn exp(x: f64) -> f64` | e^x. |
| `exp2` | `fn exp2(x: f64) -> f64` | 2^x. |
| `ln` | `fn ln(x: f64) -> f64` | Natural logarithm. |
| `log2` | `fn log2(x: f64) -> f64` | Base-2 logarithm. |
| `log10` | `fn log10(x: f64) -> f64` | Base-10 logarithm. |
| `log` | `fn log(x: f64, y: f64) -> f64` | Logarithm with given base. |
| `pow` | `fn pow(x: f64, y: f64) -> f64` | x raised to the power y. |
| `hypot` | `fn hypot(x: f64, y: f64) -> f64` | Euclidean distance √(x²+y²). |
| `rem` | `fn rem(x: f64, y: f64) -> f64` | Floating-point remainder x%y. |
| `is_nan` | `fn is_nan(x: f64) -> bool` | Reports whether x is NaN. |
| `is_inf` | `fn is_inf(x: f64, sign: i64) -> bool` | Reports whether x is infinite. |
| `copysign` | `fn copysign(x: f64, y: f64) -> f64` | Magnitude of x with sign of y. |
| `positive_diff` | `fn positive_diff(x: f64, y: f64) -> f64` | max(x-y, 0). |
| `sinh` | `fn sinh(x: f64) -> f64` | Hyperbolic sine. |
| `cosh` | `fn cosh(x: f64) -> f64` | Hyperbolic cosine. |
| `tanh` | `fn tanh(x: f64) -> f64` | Hyperbolic tangent. |
| `min` | `fn min(x: f64, y: f64) -> f64` | Lesser of two values. |
| `max` | `fn max(x: f64, y: f64) -> f64` | Greater of two values. |
| `clamp` | `fn clamp(x: f64, min: f64, max: f64) -> f64` | Constrain x to the inclusive range [lo, hi]. |
| `LOG2_E` | `const LOG2_E` | Base-2 logarithm of e. |
| `LOG10_E` | `const LOG10_E` | Base-10 logarithm of e. |
| `MAX_F64` | `const MAX_F64` | Largest finite f64 value. |
| `MIN_POSITIVE_F64` | `const MIN_POSITIVE_F64` | Smallest positive normal f64 value. |
| `NEG_INF` | `const NEG_INF` | Negative infinity. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
