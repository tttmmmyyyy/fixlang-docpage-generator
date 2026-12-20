# Minilib.Monad.Random

Defined in minilib-random@0.10.0

Random Number Generator Monad

In `MonadRandom` context, you can use `random_U64`, `random_I64`, `random_bytes` etc.
to generate random values.

## Examples

`StateT rg m a` implements the `MonadRandomIF` trait when `rg` implements the `Rng` trait.

`Random`, `XorShift`, and `SecureRandom` are implementations of the `Rng` trait.

So you can use `MonadRandom` context in `State Random a` monad or `StateT SecureRandom IOFail a` monad etc.

```fix
import Random;
import Minilib.Random.XorShift;
import Minilib.Crypto.SecureRandom;
import Minilib.Monad.State;
import Minilib.Monad.Random;

generate_lucky_number_and_bytes: [m: MonadRandom] m (I64, Array U8);
generate_lucky_number_and_bytes = (
   let number = *random_I64_range(50, 100);
   let bytes = *random_bytes(32);
   pure $ (number, bytes)
);

main: IO () = (
  // Mersenne Twister random number generator
  let rnd = Random::init_by_seed(123.u64);
  let (rnd, (number, bytes)) = do {
     generate_lucky_number_and_bytes
  }.run_state(rnd);

  // Light-weight random number generator
  let xs = XorShift::init_by_seed(456.u64);
  let (xs, (number, bytes)) = do {
     generate_lucky_number_and_bytes
  }.run_state(xs);

  do {
     // Secure random number generator, which must be run in `IOFail`.
     let rnd = *SecureRandom::make;
     let (rnd, (number, bytes)) = *do {
         generate_lucky_number_and_bytes
     }.run_state_t(rnd);
     pure()
  }.try(eprintln)
);
```

## Values

### namespace Minilib.Monad.Random

#### random_I64_range

Type: `[m : Minilib.Monad.Random::MonadRandom] Std::I64 -> Std::I64 -> m Std::I64`

`random_I64_range(begin, end)` generates a random integer `r`
such that `begin <= r && r < end`.
if `begin >= end`, it panicks.

##### Example

```fix
eval_state_t(Random::init_by_seed(123.u64)) $ do {
  let val: I64 = *random_I64_range(0, 100);
  println(val.to_string).lift_io
}
```

#### random_U16

Type: `[m : Minilib.Monad.Random::MonadRandom] m Std::U16`

`random_U16` generates a random integer of U8.

##### Example

```fix
eval_state_t(Random::init_by_seed(123.u64)) $ do {
  let val: U16 = *random_U16;
  println(val.to_string).lift_io
}
```

#### random_U32

Type: `[m : Minilib.Monad.Random::MonadRandom] m Std::U32`

`random_U32` generates a random integer of U32.

##### Example

```fix
eval_state_t(Random::init_by_seed(123.u64)) $ do {
  let val: U32 = *random_U32;
  println(val.to_string).lift_io
}
```

#### random_U8

Type: `[m : Minilib.Monad.Random::MonadRandom] m Std::U8`

`random_U8` generates a random integer of U8.

##### Example

```fix
eval_state_t(Random::init_by_seed(123.u64)) $ do {
  let val: U8 = *random_U8;
  println(val.to_string).lift_io
}
```

#### random_array

Type: `[m : Minilib.Monad.Random::MonadRandom] Std::I64 -> m a -> m (Std::Array a)`

`random_array(size, random)` generates a random array of specified size
by performing `random` repeatedly.

##### Example

```fix
eval_state_t(Random::init_by_seed(123.u64)) $ do {
  let arr: Array I64 = *random_array(10, random_I64_range(0, 100));
  println(arr.to_string).lift_io
}
```

#### shuffle

Type: `[m : Minilib.Monad.Random::MonadRandom] Std::Array a -> m (Std::Array a)`

Shuffles an array.

##### Example

```fix
eval_state_t(Random::init_by_seed(123.u64)) $ do {
  let arr: Array I64 = Array::from_map(10, |i| i + 1);
  let arr: Array I64 = *shuffle(arr);
  println(arr.to_string).lift_io
}
```

### namespace Minilib.Monad.Random::MonadRandomIF

#### random_U64

Type: `[m : Minilib.Monad.Random::MonadRandomIF] m Std::U64`

Trait member of `Minilib.Monad.Random::MonadRandomIF`

`random_U64` generates a random integer of U64.

##### Example

```fix
eval_state_t(Random::init_by_seed(123.u64)) $ do {
  let val: U64 = *random_U64;
  println(val.to_string).lift_io
}
```

#### random_bytes

Type: `[m : Minilib.Monad.Random::MonadRandomIF] Std::I64 -> m (Std::Array Std::U8)`

Trait member of `Minilib.Monad.Random::MonadRandomIF`

`random_bytes` generates random bytes of specified size.

##### Example

```fix
eval_state_t(Random::init_by_seed(123.u64)) $ do {
  let bytes: Array U8 = *random_bytes(16);
  println(bytes.to_string).lift_io
}
```

## Types and aliases

## Traits and aliases

### namespace Minilib.Monad.Random

#### trait `MonadRandom = Std::Functor + Std::Monad + Minilib.Monad.Random::MonadRandomIF`

Kind: `*->*`

#### trait `[m : *->*] m : MonadRandomIF`

A trait for a monad that generates random numbers every time.

##### method `random_U64`

Type: `m Std::U64`

`random_U64` generates a random integer of U64.

###### Example

```fix
eval_state_t(Random::init_by_seed(123.u64)) $ do {
  let val: U64 = *random_U64;
  println(val.to_string).lift_io
}
```

##### method `random_bytes`

Type: `Std::I64 -> m (Std::Array Std::U8)`

`random_bytes` generates random bytes of specified size.

###### Example

```fix
eval_state_t(Random::init_by_seed(123.u64)) $ do {
  let bytes: Array U8 = *random_bytes(16);
  println(bytes.to_string).lift_io
}
```

## Trait implementations

### impl `[rg : Minilib.Trait.Rng::Rng, lf1 : Minilib.Trait.Lifter::Lifter, lf2 : Minilib.Trait.Lifter::Lifter, m : Std::Monad, Minilib.Trait.Rng::Rng::RngLift rg m (rg, Std::U64) = lf1, Minilib.Trait.Rng::Rng::RngResult rg (rg, Std::U64) = from1, Minilib.Trait.Lifter::Lifter::LiftFrom lf1 = from1, Minilib.Trait.Lifter::Lifter::LiftTo lf1 = m (rg, Std::U64), Minilib.Trait.Rng::Rng::RngLift rg m (rg, Std::Array Std::U8) = lf2, Minilib.Trait.Rng::Rng::RngResult rg (rg, Std::Array Std::U8) = from2, Minilib.Trait.Lifter::Lifter::LiftFrom lf2 = from2, Minilib.Trait.Lifter::Lifter::LiftTo lf2 = m (rg, Std::Array Std::U8)] Minilib.Monad.State::StateT rg m : Minilib.Monad.Random::MonadRandomIF`

An implementation of `MonadRandomIF` for the `StateT` monad.

A state monad `StateT rg m` can be used as a `MonadRandom`,
if the state `rg` implements `Rng` trait, and the target monad `m` is compatible to `RngResult`.
The result type of `Rng` is lifted to the target monad `m` by the lifter.