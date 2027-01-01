# Minilib.Crypto.SHA512

Defined in minilib-crypto@0.10.0

SHA-512 and SHA-384 secure hash function.

Implemented from specification of FIPS PUB 180-4:
https://csrc.nist.gov/files/pubs/fips/180-4/final/docs/fips180-4.pdf

NOTE: FIPS 180-4 (2012) is superseded by FIPS 180-4 (2015), with the only change being
made in the Applicability Clause. There are no changes to the technical specifications.
FIPS 180-4 (2015):
http://dx.doi.org/10.6028/NIST.FIPS.180-4

## Examples

```fix
let message: Array U8 = "Hello world!".get_bytes.pop_back;
let bytes: Array U8 = SHA512::digest(message);
assert_eq(|_|"", "f6cde2a0f819314cdde55fc227d8d7dae3d28cc556222a0a8ad66d91ccad4aad6094f517a2182360c9aacf6a3dc323162cb6fd8cdffedb0fe038f55e85ffb5b6", bytes.to_string_hex);;

// You can use `SHA384::digest` too
let bytes: Array U8 = SHA384::digest(message);
assert_eq(|_|"", "86255fa2c36e4b30969eae17dc34c772cbebdfc58b58403900be87614eb1a34b8780263f255eb5e65ca9bbb8641cccfe", bytes.to_string_hex)
```

## Values

### namespace Minilib.Crypto.SHA512

#### digest

Type: `Std::Array Std::U8 -> Std::Array Std::U8`

`SHA512::digest(bytes)` computes SHA-512 secure hash function of `bytes`.

#### empty

Type: `Minilib.Crypto.SHA512::SHA512`

An empty SHA-512 hasher.

#### finalize

Type: `Minilib.Crypto.SHA512::SHA512 -> Std::Array Std::U8`

`sha512.finalize` retrieves a final SHA-512 hash value.

#### update

Type: `Std::Array Std::U8 -> Minilib.Crypto.SHA512::SHA512 -> Minilib.Crypto.SHA512::SHA512`

`sha512.update(bytes)` processes `bytes`, and updates its internal state.

### namespace Minilib.Crypto.SHA512::SHA384

#### digest

Type: `Std::Array Std::U8 -> Std::Array Std::U8`

`SHA384::digest(bytes)` computes SHA-384 secure hash function of `bytes`.

## Types and aliases

### namespace Minilib.Crypto.SHA512

#### SHA512

Defined as: `type SHA512 = unbox struct { ...fields... }`

SHA-512 hasher.
Usually it is sufficient to simply call `SHA512:digest(bytes)` without using this structure.

##### field `hash`

Type: `Std::Array Std::U64`

##### field `msglen`

Type: `Std::U64`

##### field `msgbuf`

Type: `Std::Array Std::U8`

## Traits and aliases

## Trait implementations