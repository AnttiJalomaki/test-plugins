# Core CLI, Evaluation, and Configuration

Read each entry with its release or state-version condition. Batch labels attribute the guidance; historical migrations retain their original release context.

## Installation, upgrades, and environment

### Beta Rust installer and uninstall

*Batch: 2.34.0.*

The beta installer can install over a script-based Nix installation without preparatory changes. Its `/nix/nix-installer uninstall` command removes the entire installation, including any script-based installation it replaced.

```sh
curl -sSfL https://artifacts.nixos.org/nix-installer | sh -s -- install
```

### Fish profile discovery

*Batch: 2.35.2.*

The Fish startup scripts `nix-profile.fish` and `nix-profile-daemon.fish` derive `NIX_PROFILE` from `NIX_LINK`, so they pick up custom profile links.

### FreeBSD installation and build sandbox

*Batch: 2.35.2.*

The traditional installer now supports `x86_64-freebsd`, with jail-based build sandboxing enabled by default in the FreeBSD build. Use the shell installer on FreeBSD while support in the beta Rust installer is pending.

### Nix-specific XDG directory overrides

*Batch: 2.25.0.*

Set `NIX_CACHE_HOME`, `NIX_CONFIG_HOME`, `NIX_DATA_HOME`, or `NIX_STATE_HOME` to override the corresponding `XDG_*_HOME` variable for Nix. This lets you isolate Nix's files from the rest of the user environment without changing the general XDG locations.

### Open-file limits on macOS

*Batch: 2.34.0.*

At startup, Nix raises its soft open-file limit to the hard limit.

### Supported Nix versions and patch releases

*Batch: nix-release-notes.*

