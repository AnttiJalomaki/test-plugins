# Cargo

[Skill index](../SKILL.md)

## Configuration, commands, and workspace selection

### Boolean literals in Cargo target predicates (cargo-changelog)

Since Cargo 1.88, target selectors in manifests and Cargo configuration accept boolean literals. For example, `[target.'cfg(not(false))'.dependencies]` is an unconditional dependency table.

### Cargo accepts raw identifiers in cfg expressions (1.85.0)

Escape keywords used as identifiers with `r#`, as in `cfg(r#type)`. Unescaped keywords trigger a future-incompatibility warning.

### Cargo and rustup environment settings (cargo-changelog-part-002)

Cargo rejects `CARGO_HOME`, `RUSTUP_HOME`, and `RUSTUP_TOOLCHAIN` in the configuration file's `[env]` table. Set them in the process environment before invoking Cargo.

### Cargo fix target selection (1.89.0)

`cargo fix` and `cargo clippy --fix` now use Cargo's ordinary target selection. Pass `--all-targets` to include examples, tests, and benches. `cargo fix --edition` still selects all targets by default.

### Cargo replaces commands when merging configuration (1.86.0)

Cargo now replaces program-and-argument settings as a unit. For example, a higher-precedence `target.<triple>.runner` array replaces the whole lower-precedence command.

### Cargo validates package names in workspace commands (1.86.0)

When `--workspace` and `--package` are used together, Cargo now errors if the named package is missing.

### Cargo warning policy (1.97.0)

Set `build.warnings` to `allow` to hide local-package lint warnings, `warn` to display them without failing the build, or `deny` to fail the build. The default is `warn`, and changing the policy preserves the build cache.

```toml
# .cargo/config.toml
[build]
warnings = "deny"
```

For a single CI invocation, use `CARGO_BUILD_WARNINGS=deny cargo check --keep-going` to collect diagnostics across packages.

### Configuration array order (cargo-changelog-part-002)

Starting in Cargo 1.74, merged configuration arrays place entries from higher-precedence configuration after entries from lower-precedence configuration. This matters when the order of flags is significant.

### Creating workspace packages (cargo-changelog-part-002)

Cargo 1.75 can add a package created by `cargo new` to the enclosing workspace's `members` list. Both `cargo new` and `cargo init` can set up inheritance from `[workspace.package]` and `[workspace.lints]`.

### Default workspace package selection (cargo-changelog-part-002)

In a workspace with a root package, include `"."` in `workspace.default-members` to select the root package by default. Cargo 1.71 adds `workspace_default_members` to `cargo metadata` so tools can read the default selection as package IDs.

### Explicit configuration files override the environment (cargo-changelog-part-002)

Cargo 1.66 gives a file passed with `cargo --config <file>` precedence over Cargo configuration environment variables such as `CARGO_BUILD_JOBS`.

### Including Cargo configuration files (1.94.0)

Set the top-level `include` key in `.cargo/config.toml` to load additional configuration files. Use `optional = true` to allow a file to be absent.

```toml
include = ["shared.toml", { path = "local.toml", optional = true }]
```

### Initializing a crate in the home directory (cargo-changelog)

Cargo 1.95 rejects `cargo init` in the user’s home directory to prevent a home-level manifest from interfering with discovery. Use a project subdirectory.

### Overriding built-in shortcuts (cargo-changelog-part-003)

Cargo configuration aliases can override the built-in `b`, `c`, `r`, and `t` shortcuts. For example, set `c = "check --all-targets"` under `[alias]`.

### Re-enabling defaults on inherited dependencies (cargo-changelog-part-002)

Starting in Cargo 1.69, a member can enable a dependency's default features even when the workspace disables them. For example, use `widget = { workspace = true, default-features = true }` in the member's `[dependencies]`.

### Relative paths in included configuration (cargo-changelog)

In Cargo 1.97, an `[env]` entry with `relative = true` resolves relative to the configuration file that defines it, even when loaded through `include`. Cargo also normalizes `..` segments in included configuration paths before resolving relative paths.

### Resetting build parallelism (cargo-changelog-part-002)

Cargo 1.72 accepts `build.jobs = "default"` to reset a previously configured job limit to Cargo's automatic choice. For a single invocation, use `cargo build --config 'build.jobs="default"'`.

