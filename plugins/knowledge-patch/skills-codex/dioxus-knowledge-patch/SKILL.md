---
name: dioxus-knowledge-patch
description: "Dioxus"
---

# Dioxus knowledge patch

## References

- [Assets, Styling, RSX, and UI Escape Hatches](references/assets-styling-ui.md)
- [CLI, Platforms, Bundling, and Tooling](references/cli-platforms-bundling.md)
- [Components, Reactivity, Events, and Hooks](references/components-reactivity.md)
- [Ecosystem SDK and Styled Components](references/ecosystem-sdk-components.md)
- [Fullstack, Server Functions, Routing, and Navigation](references/fullstack-routing.md)
- [Migration Notes and Edge Cases](references/migration-edge-cases.md)
- [Renderers, Testing, Hot-Patching, and Internals](references/renderers-testing-internals.md)

## Breaking changes and deprecations

### Runtime calls and owned elements
Version boundary: Changed in 0.5.0

With the component `Scope` parameter gone, runtime functions can be called directly in event handlers and spawned futures, for example `spawn(async { let theme: String = consume_context(); println!("{theme}"); });` from a component with a `String` in context. An `Element` is now `'static`, so it can be stored in a hook or provided through context.

Source: <https://dioxuslabs.com/blog/release-050#goodbye-scopes-and-lifetimes>

### Replacing Fermi atoms
Version boundary: Changed in 0.5

Replace a Fermi atom with `static COUNT: GlobalSignal<i32> = Signal::global(|| 0);`. Reading `COUNT` during rendering subscribes that component, so rendering can use `rsx! { "{COUNT}" }` without a separate `use_read_atom` call.

Source: <https://dioxuslabs.com/blog/release-050>

### Read-only signal type
Version boundary: Deprecated in 0.7.0

Replace `ReadOnlySignal<T>` with `ReadSignal<T>` for read-only signal props. `ReadSignal` defaults to unsynchronized storage.

Source: dioxus-0.7.0.md

### Replacement for `dioxus-lib`
Version boundary: Removed in 0.7

Depend on `dioxus` with the `lib` feature and change `dioxus_lib` imports to `dioxus`.

```toml
[dependencies]
dioxus = { version = "0.7", default-features = false, features = ["lib"] }
```

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### Scheduler functions leave the prelude
Version boundary: Removed in 0.7.0

Import `schedule_update` and `schedule_update_any` explicitly. Dioxus removed both functions from the prelude.

Source: dioxus-0.7.0.md

### Explicit imports for prelude items
Version boundary: Removed in 0.7

Import `Runtime`, `queue_effect`, and `provide_root_context` explicitly. Code targeting the initial 0.7 release also needs an explicit `use_drop` import.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### `use_drop` in the prelude
Version boundary: Added in 0.7.2

The `dioxus::prelude::*` import now brings `use_drop` into scope.

Source: dioxus-0.7.2.md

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

### Dioxus server-function error type
Version boundary: Changed in 0.7

The Dioxus-specific `ServerFnError` can be converted into `dioxus::Error`. You may need to update imports that still refer to the generic `server_fn` error.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### JSON server-function arguments
Version boundary: Changed in 0.7

Server functions encode arguments as JSON by default, which supports nested and empty data structures. Update integrations that send URL-encoded form bodies to send JSON, or retain form encoding on the endpoint with `#[server(protocol = Http<PostUrl, Json>)]`.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### TUI renderer deprecation
Version boundary: unversioned, documented as of 2026-12-20

The TUI renderer is deprecated and may be revisited once Blitz is more stable.

Source: dioxus-docsite-0.7-beyond.md

## Prerelease migration notes

### Installing the CLI from source

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.0

When building the CLI from source, you must install it with `--locked`.

```sh
cargo install dioxus-cli --version 0.8.0-alpha.0 --locked
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Installing the CLI without `--locked`

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.1

Source installs of the CLI can omit `--locked`.

```sh
cargo install dioxus-cli --version 0.8.0-alpha.1
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Dioxus 0.7 asset fallback

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Version boundary: Removed in 0.8.0-alpha.1

