# Shell, I/O, and Testing

## Reading input and using the shell

### On-demand standard input

*OTP 28.*

Erlang now reads `stdin` when an operation such as `io:get_line/2` requests input. Launches that used `-noinput` solely to prevent eager reads can omit it.

### Raw terminal input in noshell mode

*OTP 28.*

Call `shell:start_interactive({noshell, raw})` to read keystrokes before Enter. Raw mode disables terminal line editing and echo, and `cooked` is the default.

```erlang
main(_) ->
    shell:start_interactive({noshell, raw}),
    io:format("~p~n", [io:get_chars("", 1)]).
```

### Deferred resolution of shell function captures

*OTP 28.*

The shell can create a local `fun Name/Arity` before `Name/Arity` is defined. Calling the fun before the definition raises `undefined shell command`, and the same fun can be called once the function is defined.

```erlang
1> F = fun identity/1.
2> identity(X) -> X.
3> F(42).
42
```

### Exiting a remote shell by closing input

*OTP 28.1.*

Close the shell's input stream to exit the remote shell while keeping the remote node running.

### Terminal styling with `io_ansi`

*OTP 29.0.*

`io_ansi:format/2` returns a binary from a list of style atoms and format text, and `io_ansi:fwrite/2` writes directly to a terminal. Remote writes use the destination terminal's terminfo capabilities.

```erlang
io_ansi:fwrite([bold, red, "Value: ~p~n"], [42]).
```

## Editing Erlang in Emacs

### Tree-sitter support for Erlang in Emacs

*OTP 28.0.*

The separate `erlang-ts` package adds Tree-sitter support for Erlang editing in Emacs. With MELPA configured, install it with `M-x package-install RET erlang-ts RET`.

## Running Common Test and documentation examples

### Ordered map keys in Common Test output

*OTP 28.1.*

Common Test prints map keys in the order produced by `maps:iterator(Map, ordered)`.

### Common Test documentation examples

*OTP 29.0.*

`ct_doctest` runs shell-style examples from module docs and documentation files. It can check expected results and failures, compile modules used by examples, and use pluggable documentation parsers.

## Tracing and profiling

### Default trace output in a remote shell

*OTP 28.1.*

The default `dbg` tracer sends output to the remote shell's group leader.

### Stopping process tracing with `tprof`

*OTP 29.0.6.*

`tprof:disable_trace(new)` and `tprof:disable_trace(existing)` now stop the tracing started by `tprof:enable_trace/1` with the corresponding argument.

### Overlapping garbage collection traces

*Source batch: 2026-10-erlang-otp-release-notes.*

Independent trace sessions can now enable `garbage_collection` tracing for the same process on `erts-16.4.0.7` in OTP 28 and `erts-17.1.1` in OTP 29.
