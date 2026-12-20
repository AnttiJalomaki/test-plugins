# Cargo

- [Configuration and manifests](#configuration-and-manifests)
- [Package selection and dependency inspection](#package-selection-and-dependency-inspection)
- [Dependency resolution and lockfiles](#dependency-resolution-and-lockfiles)
- [Packaging, publishing, and registries](#packaging-publishing-and-registries)
- [Build scripts and host configuration](#build-scripts-and-host-configuration)
- [Build directories, profiles, and cleanup](#build-directories-profiles-and-cleanup)
- [Diagnostics, lints, and analysis](#diagnostics-lints-and-analysis)

## Configuration and manifests

- [Workspace migration and dependencies in Rust 2024](edition-2024.md#workspace-migration-and-dependencies)
- [Manifest path shorthand](../SKILL.md#manifest-path-shorthand)

### Resetting build parallelism in configuration
Version boundary: Added in 1.72.0

Set `build.jobs` to `"default"` to reset a previously configured job count to Cargo’s default.

```toml
[build]
jobs = "default"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Precedence of explicit Cargo config files
Version boundary: Changed in 1.66.0

Settings loaded from a file passed with `cargo --config <file>` take precedence over corresponding environment variables.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Raw identifiers in Cargo cfg expressions
Version boundary: Changed in 1.85.0

Cargo accepts raw identifiers in `cfg` expressions, as in `cfg(r#async)`. Unescaped keywords in those expressions trigger a future-incompatibility warning.

Source: <https://releases.rs/docs/1.85.0/#cargo>

### Higher precedence for trailing Cargo flags
Version boundary: Changed in 1.85.0

Cargo gives trailing flags higher precedence when they conflict with earlier flags.

Source: <https://releases.rs/docs/1.85.0/#cargo>

### Cargo merges program settings as a unit
Version boundary: Changed in 1.86.0

When merging configuration keys that specify a program path and its arguments, Cargo replaces the entire value with the higher-precedence setting.

Source: <https://releases.rs/docs/1.86.0/>

### Including files in Cargo configuration
Version boundary: Added in 1.94.0

The top-level `include` key in `.cargo/config.toml` can list path strings or tables with a `path` field. Set `optional = true` on a table entry if that file may be absent.

```toml
include = [
    { path = "shared.toml" },
    { path = "local.toml", optional = true },
]
```

Source: <https://blog.rust-lang.org/2026/03/05/Rust-1.94.0/>

### TOML 1.1 in Cargo
Version boundary: Changed in 1.94.0

Cargo accepts TOML 1.1 in manifests and configuration, including multiline inline tables with trailing commas, the `\xHH` and `\e` string escapes, and times with omitted seconds (read as zero). Using these features in `Cargo.toml` raises the development MSRV and may require third-party parser updates, and Cargo rewrites the manifest on publish to keep it compatible with older parsers.

```toml
[dependencies]
serde = {
    version = "1.0",
    features = ["derive"],
}
```

Source: <https://blog.rust-lang.org/2026/03/05/Rust-1.94.0/>

### Relative Cargo install roots
Version boundary: Deprecated in 1.93.0

A relative `install.root` with no trailing slash still resolves from the working directory in this release and now triggers a deprecation warning. Cargo plans to resolve it relative to the config file in a future release.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Initializing a package in the home directory
Version boundary: Changed in 1.95.0

`cargo init` rejects the home directory because a manifest there interferes with Cargo’s manifest discovery.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Relative environment paths in included configuration
Version boundary: Changed in 1.97.0

When Cargo merges `[env]` entries through `include`, it uses the config file that supplied each entry to resolve its relative path.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Overriding built-in command aliases
Version boundary: unversioned, documented as of 2026-12-20

Cargo configuration can override the built-in aliases `b`, `r`, `t`, and `c`. This makes `cargo c` check all targets.

```toml
[alias]
c = "check --all-targets"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Package selection and dependency inspection

### Partial versions in package selectors
Version boundary: Added in 1.74.0

Flags such as `--package` accept an incomplete package version when the selection is unambiguous. For example, `cargo check --package widget@1.2` works when only one matching version of `widget` can be selected.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Combining `--features` with `--all-features`
Version boundary: Changed in 1.60.0

Cargo honors explicit `--features` selections alongside `--all-features`, so the same command can enable features from other packages. For an `app` package that depends on `serde`, use `cargo build -p app --all-features --features serde/derive`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Workspace-only dependency trees
Version boundary: Added in 1.85.0

Use `cargo tree --depth workspace` to show only dependencies that are workspace members.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Missing Cargo package with workspace selection
Version boundary: Changed in 1.86.0

When given both `--workspace` and `--package`, Cargo now errors if the requested package is missing.

Source: <https://releases.rs/docs/1.86.0/>

### Filtering the dependency tree to public dependencies
Version boundary: Changed in 1.92.0

With unstable `-Zpublic-dependency`, the public dependency filter moved from `--depth public` to `--edges public`. Use `cargo +nightly -Zpublic-dependency tree --edges public`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Local package inspection with `cargo info`
Version boundary: Changed in 1.94.0

`cargo info` defaults to inspecting the local package when no registry is explicitly specified.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Target filtering for Cargo metadata
Version boundary: unversioned, documented as of 2026-12-20

Use `cargo metadata --filter-platform x86_64-unknown-linux-gnu` to limit the resolved dependency graph to packages included for that target triple.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Metadata edges for dependencies without a library
Version boundary: unversioned, documented as of 2026-12-20

Cargo omits dependencies without a library from `resolve.nodes[].deps` in `cargo metadata` output.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Source-qualified Cargo package IDs
Version boundary: unversioned, documented as of 2026-12-21

Cargo package ID specs accept `git+` and `path+` schemes and Git ref queries such as `?branch=dev` and `?tag=1.69.0`. For a matching dependency, use a selector such as `cargo pkgid 'git+https://example.com/widget.git?branch=dev#widget'`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Dependency resolution and lockfiles

### Missing lockfile with `cargo install --locked`
Version boundary: Changed in 1.51.0

`cargo install --locked` emits a warning if it cannot find `Cargo.lock`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Skipping submodules in Git dependencies
Version boundary: Changed in 1.63.0

Cargo skips fetching a Git dependency’s submodule when the dependency’s `.gitmodules` sets `update = none` for that submodule.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Lockfile resolution with a publication cutoff
Version boundary: Added in 1.93.0

The unstable `--publish-time` option on `cargo generate-lockfile` excludes package versions published after the supplied time. The cutoff relies on the registry index supplying `pubtime`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Publication times in Cargo registry indexes
Version boundary: Added in 1.94.0

The stable registry index field `pubtime` records when a crate version was published for future time-based dependency resolution. The field may be absent during the crates.io backfill, which happens gradually as new versions are published.

Source: <https://releases.rs/docs/1.94.0/>

### Git dependencies with an alternate registry
Version boundary: Added in 1.96.0

A dependency may specify both `git` and an alternate `registry`. Cargo uses the Git source locally and the registry version when the package is published.

```toml
[dependencies]
widget = { version = "1", git = "https://example.com/widget.git", registry = "internal" }
```

Source: <https://releases.rs/docs/1.96.0/>

### Cargo lockfile path
Version boundary: Added in 1.97.0

Set `resolver.lockfile-path` in Cargo configuration to select the lockfile used for dependency resolution. This lets a build use a lockfile outside a read-only source tree.

```toml
# .cargo/config.toml
[resolver]
lockfile-path = "/tmp/build/Cargo.lock"
```

Source: <https://releases.rs/docs/1.97.0/>

### Cargo dependency cooldowns
Version boundary: Added in 1.100.0

Set `registry.global-min-publish-age` in `.cargo/config.toml` to opt in to skipping versions newer than the configured age during dependency resolution. Versions without a registry `pubtime` are never held back, and `cargo install` ignores the setting for both the installed crate and its dependencies.

```toml
[registry]
global-min-publish-age = "3 days"
```

Use `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow cargo update clap --precise 4.6.9` to override the check for one update. Cargo keeps the selected version in `Cargo.lock` until a later update re-resolves it.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

### Dotfiles in the vendor directory
Version boundary: unversioned, documented as of 2026-12-20

`cargo vendor` preserves files whose names begin with `.` in the vendor directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo's unstable breaking dependency updates removed
Version boundary: unversioned, documented as of 2026-12-21

Cargo removed the experimental `--breaking` option from `cargo update`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Minimum publish age with an explicit cutoff
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Zmin-publish-age`, Cargo measures the minimum publish age relative to `--publish-time` when supplied. Cargo removed support for the experimental `registry.min-publish-age` key.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Git CLI fetch behavior
Version boundary: unversioned, documented as of 2026-12-21

With `net.git-fetch-with-cli` enabled, Cargo avoids using Git's `core.fsmonitor` setting and hides Git fetch output unless progress is being shown.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Packaging, publishing, and registries

### Listing package files despite validation errors
Version boundary: Changed in 1.44.0

`cargo package --list` can list the package’s files even if dependencies are missing or `Cargo.lock` generation fails.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Publishing with one allowed registry
Version boundary: Changed in 1.47.0

If a package’s manifest names exactly one allowed registry, such as `publish = ["internal"]`, `cargo publish` uses that registry when `--registry` is omitted.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Workspace resolver in published packages
Version boundary: Changed in 1.64.0

Published packages carry the workspace’s resolver setting so that the package uses the same resolver when built outside its workspace.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Registry API calls with crates.io source replacement
Version boundary: Changed in 1.66.0

If the crates.io source is replaced, registry API operations require `--registry <NAME>`, and publishing to source-replaced crates.io with the crates.io `registry.token` is disallowed. The `replace-with` key can refer to an alternative registry defined in `[registries]`.

```toml
[source.crates-io]
replace-with = "internal"

[registries.internal]
index = "https://example.com/index"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Workspace lockfiles during packaging
Version boundary: Changed in 1.68.0

`cargo package` and `cargo publish` respect the workspace’s `Cargo.lock` when packaging a member.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Positional token in cargo login
Version boundary: Deprecated in 1.86.0

The positional token argument in `cargo login` is deprecated because it can expose the token in shell history.

Source: <https://releases.rs/docs/1.86.0/>

### Omitting the lockfile from a Cargo package
Version boundary: Added in 1.87.0

Use `cargo package --exclude-lockfile` to leave `Cargo.lock` out of the generated package.

Source: <https://releases.rs/docs/1.87.0/>

### Cargo workspace publishing
Version boundary: Added in 1.90.0

`cargo publish --workspace` publishes crates in dependency order. Cargo verifies the selected crates together as if they were already published, including during dry runs, and network or server failures can leave a workspace partially published.

Source: <https://blog.rust-lang.org/2025/09/18/Rust-1.90.0/>

### Cargo proxy certificate configuration
Version boundary: Added in 1.90.0

Set `http.proxy-cainfo` in Cargo's configuration to use a CA certificate file for the proxy.

```toml
[http]
proxy-cainfo = "/path/to/proxy-ca.pem"
```

Source: <https://releases.rs/docs/1.90.0/>

### Tarballs from cargo publish
Version boundary: Changed in 1.93.0

`cargo publish` now also omits the final `.crate` artifact when `build.build-dir` is unset.

Source: <https://releases.rs/docs/1.93.0/>

### Publishing with unversioned development dependencies
Version boundary: unversioned, documented as of 2026-12-20

`cargo publish` accepts `git` or `path` dev-dependencies without a `version` key and removes those entries from the manifest before uploading the package.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Empty directories during package verification
Version boundary: unversioned, documented as of 2026-12-20

`cargo package` treats an empty directory created by a build script in the unpacked package as a source modification during verification.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Build scripts and host configuration

### Forwarding an existing `CARGO` value
Version boundary: Changed in 1.67.0

If `CARGO` is already set in the environment, Cargo reuses that value and forwards it to external subcommands and build scripts.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Feature cfgs in Cargo build scripts
Version boundary: Changed in 1.85.0

Cargo now passes `CARGO_CFG_FEATURE` to build scripts, making the crate's feature cfg values available there.

Source: <https://releases.rs/docs/1.85.0/#cargo>

### Selecting Cargo’s host target
Version boundary: Added in 1.91.0

Cargo substitutes the host machine’s target triple for the literal `host-tuple` in `cargo build --target host-tuple` or `build.target = "host-tuple"` in Cargo config.

Source: <https://releases.rs/docs/1.91.0/>

### Output directories for multiple build scripts
Version boundary: Changed in 1.92.0

Cargo’s unstable `multiple-build-scripts` feature exposes each script’s output directory as `<script-name>_OUT_DIR`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Debug assertions in Cargo build scripts
Version boundary: Changed in 1.93.0

Cargo now sets `CARGO_CFG_DEBUG_ASSERTIONS` in build scripts when the profile enables debug assertions. Crates depending on `static-init` 1.0.1 through 1.0.3 fail to compile with an unresolved `parking_lot` error in the newly affected configurations.

Source: <https://releases.rs/docs/1.93.0/>

### Metadata from any build script
Version boundary: Added in 1.94.0

With unstable `-Zany-build-script-metadata`, any build script can emit `cargo::metadata=KEY=VALUE`. Cargo exposes the value to dependents via `CARGO_DEP_<name>_<key>`.

```rust
fn main() {
    println!("cargo::metadata=INCLUDE=/opt/native/include");
}
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Host runner configuration
Version boundary: Added in 1.95.0

With unstable `-Zhost-config`, `host.runner` configures a wrapper for executions of host build targets.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Dynamic library search path on Haiku
Version boundary: unversioned, documented as of 2026-12-21

On Haiku, Cargo uses `LIBRARY_PATH` as the dynamic library search path environment variable.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Target cfg configuration for host artifacts
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Zhost-config`, Cargo skips `[target.'cfg(...)']` settings for host artifacts.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Build directories, profiles, and cleanup

### Automatic Cargo cache cleaning
Version boundary: Added in 1.88.0

Cargo now cleans its home-directory cache automatically, removing network downloads after three months without access and locally obtained files after one month, except when run with `--offline` or `--frozen`. Cargo versions before 1.78 do not track access, so you can set `cache.auto-clean-frequency = "never"` in Cargo's configuration to retain files used only by those versions.

Source: <https://blog.rust-lang.org/2025/06/26/Rust-1.88.0/>

### Cargo directory for intermediate artifacts
Version boundary: Added in 1.91.0

Set `build.build-dir = "build-cache"` in Cargo config to choose where Cargo and rustc store intermediate artifacts. With this setting, `cargo publish` treats `.crate` tarballs as intermediate artifacts, so use `cargo package` to keep them as final artifacts.

Source: <https://releases.rs/docs/1.91.0/>

### Cleaning workspace members
Version boundary: Added in 1.93.0

Use `cargo clean --workspace` to remove build artifacts for the workspace members.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Removal of `--out-dir`
Version boundary: Removed in 1.95.0

Build commands that used the deprecated unstable `--out-dir` flag must use the unstable `--artifact-dir` spelling, as in `cargo +nightly build -Z unstable-options --artifact-dir dist`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Validation of `cargo clean --target-dir`
Version boundary: Changed in 1.97.0

`cargo clean` now errors if the directory passed to `--target-dir` does not look like a Cargo target directory.

Source: <https://releases.rs/docs/1.97.0/>

### Cargo's intermediate build directory layout
Version boundary: Changed in 1.100.0

Cargo now groups `build-dir` content by build step and puts the build-configuration hash in the parent directory name. Build processes and tests that depend on the old layout may break.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

### Built-in Cargo debug profile
Version boundary: unversioned, documented as of 2026-12-21

`cargo build --profile debug` selects the new built-in `debug` profile, which currently has the same settings as `dev`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Incremental compilation in CI
Version boundary: unversioned, documented as of 2026-12-21

Cargo uses the `CI` environment variable to detect CI and disables incremental compilation by default in that environment.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Metadata embedding on nightly Cargo
Version boundary: unversioned, documented as of 2026-12-21

Nightly Cargo defaults to `-Zembed-metadata=no`. This spelling replaces `-Zno-embed-metadata`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Reverse path mappings for final artifacts
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Ztrim-paths`, Cargo emits unremap files for final artifacts. In the new build directory layout, `cargo clean -p` also removes the package's unremap file.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Diagnostics, lints, and analysis

- [Cargo fix target selection](../SKILL.md#cargo-fix-target-selection)

### Removal of Cargo’s build plan
Version boundary: Removed in 1.93.0

Cargo removed the unstable `--build-plan` feature. The changelog points to Cargo plumbing commands, `--unit-graph`, and `-Zbuild-analysis` structured logs as potential alternatives.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Removal of explicit timing formats
Version boundary: Removed in 1.94.0

Cargo removed `--timings=<FMT>` and recommends unstable `-Zbuild-analysis` logging for machine-readable timing data. It writes one JSONL log per invocation under `~/.cargo/log/`, and its unstable `cargo report sessions`, `cargo report rebuilds`, and `cargo report timings` commands list session IDs, analyze rebuild reasons, and replay HTML timing reports, respectively.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo warning policy
Version boundary: Added in 1.97.0

Cargo’s `build.warnings` controls lint warnings from local packages. Set it to `allow` to hide them, `warn` to display them without failing the build (the default), or `deny` to fail the build. Changing the setting preserves the build cache.

```sh
CARGO_BUILD_WARNINGS=deny cargo check --keep-going
```

Source: <https://blog.rust-lang.org/2026/07/09/Rust-1.97.0/>

### Cargo's unused-dependency lint
Version boundary: Added in 1.100.0

`cargo::unused_dependencies` warns by default and can be configured in `Cargo.toml` under `[lints.cargo]`. Cargo reports an unused entry only when it builds every target that could use that entry, and skips unused `[dev-dependencies]`.

```toml
[lints.cargo]
unused_dependencies = "warn"
```

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

### Combining message format options
Version boundary: unversioned, documented as of 2026-12-20

Cargo accepts repeated `--message-format` flags or a comma-separated list. In JSON mode, `json-diagnostic-short` and `json-diagnostic-rendered-ansi` control how rustc renders diagnostics, as in `cargo check --message-format=json,json-diagnostic-rendered-ansi`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Edits retained by `cargo fix --broken-code`
Version boundary: unversioned, documented as of 2026-12-20

If compilation fails after `cargo fix --broken-code` applies fixes, Cargo leaves the edits in place.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Hyphens in Cargo manifest lint names
Version boundary: unversioned, documented as of 2026-12-21

Cargo warns about hyphenated names in the manifest's `[lints]` table. Use underscores, such as `unexpected_cfgs` in place of `unexpected-cfgs`, because a future edition will stop accepting hyphenated names.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### MSRV-aware compiler diagnostics
Version boundary: unversioned, documented as of 2026-12-21

Run `cargo +nightly -Zhint-msrv check` to pass the package's `rust-version` to rustc for MSRV-aware diagnostics. The flag is unstable.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build run identifiers in Cargo analysis logs
Version boundary: unversioned, documented as of 2026-12-21

Cargo's unstable `-Zbuild-analysis` emits a `build-started` JSON message with a `run_id` field.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Unstable Cargo lint names and groups
Version boundary: unversioned, documented as of 2026-12-21

Under `-Zcargo-lints`, Cargo removed the `complexity`, `perf`, and `nursery` groups and the `new_implicit_minimum_version_req` lint. The `redundant_readme` lint is now `manual_readme`, and `blanket_hint_mostly_unused` requires `-Zprofile-hint-mostly-unused`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
