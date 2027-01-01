# Minilib.Text.Bin

Defined in minilib-binary@0.10.0

Binary String Conversion (such as "00110100")

## Examples

You can use `to_string_bin` to convert an unsigned integer (or a bool array) to a binary string.
Integers are converted in little endian (from LSB to MSB).

```fix
let str = 0xa5_U8.to_string_bin;
assert_eq(|_|"", "10100101", str);;
let str = 0xdeadbeef_U32.to_string_bin;
assert_eq(|_|"", "11110111011111011011010101111011", str);;
let str = 1_U32.to_string_bin;
assert_eq(|_|"", "10000000000000000000000000000000", str);;
let str = [true, false, true, false].to_string_bin;
assert_eq(|_|"", "1010", str)
```

You can use `from_string_bin` to convert a binary string to an unsigned integer (or a bool array).
Whitespaces are ignored.
Integers are converted in little endian (from LSB to MSB).

```fix
let byte: U8 = "10100101".from_string_bin.as_ok;
assert_eq(|_|"", 0xa5_U8, byte);;
let dword: U32 = "11110111011111011011010101111011".from_string_bin.as_ok;
assert_eq(|_|"", 0xdeadbeef_U32, dword);;
let bytes: Array Bool = "1010".from_string_bin.as_ok;
assert_eq(|_|"", [true, false, true, false], bytes)
```

## Values

### namespace Minilib.Text.Bin::FromStringBin

#### from_string_bin

Type: `[a : Minilib.Text.Bin::FromStringBin] Std::String -> Std::Result Std::ErrMsg a`

Trait member of `Minilib.Text.Bin::FromStringBin`

### namespace Minilib.Text.Bin::ToStringBin

#### to_string_bin

Type: `[a : Minilib.Text.Bin::ToStringBin] a -> Std::String`

Trait member of `Minilib.Text.Bin::ToStringBin`

## Types and aliases

## Traits and aliases

### namespace Minilib.Text.Bin

#### trait `a : FromStringBin`

Converts a binary string (for example "0110") to a value. Whitespaces are ignored.

Integers are converted from a binary string in little endian.
In other words, the least significant bits are converted earlier, and
the most significant bits are converted later.

##### method `from_string_bin`

Type: `Std::String -> Std::Result Std::String a`

#### trait `a : ToStringBin`

Converts a value to a binary string (for example "0110").

Integers are converted to a binary string in little endian.
In other words, the least significant bits are converted earlier, and
the most significant bits are converted later.

##### method `to_string_bin`

Type: `a -> Std::String`

## Trait implementations

### impl `Std::Array Std::Bool : Minilib.Text.Bin::FromStringBin`

Converts an array of bits from a binary string.

### impl `Std::Array Std::Bool : Minilib.Text.Bin::ToStringBin`

Converts an array of bits to a binary string (for example "0110").

### impl `Std::U16 : Minilib.Text.Bin::FromStringBin`

### impl `Std::U16 : Minilib.Text.Bin::ToStringBin`

### impl `Std::U32 : Minilib.Text.Bin::FromStringBin`

### impl `Std::U32 : Minilib.Text.Bin::ToStringBin`

### impl `Std::U64 : Minilib.Text.Bin::FromStringBin`

### impl `Std::U64 : Minilib.Text.Bin::ToStringBin`

### impl `Std::U8 : Minilib.Text.Bin::FromStringBin`

### impl `Std::U8 : Minilib.Text.Bin::ToStringBin`