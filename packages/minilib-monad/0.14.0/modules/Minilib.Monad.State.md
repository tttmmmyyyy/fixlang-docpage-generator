# Minilib.Monad.State

Defined in minilib-monad@0.14.0

State Monad which maintains a mutable state.

## Example

```fix
let sm: StateT String IO () = do {
    let str = *get_state;
    println(str).lift_io;;    // will print "hello"
    put_state("world")
};
let (str, ()) = *sm.run_state_t("hello");
assert_eq(|_| "str", "world", str)
```

## Values

### namespace Minilib.Monad.State

#### eval_state

Type: `s -> Minilib.Monad.State::State s a -> a`

Runs a State monad with the supplied initial state and return the final value, discarding the final state.

##### Parameters

- `s`: the initial state
- `ma` the State monad

#### eval_state_t

Type: `[m : Std::Monad] s -> Minilib.Monad.State::StateT s m a -> m a`

Runs a StateT monad with the supplied initial state and return the final value, discarding the final state.

##### Parameters

- `s`: the initial state
- `ma` the StateT monad

##### Example

```fix
let sm: StateT I64 IO String = do {
    State::mod_state(add(22));;
    pure $ (*get_state).to_string
};
let str = *sm.eval_state_t(20);
assert_eq(|_|"", "42", str)
```

#### exec_state

Type: `s -> Minilib.Monad.State::State s a -> s`

Runs a State monad with the supplied initial state and return the final state, discarding the final value.

##### Parameters

- `s`: the initial state
- `ma` the State monad

#### exec_state_t

Type: `[m : Std::Monad] s -> Minilib.Monad.State::StateT s m a -> m s`

Runs a StateT monad with the supplied initial state and return the final state, discarding the final value.

##### Parameters

- `s`: the initial state
- `ma` the StateT monad

##### Example

```fix
let sm: StateT String IO () = do {
    State::mod_state(concat(" world"));;
    pure $ ()
};
let str = *sm.exec_state_t("hello");
assert_eq(|_|"", "hello world", str)
```

#### gets

Type: `[sm : Minilib.Monad.State::MonadState] (Minilib.Monad.State::MonadStateIF::StateType sm -> a) -> sm a`

`gets(f)` is same as `get_state.map(f)`.

#### lens_state

Type: `((s -> Minilib.Functor.Pair::PairLT a Minilib.Monad.Iden::Iden s) -> t -> Minilib.Functor.Pair::PairLT a Minilib.Monad.Iden::Iden t) -> Minilib.Monad.State::State s a -> Minilib.Monad.State::State t a`

Transforms a State monad with a lens action.

For example, if `Foo` has a field `bar: Bar`, then `act_bar` is a function of type
`[f: Functor] (Bar -> f Bar) -> (Foo -> f Foo)`.
Using `act_bar`, a state monad of `Bar` can be transformed to a state monad of `Foo`.

Note that `act_xxx` can be composed, for example `Foo::act_bar << Bar::act_baz << Baz::act_qux`.

##### Parameters

- `act`: an action from parent state (of type `t`) to child state (of type `s`)
- `sma`: a State monad for child state (of type `s`)

##### Example

```fix
type Bar = unbox struct { v: I64 };
type Foo = unbox struct { bar: Bar };

change_bar: I64 -> State Bar ();
change_bar = |x| State::mod_state(mod_v(add(x)));

change_foo: I64 -> State Foo ();
change_foo = |x| change_bar(x).lens_state(Foo::act_bar);

main: IO () = (
   let foo = Foo { bar: Bar { v: 22 }};
   let foo = change_foo(20).exec_state(foo);
   assert_eq(|_|"", 42, foo.@bar.@v)
);
```

#### lens_state_t

Type: `[m : Std::Functor, m : Std::Monad] ((s -> Minilib.Functor.Pair::PairLT a m s) -> t -> Minilib.Functor.Pair::PairLT a m t) -> Minilib.Monad.State::StateT s m a -> Minilib.Monad.State::StateT t m a`

Transforms a StateT monad with a lens action.

For example, if `Foo` has a field `bar: Bar`, then `act_bar` is a function of type
`[f: Functor] (Bar -> f Bar) -> (Foo -> f Foo)`.
Using `act_bar`, a state monad of `Bar` can be transformed to a state monad of `Foo`.

Note that `act_xxx` can be composed, for example `Foo::act_bar << Bar::act_baz << Baz::act_qux`.

##### Parameters

- `act`: an action from parent state (of type `t`) to child state (of type `s`)
- `sma`: a StateT monad for child state (of type `s`)

##### Example

