# Packaging, publishing, and registries

## Publishing workspace members

### Multiple-package publication

**Cargo 1.90.0.** Cargo can publish multiple workspace members in one invocation, including members that depend on each other. Cargo uploads packages separately, so a server error can leave some members published.

```console
cargo publish --workspace
cargo publish -p foo -p bar
```

### Selected package membership

Starting with Cargo 1.83, `cargo package -p <member>` packages only the selected members. Name the package in the current directory explicitly if it also belongs in the selection. [#14488](https://github.com/rust-lang/cargo/pull/14488)

### Nightly workspace packaging rules

**Cargo 1.85.0.** With `-Zpackage-workspace`, a workspace publish dry run can run before you bump the package versions.

```console
cargo +nightly publish -Zpackage-workspace --workspace --dry-run
```

**Cargo 1.89.0.** With nightly `-Zpackage-workspace`, packaged manifests retain dev-dependencies that specify a version. Workspace packaging also accepts self-cycles in its dependency graph.

**Cargo 1.89.0.** With nightly `-Zpackage-workspace`, publishing the entire workspace skips members with `publish = false`.

### Versions already in a registry

Cargo 1.83 fails early if the registry already has the selected package version. With `cargo publish --dry-run`, the existing version produces a warning and verification can proceed. [#14448](https://github.com/rust-lang/cargo/pull/14448) [#14742](https://github.com/rust-lang/cargo/pull/14742)

### Versionless development dependencies

A Git or path development dependency can omit `version`. Cargo strips that dependency from the manifest it uploads, so it remains available for local development. [#7333](https://github.com/rust-lang/cargo/pull/7333)

### Git dependencies with alternate registries

**Cargo 1.96.0.** A dependency can use Git for local builds and a named registry in the published manifest. Include a version requirement for the registry dependency.

```toml
[dependencies]
widget = { version = "1.2", git = "https://git.example.com/team/widget", registry = "my-registry" }
```

## Package archives and verification

### Published archives and verification output

**Cargo 1.91.0.** When `build.build-dir` is set, `cargo publish` treats `.crate` archives as intermediate artifacts. Use `cargo package` to keep the archive as a final artifact.

**Cargo 1.93.0.** When `build.build-dir` is unset, `cargo publish` now treats the `.crate` tarball as an intermediate artifact.

**Cargo 1.91.0.** The verification build in `cargo package` now uses the workspace's target directory.

**Cargo 1.93.0.** Cargo marks `target/package` with `CACHEDIR.TAG`, so backup tools that honor that marker can skip packaged archives.

### Lockfiles in package archives

**Cargo 1.86.0.** `cargo package` always includes `Cargo.lock` in the archive, including for library packages.

**Cargo 1.87.0.** Use `cargo package --exclude-lockfile` to skip verification of an existing lockfile during packaging.

### Package file selection and listings

Setting `package.include` makes Cargo bypass both the repository's Git ignore rules and the global Git ignore configuration when selecting package files. [#16890](https://github.com/rust-lang/cargo/pull/16890)

**Cargo 1.87.0.** The unstable `--message-format` option lets `cargo package --list` emit its file listing as JSON on nightly.

**Cargo 1.94.0.** `cargo package --list` now skips registry verification while listing the files that would be packaged.

### Original manifest filename and verification changes

Since Cargo 1.62, publishing fails if the package already contains `Cargo.toml.orig`, the filename Cargo uses for the original manifest in the archive. [#10551](https://github.com/rust-lang/cargo/pull/10551)

Package verification checks the contents of every packaged file. A build script that creates even an empty directory in the packaged source tree can fail verification. [#6740](https://github.com/rust-lang/cargo/pull/6740) [#6973](https://github.com/rust-lang/cargo/pull/6973)

## Version-control checks during packaging

### External files and symlinks

**Cargo 1.85.0.** `cargo package` checks the version-control status of files named by `package.readme` and `package.license-file` even when those files are outside the package root.

**Cargo 1.86.0.** `cargo package` now checks the version-control status of symlinks that point outside the package root.

### Dirty workspace manifests and member files

**Cargo 1.87.0.** The version-control check in `cargo package` now reports a dirty workspace manifest when packaging a member.

**Cargo 1.94.0.** `cargo package` now detects dirty files when invoked from a workspace member directory.

### Git status failures and dirty VCS metadata

**Cargo 1.88.0.** `cargo package` continues if the Git status check itself fails while checking for uncommitted changes.

Since Cargo 1.81, `cargo package --allow-dirty` still includes generated `.cargo_vcs_info.json` when packaging a Git checkout. [#13960](https://github.com/rust-lang/cargo/pull/13960)

### Submodules in package archives

`cargo package` and `cargo publish` can include a Git submodule's files through a symlink to the submodule. Publishing checks Git submodules for uncommitted changes. [#6817](https://github.com/rust-lang/cargo/pull/6817) [#7245](https://github.com/rust-lang/cargo/pull/7245)

## Registry credentials and source replacement

### Publish token deprecation and login help

**Cargo 1.92.0.** Cargo has soft-deprecated `cargo publish --token`. Use a registry credential provider for publishing, such as `cargo:token` with `CARGO_REGISTRY_TOKEN` for crates.io.

**Cargo 1.86.0.** The positional token accepted by `cargo login TOKEN` is now hidden from `cargo login --help`.

### Credential files and configuration overrides

Cargo 1.68 writes registry credentials to `credentials.toml` in Cargo home by default. If the legacy `credentials` file already exists there, Cargo writes to that file for backward compatibility. [#11533](https://github.com/rust-lang/cargo/pull/11533)

Cargo 1.62 rejects registry tokens supplied through the `--config` CLI option. Use the registry's credential mechanism when authenticating an operation. [#10580](https://github.com/rust-lang/cargo/pull/10580)

### Registry names and source replacement

Cargo 1.67 rejects multiple configured registry names with the same index URL. Use a single name for each registry index. [#10592](https://github.com/rust-lang/cargo/pull/10592)

If configuration replaces the crates.io source, Cargo 1.66 requires an explicit `--registry <name>` for registry API operations. A source's `replace-with` can reference a name from `[registries]`, and publishing to a replacement requires credentials for that registry. [#10907](https://github.com/rust-lang/cargo/pull/10907)

### Local package preference in cargo info

**Cargo 1.94.0.** `cargo info` now prefers a matching local package when no registry is explicitly specified. Pass `--registry crates-io` to inspect the crates.io entry explicitly.

## Registry protocols and index entries

### Registry API declarations and URLs

A registry can omit `api` from its index's `config.json` to declare that it offers no API. [#6466](https://github.com/rust-lang/cargo/pull/6466)

**Cargo 1.97.0.** Omit the trailing slash from the `api` URL in the registry index's `config.json`, for example `"api": "https://registry.example.com"`.

### Publish request content type

**Cargo 1.96.0.** `cargo publish` now sends the `Content-Type` header with the value `application/octet-stream` on registry publish requests.

### Optional index fields and publication timestamps

Cargo 1.84 lets registries omit fields with empty or default values in registry index JSON. crates.io continues emitting those fields for compatibility with older clients. [#14838](https://github.com/rust-lang/cargo/pull/14838) [#14839](https://github.com/rust-lang/cargo/pull/14839)

**Cargo 1.94.0.** The stabilized `pubtime` index field records when a crate version was published. Allow it to be absent when reading registry entries, since crates.io backfills the field gradually as packages publish new versions.

### Registry download templates

Registry index `config.json` can use `{prefix}` or `{lowerprefix}` in `dl` to shard downloads like the index since Cargo 1.46. Cargo 1.56 also recognizes `{sha256-checksum}` for checksum-addressed downloads. [#8267](https://github.com/rust-lang/cargo/pull/8267) [#9801](https://github.com/rust-lang/cargo/pull/9801)

```json
{"dl":"https://registry.example.com/crates/{lowerprefix}/{sha256-checksum}.crate"}
```

## Installing and uninstalling packages

### Installation previews

Cargo 1.83 adds a nightly dry run for `cargo install` that leaves the installed binaries alone. [#14280](https://github.com/rust-lang/cargo/pull/14280)

```console
cargo +nightly install -Zunstable-options --dry-run ripgrep
```

### Missing lockfiles during locked installation

Since Cargo 1.51, `cargo install --locked` warns and can continue when the package has no `Cargo.lock`. Reproducing the publisher's locked dependency versions requires that the package ship the lockfile. [#9108](https://github.com/rust-lang/cargo/pull/9108)

### Non-default installation toolchains

**Cargo 1.96.0.** `cargo install` now warns when the active toolchain differs from the default toolchain.

### Obsolete binaries and current-package uninstall

When `cargo install` replaces an installed package, it removes previously installed binaries that the replacement no longer provides. [#7246](https://github.com/rust-lang/cargo/pull/7246)

Run `cargo uninstall` from a package directory to uninstall that package without passing its name. [#5927](https://github.com/rust-lang/cargo/pull/5927)
