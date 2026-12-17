# Collections

## Vec: a growable list

Write a `Vec` with `#[...]`:

<!-- output: #[3, 1, 4, 1]\n4 3 1\n#[4, 1] -->
```gossamer
let mut nums = #[3, 1, 4]
nums.push(1)
println(nums)
println(f"{nums.len()} {nums[0]} {nums[nums.len() - 1]}")
println(nums[2..4])
```

Indexes start at 0. Reading past the end stops the program with a panic;
`nums.get(i)` returns an `Option` instead. `xs[a..b]` takes the elements from
`a` up to, but not including, `b`.

`#[0; 5]` makes a `Vec` of five zeros. `#[]` is an empty one.

## Arrays: a fixed size

Without the `#`, `[...]` is a fixed-size array. It cannot grow or shrink:

<!-- output: [0, 0, 0, 0] -->
```gossamer
let grid = [0; 4]
println(grid)
```

A function that takes `[i64]` accepts an array, a `Vec`, or a slice of
either.

## Map: keys to values

Write a map with `{key: value, ...}`. `{}` is an empty map.

<!-- output: 36\nNone\n3 -->
```gossamer
let mut ages = { "ada": 36, "bob": 25 }
ages["cy"] = 41
println(ages["ada"])
println("{:?}", ages.get("zed"))
println(ages.len())
```

`m[key]` panics when the key is missing. `m.get(key)` returns an `Option`.

Counting things is common enough to have its own method. `inc` adds one, or
starts at one for a new key:

<!-- output: 3 -->
```gossamer
let mut counts = {}
for word in "a b a c a".split(" ") {
    counts.inc(word)
}
println(counts["a"])
```

## Set: unique values

Write a set with `#{...}`. It holds each value once:

<!-- output: 2 true -->
```gossamer
let mut tags = #{ "red", "blue" }
tags.insert("red")
println(f"{tags.len()} {tags.contains("red")}")
```

A set has no fixed order. When order matters, use a `BTreeSet`.

## Other collections

Pick the type that says what you mean. Build these with `T::new()` or
`T::from([...])`.

| Type | Use it for |
|---|---|
| `Stack` | Last in, first out |
| `Queue` | First in, first out |
| `Deque` | Adding and removing at both ends |
| `MinHeap`, `MaxHeap` | Always taking the smallest or largest item |
| `BTreeMap`, `BTreeSet` | Keys kept in sorted order |

<!-- output: 1 3 -->
```gossamer
let mut heap = MinHeap::from([5, 1, 3])
let smallest = heap.pop()
println(f"{smallest.unwrap()} {heap.peek().unwrap()}")
```

A `BTreeMap` also answers questions about order: the smallest key, and every
key in a range:

<!-- output: first: 5 review\n12 test\n20 ship -->
```gossamer
let mut deadlines = BTreeMap::new()
deadlines.insert(20, "ship")
deadlines.insert(5, "review")
deadlines.insert(12, "test")
let first = deadlines.first_key_value().unwrap()
println(f"first: {first.0} {first.1}")
for (day, task) in deadlines.range(6..21) {
    println(f"{day} {task}")
}
```

## Looping

`for` walks any collection. A map gives you key and value pairs:

<!-- output: ada is 36 -->
```gossamer
let ages = { "ada": 36 }
for (name, age) in ages {
    println(f"{name} is {age}")
}
```

The loop walks the collection as it was when the loop started. Changing the
collection inside the loop does not change which items the loop visits.

## Transforming

`map`, `filter`, and friends on a collection return a new `Vec` right away:

<!-- output: #[50, 30, 80]\n17\ntrue -->
```gossamer
let nums = #[5, 3, 8, 1]
println(nums.filter(|n| n > 2).map(|n| n * 10))
println(nums.sum())
println(nums.any(|n| n > 7))
```

Other useful ones: `find`, `position`, `contains`, `count`, `min`, `max`,
`fold`, `join`, `first`, `last`.

### Lazy iterators

`.iter()` returns a lazy iterator. Each step runs only when something asks for
the next value, so a long chain does not build a list at every stage. A range
is already an iterator. End the chain with `sum`, `collect`, `count`, or
another method that produces a result:

<!-- output: 30\n#[1, 9, 25] -->
```gossamer
println((1..5).map(|i| i * i).sum())
let odd_squares: Vec<i64> = (1..6).filter(|i| i % 2 != 0).map(|i| i * i).collect()
println(odd_squares)
```

Use the eager methods for everyday work, and an iterator when the data is
large or you only need part of it.

## Sorting

<!-- output: #[1, 3, 5, 8]\n#["bo", "ada"]\n#["ada", "bo"] -->
```gossamer
let mut nums = #[5, 3, 8, 1]
nums.sort()
println(nums)

let mut names = #["ada", "bo"]
names.sort_by_key(|n| n.len())
println(names)
names.sort_by(|a, b| a.cmp(b))
println(names)
```

Every sort is stable: items that compare equal keep their order. To sort
largest first, wrap the key in `Reverse`: `sort_by_key(|p| Reverse(p.score))`.

Floats have no plain `sort`, because NaN compares with nothing. Sort them
with `total_cmp`, which puts every value, NaN included, in one order:

<!-- output: #[-1.0, 2.25, 3.5] -->
```gossamer
let mut temps = #[3.5, -1.0, 2.25]
temps.sort_by(|a, b| a.total_cmp(b))
println(temps)
```

## Copies, not shared lists

Assigning a collection gives the new name its own value. Changing one leaves
the other alone:

<!-- output: #[1, 2] #[1, 2, 3] -->
```gossamer
let a = #[1, 2]
let mut b = a
b.push(3)
println(f"{a} {b}")
```

[Values and memory](memory.md) explains why this is cheap.

## Running on every core

Each walk has a parallel twin. Change `map` to `par_map` and the work spreads
across your CPU cores. The answer is the same either way:

<!-- output: #[1, 4, 9, 16] -->
```gossamer
let squares = #[1, 2, 3, 4].par_map(|n| n * n)
println(squares)
```

See [Parallel collections](../parallel.md) for the full set.

## More

[Methods by type](../method_support.md) lists every method on every
collection.