```fix
module DocTest;
import Minilib.Monad.State;

type Bar = unbox struct { v: I64 };
type Foo = unbox struct { bar: Bar };

change_bar: I64 -> StateT Bar IO ();
change_bar = |x| State::mod_state(mod_v(add(x)));

change_foo: I64 -> StateT Foo IO ();
change_foo = |x| change_bar(x).lens_state_t(Foo::act_bar);

main: IO () = (
   let foo = Foo { bar: Bar { v: 22 }};
   let foo = *change_foo(20).exec_state_t(foo);
   assert_eq(|_|"", 42, foo.@bar.@v)
);
```

#### make_state_monad

Type: `(s -> (s, a)) -> Minilib.Monad.State::State s a`

Creates a State monad from a function.

##### Parameters

- `f`: a function which takes an initial state and returns a final state and a return value.

##### Example

```fix
let sm: State String I64 = make_state_monad $ |s| (s + " world", 42);
let (str, i64val) = sm.run_state("hello");
assert_eq(|_|"", "hello world", str);;
assert_eq(|_|"", 42, i64val)
```

#### make_state_t_monad

Type: `[m : Std::Monad] (s -> m (s, a)) -> Minilib.Monad.State::StateT s m a`

Creates a StateT monad from a function.

##### Parameters

- `f`: a function which takes an initial state and returns a final state and a return value.

##### Example

```fix
let sm: StateT String IO I64 = make_state_t_monad $ |s| pure $ (s + " world", 42);
let (str, i64val) = *sm.run_state_t("hello");
assert_eq(|_|"", "hello world", str);;
assert_eq(|_|"", 42, i64val)
```

#### map_state_t

Type: `[m : Std::Monad, n : Std::Monad] (m (s, a) -> n (s, b)) -> Minilib.Monad.State::StateT s m a -> Minilib.Monad.State::StateT s n b`

Maps both the return value and final state.

#### mod_state

Type: `[sm : Minilib.Monad.State::MonadState] (Minilib.Monad.State::MonadStateIF::StateType sm -> Minilib.Monad.State::MonadStateIF::StateType sm) -> sm ()`

A monad that modifies the current state with the specified function.

#### run_state

Type: `s -> Minilib.Monad.State::State s a -> (s, a)`

Runs a State monad with the supplied initial state.

##### Parameters

- `s`: the initial state
- `ma` the State monad

##### Example

```fix
let sm: State String I64 = do {
    State::mod_state(concat(" world"));;
    pure $ 42
};
let (str, i64val) = sm.run_state("hello");
assert_eq(|_|"", "hello world", str);;
assert_eq(|_|"", 42, i64val)
```

#### run_state_t

Type: `[m : Std::Monad] s -> Minilib.Monad.State::StateT s m a -> m (s, a)`

Runs a StateT monad with the supplied initial state.

##### Parameters

- `s`: the initial state
- `ma` the StateT monad

##### Example

```fix
let sm: StateT String IO I64 = do {
    State::mod_state(concat(" world"));;
    pure $ 42
};
let (str, i64val) = *sm.run_state_t("hello");
assert_eq(|_|"", "hello world", str);;
assert_eq(|_|"", 42, i64val)
```

#### state

Type: `(s -> (s, a)) -> Minilib.Monad.State::State s a`

Synonym of `make_state_monad`.

#### state_t

Type: `[m : Std::Monad] (s -> m (s, a)) -> Minilib.Monad.State::StateT s m a`

Synonym of `make_state_t_monad`.

### namespace Minilib.Monad.State::MonadStateIF

#### get_state

Type: `[sm : Minilib.Monad.State::MonadStateIF] sm (Minilib.Monad.State::MonadStateIF::StateType sm)`

Trait member of `Minilib.Monad.State::MonadStateIF`

A monad that returns the internal state as a value.

#### mod_state_

Type: `[sm : Minilib.Monad.State::MonadStateIF] (Minilib.Monad.State::MonadStateIF::StateType sm -> Minilib.Monad.State::MonadStateIF::StateType sm) -> sm ()`

Trait member of `Minilib.Monad.State::MonadStateIF`

A monad that modifies the current state with the specified function.

#### put_state

Type: `[sm : Minilib.Monad.State::MonadStateIF] Minilib.Monad.State::MonadStateIF::StateType sm -> sm ()`

Trait member of `Minilib.Monad.State::MonadStateIF`

A monad that puts the specified value to the internal state.

### namespace Minilib.Monad.State::SVar

#### get

Type: `[m : Minilib.Monad.State::MonadState, Minilib.Monad.State::MonadStateIF::StateType m = s] Minilib.Monad.State::SVar s a -> m a`

Get the substate from a variable.

Example:
```
let a = *svar.get;
```

##### Parameters

- `svar` - A variable

#### make

Type: `(s -> (a -> Std::Result a a) -> Std::Result a s) -> Minilib.Monad.State::SVar s a`

Create a variable bound to a substate.

Example:
```
let svar = SVar::make(|s| s[^a]);
```

##### Parameters

- `f` - A function from a state to the store of a substate.

