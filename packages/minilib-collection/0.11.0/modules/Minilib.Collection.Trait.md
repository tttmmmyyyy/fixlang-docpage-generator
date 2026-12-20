# Minilib.Collection.Trait

Defined in minilib-collection@0.11.0

Trait definitions, default implementations of traits, and common type definitions for `Minilib.Collection.*`.

The following traits are defined in this module.

- `Set`: Abstract sets.
- `SortedSet`: Sorted sets.
- `Map`: Abstract maps.
- `SortedMap`: Sorted maps.
- `KeyCompare`: Key comparators.

Some trait methods have default implementations defined in `{trait-name}::Default` namespaces.

The following types are defined in this module.

- `Bound`: A bound of a range, used in `SortedMap` and `SortedSet`.
- `KeyLessThan`: Key comparators which compares keys with `LessThan::less_than`.
- `KeyGreaterThan`: Key comparators which compares keys with `LessThan::less_than` in reversed order.
- `KeyCompareWithFunc`: Key comparators which uses a function.

## Values

### namespace Minilib.Collection.Trait::KeyCompare

#### above_lower_bound

Type: `[kc : Minilib.Collection.Trait::KeyCompare, Minilib.Collection.Trait::KeyCompare::Key kc = k] Minilib.Collection.Trait::Bound k -> k -> kc -> Std::Bool`

Checks if the key is above the lower bound.

##### Parameters

- `lower_bound`: a lower bound.
- `key`: a key.
- `kc`: a key comparator.

##### Example

```fix
let kc: KeyLessThan I64 = empty;
assert_eq(|_|"10 <=  9?", false, kc.above_lower_bound(included(10), 9));;
assert_eq(|_|"10 <   9?", false, kc.above_lower_bound(excluded(10), 9));;
assert_eq(|_|"10 <= 10?", true, kc.above_lower_bound(included(10), 10));;
assert_eq(|_|"10 <  10?", false, kc.above_lower_bound(excluded(10), 10));;
assert_eq(|_|"10 <= 11?", true, kc.above_lower_bound(included(10), 11));;
assert_eq(|_|"10 <  11?", true, kc.above_lower_bound(excluded(10), 11));;
assert_eq(|_|"-infinity <  10?", true, kc.above_lower_bound(unbound(), 10))
```

#### below_upper_bound

Type: `[kc : Minilib.Collection.Trait::KeyCompare, Minilib.Collection.Trait::KeyCompare::Key kc = k] Minilib.Collection.Trait::Bound k -> k -> kc -> Std::Bool`

Checks if the key is below the uppwer bound.

##### Parameters

- `upper_bound`: a upper bound.
- `key`: a key.
- `kc`: a key comparator.

##### Example

```fix
let kc: KeyLessThan I64 = empty;
assert_eq(|_|"10 >=  9?", true, kc.below_upper_bound(included(10), 9));;
assert_eq(|_|"10 >   9?", true, kc.below_upper_bound(excluded(10), 9));;
assert_eq(|_|"10 >= 10?", true, kc.below_upper_bound(included(10), 10));;
assert_eq(|_|"10 >  10?", false, kc.below_upper_bound(excluded(10), 10));;
assert_eq(|_|"10 >= 11?", false, kc.below_upper_bound(included(10), 11));;
assert_eq(|_|"10 >  11?", false, kc.below_upper_bound(excluded(10), 11));;
assert_eq(|_|"infinity > 10?", true, kc.below_upper_bound(unbound(), 10))
```

#### compare

Type: `[kc : Minilib.Collection.Trait::KeyCompare] Minilib.Collection.Trait::KeyCompare::Key kc -> Minilib.Collection.Trait::KeyCompare::Key kc -> kc -> Std::Bool`

Trait member of `Minilib.Collection.Trait::KeyCompare`

Returns false if and only if the first key should appear after the second key.

##### Parameters

- `x`: the first key
- `y`: the second key
- `kc`: the key comparator

##### Example

```fix
let kc: KeyLessThan I64 = empty;
assert_eq(|_| "10 < 9?", true, kc.compare(9, 10));;
assert_eq(|_| "10 < 10?", false, kc.compare(10, 10));;
assert_eq(|_| "10 < 11?", false, kc.compare(11, 10))
```

#### empty

Type: `[kc : Minilib.Collection.Trait::KeyCompare] kc`

Trait member of `Minilib.Collection.Trait::KeyCompare`

An empty key comparator.

##### Example

```fix
let kc: KeyLessThan I64 = empty;
pure()
```

### namespace Minilib.Collection.Trait::KeyCompareWithFunc

#### make

Type: `(k -> k -> Std::Bool) -> Minilib.Collection.Trait::KeyCompareWithFunc k`

Creates a key comparator using the specified function.

##### Parameters

- `compare`: a comparator function

### namespace Minilib.Collection.Trait::Map

#### @size

Type: `[map : Minilib.Collection.Trait::Map] map -> Std::I64`

