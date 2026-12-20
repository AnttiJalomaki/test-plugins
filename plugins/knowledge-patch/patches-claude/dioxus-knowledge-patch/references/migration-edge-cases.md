# Migration Notes and Edge Cases

- [Upgrading component and event code](#upgrading-component-and-event-code)
- [Updating asset and fullstack APIs](#updating-asset-and-fullstack-apis)
- [Updating dependencies and re-exports](#updating-dependencies-and-re-exports)
- [Prerelease 0.8.0-alpha.0](#prerelease-080-alpha0)
- [Prerelease 0.8.0-alpha.1](#prerelease-080-alpha1)
- [Prerelease 0.8.0-alpha.2](#prerelease-080-alpha2)
- [Prerelease 0.8.0-alpha.3](#prerelease-080-alpha3)
- [Prerelease 0.8.0-alpha.4](#prerelease-080-alpha4)

## Upgrading component and event code

### Replacing Fermi atoms
Version boundary: Changed in 0.5

Replace a Fermi atom with `static COUNT: GlobalSignal<i32> = Signal::global(|| 0);`. Reading `COUNT` during rendering subscribes that component, so rendering can use `rsx! { "{COUNT}" }` without a separate `use_read_atom` call.

Source: <https://dioxuslabs.com/blog/release-050>

### Runtime calls and owned elements
Version boundary: Changed in 0.5.0

With the component `Scope` parameter gone, runtime functions can be called directly in event handlers and spawned futures, for example `spawn(async { let theme: String = consume_context(); println!("{theme}"); });` from a component with a `String` in context. An `Element` is now `'static`, so it can be stored in a hook or provided through context.

Source: <https://dioxuslabs.com/blog/release-050#goodbye-scopes-and-lifetimes>

### Fallible components and event handlers
Version boundary: Changed in 0.6

`Element` now holds a `Result`, so standard errors can propagate to the nearest `ErrorBoundary` with `?`, for example `let value: f64 = input.parse()?;` in a component. An async event handler can likewise use `request_data().await?` and finish with `Ok(())`. Replace `VNode::None` with `rsx! {}` for empty output.

Source: <https://dioxuslabs.com/blog/release-060>

### Synchronous default prevention
Version boundary: Changed in 0.6

Replace `dioxus_prevent_default: "onclick"` with `onclick: move |event| event.prevent_default()`. Synchronous event dispatch, including on desktop, lets the handler decide whether to cancel the default action.

Source: <https://dioxuslabs.com/blog/release-060#synchronous-prevent-default>

### Default prevention in asynchronous handlers
Version boundary: Changed in 0.7.0

`prevent_default()` must be called synchronously to have an effect. If a handler returns a future, cancel the default action before returning that future.

Source: dioxus-0.7.0.md

### Default form submission
Version boundary: Changed in 0.7

Form submissions now proceed by default unless the `onsubmit` handler calls `prevent_default()`. The desktop renderer separately prevents all page navigation, including form submissions.

```rust
rsx! {
    form {
        onsubmit: |event| event.prevent_default(),
        button { type: "submit", "Submit" }
    }
}
```

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

## Updating asset and fullstack APIs

### Stable cross-platform assets
Version boundary: Changed in 0.6

Update 0.5 Manganis calls to the 0.6 `asset!` API, for example `rsx! { img { src: asset!("/assets/photo.png") } }`. The CLI also bundles and optimizes assets declared with `asset!` inside dependency crates, so libraries can ship their own images and stylesheets.

Source: <https://dioxuslabs.com/blog/release-060#stabilizing-manganis-asset-system>

### Manganis asset options
Version boundary: Changed in 0.7

Use `AssetOptions::image()` in place of `ImageAssetOptions::new()`. Manganis now uses a single `AssetOptionsBuilder` for asset variants.

```rust
use manganis::{asset, Asset, AssetOptions, ImageFormat};

const AVIF_ASSET: Asset =
    asset!("/assets/image.png", AssetOptions::image().with_format(ImageFormat::Avif));
```

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### Dioxus server-function error type
Version boundary: Changed in 0.7

The Dioxus-specific `ServerFnError` can be converted into `dioxus::Error`. You may need to update imports that still refer to the generic `server_fn` error.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### JSON server-function arguments
Version boundary: Changed in 0.7

Server functions encode arguments as JSON by default, which supports nested and empty data structures. Update integrations that send URL-encoded form bodies to send JSON, or retain form encoding on the endpoint with `#[server(protocol = Http<PostUrl, Json>)]`.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

## Updating dependencies and re-exports

### `use_drop` in the prelude
Version boundary: Added in 0.7.2

The `dioxus::prelude::*` import now brings `use_drop` into scope.

Source: dioxus-0.7.2.md

### Refreshing dependencies after upgrading
Version boundary: Changed in 0.7.5

The release corrects minimum dependency requirements in the affected crates, including a minimum of `futures` 0.3.32. The main `dioxus` crate stayed at its previous version, so the release recommends running `cargo update` manually to refresh `Cargo.lock`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.5>

### Configuration macro re-export
Version boundary: unversioned, documented as of 2026-04-06

Use `dioxus::config_macros` to access `dioxus-config-macros` through the main crate without adding a separate dependency or enabling a Cargo feature.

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

### Public dependency versions
Version boundary: Changed in 0.7

Dioxus uses Wry 0.52, Axum 0.8, and `server_fn` 0.7 in public APIs or re-exports. If you rely on these crates, you may need to update your dependencies.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

## Prerelease 0.8.0-alpha.0

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

### Rust edition
Version boundary: Changed in 0.8.0-alpha.0

Dioxus now builds with Rust edition 2024.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Non-exhaustive component props
Version boundary: Changed in 0.8.0-alpha.0

`#[component]` marks generated props `#[non_exhaustive]`. Downstream crates cannot construct those props with struct literals.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Custom linker on Windows
Version boundary: Removed in 0.8.0-alpha.0

Dioxus removed `rust-lld` as a custom linker on Windows.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

## Prerelease 0.8.0-alpha.1

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

### Dioxus 0.7 asset fallback
Version boundary: Removed in 0.8.0-alpha.1

Dioxus removes the compatibility fallback for 0.7 assets.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

## Prerelease 0.8.0-alpha.2

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### RSX builders and HTML element names
Version boundary: Changed in 0.8.0-alpha.2

`rsx!` expands to a const builder API that you can call directly. HTML elements are trait-based, and `dioxus::html::define_elements!` defines your own elements. Element builders are ordinary Rust items outside the old `dioxus_elements` namespace, so qualify names that collide with local items. For a crate with a `main` function, use `rsx! { html::main {} }`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.2>

## Prerelease 0.8.0-alpha.3

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Linux desktop libxdo dependency
Version boundary: Removed in 0.8.0-alpha.3

Remove `linux-libxdo` from the `dioxus-desktop` feature list. Linux builds can also drop the `libxdo-dev` system package.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### Security dependency version floors
Version boundary: Changed in 0.8.0-alpha.3

The release raises the minimum versions of rustls, webbrowser, and plist to exclude vulnerable releases from downstream resolution. Updated dependencies include rustls 0.23.46, h2 0.4.20, and webbrowser 1.2.4.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

## Prerelease 0.8.0-alpha.4

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Renderer-independent `dioxus-core` crate
Version boundary: Added in 0.8.0-alpha.4

UI libraries can depend on the new `dioxus-core` facade for VirtualDOM, `rsx!`, signals, hooks, stores, HTML, and document APIs. Its default features cover everything except `ssr` and `wasm-split`.

```toml
[dependencies]
dioxus-core = "=0.8.0-alpha.4"
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### VirtualDOM crate and import names
Version boundary: Changed in 0.8.0-alpha.4

The former `dioxus-core`, `dioxus-core-macro`, and `dioxus-core-template` crates become `dioxus-vdom`, `dioxus-vdom-macro`, and `dioxus-vdom-template`, respectively. Update `dioxus::dioxus_core` imports to `dioxus::dioxus_vdom`, or use the existing `dioxus::core` and `dioxus::core_macro` paths for the VirtualDOM and macros.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Const vector and CLI wire-format crate names
Version boundary: Changed in 0.8.0-alpha.4

Update direct dependencies on `dioxus-const-vec` to `const-array-vec` and on `dioxus-dx-wire-format` to `dx-wire-format`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Removal of `dioxus-base-types`
Version boundary: Removed in 0.8.0-alpha.4

Import `event_bubbles` from `dioxus_html` and `HotReloadingContext` from `dioxus_rsx_hotreload`. Remove uses of `AnyFmtMarker` and the `dioxus` feature on `manganis` and `manganis-core`, and rename the `dioxus-html` feature `hot-reload-context` to `hot-reload`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Cargo aliases for `dioxus`
Version boundary: Changed in 0.8.0-alpha.4

The VirtualDOM and router macros resolve `dioxus` when the dependency is renamed in `Cargo.toml`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>
