# Language and Runtime

## Handling compiler warnings

### Bare catch warnings

*OTP 28.*

Enable `warn_deprecated_catch` in project compiler options or with `-compile(warn_deprecated_catch).` to flag `catch Expr`. Suppress a project-wide warning in an individual module with `-compile(nowarn_deprecated_catch).`

*OTP 29.0.*

The compiler now warns by default on `catch Expr`.

### Opt-in warning for eager Boolean operators

*OTP 29.0.*

Compile with `warn_obsolete_bool_op` to flag uses of `and` and `or`.

### Warning for variables bound in subexpressions

*OTP 29.0.*

The compiler warns when a variable bound inside a subexpression is used later, such as when a variable bound in a function argument is referenced in a `case` branch. Move the binding to its own expression or suppress the warning with `nowarn_export_var_subexpr`.

### Warning for patterns that unify constructors

*OTP 29.0.*

The compiler warns on patterns such as `m({a, B} = {X, Y})`. Move the aliases into the fields as `m({a = X, B = Y})` or use `nowarn_match_alias_pats` to suppress the warning.

### Unsafe function diagnostics

*OTP 29.0.*

The `-unsafe` attribute marks functions as unsafe, and the compiler warns by default about calls to OTP functions classified as always unsafe. Enable `warn_possibly_unsafe_function` to also flag calls that are safe only under certain conditions, such as `list_to_atom/1`.

### Tuple-record usage diagnostics

*OTP 29.0.6.*

`record_info/2` now counts as use of a tuple record for unused-record warnings.

## Working with types and experimental native records

### Nominal types and structural specifications

*OTP 28.*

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

### Experimental native record construction and visibility

*OTP 29.0.*

Declare a native record with `-record #name{...}.` and use the usual record syntax to construct, update, and access it. In another module, `#geom:point{}` can match a private record by name, and `-export_record([point]).` in `geom` allows other modules to construct it and match its fields.

```erlang
-module(geom).
-export([new/2]).
-export_record([point]).
-record #point{x = 0, y = 0}.

new(X, Y) -> #point{x = X, y = Y}.
```

*OTP 29.*

The shell prints native record values with their defining module, as in `#geom:vec{x = 1.0, y = 2.0}`. Constructing a private native record from another module raises `{badrecord, {Module, Name}}` at runtime, and a pattern that names its fields fails to match.

### Applying experimental native-record fixes

*OTP 29.0.1.*

Use OTP 29.0.1 or later for deployments using experimental native records. Earlier OTP 29.0 builds could crash when compiling some native-record programs, and comparing two native records could give an incorrect result or crash the runtime.

*OTP 29.0.2.*

Upgrade the full OTP installation to pick up the native-record fixes together. They cover Dialyzer analysis, formatting with `io_lib:bformat/2`, and anonymous native-record updates that contain tuple-record operations.

*Source batch: 2026-10-erlang-otp-release-notes.*

OTP 29.1.2 includes native-record fixes for `try...catch` in both `compiler-10.0.7` and `erts-17.1.1`. Apply both components to pick up the fixes when patching applications individually.

### Duplicate fields in external native records

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, `binary_to_term/1` rejects external native records with duplicate fields.

## Writing comprehensions

### Strict binary and map generators

*OTP 28.*

Strict generators raise a match error when an element fails to match the generator pattern. Use `<:=` for binary generators and `<:-` for map and list generators.

```erlang
1> [X || <<1:1, X:7>> <:= <<129, 130>>].
[1,2]
```

### Zipping different generator types

*OTP 28.*

A chain of `&&` can zip any number of list, binary, and map generators in lockstep. Each generator must produce the same number of elements, and a comma can follow the group to add a filter or another generator.

```erlang
1> [{X, Y} || X <- [1, 2] && <<Y>> <= <<3, 4>>, X > 1].
[{2,4}]
```

### Experimental assignments and variable scope

*OTP 29.0.*

The compiler rejects `Pattern = Expr` qualifiers by default, so enable `-feature(compr_assign, enable).` in a module or start the shell with `erl -enable-feature compr_assign`. With the feature enabled, the qualifier binds values for subsequent qualifiers and the result, raising a match error on mismatch.