### Selecting Cargo’s host target (1.91.0)

Use `cargo build --target host-tuple` or set `build.target = "host-tuple"` in Cargo configuration to select the host machine’s target triple.

### Short manifest-path option (cargo-changelog)

Cargo 1.97 adds `-m` as a shorthand for `--manifest-path`. For example, run `cargo check -m crates/app/Cargo.toml`.

### TOML 1.1 in Cargo (1.94.0)

Cargo accepts multiline inline tables with trailing commas, `\xHH` and `\e` escapes, and times with omitted seconds. Using the new syntax in `Cargo.toml` requires Cargo 1.94 or later for development, and publishing rewrites the manifest for older parsers.

```toml
[dependencies]
serde = {
    version = "1.0",
    features = ["derive"],
}
```

### Trailing Cargo flags take precedence (1.85.0)

Compiler flags passed after `cargo rustc --` now take precedence over conflicting flags supplied earlier by Cargo.

## Dependency resolution and lockfiles

### Cargo lockfile location (1.97.0)

`resolver.lockfile-path` lets Cargo resolve dependencies using a lockfile outside the workspace, including when the sources are read-only.

```toml
# .cargo/config.toml
[resolver]
lockfile-path = "/tmp/my-project/Cargo.lock"
```

### Local packages in `cargo info` (cargo-changelog)

Cargo 1.94 makes `cargo info` prefer the local package if no registry is specified. Pass `--registry` when you need to inspect a registry’s copy.

### Lockfile format compatibility (cargo-changelog)

Cargo 1.78 can read lockfile format 4, and Cargo 1.83 starts using it by default when creating or updating lockfiles. Set `package.rust-version` to the project’s actual minimum supported version so Cargo can select an older format for toolchains that need it.

### Lockfile format selection in Cargo 1.41 (cargo-changelog-part-003)

Cargo 1.41 used its merge-friendlier format for newly generated `Cargo.lock` files and retained the older format when updating an existing lockfile in that format.

### Lockfile overrides and installation (cargo-changelog)

The experimental `--lockfile-path` switch was removed in the Cargo 1.95 release cycle. `cargo install` ignores the `resolver.lockfile-path` setting as of the Cargo 1.96 release cycle.

### Lockfile resolution by publication time (cargo-changelog)

Nightly Cargo 1.93 adds `cargo generate-lockfile --publish-time <timestamp>` to exclude crate versions published after a cutoff. The cutoff depends on publication timestamps in the registry index.

### Minimum publish age for Cargo dependencies (2026-11-rust-release-notes)

Set `registry.global-min-publish-age` in `.cargo/config.toml` to hold back newly published versions during dependency resolution. The setting applies to versions with registry publication timestamps, and `cargo install` bypasses it for both the installed crate and its dependencies.

```toml
[registry]
global-min-publish-age = "3 days"
```

For a one-off override, allow the newer version during a precise update. Cargo records the selected version in `Cargo.lock` until it is re-resolved.

```sh
CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow cargo update clap --precise 4.6.9
```

### Partial versions in package selectors (cargo-changelog-part-002)

Cargo 1.74 accepts an incomplete version in a package selector when it identifies a single package. For example, `cargo update -p widget@1.2` works when exactly one resolved version of `widget` matches `1.2`.

### Patching a named registry (cargo-changelog-part-003)

A manifest can use a configured registry name as a `[patch]` key. For a registry named `internal`, a patch can use a local checkout.

```toml
[patch.internal]
widget = { path = "../widget" }
```

### Selecting a yanked dependency (cargo-changelog)

Since Cargo 1.80, `cargo update -p widget --precise 1.2.3` can explicitly select a yanked release and record it in `Cargo.lock`.

### Workspace feature unification (cargo-changelog)

Nightly `-Zfeature-unification` enables `resolver.feature-unification` in Cargo configuration. Per-package mode is available as of the Cargo 1.90 release cycle. Set `feature-unification = "package"` under `[resolver]` to resolve each selected package’s features separately.

### Workspace lockfiles during packaging (cargo-changelog-part-002)

Cargo 1.68 uses the workspace's `Cargo.lock` when resolving dependencies for both `cargo package` and `cargo publish`. A package built from a workspace can therefore pick up the versions already locked there.

## Build scripts, compiler wrappers, and artifact paths