Dioxus removes the compatibility fallback for 0.7 assets.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### RSX builders and HTML element names

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.2

`rsx!` expands to a const builder API that you can call directly. HTML elements are trait-based, and `dioxus::html::define_elements!` defines your own elements. Element builders are ordinary Rust items outside the old `dioxus_elements` namespace, so qualify names that collide with local items. For a crate with a `main` function, use `rsx! { html::main {} }`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.2>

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

### Removal of `dioxus-base-types`

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Removed in 0.8.0-alpha.4

Import `event_bubbles` from `dioxus_html` and `HotReloadingContext` from `dioxus_rsx_hotreload`. Remove uses of `AnyFmtMarker` and the `dioxus` feature on `manganis` and `manganis-core`, and rename the `dioxus-html` feature `hot-reload-context` to `hot-reload`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Router dependency and streaming feature

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

`dioxus-fullstack-core` now depends on `dioxus-router`. Remove `streaming` from the `dioxus-router` feature list.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

## Common workflows

### Platform flags for `dx serve`
Version boundary: unversioned, documented as of 2026-05-01

Use `--web`, `--desktop`, `--ios`, or `--android` directly on `dx serve` to select the target platform.

```sh
dx serve --desktop
```

Source: <https://docs.rs/dioxus/0.7.7/dioxus/>

### Sharing signals through context
Version boundary: Changed in 0.5.0

Replace the dedicated shared-state hook with a signal in context. The provider and its descendants can use the same signal handle.

```rust
fn Parent() -> Element {
    let mut count = use_context_provider(|| Signal::new(0));
    rsx! {
        button { onclick: move |_| count += 1, "Increment" }
        Child {}
    }
}

fn Child() -> Element {
    let count = use_context::<Signal<i32>>();
    rsx! { "{count}" }
}
```

Source: <https://dioxuslabs.com/blog/release-050#smarter-subscriptions>

### Reactive fields and collections with stores
Version boundary: Added in 0.7.0

Derive `Store` on a data struct to generate field methods such as `state.items()`. The method returns a reactive handle to that field, and supported collection operations track changes to the individual items they affect.

```rust
#[derive(Store)]
struct State {
    items: Vec<String>,
}

fn remove_first(state: Store<State>) {
    let mut items = state.items();
    items.remove(0);
}
```

Source: <https://dioxuslabs.com/blog/release-070#stores---a-new-primitive-for-nested-reactive-state>

### Stable cross-platform assets
Version boundary: Changed in 0.6

Update 0.5 Manganis calls to the 0.6 `asset!` API, for example `rsx! { img { src: asset!("/assets/photo.png") } }`. The CLI also bundles and optimizes assets declared with `asset!` inside dependency crates, so libraries can ship their own images and stylesheets.

Source: <https://dioxuslabs.com/blog/release-060#stabilizing-manganis-asset-system>

### Axum server functions and explicit routes
Version boundary: Changed in 0.7.0

Use `dioxus::serve` as the entry point when the server app needs to hot-patch its Axum router. Server functions can use Axum handlers and bind path and query arguments directly in a method attribute.

```rust
#[get("/api/{name}/?age")]
async fn get_message(name: String, age: i32) -> Result<String> {
    Ok(format!("Hello {name}, you are {age} years old!"))
}
```

Source: <https://dioxuslabs.com/blog/release-070#dioxus-fullstack-overhaul>

### Converting a web starter to fullstack
Version boundary: unversioned, documented as of 2026-12-20

When converting a web starter, clear its default app feature list, enable `dioxus/fullstack`, and add an app feature named `server` that forwards to `dioxus/server`. Restart the dev server with an explicit platform using `dx serve --web` after the manifest change.

```toml
[dependencies]
dioxus = { version = "0.7.0", features = ["fullstack"] }

[features]
default = []
web = ["dioxus/web"]
server = ["dioxus/server"]
```

Source: dioxus-docsite-0.7-getting-started.md
