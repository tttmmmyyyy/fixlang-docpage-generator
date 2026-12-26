# Minilib.Net.URL

Defined in minilib-net@0.10.1

URL and URI parsing

## Examples

```fix
let url = URL::parse("https://example.com/blogs/search?q=hello%25world&limit=30").as_ok;
assert_eq(|_|"", "https://example.com/blogs/search?q=hello%25world&limit=30", url.@url);;
assert_eq(|_|"", "https", url.@scheme);;
assert_eq(|_|"", "example.com", url.@host);;
assert_eq(|_|"", "443", url.@port);;
assert_eq(|_|"", "/blogs/search?q=hello%25world&limit=30", url.@path)
```

## Values

### namespace Minilib.Net.URL::URI

#### decodeURI

Type: `Std::String -> Std::Result Std::ErrMsg Std::String`

Same as JavaScript `decodeURI()`.
For details, see [decodeURI()](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/decodeURI)
of MDN web docs.

##### Example

```fix
let uri = "https://example.com/%E3%81%93%E3%82%93%E3%81%AB%E3%81%A1%E3%81%AF".decodeURI;
assert_eq(|_|"", ok $ "https://example.com/こんにちは", uri)
```

#### decodeURIComponent

Type: `Std::String -> Std::Result Std::ErrMsg Std::String`

Same as JavaScript `decodeURIComponent()`.
For details, see [decodeURIComponent()](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/decodeURIComponent)
of MDN web docs.

##### Example

```fix
let uri = "user%3Daaa%40bbb%26mes%3D%E3%81%93%E3%82%93%E3%81%AB%E3%81%A1%E3%81%AF".decodeURIComponent;
assert_eq(|_|"", ok $ "user=aaa@bbb&mes=こんにちは", uri)
```

#### encodeURI

Type: `Std::String -> Std::String`

Same as JavaScript `encodeURI()`.
For details, see [encodeURI()](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/encodeURI)
of MDN web docs.

##### Example

```fix
let uri = "https://example.com/こんにちは".encodeURI;
assert_eq(|_|"", "https://example.com/%E3%81%93%E3%82%93%E3%81%AB%E3%81%A1%E3%81%AF", uri)
```

#### encodeURIComponent

Type: `Std::String -> Std::String`

Same as JavaScript `encodeURIComponent()`.
For details, see [encodeURIComponent()](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent)
of MDN web docs.

##### Example

```fix
let uri = "user=aaa@bbb&mes=こんにちは".encodeURIComponent;
assert_eq(|_|"", "user%3Daaa%40bbb%26mes%3D%E3%81%93%E3%82%93%E3%81%AB%E3%81%A1%E3%81%AF", uri)
```

### namespace Minilib.Net.URL::URL

#### parse

Type: `Std::String -> Std::Result Std::ErrMsg Minilib.Net.URL::URL`

Parses a string as a URL.
Recognized format of a URL is:
   [scheme://]host[:port][path]
If the scheme part is omitted, a default value ("http") is used as a scheme.
The host and port part should not contain "/".
If the port part is omitted, a default value ("443" if scheme == "https", "80" otherwise)
is used as a port.
The path part should be starts with "/".
If the path part is omitted, a default value ("/") is used as a path.

## Types and aliases

### namespace Minilib.Net.URL

#### URL

Defined as: `type URL = unbox struct { ...fields... }`

A structure that represents an URL.

##### field `url`

Type: `Std::String`

##### field `scheme`

Type: `Std::String`

##### field `host`

Type: `Std::String`

##### field `port`

Type: `Std::String`

##### field `path`

Type: `Std::String`

## Traits and aliases

## Trait implementations

### impl `Minilib.Net.URL::URL : Std::Eq`

Checks whether two URLs are equal.

### impl `Minilib.Net.URL::URL : Std::ToString`

Converts an URL to a string.