### Artifact output directory (cargo-changelog)

Cargo 1.95 removes the old nightly `--out-dir` alias. Use `cargo +nightly build -Z unstable-options --artifact-dir dist` to copy final artifacts to `dist`.

### Build directory in Cargo metadata (cargo-changelog)

The JSON from `cargo metadata` includes a `build_directory` field for the intermediate build directory. Use it when locating intermediate artifacts, since `target_directory` identifies the final output directory.

### Build script output directory in JSON messages (cargo-changelog-part-003)

With `cargo build --message-format=json`, the `build-script-executed` message includes the build script's `OUT_DIR` as `out_dir`. Tools can use this path to locate generated files.

### Cargo binary paths at test runtime (1.94.0)

Cargo exposes `CARGO_BIN_EXE_<name>` in an integration test's runtime environment. For a binary target named `my-tool`, read its path with `std::env::var_os("CARGO_BIN_EXE_my-tool")`.

### Cargo executable overrides in child processes (cargo-changelog-part-002)

Since Cargo 1.67, a preexisting `CARGO` environment variable is forwarded to build scripts and external Cargo subcommands. A wrapper can use it to specify the command that those children should use to invoke Cargo again.

### Cargo intermediate artifact paths (2026-11-rust-release-notes)

Cargo’s build directory now groups intermediate artifacts by build step and puts the build-configuration hash in the parent directory. Builds and tests that hard-code intermediate artifact paths may need updating.

### Cargo passes enabled features to build scripts (1.85.0)

Read `CARGO_CFG_FEATURE` in `build.rs` for a comma-separated list of enabled feature names.

### Cargo script configuration and lockfiles (cargo-changelog)

Starting in the Cargo 1.95 release cycle, `-Zscript` loads Cargo configuration relative to the script and uses a script-specific lockfile independent of `build.build-dir`. The unreleased changelog also records that Cargo writes an edition whenever it mutates a script’s manifest.

### Cargo’s intermediate build directory (1.91.0)

Set `build.build-dir` to choose where Cargo stores intermediate build artifacts. With this setting, use `cargo package` when you need the `.crate` tarball as a final artifact.

```toml
[build]
build-dir = "build-cache"
```

### Compact linker flags from build scripts (cargo-changelog-part-003)

A build script can emit compact `-L` and `-l` arguments with `println!("cargo:rustc-flags=-Lnative=/opt/widget/lib -lwidget");`.

### Compiler discovery inherits Cargo settings (cargo-changelog)

From Cargo 1.79, the initial `rustc -vV` probe uses `RUSTC_WRAPPER`, `RUSTC_WORKSPACE_WRAPPER`, and values from Cargo’s `[env]` table. From Cargo 1.96, that probe also gets the `CARGO` environment variable.

### Debug assertions in Cargo build scripts (1.93.0)

Cargo now sets `CARGO_CFG_DEBUG_ASSERTIONS` according to the build profile. Test for it with `std::env::var_os("CARGO_CFG_DEBUG_ASSERTIONS").is_some()`. Update an affected `static-init` dependency if versions 1.0.1–1.0.3 fail with an unresolved `parking_lot` error.

### Host build runner (cargo-changelog)

Cargo 1.95 adds `host.runner` under nightly `-Zhost-config` to wrap programs executed for host build targets, such as build scripts.

### Host-specific Rust flags (cargo-changelog-part-002)

On nightly, use `-Ztarget-applies-to-host -Zhost-config` with the top-level Cargo config setting `target-applies-to-host = false` to keep target settings from applying to host builds. Specify host flags under `[host]`, for example `rustflags = ["--cfg", "host_build"]`.

### macOS dynamic library search paths (cargo-changelog-part-003)

For child processes on macOS, Cargo adds library search paths to `DYLD_FALLBACK_LIBRARY_PATH`. Cargo adds the default fallback paths only when that variable is unset.

### Metadata from any build script (cargo-changelog)

Nightly Cargo 1.94 adds `-Zany-build-script-metadata`, which lets a crate without `package.links` send metadata to dependents. For example, `println!("cargo::metadata=HEADER_PATH=include/widget.h");` in a crate named `widget` exposes `CARGO_DEP_WIDGET_HEADER_PATH` to its dependents’ build scripts.

### Output directories for multiple build scripts (cargo-changelog)

