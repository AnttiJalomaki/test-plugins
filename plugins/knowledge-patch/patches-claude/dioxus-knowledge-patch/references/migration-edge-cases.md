# Migration Notes and Edge Cases

- [Imports and re-exports](#imports-and-re-exports)
- [Crate and dependency migrations](#crate-and-dependency-migrations)
- [Cargo features and re-exports](#cargo-features-and-re-exports)

## Imports and re-exports

### Scheduler functions leave the prelude
Version boundary: Removed in 0.7.0

Import `schedule_update` and `schedule_update_any` explicitly. Dioxus removed both functions from the prelude.

Source: dioxus-0.7.0.md

### Explicit imports for prelude items
Version boundary: Removed in 0.7

Import `Runtime`, `queue_effect`, and `provide_root_context` explicitly. Code targeting the initial 0.7 release also needs an explicit `use_drop` import.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### Core and core macro re-exports
Version boundary: unversioned, documented as of 2026-04-22

The main crate exposes `dioxus-core` as both `dioxus::core` and `dioxus::dioxus_core`, including with default features disabled. The `macro` feature, enabled by default, exposes `dioxus::core_macro`.

Source: <https://docs.rs/dioxus/0.7.6/dioxus/>

### Removal of `dioxus-base-types`

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Removed in 0.8.0-alpha.4

Import `event_bubbles` from `dioxus_html` and `HotReloadingContext` from `dioxus_rsx_hotreload`. Remove uses of `AnyFmtMarker` and the `dioxus` feature on `manganis` and `manganis-core`, and rename the `dioxus-html` feature `hot-reload-context` to `hot-reload`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

## Crate and dependency migrations

### Replacement for `dioxus-lib`
Version boundary: Removed in 0.7

Depend on `dioxus` with the `lib` feature and change `dioxus_lib` imports to `dioxus`.

```toml
[dependencies]
dioxus = { version = "0.7", default-features = false, features = ["lib"] }
```

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### Public dependency versions
Version boundary: Changed in 0.7

Dioxus uses Wry 0.52, Axum 0.8, and `server_fn` 0.7 in public APIs or re-exports. If you rely on these crates, you may need to update your dependencies.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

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

### Renderer-independent `dioxus-core` crate

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Added in 0.8.0-alpha.4

UI libraries can depend on the new `dioxus-core` facade for VirtualDOM, `rsx!`, signals, hooks, stores, HTML, and document APIs. Its default features cover everything except `ssr` and `wasm-split`.

```toml
[dependencies]
dioxus-core = "=0.8.0-alpha.4"
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### VirtualDOM crate and import names

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

The former `dioxus-core`, `dioxus-core-macro`, and `dioxus-core-template` crates become `dioxus-vdom`, `dioxus-vdom-macro`, and `dioxus-vdom-template`, respectively. Update `dioxus::dioxus_core` imports to `dioxus::dioxus_vdom`, or use the existing `dioxus::core` and `dioxus::core_macro` paths for the VirtualDOM and macros.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Const vector and CLI wire-format crate names

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

Update direct dependencies on `dioxus-const-vec` to `const-array-vec` and on `dioxus-dx-wire-format` to `dx-wire-format`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Router dependency and streaming feature

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

`dioxus-fullstack-core` now depends on `dioxus-router`. Remove `streaming` from the `dioxus-router` feature list.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Cargo aliases for `dioxus`

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

The VirtualDOM and router macros resolve `dioxus` when the dependency is renamed in `Cargo.toml`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Configuration macros and SSR imports from `dioxus-core`

> **Prerelease (`0.8.0-alpha.4`):** This guidance may change before stable release.

Version boundary: unversioned, documented as of 2026-11-27

When depending directly on the `dioxus-core` facade, use `dioxus_core::config_macros` for `dioxus-config-macros` and `dioxus_core::ssr` for `dioxus-ssr` when SSR support is enabled.

Source: <https://docs.rs/dioxus/0.8.0-alpha.4/dioxus/>

## Cargo features and re-exports

### No-platform warning in third-party renderer builds
Version boundary: unversioned, documented as of 2024-12-09

When no renderer is enabled in the `dioxus` crate, enable its `third-party-renderer` Cargo feature to suppress the warning about having no active platform.

```toml
[dependencies]
dioxus = { version = "0.6", default-features = false, features = ["third-party-renderer"] }
```

Source: <https://docs.rs/dioxus/0.6/dioxus/#dioxus-crate-features>

### Cargo feature for document and history re-exports
Version boundary: unversioned, documented as of 2024-12-09

For custom Cargo feature sets, `features = ["document"]` on the `dioxus` dependency exposes both `dioxus::document` and `dioxus::history`.

Source: <https://docs.rs/dioxus/0.6/dioxus/#reexports>

### Cargo feature for store re-exports
Version boundary: unversioned, documented as of 2026-01-17

With default features disabled, enable the `signals` Cargo feature to import `dioxus::stores`.

```toml
[dependencies]
dioxus = { version = "0.7.3", default-features = false, features = ["signals"] }
```

Source: <https://docs.rs/dioxus/0.7.3/dioxus/>

### Platform features for the router
Version boundary: unversioned, documented as of 2026-01-17

The `router` Cargo feature exposes `dioxus::router` and also enables the router features for the current platform.

Source: <https://docs.rs/dioxus/0.7.3/dioxus/>

### Cargo feature for launching an app
Version boundary: unversioned, documented as of 2026-03-28

With a custom Cargo feature set, enable `launch` for `dioxus::launch` and `dioxus::LaunchBuilder`. The same feature exposes `dioxus::ContextFn`, a `Send + Sync` closure that returns a boxed trait object.

```toml
[dependencies]
dioxus = { version = "0.7.4", default-features = false, features = ["launch", "web"] }
```

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Cargo feature for bundled asset resolution
Version boundary: unversioned, documented as of 2026-03-28

Enable the `asset` feature to use `dioxus::asset_resolver` for cross-platform resolution of assets in Dioxus bundles.

```toml
[dependencies]
dioxus = { version = "0.7.4", default-features = false, features = ["asset"] }
```

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Cargo features for CLI configuration and developer tools
Version boundary: unversioned, documented as of 2026-03-28

Enable `cli-config` to import `dioxus::cli_config` and `devtools` to import `dioxus::devtools`.

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Cargo feature for the tracing subscriber
Version boundary: unversioned, documented as of 2026-03-28

The `logger` feature enables Dioxus's default tracing subscriber and exposes `dioxus::logger`.

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Cargo feature for RSX hot reloading
Version boundary: unversioned, documented as of 2026-03-28

The `hot-reload` feature enables RSX hot reloading in renderers that support it and is on by default.

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Subsecond re-export
Version boundary: unversioned, documented as of 2026-03-28

The main `dioxus` crate re-exports Subsecond, so you can call `dioxus::subsecond::call` through your existing Dioxus dependency.

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Cargo features for server APIs and SSR
Version boundary: unversioned, documented as of 2026-04-06

The `server` feature exposes `dioxus::serve` and the `dioxus::server` re-export. Enable `ssr` to access the rendering APIs under `dioxus::ssr`.

```toml
[dependencies]
dioxus = { version = "0.7.5", default-features = false, features = ["ssr"] }
```

Source: <https://docs.rs/dioxus/0.7.5/dioxus/>

### Configuration macro re-export
Version boundary: unversioned, documented as of 2026-04-06

Use `dioxus::config_macros` to access `dioxus-config-macros` through the main crate without adding a separate dependency or enabling a Cargo feature.

Source: <https://docs.rs/dioxus/0.7.5/dioxus/>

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

### Devtools dependency in web builds

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

The `dioxus-web` dependency on `dioxus-devtools` is now optional.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>