```erlang
[N || X <- [1, 2, 3], N = X * X, N > 4]. % [9]
```

*OTP 29.*

With `compr_assign` enabled, `Pattern = Expr` has the scoping of a strict singleton generator. The pattern can shadow an outer variable, and the expression can read its outer value.

```erlang
1> N = 10.
10
2> [N || Step <- [1, 2], N = N + Step].
[11,12]
```

### Multi-valued comprehensions

*OTP 29.0.*

A list comprehension can emit multiple values per iteration by separating its result expressions with commas before `||`.

```erlang
[I, -I || I <- [1, 2, 3]]. % [1,-1,2,-2,3,-3]
```

### Map-comprehension annotations in Syntax Tools

*OTP 28.2.*

Syntax Tools now annotates map comprehensions and map generators. Tools that traverse OTP 28 abstract syntax can identify those constructs explicitly alongside list and binary forms.

## Using expressions and numeric operations

### Integer range guard

*OTP 29.0.*

`is_integer(Term, Lower, Upper)` returns `true` when all three arguments are integers and `Term` is within the inclusive bounds. It returns `false` otherwise.

```erlang
is_digit(C) when is_integer(C, $0, $9) -> true;
is_digit(_) -> false.
```

### Chained function application

*OTP 29.0.*

Function application is left-associative, so `F(X)(Y)` calls the fun returned by `F(X)` with `Y`.

```erlang
(fun(X) -> fun(Y) -> X + Y end end)(2)(3).
```

### Exponents in based floating-point literals

*OTP 28.*

A literal of the form `Base#Whole.Fraction` can take a `#eExponent` suffix that scales it by a power of its base.

```erlang
1> 16#0.011#e5.
4352.0
```

### Rounding large integers to floats

*Source batch: 2026-09-erlang-otp-release-notes.*

OTP 29.1 fixes rounding to the nearest float for large integers in `float/1` and mixed arithmetic. For example, `float(428654966685883400000)` now gives `4.286549666858834e20`.

## Sending priority messages and using aliases

### Priority mailbox ordering and signals

*OTP 28.0.*

Messages sent to a priority alias with `erlang:send/3` and `[priority]` go ahead of ordinary messages in the mailbox, in arrival order within the priority group. Sending to the alias with `!` queues an ordinary message, and the receiver can deactivate the alias with `erlang:unalias/1`.

```erlang
1> PrioAlias = erlang:alias([priority]),
1> spawn(fun() -> erlang:send(PrioAlias, urgent, [priority]) end),
1> receive urgent -> urgent end.
urgent
```

*OTP 28.*

Send an explicit priority exit signal with `erlang:exit(PrioAlias, Reason, [priority])`, where the receiver created `PrioAlias` with `erlang:alias([priority])`. Use `erlang:link(Pid, [priority])` for priority exit messages from a broken link and `erlang:monitor(process, Pid, [priority])` for priority `DOWN` messages.

### Distributed priority messages larger than 32 KiB

*OTP 29.0.6.*

Upgrade receiving nodes to `erts-17.0.6` or later before sending priority messages larger than 32 KiB to process aliases on those nodes.

### Process aliases for time-offset monitors

*OTP 29.0.6.*

A time-offset monitor can now reliably create a process alias, for example with `erlang:monitor(time_offset, clock_service, [{alias, explicit_unalias}])`.

## Initializing persistent terms

### Idempotent persistent-term insertion

*OTP 28.4.*

Use `persistent_term:put_new/2` to initialize a key. It returns quickly if the key already holds the same value and raises `badarg` if it holds a different value.

```erlang
init_config(Config) ->
    persistent_term:put_new({?MODULE, config}, Config).
```

## Working with collections

### Array serialization compatibility

*OTP 29.0.*

Arrays saved with `term_to_binary/1` on older releases are incompatible with the OTP 29 `array` API. Convert persisted arrays to a portable representation before upgrading and rebuild them under OTP 29.

### Array construction and traversal

*OTP 29.0.*

`array` adds `prepend/2`, `append/2`, `concat/1`, `concat/2`, `slice/3`, and `shift/2`, which drops leading elements when shifting left or adds space at the front when shifting right. Use `array:from/2` or `array:from/3` to build an array by calling a fun, `array:foldl(Low, High, Fun, Init, Array)` for a bounded fold, and functions such as `array:mapfoldl/3` and `array:sparse_mapfoldr/5` to combine mapping and folding.

