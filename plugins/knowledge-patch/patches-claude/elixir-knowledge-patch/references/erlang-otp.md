# Erlang/OTP Runtime and Libraries

## Code paths and application archives

### Application archive deprecation

Attribution: `otp-27`.

Application archives on the code path, archive handling in `erl_prim_loader`, `code:lib_dir/2`, and the `-code_path_choice` flag are deprecated. OTP 27 defaults to `strict`, so use `erl -code_path_choice relaxed` if you still depend on loading application archives from the code path.

### Reading files from escript archives

Attribution: `otp-27`.

A single archive can still bundle an escript and its files. Use `escript:extract/2` to access the bundled archive for reading assets.

### Current directory moves to the end of the code path

Attribution: `otp-29`.

The code server now searches `.` last by default, so a BEAM file in the working directory loses precedence over a same-named module on the OTP or application code path.

## Strings and numeric literals

### Triple-quoted string indentation

Attribution: `otp-27`.

The whitespace before the closing `"""` is stripped from each content line, preserving relative indentation. Quotes and backslashes in the body are literal by default.

```erlang
Text = """
       "first"
         second
       """.
```

### Default sigil escaping

Attribution: `otp-27`.

A bare `~` creates a UTF-8 binary and preserves the escape behavior of the original string literal. For example, `~"a\nb"` contains a newline, while a triple-quoted literal prefixed with `~` keeps `\n` as written. Use `~b` to interpret escapes in a triple-quoted binary or `~s` to do so in a triple-quoted character list.

### Based floating-point literals

Attribution: `otp-28`.

Write `Base#Digits.Fraction` for a float in a given base. An optional `#e` exponent scales the value by a power of that base.

```erlang
2#0.011.      % 0.375
16#0.011#e5.  % 4352.0
```

## Records, comprehensions, and guards

### Experimental native records

Attribution: `otp-29`.

Declare a native record with `-record #name{...}.` and use the usual record syntax to construct, update, match, and access its fields. Records are private by default, although another module can match the record's identity with `#geom:vec{}`. Export the name to let callers construct `#geom:vec{x = 1.0}` and match its fields.

```erlang
-module(geom).
-export([make_vec/2]).
-export_record([vec]).
-record #vec{x = 0.0, y = 0.0}.

make_vec(X, Y) -> #vec{x = X, y = Y}.
```

### Strict comprehension generators

Attribution: `otp-28`.

Use `<:-` for list and map generators or `<:=` for binary generators when every item should match the pattern. A mismatched item raises a match error.

```erlang
[X || {ok, X} <:- [{ok, 1}, {ok, 2}]].
```

### Zip generators over mixed collections

Attribution: `otp-28`.

Join generators with `&&` to advance them in lockstep. A zip can combine any number of list, binary, and map generators, and raises if they finish on different steps.

```erlang
[{Tag, Byte} || Tag <- [a, b] && <<Byte:8>> <= <<1, 2>>].
% [{a,1},{b,2}]
```

### Experimental assignment in comprehensions

Attribution: `otp-29`.

Enable `-feature(compr_assign, enable).` in a module or start the shell with `erl -enable-feature compr_assign`. A qualifier `Pattern = Expr` then acts as a strict single-element generator, and a mismatch raises.

```erlang
[Y || X <- [1, 2, 3], Y = X * X, Y > 2].
% [4,9]
```

### Multi-valued comprehensions

Attribution: `otp-29`.

Separate output expressions with commas before `||` to emit several values per iteration. For example, `[I, -I || I <- [1, 2]]` produces `[1,-1,2,-2]`.

### Inclusive integer range guard

Attribution: `otp-29`.

Use the guard BIF `is_integer(Value, Low, High)` to test the value's type and inclusive bounds together. For example, `is_integer(C, $0, $9)` accepts integer digit code points and excludes floats.

## Collections and ETS

### Comparing set contents

Attribution: `otp-27`.

Use `is_equal/2` in `sets`, `gb_sets`, and `ordsets` to compare membership. Sets with the same elements can have different underlying representations.

### Ordered collection input validation

Attribution: `otp-29`.

`gb_sets:from_ordset/1` and `gb_trees:from_orddict/1` now reject unordered input. Use `gb_sets:from_list/1` or the new `gb_trees:from_list/1` if the input may be unsorted.

### ETS traversal with lookup

Attribution: `otp-27`.

`ets:first_lookup(Tab)` and `ets:next_lookup(Tab, Key)` return the key and its matching objects together as `{Key, Objects}` when there is an entry. Use `ets:last_lookup/1` and `ets:prev_lookup/2` to traverse in reverse.

### ETS updates with a default object

Attribution: `otp-27`.

`ets:update_element/4` accepts a default tuple for a missing key. For example, `ets:update_element(Tab, job, {2, ready}, {job, ready})` can set element 2 on an existing row or insert `{job, ready}` when the key is absent.

