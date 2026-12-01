# Language and compiler

Attribution: **September notes** refers to `2026-09-erlang-otp-release-notes`.

Attribution: **October notes** refers to `2026-10-erlang-otp-release-notes`.

## Compiler warnings and diagnostics

### Bare catch warnings (28; 29.0)

In OTP 28, the warning is opt-in. Enable `warn_deprecated_catch` in project compiler options or with `-compile(warn_deprecated_catch).` to flag `catch Expr`. Suppress a project-wide warning in an individual module with `-compile(nowarn_deprecated_catch).`

In OTP 29.0, the compiler warns by default on `catch Expr`.

### Opt-in warning for eager Boolean operators (29.0)

Compile with `warn_obsolete_bool_op` to flag uses of `and` and `or`.

### Warning for variables bound in subexpressions (29.0)

The compiler warns when a variable bound inside a subexpression is used later, such as when a variable bound in a function argument is referenced in a `case` branch. Move the binding to its own expression or suppress the warning with `nowarn_export_var_subexpr`.

### Warning for patterns that unify constructors (29.0)

The compiler warns on patterns such as `m({a, B} = {X, Y})`. Move the aliases into the fields as `m({a = X, B = Y})` or use `nowarn_match_alias_pats` to suppress the warning.

### Unsafe function diagnostics (29.0)

The `-unsafe` attribute marks functions as unsafe, and the compiler warns by default about calls to OTP functions classified as always unsafe. Enable `warn_possibly_unsafe_function` to also flag calls that are safe only under certain conditions, such as `list_to_atom/1`.

### Tuple-record usage diagnostics (29.0.6)

`record_info/2` now counts as use of a tuple record for unused-record warnings.

## Comprehension generators and results

### Strict binary and map generators (28)

Strict generators raise a match error when an element fails to match the generator pattern. Use `<:=` for binary generators and `<:-` for map and list generators.

```erlang
1> [X || <<1:1, X:7>> <:= <<129, 130>>].
[1,2]
```

### Zipping different generator types (28)

A chain of `&&` can zip any number of list, binary, and map generators in lockstep. Each generator must produce the same number of elements, and a comma can follow the group to add a filter or another generator.

```erlang
1> [{X, Y} || X <- [1, 2] && <<Y>> <= <<3, 4>>, X > 1].
[{2,4}]
```

### Multi-valued comprehensions (29.0)

A list comprehension can emit multiple values per iteration by separating its result expressions with commas before `||`.

```erlang
[I, -I || I <- [1, 2, 3]]. % [1,-1,2,-2,3,-3]
```

## Experimental comprehension assignments

### Experimental assignment in comprehensions (29.0)

The compiler rejects `Pattern = Expr` qualifiers by default, so enable `-feature(compr_assign, enable).` in a module or start the shell with `erl -enable-feature compr_assign`. With the feature enabled, the qualifier binds values for subsequent qualifiers and the result, raising a match error on mismatch.

```erlang
[N || X <- [1, 2, 3], N = X * X, N > 4]. % [9]
```

### Variable shadowing in comprehension assignments (29)

With `compr_assign` enabled, `Pattern = Expr` has the scoping of a strict singleton generator. The pattern can shadow an outer variable, and the expression can read its outer value.

```erlang
1> N = 10.
10
2> [N || Step <- [1, 2], N = N + Step].
[11,12]
```

## Experimental native records

### Experimental native records (29.0)

Declare a native record with `-record #name{...}.` and use the usual record syntax to construct, update, and access it. In another module, `#geom:point{}` can match a private record by name, and `-export_record([point]).` in `geom` allows other modules to construct it and match its fields.

```erlang
-module(geom).
-export([new/2]).
-export_record([point]).
-record #point{x = 0, y = 0}.

new(X, Y) -> #point{x = X, y = Y}.
```

### Private native record diagnostics (29)

The shell prints native record values with their defining module, as in `#geom:vec{x = 1.0, y = 2.0}`. Constructing a private native record from another module raises `{badrecord, {Module, Name}}` at runtime, and a pattern that names its fields fails to match.

### Minimum patch level for native records (29.0.1)

Use OTP 29.0.1 or later for deployments using experimental native records. Earlier OTP 29.0 builds could crash when compiling some native-record programs, and comparing two native records could give an incorrect result or crash the runtime.

### Full OTP upgrade for experimental native records (29.0.2)

Upgrade the full OTP installation to pick up the native-record fixes together. They cover Dialyzer analysis, formatting with `io_lib:bformat/2`, and anonymous native-record updates that contain tuple-record operations.

### Native records in exception handling (October notes)

OTP 29.1.2 includes native-record fixes for `try...catch` in both `compiler-10.0.7` and `erts-17.1.1`. Apply both components to pick up the fixes when patching applications individually.

### Duplicate fields in external native records (September notes)

In OTP 29.1, `binary_to_term/1` rejects external native records with duplicate fields.

## Nominal types and structural specifications

### Nominal types and structural specifications (28)

Dialyzer distinguishes separate `-nominal` declarations with identical representations. A nominal type can also satisfy a compatible non-opaque structural specification, such as `integer()` for a nominal type declared over `integer()`.

```erlang
-nominal meter() :: integer().
-nominal foot() :: integer().

-spec to_meter(integer()) -> meter().
to_meter(X) -> X.

-spec as_integer() -> integer().
as_integer() -> to_meter(24).

-spec as_feet() -> foot().
as_feet() -> to_meter(24). % Dialyzer reports incompatible return types.
```

## Guards, function application, and numeric expressions

### Integer range guard (29.0)

`is_integer(Term, Lower, Upper)` returns `true` when all three arguments are integers and `Term` is within the inclusive bounds. It returns `false` otherwise.

```erlang
is_digit(C) when is_integer(C, $0, $9) -> true;
is_digit(_) -> false.
```

### Chained function application (29.0)

Function application is left-associative, so `F(X)(Y)` calls the fun returned by `F(X)` with `Y`.

```erlang
(fun(X) -> fun(Y) -> X + Y end end)(2)(3).
```

### Exponents in based floating-point literals (28)

A literal of the form `Base#Whole.Fraction` can take a `#eExponent` suffix that scales it by a power of its base.

```erlang
1> 16#0.011#e5.
4352.0
```

### Rounding large integers to floats (September notes)

OTP 29.1 fixes rounding to the nearest float for large integers in `float/1` and mixed arithmetic. For example, `float(428654966685883400000)` now gives `4.286549666858834e20`.

## Abstract syntax and documentation

### Map-comprehension annotations in Syntax Tools (28.2)

Syntax Tools now annotates map comprehensions and map generators. Tools that traverse OTP 28 abstract syntax can identify those constructs explicitly alongside list and binary forms.

### Documentation in compiler abstract output (29.0)

The `.abstr` file emitted by the compiler's `to_abstr` option now retains source `-doc` attributes.
