# `std::math::rand`

Status: experimental

Deterministic pseudo-random number generation.

## Items

| Item | Signature | Description |
|---|---|---|
| `Rng` | `type Rng` | SplitMix64-based RNG. |
| `range` | `fn range(rng: rand::Rng, low: i64, high: i64) -> i64` | `range(rng, low, high) -> i64`: a uniform integer in `low..high`, unbiased (Go's `rand.IntN`, Python's `randrange`). |
| `range_f64` | `fn range_f64(rng: rand::Rng, low: f64, high: f64) -> f64` | `range_f64(rng, low, high) -> f64`: a uniform float in `low..high`. |
| `chance` | `fn chance(rng: rand::Rng, p: f64) -> bool` | `chance(rng, p) -> bool`: true with probability `p`. |
| `choose` | `fn choose<T>(rng: rand::Rng, xs: [T]) -> Option<T>` | `choose(rng, xs) -> Option<T>`: one element at random; `None` for an empty sequence. |
| `shuffle` | `fn shuffle<T>(rng: rand::Rng, xs: &mut Vec<T>)` | `shuffle(rng, &mut xs)`: puts `xs` in a uniformly random order (Fisher-Yates). |
| `sample` | `fn sample<T>(rng: rand::Rng, xs: [T], k: i64) -> Vec<T>` | `sample(rng, xs, k) -> Vec<T>`: `k` distinct elements at random, in the order drawn (Python's `random.sample`). |
| `weighted` | `fn weighted(rng: rand::Rng, weights: [f64]) -> Option<i64>` | `weighted(rng, weights) -> Option<i64>`: an index drawn with probability proportional to its weight; `None` when no weight is positive or one is negative. |
| `normal` | `fn normal(rng: rand::Rng, mean: f64, stdev: f64) -> f64` | `normal(rng, mean, stdev) -> f64`: a normally distributed value (Box-Muller). |
| `exponential` | `fn exponential(rng: rand::Rng, rate: f64) -> f64` | `exponential(rng, rate) -> f64`: an exponentially distributed value with the given rate. |
| `from_os` | `fn from_os() -> Result<rand::Rng, errors::Error>` | `from_os() -> Result<Rng, errors::Error>`: a generator seeded from the host's random source. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