Trait member of `Minilib.Collection.Trait::Map`

Gets the number of entries in a map.

##### Parameters

- `map`: a map

##### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
assert_eq(|_|"", 0, map.@size);;
let map = map.insert(("world", 21)).insert(("hello", 42));
assert_eq(|_|"", 2, map.@size)
```

#### act

Type: `[f : Std::Functor, map : Minilib.Collection.Trait::Map] Minilib.Collection.Trait::Map::MapKey map -> (Std::Option (Minilib.Collection.Trait::Map::MapValue map) -> f (Std::Option (Minilib.Collection.Trait::Map::MapValue map))) -> map -> f map`

Trait member of `Minilib.Collection.Trait::Map`

Modifies a map by a functorial action.

Semantically, `map.act(key, fun)` is equivalent to
`fun(map.find(key)).Functor::map(|opt_v| map.set(key, opt_v))`.

`action` is a function which takes an `Option v` as an argument and returns an `f (Option v)`,
 where `v` is equal to `MapValue map`.
 The argument of `action` is `some(old_value)` if there is an entry for the specified key, `none()` if there is no entry.
 `action` should return a lifted value for `f` of `some(new_value)`
  if you want to keep the entry (with or without changing the value),
  or return a lifted value for `f` of `none()` if you want to remove the entry.

##### Parameters

- `key`: A key
- `action`: The functorial action to be performed on the value for the key `key`.
- `map`: A map

##### Example

```fix
import Minilib.Collection.PTreeMap;
let map: PTreeMap I64 I64 = empty;
let map = map.insert((10, 33)).insert((22, 55));
let arr: Array (PTreeMap I64 I64) = map.act(10, |opt_v| Array::from_map(3, |i| opt_v.Functor::map(add(i))));
assert_eq(|_|"case1", 3, arr.@size);;
assert_eq(|_|"case2", some(33 + 1), arr.@(1).find(10));;
assert_eq(|_|"case3", some(33 + 2), arr.@(2).find(10))
```

#### contains_key

Type: `[map : Minilib.Collection.Trait::Map] Minilib.Collection.Trait::Map::MapKey map -> map -> Std::Bool`

Trait member of `Minilib.Collection.Trait::Map`

Checks whether any entry exists whose key is equivalent to the specified key.

##### Parameters

- `key`: a key
- `map`: a map

##### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
let map = map.insert(("world", 21)).insert(("hello", 42));
assert_eq(|_|"", true, map.contains_key("world"));;
assert_eq(|_|"", false, map.contains_key("foobar"))
```

#### erase

Type: `[map : Minilib.Collection.Trait::Map] Minilib.Collection.Trait::Map::MapKey map -> map -> map`

Trait member of `Minilib.Collection.Trait::Map`

Erases all entries whose key is equivalent to the specified key.

##### Parameters

- `key`: a key
- `map`: a map

##### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
let map = map.insert(("world", 21)).insert(("hello", 42));
let map = map.erase("world");
assert_eq(|_|"", [("hello", 42)], map.to_array)
```

#### find

Type: `[map : Minilib.Collection.Trait::Map] Minilib.Collection.Trait::Map::MapKey map -> map -> Std::Option (Minilib.Collection.Trait::Map::MapValue map)`

Trait member of `Minilib.Collection.Trait::Map`

Finds an entry whose key is equivalent to the specified key.
If an entry is found, returns `some(v)` where `v` is the value.
If no entry is found, returns `none()`.

##### Parameters

- `key`: a key
- `map`: a map

##### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
let map = map.insert(("world", 21)).insert(("hello", 42));
assert_eq(|_|"", some(21), map.find("world"));;
assert_eq(|_|"", none(), map.find("foobar"))
```

#### get_size

**Deprecated**: Use `@size` instead.

Type: `[map : Minilib.Collection.Trait::Map] map -> Std::I64`

#### insert

Type: `[map : Minilib.Collection.Trait::Map] (Minilib.Collection.Trait::Map::MapKey map, Minilib.Collection.Trait::Map::MapValue map) -> map -> map`

Trait member of `Minilib.Collection.Trait::Map`

Inserts an entry into a map.

##### Parameters

- `key_value`: a key-value pair
- `map`: a map

##### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
let map = map.insert(("world", 21)).insert(("hello", 42));
assert_eq(|_|"", [("hello", 42), ("world", 21)], map.to_array)
```

#### is_empty

Type: `[map : Minilib.Collection.Trait::Map] map -> Std::Bool`

Trait member of `Minilib.Collection.Trait::Map`

Checks whether a map is empty.

##### Parameters

- `map`: a map

##### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
assert_eq(|_|"", true, map.is_empty);;
let map = map.insert(("world", 21)).insert(("hello", 42));
assert_eq(|_|"", false, map.is_empty)
```

#### select_range

