# Minilib.Text.SimpleParser

Defined in minilib-text@0.12.1

Simple text parser. Customizable by monadic operations.
- Stream of characters
- Basic parsers such as character matching
- Create complex parsers with composition

## Examples

```fix
ignore_whitespaces: Parser () = match_str_class(Character::is_space).forget;

// Parses strings like `"name = 123"`.
parse_key_value: Parser (String, I64) = (
  let name = *match_str_class(Character::is_alnum);
  ignore_whitespaces;;
  match_char('=');;
  ignore_whitespaces;;
  let value = *match_integer;
  pure $ (name, value)
);

main: IO () = (
  let str = "price = 120";
  let res = parse_key_value.eval_parser_str(str);
  assert_eq(|_|"", ok $ ("price", 120), res)
);
```

## Values

### namespace Minilib.Text.SimpleParser

#### e_NotMatch

Type: `Std::ErrMsg`

A special error message that represents the parser is not matched.

#### parser

Type: `(Minilib.Text.SimpleParser::Stream::Stream -> Std::Result Std::ErrMsg (a, Minilib.Text.SimpleParser::Stream::Stream)) -> Minilib.Text.SimpleParser::Parser a`

Creates a Parser from the specified parsing function.

### namespace Minilib.Text.SimpleParser::Parser

#### debug

Type: `[a : Std::ToString] Std::String -> Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser a`

Prints the parser result.

#### error_parser

Type: `Std::String -> Minilib.Text.SimpleParser::Parser a`

Deprecated: Use `MonadErrorIF::error`.

Raises the specified string as an error.

#### eval_parser

Type: `Minilib.Text.SimpleParser::Stream::Stream -> Minilib.Text.SimpleParser::Parser a -> Std::Result Std::ErrMsg a`

Applies a stream to a Parser and returns the parsed value.

#### eval_parser_str

Type: `Std::String -> Minilib.Text.SimpleParser::Parser a -> Std::Result Std::ErrMsg a`

Creates a stream from a string, then applys a stream to a Parser
and return the parsed value.

#### filter

Type: `(a -> Std::Bool) -> Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser a`

Checks whether the parsed result of the specified Parser satisfies the specified conditions.
Raises a `e_NotMatch` error if the specified condition is not met.

##### Examples

```fix
let p: Parser Char = match_any_char.filter(|c| 'a' <= c && c <= 'f');
assert_eq(|_|"", ok $ 'd', p.eval_parser_str("deadbeef"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str("xyz"))
```

```fix
let p: Parser I64 = match_integer.filter(|x| x < 100);
assert_eq(|_|"", ok $ 99, p.eval_parser_str("99"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str("100"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str("abc"))
```

#### get_stream

Type: `Minilib.Text.SimpleParser::Parser Minilib.Text.SimpleParser::Stream::Stream`

Returns the current stream position.

##### Examples

```fix
let p: Parser (String, I64, String) = do {
   let left = *match_str_class_lower;
   match_char('=');;
   let pos = (*get_stream).@position;
   let right = *match_str_class_lower;
   pure $ (left, pos, right)
};
assert_eq(|_|"", ok $ ("abc", 4, "def"), p.eval_parser_str("abc=def"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str("abc:def"))
```

#### if_exists

Type: `Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser (Std::Option a)`

`p.if_exists` returns `some(x)` if `p` returns `x` as a parse result,
or `none()` if `p` does not match.

##### Example

```fix
let p: Parser (Option I64) = match_integer.if_exists;
assert_eq(|_|"", ok $ some(123), p.eval_parser_str("0123abc"));;
assert_eq(|_|"", ok $ none(), p.eval_parser_str("abc"))
```

#### map_result

Type: `(a -> Std::Result Std::ErrMsg b) -> Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser b`

`parser.map_result(f)` maps the parser result with `f`, possibly reports
an error message.

#### match_any_char

Type: `Minilib.Text.SimpleParser::Parser Minilib.Text.SimpleParser::Char`

Matches any single character. The parsed result is
a single matched character.
If the match fails (eg. the end of stream), a `e_NotMatch` error is raised.

##### Example

```fix
let p: Parser Char = match_any_char;
assert_eq(|_|"", ok $ 'a', p.eval_parser_str("abc"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str(""))
```

#### match_char

Type: `Minilib.Text.SimpleParser::Char -> Minilib.Text.SimpleParser::Parser ()`

Matches a single character specified by the argument.
The parsed result is nothing.
If the match fails, a `e_NotMatch` error is raised.

##### Example

```fix
let p: Parser () = match_char('a');
assert_eq(|_|"", ok $ (), p.eval_parser_str("abc"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str("bc"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str(""))
```

#### match_char_class

Type: `(Minilib.Text.SimpleParser::Char -> Std::Bool) -> Minilib.Text.SimpleParser::Parser Minilib.Text.SimpleParser::Char`

Matches a character satisfying the specified condition.

##### Example

