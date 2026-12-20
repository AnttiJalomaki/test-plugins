# Migration Notes and Edge Cases

## Crate and module imports

### Cargo feature for document and history re-exports
Version boundary: unversioned, documented as of 2024-12-09

For custom Cargo feature sets, `features = ["document"]` on the `dioxus` dependency exposes both `dioxus::document` and `dioxus::history`.

Source: <https://docs.rs/dioxus/0.6/dioxus/#reexports>

### `dioxus::Result` and `dioxus::Ok`
Version boundary: unversioned, documented as of 2024-12-09

Use `dioxus::Result<T>` for a result with `CapturedError` as its error type and `dioxus::Ok(value)` to construct a successful result without specifying the error type.

```rust
fn initial_count() -> dioxus::Result<u32> {
    dioxus::Ok(0)
}
```

Source: <https://docs.rs/dioxus/0.6/dioxus/#functions>

### Scheduler functions leave the prelude
Version boundary: Removed in 0.7.0

Import `schedule_update` and `schedule_update_any` explicitly. Dioxus removed both functions from the prelude.

Source: dioxus-0.7.0.md

### Cargo features for CLI configuration and developer tools
Version boundary: unversioned, documented as of 2026-03-28

Enable `cli-config` to import `dioxus::cli_config` and `devtools` to import `dioxus::devtools`.

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Cargo feature for the tracing subscriber
Version boundary: unversioned, documented as of 2026-03-28

The `logger` feature enables Dioxus's default tracing subscriber and exposes `dioxus::logger`.

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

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

### Replacement for `dioxus-lib`
Version boundary: Removed in 0.7

Depend on `dioxus` with the `lib` feature and change `dioxus_lib` imports to `dioxus`.

```toml
[dependencies]
dioxus = { version = "0.7", default-features = false, features = ["lib"] }
```

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### Explicit imports for prelude items
Version boundary: Removed in 0.7

Import `Runtime`, `queue_effect`, and `provide_root_context` explicitly. Code targeting the initial 0.7 release also needs an explicit `use_drop` import.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### Cargo features for hooks, signals, and RSX elements
Version boundary: unversioned, documented as of 2026-07-31

The `hooks`, `signals`, and `html` features are enabled by default and expose `dioxus::hooks`, `dioxus::signals`, and `dioxus::html`, respectively. The `html` feature provides the default RSX elements. Select these features explicitly to retain the three modules in a custom feature set.

```toml
[dependencies]
dioxus = { version = "0.8.0-alpha.1", default-features = false, features = ["hooks", "signals", "html"] }
```

Source: <https://docs.rs/dioxus/0.8.0-alpha.1/dioxus/>

> **Prerelease (`dioxus-0.8.0-alpha.1-docs`):** This guidance may change before stable release.

### Renderer-independent `dioxus-core` crate
Version boundary: Added in 0.8.0-alpha.4

UI libraries can depend on the new `dioxus-core` facade for VirtualDOM, `rsx!`, signals, hooks, stores, HTML, and document APIs. Its default features cover everything except `ssr` and `wasm-split`.

```toml
[dependencies]
dioxus-core = "=0.8.0-alpha.4"
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### VirtualDOM crate and import names
Version boundary: Changed in 0.8.0-alpha.4

The former `dioxus-core`, `dioxus-core-macro`, and `dioxus-core-template` crates become `dioxus-vdom`, `dioxus-vdom-macro`, and `dioxus-vdom-template`, respectively. Update `dioxus::dioxus_core` imports to `dioxus::dioxus_vdom`, or use the existing `dioxus::core` and `dioxus::core_macro` paths for the VirtualDOM and macros.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Const vector and CLI wire-format crate names
Version boundary: Changed in 0.8.0-alpha.4

Update direct dependencies on `dioxus-const-vec` to `const-array-vec` and on `dioxus-dx-wire-format` to `dx-wire-format`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Removal of `dioxus-base-types`
Version boundary: Removed in 0.8.0-alpha.4

Import `event_bubbles` from `dioxus_html` and `HotReloadingContext` from `dioxus_rsx_hotreload`. Remove uses of `AnyFmtMarker` and the `dioxus` feature on `manganis` and `manganis-core`, and rename the `dioxus-html` feature `hot-reload-context` to `hot-reload`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Configuration macros and SSR imports from `dioxus-core`
Version boundary: unversioned, documented as of 2026-11-27

When depending directly on the `dioxus-core` facade, use `dioxus_core::config_macros` for `dioxus-config-macros` and `dioxus_core::ssr` for `dioxus-ssr` when SSR support is enabled.

Source: <https://docs.rs/dioxus/0.8.0-alpha.4/dioxus/>

> **Prerelease (`0.8.0-alpha.4`):** This guidance may change before stable release.

### Android JNI alias in the prelude
Version boundary: Changed in 0.8.0-alpha.4

Importing the prelude on Android no longer brings the Manganis JNI alias into scope as `Result`.

Source: <https://github.com/DioxusLabs/dioxus/releases>

## Cargo and dependency compatibility

### No-platform warning in third-party renderer builds
Version boundary: unversioned, documented as of 2024-12-09

When no renderer is enabled in the `dioxus` crate, enable its `third-party-renderer` Cargo feature to suppress the warning about having no active platform.

```toml
[dependencies]
dioxus = { version = "0.6", default-features = false, features = ["third-party-renderer"] }
```

Source: <https://docs.rs/dioxus/0.6/dioxus/#dioxus-crate-features>

### Refreshing dependencies after upgrading
Version boundary: Changed in 0.7.5

The release corrects minimum dependency requirements in the affected crates, including a minimum of `futures` 0.3.32. The main `dioxus` crate stayed at its previous version, so the release recommends running `cargo update` manually to refresh `Cargo.lock`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.5>

### Rust edition
Version boundary: Changed in 0.8.0-alpha.0

Dioxus now builds with Rust edition 2024.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

### Security dependency version floors
Version boundary: Changed in 0.8.0-alpha.3

The release raises the minimum versions of rustls, webbrowser, and plist to exclude vulnerable releases from downstream resolution. Updated dependencies include rustls 0.23.46, h2 0.4.20, and webbrowser 1.2.4.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Devtools dependency in web builds
Version boundary: Changed in 0.8.0-alpha.4

The `dioxus-web` dependency on `dioxus-devtools` is now optional.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Cargo aliases for `dioxus`
Version boundary: Changed in 0.8.0-alpha.4

The VirtualDOM and router macros resolve `dioxus` when the dependency is renamed in `Cargo.toml`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Public dependency versions
Version boundary: Changed in 0.7

Dioxus uses Wry 0.52, Axum 0.8, and `server_fn` 0.7 in public APIs or re-exports. If you rely on these crates, you may need to update your dependencies.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>