Under nightly `multiple-build-scripts`, Cargo 1.92 exposes each script’s output directory as `<script-name>_OUT_DIR`. Use the script-specific variable when consuming output from another build script.

### Package artifacts after publishing (1.93.0)

With `build.build-dir` unset, `cargo publish` now treats the `.crate` file as an intermediate artifact. Run `cargo package` to keep the tarball.

### Profile-level path trimming (cargo-changelog-part-002)

With `cargo +nightly build -Ztrim-paths --release`, a Cargo profile can control which build paths appear in the resulting binary. For example, set `trim-paths = "object"` under `[profile.release]` in `Cargo.toml`.

### Response files in compiler invocations (cargo-changelog-part-002)

Cargo 1.62 can pass rustc an `@file` argument when the compiler command line exceeds the operating system's limit. Compiler wrappers that interpret arguments should handle this form.

### SBOM precursor files (cargo-changelog)

Nightly Cargo can write an SBOM precursor alongside each compiled artifact. Enable it for one build with `cargo +nightly build -Zsbom --config build.sbom=true`.

## Packaging, publishing, and registry APIs

### Cargo login deprecates positional tokens (1.86.0)

Run `cargo login` and supply the token at its prompt. Passing the token as a positional argument is deprecated.

### Cargo workspace publishing (1.90.0)

Cargo publishes workspace crates in dependency order and verifies the build against the full set of packages, including during a dry run. A failed upload can leave earlier crates published.

```sh
cargo publish --workspace --dry-run
cargo publish --workspace
```

### Empty directories during package verification (cargo-changelog-part-003)

`cargo package` rejects build scripts that create empty directories in the unpacked package during verification. Create generated directories under `OUT_DIR`.

### Excluding `Cargo.lock` from packaged crates (1.87.0)

Run `cargo package --exclude-lockfile` to build a crate archive without `Cargo.lock`.

### Explicit package file lists (cargo-changelog)

An explicit `package.include` list takes control of file selection for `cargo package`. Cargo disregards both repository and global Git ignore rules in this case.

### Git dependencies with an alternate registry (1.96.0)

Cargo can use a Git dependency locally and substitute the corresponding version from a configured alternate registry when publishing.

```toml
[dependencies]
widget = { version = "1.2", git = "https://example.com/widget.git", registry = "company" }
```

### Git submodules in package archives (cargo-changelog-part-003)

`cargo package` and `cargo publish` can include a Git submodule's files through a symbolic link to the submodule. Publishing checks Git submodules for uncommitted changes.

### Including a license file in a crate archive (cargo-changelog-part-002)

Cargo automatically includes the file named by `package.license-file` when publishing, even if it is outside the package root or absent from `package.include`. This allows workspace crates to reference a shared license file.

### Listing package contents without registry verification (cargo-changelog)

In Cargo 1.94, `cargo package --list` skips registry verification, so inspecting the file list does not require that check to pass.

### Publication times in registry indexes (1.94.0)

A registry index record can now carry the stabilized `pubtime` field for the publication time of that version. Index readers should handle missing timestamps while older records are backfilled.

### Publish token deprecation (cargo-changelog)

Cargo 1.92 soft-deprecates `cargo publish --token`. Use `cargo login` with the registry’s credential provider for publishing credentials.

### Registry API commands with source replacement (cargo-changelog-part-002)

Since Cargo 1.66, replacing the crates.io source requires an explicit `--registry <name>` for API operations such as publishing. The registry named in `replace-with` can come from `[registries]`, and the default crates.io token in `registry.token` is reserved for crates.io.

### Registry download URL templates (cargo-changelog-part-002)

A registry index's `config.json` can use `{prefix}` or `{lowerprefix}` in its `dl` template to shard files by crate name, and `{sha256-checksum}` to include the crate checksum. For example, set `"dl": "https://crates.example/download/{lowerprefix}/{crate}/{version}/{sha256-checksum}"`.

### Registry publish requests (cargo-changelog)

Since Cargo 1.96, the publish API request carries `Content-Type: application/octet-stream`. For an alternate registry, use an `api` URL without a trailing slash in the index’s `config.json`.

### VCS information with dirty packages (cargo-changelog)

Since Cargo 1.81, `cargo package --allow-dirty` still includes `.cargo_vcs_info.json` when Cargo can generate it. Tooling that reads the archive should allow this file in packages built from dirty worktrees.

