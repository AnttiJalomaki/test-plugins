# Packaging, Publishing, and Registries

## Publishing workspaces and dependency manifests

### Dry runs before bumping workspace versions
Version boundary: Changed in 1.85.0

With nightly’s `-Zpackage-workspace`, a workspace dry run can proceed before the package versions have been bumped.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Unpublishable workspace packages
Version boundary: Changed in 1.86.0

With the unstable `-Zpackage-workspace` flag, Cargo reports all unpublishable packages.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Versioned development dependencies in workspace packages
Version boundary: Changed in 1.89.0

Packaging with unstable `-Zpackage-workspace` retains development dependencies that specify a version.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Packaging packages with self-dependencies
Version boundary: Changed in 1.89.0

With unstable `-Zpackage-workspace`, Cargo can package a package that depends on itself.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Unpublishable packages in workspace publishing
Version boundary: Changed in 1.89.0

When publishing an entire workspace with unstable `-Zpackage-workspace`, Cargo skips packages marked `publish = false`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable multi-package publishing
Version boundary: Changed in 1.90.0

On stable Cargo, `cargo publish --workspace` or `cargo publish -p foo -p bar` can publish multiple workspace crates in one invocation, including crates that depend on each other. Publishing is non-atomic, so a server-side error during publication leaves the workspace partially published.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Workspace resolver in published packages
Version boundary: Changed in 1.64.0

Cargo includes the workspace’s resolver setting in published packages so they use the same resolver when built outside the workspace.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Git dependencies with alternate registries
Version boundary: Added in 1.96.0

A dependency can combine `git` and an alternate `registry` in one manifest entry. Cargo can use the Git source during development and the named registry for the published dependency.

```toml
[dependencies]
widget = { version = "1.2", git = "https://example.com/widget.git", registry = "my-registry" }
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Publishing with versionless development dependencies
Version boundary: unversioned, documented as of 2026-12-20

`cargo publish` accepts development dependencies without a `version` key. Cargo strips Git and path-only development dependencies without a version from the manifest before uploading the package.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Creating and verifying package archives

### Explicit package selection during packaging
Version boundary: Changed in 1.83.0

With `cargo package --package`, Cargo packages only the named packages. Include the package in the working directory in the selection if you want its archive too.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Version-control checks for external package files
Version boundary: Changed in 1.85.0

`cargo package` checks the version-control status of files named by `package.readme` and `package.license-file` even when those paths point outside the package root.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Version-control checks for external symlinks
Version boundary: Changed in 1.86.0

`cargo package` now checks the version-control status of symlinks that point outside the current package root.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Git status errors during packaging
Version boundary: Changed in 1.88.0

`cargo package` now treats an error running its Git dirtiness check as nonfatal.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Dirty files when packaging from a workspace member
Version boundary: Changed in 1.94.0

`cargo package` now detects dirty files when run from a workspace member directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Version-control metadata in dirty package archives
Version boundary: Changed in 1.81.0

When Cargo generates `.cargo_vcs_info.json` during packaging, it includes the file in the archive even with `--allow-dirty`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Git submodules in package archives
Version boundary: unversioned, documented as of 2026-12-20

`cargo package` and `cargo publish` can include a Git submodule through a symbolic link. `cargo publish` checks Git submodules for uncommitted changes.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Skipping lockfile verification during packaging
Version boundary: Added in 1.87.0

Run `cargo package --exclude-lockfile` to skip verification of an existing lockfile.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### JSON package file listings
Version boundary: Added in 1.87.0

The unstable `cargo package --message-format` option lets you get the `--list` file listing as JSON. Run `cargo +nightly package -Z unstable-options --list --message-format=json`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Registry verification when listing package files
Version boundary: Changed in 1.94.0

`cargo package --list` now skips registry verification while listing the files that would be packaged.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Target directory for package verification
Version boundary: Changed in 1.91.0

`cargo package` now always uses the workspace’s target directory for its verification build.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### File changes during package verification
Version boundary: Changed in 1.35

During verification, `cargo package` checks the contents of every file in the package for changes, including changes that leave modification times intact.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Published crate archives with `build.build-dir`
Version boundary: Changed in 1.91.0

When `build.build-dir` is set, use `cargo package` to keep `.crate` tarballs as final artifacts because `cargo publish` now treats them as intermediate artifacts. This change will apply regardless of `build.build-dir` in a future release.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Published crate archives with the default build directory
Version boundary: Changed in 1.93.0

`cargo publish` now treats `.crate` tarballs as intermediate artifacts even when `build.build-dir` is unset.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Registry APIs and indexes

### Optional registry index fields
Version boundary: Changed in 1.84.0

Registries may omit empty or default-valued fields in the index metadata JSON. Crates.io continues to emit them for backward compatibility.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Registry index package type
Version boundary: Added in 1.90.0

`cargo-util-schemas` exposes `IndexPackage`, the type that describes a package in a registry index.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable publication timestamps in registry indexes
Version boundary: Changed in 1.94.0

The registry index field `pubtime` is now stable and records when a crate version was published. It can still be absent because crates.io will backfill it gradually as packages publish new versions.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Registry API base URL
Version boundary: unversioned, documented as of 2026-07-09

The `api` URL in a registry index’s `config.json` should omit the trailing slash.

```json
{"api": "https://registry.example.com"}
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Registry names sharing an index URL
Version boundary: Changed in 1.67.0

