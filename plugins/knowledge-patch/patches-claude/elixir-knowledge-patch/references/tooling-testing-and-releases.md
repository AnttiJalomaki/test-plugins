# Tooling, Testing, and Releases

## Runtime compatibility and launchers

### Erlang/OTP compatibility

Attribution: `1.17.0`.

Elixir 1.17 adds support for OTP 27 and drops support for OTP 24. The release recommends OTP 26 or later, especially on Windows, and schedules removal of WERL support for Elixir 1.18.

### Erlang/OTP 25 support

Attribution: `1.18.0`.

Elixir 1.18 is the last minor series to support OTP 25. The release recommends OTP 26 or later for Windows terminals.

### OTP 28.1 support and regex struct defaults

Attribution: `1.19`.

Elixir 1.19 officially supports Erlang/OTP 28.1 and later. On OTP 28, a regex literal cannot be a `defstruct` field default. Assign it when constructing the struct instead.

```elixir
defmodule Matcher do
  defstruct [:regex]
  def new, do: %Matcher{regex: ~r/foo/}
end
```

### Erlang/OTP compatibility

Attribution: `1.20.0`.

Elixir 1.20 requires Erlang/OTP 27 or later and supports OTP 29.

### PowerShell launchers

Attribution: `1.18`.

On Windows, Elixir ships PowerShell versions of both `elixir` and `elixirc`.

## Compilation, loading, and diagnostics

### Compilation locks and listeners

Attribution: `1.18`.

Separate Elixir processes can share a Mix build directory because only one process can compile the project at a time. A process can listen for compilation results from another process, so an IEx session with auto-reloading enabled can reload modules after `mix compile` in a separate shell.

### Compilation listener configuration

Attribution: `1.18.0`.

Add `:listeners` to the project configuration in `mix.exs` to subscribe to compilation events from this process and other OS processes. An IEx session can pick up externally recompiled modules on demand with `recompile()`.

### Deterministic builds

Attribution: `1.18.0`.

Run `ERL_COMPILER_OPTIONS=deterministic mix compile` to request deterministic builds for Elixir and Erlang together. This strips source and other compile-time information that tooling may rely on.

### Compile-time workers and lazy module loading

Attribution: `1.19`.

Modules now load on demand during compilation. If a process spawned during compilation calls another module in the same project, call `Code.ensure_compiled!(OtherModule)` before spawning the process, or use `Kernel.ParallelCompiler.pmap/2` to run a parallel map that the compiler can track.

### Autoloading modules called by `@on_load`

Attribution: `1.19`.

An `@on_load` callback can fail if it calls a module in the same project that has yet to load. Set `@compile {:autoload, true}` in the module the callback calls to load that module eagerly during compilation.

### Module definition evaluation

Attribution: `1.20`.

The `:module_definition` compiler option controls how `defmodule` bodies execute during compilation and defaults to `:compiled`. To interpret those bodies, include this entry in `project/0` in `mix.exs`.

```elixir
elixirc_options: [module_definition: :interpreted]
```

### Limits of interpreting module bodies

Attribution: `1.20.0`.

In `:interpreted` mode, anonymous functions evaluated in a `defmodule` body can take at most 20 arguments, while functions declared with `def` still support up to 255. Compile-time stack traces may be less precise in this mode.

### Parallel compiler diagnostics

Attribution: `1.19.0`.

Pass `return_diagnostics: true` to `Kernel.ParallelCompiler.compile/2`, `compile_to_path/3`, and `require/2` to opt in to the diagnostics return format.

### Strict compilation paths

Attribution: `1.20.0`.

Set `:elixirc_paths` in `mix.exs` to a list of strings, such as `["lib", "support"]`. Mix now rejects other values.

### Parallel compiler callback migration

Attribution: `1.20.0`.

Migrate calls to the hard-deprecated `Kernel.ParallelCompiler.async/1` to `Kernel.ParallelCompiler.pmap/2` so the compiler can track the parallel work.

### Undefined-function warning exclusions

Attribution: `1.20.0`.

Move the hard-deprecated `xref: [exclude: ...]` setting in `mix.exs` to `elixirc_options: [no_warn_undefined: ...]`.

### Protocol consolidation

Attribution: `1.19.0`.

Protocol consolidation now runs as part of `compile.elixir`, and `mix compile.protocols` has no effect. Use `mix compile --no-consolidate-protocols` to disable it.

## Dependency fetching and builds

### Shallow Git dependencies

Attribution: `1.17.0-changelog`.

Set `depth: 1` on a Git dependency in `mix.exs`, as in `{:my_dep, git: git_url, depth: 1}`, to request a shallow clone.

### Optional Mix dependencies

Attribution: `1.17.0-changelog`.

