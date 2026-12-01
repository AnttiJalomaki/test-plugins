# Migration Notes and Edge Cases

Use the topic sections below; parenthetical labels preserve the source context for version-specific guidance and examples.

## Crate names, imports, and dependency compatibility

### Renderer-independent `dioxus-core` facade (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

UI libraries can depend on `dioxus-core` for the VirtualDOM, `rsx!`, signals, hooks, stores, HTML, and document APIs. The default features cover those APIs, and `ssr` and `wasm-split` are opt-in. [Facade crate](https://github.com/DioxusLabs/dioxus/pull/6024)

```toml
[dependencies]
dioxus-core = "=0.8.0-alpha.4"
```

### VirtualDOM crate and import renames (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

For direct dependencies on the former VirtualDOM crates, migrate `dioxus-core` to `dioxus-vdom`, `dioxus-core-macro` to `dioxus-vdom-macro`, and `dioxus-core-template` to `dioxus-vdom-template`. Change `dioxus::dioxus_core` imports to `dioxus::dioxus_vdom`, or continue using the `dioxus::core` and `dioxus::core_macro` re-exports. [VirtualDOM crate renames](https://github.com/DioxusLabs/dioxus/pull/6021)

### Utility crate renames (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Update direct dependencies and imports from `dioxus-const-vec` to `const-array-vec` and from `dioxus-dx-wire-format` to `dx-wire-format`. [Array vector crate](https://github.com/DioxusLabs/dioxus/pull/6144) · [Wire format crate](https://github.com/DioxusLabs/dioxus/pull/6055)

### Cargo aliases for `dioxus` (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

The VirtualDOM and router macros resolve Cargo aliases for the `dioxus` dependency, so you can rename its dependency key with `package = "dioxus"`. [Macro crate resolution](https://github.com/DioxusLabs/dioxus/pull/6023)

### Removal of `dioxus-base-types` (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Import `event_bubbles` from `dioxus_html` and `HotReloadingContext` from `dioxus_rsx_hotreload`. Remove uses of `AnyFmtMarker` and the `dioxus` feature on `manganis` and `manganis-core`, and replace `dioxus-html`'s `hot-reload-context` feature with `hot-reload`. [Base types migration](https://github.com/DioxusLabs/dioxus/pull/6054)

### Router streaming feature removal (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Remove `streaming` from `dioxus-router`'s Cargo features. The router dependency now points from `dioxus-fullstack-core` to `dioxus-router`. [Router dependency change](https://github.com/DioxusLabs/dioxus/pull/6022)

### Optional web devtools dependency (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

`dioxus-devtools` is now optional in `dioxus-web`, so custom web builds can omit the dependency. [Web devtools dependency](https://github.com/DioxusLabs/dioxus/pull/6028)

### Imports that changed (0.7.0)

Replace the removed `dioxus-lib` crate with `dioxus` and migrate `ReadOnlySignal<T>` props to `ReadSignal<T>`. Import `schedule_update` and `schedule_update_any` explicitly when needed, since they left the prelude.

### Cargo features for former `dioxus-lib` users (0.7)

To preserve the former `dioxus-lib` feature selection, enable `lib` with default features disabled. [Migration guide](https://dioxuslabs.com/learn/0.7/migration/to_07/#dioxuslib-removed)

```toml
[dependencies]
dioxus = { version = "0.7", default-features = false, features = ["lib"] }
```

### Explicit runtime imports (0.7)

Import `Runtime`, `queue_effect`, and `provide_root_context` explicitly because they left the prelude. On 0.7.0 this also applies to `use_drop`. [Migration guide](https://dioxuslabs.com/learn/0.7/migration/to_07/#items-removed-from-the-prelude)

### Component cleanup from the prelude (0.7.2)

Import the `use_drop` cleanup hook with `use dioxus::prelude::use_drop;`. It is also available through a glob import of the prelude.

### Server-function error imports (0.7)

Switch imports of `ServerFnError` from the `server_fn` crate to the Dioxus-provided type, which converts into `dioxus::Error`. [Migration guide](https://dioxuslabs.com/learn/0.7/migration/to_07/#custom-server-function-error-type)

### Wry and `server_fn` versions (0.7)

If your code depends directly on types exposed by Dioxus from Wry or `server_fn`, align those dependencies with Wry 0.52 and `server_fn` 0.7. [Migration guide](https://dioxuslabs.com/learn/0.7/migration/to_07/#transitive-dependency-updates)

### Wry version for desktop integrations (releases)

Dioxus 0.8.0-alpha.0 updates Wry to 0.54.4. Align a direct Wry dependency with the 0.54 series if your desktop integration uses Wry types from Dioxus. [Wry dependency update](https://github.com/DioxusLabs/dioxus/pull/5544)

### Rust edition 2024 (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Dioxus moved to Rust edition 2024. Building the crates from source requires a Rust toolchain with support for that edition. [Edition update](https://github.com/DioxusLabs/dioxus/pull/5502)

### Refresh locked dependencies (0.7.5)

Run `cargo update` if older dependencies in `Cargo.lock` prevent the project from compiling. The affected crates now declare the versions they require, such as `futures` 0.3.32, so refresh the lockfile even if the top-level `dioxus` crate is already current. [Release notes](https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.5)

### Patched network dependencies (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

When upgrading to alpha.3, check that the lockfile resolves the patched `h2` 0.4.20 or newer. This release also raises dependency minimums for `rustls` to 0.23.46 and `webbrowser` to 1.2.4, and raises the minimum for `plist`. [Dependency security updates](https://github.com/DioxusLabs/dioxus/pull/5938)

## Component, event, asset, and renderer migrations

### Non-exhaustive component props (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Props generated by `#[component]` are now `#[non_exhaustive]`. From another crate, use the component through RSX in place of constructing its props with a struct literal, and include `..` when destructuring the props. [Component props change](https://github.com/DioxusLabs/dioxus/pull/5422)

### Synchronous default prevention (0.6)

Replace `dioxus_prevent_default` with `event.prevent_default()` in the synchronous part of the handler. For example, call it in a button’s `onclick` handler to cancel the default click action. The 0.6 release notes show that handlers can make this decision per event.

### Form button default handling (0.7.0)

A button with a Dioxus `onclick` handler inside a form has its default click action suppressed. Handle submission on the form's `onsubmit` event when the intended action is to submit.

### Form submission defaults (0.7)

In 0.6, form submission was blocked by default and calling `prevent_default()` on a submit event allowed submission. In 0.7, web forms submit by default, so an `onsubmit` handler that only reads the fields can trigger a page load. Call `prevent_default()` synchronously on the submit event to cancel submission. The 0.7 desktop renderer separately blocks navigation, including navigation from form submissions. [Migration guide](https://dioxuslabs.com/learn/0.7/migration/to_07/#form-submission-behavior)

### Removal of the 0.7 asset fallback (0.8.0-alpha.1)

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

When upgrading from 0.7, migrate any asset references that depend on the 0.7 fallback to the current asset pipeline. [Fallback removal](https://github.com/DioxusLabs/dioxus/pull/5576)

### Named keyboard keys (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

In alpha.3, match `Key::Named(NamedKey::Enter)` in place of `Key::Enter`. Import `NamedKey` alongside `Key` from `dioxus::prelude`, `dioxus_html`, or `dioxus_native::prelude`. [Keyboard migration](https://github.com/DioxusLabs/dioxus/pull/5934)

```rust
use dioxus::prelude::{Key, NamedKey};

fn is_enter(key: Key) -> bool {
    matches!(key, Key::Named(NamedKey::Enter))
}
```

### Custom renderer attribute values (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

In alpha.3, update `WriteMutations::set_attribute` to take `BorrowedAttributeValue<'_>` in place of `&AttributeValue`. Handle `BorrowedAttributeValue::Text` as a borrowed `&str` and remove the `Listener` match arm. [Mutation attribute API](https://github.com/DioxusLabs/dioxus/pull/5945)

### Desktop window events and feature flags (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Alpha.3 uses tao 0.37 and Wry 0.57. Handle `Suspended` and `Resumed` via `WindowEvent` in the tao re-export, drop the now-redundant desktop `transparent` and `fullscreen` Cargo flags, and set a newer Windows deployment baseline if you previously supported Windows 7. [Desktop dependency migration](https://github.com/DioxusLabs/dioxus/pull/5936)

### Linux desktop menu dependencies (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

In alpha.2, enable `linux-libxdo` on a direct `dioxus-desktop` dependency to use the predefined Copy, Cut, Paste, or Select All items on Linux. Alpha.3 removes the feature and the `libxdo-dev` build dependency, so remove both from your configuration when upgrading. [Alpha.2 opt-in](https://github.com/DioxusLabs/dioxus/pull/5749) · [Alpha.3 removal](https://github.com/DioxusLabs/dioxus/pull/5934)

```toml
[dependencies]
dioxus-desktop = { version = "=0.8.0-alpha.2", features = ["linux-libxdo"] }
```

### Terminal renderer deprecation (docsite-beyond)

The `dioxus-tui` renderer is deprecated. Its source is in the `legacy` branch of Blitz under `packages/dioxus-tui`.

## Explicit Cargo features and re-exports

### Fullstack Cargo features (0.6)

Enable `dioxus/fullstack` in both builds, `dioxus/web` for the WASM client, and `dioxus/server` for the backend. In a 0.5 project, update the `server` feature mapping from `dioxus/axum` to `dioxus/server`.

```toml
[dependencies]
dioxus = { version = "0.6", features = ["fullstack"] }

[features]
web = ["dioxus/web"]
server = ["dioxus/server"]
```

### Shared feature gate for document and history (0.6.0)

The `document` Cargo feature exposes both `dioxus::document` and `dioxus::history`. Enable it when using either module with default features disabled.

```toml
[dependencies]
dioxus = { version = "0.6", default-features = false, features = ["document"] }
```

### Third-party renderer feature (0.7.3-update-2)

Enable `third-party-renderer` when your app supplies its own renderer and leaves the built-in renderer features disabled. This suppresses the warning about having no active platform.

```toml
[dependencies]
dioxus = { version = "0.7.3", features = ["third-party-renderer"] }
```

### Launch API feature gate (0.7.3-update-2)

When configuring Dioxus with `default-features = false`, enable `launch` to make `dioxus::launch` and `dioxus::LaunchBuilder` available. Cargo renderer features determine which platform `dioxus::launch` runs.

### Stores under the `signals` feature (0.7.3-update-2)

The `signals` Cargo feature exposes both `dioxus::signals` and `dioxus::stores`. Enable it to use the store re-export in a build with default features disabled.

### Router platform features (0.7.3-update-2)

The `router` Cargo feature exposes `dioxus::router` and activates its integrations for the selected platform. For a web app with routing, enable `web` and `router`.

### Bundle asset resolver (0.7.3-update-2)

Enable the `asset` Cargo feature to use `dioxus::asset_resolver` for resolving bundled asset paths across platforms.

### CLI configuration and development tool re-exports (0.7.4-update-2)

Enable `cli-config` for `dioxus::cli_config` and `devtools` for `dioxus::devtools`. [Crate re-exports](https://docs.rs/dioxus/0.7.4/dioxus/#reexports)

```toml
[dependencies]
dioxus = { version = "0.7.4", features = ["cli-config", "devtools"] }
```

### RSX hot reload with default features disabled (0.7.5-update-2)

Enable the `hot-reload` Cargo feature explicitly when using `default-features = false` to retain RSX hot reload on renderers that support it. [Crate features](https://docs.rs/dioxus/0.7.5/dioxus/#dioxus-crate-features)

### Direct SSR imports (0.7.5-update-2)

Enable the `ssr` Cargo feature to use the standalone server-side rendering API through `dioxus::ssr`. [Crate re-exports](https://docs.rs/dioxus/0.7.5/dioxus/#reexports)

### Subsecond re-export (0.7.5-update-2)

Import `dioxus::subsecond` to access the hot-patching library through your existing Dioxus dependency. [Crate re-exports](https://docs.rs/dioxus/0.7.5/dioxus/#reexports)

### Default tracing subscriber (0.7.6-update-2)

If you disable Dioxus's default Cargo features, enable `logger` to make its default tracing subscriber available through `dioxus::logger`. [Crate features](https://docs.rs/dioxus/0.7.6/dioxus/#dioxus-crate-features)

```toml
[dependencies]
dioxus = { version = "0.7.6", default-features = false, features = ["logger"] }
```

### Context providers for launch integrations (0.7.9-update-2)

Use `dioxus::ContextFn` to type a context provider passed at launch. A provider is a `Send + Sync` closure that returns a boxed trait object. The `launch` Cargo feature exposes both `ContextFn` and `LaunchFn`. [Launch types](https://docs.rs/dioxus/0.7.9/dioxus/#types)

### Configuration macros through the main crate (0.7.9-update-2)

Import macros from `dioxus::config_macros` to use the `dioxus-config-macros` re-export. This path is available with default features disabled. [Crate re-exports](https://docs.rs/dioxus/0.7.9/dioxus/#reexports)

### Cargo features for RSX imports (dioxus-0.8.0-alpha.1-docs)

> **Prerelease (`dioxus-0.8.0-alpha.1-docs`):** This guidance may change before stable release.

When selecting features explicitly, enable `macro` to expose `dioxus::core_macro` and `html` for Dioxus's built-in HTML elements in RSX. [Crate features](https://docs.rs/dioxus/0.8.0-alpha.1/dioxus/#dioxus-crate-features) · [Re-exports](https://docs.rs/dioxus/0.8.0-alpha.1/dioxus/#reexports)

```toml
[dependencies]
dioxus = { version = "0.8.0-alpha.1", default-features = false, features = ["macro", "html"] }
```

### Explicit event imports (dioxus-0.8.0-alpha.1-docs)

> **Prerelease (`dioxus-0.8.0-alpha.1-docs`):** This guidance may change before stable release.

Use `dioxus::events` to import Dioxus event types directly. [Events module](https://docs.rs/dioxus/0.8.0-alpha.1/dioxus/events/index.html)

### Feature gate for custom server startup (dioxus-0.8.0-alpha.1-docs)

> **Prerelease (`dioxus-0.8.0-alpha.1-docs`):** This guidance may change before stable release.

Enable Dioxus's `server` Cargo feature in the backend build to expose `dioxus::serve` for your custom Axum router. [Functions](https://docs.rs/dioxus/0.8.0-alpha.1/dioxus/#functions)

### Warnings crate re-export (dioxus-0.8.0-alpha.1-docs)

> **Prerelease (`dioxus-0.8.0-alpha.1-docs`):** This guidance may change before stable release.

Enable the `warnings` Cargo feature to use the `warnings` crate through `dioxus::warnings`. [Re-exports](https://docs.rs/dioxus/0.8.0-alpha.1/dioxus/#reexports)

### Cargo feature for Android and iOS (release-supplemental)

When selecting the renderer through Cargo, enable `dioxus/mobile` for Android and iOS builds launched with `dioxus::launch`. [Crate features](https://docs.rs/dioxus/0.7/dioxus/#dioxus-crate-features)

```toml
[dependencies]
dioxus = { version = "0.7", features = ["mobile"] }
```