Cargo rejects a configuration that defines multiple registries with the same index URL.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Registry API calls with source replacement
Version boundary: Changed in 1.66.0

When the crates.io source is replaced, registry API operations require an explicit `--registry <NAME>`, as in `cargo search serde --registry crates-io`. Cargo disallows publishing to the replacement with the crates.io token (`registry.token`), and the source’s `replace-with` may name an alternative registry defined in `[registries]`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Registries without API access
Version boundary: unversioned, documented as of 2026-12-20

A registry may omit the `api` key in its index's `config.json` to indicate that it provides no API access.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Retry delays for registry rate limits
Version boundary: Changed in 1.89.0

When a registry responds with HTTP 429, Cargo honors the `Retry-After` header.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Registry publish request content type
Version boundary: Changed in 1.96.0

`cargo publish` now sends the `Content-Type: application/octet-stream` header with registry API requests.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Registry credentials

### `cargo publish --token`
Version boundary: Deprecated in 1.92.0

The `--token` option for `cargo publish` is soft-deprecated and remains available.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Credential file selection
Version boundary: Changed in 1.68

Cargo writes to `$CARGO_HOME/credentials.toml` by default. If that file and `$CARGO_HOME/credentials` both exist, Cargo reads and writes the extensionless file.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Credential provider arguments containing spaces
Version boundary: unversioned, documented as of 2026-12-20

Entries in `registry.global-credential-providers` split paths and arguments on spaces. For a path or argument containing spaces, define the provider as an array in `[credential-alias]` and reference the alias in the list. Providers later in the list take precedence.

```toml
[credential-alias]
local-store = ["/opt/Cargo Tools/credential-helper", "--store", "build jobs"]

[registry]
global-credential-providers = ["cargo:token", "local-store"]
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

## Git dependency fetching

### Git CLI fetching with bare repositories
Version boundary: Changed in 1.85.0

When `net.git-fetch-with-cli = true`, Cargo sets `GIT_DIR` so Git CLI fetching works with bare repositories.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Git CLI fetch retries
Version boundary: Changed in 1.92.0

Cargo now retries `git fetch` failures when `net.git-fetch-with-cli = true`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Shallow fetches with the Git CLI
Version boundary: Added in 1.93.0

The unstable `-Zgit` feature supports shallow fetches when using the Git CLI backend (`net.git-fetch-with-cli = true`).

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### SSH known-hosts patterns
Version boundary: Added in 1.89.0

Cargo now supports `*` and `?` in SSH known-hosts host patterns, such as `git-?.example.com`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Negated SSH known-hosts patterns
Version boundary: Changed in 1.95.0

Cargo now parses negated host patterns in `net.known_hosts` correctly, so a known-hosts entry can exclude a host from a pattern match.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Skipping Git dependency submodules
Version boundary: Changed in 1.63.0

Cargo skips fetching a submodule of a Git dependency if that submodule sets `update = none` in the dependency’s `.gitmodules`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Reqwest Git backend for Cargo as a library
Version boundary: Added in 1.90.0

Applications that use Cargo as a library can now use `gix` with its `reqwest` backend.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## HTTP proxies and TLS

### HTTP proxy fallback order
Version boundary: unversioned, documented as of 2026-12-20

If Cargo’s `http.proxy` is unset, Cargo checks `http.proxy` in the global Git configuration before checking `HTTPS_PROXY` or `https_proxy` for HTTPS requests and `http_proxy` for HTTP requests.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### TLS certificates for HTTPS proxies
Version boundary: Added in 1.90.0

Set `http.proxy-cainfo` in Cargo configuration to use a CA certificate file for the proxy's TLS connection.

```toml
[http]
proxy-cainfo = "/path/to/proxy-ca.pem"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### TLS version bounds
Version boundary: unversioned, documented as of 2026-12-20

Cargo's `http.ssl-version` configuration can select a TLS version or set minimum and maximum versions.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Caches and vendored sources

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

### Vendoring multiple revisions of one Git repository
Version boundary: Changed in 1.68.0

When dependencies use different revisions of the same Git repository, `cargo vendor` generates a separate source replacement entry for each revision.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Hidden files in the vendor directory
Version boundary: unversioned, documented as of 2026-12-20

`cargo vendor` preserves files in the vendor directory whose names start with a dot.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