Type: `[?i : Std::Iterator, map : Minilib.Collection.Trait::Map, Std::Iterator::Item ?i = (Minilib.Collection.Trait::Map::MapKey map, Minilib.Collection.Trait::Map::MapValue map)] Minilib.Collection.Trait::Bound (Minilib.Collection.Trait::Map::MapKey map) -> Minilib.Collection.Trait::Bound (Minilib.Collection.Trait::Map::MapKey map) -> Std::Bool -> map -> ?i`

Trait member of `Minilib.Collection.Trait::Map`

Finds all entries in the specified range.

##### Note

If `map` does not implement `SortedMap`, this method may be undefined.

##### Parameters

- `lower_bound`: the lower bound of the range
- `upper_bound`: the upper bound of the range
- `ascending`: order of entries (true: ascending, false: descending)
- `map`: a map

##### Example

```fix
import Minilib.Collection.PTreeMap;

// creates a map `{ (1, "o"), (2, "x"), (3, "o"), (4, "x"), (5, "o") }`.
let map: PTreeMap I64 String = range(1, 6).fold(empty, |i, map|
           map.insert((i, if i%2==1 {"o"} else {"x"})));
// finds all entries where 2 <= key < 5 in ascending order
let a = map.select_range(included(2), excluded(5), true).to_array;
assert_eq(|_|"case1", [(2, "x"), (3, "o"), (4, "x")], a);;
// finds all entries where 2 < key <= 5 in descending order
let a = map.select_range(excluded(2), included(5), false).to_array;
assert_eq(|_|"case2", [(5, "o"), (4, "x"), (3, "o")], a);;
// finds all entries where key < 4 in descending order
let a = map.select_range(unbound(), excluded(4), false).to_array;
assert_eq(|_|"case3", [(3, "o"), (2, "x"), (1, "o")], a);;
// finds all entries where 2 <= key in ascending order
let a = map.select_range(included(2), unbound(), true).to_array;
assert_eq(|_|"case4", [(2, "x"), (3, "o"), (4, "x"), (5, "o")], a);;
// finds all entries in ascending order
let a = map.select_range(unbound(), unbound(), true).to_array;
assert_eq(|_|"case5", [(1,"o"), (2,"x"), (3,"o"), (4,"x"), (5,"o")], a)
```

#### set

Type: `[map : Minilib.Collection.Trait::Map] Minilib.Collection.Trait::Map::MapKey map -> Std::Option (Minilib.Collection.Trait::Map::MapValue map) -> map -> map`

Trait member of `Minilib.Collection.Trait::Map`

Inserts an entry to a map, or erases an entry from a map.

Semantically, `map.set(key, opt_v)` is equivalent to
`match opt_v { some(v) => map.insert(key, v), none() => map.erase(key) }`.

##### Parameters

- `key`: A key
- `opt_value`: If `some(v)`, an element is inserted. if `none()`, any element for `key` is erased.
- `map`: A map

##### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
let map = map.set("world", some(21));
let map = map.set("hello", some(42));
let map = map.set("world", none());
assert_eq(|_|"", [("hello", 42)], map.to_array)
```

#### to_array

Type: `[map : Minilib.Collection.Trait::Map] map -> Std::Array (Minilib.Collection.Trait::Map::MapKey map, Minilib.Collection.Trait::Map::MapValue map)`

Trait member of `Minilib.Collection.Trait::Map`

Converts a map into an array of entries.

##### Parameters

- `map`: a map

##### Example

```fix
import Minilib.Collection.PTreeMap;
let map: PTreeMap I64 I64 = empty;
let map = map.insert((22, 55)).insert((10, 33));
let arr = map.to_array;
assert_eq(|_|"", [(10, 33), (22, 55)], arr)
```

#### to_iter

Type: `[?i : Std::Iterator, map : Minilib.Collection.Trait::Map, Std::Iterator::Item ?i = (Minilib.Collection.Trait::Map::MapKey map, Minilib.Collection.Trait::Map::MapValue map)] map -> ?i`

Trait member of `Minilib.Collection.Trait::Map`

Converts a map into an iterator of entries.

##### Parameters

- `map`: a map

##### Example

```fix
import Minilib.Collection.PTreeMap;
let map: PTreeMap I64 I64 = empty;
let map = map.insert((22, 55)).insert((10, 33));
let str = map.to_iter.Iterator::map(to_string).join(" ");
assert_eq(|_|"", "(10, 33) (22, 55)", str)
```

### namespace Minilib.Collection.Trait::Map::Default

#### default_act

Type: `[f : Std::Functor, map : Minilib.Collection.Trait::Map] Minilib.Collection.Trait::Map::MapKey map -> (Std::Option (Minilib.Collection.Trait::Map::MapValue map) -> f (Std::Option (Minilib.Collection.Trait::Map::MapValue map))) -> map -> f map`

Default implementation of `Map::act`.

#### default_set

Type: `[map : Minilib.Collection.Trait::Map] Minilib.Collection.Trait::Map::MapKey map -> Std::Option (Minilib.Collection.Trait::Map::MapValue map) -> map -> map`

Default implementation of `Map::set`.

### namespace Minilib.Collection.Trait::Set

#### @size

Type: `[set : Minilib.Collection.Trait::Set] set -> Std::I64`

Trait member of `Minilib.Collection.Trait::Set`

Gets the number of elements in a set.

##### Parameters

- `set`: a set

##### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = empty;
assert_eq(|_|"", 0, set.@size);;
let set = set.insert(42);
assert_eq(|_|"", 1, set.@size)
```

