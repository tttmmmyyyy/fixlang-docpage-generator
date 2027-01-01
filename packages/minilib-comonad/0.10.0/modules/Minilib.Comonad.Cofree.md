# Minilib.Comonad.Cofree

Defined in minilib-comonad@0.10.0

Cofree Comonad.

A Cofree Comonad has a state and a functor of its child Cofree Comonad.

## Examples

`Cofree Option a` can represent a non-empty list.

```fix
let list: Cofree Option I64 =
    cofree $ (1, some $
      cofree $ (2, some $
        cofree $ (3, none())
      )
    );
pure()
```

`Cofree Array a` can represent a tree.

```fix
let tree: Cofree Array String =
    cofree $ ("root", [
      cofree $ ("left", [
         cofree $ ("leaf1-1", []),
         cofree $ ("leaf1-2", []),
      ]),
      cofree $ ("right", [
         cofree $ ("leaf2-1", []),
         cofree $ ("leaf2-2", []),
      ]),
    ]);
pure()
```

## Values

### namespace Minilib.Comonad.Cofree

#### cofree

Type: `(a, f (Minilib.Comonad.Cofree::Cofree f a)) -> Minilib.Comonad.Cofree::Cofree f a`

Creates a Cofree Comonad.

##### Parameters

- `(a, fwa)`: a state and a functor of its child Cofree Comonad.

#### coiter

Type: `[f : Std::Functor] (a -> f a) -> a -> Minilib.Comonad.Cofree::Cofree f a`

Creates a Cofree Comonad from a generator function and an initial state.

##### Parameters

- `f`: a generator function
- `a`: an initial state

##### Example

```fix
let f = |n:I64| if n <= 1 { [] } else { [n / 2, n - n / 2] };
let tree = coiter(f, 5);
let tree_to_string = fix $ |tree_to_string, tree| (
       let (a, children) = tree.run_cofree;
       let arr = [a.to_string] + children.map(tree_to_string);
       arr.to_string
 );
let str = tree.tree_to_string;
//println(str);;
assert_eq(|_|"", "[5, [2, [1], [1]], [3, [1], [2, [1], [1]]]]", str)
```

#### run_cofree

Type: `Minilib.Comonad.Cofree::Cofree f a -> (a, f (Minilib.Comonad.Cofree::Cofree f a))`

Runs a Cofree Comonad.

##### Parameters

- `wa`: a Cofree Comonad

#### unfold

Type: `[f : Std::Functor] (b -> (a, f b)) -> b -> Minilib.Comonad.Cofree::Cofree f a`

Creates a Cofree Comonad from an unfolding function and a folded data.

##### Parameters

- `h`: an unfolding function
- `b`: a folded data

##### Example

```fix

let h = |arr: Array I64| if arr.@size == 1 { (arr.@(0), none()) } else {
           (arr.get_last.as_some, some $ arr.pop_back) };
let arr = [1, 2, 3];
let list = unfold(h, arr);
let list_to_string = fix $ |list_to_string, list| (
       let a = list.extract;
       a.to_string + ":" + list.unwrap.Functor::map(list_to_string).as_some_or("")
 );
let str = list.list_to_string;
//println(str);;
assert_eq(|_|"", "3:2:1:", str)
```

### namespace Minilib.Comonad.Cofree::ComonadCofreeIF

#### unwrap

Type: `[w : Minilib.Comonad.Cofree::ComonadCofreeIF] w a -> Minilib.Comonad.Cofree::ComonadCofreeIF::FunctorType w (w a)`

Trait member of `Minilib.Comonad.Cofree::ComonadCofreeIF`

Gets the functor of child Cofree Comonad.

##### Parameters

- `wa`: a Cofree Comonad

## Types and aliases

### namespace Minilib.Comonad.Cofree

#### Cofree

Defined as: `type [f : *->*] Cofree f a = box struct { ...fields... }`

##### field `data`

Type: `(a, f (Minilib.Comonad.Cofree::Cofree f a))`

## Traits and aliases

### namespace Minilib.Comonad.Cofree

#### trait `ComonadCofree = Minilib.Trait.Comonad::Comonad + Minilib.Comonad.Cofree::ComonadCofreeIF`

Kind: `*->*`

#### trait `[w : *->*] w : ComonadCofreeIF`

##### type `FunctorType`

Defined as: `FunctorType w : *->*`

##### method `unwrap`

Type: `w a -> Minilib.Comonad.Cofree::ComonadCofreeIF::FunctorType w (w a)`

Gets the functor of child Cofree Comonad.

###### Parameters

- `wa`: a Cofree Comonad

## Trait implementations

### impl `[f : *->*] Minilib.Comonad.Cofree::Cofree f : Minilib.Comonad.Cofree::ComonadCofreeIF`

### impl `[f : Std::Functor] Minilib.Comonad.Cofree::Cofree f : Minilib.Trait.Comonad::Comonad`

### impl `[f : Std::Functor] Minilib.Comonad.Cofree::Cofree f : Std::Functor`