# Commands, Workspaces, and Dependencies

- [Manifest and workspace commands](#manifest-and-workspace-commands)
- [Manifest cfg predicates and target editions](#manifest-cfg-predicates-and-target-editions)
- [Dependency features](#dependency-features)
- [Dependency trees](#dependency-trees)
- [Dependency resolution and lockfiles](#dependency-resolution-and-lockfiles)
- [Dependency patches and Git sources](#dependency-patches-and-git-sources)
- [Dependency caches and vendoring](#dependency-caches-and-vendoring)
- [Cargo lints and build warnings](#cargo-lints-and-build-warnings)
- [Testing](#testing)
- [Installation and uninstallation](#installation-and-uninstallation)
- [Aliases, help, and completion](#aliases-help-and-completion)
- [Terminal output](#terminal-output)

## Manifest and workspace commands

### Versionless local packages
Version boundary: Changed in 1.75.0

A manifest may omit `package.version`, in which case Cargo uses `0.0.0`. Publishing still requires an explicit `package.version`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Edition migration for virtual workspace manifests
Version boundary: Changed in 1.85.0

`cargo fix --edition` also migrates workspace dependencies declared in virtual manifests when migrating to Rust 2024.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Staged changes with `cargo fix --allow-dirty`
Version boundary: Changed in 1.86.0

`cargo fix --allow-dirty` now implies `--allow-staged`, so it also permits staged changes.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Default targets for automatic fixes
Version boundary: Changed in 1.89.0

`cargo fix` and `cargo clippy --fix` now select the same default targets as `cargo check`. Pass `--all-targets` to fix all Cargo targets. Edition flags such as `--edition` and `--edition-idioms` still imply `--all-targets`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Missing package selections with `--workspace`
Version boundary: Changed in 1.86.0

Cargo now errors if a package named with `--package` is missing when `--workspace` is also passed.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Symlinked manifests in `cargo add`
Version boundary: Changed in 1.89.0

`cargo add` preserves the symlink when it edits a symlinked `Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Local package default in `cargo info`
Version boundary: Changed in 1.94.0

`cargo info` now defaults to inspecting the local package when no registry is explicitly specified.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### `cargo init` in the home directory
Version boundary: Changed in 1.95.0

Cargo rejects `cargo init` in the user's home directory to avoid interfering with manifest discovery.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Manifest path shorthand
Version boundary: Added in 1.97.0

Use `-m` as shorthand for `--manifest-path`, as in `cargo build -m crates/app/Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Manifest cfg predicates and target editions

### Keyword identifiers in Cargo cfg expressions
Version boundary: Changed in 1.85.0

Cargo emits a future-incompatibility warning for bare keywords such as `cfg(true)` and `cfg(false)` in manifests and Cargo configuration. Use a raw identifier such as `cfg(r#true)` to preserve the previous identifier meaning.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Boolean cfg predicates
Version boundary: Added in 1.88.0

Cargo accepts `true` and `false` as boolean `cfg` predicates in `Cargo.toml` and Cargo configuration. This manifest table applies regardless of the target.

```toml
[target.'cfg(not(false))'.dependencies]
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Target-specific edition warnings
Version boundary: Changed in 1.87.0

Cargo now reports the deprecation of the `<target>.edition` manifest key.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Dependency features

### Explicit features alongside all features
Version boundary: Changed in 1.60.0

Cargo honors `--features` alongside `--all-features`, so the same command can also enable an explicit feature from another package.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Default features on inherited dependencies
Version boundary: Changed in 1.69.0

If the workspace dependency sets `default-features = false`, a member that inherits the dependency and explicitly sets `default-features = true` enables its default features.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Workspace feature unification
Version boundary: Added in 1.86.0

The unstable `-Z feature-unification` flag enables the `resolver.feature-unification` configuration option, which controls how Cargo unifies features across a workspace.

```console
cargo +nightly build -Z feature-unification
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Per-package feature unification
Version boundary: Added in 1.90.0

The unstable `-Zfeature-unification` feature supports unifying dependency features separately for each package.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Public dependency version selection
Version boundary: Changed in 1.92.0

With unstable `-Zpublic-dependency`, `cargo add` now takes public dependencies into account when choosing a version.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Dependency trees

### Workspace-only dependency trees
Version boundary: Added in 1.85.0

Run `cargo tree --depth workspace` to show only dependencies that are members of the current workspace.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Procedural macro filtering in `cargo tree`
Version boundary: Changed in 1.90.0

`cargo tree` now keeps the `no-proc-macro` filter in effect when other edge kinds follow it, as in `cargo tree --edges no-proc-macro,normal`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Public dependency trees
Version boundary: Added in 1.87.0

Run `cargo +nightly -Zpublic-dependency tree --depth public` to display public dependencies using the unstable `public-dependency` feature.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Public dependency tree filter
Version boundary: Changed in 1.92.0

With unstable `-Zpublic-dependency`, `--edges public` replaces `--depth public` for displaying public dependencies.

```console
cargo +nightly -Zpublic-dependency tree --edges public
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Long variable names in dependency tree formats
Version boundary: Added in 1.93.0

`cargo tree --format` accepts long forms of its template variables alongside the abbreviated forms.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Dependency resolution and lockfiles

### Lockfile format for new projects
Version boundary: Changed in 1.41.0

New `Cargo.lock` files use a format that should make source-control merges easier. Projects with an existing lockfile in the old format continue to use that format.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Exact dependency versions from the lockfile
Version boundary: Changed in 1.75.0

When the lockfile already specifies a dependency version, Cargo uses that exact version, including any SemVer build metadata after `+`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Dependency resolution with incompatible Rust versions
Version boundary: Changed in 1.84

With `resolver.incompatible-rust-versions = "fallback"`, Cargo considers dependencies with incompatible `package.rust-version` values only when no compatible version matches. Override this with `--ignore-rust-version`, by setting a dependency requirement above all compatible versions, or by selecting the version with `cargo update --precise`.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Lockfile path in Cargo configuration
Version boundary: Added in 1.94.0

With unstable `-Zlockfile-path`, set `resolver.lockfile-path` in Cargo configuration. This key replaces the `--lockfile-path` CLI option, which will be removed in a future release.

```toml
[resolver]
lockfile-path = "/path/to/Cargo.lock"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Lockfile path CLI removal and command support
Version boundary: Removed in 1.95.0

The unstable `--lockfile-path` CLI option has been removed. With `-Zlockfile-path`, `cargo fix` and `cargo install` now honor the configured lockfile path.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Configured lockfile paths during installation
Version boundary: Changed in 1.96.0

`cargo install` now ignores `resolver.lockfile-path` even with unstable `-Zlockfile-path` enabled.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable lockfile path configuration
Version boundary: Changed in 1.97.0

Stable Cargo now honors `resolver.lockfile-path` when resolving dependencies. This lets a build write its lockfile outside a read-only source tree.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Publication cutoff for lockfile resolution
Version boundary: Added in 1.93.0

The unstable `cargo generate-lockfile --publish-time` flag excludes packages published after the specified time from dependency resolution. The flag is useful only once the registry index includes the `pubtime` field.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Dependency cooldowns
Version boundary: Added in 1.100.0

Opt in through `.cargo/config.toml` to have Cargo skip versions published more recently than the configured minimum age and report versions it held back. Versions without `pubtime` in the registry index are never held back.

```toml
[registry]
global-min-publish-age = "3 days"
```

You can override the cooldown for a single update. The selected version stays in `Cargo.lock` until a later `cargo update` re-resolves it.

```sh
CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow cargo update clap --precise 4.6.9
```

`cargo install` ignores the cooldown for both the installed crate and its dependencies. Pin the installed version with `cargo install foo@1.2.3` if needed.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

## Dependency patches and Git sources

### Path bases in virtual manifest patches
Version boundary: Added in 1.85.0

With the unstable `path-bases` feature, dependency entries in `[patch]` can use path bases in a virtual workspace manifest.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Dependency patches in Cargo configuration
Version boundary: unversioned, documented as of 2026-12-20

Cargo configuration accepts manifest-style `[patch]` tables. A configuration patch takes precedence over a `Cargo.toml` patch for the same dependency, and relative dependency paths resolve relative to the configuration file that declares them.

```toml
[patch.crates-io]
foo = { path = "local/foo" }
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Skipping Git dependency submodules
Version boundary: Changed in 1.63.0

Cargo skips fetching a submodule of a Git dependency if that submodule sets `update = none` in the dependency’s `.gitmodules`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Git CLI fetching with bare repositories
Version boundary: Changed in 1.85.0

When `net.git-fetch-with-cli = true`, Cargo sets `GIT_DIR` so Git CLI fetching works with bare repositories.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### SSH known-hosts patterns
Version boundary: Added in 1.89.0

Cargo now supports `*` and `?` in SSH known-hosts host patterns, such as `git-?.example.com`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Negated SSH known-hosts patterns
Version boundary: Changed in 1.95.0

Cargo now parses negated host patterns in `net.known_hosts` correctly, so a known-hosts entry can exclude a host from a pattern match.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Git CLI fetch retries
Version boundary: Changed in 1.92.0

Cargo now retries `git fetch` failures when `net.git-fetch-with-cli = true`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Shallow fetches with the Git CLI
Version boundary: Added in 1.93.0

The unstable `-Zgit` feature supports shallow fetches when using the Git CLI backend (`net.git-fetch-with-cli = true`).

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Git dependencies with alternate registries
Version boundary: Added in 1.96.0

A dependency can combine `git` and an alternate `registry` in one manifest entry. Cargo can use the Git source during development and the named registry for the published dependency.

```toml
[dependencies]
widget = { version = "1.2", git = "https://example.com/widget.git", registry = "my-registry" }
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Dependency caches and vendoring

### Dependency cache path changes
Version boundary: Changed in 1.85.0

Cargo switched to a cross-platform hash for dependency cache paths, changing their hash suffixes. Upgrading triggers fresh downloads of registry indexes and `.crate` archives and fresh clones of Git dependencies.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Automatic global-cache cleanup
Version boundary: Changed in 1.88.0

Automatic global-cache cleanup is now stable and removes network downloads after three months without access and files obtained locally after one month, skipping runs with `--offline` or `--frozen`. Only Cargo 1.78 and newer track cache access, so if you also use older versions, you can set `cache.auto-clean-frequency = "never"` to avoid re-downloading crates accessed exclusively by those versions.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Garbage-collection configuration
Version boundary: Changed in 1.88.0

For the unstable `-Zgc` feature, the configuration table moves from `[gc]` to `[cache]`. Low-level settings now go under `[cache.global-clean]`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Vendoring multiple revisions of one Git repository
Version boundary: Changed in 1.68.0

When dependencies use different revisions of the same Git repository, `cargo vendor` generates a separate source replacement entry for each revision.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Hidden files in the vendor directory
Version boundary: unversioned, documented as of 2026-12-20

`cargo vendor` preserves files in the vendor directory whose names start with a dot.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Preservation of non-cached vendored sources
Version boundary: Changed in 1.87.0

`cargo vendor` now preserves non-cached sources during cleanup.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Vendoring `.rej` and `.orig` files
Version boundary: Changed in 1.89.0

`cargo vendor` now includes files with `.rej` and `.orig` suffixes.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Vendored registry file contents
Version boundary: Changed in 1.89.0

`cargo vendor` now extracts registry sources directly, so vendored files should match the originals.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Nested Git files in vendored sources
Version boundary: Changed in 1.94.0

`cargo vendor` now filters Git attributes and ignore files in subdirectories. This avoids checksum failures that could occur after committing vendored sources to Git.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Cargo lints and build warnings

### Lint for global use of `hint-mostly-unused`
Version boundary: Added in 1.92.0

A lint for global use of `hint-mostly-unused` is now available under unstable `-Zcargo-lints`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo lint groups
Version boundary: Added in 1.94.0

With unstable `-Zcargo-lints`, Clippy-style lint groups let one level setting apply to multiple Cargo lints.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### `implicit_minimum_version_req` lint
Version boundary: Added in 1.94.0

The `implicit_minimum_version_req` lint is available under unstable `-Zcargo-lints`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### New Cargo lints
Version boundary: Added in 1.95.0

Unstable `-Zcargo-lints` adds `missing_lints_inheritance`, `unused_workspace_package_fields`, `unused_workspace_dependencies`, `redundant_homepage`, and `redundant_readme`. New naming checks include `non_kebab_case_bins`, the `non_*_case_features` family, and the mutually exclusive `non_kebab_case_packages` and `non_snake_case_packages` lints.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### MSRV checks for default Cargo lints
Version boundary: Changed in 1.95.0

With unstable `-Zcargo-lints`, Cargo skips lints that are enabled by default when the minimum supported Rust version is too old for them.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Explicit Cargo lint levels
Version boundary: Changed in 1.97.0

With unstable `-Zcargo-lints`, explicitly configured lint levels take precedence over default levels.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Unused dependency lint
Version boundary: Added in 1.96.0

Unstable `-Zcargo-lints` adds the `unused_dependencies` lint for unused dependencies declared in the manifest.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Independence of the Cargo unused dependency lint
Version boundary: Changed in 1.97.0

With unstable `-Zcargo-lints`, Cargo’s `unused_dependencies` lint ignores the status of rustc’s `unused_crate_dependencies` lint.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Unused dependencies that are also transitive
Version boundary: Changed in 1.97.0

With unstable `-Zcargo-lints`, the `unused_dependencies` lint skips an unused direct dependency if it is also a transitive dependency.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable unused dependency warnings
Version boundary: Changed in 1.100.0

On stable Cargo, `cargo::unused_dependencies` now defaults to `warn` and is configurable in `[lints.cargo]` in `Cargo.toml`. Cargo warns only when the build covers every target that could use the dependency, and it never warns for `[dev-dependencies]`.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

### Scope and failure behavior for build warnings
Version boundary: Changed in 1.96.0

With unstable `-Zwarnings`, the `build.warnings` policy skips non-local dependencies, and `build.warnings = "allow"` still displays denied diagnostics and hard warnings. `build.warnings = "deny"` also turns warning summaries into errors and stops the build on a denied warning unless `--keep-going` is set.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable build warning policy
Version boundary: Changed in 1.97.0

Stable Cargo now honors `build.warnings` for adjustable lint warnings in local packages. It defaults to `"warn"` and can also be set via `CARGO_BUILD_WARNINGS`.

```toml
[build]
warnings = "deny"
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html#buildwarnings>

## Testing

### Example builds with a test filter
Version boundary: Changed in 1.35

A filtered run such as `cargo test foo` skips building examples unless they set `test = true`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cross-compiled doctests
Version boundary: Changed in 1.89.0

The `doctest-xcompile` behavior is now stable. `cargo test` automatically runs doctests when cross-compiling for a target that differs from the host, just as it does for other tests.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Installation and uninstallation

### OpenSSL 3 and 32-bit installations
Version boundary: Changed in 1.87.0

Cargo now depends on OpenSSL 3. Cargo in the official Rust distribution consequently has a hard dependency on `libatomic` on 32-bit platforms.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Configuration for local installations
Version boundary: Changed in 1.35

`cargo install --path ./tool` loads `./tool/.cargo/config` from the directory being installed.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Locked installation without a lockfile
Version boundary: Changed in 1.51.0

`cargo install --locked` warns when it cannot find `Cargo.lock`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Relative installation roots without a trailing slash
Version boundary: Deprecated in 1.93.0

A relative `install.root` path without a trailing slash still resolves from the current working directory and now triggers a deprecation warning. Cargo will resolve this case relative to the configuration file in a future release.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Installation with a non-default toolchain
Version boundary: Changed in 1.96.0

`cargo install` now warns when it runs with a non-default toolchain.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Obsolete binaries during installation upgrades
Version boundary: unversioned, documented as of 2026-12-20

When `cargo install` replaces an older package version, it deletes previously installed binaries that the new version no longer provides.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Uninstalling the current package
Version boundary: Changed in 1.30.0

Run `cargo uninstall` from within a package to uninstall it without passing its name.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Aliases, help, and completion

### Overriding built-in short aliases
Version boundary: unversioned, documented as of 2026-12-20

User aliases may override the built-in short aliases `b`, `r`, `t`, and `c`.

```toml
[alias]
b = "build --release"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Bash completion for third-party subcommands
Version boundary: Added in 1.87.0

Cargo now forwards Bash completions for third-party Cargo subcommands.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Native completion for features and subcommands
Version boundary: Changed in 1.92.0

Cargo's unstable `native-completions` feature now completes `--features` values and third-party subcommand names. It shows local crates and features ahead of those from other workspace members.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Bash completion for configuration overrides
Version boundary: Added in 1.93.0

Cargo's Bash completions suggest values for `--config`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Manpages for nested subcommands
Version boundary: Added in 1.96.0

`cargo help` can display a nested subcommand’s manpage. Run `cargo help report future-incompat`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Completion for global options
Version boundary: Changed in 1.96.0

Shell completion now suggests `--config` and `--color` before the subcommand. The unstable `native-completions` feature also completes the argument to `--config`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Terminal output

### UTF-8 and long paths for Windows MSVC Cargo
Version boundary: Changed in 1.76.0

The Windows MSVC build of `cargo.exe` has an application manifest that declares UTF-8 as its active code page and opts into long-path awareness.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Unicode terminal output configuration
Version boundary: Added in 1.78.0

Cargo detects whether it can render non-ASCII Unicode in its output. Set `term.unicode` in Cargo configuration to override detection.

```toml
[term]
unicode = false
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build progress in terminal emulators
Version boundary: Added in 1.87.0

Set `term.progress.term-integration` to send build progress to the terminal emulator through ANSI OSC 9;4 sequences. The terminal can display this progress in places such as the taskbar.

```toml
[term.progress]
term-integration = true
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Default progress mode with a custom width
Version boundary: Changed in 1.87.0

`term.progress.when` can take its default value when you set `CARGO_TERM_PROGRESS_WIDTH` on its own.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Ghostty progress integration
Version boundary: Added in 1.92.0

Cargo's `OSC 9;4` terminal progress integration now supports Ghostty.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### iTerm progress detection
Version boundary: Changed in 1.95.0

With `term.progress.term-integration`, Cargo detects whether iTerm supports ANSI `OSC 9;4` progress sequences.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Ptyxis progress integration
Version boundary: Changed in 1.96.0

With `term.progress.term-integration` enabled, Cargo now detects terminal progress support in Ptyxis.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