#### contains

Type: `[set : Minilib.Collection.Trait::Set] Minilib.Collection.Trait::Set::SetElem set -> set -> Std::Bool`

Trait member of `Minilib.Collection.Trait::Set`

Checks whether a set contains the specified element.

##### Parameters

- `elem`: a element
- `set`: a set

##### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = [1, 2, 3].to_iter.fold(empty, insert);
assert_eq(|_|"", true, set.contains(2));;
assert_eq(|_|"", false, set.contains(5))
```

#### erase

Type: `[set : Minilib.Collection.Trait::Set] Minilib.Collection.Trait::Set::SetElem set -> set -> set`

Trait member of `Minilib.Collection.Trait::Set`

Erases all elements which is equivalent to the specified element.

##### Parameters

- `elem`: a element
- `set`: a set

##### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = empty;
let set = set.insert(2).insert(3).insert(1);
let set = set.erase(2);
assert_eq(|_|"", [1, 3], set.to_array)
```

#### get_size

**Deprecated**: Use `@size` instead.

Type: `[set : Minilib.Collection.Trait::Set] set -> Std::I64`

#### insert

Type: `[set : Minilib.Collection.Trait::Set] Minilib.Collection.Trait::Set::SetElem set -> set -> set`

Trait member of `Minilib.Collection.Trait::Set`

Inserts an element into a set.

##### Parameters

- `elem`: a element
- `set`: a set

##### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = empty;
let set = set.insert(2).insert(3).insert(1);
assert_eq(|_|"", [1, 2, 3], set.to_array)
```

#### intersect

Type: `[set : Minilib.Collection.Trait::Set] set -> set -> set`

Trait member of `Minilib.Collection.Trait::Set`

Calculates intersection of two sets.

##### Parameters

- `set1`: a set
- `set2`: another set

##### Example

```fix
import Minilib.Collection.PTreeSet;
let set1: PTreeSet I64 = [1, 2, 3, 4, 5].to_iter.fold(empty, insert);
let set2: PTreeSet I64 = [3, 4, 5, 6, 7].to_iter.fold(empty, insert);
let set = set1.intersect(set2);
assert_eq(|_|"", [3, 4, 5], set.to_array)
```

#### is_empty

Type: `[set : Minilib.Collection.Trait::Set] set -> Std::Bool`

Trait member of `Minilib.Collection.Trait::Set`

Checks whether a set is empty.

##### Parameters

- `set`: a set

##### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = empty;
assert_eq(|_|"", true, set.is_empty);;
let set = set.insert(42);
assert_eq(|_|"", false, set.is_empty)
```

#### merge

Type: `[set : Minilib.Collection.Trait::Set] set -> set -> set`

Trait member of `Minilib.Collection.Trait::Set`

Calculates union of two sets.

##### Parameters

- `set1`: a set
- `set2`: another set

##### Example

```fix
import Minilib.Collection.PTreeSet;
let set1: PTreeSet I64 = [1, 2, 3, 4, 5].to_iter.fold(empty, insert);
let set2: PTreeSet I64 = [3, 4, 5, 6, 7].to_iter.fold(empty, insert);
let set = set1.merge(set2);
assert_eq(|_|"", [1, 2, 3, 4, 5, 6, 7], set.to_array)
```

#### select_range

Type: `[?i : Std::Iterator, set : Minilib.Collection.Trait::Set, Std::Iterator::Item ?i = Minilib.Collection.Trait::Set::SetElem set] Minilib.Collection.Trait::Bound (Minilib.Collection.Trait::Set::SetElem set) -> Minilib.Collection.Trait::Bound (Minilib.Collection.Trait::Set::SetElem set) -> Std::Bool -> set -> ?i`

Trait member of `Minilib.Collection.Trait::Set`

Finds all elements in the specified range.

##### Note

If `set` does not implement `SortedSet`, this method may be undefined.

##### Parameters

- `lower_bound`: the lower bound of the range
- `upper_bound`: the upper bound of the range
- `ascending`: order of elements (true: ascending, false: descending)
- `set`: a set

##### Example