```fix
let p: Parser Char = match_char_class(|c| '0' <= c && c <= '9');
assert_eq(|_|"", ok $ '1', p.eval_parser_str("123abc"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str("abc"))
```

#### match_char_if_exists

**Deprecated**: Use `match_char(c).if_exists` instead.

Type: `Std::U8 -> Minilib.Text.SimpleParser::Parser (Std::Option Std::U8)`

#### match_empty_str

Type: `Minilib.Text.SimpleParser::Parser Std::String`

Matches a zero-length string.

#### match_end_of_stream

Type: `Minilib.Text.SimpleParser::Parser ()`

Matches zero-length string at the end of stream.

##### Example

```fix
let p: Parser () = match_end_of_stream;
assert_eq(|_|"case 1", ok $ (), p.eval_parser_str(""));;
println("res=" + p.eval_parser_str("abc").to_string);;
assert_eq(|_|"case 2", err $ "line 1, column 1: Missing EOS", p.eval_parser_str("abc"))
```

#### match_integer

Type: `Minilib.Text.SimpleParser::Parser Std::I64`

Matches a non-negative integer.

#### match_one_of_char

Type: `Std::String -> Minilib.Text.SimpleParser::Parser Std::String`

Matches a character which is included in the specified string.
The parsed result is a string consisting of the single matched character.
If the match fails, a `e_NotMatch` error is raised.

##### Example

```fix
let p: Parser String = match_one_of_char("+-*/");
assert_eq(|_|"", ok $ "*", p.eval_parser_str("*123"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str("%123"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str(""))
```

#### match_str

Type: `Std::String -> Minilib.Text.SimpleParser::Parser ()`

Matches a string specified by the argument.
The parsed result is nothing.
If the match fails, a `e_NotMatch` error is raised.

##### Example

```fix
let p: Parser () = match_str("while");
assert_eq(|_|"", ok $ (), p.eval_parser_str("while (true)"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str("for (;;)"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str(""))
```

#### match_str_class

Type: `(Minilib.Text.SimpleParser::Char -> Std::Bool) -> Minilib.Text.SimpleParser::Parser Std::String`

Matches a zero-or-more-length string. Each character should satisfy the specified condition.

##### Example

```fix
let p: Parser String = match_str_class(|c| '0' <= c && c <= '9');
assert_eq(|_|"", ok $ "123", p.eval_parser_str("123abc"));;
assert_eq(|_|"", ok $ "", p.eval_parser_str("abc"));;
assert_eq(|_|"", ok $ "", p.eval_parser_str(""))
```

#### match_str_class_digit

Type: `Minilib.Text.SimpleParser::Parser Std::String`

Matches a zero-or-more-length string of digit characters.

#### match_str_class_lower

Type: `Minilib.Text.SimpleParser::Parser Std::String`

Matches a zero-or-more-length string of lowercase characters.

#### match_str_class_whitespace

Type: `Minilib.Text.SimpleParser::Parser Std::String`

Matches a zero-or-more-length string of whitespace characters.

#### not_match

Type: `Minilib.Text.SimpleParser::Parser a`

Raises a `e_NotMatch` error.

#### one_or_more

Type: `Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser (Std::Array a)`

Same as `zero_or_more`, but raises a e_NotMatch error
if the array length is zero.

##### Example

```fix
let p: Parser (Array Char) = one_or_more(match_char_class(|c| '0' <= c && c <= '9'));
assert_eq(|_|"", ok $ ['0', '1', '2', '3'], p.eval_parser_str("0123abc"));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str("abc"))
```

#### or_else

Type: `Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser a`

If the first Parser raises a `e_NotMatch` error, tries the second Parser.
Note that `pa1.or_else(pa2)` is interpreted as `or_else(pa2, pa1)`,
and  that `pa1.or_else $ pa2` is interpreted as `or_else(pa1, pa2)`.

##### Example

```fix
let p: Parser String = match_str_class_digit.filter(|s| s.@size > 0)
       .or_else(match_str_class_lower.filter(|s| s.@size > 0));
assert_eq(|_|"", ok $ "012", p.eval_parser_str("012..."));;
assert_eq(|_|"", ok $ "abc", p.eval_parser_str("abc..."));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str("...abc"))
```

#### or_elseF

Type: `Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser a`

Flipped version of `or_else`.
`pa1.or_elseF $ pa2` is equivalent to `pa1.or_else(pa2)`.

##### Example

```fix
let p: Parser String = (
     match_str_class_digit.filter(|s| s.@size > 0).or_elseF $
     match_str_class_lower.filter(|s| s.@size > 0)
);
assert_eq(|_|"", ok $ "012", p.eval_parser_str("012..."));;
assert_eq(|_|"", ok $ "abc", p.eval_parser_str("abc..."));;
assert_eq(|_|"", err $ e_NotMatch, p.eval_parser_str("...abc"))
```

#### or_error

Type: `Std::String -> Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser a`

If the Parser reports any error (including `e_NotMatch`),
raises the specified string as an error.

##### Example