## Networking, authentication, caches, and vendoring

### Authentication for private registries (cargo-changelog-part-002)

Cargo 1.74 requires a configured credential provider for authenticated alternate registries. A registry can set `"auth-required": true` in its index's `config.json` to require credentials for sparse index access, crate downloads, and searches, and a client can set `credential-provider = "cargo:token"` under `[registries.internal]` to use Cargo's token provider for that registry.

### Automatic Cargo cache cleanup (1.88.0)

Cargo now removes unused entries from its home cache after three months for network downloads and one month for files obtained locally. Both `--offline` and `--frozen` skip cleanup. Cargo versions before 1.78 do not record cache accesses, so set the following if those versions must keep entries they alone use.

```toml
cache.auto-clean-frequency = "never"
```

### CA certificates for Cargo HTTPS proxies (1.90.0)

Set `http.proxy-cainfo` to the path of a CA certificate bundle used to verify the HTTPS proxy.

```toml
[http]
proxy-cainfo = "/etc/ssl/certs/company-proxy.pem"
```

### Cache permissions across upgrades (cargo-changelog-part-002)

Cargo 1.71.1 respects the process umask when extracting crate archives. It also purges older caches when it accesses them, which can require repopulating a dependency cache after an upgrade.

### Cargo archive security fixes (1.94.0)

Cargo 1.94.1 includes tar 0.4.45 with fixes for CVE-2026-33055 and CVE-2026-33056 relevant to users of alternate registries.

### Cargo certificate validation on FreeBSD (1.94.0)

Upgrade to 1.94.1 if Cargo 1.94.0 fails certificate validation on FreeBSD. The patch restores the earlier curl-sys version, 0.4.83.

### Cargo fixes for third-party registries (1.96.0)

Cargo 1.96.0 fixes CVE-2026-5222, which concerns authentication with normalized registry URLs, and CVE-2026-5223, which concerns extracting crate archives with symlinks. Both affect only third-party registries.

### Cargo target-directory locks on illumos (1.91.0)

Upgrade to 1.91.1 to restore Cargo’s target-directory locking on illumos. Rust 1.91.0’s `File::lock` always reports `Unsupported` there.

### Dependency cache paths after upgrading (cargo-changelog)

Cargo 1.85 changes the hashes in registry and Git dependency cache paths. Expect registry indexes and crate archives to be downloaded again and Git dependencies to be cloned again when switching to the new cache paths.

### Dotfiles in vendored sources (cargo-changelog-part-003)

`cargo vendor` preserves dotfiles in the destination directory when it cleans out old vendored content.

### OpenSSL requirement on 32-bit hosts (cargo-changelog)

Cargo 1.87 switches to OpenSSL 3. On 32-bit platforms, Cargo from the official Rust distribution now requires `libatomic`.

### Revoked SSH host keys (cargo-changelog-part-002)

Cargo's built-in SSH client recognizes the `@revoked` marker in known-hosts entries. It rejects a matching revoked key even if a system known-hosts entry trusts the key.

### Skipping submodules in Git dependencies (cargo-changelog-part-002)

Cargo 1.63 honors `update = none` in a Git dependency's `.gitmodules`. Set it in the relevant submodule section to keep Cargo from fetching that submodule.

### SSH known-host patterns (cargo-changelog)

Cargo 1.89 adds `*` and `?` pattern matching for SSH known-host entries. Cargo 1.95 also corrects parsing of negated patterns in `net.known_hosts`.

### TLS versions for Cargo HTTP requests (cargo-changelog-part-003)

Set `http.ssl-version` in Cargo configuration to request a TLS version or to bound the versions Cargo can negotiate.

```toml
[http]
ssl-version = { min = "tlsv1.2", max = "tlsv1.3" }
```

### Vendoring multiple revisions of one repository (cargo-changelog-part-002)

Cargo 1.68 emits a separate source replacement entry for each revision when `cargo vendor` encounters multiple revisions of the same Git repository. Keep the revision-specific entries when copying the generated configuration.

## Cleanup, reports, metadata, and terminal output

### Build analysis and timing reports (cargo-changelog)