Nix releases roughly every six weeks and publishes patch releases as needed, backporting bug and security fixes to every supported version. The supported versions are the latest Nix release and the Nix version announced in the [stable NixOS release notes](https://nixos.org/manual/nixos/stable/release-notes.html#ch-release-notes).

### Upgrade profile selection

*Batch: 2.34.0.*

Nix 2.34.2 fixes `nix upgrade-nix` when `--profile` is omitted.

## Language evaluation and diagnostics

### Attribute-set update threshold

*Batch: 2.32.0-update-2.*

Set `eval-attrset-update-layer-rhs-threshold` in `nix.conf` to tune when the evaluator uses its layered update optimization for small right-hand attribute sets in `//` expressions.

### Comparator behavior in `builtins.sort`

*Batch: 2.30.0-update-2.*

Nix 2.30 uses PeekSort for `builtins.sort` to address unreliable behavior when a user-supplied comparator violates strict weak ordering.

### Error messages from cached evaluations

*Batch: 2.29.0-update-2.*

When Nix reads a failed evaluation from its cache, it now consistently reports the original error message.

### Filesystem errors in evaluation

*Batch: 2.25.0-update-2.*

Nix wraps `std::filesystem::filesystem_error` in its own exception type. Operations such as listing a missing directory can report an evaluation trace, and the REPL can recover from the error.

### Integer overflow is an evaluation error

*Batch: 2.25.0.*

Integer arithmetic that exceeds the signed 64-bit range now fails evaluation, and `builtins.fromJSON` rejects integers above that range. Numeric settings in a flake's `nixConfig` must be nonnegative.

### Manual `__json` is deprecated

*Batch: 2.30.0.*

Passing serialized JSON through a derivation's `__json` attribute is deprecated. Set `__structuredAttrs = true` in the attributes passed to `builtins.derivation`.

### Path and URL literal lints

*Batch: 2.31.0.*

Enable `warn-short-path-literals` in `nix.conf` to warn about relative path literals such as `foo/bar`. Write `./foo/bar` to avoid the warning.

```ini
warn-short-path-literals = true
```

*Batch: 2.34.0.*

`lint-url-literals` replaces the `no-url-literals` experimental feature, and `lint-short-path-literals` replaces `warn-short-path-literals`. Each setting accepts `ignore` (default), `warn`, or `fatal` (a parse error), including the new `lint-absolute-path-literals` setting for `/` and `~/` literals.

```ini
# Migrate from no-url-literals and warn-short-path-literals = true.
lint-url-literals = fatal
lint-short-path-literals = warn
lint-absolute-path-literals = warn
```

### Store-path context in error messages

*Batch: 2.34.0-update-2.*

Errors render the context for a derivation output as `hash^out`. Parsers that matched the older `!out!hash` spelling should also accept the new form.

### String-literal attribute names in `let`

*Batch: 2.32.0.*

Nix 2.32.5 restores support for attribute names written as interpolations of simple string literals in `let` bindings.

```nix
let ${"answer"} = 42; in answer
```

### Tokens in parser errors

*Batch: 2.34.0-update-2.*

Parser diagnostics now display the token's spelling. For example, `a ++ ++ b` reports `unexpected '++'`.

### Write-ahead logging for SQLite caches

*Batch: 2.31.0-update-2.*

Nix now uses SQLite write-ahead logging (WAL), so concurrent commands on the same flake can read the evaluation cache while another command updates it. The evaluation cache filename changes from `eval-cache-v5.sqlite` to `eval-cache-v6.sqlite`.

## REPL interaction

### Loaded variables in the REPL

*Batch: 2.30.0.*

When `nix repl` loads variables, it shows the names of up to the first ten added to the global scope.

### Multiple bindings and `inherit` in the REPL

*Batch: 2.34.0.*

`nix repl` accepts multiple semicolon-separated bindings on one line, nested attribute bindings, and `inherit`.

```text
nix-repl> p = 1; q = 2;
nix-repl> foo.bar.baz = 1;
nix-repl> inherit (foo.bar) baz
nix-repl> p + q + baz
4
```

### Reload flakes in the REPL

*Batch: 2.29.0.*

`:reload` now refreshes flakes loaded with `:load-flake` or supplied on the command line, along with loaded Nix files.

### Repeated interrupts in the REPL

*Batch: 2.33.0-update-2.*

You can use Ctrl+C to cancel commands such as `:b` and `:p` repeatedly within the same `nix repl` session.

### REPL continuation prompt

*Batch: 2.29.0-update-2.*

For incomplete expressions, `nix repl` now shows `>` with a space on each side as its continuation prompt.

## JSON formats and command output

### Derivation JSON version 4

*Batch: 2.33.0.*

`nix derivation show` now emits a top-level `version` of `4` and puts the path-keyed map under `derivations`. Each derivation moves `inputSrcs` and `inputDrvs` to `inputs.srcs` and `inputs.drvs`, and fixed content-addressed outputs use a structured content address with `method` and an SRI `hash`. `nix derivation add` requires version 4.

```sh
nix derivation show nixpkgs#hello | jq '.derivations[] | .inputs'
```

### JSON log destinations

*Batch: 2.30.0.*

Set `json-log-path` in `nix.conf` to send a copy of all Nix log messages as JSON to a file or Unix domain socket.

```ini
json-log-path = /var/log/nix-events.json
```

### Raw strings from `nix-instantiate --eval`

*Batch: 2.26.0.*

Pass `--raw` to print the evaluated string verbatim, without quotes or escaping. Evaluation must produce a string.

```sh
nix-instantiate --eval --raw -E '"hello"'
```

### Size units in human-readable output

*Batch: 2.33.0-update-2.*

Command output and progress displays choose size units dynamically. When parsing displayed sizes, read each value with its own unit, as in `773.7 MiB/2.1 GiB`.

### Store-path basenames in derivation JSON

*Batch: 2.32.0.*

Derivation JSON now represents store paths by basename. Consumers that need absolute paths must resolve those names against the store directory.

### Terminal-aware JSON formatting

*Batch: 2.29.0.*

With `--json`, Nix pretty-prints to a terminal and emits single-line JSON to a file or pipe. Use `--pretty` to force indentation or `--no-pretty` to preserve single-line output when a script allocates a pseudoterminal.

```sh
nix eval --json --pretty --expr '{ hello = "world"; }'
```

### Versioned path-info JSON and extensible fields

*Batch: 2.33.0.*

Pass `--json-format 1` or `--json-format 2` with `--json`. Omitting the format currently warns and selects version 1. Both versions include top-level `version` and `storeDir` fields.

Version 1 keeps the flat map keyed by absolute store paths, with absolute references and string hashes and content addresses. Version 2 puts the map under `info` and uses basenames for keys and references. In version 2, `ca` is an object with `method` and an SRI `hash`, or `null` for input-addressed objects.

```sh
nix path-info --json --json-format 2 "$store_path"
```

*Batch: 2.33.0-update-2.*

Readers of `nix path-info --json` should accept unfamiliar fields. Nix can add fields without incrementing `version`.

*Batch: 2.35.2.*

Opt in with `nix path-info --json --json-format 3 "$store_path"` to read signatures as objects with `keyName` and `sig` fields. Build-trace cache entries use the same signature format. JSON readers accept both the structured objects and the older colon-separated strings.

## Profiles, formatting, and evaluation observability

### `nix profile add`

*Batch: 2.30.0.*

Use `nix profile add` to add packages to a profile. `nix profile install` remains an alias.

```sh
nix profile add nixpkgs#hello
```

### Cancelled builds in build results

*Batch: 2.34.0-update-2.*

With `--keep-going` off, a build failure cancels other in-progress builds. Callers of `buildPathsWithResults`, including `nix flake check`, now avoid reporting those cancellations as failures with empty messages.

### Formatter arguments from `nix fmt`

*Batch: 2.25.0.*

Running `nix fmt` now calls the formatter with no arguments, so the formatter chooses its own default scope. Use `nix fmt .` to pass the current directory explicitly.

### Stack-sampling evaluation profiles

*Batch: 2.30.0.*

Pass `--eval-profiler flamegraph` to write collapsed evaluator stacks, with function names when available, for tools such as `flamegraph.pl` and Speedscope. Use `--eval-profile-file` to change the output from `nix.profile` and `--eval-profiler-frequency` to change the sampling rate from 99 Hz.

```sh
nix eval --eval-profiler flamegraph --eval-profile-file eval.folded nixpkgs#hello.drvPath
```

### Warnings for import from derivation

*Batch: 2.30.0.*

Set `trace-import-from-derivation` in `nix.conf` to log a console warning when evaluation imports from a derivation. This lets CI detect uses while continuing to allow them.

```ini
trace-import-from-derivation = true
```
