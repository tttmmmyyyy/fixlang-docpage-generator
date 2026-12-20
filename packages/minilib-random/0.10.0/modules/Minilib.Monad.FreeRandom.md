# Minilib.Monad.FreeRandom

Defined in minilib-random@0.10.0

Free Random Monad.

The `FreeRandom` monad can be used in situations where polymorphic types
are not supported (such as in API interfaces).

`FreeRandom` can be used within a `MonadRandom` context. When used, it records
a sequence of operations (such as `random_bytes` or `random_I64_range`)
without actually generating any random values ​​at that stage.

By subsequently interpreting (executing) the `FreeRandom` structure within
an actual `MonadRandom` context, you can generate the actual random values.

## Examples

```fix
import Random;
import Minilib.Monad.Random;
import Minilib.Monad.FreeRandom;
import Minilib.Monad.State;

generate_lucky_number_and_bytes: [m: MonadRandom] String -> m (String, I64, Array U8);
generate_lucky_number_and_bytes = |name| (
   let number = *random_I64_range(50, 100);
   let bytes = *random_bytes(number);
   let bytes = bytes.map(|x| x.bit_and(0x7f_U8));  // clear MSB
   pure $ (name, number, bytes)
);

main: IO () = (
   // We don't have a real random generator yet...
   let alice_data: FreeRandom (String, I64, Array U8) = generate_lucky_number_and_bytes("alice");
   // At this moment, the random values are not generated yet

   // After some time, a real random generator is available
   let rnd = Random::init_by_seed(123.u64);
   let (rnd, (name, number, bytes)) = do {
      alice_data.interpret
   }.run_state(rnd);
   assert_eq(|_|"name", "alice", name);;
   assert_eq(|_|"number", number, bytes.@size);;
   assert_eq(|_|"bytes", true, bytes.to_iter.check_all(|x| x.bit_and(0x80_U8) == 0_U8))
);
```

## Values

### namespace Minilib.Monad.FreeRandom::FreeRandom

#### interpret

Type: `[m : Minilib.Monad.Random::MonadRandom] Minilib.Monad.FreeRandom::FreeRandom a -> m a`

Interprets operations recorded in a `FreeRandom` structure in a
`MonadRandom` context.

##### Parameters

- `fr`: a `FreeRandom` structure

## Types and aliases

### namespace Minilib.Monad.FreeRandom

#### FreeRandom

Defined as: `type FreeRandom a = box union { ...variants... }`

Free Random Monad.

This type may be used in a situation such as polymorphic types cannot be used,
for example an interface of an API.

##### variant `fr_pure`

Type: `a`

##### variant `fr_u64`

Type: `Std::U64 -> Minilib.Monad.FreeRandom::FreeRandom a`

##### variant `fr_bytes`

Type: `(Std::I64, Std::Array Std::U8 -> Minilib.Monad.FreeRandom::FreeRandom a)`

## Traits and aliases

## Trait implementations

### impl `Minilib.Monad.FreeRandom::FreeRandom : Minilib.Monad.Random::MonadRandomIF`

### impl `Minilib.Monad.FreeRandom::FreeRandom : Std::Functor`

### impl `Minilib.Monad.FreeRandom::FreeRandom : Std::Monad`