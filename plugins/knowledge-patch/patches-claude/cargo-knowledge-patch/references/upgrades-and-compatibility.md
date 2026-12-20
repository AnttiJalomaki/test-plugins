# Upgrades and compatibility

## Edition migration and automatic fixes

### Edition migration for virtual workspace manifests
Version boundary: Changed in 1.85.0

`cargo fix --edition` also migrates workspace dependencies declared in virtual manifests when migrating to Rust 2024.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Target-specific edition warnings
Version boundary: Changed in 1.87.0

Cargo now reports the deprecation of the `<target>.edition` manifest key.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Staged changes with `cargo fix --allow-dirty`
Version boundary: Changed in 1.86.0

`cargo fix --allow-dirty` now implies `--allow-staged`, so it also permits staged changes.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Default targets for automatic fixes
Version boundary: Changed in 1.89.0

`cargo fix` and `cargo clippy --fix` now select the same default targets as `cargo check`. Pass `--all-targets` to fix all Cargo targets. Edition flags such as `--edition` and `--edition-idioms` still imply `--all-targets`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Manifest and configuration syntax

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

## Platform and initialization changes

### UTF-8 and long paths for Windows MSVC Cargo
Version boundary: Changed in 1.76.0

The Windows MSVC build of `cargo.exe` has an application manifest that declares UTF-8 as its active code page and opts into long-path awareness.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### OpenSSL 3 and 32-bit installations
Version boundary: Changed in 1.87.0

Cargo now depends on OpenSSL 3. Cargo in the official Rust distribution consequently has a hard dependency on `libatomic` on 32-bit platforms.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### `cargo init` in the home directory
Version boundary: Changed in 1.95.0

Cargo rejects `cargo init` in the user's home directory to avoid interfering with manifest discovery.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