### Array construction and traversal

Attribution: `otp-29`.

Use `array:from/2` or `from/3` to build an array by repeatedly calling a function, and forms such as `array:foldl(Low, High, Fun, Init, Array)` to traverse an index range. The module also provides combined map-and-fold operations such as `mapfoldl/3` and `sparse_mapfoldr/5`.

### Consistent map iteration order

Attribution: `otp-29`.

Default traversal methods now agree on the order for the same map, including `maps:keys(M)`, `maps:to_list(M)`, the default iterator, and map generators. The order itself remains unspecified.

### List shuffling

Attribution: `otp-29`.

Use `rand:shuffle(List)` to randomly reorder a list.

### Functional directed graphs

Attribution: `otp-29`.

The `graph` module provides a functional counterpart to `digraph` and `digraph_utils`. Rebind or pass along the graph returned by each update.

```erlang
G0 = graph:new().
G1 = graph:add_vertex(G0, a).
G2 = graph:add_vertex(G1, b).
G3 = graph:add_edge(G2, a, b).
```

## JSON decoding and encoding

### JSON object decoder callbacks

Attribution: `otp-27`.

By default, decoded object keys are binaries. With `json:decode/3`, an `object_push` callback takes the key, value, and accumulator, and the decoder returns `{Value, Acc, Rest}`. Use `binary_to_existing_atom/1` when the expected keys already exist as atoms.

```erlang
Push = fun(K, V, Acc) -> [{binary_to_existing_atom(K), V} | Acc] end.
{#{id := 7}, _, <<>>} =
    json:decode(<<"{\"id\":7}">>, [], #{object_push => Push}).
```

### Recursive JSON encoders

Attribution: `otp-27`.

Pass a two-argument encoder to `json:encode/2` to handle custom terms at any nesting depth. Pass the supplied encoder through to `json:encode_map/2` for objects and `json:encode_value/2` for the default handling of other terms.

```erlang
Encode = fun({point, X, Y}, Recur) ->
                 json:encode_map(#{x => X, y => Y}, Recur);
            (Term, Recur) ->
                 json:encode_value(Term, Recur)
         end.
iolist_to_binary(json:encode([{point, 4, 5}], Encode)).
```

## Processes, tracing, profiling, and coverage

### Inspecting process labels

Attribution: `otp-27`.

`proc_lib:set_label/1` assigns an arbitrary term to the calling process. Retrieve it with `proc_lib:get_label(Pid)` or inspect it through shell `i/0`, Observer, or the process dictionary section of a crash dump.

### Priority messages and signals

Attribution: `otp-28`.

Create a priority alias in the receiving process and pass `[priority]` when sending to it. Priority messages go ahead of ordinary messages in the mailbox and retain their arrival order within the priority group.

```erlang
Alias = alias([priority]).
erlang:send(Alias, urgent, [priority]).
```

Use the same option with `exit(Alias, Reason, [priority])` for exit signals, or with `erlang:link/2` and `erlang:monitor/3` for link and monitor notifications. Call `unalias(Alias)` in the receiver to deactivate that alias.

### Independent trace sessions

Attribution: `otp-27`.

Each session in the Kernel `trace` module has its own tracer and process and function configuration. Legacy `erlang:trace/3` callers share the global session, and a session created by `trace:session_create/3` is released when its last reference is dropped or it is explicitly destroyed.

```erlang
Tracer = spawn(fun Loop() -> receive Msg -> io:format("~p~n", [Msg]), Loop() end end).
Session = trace:session_create(example, Tracer, []).
trace:process(Session, self(), true, [call]).
l(array).
trace:function(Session, {array, '_', '_'}, [], [local]).
array:new(10).
trace:session_destroy(Session).
```

### Profiling call time and allocation with tprof

Attribution: `otp-27`.

Switch the `type` in `tprof:profile(Module, Function, Args, Options)` among `call_count`, `call_time`, and `call_memory` to measure counts, time, or allocated words. Call counts include all processes, while the default call-time measurement follows the profiled process and processes it spawns.

```erlang
tprof:profile(lists, seq, [1, 1000], #{type => call_memory}).
```

### Coverage during runtime startup

Attribution: `otp-27`.

On a JIT-enabled runtime, start Erlang with `erl +JPcover function_counters` to count function calls from startup. In the shell, `code:get_coverage(function, init)` returns `{{Name, Arity}, Count}` pairs for the `init` module.

## Shell and terminal I/O

### On-demand standard input

Attribution: `otp-28`.

With `-noshell`, standard input is read on request, such as a call to `io:get_line/2`. Keep `-noshell` and drop `-noinput` if the latter was only there to prevent the runtime from reading ahead.

### Raw terminal input in noshell mode

Attribution: `otp-28`.

