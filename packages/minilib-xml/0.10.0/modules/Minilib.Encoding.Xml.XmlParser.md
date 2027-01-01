# Minilib.Encoding.Xml.XmlParser

Defined in minilib-xml@0.10.0

Simple XML 1.1 Parser.

Implemented from specification of XML 1.1:
- [Extensible Markup Language (XML) 1.1 (Second Edition)](https://www.w3.org/TR/2006/REC-xml11-20060816/)

Known Problems:
- Currently only UTF-8 encoding is supported.
- Currently Document Type Definition (DTD) is not supported.

## Examples

To parse an element, use `parse_element_from_string`.
```fix
import Minilib.Encoding.Xml;
let str = "<item id='1'>Item1</item>";
let element: XmlElement = parse_element_from_string(str).as_ok;
assert_eq(|_|"", "item", element.@tag_name)
```

To parse a document, use `parse_document_from_string`.
```fix
import Minilib.Encoding.Xml;
let str = "<?xml version='1.1' encoding='utf-8'?><root>Hello world!</root>";
let doc: XmlDocument = parse_document_from_string(str).as_ok;
assert_eq(|_|"", "Hello world!", doc.@document_element.get_inner_xml)
```

## Values

### namespace Minilib.Encoding.Xml.XmlParser

#### parse_document_from_string

Type: `Std::String -> Std::Result Std::ErrMsg Minilib.Encoding.Xml::XmlDocument`

Reads an XML document from a string.

##### Parameters

- `str`: a string

##### Returns

- an XMLDocument, or error

##### Example

```fix
import Minilib.Encoding.Xml;
let str = "<?xml version='1.1' encoding='utf-8'?><root><item id='1'>Item1</item><item id='2'>Item2</item></root>";
let doc: XmlDocument = parse_document_from_string(str).as_ok;
let root = doc.@document_element;
assert_eq(|_|"", "root", root.@tag_name);;
assert_eq(|_|"", 2, root.@children.@size);;
let item1 = root.@children.@(0);
assert_eq(|_|"", true, item1.is_element_node);;
assert_eq(|_|"", "Item1", item1.as_element_node.get_inner_xml)
```

#### parse_element_from_string

Type: `Std::String -> Std::Result Std::ErrMsg Minilib.Encoding.Xml::XmlElement`

## Types and aliases

## Traits and aliases

## Trait implementations