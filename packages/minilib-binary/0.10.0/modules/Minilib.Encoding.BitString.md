# Minilib.Encoding.BitString

Defined in minilib-binary@0.10.0

BitString

Bit strings are strings whose elements are bits.

In this module, a bit is represented as a boolean, where `true` stands for `1`, and `false` stands for `0`.

## Values

### namespace Minilib.Encoding.BitString

#### append

Type: `Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString`

Concatenates two bit strings into one.

`a.append(b)` concatenates `b` after `a`.

##### Parameters

- `b`: a bit string which is concatenated after `a`.
- `a`: a bit string

##### Example

```fix
let s1: BitString = from_string("01011").as_ok;
let s2: BitString = from_string("0001").as_ok;
let s = s1.append(s2);
assert_eq(|_|"", "010110001", s.to_string)
```

#### append_U64

Type: `Std::U64 -> Std::I64 -> Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString`

Converts an integer to bits of specified length,
and append it to a bit string.

Integers are converted in little endian (from LSB to MSB).

##### Parameters

- `v`: an unsigned integer, which is converted to bits and appended to `s`
- `len`: a bit length with which `v` is converted to bits
- `s`: a bit string

##### Examples

```fix
let s: BitString = from_string("01011").as_ok;
let s = s.append_U64(0x32_U64, 6);
assert_eq(|_|"", "01011010011", s.to_string)
```

#### append_bits

Type: `[i : Std::Iterator, Std::Iterator::Item i = Std::Bool] i -> Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString`

Appends bits after a bit string.

##### Parameters

- `bits`: an iterator of Bool
- `s`: a bit string

##### Examples

```fix
let s: BitString = from_string("01011").as_ok;
let s = s.append_bits([false, false, true].to_iter);
assert_eq(|_|"", "01011001", s.to_string)
```

#### bit_and

Type: `Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString`

Calculates bitwise-AND of two bit strings.
`a.@size` and `b.@size` must be equal.

##### Parameters

- `b`: another bit string
- `a`: a bit string

##### Examples

```fix
let s1: BitString = from_string("0101").as_ok;
let s2: BitString = from_string("0011").as_ok;
let s = s1.bit_and(s2);
assert_eq(|_|"", "0001", s.to_string)
```

#### bit_not

Type: `Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString`

Calculates bitwise-NOT of a bit string.

##### Parameters

- `a`: a bit string

##### Examples

```fix
let s: BitString = from_string("0101001").as_ok;
let s = s.bit_not;
assert_eq(|_|"", "1010110", s.to_string)
```

#### bit_or

Type: `Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString`

Calculates bitwise-AND of two bit strings.
`a.@size` and `b.@size` must be equal.

##### Parameters

- `b`: another bit string
- `a`: a bit string

##### Examples

```fix
let s1: BitString = from_string("0101").as_ok;
let s2: BitString = from_string("0011").as_ok;
let s = s1.bit_or(s2);
assert_eq(|_|"", "0111", s.to_string)
```

#### bit_xor

Type: `Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString`

Calculates bitwise-XOR of two bit strings.
`a.@size` and `b.@size` must be equal.

##### Parameters

- `b`: another bit string
- `a`: a bit string

##### Examples

```fix
let s1: BitString = from_string("0101").as_ok;
let s2: BitString = from_string("0011").as_ok;
let s = s1.bit_xor(s2);
assert_eq(|_|"", "0110", s.to_string)
```

#### empty

Type: `Minilib.Encoding.BitString::BitString`

An empty bit string.

#### from_iter

Type: `[i : Std::Iterator, Std::Iterator::Item i = Std::Bool] i -> Minilib.Encoding.BitString::BitString`

Creates a bit string from an iterator of Bool.

##### Parameters

- `bits`: an iterator of Bool

##### Example

```fix
let s: BitString = from_iter([false, true, false, true, true].to_iter);
assert_eq(|_|"", "01011", s.to_string)
```

#### get

Type: `Std::I64 -> Minilib.Encoding.BitString::BitString -> Std::Bool`

Gets i-th bit.

##### Parameters

- `i`: index
- `s`: a bit string

##### Example

```fix
let s: BitString = from_string("01011").as_ok;
assert_eq(|_|"", false, s.get(2));;
assert_eq(|_|"", true, s.get(3))
```

#### get_bits

Type: `[?o : Std::Iterator, Std::Iterator::Item ?o = Std::Bool] Std::I64 -> Std::I64 -> Minilib.Encoding.BitString::BitString -> ?o`

Retrieves the specified range of a bit string as an iterator of Bool.

##### Parameters

- `begin`: the beginning of the range
- `end`: the end of the range
- `s`: a bit string

##### Example

```fix
let s: BitString = from_string("01010010").as_ok;
let iter = s.get_bits(3, 7);
assert_eq(|_|"", [true, false, false, true], iter.to_array)
```

#### get_sub

Type: `Std::I64 -> Std::I64 -> Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString`

Gets substring of a bit string.

##### Parameters

- `begin`: the begin index
- `end`: the end index
- `a`: a bit string

