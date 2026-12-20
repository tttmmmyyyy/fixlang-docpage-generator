# Minilib.Random.XorShift

Defined in minilib-random@0.10.0

A random number generator which uses Xorshift algorithm.

For details, see: [Wikipedia: Xorshift](https://en.wikipedia.org/wiki/Xorshift)

## Example

```fix
import Minilib.Random.XorShift;
import Minilib.Monad.State;
import Minilib.Monad.IO;
import Minilib.Monad.Random;
eval_state_t(XorShift::init_by_seed(123.u64)) $ do {
  let arr: Array I64 = *random_array(10, random_I64_range(0, 100));
  println(arr.to_string).lift_io
}
```

## Values

### namespace Minilib.Random.XorShift

#### init_by_seed

Type: `Std::U64 -> Minilib.Random.XorShift::XorShift`

Initializes a random number generator by a specified seed.

## Types and aliases

### namespace Minilib.Random.XorShift

#### XorShift

Defined as: `type XorShift = unbox struct { ...fields... }`

A random number generator which uses Xorshift algorithm.

##### field `data`

Type: `Std::U64`

## Traits and aliases

## Trait implementations

### impl `Minilib.Random.XorShift::XorShift : Minilib.Trait.Rng::Rng`