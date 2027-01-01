# Minilib.Crypto.SecureRandom

Defined in minilib-random@0.11.0

Secure random number generator.

Currently only Linux and Emscripten are supported, because it uses
`/dev/urandom` as a secure random source.

## Notes about Emscripten

- Emscripten seems to support `/dev/urandom` even in a web browser.
  So you can use `SecureRandom` in Emscripten.

## Example

```fix
import Minilib.Crypto.SecureRandom;
import Minilib.Monad.State;
import Minilib.Monad.IO;
import Minilib.Monad.Random;
do {
    // SecureRandom requires `IOFail` context
    let secure_random = *SecureRandom::make;
    eval_state_t(secure_random) $ do {
        let arr: Array I64 = *random_array(10, random_I64_range(0, 100));
        println(arr.to_string).lift_io
    }
}.try(eprintln)
```

## Values

### namespace Minilib.Crypto.SecureRandom

#### generate_U64

Type: `Minilib.Crypto.SecureRandom::SecureRandom -> Std::IO::IOFail (Minilib.Crypto.SecureRandom::SecureRandom, Std::U64)`

Generates a random integer of U64.

#### generate_bytes

Type: `Std::I64 -> Minilib.Crypto.SecureRandom::SecureRandom -> Std::IO::IOFail (Minilib.Crypto.SecureRandom::SecureRandom, Std::Array Std::U8)`

Generates a random byte array with specified size.

#### make

Type: `Std::IO::IOFail Minilib.Crypto.SecureRandom::SecureRandom`

Creates a SecureRandom instance.

## Types and aliases

### namespace Minilib.Crypto.SecureRandom

#### SecureRandom

Defined as: `type SecureRandom = unbox struct { ...fields... }`

##### field `data`

Type: `Std::FFI::Destructor Std::IO::IOHandle`

## Traits and aliases

## Trait implementations

### impl `Minilib.Crypto.SecureRandom::SecureRandom : Minilib.Trait.Rng::Rng`