### Array slice length validation

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, `array:slice/3` raises `badarg` for a negative length.

### Consistent map iteration

*OTP 29.0.*

For a given map, `maps:keys/1`, `maps:values/1`, `maps:to_list/1`, the default `maps:iterator/1`, and map generators now traverse entries in the same unspecified order.

### List shuffling

*OTP 29.0.*

Use `rand:shuffle/1` to randomly permute a list, or `rand:shuffle_s/2` to pass the random state explicitly.

### Ordered set and tree input validation

*OTP 29.0.*

`gb_sets:from_ordset/1` and `gb_trees:from_orddict/1` now validate their ordered input and raise `badarg` on invalid ordering. Use `gb_sets:from_list/1` or the new `gb_trees:from_list/1` for unsorted input.

### Functional directed graphs

*OTP 29.0.*

`graph` provides an immutable alternative to `digraph` and `digraph_utils`. Pass the graph returned by each update to the next operation.

```erlang
G0 = graph:new(),
G1 = graph:add_vertex(G0, a),
G2 = graph:add_vertex(G1, b),
G3 = graph:add_edge(G2, a, b).
```

## Compiling and transferring regular expressions

### PCRE2 pattern and split changes

*OTP 28.*

The `re` module now uses PCRE2, which rejects unknown escapes such as `\M` with `badarg` in `re:run/2`. Updated Unicode property tables can change `\p{...}` matches, and branch-reset groups can change the output of `re:split/3`.

```erlang
1> re:split("abcabc", ~S"(?|(abc)|(xyz))\1", [{return, list}]).
[[],"abc",[]]
```

### Compiled patterns across nodes and versions

*OTP 28.*

OTP 28 changes the format returned by `re:compile/2`. Compile the original pattern on the destination when moving regexes between nodes or OTP versions.

*OTP 28.1.*

Use `re`'s export and import support to transfer a compiled pattern between Erlang node instances.

## Inspecting code and documentation

### Current directory last in the code path

*OTP 29.0.*

The default code path now ends with `.`. A module found earlier on the path takes precedence over a same-named BEAM file in the working directory.

### New Xref analyses

*OTP 29.0.*

Use `xref:analyze(S, unsafe_function_calls)` to find calls to functions marked `-unsafe`. The `undocumented_function_calls` and `private_function_calls` analyses find calls into another application to functions with a missing `-doc` attribute or with `-doc false` or `-doc hidden`, respectively.

### Xref honors `ignore_xref`

*OTP 29.0.*

Xref now applies the `ignore_xref` attribute itself, including when invoked directly outside a build tool.

### Xref error for missing debug information

*OTP 29.0.2.*

Xref returns an error when it encounters a BEAM file with `-moduledoc false` and no debug information. Callers analyzing these files can handle the returned error.

### Documentation in compiler abstract output

*OTP 29.0.*

The `.abstr` file emitted by the compiler's `to_abstr` option now retains source `-doc` attributes.

### Filenames in `beam_lib` errors

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1 and 28.5.0.7, filenames in `beam_lib` error details are character lists. Update any error-handling patterns that expect filename atoms.

```erlang
1> {error, beam_lib, {missing_chunk, File, "nope"}} =
1>     beam_lib:chunks(code:which(lists), ["nope"]), is_list(File).
true
```

## Loading, selecting, and restoring Mnesia data

### Mnesia forced loads fall back to disk

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1 and 28.5.0.7, a forced load started with `mnesia:force_load_table/1` retries from disk if the source node goes down during the network load.

### Mnesia reverse selection after writes

*Source batch: 2026-09-erlang-otp-release-notes.*

In OTP 29.1, `mnesia:select_reverse/2,3` on an `ordered_set` reflects writes and deletions already made in the same transaction and preserves descending order.

### Mnesia restore operation spec

*Source batch: 2026-10-erlang-otp-release-notes.*

The `mnesia:restore/2` spec now lists `recreate_tables` as a restore operation. Dialyzer accepts calls using it and flags the previously listed `restore_tables`.
