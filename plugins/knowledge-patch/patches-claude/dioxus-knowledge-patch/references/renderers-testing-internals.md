# Renderers, Testing, Hot-Patching, and Internals

- [Desktop windows and native integrations](#desktop-windows-and-native-integrations)
- [Dioxus Native and LiveView](#dioxus-native-and-liveview)
- [Custom renderers and VirtualDOM](#custom-renderers-and-virtualdom)
- [Hot reloading and Rust hot-patching](#hot-reloading-and-rust-hot-patching)
- [Testing and contributing](#testing-and-contributing)
- [RSX formatting and serialization](#rsx-formatting-and-serialization)
- [Prerelease 0.8.0-alpha.0](#prerelease-080-alpha0)
- [Prerelease 0.8.0-alpha.1](#prerelease-080-alpha1)
- [Prerelease 0.8.0-alpha.1 crate docs](#prerelease-080-alpha1-crate-docs)
- [Prerelease 0.8.0-alpha.2](#prerelease-080-alpha2)
- [Prerelease 0.8.0-alpha.3](#prerelease-080-alpha3)
- [Prerelease 0.8.0-alpha.4](#prerelease-080-alpha4)

## Desktop windows and native integrations

### Desktop custom asset handlers
Version boundary: Added in 0.5

Custom asset handlers can stream bytes directly from Rust to the Desktop webview without going through JavaScript.

Source: <https://dioxuslabs.com/blog/release-050>

### Desktop window geometry after rebuilds
Version boundary: Changed in 0.5.0

When Desktop development under `dx serve` requires a full recompile, open windows resume at their previous size and position.

Source: <https://dioxuslabs.com/blog/release-050#hot-reloading-by-default-and-develop-mode-for-desktop>

### Desktop integration with existing windows
Version boundary: Added in 0.6

Dioxus Desktop can use a child window to overlay UI on an existing WGPU or OpenGL window. You can also supply your own event loop when integrating with existing windows.

Source: <https://dioxuslabs.com/blog/release-060>

### Asynchronous desktop window creation
Version boundary: Changed in 0.7.0

Await the result of Desktop's `new_window` call when opening an additional window.

Source: dioxus-0.7.0.md

### Desktop window setup before webview creation
Version boundary: Added in 0.7.1

Register a `with_on_window_ready` callback to modify the native Desktop window before its webview is created.

Source: dioxus-0.7.1.md

### Asynchronous Desktop file dialogs
Version boundary: Changed in 0.7.1

Desktop file dialogs run asynchronously when using Tokio.

Source: dioxus-0.7.1.md

### Closing the last Desktop window
Version boundary: Changed in 0.7.2

Desktop now honors `exit_on_last_window_close` when the last window closes through `UserWindowEvent::CloseWindow`.

Source: dioxus-0.7.2.md

### Native mobile FFI
Version boundary: Added in 0.7.4

Use `manganis::ffi` for native plugins written in Kotlin, Java, or Swift. Dioxus bundles the relevant source files and generates the Rust interfaces.

Source: dioxus-0.7.4.md

### Showing the main window from the tray
Version boundary: Added in 0.7.4

Desktop apps can configure whether clicking the tray icon shows the main app window.

Source: dioxus-0.7.4.md

### Native plugin extern blocks
Version boundary: unversioned, documented as of 2026-12-20

The native plugin design puts the source directory on an `extern "Swift"` or `extern "Kotlin"` block and uses `type` to declare foreign objects. Arguments must be pointer-like or convertible between the languages, and Rust cannot use headers or other outputs produced by the later native compilation step.

```rust
#[manganis::ffi("/src/ios")]
extern "Swift" {
    pub type SomeSwiftObject;
    pub fn do_thing_with_swift_object_swift(this: &SomeSwiftObject) -> Option<u32>;
}
```

Source: 11-NATIVE-PLUGIN-FFI.md

## Dioxus Native and LiveView

### LiveView router support
Version boundary: Added in 0.5

The Dioxus router works out of the box in LiveView apps.

Source: <https://dioxuslabs.com/blog/release-050>

### Dioxus Native rendering
Version boundary: Added in 0.7.0

Dioxus Native renders HTML and CSS through Blitz and WGPU without a webview, with support for accessibility, events, and asset loading. Blitz is a work in progress with partial CSS support and limitations on pages that depend on JavaScript.

Source: <https://dioxuslabs.com/blog/release-070#dioxus-native-and-blitz>

### Dioxus Native without networking
Version boundary: Changed in 0.7.1

Dioxus Native can run with its `net` Cargo feature disabled.

Source: dioxus-0.7.1.md

### Dioxus Native on the iOS Simulator
Version boundary: Changed in 0.7.1

Dioxus Native apps can run on the iOS Simulator.

Source: dioxus-0.7.1.md

### Dioxus Native prelude
Version boundary: Added in 0.7.3

Dioxus Native exposes a prelude through `use dioxus_native::prelude::*;`.

Source: dioxus-0.7.3.md

### Hosting a VirtualDOM for each LiveView connection
Version boundary: unversioned, documented as of 2026-12-20

Pass the client's WebSocket and a VirtualDOM factory to `LiveViewPool::launch_virtualdom`, for example `pool.launch_virtualdom(ws, || VirtualDom::new(App))`. The pool runs a separate VirtualDOM for each connected client.

Source: 06-RENDERERS.md

### LiveView support status
Version boundary: unversioned, documented as of 2026-12-20

LiveView remains supported. Development has been deprioritized in favor of Fullstack, and LiveView may be removed in the future.

Source: dioxus-docsite-0.7-beyond.md

### LiveView browser history
Version boundary: unversioned, documented as of 2026-12-20

The Dioxus router does not integrate with browser history when using the LiveView renderer.

Source: dioxus-docsite-0.7-guides-platforms.md

### Client-side event handlers in LiveView
Version boundary: unversioned, documented as of 2026-12-20

LiveView sends interactions through the server by default, which can make controlled inputs feel slow. Use a quoted HTML event attribute to run JavaScript in the browser when the event fires.

```rust
rsx! {
    input { "oninput": "console.log('input changed!')" }
}
```

Source: dioxus-docsite-0.7-guides-platforms.md

## Custom renderers and VirtualDOM

### Document and history integration for renderers
Version boundary: Added in 0.6

A renderer can implement the `Document` trait from `dioxus-document` to support document components and `eval`. The separate `dioxus-history` abstraction lets renderers support `Link` and `Router` without a dedicated feature flag in `dioxus-router`.

Source: <https://dioxuslabs.com/blog/release-060#smaller-changes>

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

### Owned callbacks in custom renderers
Version boundary: Changed in 0.7

Custom renderers should match the HTML event-handler parameter type for consistency.

```rust
impl ::dioxus_core::prelude::SuperInto<::dioxus_core::ListenerCallback<$data>, __Marker>
```

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### Scope ID of the app component
Version boundary: unversioned, documented as of 2026-12-20

Use `ScopeId::APP` when a `VirtualDom` integration needs to target the app's root component. `ScopeId::ROOT` identifies the framework wrapper above the default suspense and error boundaries.

Source: 01-CORE.md

### Custom renderer mutation stack and node IDs
Version boundary: unversioned, documented as of 2026-12-20

Start with the renderer's root on the mutation stack and register it as `ElementId(0)`, keeping an ID-to-node mapping that can handle IDs reclaimed after removal. `LoadTemplate` pushes a clone of a template root with placeholders for dynamic nodes, `CreatePlaceholder` and `CreateTextNode` push new nodes, and append, insert, and replacement mutations pop the nodes they place in the tree.

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### Custom renderer event loop
Version boundary: unversioned, documented as of 2026-12-20

Apply the initial rebuild's mutations, then listen for both native input and internal VirtualDOM work via `wait_for_work()`. Register listeners as directed by the mutations and translate native events into Dioxus events targeted at the corresponding element IDs.

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### Element namespaces in custom renderers
Version boundary: unversioned, documented as of 2026-12-20

A custom renderer can define its own elements and attributes while using Dioxus components and state. It must handle the namespaces it introduces.

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### Thread affinity when rendering a VirtualDom on the server
Version boundary: unversioned, documented as of 2026-12-20

A `VirtualDom` must stay on its original thread. In handlers that require `Send`, render it to a `String` and let it go out of scope before an `.await`. For retained-state rendering, run the `VirtualDom` on its own thread and communicate over channels, or use a pool of virtual DOMs.

Source: dioxus-docsite-0.7-guides.md

## Hot reloading and Rust hot-patching

### Hot-reloading nested RSX and component props
Version boundary: Changed in 0.6

RSX hot reloading now covers nested loop and conditional bodies, component children, formatted strings in text, attributes, and props, and literal prop values such as numbers and booleans. Existing Rust expressions can move or be copied within RSX, and iOS and Android now hot-reload RSX and bundled assets.

Source: <https://dioxuslabs.com/blog/release-060#completely-revamped-hot-reloading>

### Runtime Rust hot-patching
Version boundary: Added in 0.7.0

With `dx serve --hot-patch`, Dioxus components and server functions have built-in patch points on web, desktop, iOS, and Android, and other Rust projects can add their own with `subsecond::call(|| tick())`. If a patch adds or removes struct fields, frameworks should safely migrate or dispose of existing values themselves.

Source: <https://dioxuslabs.com/blog/release-070#rust-hot-patching-with-subsecond>

### Cargo feature for RSX hot reloading
Version boundary: unversioned, documented as of 2026-03-28

The `hot-reload` feature enables RSX hot reloading in renderers that support it and is on by default.

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Subsecond re-export
Version boundary: unversioned, documented as of 2026-03-28

The main `dioxus` crate re-exports Subsecond, so you can call `dioxus::subsecond::call` through your existing Dioxus dependency.

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Rust hot-patching in Cargo workspaces
Version boundary: Changed in 0.7.4

Rust hot-patching works in Cargo workspace builds.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.4>

### Linux linker search paths during hot-patching
Version boundary: Changed in 0.7.5

On Linux, Dioxus forwards the configured `-B` linker search path to both thin and patch link commands.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.5>

### Experimental hot-patching flag spelling
Version boundary: unversioned, documented as of 2026-05-08

The crate documentation shows `dx serve --hotpatch` for experimental Rust hot-patching during development.

Source: <https://docs.rs/dioxus/0.7.9/dioxus/>

### Rust hot-patching with different binary and package names
Version boundary: Changed in 0.7.10

Rust hot-patching now works when a binary target's crate name differs from its Cargo package name.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.10>

### Thread-local state during Rust hot-patching
Version boundary: unversioned, documented as of 2026-12-20

Subsecond resets thread-local variables in the tip crate to their initial values when a new patch is applied.

Source: 07-HOTRELOAD.md

### Globals and crate scope during Rust hot-patching
Version boundary: unversioned, documented as of 2026-12-20

Experimental Rust hot-patching tracks edits only in the application's top-level crate. It preserves globals across patches, treats renamed globals as new, ignores changes to static initializers, and never runs destructors for globals introduced by a patch.

Source: dioxus-docsite-0.7-essentials-ui.md

## Testing and contributing

### Workspace checks for Dioxus contributions
Version boundary: unversioned, documented as of 2026-12-20

Run the workspace checks from the Dioxus checkout before opening a PR. On Ubuntu or Debian, you may need the packages below before running the checks. The repository also provides a Nix flake.

```sh
sudo apt install libgdk3.0-cil libatk1.0-dev libcairo2-dev libpango1.0-dev \
  libgdk-pixbuf2.0-dev libsoup-3.0-dev libjavascriptcoregtk-4.1-dev libwebkit2gtk-4.1-dev
```

```sh
cargo fmt -- packages/**/**.rs
cargo check --workspace --examples --tests
cargo clippy --workspace --examples --tests -- -D warnings
cargo test --all --tests
```

Source: dioxus-docsite-0.7-beyond.md

### Playwright tests for Dioxus contributions
Version boundary: unversioned, documented as of 2026-12-20

The repository's Playwright suite runs end-to-end browser tests for Dioxus Web, LiveView, and Fullstack. The contribution guide says to open the PR even if the tests fail locally for unclear reasons.

```sh
cd packages/playwright-tests
npm ci
npm install -D @playwright/test
npx playwright test
```

Source: dioxus-docsite-0.7-beyond.md

### Comparing RSX in component tests
Version boundary: unversioned, documented as of 2026-12-20

Pass each `Element` to `dioxus_ssr::render_element` and compare the resulting HTML strings with `pretty_assertions::assert_str_eq!`.

```rust
use dioxus::prelude::*;
use dioxus_ssr::render_element;

#[test]
fn equivalent_rsx_renders_the_same_html() {
    let literal = rsx! { div { "Hello" } div { "Hello" } };
    let repeated = rsx! {
        for _ in 0..2 {
            div { "Hello" }
        }
    };
    pretty_assertions::assert_str_eq!(render_element(literal), render_element(repeated));
}
```

Source: dioxus-docsite-0.7-guides-testing-tips.md

### Driving hook tests through a VirtualDom
Version boundary: unversioned, documented as of 2026-12-20

Call the hook inside a test component and mount it with `VirtualDom::rebuild_in_place()`. Poll `wait_for_work().now_or_never()` for ready updates and pass `NoOpMutations` to `render_immediate` to run the component without applying DOM mutations.

```rust
use dioxus::{dioxus_core::NoOpMutations, prelude::*};
use futures::FutureExt;

#[test]
fn signal_keeps_its_initial_value_across_renders() {
    fn probe() -> Element {
        let generation = dioxus::core::generation();
        let value = use_signal(move || generation);
        assert_eq!(value(), 0);

        if generation == 0 {
            let rerender = dioxus::core::schedule_update();
            rerender();
        }

        rsx! { div {} }
    }

    let mut dom = VirtualDom::new(probe);
    dom.rebuild_in_place();

    let mut rerenders = 0;
    while dom.wait_for_work().now_or_never().is_some() {
        dom.render_immediate(&mut NoOpMutations);
        rerenders += 1;
    }
    assert_eq!(rerenders, 1);
}
```

Source: dioxus-docsite-0.7-guides-testing-tips.md

## RSX formatting and serialization

### Const serialization format
Version boundary: Changed in 0.7.3

Dioxus's const serializer now encodes data as CBOR.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.3>

### Programmatic RSX formatting
Version boundary: unversioned, documented as of 2026-12-20

`dioxus-autofmt` provides `try_fmt_file(contents, &parsed_file, options)` for tools that already have a parsed `syn::File`. The formatted blocks carry start and end byte offsets into the original source, so a tool can apply the replacements to the corresponding ranges.

Source: 03-RSX.md

## Prerelease 0.8.0-alpha.0

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

### Rust hot-patching default
Version boundary: Changed in 0.8.0-alpha.0

`dx serve` now enables Rust hot-patching by default.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### WebAssembly hot-patching with C dependencies
Version boundary: Changed in 0.8.0-alpha.0

WebAssembly hot-patching now works with C dependencies.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Custom elements in Dioxus Native
Version boundary: Added in 0.8.0-alpha.0

Dioxus Native adds support for custom elements.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Wry version in Dioxus Desktop
Version boundary: Changed in 0.8.0-alpha.0

Dioxus Desktop updates its Wry dependency from `0.53.5` to `0.54.4`.

Source: <https://github.com/DioxusLabs/dioxus/releases>

## Prerelease 0.8.0-alpha.1

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

### WASM hot-patching in beta Linux builds
Version boundary: Changed in 0.8.0-alpha.1

WASM hot-patching works in beta Linux builds that use the new v0 symbol mangling.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Synthetic clicks in the native DOM
Version boundary: Added in 0.8.0-alpha.1

The native DOM can generate synthetic click events.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

## Prerelease 0.8.0-alpha.1 crate docs

> **Prerelease (`dioxus-0.8.0-alpha.1-docs`):** This guidance may change before stable release.

### Embedding Dioxus with the experimental WGPU renderer
Version boundary: unversioned, documented as of 2026-07-31

The crate docs list embedding Dioxus in Bevy or WGPU applications and running on embedded Linux among the uses of the experimental WGPU renderer.

Source: <https://docs.rs/dioxus/0.8.0-alpha.1/dioxus/>

## Prerelease 0.8.0-alpha.2

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### HTML attribute handling in Native
Version boundary: Changed in 0.8.0-alpha.2

HTML attributes default to the empty namespace. Dioxus Native removes falsy boolean attributes such as `disabled: false`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.2>

### Linux desktop editing menu items
Version boundary: Changed in 0.8.0-alpha.2

On Linux, Dioxus Desktop links `libxdo` only when `linux-libxdo` is enabled. If your app uses the predefined Copy, Cut, Paste, or Select All menu items, enable the feature through a direct dependency on `dioxus-desktop`. The feature is available only through that crate.

```toml
[dependencies]
dioxus-desktop = { version = "=0.8.0-alpha.2", features = ["linux-libxdo"] }
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.2>

### WebAssembly hot-patching with newer wasm-bindgen
Version boundary: Changed in 0.8.0-alpha.2

WebAssembly hot-patching works with wasm-bindgen 0.2.128 and newer.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.2>

## Prerelease 0.8.0-alpha.3

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Attribute mutations in custom renderers
Version boundary: Changed in 0.8.0-alpha.3

Update `WriteMutations::set_attribute` implementations to accept `BorrowedAttributeValue<'_>` in place of `&AttributeValue`. The `Text` variant borrows a `&str`, and the `Listener` variant is absent from the borrowed type.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### Desktop window features and events
Version boundary: Changed in 0.8.0-alpha.3

Wry always enables transparency and fullscreen, leaving the `dioxus-desktop` Cargo features `transparent` and `fullscreen` as no-ops. In the re-exported tao, handle `Suspended` and `Resumed` on `WindowEvent` after their move from `Event`. Tao and wry use `windows` 0.62, which drops Windows 7 support.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### Native document access during rendering
Version boundary: Changed in 0.8.0-alpha.3

Dioxus Native applies document mutations after the VirtualDOM runs, so code running during a render sees the pre-render document. `NodeHandle` methods such as `set_focus`, `scroll_to`, and `get_client_rect` can be called from tasks, effects, and component bodies during a render without a double-borrow panic.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### HTML builders in the Native prelude
Version boundary: Changed in 0.8.0-alpha.3

`use dioxus_native::prelude::*;` now brings `html` and the element prelude into scope, supplying the names `rsx!` needs.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

## Prerelease 0.8.0-alpha.4

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Devtools dependency in web builds
Version boundary: Changed in 0.8.0-alpha.4

The `dioxus-web` dependency on `dioxus-devtools` is now optional.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Native pointer IDs
Version boundary: Changed in 0.8.0-alpha.4

`BlitzPointerId` is now a struct containing a `PointerKind`, and pen pointers have their own IDs.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Resize events in Dioxus Native
Version boundary: Added in 0.8.0-alpha.4

Dioxus Native now supports the `onresize` element event.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>