Mix warns when `:optional` and `:in_umbrella` are combined. `mix deps.get` skips optional dependency requirements whose parent dependency was skipped.

### Dependency fetch locking

Attribution: `1.18.0`.

Mix serializes concurrent `mix deps.get` runs for the same project so that only one OS process fetches dependencies at a time.

### Parallel dependency builds

Attribution: `1.19`.

Set `MIX_OS_DEPS_COMPILE_PARTITION_COUNT` to an integer greater than one to let `mix deps.compile` build multiple dependencies concurrently in separate OS processes.

```sh
MIX_OS_DEPS_COMPILE_PARTITION_COUNT=4 mix deps.compile
```

### Mix dependency partition validation

Attribution: `2026-10-elixir-lang-elixir-release-notes`.

On multi-user systems, Elixir 1.20.5 validates `deps.partition` configuration with a checksum (CVE-2026-97209).

## Mix command configuration and graphs

### Targeting an umbrella app with mix cmd

Attribution: `1.18.0`.

Move app selection to `mix do`. For example, replace `mix cmd --app my_app pwd` with `mix do --app my_app cmd pwd`.

### Warnings-as-errors flags

Attribution: `1.18.0`.

Move `warnings_as_errors: true` out of `:elixirc_options` and `:test_elixirc_options` and pass `--warnings-as-errors` to `mix compile` and `mix test`. To keep the setting in the project, use task aliases such as `aliases: [compile: "compile --warnings-as-errors", test: "test --warnings-as-errors"]`.

### Compiler task discovery

Attribution: `1.18.0`.

Use `Mix.Task.Compiler.compilers/0` to list the compiler tasks. `Mix.Tasks.Compile.compilers/0` is deprecated.

### JSON dependency graphs

Attribution: `1.19.0`.

Run `mix xref graph --format json` to get a machine-readable dependency graph.

### Shell expansion in mix cmd

Attribution: `1.19.0`.

`mix cmd` passes arguments directly by default, so shell constructs such as globs and pipes need `--shell` before the command. For example, `mix cmd --shell echo '*.ex'` expands the glob.

### Mix task separators

Attribution: `1.19.0`.

Separate tasks with `+` in `mix do`, as in `mix do compile + test`. Comma separators are deprecated.

### Mix CLI configuration

Attribution: `1.19.0`.

Move `:default_task`, `:preferred_cli_env`, and `:preferred_cli_target` out of `project/0` and define `:default_task`, `:preferred_envs`, and `:preferred_targets` in `cli/0`. For example, `def cli, do: [preferred_envs: [quality: :test]]` runs the `quality` task in the test environment by default.

### Graph output paths

Attribution: `1.20.0`.

Use `--output` with `mix app.tree` or `mix deps.tree` to choose the graph output path.

## Formatter migrations

### Formatter migrations

Attribution: `1.18`.

`mix format --migrate` rewrites the AST, so review the result where macros also rewrite the AST. In 1.18 it changes `<<x::binary()>>` to `<<x::binary>>` and `<<x::custom_type>>` to `<<x::custom_type()>>`, converts charlists such as `'abc'` to `~c"abc"`, and rewrites `unless condition do` as `if !condition do`.

### Formatter migration for pipes

Attribution: `1.19.0`.

Set `migrate_call_parens_on_pipe: true` in the formatter options to rewrite calls such as `value |> transform` as `value |> transform()`.

### Formatting without compilation

Attribution: `1.20.0`.

Run `mix format --no-compile` to skip compilation when formatting.

## ExUnit setup, concurrency, and assertions

### ExUnit supervised process callers

Attribution: `1.17.0-changelog`.

`ExUnit.Callbacks.start_supervised/2` propagates the test process as a caller. Ownership checks that follow the caller chain can find the test process.

### Custom ExUnit test registration

Attribution: `1.17.0-changelog`.

Use `ExUnit.Case.register_test/6` in custom test macros. The `register_test/4` form is deprecated.

### Parameterized ExUnit modules

Attribution: `1.18`.

ExUnit runs the entire module once per map in `parameterize:` and makes the map's keys available in the setup and test context. With `async: true`, runs for different parameter maps can execute concurrently.

```elixir
defmodule RegistryPartitionsTest do
  use ExUnit.Case, async: true, parameterize: [%{partitions: 1}, %{partitions: 8}]

  test "starts a registry", %{partitions: count} do
    opts = [keys: :unique, name: :"registry_partitions_test_#{count}", partitions: count]
    assert is_pid(start_supervised!({Registry, opts}))
  end
end
```

### ExUnit concurrency groups

Attribution: `1.18`.

Use `use ExUnit.Case, async: true, group: :redis` in test modules that share Redis state. ExUnit runs modules in the same group serially, and modules in different groups can run concurrently.

