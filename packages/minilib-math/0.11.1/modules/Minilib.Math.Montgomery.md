# Minilib.Math.Montgomery

Defined in minilib-math@0.11.1

Montgomery modular multiplication

Using Montgomery form, modular arithmetic becomes faster.
For details, see [Wikipedia: Montgomery modular multiplication](https://en.wikipedia.org/wiki/Montgomery_modular_multiplication).

Montgomery form is `a * R mod N`, where `N` is the modulus for the target modular arithmetic, and `R` is an integer such that `R > N`.
`R` can be chosen such that the division by `R` is easy.
In practive, `R` is a power of two. For example, `R = 2^256` or `R = 2^384`.

## Values

### namespace Minilib.Math.Montgomery::Mont

#### from_BigInt

Type: `Minilib.Math.BigInt::BigInt -> Minilib.Math.Montgomery::MontScheme -> Minilib.Math.Montgomery::Mont`

`Mont::from_BigInt(a,s)` creates a Montgomery form from a big integer `a` and a Montgomery scheme `s`.

#### to_BigInt

Type: `Minilib.Math.Montgomery::Mont -> Minilib.Math.BigInt::BigInt`

Converts a Montgomery form to an integer.

### namespace Minilib.Math.Montgomery::MontScheme

#### get_modulus

Type: `Minilib.Math.Montgomery::MontScheme -> Minilib.Math.BigInt::BigInt`

Gets the modulus from a Montgomery scheme.

#### make

Type: `Std::U64 -> Minilib.Math.BigInt::BigInt -> Minilib.Math.Montgomery::MontScheme`

Creates a Montgomery scheme.

`r_bits` is a base-2 logarithm of `r`. In other words, `r = 2 ^ r_bits`.
`r_bits` should be divisible by `BigNat::_log2_base`.

`n` is the modulus `n`, such that `r > n`.
`r` and `n` should be coprime.

##### Parameters

- `r_bits`: the base-2 logarithm of `r`
- `n`: the modulus

### namespace Minilib.Math.Montgomery::Montgomery

#### from_BigInt

Type: `Minilib.Math.BigInt::BigInt -> Minilib.Math.Montgomery::Montgomery`

Converts a big integer to a non-Montgomery form.

#### from_I64

Type: `Std::I64 -> Minilib.Math.Montgomery::Montgomery`

Converts `I64` to a non-Montgomery form.

#### get_modulus

Type: `Minilib.Math.Montgomery::Montgomery -> Minilib.Math.BigInt::BigInt`

Returns the modulus in a Montgomery form.
Returns zero for a non-Montgomery form.

#### make

Type: `Minilib.Math.BigInt::BigInt -> Minilib.Math.Montgomery::MontScheme -> Minilib.Math.Montgomery::Montgomery`

Converts a big integer and a Montgomery scheme to a Montgomery form.

##### Parameters

- `a`: a big integer
- `s`: a Montgomery scheme

#### nonneg

Type: `Minilib.Math.Montgomery::MontScheme -> Minilib.Math.Montgomery::Montgomery -> Minilib.Math.Montgomery::Montgomery`

Converts to non-negative modulo `s.@n`, if `m` is non-Montgomery form.

##### Parameters

- `s`: a Montgomery scheme
- `m`: a value which is either Montgomery form or non-Montgomery form.

#### to_BigInt

Type: `Minilib.Math.Montgomery::Montgomery -> Minilib.Math.BigInt::BigInt`

Converts a (non-)Montgomery form to a big integer.

## Types and aliases

### namespace Minilib.Math.Montgomery

#### Mont

Defined as: `type Mont = unbox struct { ...fields... }`

Montgomery form

##### field `aR`

Type: `Minilib.Math.BigInt::BigInt`

##### field `s`

Type: `Minilib.Math.Montgomery::MontScheme`

#### MontScheme

Defined as: `type MontScheme = unbox struct { ...fields... }`

Montgomery scheme, which contains several parameters for Montgomery arithmetic.

##### field `r_bits`

Type: `Std::U64`

##### field `r_digits`

Type: `Std::I64`

##### field `n`

Type: `Minilib.Math.BigInt::BigInt`

##### field `ndash`

Type: `Minilib.Math.BigInt::BigInt`

##### field `r2_mod_n`

Type: `Minilib.Math.BigInt::BigInt`

##### field `r3_mod_n`

Type: `Minilib.Math.BigInt::BigInt`

#### Montgomery

Defined as: `type Montgomery = unbox union { ...variants... }`

A type which is either a non-Montgomery form (a big integer) or a Montgomery form.

##### variant `no_mont`

Type: `Minilib.Math.BigInt::BigInt`

##### variant `mont`

Type: `Minilib.Math.Montgomery::Mont`

## Traits and aliases

## Trait implementations

### impl `Minilib.Math.Montgomery::Mont : Std::Add`

### impl `Minilib.Math.Montgomery::Mont : Std::Div`

### impl `Minilib.Math.Montgomery::Mont : Std::Eq`

### impl `Minilib.Math.Montgomery::Mont : Std::Mul`

### impl `Minilib.Math.Montgomery::Mont : Std::Neg`

### impl `Minilib.Math.Montgomery::Mont : Std::Sub`

### impl `Minilib.Math.Montgomery::Mont : Std::ToString`

### impl `Minilib.Math.Montgomery::Montgomery : Std::Add`

### impl `Minilib.Math.Montgomery::Montgomery : Std::Div`

### impl `Minilib.Math.Montgomery::Montgomery : Std::Eq`

### impl `Minilib.Math.Montgomery::Montgomery : Std::Mul`

### impl `Minilib.Math.Montgomery::Montgomery : Std::Neg`

### impl `Minilib.Math.Montgomery::Montgomery : Std::One`

### impl `Minilib.Math.Montgomery::Montgomery : Std::Sub`

### impl `Minilib.Math.Montgomery::Montgomery : Std::ToString`

### impl `Minilib.Math.Montgomery::Montgomery : Std::Zero`