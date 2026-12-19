# Minilib.Monad.Yield

Defined in minilib-monad@0.14.0

A simple generator monad.

`Yield e a` is a generator monad that yields elements of type `e`,
then terminates with the final result of type `a`.

It is a functor and a monad over type `a`, as well as an iterator of type `e`.

## Example

```fix
// Generates collatz sequence
let collatz: I64 -> Yield I64 () = fix $ |collatz, i| (
    yield(i);;
    if i <= 1 { pure() };
    if i % 2 == 0 { collatz(i/2) } else { collatz(3 * i + 1) }
);
let arr = collatz(7).to_array;   // `collatz(7)` is an iterator of I64
assert_eq(|_|"", [7, 22, 11, 34, 17, 52, 26, 13, 40, 20, 10, 5, 16, 8, 4, 2, 1], arr)
```

## Values

### namespace Minilib.Monad.Yield

#### collect_yield

Type: `Minilib.Monad.Yield::Yield e a -> (Std::Array e, a)`

Collects all elements of a generator.

##### Parameters

* `gen` - The generator.

##### Return value

The array of elements and the final result of the generator.

##### Example

```fix
let gen: Yield I64 String = do {
   yield(123);; yield(456);; pure("done")
};
let (arr, str) = gen.collect_yield;
assert_eq(|_|"", [123, 456], arr);;
assert_eq(|_|"", "done", str)
```

#### fold_yield

Type: `s -> (e -> s -> s) -> Minilib.Monad.Yield::Yield e a -> (s, a)`

Folds the elements of a generator from left to right.

##### Parameters

* `s` - The initial state.
* `body` - The function to be called on the pair of an element and the current state.
* `gen` - The generator to be folded.

##### Return value

The folded state and the final result of the generator.

##### Example

```fix
let gen: Yield I64 String = do {
   yield(123);; yield(456);; pure("done")
};
let (val, str) = gen.fold_yield(0, add);
assert_eq(|_|"", 123 + 456, val);;
assert_eq(|_|"", "done", str)
```

#### take_array

Type: `Std::I64 -> Minilib.Monad.Yield::Yield e a -> (Std::Array e, Minilib.Monad.Yield::Yield e a)`

Collects elements upto the specified count.

##### Parameters

* `count` - The maximum number of elements to be collected.
* `gen` - The generator.

##### Return value

The array of elements and the remaining generator.

##### Example

```fix
let gen: I64 -> Yield I64 () = fix $ |gen, i| (
   yield(i);; gen(i+1)
);
let gen = gen(0);
let (arr, gen) = gen.take_array(4);
assert_eq(|_|"", [0, 1, 2, 3], arr);;
let (arr, gen) = gen.take_array(3);
assert_eq(|_|"", [4, 5, 6], arr)
```

### namespace Minilib.Monad.Yield::MonadYieldIF

#### yield

Type: `[m : Minilib.Monad.Yield::MonadYieldIF] Minilib.Monad.Yield::MonadYieldIF::YieldType m -> m ()`

Trait member of `Minilib.Monad.Yield::MonadYieldIF`

Writes an element to the generator output.

##### Parameters

* `e` - An element to be yielded.

## Types and aliases

### namespace Minilib.Monad.Yield

#### Yield

Defined as: `type Yield e a = unbox union { ...variants... }`

`Yield e a` is a generator monad that yields elements of type `e`,
then terminates with the final result of type `a`.

##### variant `y_pure`

Type: `a`

##### variant `y_yield`

Type: `(e, () -> Minilib.Monad.Yield::Yield e a)`

## Traits and aliases

### namespace Minilib.Monad.Yield

#### trait `MonadYield = Std::Functor + Std::Monad + Minilib.Monad.Yield::MonadYieldIF`

Kind: `*->*`

A trait for the interface of generic generator monads.

#### trait `[m : *->*] m : MonadYieldIF`

A trait for generic generator monads that supports `yield` operation.

##### type `YieldType`

Defined as: `YieldType m`

The type of an element.

##### method `yield`

Type: `Minilib.Monad.Yield::MonadYieldIF::YieldType m -> m ()`

Writes an element to the generator output.

###### Parameters

* `e` - An element to be yielded.

## Trait implementations

### impl `Minilib.Monad.Yield::Yield e : Minilib.Monad.Yield::MonadYieldIF`

`Yield e` is a generator of type `e`.

#### Example

```fix
let gen: Yield I64 () = do { yield(123);; yield(456) };
assert_eq(|_|"", [123, 456], gen.to_array);;
let gen: Yield String () = do { yield("hello");; yield("world") };
assert_eq(|_|"", ["hello", "world"], gen.to_array)
```

### impl `Minilib.Monad.Yield::Yield e : Std::Functor`

`Yield e` is a functor.

Note that `Yield e` supports both `Functor::map` and `Iterator::map`,
but their functionality is completely different.
- `Functor::map(f: a -> b)` transforms `Yield e a` to `Yield e b`.
- `Iterator::map(f: e -> e2)` transforms `Yield e a` to an iterator of type `e2`.
  Note that the final result (of type `a`) is discarded.

#### Example

```fix
let gen: Yield I64 I64 = do {
   yield(123);; yield(456);; pure(789)
};
let (arr, val) = gen.Functor::map(to_string).collect_yield;  // `a` is mapped
assert_eq(|_|"", [123, 456], arr);;
assert_eq(|_|"", "789", val);;
let arr = gen.Iterator::map(to_string).to_array; // `e` is mapped, `a` is discarded
assert_eq(|_|"", ["123", "456"], arr)
```

### impl `Minilib.Monad.Yield::Yield e : Std::Monad`

`Yield e` is a monad.
- `pure` produces a monadic value, which may be the final result.
- `bind` combines two generator outputs.

### impl `Minilib.Monad.Yield::Yield e a : Std::Iterator`

`Yield e a` is an Iterator of type `e`.
Note that iterators do not return the final state, so `a` will be discarded.

#### Example

```fix
let gen: Yield I64 String = do {
   yield(123);; yield(456);; pure("done")
};
let arr = gen.to_array; // final result is discarded
assert_eq(|_|"", [123, 456], arr)
```