```fix
let p: Parser String = match_str_class_digit.filter(|s| s.@size > 0)
       .or_error("one or more digits are required");
assert_eq(|_|"", ok $ "012", p.eval_parser_str("012..."));;
assert_eq(|_|"", err $ "line 1, column 1: one or more digits are required", p.eval_parser_str("abc..."))
```

#### repeat

Type: `Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser (Std::Array a)`

Repeats matches as many as possible. The parse result is
an array of successful matches.
If a e_NotMatch error is raised, returns as success.
If an error other than e_NotMatch is raised, reports that error.

##### Example

```fix
let p: Parser (Array Char) = repeat(match_char_class(|c| '0' <= c && c <= '9'));
assert_eq(|_|"", ok $ ['0', '1', '2', '3'], p.eval_parser_str("0123abc"));;
assert_eq(|_|"", ok $ [], p.eval_parser_str("abc"))
```

#### run_parser

Type: `Minilib.Text.SimpleParser::Stream::Stream -> Minilib.Text.SimpleParser::Parser a -> Std::Result Std::ErrMsg (a, Minilib.Text.SimpleParser::Stream::Stream)`

Applies a stream to a Parser and returns the parsed value and the stream.

#### run_parser_str

Type: `Std::String -> Minilib.Text.SimpleParser::Parser a -> Std::Result Std::ErrMsg (a, Minilib.Text.SimpleParser::Stream::Stream)`

Creates a stream from a string, then applies the stream to a Parser
and return the parsed value and the stream.

#### unit

Type: `Minilib.Text.SimpleParser::Parser ()`

Match zero-length string.

#### zero_or_more

Type: `Minilib.Text.SimpleParser::Parser a -> Minilib.Text.SimpleParser::Parser (Std::Array a)`

Synonym for `repeat`.

### namespace Minilib.Text.SimpleParser::Stream

#### advance

Type: `Minilib.Text.SimpleParser::Stream::Stream -> Std::Option (Minilib.Text.SimpleParser::Char, Minilib.Text.SimpleParser::Stream::Stream)`

`stream.advance` gets next character and increment the stream position.

#### empty

Type: `Minilib.Text.SimpleParser::Stream::Stream`

An empty Stream.

#### error

Type: `Std::String -> Minilib.Text.SimpleParser::Stream::Stream -> Std::Result Std::ErrMsg a`

`stream.error(str)` reports an error along with where it occurred.

#### make

Type: `Std::String -> Minilib.Text.SimpleParser::Stream::Stream`

Creates a stream from specified string.

#### read_all

Type: `Minilib.Text.SimpleParser::Stream::Stream -> (Std::Array Minilib.Text.SimpleParser::Char, Minilib.Text.SimpleParser::Stream::Stream)`

`stream.read_all` reads all characters to the end of stream.

#### read_string

Type: `Std::I64 -> Minilib.Text.SimpleParser::Stream::Stream -> Std::String`

`stream.read_string(n)` reads at most `n` characters and convert them to a string.

#### read_string_between

Type: `Minilib.Text.SimpleParser::Stream::Stream -> Minilib.Text.SimpleParser::Stream::Stream -> Std::String`

`start_stream.read_string_between(end_stream)` reads characters from `start_stream` to `end_stream`
 and convert them to a string.

## Types and aliases

### namespace Minilib.Text.SimpleParser

#### Char

Defined as: `type Char = Std::U8`

The type of characters. Currently only UTF-8 string is supported.

#### ParseResult

Defined as: `type ParseResult a = Std::Result Std::ErrMsg (a, Minilib.Text.SimpleParser::Stream::Stream)`

Deprecated: use `Result ErrMsg (a, Stream)` directly.

Result type that returns a value of an arbitrary type and a stream.

#### Parser

Defined as: `type Parser a = unbox struct { ...fields... }`

A structure with a function that receive a stream, parse it, and
return the parsed value and the stream whose position is moved after the parsed string.

### namespace Minilib.Text.SimpleParser::Stream

#### Stream

Defined as: `type Stream = unbox struct { ...fields... }`

A character iterator that stores the file name, line number, column number,
and offset from the beginning of the file.

##### field `filename`

Type: `Std::String`

##### field `line`

Type: `Std::I64`

##### field `column`

Type: `Std::I64`

##### field `position`

Type: `Std::I64`

##### field `array`

Type: `Std::Array Minilib.Text.SimpleParser::Char`

## Traits and aliases

## Trait implementations

### impl `Minilib.Text.SimpleParser::Parser : Minilib.Monad.Error::MonadErrorIF`

### impl `Minilib.Text.SimpleParser::Parser : Std::Functor`

### impl `Minilib.Text.SimpleParser::Parser : Std::Monad`

### impl `Minilib.Text.SimpleParser::Stream::Stream : Std::FromString`

Creates a stream from a string.

### impl `Minilib.Text.SimpleParser::Stream::Stream : Std::ToString`

Converts a stream to a string, for example `"Stream(pos=1001)"`