`noshell` defaults to cooked mode. An escript can opt into raw input to read individual keystrokes as they arrive, with terminal line editing and echo disabled.

```erlang
main(_) ->
    shell:start_interactive({noshell, raw}),
    io:format("~p~n", [io:get_chars("", 1)]).
```

### Late-bound shell function captures

Attribution: `otp-28`.

A shell capture using `fun Name/Arity` can refer to a shell-local function before it is defined. The call resolves the function when invoked.

```erlang
Id = fun id/1.
id(X) -> X.
Id(42).
```

### ANSI terminal formatting

Attribution: `otp-29`.

Pass style atoms and format text together to `io_ansi:format/2` to get an ANSI-formatted binary. Use `io_ansi:fwrite([bold, red, "Failed: ~p~n"], [99])` to write the styled text directly.

## Compiler warnings and static analysis

### Opt-in warnings for old-style catch

Attribution: `otp-28`.

Enable `warn_deprecated_catch` to flag `catch Expr` in OTP 28. To suppress a project-wide warning in a module during migration, add `-compile(nowarn_deprecated_catch).` to that module.

### Old-style catch warnings become default

Attribution: `otp-29`.

The compiler now warns by default on `catch Expr`. Migrate those expressions to `try … catch … end`.

### Warnings for unsafe calls

Attribution: `otp-29`.

The compiler warns by default about always-unsafe calls such as `public_key:decrypt_public/2`. Compile with `erlc +warn_possibly_unsafe_function my_module.erl` to also flag potentially unsafe calls such as `list_to_atom/1`.

### Xref checks for unsafe and non-public calls

Attribution: `otp-29`.

Run `xref:analyze(S, unsafe_function_calls)` to find calls to functions marked `-unsafe`. For calls across applications, use `undocumented_function_calls` to find targets without a `-doc` attribute and `private_function_calls` for targets whose `-doc` is `false` or `hidden`.

### Opt-in warnings for boolean operators

Attribution: `otp-29`.

Compile with `+warn_obsolete_bool_op` to flag uses of `and` and `or`.

### Warnings for variables bound in subexpressions

Attribution: `otp-29`.

The compiler now warns when a variable bound inside a subexpression is used later. If `open(File, Opts = [write])` binds `Opts` for later use, move `Opts = [write]` before the call.

### Warnings for unifying constructors

Attribution: `otp-29`.

The compiler now warns when a match unifies two constructors. Rewrite a pattern like `{a, B} = {Y, Z}` as `{a = Y, B = Z}`.

### Dialyzer nominal type compatibility

Attribution: `otp-28`.

Use `-nominal` to make Dialyzer distinguish named types with the same representation. In this example it flags a `meter()` returned where `foot()` is specified, while a return spec of `integer()` accepts that `meter()` value.

```erlang
-nominal meter() :: integer().
-nominal foot() :: integer().

-spec meters(integer()) -> meter().
meters(N) -> N.

-spec distance() -> foot().
distance() -> meters(24).
```

## Regex engine compatibility

### PCRE2 migration for re

Attribution: `otp-28`.

The `re` module now uses PCRE2, which rejects previously accepted escapes such as `\M`. Compile regex source on each node that needs it, since the compiled value from `re:compile/2` cannot be reused across nodes or OTP versions.

Branch-reset captures can also change the result of a split.

```erlang
re:split("abcabc", ~S"(?|(abc)|(xyz))\1", [{return, list}]).
% [[], "abc", []]
```

## TLS, SSH, and archive extraction

### TLS client OCSP stapling

Attribution: `otp-27`.

Set `{stapling, staple}` in the options to `ssl:connect/3` to enable client-side verification of a stapled OCSP response.

```erlang
ssl:start().
Connect = fun(Host) ->
    ssl:connect(Host, 443, [{cacerts, public_key:cacerts_get()}, {stapling, staple}])
end.
```

### Hybrid key exchange by default

Attribution: `otp-29`.

OTP's SSL and SSH applications now prefer hybrid ML-KEM-768 with X25519, with automatic fallback when the peer lacks support.

### SSH daemon services become opt-in

Attribution: `otp-29`.

The SSH daemon disables shell, exec, and SFTP services by default. Include the options for the services the daemon needs.

```erlang
ssh:daemon(Port, [{shell, {shell, start, []}},
                  {exec, erlang_eval},
                  {subsystems, [ssh_sftpd:subsystem_spec([])]}
                  | Options]).
```

### Bounded, streaming tar extraction

Attribution: `otp-29`.

Extraction to disk now streams entries in 64 KB chunks by default. Pass options such as `erl_tar:extract("backup.tar", [{chunks, 65536}, {max_size, 10485760}])` to control chunk size and cap total extracted data. Relative symlinks such as `dir/link -> ../file` can now pass validation when they stay within the extraction directory.
