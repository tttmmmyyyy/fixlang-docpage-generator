# Minilib.Media.Image

Defined in minilib-media@0.10.0

Basic image definitions.

## Values

### namespace Minilib.Media.Image

#### calc_channels_by_format

Type: `Std::String -> Std::I64`

Calculates the number of channels of the specified format.

##### Parameters

- `format`: one of "GRAY", "GA", "AG", "RGB", "BGR", "RGBA", "ARGB", "BGRA", "ABGR"

##### Example

```fix
assert_eq(|_|"", 1, calc_channels_by_format("GRAY"));;
assert_eq(|_|"", 2, calc_channels_by_format("GA"));;
assert_eq(|_|"", 2, calc_channels_by_format("AG"));;
assert_eq(|_|"", 3, calc_channels_by_format("RGB"));;
assert_eq(|_|"", 3, calc_channels_by_format("BGR"));;
assert_eq(|_|"", 4, calc_channels_by_format("RGBA"));;
assert_eq(|_|"", 4, calc_channels_by_format("ARGB"));;
assert_eq(|_|"", 4, calc_channels_by_format("BGRA"));;
assert_eq(|_|"", 4, calc_channels_by_format("ABGR"));;
```

#### calc_index

Type: `Std::I64 -> Std::I64 -> Std::I64 -> Minilib.Media.Image::Image -> Std::I64`

Calculates the sample index specified by x and y coordinates and channel index.

##### Parameters

- `x`: x coordinate
- `y`: y coordinate
- `c`: channel index
- `image`: an image

##### Example

```fix
let image = Image::make(100, 200, "RGB");
assert_eq(|_|"", (20 * 100 + 10) * 3 + 1, image.calc_index(10, 20, 1));;
assert_eq(|_|"", (44 * 100 + 33) * 3 + 2, image.calc_index(33, 44, 2))
```

#### get

Type: `Std::I64 -> Minilib.Media.Image::Image -> Std::U8`

Gets the sample at the specified index.

##### Parameters

- `index`: sample index
- `image`: an image

##### Example

```fix
let image = Image::make(100, 200, "RGB");
let i = image.calc_index(10, 20, 1);
assert_eq(|_|"", 0_U8, image.get(i))
```

#### get_rgb

Type: `Std::I64 -> Minilib.Media.Image::Image -> (Std::U8, Std::U8, Std::U8)`

Gets the three consective samples at the specified index as RGB.

##### Parameters

- `index`: sample index
- `image`: an image

##### Example

```fix
let image = Image::make(100, 200, "RGB");
let i = image.calc_index(10, 20, 0);
let image = image.set(i, 0xaa_U8).set(i+1, 0xbb_U8).set(i+2, 0xcc_U8);
assert_eq(|_|"", (0xaa_U8, 0xbb_U8, 0xcc_U8), image.get_rgb(i))
```

#### make

Type: `Std::I64 -> Std::I64 -> Std::String -> Minilib.Media.Image::Image`

Creates an image with specified size and format.

##### Parameters

- `width`: width of image
- `height`: height of image
- `format`: format of image which is supported in `calc_channels_by_format`.

##### Example

```fix
let image = Image::make(100, 200, "RGB");
assert_eq(|_|"", 100, image.@width);;
assert_eq(|_|"", 200, image.@height);;
assert_eq(|_|"", "RGB", image.@format);;
assert_eq(|_|"", 100 * 200 * 3, image.@data.@size)
```

#### set

Type: `Std::I64 -> Std::U8 -> Minilib.Media.Image::Image -> Minilib.Media.Image::Image`

Sets the sample at the specified index.

##### Parameters

- `index`: sample index
- `value`: sample value
- `image`: an image

##### Example

```fix
let image = Image::make(100, 200, "RGB");
let i = image.calc_index(10, 20, 1);
let image = image.set(i, 0xff_U8);
assert_eq(|_|"", 0xff_U8, image.get(i))
```

#### set_rgb

Type: `Std::I64 -> (Std::U8, Std::U8, Std::U8) -> Minilib.Media.Image::Image -> Minilib.Media.Image::Image`

Sets the three consective samples at the specified index as RGB.

##### Parameters

- `index`: sample index
- `color`: RGB color
- `image`: an image

##### Example

```fix
let image = Image::make(100, 200, "RGB");
let i = image.calc_index(10, 20, 0);
let image = image.set_rgb(i, (0xaa_U8, 0xbb_U8, 0xcc_U8));
assert_eq(|_|"", (0xaa_U8, 0xbb_U8, 0xcc_U8), image.get_rgb(i))
```

## Types and aliases

### namespace Minilib.Media.Image

#### Image

Defined as: `type Image = unbox struct { ...fields... }`

##### field `width`

Type: `Std::I64`

##### field `height`

Type: `Std::I64`

##### field `channels`

Type: `Std::I64`

##### field `format`

Type: `Std::String`

##### field `data`

Type: `Std::Array Std::U8`

## Traits and aliases

## Trait implementations