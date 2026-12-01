# Types and Static Analysis

## Compiler warnings and inference scope

### Compile-time type warnings

Attribution: `1.17.0`.

In 1.17, type inference draws on patterns within the current function and reports issues as compiler warnings. It can flag missing map or struct fields, remote calls or captures on values that cannot be modules, anonymous calls on values of incompatible types, structural comparisons of structs or of disjoint types, binary segments that require a specifier such as `::binary`, and invalid `rescue` targets or exception fields.

### Undefined function warnings

Attribution: `1.17.0-changelog`.

The compiler warns about undefined function calls to modules defined in the same context as the caller.

### Type checking at function calls

Attribution: `1.18`.

The compiler infers argument types from patterns and uses inferred return types to warn when a call passes incompatible arguments or when the caller tries to match an impossible result. The checker supports tuple and list types, with guard-based inference and checking of `for`, `with`, and closures still pending.

### Unreachable private clauses

Attribution: `1.18`.

The compiler uses calls within a module to identify private clauses that cannot be reached. If the only call is `private(Integer.parse(text))`, clauses taking `nil` or a bare string are unreachable because `Integer.parse/1` returns a tuple or `:error`.

### Protocol type checking

Attribution: `1.19`.

The compiler checks protocol dispatch and implementations. It warns when a type has no matching implementation, such as a `%Range{}` in string interpolation (`String.Chars`) or a `%Date{}` used as a `for` generator (`Enumerable`).

### Anonymous function and capture types

Attribution: `1.19`.

The compiler infers parameter and return types for anonymous functions and warns about incompatible calls, such as `fun.("hello")` when `fun = fn %{} -> :map end`. Function captures such as `&String.to_integer/1` also propagate type information.

### Inference and checking across modules

Attribution: `1.20-type-system-guide`.

The 1.20 guide describes inference using signatures from the current module, standard library, and dependencies. Calls to other modules in the same project are treated as `dynamic()` during inference, and the subsequent whole-project check uses the inferred types from those modules.

## Gradual function types and use-based refinement

### Call checks for `dynamic()` types

Attribution: `1.20`.

For a `dynamic(type)` argument, the checker accepts any overlap with the parameter type and warns when the types are disjoint. Division accepts an argument inferred as `dynamic(integer() or binary())`, and passing that argument to `Map.fetch!/2` triggers a warning because it can never be a map.

### Narrowing `dynamic()` from use

Attribution: `1.20`.

The checker starts function arguments at `dynamic()` and refines them from how they are used. For example, `data.a + data.b` constrains `data` to a map with numeric `:a` and `:b` fields, so `data.a + data` triggers a warning because `data` is used as both a map and a number.

### Function clause types

Attribution: `1.20-type-system-guide`.

In Elixir 1.20, set-theoretic type expressions appear in compiler diagnostics. The checker describes the following function as `(integer() -> integer()) and (boolean() -> boolean())`, preserving the return type for each input type.

```elixir
def negate(x) when is_integer(x), do: -x
def negate(x) when is_boolean(x), do: not x
```

### Integer literals in inferred types

Attribution: `1.20-type-system-guide`.

Integer literals such as `1` and `42` both appear as `integer()` in inferred types.

### Gradual types of composite values

Attribution: `1.20-type-system-guide`.

The type reference treats `{:ok, dynamic()}` as `dynamic({:ok, term()})`, so the gradual type applies to the whole tuple.

## Lists, tuples, and size guards

### Non-empty list arguments

Attribution: `1.18-type-system-guide`.

The guide's planned list checking distinguishes `[]` from `non_empty_list(a)` and requires a non-empty argument for `hd/1` and `tl/1`. A `[head | _]` match proves the list has an element, and `hd(String.split(text, ","))` has the required input because `String.split/2` always returns a non-empty list.

### Open tuple types

Attribution: `1.18-type-system-guide`.

In the type checker's notation, `{atom(), integer(), ...}` describes a tuple with an atom first, an integer second, and any number of additional elements. The guide illustrates intended guard refinement with `is_integer(elem(tuple, 1))`, which establishes a minimum arity of two and an integer in the second position.

