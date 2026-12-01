# Nix Language, CLI, Flakes, and APIs

Release and source-batch labels give the context of each item. More specific versions and state-version conditions are retained in the text.

- [Language, evaluation, and diagnostics](#language-evaluation-and-diagnostics)
- [Flake inputs, locking, and Git sources](#flake-inputs-locking-and-git-sources)
- [C and C++ integration](#c-and-c-integration)
- [JSON formats and command output](#json-formats-and-command-output)
- [REPL, formatters, and profiles](#repl-formatters-and-profiles)
- [Installation, configuration, and source builds](#installation-configuration-and-source-builds)

## Language, evaluation, and diagnostics

### Attribute-set update threshold (source: 2.32.0-update-2)

Set `eval-attrset-update-layer-rhs-threshold` in `nix.conf` to tune when the evaluator uses its layered update optimization for small right-hand attribute sets in `//` expressions.

### Comparator behavior in `builtins.sort` (source: 2.30.0-update-2)

Nix 2.30 uses PeekSort for `builtins.sort` to address unreliable behavior when a user-supplied comparator violates strict weak ordering.

### Error messages from cached evaluations (source: 2.29.0-update-2)

When Nix reads a failed evaluation from its cache, it now consistently reports the original error message.

### Filesystem errors in evaluation (source: 2.25.0-update-2)

Nix wraps `std::filesystem::filesystem_error` in its own exception type. Operations such as listing a missing directory can report an evaluation trace, and the REPL can recover from the error.

### Integer overflow is an evaluation error (2.25.0)

Integer arithmetic that exceeds the signed 64-bit range now fails evaluation, and `builtins.fromJSON` rejects integers above that range. Numeric settings in a flake's `nixConfig` must be nonnegative.

### Manual `__json` is deprecated (2.30.0)

Passing serialized JSON through a derivation's `__json` attribute is deprecated. Set `__structuredAttrs = true` in the attributes passed to `builtins.derivation`.

### Path and URL literal lints (2.34.0)

`lint-url-literals` replaces the `no-url-literals` experimental feature, and `lint-short-path-literals` replaces `warn-short-path-literals`. Each setting accepts `ignore` (default), `warn`, or `fatal` (a parse error), including the new `lint-absolute-path-literals` setting for `/` and `~/` literals.

```ini
# Migrate from no-url-literals and warn-short-path-literals = true.
lint-url-literals = fatal
lint-short-path-literals = warn
lint-absolute-path-literals = warn
```

### Stack-sampling evaluation profiles (2.30.0)

Pass `--eval-profiler flamegraph` to write collapsed evaluator stacks, with function names when available, for tools such as `flamegraph.pl` and Speedscope. Use `--eval-profile-file` to change the output from `nix.profile` and `--eval-profiler-frequency` to change the sampling rate from 99 Hz.

```sh
nix eval --eval-profiler flamegraph --eval-profile-file eval.folded nixpkgs#hello.drvPath
```

### Store-path context in error messages (source: 2.34.0-update-2)

Errors render the context for a derivation output as `hash^out`. Parsers that matched the older `!out!hash` spelling should also accept the new form.

### String-literal attribute names in `let` (2.32.0)

Nix 2.32.5 restores support for attribute names written as interpolations of simple string literals in `let` bindings.

```nix
let ${"answer"} = 42; in answer
```

### Tokens in parser errors (source: 2.34.0-update-2)

Parser diagnostics now display the token's spelling. For example, `a ++ ++ b` reports `unexpected '++'`.

### Warnings for abbreviated relative path literals (2.31.0)

Enable `warn-short-path-literals` in `nix.conf` to warn about relative path literals such as `foo/bar`. Write `./foo/bar` to avoid the warning.

```ini
warn-short-path-literals = true
```

### Warnings for import from derivation (2.30.0)

Set `trace-import-from-derivation` in `nix.conf` to log a console warning when evaluation imports from a derivation. This lets CI detect uses while continuing to allow them.

```ini
trace-import-from-derivation = true
```

### Write-ahead logging for SQLite caches (source: 2.31.0-update-2)

Nix now uses SQLite write-ahead logging (WAL), so concurrent commands on the same flake can read the evaluation cache while another command updates it. The evaluation cache filename changes from `eval-cache-v5.sqlite` to `eval-cache-v6.sqlite`.

## Flake inputs, locking, and Git sources

### Absolute paths for local tarball URLs (2.34.0)

Use an absolute path for tarball references with the `file:` scheme, such as `file:///srv/nix/source.tar.gz`. Nix rejects relative `file:` tarball paths.

### Cached checks can stay unrealized (2.32.0)

`nix flake check` skips downloading check outputs that a substituter can provide. If a later CI step needs those outputs in the store, build the checks explicitly.

### Clone tarball flakes (2.33.0)

`nix flake clone` accepts all flake input types, including tarball flakes.

### Custom hosts in locked flake references (2.29.0)

The `host` attribute of `github:` and `gitlab:` references is preserved when serializing them to URLs for a lock file, so references to custom hosts remain valid.

### Development shells with a non-flake Nixpkgs input (2.34.0)

`nix develop` can run when the flake sets `inputs.nixpkgs.flake = false`.

### Empty archives in `nix-prefetch-url` (source: 2.34.0-update-2)

`nix-prefetch-url --unpack` checks for empty archives during prefetching, avoiding a crash on empty input.

### Explicit `HEAD` in `builtins.fetchGit` (source: 2.32.0-update-2)

Passing `ref = "HEAD"` to `builtins.fetchGit` works again in the 2.32 series.

```nix
builtins.fetchGit {
  url = "https://github.com/NixOS/nix.git";
  ref = "HEAD";
}
```

### Flake-declared Git submodules (2.27.0)

A Git-backed flake can declare that it needs submodules, so callers can fetch it without supplying the `submodules` option themselves.

```nix
{
  inputs.self.submodules = true;
}
```

### Git fetch metadata (2.35.2)

The Git fetcher accepts explicit `revCount` and `lastModified` without eagerly validating them. If omitted, `revCount` is computed when read.

### Git Large File Storage (2.27.0)

Enable Git LFS when fetching a repository with `lfs = true` on the fetcher or `lfs=1` in a Git flake URL. A flake can also request LFS for its own repository with `inputs.self.lfs = true;` in `flake.nix`.

```sh
nix flake prefetch 'git+ssh://git@github.com/Apress/repo-with-large-file-storage.git?lfs=1'
```

### GitHub fetcher query validation (2.35.2)

The `github:` fetcher now errors on invalid URL parameters such as `tag`. Check query parameters in existing flake references when upgrading.

### Lazy attributes in `builtins.flakeRefToString` (source: 2.34.0-update-2)

`builtins.flakeRefToString` accepts computed attribute values in a flake reference, such as a GitHub `owner` assembled from strings.

### Lazy copies of source trees (2.35.2)

Flakes and `builtins.fetchTarball` can return a store path before its contents are physically copied into the store. Evaluation can read from the flake's `outPath`, and passing that path with its string context as a derivation input causes Nix to realize the source. `builtins.storePath` can also defer substitution for these paths.

### Lock a NixOS channel tarball as a flake input (nixos-25.05)

The channel server now implements the Lockable HTTP Tarball Protocol, so a flake can pin the channel tarball in its lock file.

```nix
inputs.nixpkgs.url = "https://channels.nixos.org/nixos-25.05/nixexprs.tar.xz";
```

### Nested pins when changing a flake input (2.31.0)

When a flake input's reference changes, Nix uses that input's own lock file for nested dependencies. Changing the reference for `a` now picks the revision of `a/b` pinned by the new `a` when it provides one.

### Output links from `nix flake prefetch` (2.27.0)

Pass `--out-link` to create a symlink to the prefetched flake source in the store.

```sh
nix flake prefetch --out-link ./source .
```

### Partial output from `nix flake show` (2.29.0)

`nix flake show` skips outputs that require import from derivation during evaluation and continues displaying the other outputs.

### Path arguments to `builtins.getFlake` (2.35.2)

Use `builtins.getFlake ./subflake` to load a relative subflake. The argument must resolve within the store's view of the source tree, which can include a flake input that has been hashed but has yet to be physically copied.

### Prefetch all flake inputs (2.31.0)

`nix flake prefetch-inputs` fetches every input in parallel, including inputs that normal evaluation might leave unfetched.

```sh
nix flake prefetch-inputs .
```

### Registries used to generate flake locks (2.26.0)

When generating a lock file, Nix resolves indirect inputs through the global registry and command-line `--override-flake` mappings. User and system registry entries no longer affect that resolution, so declare an explicit input URL when the flake needs a specific source.

```nix
inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.11";
```

### Relative flake inputs within a repository (2.26.0)

A flake can refer to another flake in the same repository via a path relative to the referring flake. Lock files that record relative path inputs require Nix 2.26 or newer.

```nix
inputs.foo.url = "path:./foo";
```

### Reload flakes in the REPL (2.29.0)

`:reload` now refreshes flakes loaded with `:load-flake` or supplied on the command line, along with loaded Nix files.

### Resolve a flake registry entry (2.33.0)

`nix registry resolve` prints the flake reference to which a registry input name resolves.

```sh
nix registry resolve nixpkgs
```

### Reuse of flakes already in the store (2.29.0)

A flake reference such as `path:/nix/store/...` now reuses the existing store path. This avoids duplicate store entries when a system registry pins a flake to a store path.

### SCP-style Git URLs (2.35.2)

`builtins.fetchGit` and Git-type inputs also accept SCP-style URLs. Nix passes `~` through for remote home directory paths and accepts bracketed IPv6 addresses.

```nix
builtins.fetchGit "user@[::1]:~/repo"
builtins.fetchTree { type = "git"; url = "host:/path/to/repo"; }
```

### Source information for non-flake inputs (2.30.0)

Inputs with `flake = false` now expose `sourceInfo` and accept `?dir=subdir`, so their `outPath` can point inside the source at `sourceInfo.outPath`. Relative non-flake inputs inherit their parent's `sourceInfo`, restoring nested relative inputs affected by the 2.28 regression.

```nix
inputs.nixpkgsLib = {
  url = "github:NixOS/nixpkgs?dir=lib";
  flake = false;
};
```

### SSH settings for Git LFS (2.31.0)

Git LFS fetching over SSH now honors `NIX_SSHOPTS` and the port in the Git URL. Nix uses the `git-lfs-authenticate` response to locate the LFS API when it runs on a port other than 443.

## C and C++ integration

### C API symbols in plugins (2.35.2)

The `nix` binary exports symbols from its C bindings. A plugin using the C API can resolve them at load time without linking the corresponding `libnix*c.so` libraries.

### C primop errors are retained in thunks (2.34.0)

A failed C API primop now leaves its error in the thunk that invoked it. Use `NIX_ERR_RECOVERABLE` when forcing the thunk again should retry the primop.

```c
nix_set_err_msg(context, NIX_ERR_RECOVERABLE, msg);
```

### Direct includes for C++ configuration macros (source: 2.28.0-update-2)

When downstream code reads a Nix feature macro directly, include the corresponding component configuration header. The installed configuration headers now expose only public macros.

```cpp
#include <nix/store/config.hh>
#include <nix/expr/config.hh>
```

### Evaluation state in C callbacks (2.34.0)

Nix 2.34.1 fixes the `EvalState *` passed to C primops and external-value JSON and XML printing callbacks. Calling C API functions such as `nix_alloc_value()` with this pointer could segfault in 2.34.0.

### Fetcher configuration in the C API (2.29.0)

Use the `nix-fetchers-c` library to manage the `nix.conf` settings for built-in fetchers from C code.

### Flake loading and locking in the C API (2.29.0)

C callers can now load and lock flakes directly. Select a locking mode with `nix_flake_lock_flags_set_mode_check`, `nix_flake_lock_flags_set_mode_virtual`, or `nix_flake_lock_flags_set_mode_write_as_needed`. Calling `nix_flake_lock_flags_add_input_override` also selects virtual locking.

### Flake settings in the C evaluator builder (2.28.0)

`nix_flake_init_global` was removed. Attach flake settings to the evaluator builder after creating it and before building the evaluation state.

```c
nix_eval_state_builder *builder = nix_eval_state_builder_new(ctx, store);
HANDLE_ERROR(ctx);
nix_flake_settings_add_to_eval_state_builder(ctx, settings, builder);
HANDLE_ERROR(ctx);
```

### Lazy list and attribute access in the C API (2.32.0)

Use `nix_get_list_byidx_lazy()` to get a list element, `nix_get_attr_byname_lazy()` to look up an attribute by name, or `nix_get_attr_byidx_lazy()` to look it up by index. These functions let callers pass the resulting value to another collection or function without forcing it.

### Mutable values for indexed C attribute access (2.32.0)

Pass a mutable `nix_value *` to `nix_get_attr_name_byidx` and `nix_get_attr_byidx` because these functions may modify the value during lookup. Existing binaries are ABI-compatible.

### Single-path copy and hash lookup in the C API (2.34.0)

`nix_store_query_path_from_hash_part()` resolves a store path from its hash part. `nix_store_copy_path()` copies one path between stores and lets the caller select repair and signature checking.

### Unstable C++ headers and configuration macros (2.28.0)

Include headers via `nix/<component>/...` using the pkg-config include root `-I${includedir}`. Headers now include the configuration they need, so remove forced `-include` flags for Nix configuration headers and update direct uses of the surviving public macros, for example `HAVE_ACL_SUPPORT` to `NIX_SUPPORT_ACL`, `HAVE_BOEHMGC` to `NIX_USE_BOEHMGC`, and `SYSTEM` to `NIX_LOCAL_SYSTEM`.

```cpp
#include <nix/store/derived-path.hh>  // formerly derived-path.hh
#include <nix/util/configuration.hh>  // formerly config.hh
```

## JSON formats and command output

### Additional fields in `nix path-info` JSON (source: 2.33.0-update-2)

Readers of `nix path-info --json` should accept unfamiliar fields. Nix can add fields without incrementing `version`.

### Check output paths and links (2.35.2)

Use `--print-out-paths` to print check outputs and `--out-link` to create links. Links are opt-in.

```sh
nix flake check --print-out-paths --out-link ./check-result
```

### Derivation JSON version 4 (2.33.0)

`nix derivation show` now emits a top-level `version` of `4` and puts the path-keyed map under `derivations`. Each derivation moves `inputSrcs` and `inputDrvs` to `inputs.srcs` and `inputs.drvs`, and fixed content-addressed outputs use a structured content address with `method` and an SRI `hash`. `nix derivation add` requires version 4.

```sh
nix derivation show nixpkgs#hello | jq '.derivations[] | .inputs'
```

### JSON log destinations (2.30.0)

Set `json-log-path` in `nix.conf` to send a copy of all Nix log messages as JSON to a file or Unix domain socket.

```ini
json-log-path = /var/log/nix-events.json
```

### Raw strings from `nix-instantiate --eval` (2.26.0)

Pass `--raw` to print the evaluated string verbatim, without quotes or escaping. Evaluation must produce a string.

```sh
nix-instantiate --eval --raw -E '"hello"'
```

### Size units in human-readable output (source: 2.33.0-update-2)

Command output and progress displays choose size units dynamically. When parsing displayed sizes, read each value with its own unit, as in `773.7 MiB/2.1 GiB`.

### Store-path basenames in derivation JSON (2.32.0)

Derivation JSON now represents store paths by basename. Consumers that need absolute paths must resolve those names against the store directory.

### Structured JSON signatures (2.35.2)

Opt in with `nix path-info --json --json-format 3 "$store_path"` to read signatures as objects with `keyName` and `sig` fields. Build-trace cache entries use the same signature format. JSON readers accept both the structured objects and the older colon-separated strings.

### Terminal-aware JSON formatting (2.29.0)

With `--json`, Nix pretty-prints to a terminal and emits single-line JSON to a file or pipe. Use `--pretty` to force indentation or `--no-pretty` to preserve single-line output when a script allocates a pseudoterminal.

```sh
nix eval --json --pretty --expr '{ hello = "world"; }'
```

### Versioned `nix path-info` JSON (2.33.0)

Pass `--json-format 1` or `--json-format 2` with `--json`. Omitting the format currently warns and selects version 1. Both versions include top-level `version` and `storeDir` fields.

Version 1 keeps the flat map keyed by absolute store paths, with absolute references and string hashes and content addresses. Version 2 puts the map under `info` and uses basenames for keys and references. In version 2, `ca` is an object with `method` and an SRI `hash`, or `null` for input-addressed objects.

```sh
nix path-info --json --json-format 2 "$store_path"
```

## REPL, formatters, and profiles

### `nix profile add` (2.30.0)

Use `nix profile add` to add packages to a profile. `nix profile install` remains an alias.

```sh
nix profile add nixpkgs#hello
```

### Build a flake formatter (2.29.0)

`nix formatter build` builds and links the current flake's formatter, then prints the full path to its executable.

```sh
nix formatter build
```

### Fish profile discovery (2.35.2)

The Fish startup scripts `nix-profile.fish` and `nix-profile-daemon.fish` derive `NIX_PROFILE` from `NIX_LINK`, so they pick up custom profile links.

### Formatter arguments from `nix fmt` (2.25.0)

Running `nix fmt` now calls the formatter with no arguments, so the formatter chooses its own default scope. Use `nix fmt .` to pass the current directory explicitly.

### Loaded variables in the REPL (2.30.0)

When `nix repl` loads variables, it shows the names of up to the first ten added to the global scope.

### Multiple bindings and `inherit` in the REPL (2.34.0)

`nix repl` accepts multiple semicolon-separated bindings on one line, nested attribute bindings, and `inherit`.

```text
nix-repl> p = 1; q = 2;
nix-repl> foo.bar.baz = 1;
nix-repl> inherit (foo.bar) baz
nix-repl> p + q + baz
4
```

### Repeated interrupts in the REPL (source: 2.33.0-update-2)

You can use Ctrl+C to cancel commands such as `:b` and `:p` repeatedly within the same `nix repl` session.

### REPL continuation prompt (source: 2.29.0-update-2)

For incomplete expressions, `nix repl` now shows `>` with a space on each side as its continuation prompt.

### Upgrade profile selection (2.34.0)

Nix 2.34.2 fixes `nix upgrade-nix` when `--profile` is omitted.

## Installation, configuration, and source builds

### Beta Rust installer and uninstall (2.34.0)

The beta installer can install over a script-based Nix installation without preparatory changes. Its `/nix/nix-installer uninstall` command removes the entire installation, including any script-based installation it replaced.

```sh
curl -sSfL https://artifacts.nixos.org/nix-installer | sh -s -- install
```

### Channel URL migration (2.33.0)

Nix now uses `https://channels.nixos.org/` in place of `https://nixos.org/channels/` throughout. The old URLs currently redirect to the new host.

### mdBook 0.5 compatibility (source: 2.32.0-update-2)

The Nix manual can now be built with mdBook 0.5.

### Meson and Ninja for source builds (2.26.0)

Building Nix from source now uses Meson and Ninja. Update build scripts that depend on the removed Make-based build system.

### Nix-specific XDG directory overrides (2.25.0)

Set `NIX_CACHE_HOME`, `NIX_CONFIG_HOME`, `NIX_DATA_HOME`, or `NIX_STATE_HOME` to override the corresponding `XDG_*_HOME` variable for Nix. This lets you isolate Nix's files from the rest of the user environment without changing the general XDG locations.

### Release container images on GHCR (2.34.0)

`ghcr.io/nixos/nix` now publishes the same `amd64` and `arm64` release images as Docker Hub's `nixos/nix`. GHCR receives release images only.

### Supported Nix versions and patch releases

Nix releases roughly every six weeks and publishes patch releases as needed, backporting bug and security fixes to every supported version. The supported versions are the latest Nix release and the Nix version announced in the [stable NixOS release notes](https://nixos.org/manual/nixos/stable/release-notes.html#ch-release-notes).
