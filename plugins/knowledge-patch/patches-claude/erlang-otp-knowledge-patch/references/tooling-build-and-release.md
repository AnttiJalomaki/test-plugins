# Tooling, build, release, and platform behavior

Attribution: **September notes** refers to `2026-09-erlang-otp-release-notes`.

Attribution: **October notes** refers to `2026-10-erlang-otp-release-notes`.

## Deprecations and planned removals

### Removals planned for OTP 30 (29.0)

Migrate away from the newly deprecated `odbc` application and `ftp` and `ct_ftp` modules. Old guard type tests such as `integer/1` and `atom/1` are also scheduled for removal, so switch to `is_integer/1` and `is_atom/1` in guards.

### Postponed removals (28.4)

The `slave` module is scheduled for removal in OTP 31. The planned partial removal of archive functionality moves to OTP 30.

## Application patch dependencies and backports

### Dependencies for application-only upgrades (28.2)

The PKICMP update depends on the OpenSSL-backed `crypto` version introduced in OTP 28.1. When applying individual application patches, check the declared runtime dependencies for `public_key` and use the `crypto` and `public_key` versions required by `ssl`.

### Coupled SSL and public-key upgrades (29.0.1)

When applying individual application patches, install `public_key-1.21.1` with `ssl-11.7.1` to satisfy the SSL patch's runtime dependency.

### HTTP and TLS backports to OTP 27 and 28 (September notes)

OTP 27.3.4.17 (`inets-9.3.2.7`, `ssl-11.2.12.12`) and OTP 28.5.0.6 (`inets-9.6.2.3`, `ssl-11.6.0.5`) backport the HTTP and TLS hardening documented under OTP 29.0.6. Application-only SSL upgrades require `public_key-1.17.1.3` on OTP 27 or `crypto-5.8` and `public_key-1.20.3.1` on OTP 28.

### Application-only upgrade requirements on OTP 28 (October notes)

When patching applications individually, `public_key-1.20.3.6` requires `crypto-5.8` from OTP 28.3, and `ssh-5.5.2.7` requires `crypto-5.7` from OTP 28.1.

## Building, installing, and packaging

### Building Erlang/OTP with mise (Downloads)