```fix
import Minilib.Collection.PTreeSet;

// creates a set containing 0, 1, 2, ..., 14.
let set: PTreeSet I64 = range(0, 15).fold(empty, insert);
// finds all elements where 5 <= key < 10 in ascending order
let a = set.select_range(included(5), excluded(10), true).to_array;
assert_eq(|_|"case1", [5, 6, 7, 8, 9], a);;
// finds all elements where 5 < key <= 10 in descending order
let a = set.select_range(excluded(5), included(10), false).to_array;
assert_eq(|_|"case2", [10, 9, 8, 7, 6], a);;
// finds all elements where key < 10 in ascending order
let a = set.select_range(unbound(), excluded(10), true).to_array;
assert_eq(|_|"case3", [0, 1, 2, 3, 4, 5, 6, 7, 8, 9], a);;
// finds all elements where 5 <= key in descending order
let a = set.select_range(included(5), unbound(), false).to_array;
assert_eq(|_|"case4", [14, 13, 12, 11, 10, 9, 8, 7, 6, 5], a);;
// finds all elements in ascending order
let a = set.select_range(unbound(), unbound(), true).to_array;
assert_eq(|_|"case5", [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14], a)
```

#### to_array

Type: `[set : Minilib.Collection.Trait::Set] set -> Std::Array (Minilib.Collection.Trait::Set::SetElem set)`

Trait member of `Minilib.Collection.Trait::Set`

Converts a set into an array.

##### Parameters

- `set`: a set

##### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = PTreeSet::empty.insert(3).insert(1).insert(2);
assert_eq(|_|"", [1, 2, 3], set.to_array)
```

#### to_iter

Type: `[?i : Std::Iterator, set : Minilib.Collection.Trait::Set, Std::Iterator::Item ?i = Minilib.Collection.Trait::Set::SetElem set] set -> ?i`

Trait member of `Minilib.Collection.Trait::Set`

Converts a set into an iterator.

##### Parameters

- `set`: a set

##### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = PTreeSet::empty.insert(3).insert(1).insert(2);
let str = set.to_iter.map(to_string).join(" ");
assert_eq(|_|"", "1 2 3", str)
```

### namespace Minilib.Collection.Trait::Set::Default

#### default_intersect

Type: `[set : Minilib.Collection.Trait::Set] set -> set -> set`

Default implementation of `Set::intersect`.

#### default_merge

Type: `[set : Minilib.Collection.Trait::Set] set -> set -> set`

Default implementation of `Set::merge`.

## Types and aliases

### namespace Minilib.Collection.Trait

#### Bound

Defined as: `type Bound a = unbox union { ...variants... }`

A bound of a range, used in `SortedMap` and `SortedSet`.

##### variant `included`

Type: `a`

The bound is included

##### variant `excluded`

Type: `a`

The bound is excluded

##### variant `unbound`

Type: `()`

Unbound

#### KeyCompareWithFunc

Defined as: `type KeyCompareWithFunc k = unbox struct { ...fields... }`

The type of key comparators which uses a function.

The implementation of this type for `KeyCompare::empty` is a dummy; do not use it.

##### field `compare`

Type: `k -> k -> Std::Bool`

#### KeyGreaterThan

Defined as: `type KeyGreaterThan k = unbox struct { ...fields... }`

The type of key comparators which compares keys with `LessThan::less_than` in reversed order.

#### KeyLessThan

Defined as: `type KeyLessThan k = unbox struct { ...fields... }`

The type of key comparators which compares keys with `LessThan::less_than`.

## Traits and aliases

### namespace Minilib.Collection.Trait

#### trait `kc : KeyCompare`

The trait of key comparators.

##### type `Key`

Defined as: `Key kc`

The type of keys.

##### method `empty`

Type: `kc`

An empty key comparator.

###### Example

```fix
let kc: KeyLessThan I64 = empty;
pure()
```

##### method `compare`

Type: `Minilib.Collection.Trait::KeyCompare::Key kc -> Minilib.Collection.Trait::KeyCompare::Key kc -> kc -> Std::Bool`

Returns false if and only if the first key should appear after the second key.

###### Parameters

- `x`: the first key
- `y`: the second key
- `kc`: the key comparator

###### Example

```fix
let kc: KeyLessThan I64 = empty;
assert_eq(|_| "10 < 9?", true, kc.compare(9, 10));;
assert_eq(|_| "10 < 10?", false, kc.compare(10, 10));;
assert_eq(|_| "10 < 11?", false, kc.compare(11, 10))
```

#### trait `map : Map`

The trait for abstract maps.

##### type `MapValue`

Defined as: `MapValue map`

The type of the values.

##### type `MapKey`

Defined as: `MapKey map`

The type of the keys.

##### method `is_empty`

Type: `map -> Std::Bool`

Checks whether a map is empty.

###### Parameters

- `map`: a map

###### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
assert_eq(|_|"", true, map.is_empty);;
let map = map.insert(("world", 21)).insert(("hello", 42));
assert_eq(|_|"", false, map.is_empty)
```

##### method `@size`

Type: `map -> Std::I64`

Gets the number of entries in a map.

###### Parameters

- `map`: a map

###### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
assert_eq(|_|"", 0, map.@size);;
let map = map.insert(("world", 21)).insert(("hello", 42));
assert_eq(|_|"", 2, map.@size)
```

