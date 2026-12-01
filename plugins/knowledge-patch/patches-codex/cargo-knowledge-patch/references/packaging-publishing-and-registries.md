# Packaging, Publishing, and Registries

## Workspace publication and package selection

### Publishing workspace members

(1.90.0) Cargo can publish multiple workspace members in one invocation, including members that depend on each other. Cargo uploads packages separately, so a server error can leave some members published.

```console
cargo publish --workspace
cargo publish -p foo -p bar
```

(1.85.0) With `-Zpackage-workspace`, a workspace publish dry run can run before you bump the package versions.

```console
cargo +nightly publish -Zpackage-workspace --workspace --dry-run
```

(1.89.0) With nightly `-Zpackage-workspace`, packaged manifests retain dev-dependencies that specify a version. Workspace packaging also accepts self-cycles in its dependency graph.

(1.89.0) With nightly `-Zpackage-workspace`, publishing the entire workspace skips members with `publish = false`.

### Packaging selected workspace members

Starting with Cargo 1.83, `cargo package -p <member>` packages only the selected members. Name the package in the current directory explicitly if it also belongs in the selection. [#14488](https://github.com/rust-lang/cargo/pull/14488)

### Publishing a version that already exists

Cargo 1.83 fails early if the registry already has the selected package version. With `cargo publish --dry-run`, the existing version produces a warning and verification can proceed. [#14448](https://github.com/rust-lang/cargo/pull/14448) [#14742](https://github.com/rust-lang/cargo/pull/14742)

## Archive contents and package verification

### Lockfiles in package archives

(1.86.0) `cargo package` always includes `Cargo.lock` in the archive, including for library packages.

### Skipping lockfile verification during packaging

(1.87.0) Use `cargo package --exclude-lockfile` to skip verification of an existing lockfile during packaging.

### Published archives and verification directories

(1.91.0) When `build.build-dir` is set, `cargo publish` treats `.crate` archives as intermediate artifacts. Use `cargo package` to keep the archive as a final artifact.

(1.93.0) When `build.build-dir` is unset, `cargo publish` now treats the `.crate` tarball as an intermediate artifact.

(1.91.0) The verification build in `cargo package` now uses the workspace's target directory.

### Registry verification in package listings

(1.94.0) `cargo package --list` now skips registry verification while listing the files that would be packaged.

### Package inclusion and Git ignore rules

Setting `package.include` makes Cargo bypass both the repository's Git ignore rules and the global Git ignore configuration when selecting package files. [#16890](https://github.com/rust-lang/cargo/pull/16890)

### Reserved original manifest filename

Since Cargo 1.62, publishing fails if the package already contains `Cargo.toml.orig`, the filename Cargo uses for the original manifest in the archive. [#10551](https://github.com/rust-lang/cargo/pull/10551)

### Publishing with versionless development dependencies

A Git or path development dependency can omit `version`. Cargo strips that dependency from the manifest it uploads, so it remains available for local development. [#7333](https://github.com/rust-lang/cargo/pull/7333)

### Git dependencies with alternate registries

(1.96.0) A dependency can use Git for local builds and a named registry in the published manifest. Include a version requirement for the registry dependency.

```toml
[dependencies]
widget = { version = "1.2", git = "https://git.example.com/team/widget", registry = "my-registry" }
```

### JSON package file listings

(1.87.0) The unstable `--message-format` option lets `cargo package --list` emit its file listing as JSON on nightly.

### Version-control checks for package files

(1.85.0) `cargo package` checks the version-control status of files named by `package.readme` and `package.license-file` even when those files are outside the package root.

(1.86.0) `cargo package` now checks the version-control status of symlinks that point outside the package root.

(1.87.0) The version-control check in `cargo package` now reports a dirty workspace manifest when packaging a member.

(1.94.0) `cargo package` now detects dirty files when invoked from a workspace member directory.

(1.88.0) `cargo package` continues if the Git status check itself fails while checking for uncommitted changes.

### VCS information with dirty packaging

Since Cargo 1.81, `cargo package --allow-dirty` still includes generated `.cargo_vcs_info.json` when packaging a Git checkout. [#13960](https://github.com/rust-lang/cargo/pull/13960)

### Git submodules in package archives

`cargo package` and `cargo publish` can include a Git submodule's files through a symlink to the submodule. Publishing checks Git submodules for uncommitted changes. [#6817](https://github.com/rust-lang/cargo/pull/6817) [#7245](https://github.com/rust-lang/cargo/pull/7245)

### Source changes during package verification

Package verification checks the contents of every packaged file. A build script that creates even an empty directory in the packaged source tree can fail verification. [#6740](https://github.com/rust-lang/cargo/pull/6740) [#6973](https://github.com/rust-lang/cargo/pull/6973)

## Vendoring dependencies

### Vendored source fidelity

(1.89.0) `cargo vendor` extracts registry dependencies directly from their crate archives to preserve the original files. Vendoring also retains files with `.rej` and `.orig` suffixes.

### Nested Git files in vendored dependencies

(1.94.0) `cargo vendor` now filters Git attributes and ignore files in subdirectories as well as at the dependency root. This avoids checksum failures when the vendored code is committed to a Git repository.

### Vendoring multiple revisions of one repository

Since Cargo 1.68, `cargo vendor` emits a separate source-replacement entry for each Git revision it vendors from the same repository. Keep the entries for all revisions in the generated configuration. [Cargo 1.68 changes](https://github.com/rust-lang/cargo/compare/f6e737b1...rust-1.68.0)

### Hidden files in the vendor directory

When refreshing an existing vendor directory, `cargo vendor` preserves entries whose names start with a dot. [#7242](https://github.com/rust-lang/cargo/pull/7242)

## Registry credentials and source replacement

### `cargo publish --token` soft deprecation

(1.92.0) Cargo has soft-deprecated `cargo publish --token`. Use a registry credential provider for publishing, such as `cargo:token` with `CARGO_REGISTRY_TOKEN` for crates.io.

### Positional login token hidden from help

(1.86.0) The positional token accepted by `cargo login TOKEN` is now hidden from `cargo login --help`.

### Credentials file selection

Cargo 1.68 writes registry credentials to `credentials.toml` in Cargo home by default. If the legacy `credentials` file already exists there, Cargo writes to that file for backward compatibility. [#11533](https://github.com/rust-lang/cargo/pull/11533)

### Registry names must have distinct index URLs

Cargo 1.67 rejects multiple configured registry names with the same index URL. Use a single name for each registry index. [#10592](https://github.com/rust-lang/cargo/pull/10592)

### Registry API calls with source replacement

If configuration replaces the crates.io source, Cargo 1.66 requires an explicit `--registry <name>` for registry API operations. A source's `replace-with` can reference a name from `[registries]`, and publishing to a replacement requires credentials for that registry. [#10907](https://github.com/rust-lang/cargo/pull/10907)

### Registry tokens in configuration overrides

Cargo 1.62 rejects registry tokens supplied through the `--config` CLI option. Use the registry's credential mechanism when authenticating an operation. [#10580](https://github.com/rust-lang/cargo/pull/10580)

### Local package preference in `cargo info`

(1.94.0) `cargo info` now prefers a matching local package when no registry is explicitly specified. Pass `--registry crates-io` to inspect the crates.io entry explicitly.

## Git fetching and SSH known hosts

### Git CLI fetching

(1.85.0) With `net.git-fetch-with-cli = true`, Cargo sets `GIT_DIR` when invoking Git so dependency fetching works in bare repositories.

(1.92.0) Cargo now retries failed `git fetch` operations when `net.git-fetch-with-cli = true`.

(1.93.0) Shallow fetching with nightly `-Zgit` now also works when `net.git-fetch-with-cli = true` selects the Git CLI backend.

### Skipping Git dependency submodules

Since Cargo 1.63, `update = none` on a submodule's `.gitmodules` entry tells Cargo to skip fetching that submodule when checking out a Git dependency. [#10717](https://github.com/rust-lang/cargo/pull/10717)

### SSH host patterns and revoked keys

(1.89.0) Cargo supports `*` and `?` in SSH known-host patterns. A host field of `git?.example.com` matches `git1.example.com`.

(1.95.0) Cargo now parses negated SSH known-host patterns correctly. In the host field, `*.example.com,!git.example.com` excludes `git.example.com` from that entry.

Cargo 1.68 supports the `@revoked` marker in SSH known-hosts files and rejects marked keys even when another entry trusts them. [#11635](https://github.com/rust-lang/cargo/pull/11635) [#11889](https://github.com/rust-lang/cargo/pull/11889)

## HTTP, TLS, and platform compatibility

### Registry rate-limit retries

(1.89.0) Cargo honors the registry's `Retry-After` header on HTTP 429 responses when scheduling retries.

### Proxy TLS certificates

(1.90.0) Use `http.proxy-cainfo` in Cargo configuration to set the CA certificate bundle Cargo uses to verify an HTTPS proxy.

```toml
[http]
proxy-cainfo = "/path/to/proxy-ca.pem"
```

### TLS version bounds

Set `http.ssl-version.min` and `http.ssl-version.max` in Cargo configuration to bound the TLS versions Cargo can negotiate. [#7308](https://github.com/rust-lang/cargo/pull/7308)

```toml
[http.ssl-version]
min = "tlsv1.2"
max = "tlsv1.3"
```

### Slow HTTP transfer timeout

Cargo aborts and retries a transfer when its average speed stays below `http.low-speed-limit` for `http.timeout` seconds. The defaults are 10 bytes per second and 30 seconds.

### FreeBSD certificate handling

(1.94.0) The Cargo 1.94 release line restores certificate handling on FreeBSD by rolling back the libcurl 8.17.0 update in 1.94.0 to 8.15.0.

### OpenSSL 3 and 32-bit Cargo

(1.87.0) Cargo now depends on OpenSSL 3. Cargo binaries from the official Rust distribution require `libatomic` on 32-bit platforms.

### Unix crate extraction permissions

(1.94.0) On Unix-like systems, use a toolchain patched for both crate-extraction vulnerabilities that can change permissions outside the extraction directory. [CVE-2026-33055](https://github.com/advisories/GHSA-gchp-q4r4-x4ff), [CVE-2026-33056](https://github.com/advisories/GHSA-j4xf-2g29-59ph)

## Registry index and API contracts

### Registry publication timestamps

(1.94.0) The stabilized `pubtime` index field records when a crate version was published. Allow it to be absent when reading registry entries, since crates.io backfills the field gradually as packages publish new versions.

### Dependency cooldowns

(2026-11-cargo-release-notes) Cargo 1.100 can defer selecting recently published versions using `registry.global-min-publish-age` in `.cargo/config.toml`. The cooldown applies only to versions whose index entries contain `pubtime`, and `cargo install` bypasses it for both the installed crate and its dependencies. [Release notes](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/#cargo-min-publish-age-a-k-a-dependency-cooldowns)

```toml
[registry]
global-min-publish-age = "3 days"
```

To select a newer release immediately, override the cooldown for a single precise update. The selected version stays in `Cargo.lock` until an update re-resolves it.

```console
CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow cargo update clap --precise 4.6.9
```

### Optional fields in registry index entries

Cargo 1.84 lets registries omit fields with empty or default values in registry index JSON. crates.io continues emitting those fields for compatibility with older clients. [#14838](https://github.com/rust-lang/cargo/pull/14838) [#14839](https://github.com/rust-lang/cargo/pull/14839)

### Registry download URL templates

Registry index `config.json` can use `{prefix}` or `{lowerprefix}` in `dl` to shard downloads like the index since Cargo 1.46. Cargo 1.56 also recognizes `{sha256-checksum}` for checksum-addressed downloads. [#8267](https://github.com/rust-lang/cargo/pull/8267) [#9801](https://github.com/rust-lang/cargo/pull/9801)

```json
{"dl":"https://registry.example.com/crates/{lowerprefix}/{sha256-checksum}.crate"}
```

### Registries without API access

A registry can omit `api` from its index's `config.json` to declare that it offers no API. [#6466](https://github.com/rust-lang/cargo/pull/6466)

### Registry API base URLs

(1.97.0) Omit the trailing slash from the `api` URL in the registry index's `config.json`, for example `"api": "https://registry.example.com"`.

### Content type for registry publish requests

(1.96.0) `cargo publish` now sends the `Content-Type` header with the value `application/octet-stream` on registry publish requests.
