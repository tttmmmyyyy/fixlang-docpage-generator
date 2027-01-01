# Minilib.Encoding.Xml.XmlHelpers

Defined in minilib-xml@0.10.0

XML helpers, such as escaping/unescaping special characters.

## Values

### namespace Minilib.Encoding.Xml.XmlHelpers

#### escape_special

Type: `Std::String -> Std::String`

Escapes XML special characters.
eg. `&` -> `&amp;`, `<` -> `&lt;`, `>` -> `&gt;`, `"` -> `&quot;`, `'` -> `&#039;`

##### Parameters

- `str`: an escaped string

##### Example

```fix
assert_eq(|_|"", "&lt;tom&amp;jerry&gt;", "<tom&jerry>".escape_special)
```

#### unescape_special

Type: `Std::String -> Std::String`

Unescapes XML special characters.
eg. `&amp;` -> `&`, `&lt;` -> `<`, `&gt;` -> `>`, `&quot;` -> `"`, `&#039;` -> `'`.
NOTE: Other character references is also converted.

##### Parameters

- `str`: an escaped string

##### Example

```fix
assert_eq(|_|"", "<tom&jerry>", "&lt;tom&amp;jerry&gt;".unescape_special)
```

## Types and aliases

## Traits and aliases

## Trait implementations