#### mod

Type: `[m : Minilib.Monad.State::MonadState, Minilib.Monad.State::MonadStateIF::StateType m = s] (a -> a) -> Minilib.Monad.State::SVar s a -> m ()`

Modify the substate using a variable.

Example:
```
svar.mod(|val| val + 123);;
```

##### Parameters

- `f` - A function to modify the substate
- `svar` - A variable

#### set

Type: `[m : Minilib.Monad.State::MonadState, Minilib.Monad.State::MonadStateIF::StateType m = s] a -> Minilib.Monad.State::SVar s a -> m ()`

Set the substate to a variable.

Example:
```
svar.SVar::set(123);;
```

##### Parameters

- `val` - A value to set
- `svar` - A variable

#### whole_state

Type: `Minilib.Monad.State::SVar s s`

A variable bound to the whole state.

## Types and aliases

### namespace Minilib.Monad.State

#### SVar

Defined as: `type SVar s a = unbox struct { ...fields... }`

A variable bound to a substate of the StateT monad (including State monad).
You can get, set, and modify the bound substate.
This is similar to `AsyncTask::Var`, but the result of each operation is a StateT monad, not an IO monad.

##### Example

```fix
import Minilib.Monad.State;
import Minilib.Monad.IO;
type Product = unbox struct {
     name: String,
     price: I64,
};
type Shop = unbox struct {
     products: Array Product
};

main: IO ();
main = (
   let apple = Product { name: "apple", price: 100 };
   let orange = Product { name: "orange", price: 120 };
   let shop = Shop { products: [apple, orange] };
   let shop = *do {
       let products: SVar Shop (Array Product) = SVar::make(|shop| shop[^products]);
       let product: I64 -> SVar Shop Product = |i| SVar::make(|shop| shop[^products][i]);
       let name: I64 -> SVar Shop String = |i| SVar::make(|shop| shop[^products][i][^name]);
       assert_eq(|_|"", "apple", (*product(0).get).@name).lift_io;;
       product(1).SVar::set(Product { name: "grape", price: 60 });;
       products.mod(push_back(Product { name: "banana", price: 80 }));;
       assert_eq(|_|"", "grape", (*products.get).@(1).@name).lift_io;;
       name(2).SVar::set("long-banana");;
       pure()
   }.exec_state_t(shop);
   assert_eq(|_|"", 3, shop.@products.@size);;
   assert_eq(|_|"", "long-banana", shop.@products.@(2).@name)
);
```

##### field `data`

Type: `s -> (a -> Std::Result a a) -> Std::Result a s`

#### State

Defined as: `type State s = Minilib.Monad.State::StateT s Minilib.Monad.Iden::Iden`

`State s` is an alias of `StateT s Iden`.

#### StateT

Defined as: `type [m : *->*] StateT s m a = unbox struct { ...fields... }`

State monad wraps a function from a initial state to a pair of a value and a final state.

##### field `data`

Type: `s -> m (s, a)`

## Traits and aliases

### namespace Minilib.Monad.State

#### trait `MonadState = Std::Monad + Minilib.Monad.State::MonadStateIF`

Kind: `*->*`

A trait for the interface of generic state monads.

#### trait `[sm : *->*] sm : MonadStateIF`

A trait for generic state monads that manages the internal state.

##### type `StateType`

Defined as: `StateType sm`

The type of the internal state.

##### method `get_state`

Type: `sm (Minilib.Monad.State::MonadStateIF::StateType sm)`

A monad that returns the internal state as a value.

##### method `put_state`

Type: `Minilib.Monad.State::MonadStateIF::StateType sm -> sm ()`

A monad that puts the specified value to the internal state.

##### method `mod_state_`

Type: `(Minilib.Monad.State::MonadStateIF::StateType sm -> Minilib.Monad.State::MonadStateIF::StateType sm) -> sm ()`

A monad that modifies the current state with the specified function.

## Trait implementations

### impl `Minilib.Monad.State::StateT s : Minilib.Monad.Trans::MonadTrans`

### impl `[m : Minilib.Monad.Error::MonadError] Minilib.Monad.State::StateT s m : Minilib.Monad.Error::MonadErrorIF`

### impl `[m : Minilib.Monad.IO::MonadIOFail] Minilib.Monad.State::StateT s m : Minilib.Monad.IO::MonadIOFailIF`

### impl `[m : Minilib.Monad.IO::MonadIO] Minilib.Monad.State::StateT s m : Minilib.Monad.IO::MonadIOIF`

### impl `[m : Std::Monad] Minilib.Monad.State::StateT s m : Minilib.Monad.State::MonadStateIF`

### impl `[m : Std::Monad] Minilib.Monad.State::StateT s m : Std::Functor`

### impl `[m : Std::Monad] Minilib.Monad.State::StateT s m : Std::Monad`