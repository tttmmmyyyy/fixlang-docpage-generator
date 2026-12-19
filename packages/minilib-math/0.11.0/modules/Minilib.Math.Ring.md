# Minilib.Math.Ring

Defined in minilib-math@0.11.0

Functions for a ring, for example multiplication or exponent with an integer.

A ring is a mathematical structure which has addition(`add`), subtraction(`sub`),
additive inverse(`neg`), additive unit(`zero`),
multiplication(`mul`), multiplicative unit(`one`).

For details, see [Wikipedia: Ring](https://en.wikipedia.org/wiki/Ring_(mathematics)).

## Values

### namespace Minilib.Math.Ring

#### pow_by_U64

Type: `[a : Std::Mul, a : Std::One] Std::U64 -> a -> a`

`a.pow_by_U64(n)` calculates `a ^ n` by repeating multiplications with `repeat_by_U64`.

##### Example

```fix
import Minilib.Math.BigInt;

let a: I64 = 3;
assert_eq(|_|"", 3486784401, a.pow_by_U64(20_U64));;

let a: BigInt = BigInt::from_I64(3);
let x = a.pow_by_U64(100_U64);
assert_eq(|_|"", "515377520732011331036461129765621272702107522001", x.to_string)
```

#### repeat_by_U64

Type: `(a -> a -> a) -> a -> a -> Std::U64 -> a`

`repeat_by_U64(op, x, a, n)` calculates `x.op(a).op(a)...` for `n` times.
`op` is an associative binary operation.

This function returns the same result as `Iterator::range(0, n).fold(x, |_, x| x.op(a))`,
but faster.

This function uses
[Russian peasant method](https://en.wikipedia.org/wiki/Ancient_Egyptian_multiplication#Russian_peasant_multiplication),
a.k.a. "Doubling algorithm".

##### Example

```fix
let n = 5;
let id: Array I64 = Array::from_map(n, |i| i);   // identity
let p: Array I64 = [2, 3, 4, 1, 0];              // permutation
let compose = |p: Array I64, q: Array I64| Array::from_map(n, |i| p.@(q.@(i)));
let p10000000 = repeat_by_U64(compose, id, p, 10000000_U64);     // repeat permutation
assert_eq(|_| "", [2, 1, 4, 3, 0], p10000000)
```

#### times_by_U64

Type: `[a : Std::Add, a : Std::Zero] Std::U64 -> a -> a`

`a.times_by_U64(n)` calculates `a * n` by repeating additions with `repeat_by_U64`.

##### Example

```fix
let a: String = "abc";
let x = a.times_by_U64(5_U64);
assert_eq(|_| "", "abcabcabcabcabc", x)
```

## Types and aliases

## Traits and aliases

## Trait implementations