### Static and dynamic tuple indexing

Attribution: `1.18-type-system-guide`.

For static checking, `elem/2` takes a nonnegative literal index within the tuple's known bounds and infers that element's type. A nonliteral integer index uses the guide's dynamic fallback, illustrated as `dynamic({...a}), integer() -> dynamic(a)`, so invalid indices can still raise at runtime.

```elixir
elem({:ok, "hello"}, 1) # inferred as binary()
# elem({:ok, "hello"}, 2) has a literal index outside the tuple's bounds.
```

### Improper list types

Attribution: `1.20-type-system-guide`.

The second argument to `non_empty_list/2` gives the tail type, so `[1, 2 | 3]` has type `non_empty_list(integer(), integer())`. A proper list in the tail is folded into the element type, so `non_empty_list(integer(), list(binary()))` is equivalent to `non_empty_list(integer() or binary(), empty_list())`.

### Collection size guards

Attribution: `1.20`.

Tuple size guards refine the possible arities, so `when tuple_size(tuple) < 3` makes `elem(tuple, 2)` a type violation. The checker uses map and list size guards to distinguish empty from nonempty collections.

## Map keys, domains, and operations

### Map key guards

Attribution: `1.20`.

`when is_map_key(map, :foo)` refines `map` to an open map with the required key, written `%{..., foo: dynamic()}`. `when not is_map_key(map, :foo)` infers `%{..., foo: not_set()}`, so accessing `map.foo` in that clause triggers a type warning.

### Optional map keys

Attribution: `1.20-type-system-guide`.

`if_set(type)` marks a literal map key as optional. The map type below requires `:name` and constrains `:age` to an integer whenever it is present.

```text
%{name: binary(), age: if_set(integer())}
```

### Map key domains

Attribution: `1.20-type-system-guide`.

Keys written as types are optional, so a fetch from `%{integer() => binary()}` can still miss any particular integer key. Key domains track broad types, so `list(integer())` and `list(binary())` as key types collapse to the same `list()` domain and their value types are unioned.

```text
%{list(integer()) => integer(), list(binary()) => binary()}
%{list() => integer() or binary()}
```

The `bitstring()` key domain covers only non-binary bitstrings.

### Literal keys within map key domains

Attribution: `1.20-type-system-guide`.

A literal atom key can override the value type for its domain. In `%{atom() => binary(), root: integer()}`, `:root` is required and holds an integer, and any other atom key holds a binary.

### Key tracking in map operations

Attribution: `1.20.0`.

On a map of unknown shape, the compiler infers `%{..., age: integer()}` from `Map.put(map, :age, 42)`, `%{..., age: if_set(integer())}` from `Map.replace(map, :age, 42)`, and `%{..., age: not_set()}` from `Map.delete(map, :age)`. A function that calls `Map.fetch!(map, :age)` can now infer that its callers must supply the key.

## Control flow and struct checks

### Narrowing across clauses

Attribution: `1.20`.

In `case` and conditionals, the checker uses earlier branches to refine later ones and detect redundant clauses. After a `nil` clause handles the missing environment variable, the next clause receives a binary.

```elixir
case System.get_env("SOME_VAR") do
  nil -> :not_found
  value -> {:ok, String.upcase(value)}
end
```

### Type warnings after comprehensions

Attribution: `1.20-type-system-guide`.

The checker assumes a `for` body executes at least once, so it can warn about `x + 1` below even when the caller passes an empty list and an integer. When an empty list is a valid path, guard the comprehension with an explicit condition such as `if items != [] do`.

```elixir
def example(x, items) do
  for _ <- items, do: Atom.to_string(x)
  x + 1
end
```

### Struct update checks

Attribution: `1.19.0`.

Match the expected struct before using struct update syntax. The match also lets the compiler check the keys when you use map update syntax.

```elixir
def put_path(%URI{} = uri, path), do: %URI{uri | path: path}
```

### Redundant struct clauses

Attribution: `1.20.3`.

The type checker now flags a struct-specific clause such as `%URI{}` after a `%_{}` catch-all. Put specific struct clauses first if they need separate handling.
