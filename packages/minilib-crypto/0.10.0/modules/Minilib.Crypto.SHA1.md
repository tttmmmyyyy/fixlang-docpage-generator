# Minilib.Crypto.SHA1

Defined in minilib-crypto@0.10.0

SHA-1 secure hash function.

Implemented from specification of FIPS PUB 180-4:
https://csrc.nist.gov/files/pubs/fips/180-4/final/docs/fips180-4.pdf

NOTE: FIPS 180-4 (2012) is superseded by FIPS 180-4 (2015), with the only change being
made in the Applicability Clause. There are no changes to the technical specifications.
FIPS 180-4 (2015):
http://dx.doi.org/10.6028/NIST.FIPS.180-4

## Examples

```fix
let message: Array U8 = "Hello world!".get_bytes.pop_back;
let bytes: Array U8 = SHA1::digest(message);
assert_eq(|_|"", "d3486ae9136e7856bc42212385ea797094475802", bytes.to_string_hex)
```

## Values

### namespace Minilib.Crypto.SHA1

#### digest

Type: `Std::Array Std::U8 -> Std::Array Std::U8`

`SHA1::digest(bytes)` computes SHA-1 secure hash function of `bytes`.

##### Parameters

- `bytes`: a message

##### Examples

```fix
let message: Array U8 = "Foo bar baz".get_bytes.pop_back;
let bytes: Array U8 = SHA1::digest(message);
assert_eq(|_|"", "b861fddd3d1262c9102b69025accbf5fe887db2f", bytes.to_string_hex)
```

#### empty

Type: `Minilib.Crypto.SHA1::SHA1`

An empty SHA-1 hasher.

#### finalize

Type: `Minilib.Crypto.SHA1::SHA1 -> Std::Array Std::U8`

`sha1.finalize` retrieves a final SHA-1 hash value.

#### update

Type: `Std::Array Std::U8 -> Minilib.Crypto.SHA1::SHA1 -> Minilib.Crypto.SHA1::SHA1`

`sha1.update(bytes)` processes `bytes`, and updates its internal state.

## Types and aliases

### namespace Minilib.Crypto.SHA1

#### SHA1

Defined as: `type SHA1 = unbox struct { ...fields... }`

SHA-1 hasher.
Usually it is sufficient to simply call `SHA1:digest(bytes)` without using this structure.

##### Examples

```fix
let sha1 = SHA1::empty;
let sha1 = sha1.update("Foo ".get_bytes.pop_back);
let sha1 = sha1.update("bar ".get_bytes.pop_back);
let sha1 = sha1.update("baz".get_bytes.pop_back);
let bytes: Array U8 = sha1.finalize;
assert_eq(|_|"", "b861fddd3d1262c9102b69025accbf5fe887db2f", bytes.to_string_hex);;

// same result
let message: Array U8 = "Foo bar baz".get_bytes.pop_back;
let bytes: Array U8 = SHA1::digest(message);
assert_eq(|_|"", "b861fddd3d1262c9102b69025accbf5fe887db2f", bytes.to_string_hex)
```

##### field `hash`

Type: `Std::Array Std::U32`

##### field `msglen`

Type: `Std::U64`

##### field `msgbuf`

Type: `Std::Array Std::U8`

## Traits and aliases

## Trait implementations