##### Examples

```fix
let s: BitString = from_string("01011010011").as_ok;
let s = s.get_sub(3, 10);
assert_eq(|_|"", "1101001", s.to_string)
```

#### get_sub_U64

Type: `Std::I64 -> Std::I64 -> Minilib.Encoding.BitString::BitString -> Std::U64`

Gets substring of a bit string as an unsigned 64bit integer.

Integers are converted in little endian (from LSB to MSB).

##### Parameters

- `begin`: the begin index
- `end`: the end index
- `a`: a bit string

##### Examples

```fix
let s: BitString = from_string("01011010011").as_ok;
let v: U64 = s.get_sub_U64(3, 10);
assert_eq(|_|"", 0x4b_U64, v)
```

#### make

Type: `Std::Array Std::U8 -> Std::I64 -> Minilib.Encoding.BitString::BitString`

Creates a bit string from a byte array.
Bits are converted in little endian (from LSB to MSB).

`size` must be in range: `0 <= size && size <= bytes.@size * 8`.

##### Parameters

- `bytes`: a byte array
- `size`: length (in bits) of a bit string.

##### Example

```fix
let s: BitString = BitString::make([0xf1_U8, 0x15_U8], 13);
assert_eq(|_|"", "1000111110101", s.to_string)
```

#### push_back

Type: `Std::Bool -> Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString`

Appends a bit after a bit string.

##### Parameters

- `bit`: a bit
- `s`: a bit string

##### Example

```fix
let s: BitString = from_string("01011").as_ok;
let s = s.push_back(false).push_back(true);
assert_eq(|_|"", "0101101", s.to_string)
```

#### set

Type: `Std::I64 -> Std::Bool -> Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString`

Sets i-th bit.

##### Parameters

- `i`: index
- `bit`: a bit
- `s`: a bit string

##### Example

```fix
let s: BitString = from_string("01011").as_ok;
let s = s.set(2, true).set(4, false);
assert_eq(|_|"", "01110", s.to_string)
```

#### to_iter

Type: `[?o : Std::Iterator, Std::Iterator::Item ?o = Std::Bool] Minilib.Encoding.BitString::BitString -> ?o`

Converts a bit string to an iterator of Bool.

##### Parameters

- `s`: a bit string

##### Example

```fix
let s: BitString = from_string("01011").as_ok;
let iter = s.to_iter;
assert_eq(|_|"", [false, true, false, true, true], iter.to_array)
```

#### truncate

Type: `Std::I64 -> Minilib.Encoding.BitString::BitString -> Minilib.Encoding.BitString::BitString`

Truncates a bit string with the specified length.

##### Parameters

- `size`: length (in bits) of a bit string
- `s`: a bit string

##### Example

```fix
let s: BitString = from_string("0101101").as_ok;
let s = s.truncate(5);
assert_eq(|_|"", "01011", s.to_string)
```

#### zeros

Type: `Std::I64 -> Minilib.Encoding.BitString::BitString`

Creates a bit string of specified length, whose bits are all zeros.

##### Parameters

- `size`: length (in bits) of a bit string

##### Example

```fix
let s: BitString = BitString::zeros(5);
assert_eq(|_|"", "00000", s.to_string)
```

### namespace Minilib.Encoding.BitString::U64

#### from_bits_le

Type: `[i : Std::Iterator, Std::Iterator::Item i = Std::Bool] Std::I64 -> i -> Std::U64`

Converts an unsigned integer from bits in little endian.

##### Parameters

- `len`: length of bits
- `bits`: an iterator of bits

#### to_bits_le

Type: `[?o : Std::Iterator, Std::Iterator::Item ?o = Std::Bool] Std::I64 -> Std::U64 -> ?o`

Converts an unsigned integer to bits in little endian.

##### Parameters

- `len`: length of bits
- `v`: an unsigned integer

## Types and aliases

### namespace Minilib.Encoding.BitString

#### BitString

Defined as: `type BitString = unbox struct { ...fields... }`

A type that reprensents a bit string.

##### field `data`

Type: `Std::Array Std::U8`

##### field `size`

Type: `Std::I64`

## Traits and aliases

## Trait implementations

### impl `Minilib.Encoding.BitString::BitString : Minilib.Text.Bin::FromStringBin`

Converts a bit string from a binary string.

### impl `Minilib.Encoding.BitString::BitString : Minilib.Text.Bin::ToStringBin`

Converts a bit string to a binary string (for example "0110").

### impl `Minilib.Encoding.BitString::BitString : Std::Add`

### impl `Minilib.Encoding.BitString::BitString : Std::Eq`

### impl `Minilib.Encoding.BitString::BitString : Std::FromBytes`

### impl `Minilib.Encoding.BitString::BitString : Std::FromString`

### impl `Minilib.Encoding.BitString::BitString : Std::Indexable`

### impl `Minilib.Encoding.BitString::BitString : Std::ToBytes`

### impl `Minilib.Encoding.BitString::BitString : Std::ToString`

### impl `Minilib.Encoding.BitString::BitString : Std::Zero`