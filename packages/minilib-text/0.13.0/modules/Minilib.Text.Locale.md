# Minilib.Text.Locale

Defined in minilib-text@0.13.0

Locale management functions.

The classification functions of wide characters are affected by LC_CTYPE locale,
so you should set proper locale by calling `with_locale`, `init_locale`, `set_locale` etc.

For details, see the documentation of [Minilib.Text.WideChar](Minilib.Text.WideChar.md) module.

## Example

```fix
import Minilib.Text.WideChar;
import Minilib.Text.Unicode;

let val = locale_C_UTF8;
with_locale(lc_ctype, val, do {
   pure();; // make it lazy to wait for the locale to be initialized
   let wchar = "Ａ".to_wide_char;    // U+FF21 FULLWIDTH LATIN CAPITAL LETTER A
   assert_eq(|_|"", true, WideChar::is_alpha(wchar)).lift
})
```

## Notes

### Linux

- Linux reports errors when unknown locale such as "xx_YY.UTF-8" is passed to
  `set_locale` function.

### Emscripten

- Emscripten reports no error when unknown locale such as "xx_YY.UTF-8" or "ja_JP.UTF-8"
  is passed to `set_locale` function, but it has no effect.
- Emscripten returns "C" when "C.UTF-8" is passed to `set_locale` function
  with category other than "LC_CTYPE".

## Values

### namespace Minilib.Text.Locale

#### get_locale

Type: `Std::String -> Std::IO::IOFail Std::String`

Queries the program's current locale.

This function is implemented by passing NULL pointer to the second argument of `setlocale(3)`.

For details, see Linux manual page for [setlocale(3)](https://man7.org/linux/man-pages/man3/setlocale.3.html).

##### Parameters

- `category_name`: The name of the category. (For example, "LC_ALL", "LC_COLLATE", "LC_CTYPE", "LC_MESSAGES", "LC_MONETARY", "LC_NUMERIC", "LC_TIME")

#### init_locale

Type: `Std::IO ()`

Sets the program's current locale by the default value.

This function is equivalent to `set_locale(lc_all, locale_default)`,
ignoring the return value and/or any errors.

#### lc_all

Type: `Std::String`

A constant string that represents the locale category "LC_ALL"

#### lc_collate

Type: `Std::String`

A constant string that represents the locale category "LC_COLLATE"

#### lc_ctype

Type: `Std::String`

A constant string that represents the locale category "LC_CTYPE"

#### lc_messages

Type: `Std::String`

A constant string that represents the locale category "LC_MESSAGES"

#### lc_monetary

Type: `Std::String`

A constant string that represents the locale category "LC_MONETARY"

#### lc_numeric

Type: `Std::String`

A constant string that represents the locale category "LC_NUMERIC"

#### lc_time

Type: `Std::String`

A constant string that represents the locale category "LC_TIME"

#### locale_C

Type: `Std::String`

A constant string that represents the locale "C".

#### locale_C_UTF8

Type: `Std::String`

A constant string that represents the locale "C.UTF-8".

#### locale_default

Type: `Std::String`

A constant string that represents the locale "", which is an implementation-defined native environment.

#### set_locale

Type: `Std::String -> Std::String -> Std::IO::IOFail Std::String`

Sets the program's current locale.

For details, see Linux manual page for [setlocale(3)](https://man7.org/linux/man-pages/man3/setlocale.3.html).

##### Parameters

- `category_name`: The name of the category. (For example, "LC_ALL", "LC_COLLATE", "LC_CTYPE", "LC_MESSAGES", "LC_MONETARY", "LC_NUMERIC", "LC_TIME")
- `locale`: The locale to be set. (For example, "", "C", "en_US.UTF-8", "ja_JP.UTF-8")

##### Returns

The return value of `set_locale()` is an opaque string that represents
the locale state *after* the locale has been set.
Because this string is opaque, its internal contents cannot be inspected.
You can restore this locale state later by calling `set_locale()` again
and passing this return value, along with same `category_name`.

##### Example

```fix
import Minilib.Common.IOEx;

do {
  let platfrom_type = *IOEx::get_platform_type;
  if platfrom_type.is_emscripten {
    assert_eq(|_|"", "C", *set_locale(lc_collate, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C.UTF-8", *set_locale(lc_ctype, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C", *set_locale(lc_messages, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C", *set_locale(lc_monetary, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C", *set_locale(lc_numeric, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C", *set_locale(lc_time, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C.UTF-8;C;C;C;C;C", *set_locale(lc_all, "C.UTF-8")).lift
  } else {
    assert_eq(|_|"", "C.UTF-8", *set_locale(lc_collate, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C.UTF-8", *set_locale(lc_ctype, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C.UTF-8", *set_locale(lc_messages, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C.UTF-8", *set_locale(lc_monetary, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C.UTF-8", *set_locale(lc_numeric, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C.UTF-8", *set_locale(lc_time, "C.UTF-8")).lift;;
    assert_eq(|_|"", "C.UTF-8", *set_locale(lc_all, "C.UTF-8")).lift
  }
}.try(undefined)
```

#### with_locale

Type: `Std::String -> Std::String -> Std::IO::IOFail a -> Std::IO::IOFail a`

Sets the program's current locale, performs `body`, then restores the original locale.

##### Parameters

- `category_name`: The name of the category. (For example, "LC_ALL", "LC_COLLATE", "LC_CTYPE", "LC_MESSAGES", "LC_MONETARY", "LC_NUMERIC", "LC_TIME")
- `locale`: The locale to be set. (For example, "", "C", "en_US.UTF-8", "ja_JP.UTF-8")
- `body`: The body

##### Example

```fix
with_locale(lc_all, locale_C_UTF8, do {
   let val = *get_locale(lc_ctype);
   assert_eq(|_|"", locale_C_UTF8, val).lift
})
```

## Types and aliases

## Traits and aliases

## Trait implementations