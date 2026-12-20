# Migration Notes and Edge Cases

See [breaking changes and deprecations](../SKILL.md#breaking-changes-and-deprecations) and [prerelease migration notes](../SKILL.md#prerelease-migration-notes) for migration rules covered in the skill.

- [Cargo features and re-exports](#cargo-features-and-re-exports)
- [Dependency upgrades and crate names](#dependency-upgrades-and-crate-names)

## Cargo features and re-exports

### Cargo feature for document and history re-exports
Version boundary: unversioned, documented as of 2024-12-09

For custom Cargo feature sets, `features = ["document"]` on the `dioxus` dependency exposes both `dioxus::document` and `dioxus::history`.

Source: <https://docs.rs/dioxus/0.6/dioxus/#reexports>

### Cargo feature for launching an app
Version boundary: unversioned, documented as of 2026-03-28

With a custom Cargo feature set, enable `launch` for `dioxus::launch` and `dioxus::LaunchBuilder`. The same feature exposes `dioxus::ContextFn`, a `Send + Sync` closure that returns a boxed trait object.

```toml
[dependencies]
dioxus = { version = "0.7.4", default-features = false, features = ["launch", "web"] }
```

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Cargo features for server APIs and SSR
Version boundary: unversioned, documented as of 2026-04-06

The `server` feature exposes `dioxus::serve` and the `dioxus::server` re-export. Enable `ssr` to access the rendering APIs under `dioxus::ssr`.

```toml
[dependencies]
dioxus = { version = "0.7.5", default-features = false, features = ["ssr"] }
```

Source: <https://docs.rs/dioxus/0.7.5/dioxus/>

### Core and core macro re-exports
Version boundary: unversioned, documented as of 2026-04-22

The main crate exposes `dioxus-core` as both `dioxus::core` and `dioxus::dioxus_core`, including with default features disabled. The `macro` feature, enabled by default, exposes `dioxus::core_macro`.

Source: <https://docs.rs/dioxus/0.7.6/dioxus/>

### Cargo feature for the warnings re-export
Version boundary: unversioned, documented as of 2026-05-07

Enable the `warnings` Cargo feature to use the `warnings` crate through `dioxus::warnings`.

```toml
[dependencies]
dioxus = { version = "0.7.8", features = ["warnings"] }
```

Source: <https://docs.rs/dioxus/0.7.8/dioxus/>

### Cargo features for hooks, signals, and RSX elements

> **Prerelease (`dioxus-0.8.0-alpha.1-docs`):** This guidance may change before stable release.

Version boundary: unversioned, documented as of 2026-07-31

The `hooks`, `signals`, and `html` features are enabled by default and expose `dioxus::hooks`, `dioxus::signals`, and `dioxus::html`, respectively. The `html` feature provides the default RSX elements. Select these features explicitly to retain the three modules in a custom feature set.

```toml
[dependencies]
dioxus = { version = "0.8.0-alpha.1", default-features = false, features = ["hooks", "signals", "html"] }
```

Source: <https://docs.rs/dioxus/0.8.0-alpha.1/dioxus/>

### `LaunchFn` type alias

> **Prerelease (`dioxus-0.8.0-alpha.1-docs`):** This guidance may change before stable release.

Version boundary: unversioned, documented as of 2026-07-31

The `launch` Cargo feature also exposes the `dioxus::LaunchFn` type alias.

Source: <https://docs.rs/dioxus/0.8.0-alpha.1/dioxus/>

## Dependency upgrades and crate names

### Refreshing dependencies after upgrading
Version boundary: Changed in 0.7.5

The release corrects minimum dependency requirements in the affected crates, including a minimum of `futures` 0.3.32. The main `dioxus` crate stayed at its previous version, so the release recommends running `cargo update` manually to refresh `Cargo.lock`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.5>

### Rust edition

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.0

Dioxus now builds with Rust edition 2024.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Security dependency version floors

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.3

The release raises the minimum versions of rustls, webbrowser, and plist to exclude vulnerable releases from downstream resolution. Updated dependencies include rustls 0.23.46, h2 0.4.20, and webbrowser 1.2.4.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### Const vector and CLI wire-format crate names

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

Update direct dependencies on `dioxus-const-vec` to `const-array-vec` and on `dioxus-dx-wire-format` to `dx-wire-format`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Cargo aliases for `dioxus`

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

The VirtualDOM and router macros resolve `dioxus` when the dependency is renamed in `Cargo.toml`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Timer crate and imports

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

`use_interval`, `use_timeout`, `use_debounce`, and `sleep` move from `dioxus-sdk-time` to `dioxus-timers`, which uses browser timers on WASM and `tokio::time` elsewhere. Depend on `dioxus-timers` directly for this alpha because the published `dioxus` crate does not yet expose the `timers` re-export feature.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Public dependency versions
Version boundary: Changed in 0.7

Dioxus uses Wry 0.52, Axum 0.8, and `server_fn` 0.7 in public APIs or re-exports. If you rely on these crates, you may need to update your dependencies.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>