Mise supports compiling Erlang/OTP from source and helps handle differences across OTP versions and operating systems. [Erlang source installation](https://www.erlang.org/downloads#source)

### MacPorts and FreeBSD package names (Downloads)

Install the pre-built Erlang package with `port install erlang` on macOS with MacPorts or `pkg install erlang` on FreeBSD. [Erlang binary packages](https://www.erlang.org/downloads#prebuilt)

### Separate runtime, documentation, and test releases (28.4)

`make release` now puts only runtime application code in the release directory. Run `make release_docs` and `make release_tests` to build the documentation and tests in separate directories.

### Selecting alternatives to embedded third-party code (28.5)

Use `--enable-use-embedded-3pp-alternatives` to require alternatives for the runtime components listed below, or `--disable-use-embedded-3pp-alternatives` to use all embedded copies. By default, OTP uses the embedded copies and prefers the operating system's `zlib` when available.

```sh
./configure --enable-use-embedded-3pp-alternatives
```

- `zstd` requires a static library and headers at version 1.5.6 or later.
- `zlib` requires a library and headers at version 1.2.5 or later.
- The STL alternative to `ryu` requires a C++17 compiler.
- The alternative to embedded OpenSSL code uses OTP's own MD5 implementation.
- The `tcl` alternative requires `strerrorname_np()`, introduced in glibc 2.32.

### Querying embedded third-party components (28.5)

Call `erlang:system_info(embedded_3pps)` to get a map describing the runtime's use of embedded third-party components.

```erlang
erlang:system_info(embedded_3pps).
```

### Encrypted crash dumps (29.0)

Build OTP with `./configure --enable-encrypted-crash-dumps` to add support for generating encrypted runtime crash dumps.

### Windows build availability (29.0)

OTP 29 drops the 32-bit Windows build.

### Native code loading from a Windows source tree (28.1)

On Windows, an Erlang runtime started from its source tree can load NIFs and linked-in drivers.

### Cross-compiling wx (September notes)

With `wx-2.7` in OTP 29.1, the configure checks that blocked cross-compilation are gone. Cross-builds may require manual configuration.

## Release security metadata

### OpenVEX statements and source SBOMs (28.3)

Erlang/OTP publishes OpenVEX statements for supported release series, which at the time of this release were OTP 26, 27, and 28. The files cover OTP advisories and include `not_affected` assessments for dependency CVEs.

Source SBOMs now use SPDX 2.3 and link to the corresponding OpenVEX file through a security external reference. [OpenVEX directory](https://erlang.org/download/vex/) · [OTP 28 OpenVEX file](https://erlang.org/download/vex/otp-28.openvex.json)

## Code loading and version operations

### Current directory last in the code path (29.0)

The default code path now ends with `.`. A module found earlier on the path takes precedence over a same-named BEAM file in the working directory.

### Filenames in `beam_lib` errors (September notes)

In OTP 29.1 and 28.5.0.7, filenames in `beam_lib` error details are character lists. Update any error-handling patterns that expect filename atoms.

```erlang
1> {error, beam_lib, {missing_chunk, File, "nope"}} =
1>     beam_lib:chunks(code:which(lists), ["nope"]), is_list(File).
true
```

### OTP version comparisons (September notes)

OTP 29.1 adds the `versions` module to `runtime_tools` for operations such as comparing versions that follow the OTP version scheme. [Module reference](https://erlang.org/doc/man/versions) · [OTP version scheme](https://erlang.org/doc/system/versions.html#version-scheme)

## Shell input, local functions, and terminal styling

### On-demand standard input (28)

Erlang now reads `stdin` when an operation such as `io:get_line/2` requests input. Launches that used `-noinput` solely to prevent eager reads can omit it.

### Raw terminal input in noshell mode (28)

Call `shell:start_interactive({noshell, raw})` to read keystrokes before Enter. Raw mode disables terminal line editing and echo, and `cooked` is the default.

```erlang
main(_) ->
    shell:start_interactive({noshell, raw}),
    io:format("~p~n", [io:get_chars("", 1)]).
```

### Deferred resolution of shell function captures (28)

The shell can create a local `fun Name/Arity` before `Name/Arity` is defined. Calling the fun before the definition raises `undefined shell command`, and the same fun can be called once the function is defined.

```erlang
1> F = fun identity/1.
2> identity(X) -> X.
3> F(42).
42
```

### Exiting a remote shell by closing input (28.1)

Close the shell's input stream to exit the remote shell while keeping the remote node running.

### Terminal styling with `io_ansi` (29.0)

`io_ansi:format/2` returns a binary from a list of style atoms and format text, and `io_ansi:fwrite/2` writes directly to a terminal. Remote writes use the destination terminal's terminfo capabilities.

```erlang
io_ansi:fwrite([bold, red, "Value: ~p~n"], [42]).
```

## Tracing and profiling

### Default trace output in a remote shell (28.1)

The default `dbg` tracer sends output to the remote shell's group leader.

### Stopping process tracing with `tprof` (29.0.6)

`tprof:disable_trace(new)` and `tprof:disable_trace(existing)` now stop the tracing started by `tprof:enable_trace/1` with the corresponding argument.

### Overlapping garbage collection traces (October notes)

Independent trace sessions can now enable `garbage_collection` tracing for the same process on `erts-16.4.0.7` in OTP 28 and `erts-17.1.1` in OTP 29.

## Xref analyses and errors

### New Xref analyses (29.0)

Use `xref:analyze(S, unsafe_function_calls)` to find calls to functions marked `-unsafe`. The `undocumented_function_calls` and `private_function_calls` analyses find calls into another application to functions with a missing `-doc` attribute or with `-doc false` or `-doc hidden`, respectively.

### Xref honors `ignore_xref` (29.0)

Xref now applies the `ignore_xref` attribute itself, including when invoked directly outside a build tool.

### Xref error for missing debug information (29.0.2)

Xref returns an error when it encounters a BEAM file with `-moduledoc false` and no debug information. Callers analyzing these files can handle the returned error.

## Common Test and editor support

### Common Test documentation examples (29.0)

`ct_doctest` runs shell-style examples from module docs and documentation files. It can check expected results and failures, compile modules used by examples, and use pluggable documentation parsers.

### Ordered map keys in Common Test output (28.1)

Common Test prints map keys in the order produced by `maps:iterator(Map, ordered)`.

### Tree-sitter support for Erlang in Emacs (28.0)

The separate `erlang-ts` package adds Tree-sitter support for Erlang editing in Emacs. With MELPA configured, install it with `M-x package-install RET erlang-ts RET`.

## Node discovery and epmd patches

### Potential `epmd` upgrade incompatibility (29.0.4)

The release flags the `epmd` denial-of-service mitigation in ERTS 17.0.4 as potentially incompatible. ERTS 17.0.4 can be applied independently to a full OTP 29 installation.

### `epmd` localhost binding restored (29.0.5)

`erts-17.0.5` restores `epmd`'s ability to bind to localhost after a regression in 29.0.4. You can apply this ERTS patch independently on a full OTP 29 installation.