### ExUnit test process context

Attribution: `1.18.0`.

Setup callbacks and tests can read `:test_pid` from their ExUnit context to identify the test process.

### Guarded ExUnit assertions

Attribution: `1.18.0`.

ExUnit raises when the pattern in an `assert` match with `=` has a guard. Use a guarded `match?/2` for a check such as `assert match?(n when n > 0, value)`.

### Accessing the ExUnit group

Attribution: `1.19.0`.

Read `:test_group` from the test or setup context to get the concurrency group configured on the case.

## Test selection, repetition, doctests, and log capture

### Breakpoints before tests

Attribution: `1.17.0-changelog`.

`mix test --breakpoints` sets a breakpoint before each test selected to run.

### Repeating tests until failure

Attribution: `1.17.0-changelog`.

The `--repeat-until-failure` option for `mix test` reruns the tests and stops early on the first failure.

### Slowest test modules

Attribution: `1.17.0-changelog`.

The `--slowest-modules` option for `mix test` reports the slowest modules based on their combined test times.

### Doctest exception messages

Attribution: `1.19.0`.

Use an ellipsis in the expected exception message to match the rest of the message after a stable prefix.

### Doctest inspection options

Attribution: `1.19.0`.

Pass options such as `doctest MyModule, inspect_opts: [limit: :infinity]` to control how doctests inspect values.

### Filtering tests by name

Attribution: `1.19.0`.

Use `mix test --name-pattern checkout` to select tests by a pattern in their names.

### Custom formatters for captured logs

Attribution: `1.20.0`.

Pass `:formatter` in the options to `ExUnit.CaptureLog.capture_log/2` to customize the text returned by the capture.

### ExUnit dry runs

Attribution: `1.20.0`.

Run `mix test --dry-run` to see which tests would run without executing their bodies.

## IEx, documentation, and source lookup

### Pry breakpoints in quoted code

Attribution: `1.17.0-changelog`.

Use `IEx.Pry.annotate_quoted/3` to add pry breakpoints to a quoted expression.

### IEx prompt configuration

Attribution: `1.19.0`.

IEx supports multiline prompts. Remove the obsolete `:continuation_prompt` and `:alive_continuation_prompt` settings.

### IEx completion groups

Attribution: `1.19.0`.

Add `@doc group: "Queries"` to place a function in a named group in IEx completion.

### Documentation from Mix

Attribution: `1.19.0`.

Use `mix help Enum` or `mix help Enum.map/2` for module and function documentation. The command also accepts Erlang module names such as `:lists` and application queries such as `mix help app:elixir`.

### Source locations from IEx and Mix

Attribution: `1.20.0`.

IEx adds `source/1` to look up code locations. From the command line, `mix source Enum.map/2` can print or open the source location of a function.

### Type and callback documentation from Mix

Attribution: `1.20.0`.

`mix help` now displays documentation for types and callbacks as well as modules and functions.

### Remote IEx shell EOF

Attribution: `2026-10-elixir-lang-elixir-release-notes`.

In Elixir 1.20.5, the remote node stays running when a shell opened with `iex --remsh` receives EOF.

## Profiling and logging

### Mix profiler migration

Attribution: `1.17.0`.

On OTP 27, use `mix profile.tprof` to run `tprof` from Mix. Elixir 1.17 soft-deprecates `mix profile.cprof` and `mix profile.eprof`.

### Compilation timing from `elixirc`

Attribution: `1.20.3`.

`elixirc` now parses `--profile time` correctly. Use it to profile compilation when invoking the compiler directly.

```sh
elixirc --profile time example.ex
```

### Logger reports

Attribution: `1.17.0`.

Logger formats `gen_statem` reports and includes OTP 27 process labels in log events.

### Logger handler configuration

Attribution: `1.19.0`.

The `:backends` configuration is deprecated. Set `config :logger, default_handler: false` to disable the default handler, or start custom backends from your application's start callback.

### Logger backend migration

Attribution: `1.20.0`.

Migrate the hard-deprecated `Logger.*_backend` calls to Logger handlers. Applications that still use the backend API can use the `:logger_backends` package.

### Per-process log levels

Attribution: `1.20.0`.

Replace `Logger.disable(self())` with `Logger.put_process_level(self(), :none)` and `Logger.enable(self())` with `Logger.delete_process_level(self())`.

## Packaging and release artifacts

### Private assets in escripts

Attribution: `1.18.0`.

`mix escript.build` supports including `priv` directories in the archive, so packaged commands can carry application assets.

### Release SBOMs and attestations

Attribution: `1.19.0`.

Elixir releases include a source SBOM in CycloneDX 1.6 or later and SPDX 2.3 or later formats. The release and SBOM are attested together.