##### method `contains_key`

Type: `Minilib.Collection.Trait::Map::MapKey map -> map -> Std::Bool`

Checks whether any entry exists whose key is equivalent to the specified key.

###### Parameters

- `key`: a key
- `map`: a map

###### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
let map = map.insert(("world", 21)).insert(("hello", 42));
assert_eq(|_|"", true, map.contains_key("world"));;
assert_eq(|_|"", false, map.contains_key("foobar"))
```

##### method `find`

Type: `Minilib.Collection.Trait::Map::MapKey map -> map -> Std::Option (Minilib.Collection.Trait::Map::MapValue map)`

Finds an entry whose key is equivalent to the specified key.
If an entry is found, returns `some(v)` where `v` is the value.
If no entry is found, returns `none()`.

###### Parameters

- `key`: a key
- `map`: a map

###### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
let map = map.insert(("world", 21)).insert(("hello", 42));
assert_eq(|_|"", some(21), map.find("world"));;
assert_eq(|_|"", none(), map.find("foobar"))
```

##### method `insert`

Type: `(Minilib.Collection.Trait::Map::MapKey map, Minilib.Collection.Trait::Map::MapValue map) -> map -> map`

Inserts an entry into a map.

###### Parameters

- `key_value`: a key-value pair
- `map`: a map

###### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
let map = map.insert(("world", 21)).insert(("hello", 42));
assert_eq(|_|"", [("hello", 42), ("world", 21)], map.to_array)
```

##### method `erase`

Type: `Minilib.Collection.Trait::Map::MapKey map -> map -> map`

Erases all entries whose key is equivalent to the specified key.

###### Parameters

- `key`: a key
- `map`: a map

###### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
let map = map.insert(("world", 21)).insert(("hello", 42));
let map = map.erase("world");
assert_eq(|_|"", [("hello", 42)], map.to_array)
```

##### method `set`

Type: `Minilib.Collection.Trait::Map::MapKey map -> Std::Option (Minilib.Collection.Trait::Map::MapValue map) -> map -> map`

Inserts an entry to a map, or erases an entry from a map.

Semantically, `map.set(key, opt_v)` is equivalent to
`match opt_v { some(v) => map.insert(key, v), none() => map.erase(key) }`.

###### Parameters

- `key`: A key
- `opt_value`: If `some(v)`, an element is inserted. if `none()`, any element for `key` is erased.
- `map`: A map

###### Example

```fix
import Minilib.Collection.TreapMap;
let map: TreapMap (KeyLessThan String) String I64 = empty;
let map = map.set("world", some(21));
let map = map.set("hello", some(42));
let map = map.set("world", none());
assert_eq(|_|"", [("hello", 42)], map.to_array)
```

##### method `act`

Type: `[f : Std::Functor] Minilib.Collection.Trait::Map::MapKey map -> (Std::Option (Minilib.Collection.Trait::Map::MapValue map) -> f (Std::Option (Minilib.Collection.Trait::Map::MapValue map))) -> map -> f map`

Modifies a map by a functorial action.

Semantically, `map.act(key, fun)` is equivalent to
`fun(map.find(key)).Functor::map(|opt_v| map.set(key, opt_v))`.

`action` is a function which takes an `Option v` as an argument and returns an `f (Option v)`,
 where `v` is equal to `MapValue map`.
 The argument of `action` is `some(old_value)` if there is an entry for the specified key, `none()` if there is no entry.
 `action` should return a lifted value for `f` of `some(new_value)`
  if you want to keep the entry (with or without changing the value),
  or return a lifted value for `f` of `none()` if you want to remove the entry.

###### Parameters

- `key`: A key
- `action`: The functorial action to be performed on the value for the key `key`.
- `map`: A map

###### Example

```fix
import Minilib.Collection.PTreeMap;
let map: PTreeMap I64 I64 = empty;
let map = map.insert((10, 33)).insert((22, 55));
let arr: Array (PTreeMap I64 I64) = map.act(10, |opt_v| Array::from_map(3, |i| opt_v.Functor::map(add(i))));
assert_eq(|_|"case1", 3, arr.@size);;
assert_eq(|_|"case2", some(33 + 1), arr.@(1).find(10));;
assert_eq(|_|"case3", some(33 + 2), arr.@(2).find(10))
```

##### method `to_iter`

Type: `[?i : Std::Iterator, Std::Iterator::Item ?i = (Minilib.Collection.Trait::Map::MapKey map, Minilib.Collection.Trait::Map::MapValue map)] map -> ?i`

Converts a map into an iterator of entries.

###### Parameters

- `map`: a map

###### Example