Nightly `-Zbuild-analysis` records timing and rebuild reasons in JSON Lines under `~/.cargo/log/` by default, with a file per invocation. Cargo 1.94 removes experimental `--timings=<FMT>` values and adds `cargo report sessions` to list sessions, `cargo report rebuilds` to inspect rebuild reasons, and `cargo report timings` to replay timings as HTML.

### Build-plan removal (cargo-changelog)

Cargo 1.93 removes the nightly `build-plan` feature. Use `--unit-graph` for the build unit graph or `-Zbuild-analysis` for recorded build events.

### Cargo clean target directory validation (1.97.0)

`cargo clean --target-dir` now checks that the specified path looks like a Cargo target directory and errors if validation fails.

### Clean target selection (cargo-changelog)

With Cargo 1.97, `cargo clean` honors the configured `build.target`. An explicitly supplied `--target-dir` that does not exist is now a successful no-op.

### Clickable links in terminal output (cargo-changelog-part-002)

Cargo 1.75 emits clickable links to documentation and timing reports on supported terminals. Set `term.hyperlinks = false` in Cargo configuration to disable them.

### Combining Cargo message formats (cargo-changelog-part-003)

Use a comma-separated `--message-format` value or repeat the option. For example, `cargo check --message-format=json,json-diagnostic-rendered-ansi` keeps ANSI color escapes in rustc's rendered diagnostics inside the JSON messages.

### Long placeholders in Cargo dependency trees (1.93.0)

`cargo tree --format '{p} {license}'` can use the long placeholder `{license}` for the package license.

### Metadata entries for dependencies without a library (cargo-changelog-part-003)

`cargo metadata` can omit a dependency without a library from `resolve.nodes[].deps`. Tools that handled a `null` placeholder in older output must also handle an absent entry.

### Package IDs in Cargo tooling (cargo-changelog)

Cargo 1.77 stabilizes the Package ID Spec format in `cargo metadata` and JSON messages from `--message-format=json`. When parsing or passing IDs, support explicit sources and Git ref queries, as in `git+https://example.com/widget.git?branch=dev#widget@1.2.3`.

### Public dependencies in `cargo tree` (cargo-changelog)

As of the Cargo 1.92 release cycle, use `cargo tree --edges public` with nightly `-Zpublic-dependency`. This replaces the earlier `--depth public` syntax.

### Terminal progress integration (cargo-changelog)

Cargo 1.87 adds the `term.progress.term-integration` setting for emitting `OSC 9;4` progress updates to terminal emulators. Detection includes Ghostty starting in 1.92 and Ptyxis starting in 1.96.

### Workspace cleanup (1.93.0)

Use `cargo clean --workspace` to limit cleanup to build artifacts for workspace members.

### Workspace-only dependency trees (cargo-changelog)

Cargo 1.85 adds `cargo tree --depth workspace` to show only workspace members in a dependency tree.

## Cargo lint configuration

### Nightly Cargo lints (cargo-changelog)

With `-Zcargo-lints`, Cargo 1.96 adds `unused_dependencies`, and Cargo 1.97 skips dependencies that are also transitive when reporting them. Cargo 1.97 also adds deny-by-default `text_direction_codepoint` lints, and the unreleased changelog adds the `cargo::default` group.

### Stable Cargo lint for unused dependencies (2026-11-rust-release-notes)

`cargo::unused_dependencies` now warns by default on stable Cargo and is configurable in `Cargo.toml`. Cargo reports it only when the invocation builds every target that could use the dependency entry, and it skips development dependencies.

```toml
[lints.cargo]
unused_dependencies = "deny"
```

## Installing and uninstalling packages

### Binaries removed during install upgrades (cargo-changelog-part-003)

When `cargo install` upgrades an installed package, Cargo removes previously installed binaries that the new release no longer provides.

### Installing with a missing lockfile (cargo-changelog-part-002)

Since Cargo 1.51, `cargo install --locked` warns when the source has no `Cargo.lock` and can continue by resolving dependencies. A warning about the missing file means the install did not use a locked dependency set.

### Relative install roots (cargo-changelog)

Cargo 1.93 deprecates the working-directory interpretation of a relative `install.root` without a trailing slash. Use an absolute root when the destination must stay fixed across working directories and Cargo versions.

### Uninstalling from a package directory (cargo-changelog-part-003)

Run `cargo uninstall` with no package argument from inside the package's source directory to uninstall that package.
