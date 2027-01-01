# Minilib.Crypto.SHA256

Defined in minilib-crypto@0.10.0

SHA-256 and SHA-224 secure hash function.

Implemented from specification of FIPS PUB 180-4:
https://csrc.nist.gov/files/pubs/fips/180-4/final/docs/fips180-4.pdf

NOTE: FIPS 180-4 (2012) is superseded by FIPS 180-4 (2015), with the only change being
made in the Applicability Clause. There are no changes to the technical specifications.
FIPS 180-4 (2015):
http://dx.doi.org/10.6028/NIST.FIPS.180-4

## Examples

```fix
let message: Array U8 = "Hello world!".get_bytes.pop_back;
let bytes: Array U8 = SHA256::digest(message);
assert_eq(|_|"", "c0535e4be2b79ffd93291305436bf889314e4a3faec05ecffcbb7df31ad9e51a", bytes.to_string_hex);;

// You can use `SHA224::digest` too
let bytes: Array U8 = SHA224::digest(message);
assert_eq(|_|"", "7e81ebe9e604a0c97fef0e4cfe71f9ba0ecba13332bde953ad1c66e4", bytes.to_string_hex)
```

## Values

### namespace Minilib.Crypto.SHA256

#### digest

Type: `Std::Array Std::U8 -> Std::Array Std::U8`

`SHA256::digest(bytes)` computes SHA-256 secure hash function of `bytes`.

#### empty

Type: `Minilib.Crypto.SHA256::SHA256`

An empty SHA-256 hasher.

#### finalize

Type: `Minilib.Crypto.SHA256::SHA256 -> Std::Array Std::U8`

`sha256.finalize` retrieves a final SHA-256 hash value.

#### update

Type: `Std::Array Std::U8 -> Minilib.Crypto.SHA256::SHA256 -> Minilib.Crypto.SHA256::SHA256`

`sha256.update(bytes)` processes `bytes`, and updates its internal state.

### namespace Minilib.Crypto.SHA256::SHA224

#### digest

Type: `Std::Array Std::U8 -> Std::Array Std::U8`

`SHA224::digest(bytes)` computes SHA-224 secure hash function of `bytes`.

## Types and aliases

### namespace Minilib.Crypto.SHA256

#### SHA256

Defined as: `type SHA256 = unbox struct { ...fields... }`

SHA-256 hasher.
Usually it is sufficient to simply call `SHA256:digest(bytes)` without using this structure.

##### field `hash`

Type: `Std::Array Std::U32`

##### field `msglen`

Type: `Std::U64`

##### field `msgbuf`

Type: `Std::Array Std::U8`

## Traits and aliases

## Trait implementations