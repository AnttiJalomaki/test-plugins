# Upgrades and compatibility

## Project creation and manifest syntax

### Versionless local packages
Version boundary: Changed in 1.75.0

A manifest may omit `package.version`, in which case Cargo uses `0.0.0`. Publishing still requires an explicit `package.version`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Experimental manifest schema
Version boundary: Added in 1.84.0

Cargo’s source tree includes the experimental `crates/cargo-util-schemas/manifest.schema.json` for tools that validate or autocomplete `Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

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

### TOML 1.1 support
Version boundary: Changed in 1.94.0

Cargo parses TOML 1.1 in manifests and configuration files. Using its new syntax in `Cargo.toml` raises the minimum Rust version needed for development, while the published manifest remains readable by older TOML parsers.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### `cargo init` in the home directory
Version boundary: Changed in 1.95.0

Cargo rejects `cargo init` in the user's home directory to avoid interfering with manifest discovery.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Toolchain and platform compatibility

### UTF-8 and long paths for Windows MSVC Cargo
Version boundary: Changed in 1.76.0

The Windows MSVC build of `cargo.exe` has an application manifest that declares UTF-8 as its active code page and opts into long-path awareness.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### OpenSSL 3 and 32-bit installations
Version boundary: Changed in 1.87.0

Cargo now depends on OpenSSL 3. Cargo in the official Rust distribution consequently has a hard dependency on `libatomic` on 32-bit platforms.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Installing and uninstalling

### Uninstalling the current package
Version boundary: Changed in 1.30.0

Run `cargo uninstall` from within a package to uninstall it without passing its name.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Configuration for local installations
Version boundary: Changed in 1.35

`cargo install --path ./tool` loads `./tool/.cargo/config` from the directory being installed.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Locked installation without a lockfile
Version boundary: Changed in 1.51.0

`cargo install --locked` warns when it cannot find `Cargo.lock`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Obsolete binaries during installation upgrades
Version boundary: unversioned, documented as of 2026-12-20

When `cargo install` replaces an older package version, it deletes previously installed binaries that the new version no longer provides.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Installation with a non-default toolchain
Version boundary: Changed in 1.96.0

`cargo install` now warns when it runs with a non-default toolchain.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