```fix
import Minilib.Collection.PTreeMap;
let map: PTreeMap I64 I64 = empty;
let map = map.insert((22, 55)).insert((10, 33));
let str = map.to_iter.Iterator::map(to_string).join(" ");
assert_eq(|_|"", "(10, 33) (22, 55)", str)
```

##### method `to_array`

Type: `map -> Std::Array (Minilib.Collection.Trait::Map::MapKey map, Minilib.Collection.Trait::Map::MapValue map)`

Converts a map into an array of entries.

###### Parameters

- `map`: a map

###### Example

```fix
import Minilib.Collection.PTreeMap;
let map: PTreeMap I64 I64 = empty;
let map = map.insert((22, 55)).insert((10, 33));
let arr = map.to_array;
assert_eq(|_|"", [(10, 33), (22, 55)], arr)
```

##### method `select_range`

Type: `[?i : Std::Iterator, Std::Iterator::Item ?i = (Minilib.Collection.Trait::Map::MapKey map, Minilib.Collection.Trait::Map::MapValue map)] Minilib.Collection.Trait::Bound (Minilib.Collection.Trait::Map::MapKey map) -> Minilib.Collection.Trait::Bound (Minilib.Collection.Trait::Map::MapKey map) -> Std::Bool -> map -> ?i`

Finds all entries in the specified range.

###### Note

If `map` does not implement `SortedMap`, this method may be undefined.

###### Parameters

- `lower_bound`: the lower bound of the range
- `upper_bound`: the upper bound of the range
- `ascending`: order of entries (true: ascending, false: descending)
- `map`: a map

###### Example

```fix
import Minilib.Collection.PTreeMap;

// creates a map `{ (1, "o"), (2, "x"), (3, "o"), (4, "x"), (5, "o") }`.
let map: PTreeMap I64 String = range(1, 6).fold(empty, |i, map|
           map.insert((i, if i%2==1 {"o"} else {"x"})));
// finds all entries where 2 <= key < 5 in ascending order
let a = map.select_range(included(2), excluded(5), true).to_array;
assert_eq(|_|"case1", [(2, "x"), (3, "o"), (4, "x")], a);;
// finds all entries where 2 < key <= 5 in descending order
let a = map.select_range(excluded(2), included(5), false).to_array;
assert_eq(|_|"case2", [(5, "o"), (4, "x"), (3, "o")], a);;
// finds all entries where key < 4 in descending order
let a = map.select_range(unbound(), excluded(4), false).to_array;
assert_eq(|_|"case3", [(3, "o"), (2, "x"), (1, "o")], a);;
// finds all entries where 2 <= key in ascending order
let a = map.select_range(included(2), unbound(), true).to_array;
assert_eq(|_|"case4", [(2, "x"), (3, "o"), (4, "x"), (5, "o")], a);;
// finds all entries in ascending order
let a = map.select_range(unbound(), unbound(), true).to_array;
assert_eq(|_|"case5", [(1,"o"), (2,"x"), (3,"o"), (4,"x"), (5,"o")], a)
```

#### trait `set : Set`

The trait for abstract sets.

##### type `SetElem`

Defined as: `SetElem set`

The type of the elements.

##### method `is_empty`

Type: `set -> Std::Bool`

Checks whether a set is empty.

###### Parameters

- `set`: a set

###### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = empty;
assert_eq(|_|"", true, set.is_empty);;
let set = set.insert(42);
assert_eq(|_|"", false, set.is_empty)
```

##### method `@size`

Type: `set -> Std::I64`

Gets the number of elements in a set.

###### Parameters

- `set`: a set

###### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = empty;
assert_eq(|_|"", 0, set.@size);;
let set = set.insert(42);
assert_eq(|_|"", 1, set.@size)
```

##### method `contains`

Type: `Minilib.Collection.Trait::Set::SetElem set -> set -> Std::Bool`

Checks whether a set contains the specified element.

###### Parameters

- `elem`: a element
- `set`: a set

###### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = [1, 2, 3].to_iter.fold(empty, insert);
assert_eq(|_|"", true, set.contains(2));;
assert_eq(|_|"", false, set.contains(5))
```

##### method `insert`

Type: `Minilib.Collection.Trait::Set::SetElem set -> set -> set`

Inserts an element into a set.

###### Parameters

- `elem`: a element
- `set`: a set

###### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = empty;
let set = set.insert(2).insert(3).insert(1);
assert_eq(|_|"", [1, 2, 3], set.to_array)
```

##### method `erase`

Type: `Minilib.Collection.Trait::Set::SetElem set -> set -> set`

Erases all elements which is equivalent to the specified element.

###### Parameters

- `elem`: a element
- `set`: a set

###### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = empty;
let set = set.insert(2).insert(3).insert(1);
let set = set.erase(2);
assert_eq(|_|"", [1, 3], set.to_array)
```

##### method `intersect`

Type: `set -> set -> set`

Calculates intersection of two sets.

###### Parameters

- `set1`: a set
- `set2`: another set

###### Example

```fix
import Minilib.Collection.PTreeSet;
let set1: PTreeSet I64 = [1, 2, 3, 4, 5].to_iter.fold(empty, insert);
let set2: PTreeSet I64 = [3, 4, 5, 6, 7].to_iter.fold(empty, insert);
let set = set1.intersect(set2);
assert_eq(|_|"", [3, 4, 5], set.to_array)
```

##### method `merge`

Type: `set -> set -> set`

Calculates union of two sets.

###### Parameters

- `set1`: a set
- `set2`: another set

###### Example

```fix
import Minilib.Collection.PTreeSet;
let set1: PTreeSet I64 = [1, 2, 3, 4, 5].to_iter.fold(empty, insert);
let set2: PTreeSet I64 = [3, 4, 5, 6, 7].to_iter.fold(empty, insert);
let set = set1.merge(set2);
assert_eq(|_|"", [1, 2, 3, 4, 5, 6, 7], set.to_array)
```

##### method `to_iter`

Type: `[?i : Std::Iterator, Std::Iterator::Item ?i = Minilib.Collection.Trait::Set::SetElem set] set -> ?i`

Converts a set into an iterator.

###### Parameters

- `set`: a set

###### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = PTreeSet::empty.insert(3).insert(1).insert(2);
let str = set.to_iter.map(to_string).join(" ");
assert_eq(|_|"", "1 2 3", str)
```

##### method `to_array`

Type: `set -> Std::Array (Minilib.Collection.Trait::Set::SetElem set)`

Converts a set into an array.

###### Parameters

- `set`: a set

###### Example

```fix
import Minilib.Collection.PTreeSet;
let set: PTreeSet I64 = PTreeSet::empty.insert(3).insert(1).insert(2);
assert_eq(|_|"", [1, 2, 3], set.to_array)
```

##### method `select_range`

Type: `[?i : Std::Iterator, Std::Iterator::Item ?i = Minilib.Collection.Trait::Set::SetElem set] Minilib.Collection.Trait::Bound (Minilib.Collection.Trait::Set::SetElem set) -> Minilib.Collection.Trait::Bound (Minilib.Collection.Trait::Set::SetElem set) -> Std::Bool -> set -> ?i`

Finds all elements in the specified range.

###### Note

If `set` does not implement `SortedSet`, this method may be undefined.

###### Parameters

- `lower_bound`: the lower bound of the range
- `upper_bound`: the upper bound of the range
- `ascending`: order of elements (true: ascending, false: descending)
- `set`: a set

###### Example

```fix
import Minilib.Collection.PTreeSet;

// creates a set containing 0, 1, 2, ..., 14.
let set: PTreeSet I64 = range(0, 15).fold(empty, insert);
// finds all elements where 5 <= key < 10 in ascending order
let a = set.select_range(included(5), excluded(10), true).to_array;
assert_eq(|_|"case1", [5, 6, 7, 8, 9], a);;
// finds all elements where 5 < key <= 10 in descending order
let a = set.select_range(excluded(5), included(10), false).to_array;
assert_eq(|_|"case2", [10, 9, 8, 7, 6], a);;
// finds all elements where key < 10 in ascending order
let a = set.select_range(unbound(), excluded(10), true).to_array;
assert_eq(|_|"case3", [0, 1, 2, 3, 4, 5, 6, 7, 8, 9], a);;
// finds all elements where 5 <= key in descending order
let a = set.select_range(included(5), unbound(), false).to_array;
assert_eq(|_|"case4", [14, 13, 12, 11, 10, 9, 8, 7, 6, 5], a);;
// finds all elements in ascending order
let a = set.select_range(unbound(), unbound(), true).to_array;
assert_eq(|_|"case5", [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14], a)
```

#### trait `SortedMap = Minilib.Collection.Trait::Map + Minilib.Collection.Trait::SortedMapIF`

Kind: `*`

The trait for sorted maps.

#### trait `map : SortedMapIF`

The interface for sorted maps.
This trait is intentionally empty, but `select_range` must be defined.

#### trait `SortedSet = Minilib.Collection.Trait::Set + Minilib.Collection.Trait::SortedSetIF`

Kind: `*`

The trait for sorted sets.

#### trait `set : SortedSetIF`

The interface for sorted sets.
This trait is intentionally empty, but `select_range` must be defined.

## Trait implementations

### impl `Minilib.Collection.Trait::Bound : Std::Functor`

### impl `[a : Std::ToString] Minilib.Collection.Trait::Bound a : Std::ToString`

### impl `Minilib.Collection.Trait::KeyCompareWithFunc k : Minilib.Collection.Trait::KeyCompare`

### impl `[k : Std::LessThan] Minilib.Collection.Trait::KeyGreaterThan k : Minilib.Collection.Trait::KeyCompare`

### impl `[k : Std::LessThan] Minilib.Collection.Trait::KeyLessThan k : Minilib.Collection.Trait::KeyCompare`