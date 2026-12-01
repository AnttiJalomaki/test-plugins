# Renderers, Testing, Hot-Patching, and Internals

Use the topic sections below; parenthetical labels preserve the source context for version-specific guidance and examples.

## Desktop windows and native integrations

### Desktop asset handlers (0.5)

Desktop supports custom asset handlers that serve data from Rust directly to the webview, including binary streams such as video.

### Desktop overlays and custom event loops (0.6)

Desktop apps can supply their own event loop and use child windows to overlay Dioxus UI on an existing native window, including a WGPU or OpenGL surface.

### Async desktop window creation (0.7.0)

Await `new_window` when creating an additional desktop window from an event handler or task.

### Desktop window setup before webview creation (0.7.1)

Use the desktop `with_on_window_ready` configuration hook to modify the native window before Dioxus creates its webview.

### Asynchronous desktop file dialogs (0.7.1)

Desktop file dialogs use asynchronous operations when Dioxus runs with Tokio, so the runtime can continue polling other tasks while a dialog is open.

### Closing the last desktop window (0.7.2)

Desktop honors `exit_on_last_window_close` when `UserWindowEvent::CloseWindow` closes the last window. Set it to `false` to keep the application running in that case.

### Tray icon click behavior (0.7.4)

Desktop tray configuration can control whether a click on the tray icon shows the main app window. [Tray configuration change](https://github.com/DioxusLabs/dioxus/pull/5361)

### Accessing the native desktop window (docsite-guides-platforms)

Call `dioxus_desktop::use_window()` inside a component to access the underlying desktop window for Wry integrations.

### Non-bubbling events on desktop (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

The desktop renderer forwards non-bubbling events to handlers on the target element. [Desktop event forwarding](https://github.com/DioxusLabs/dioxus/pull/5487)

### Desktop image codecs (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Dioxus Desktop now enables PNG and ICO support on its `image` dependency. If app code decodes other image formats, enable their codecs on the app's own `image` dependency. [Desktop image features](https://github.com/DioxusLabs/dioxus/pull/5989) · [ICO support](https://github.com/DioxusLabs/dioxus/pull/5994)

## Dioxus Native and mobile lifecycle

### Selecting and configuring Dioxus Native (0.7.0; 0.7.3; 0.7.1)

(0.7.0) Use `dx serve --renderer native` to select the Blitz-based renderer, which draws HTML and CSS through WGPU without a webview. Check the renderer's CSS support if your UI depends on browser-specific behavior.

(0.7.3) Projects using the native renderer can import its prelude with `use dioxus_native::prelude::*;`.

(0.7.1) The `dioxus-native` renderer can run with its `net` Cargo feature disabled.

(0.7.1) Apps using `dioxus-native` can run on the iOS Simulator.

### Embed Dioxus Native in a host application (docsite-beyond)

Use the workspace’s `packages/native-dom` crate to embed the Blitz-backed DOM in a host such as a Bevy game that already manages its own windows and input.

### Custom elements in Dioxus Native (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

The Dioxus Native renderer now supports custom elements. [Native renderer update](https://github.com/DioxusLabs/dioxus/pull/5563)

### Synthetic clicks in Dioxus Native (0.8.0-alpha.1)

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

The native DOM can generate synthetic click events, allowing programmatic interactions to dispatch click events. [Native DOM click support](https://github.com/DioxusLabs/dioxus/pull/5658)

### Native boolean attributes and namespaces (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

HTML attributes default to the empty namespace in alpha.2. Dioxus Native removes false boolean attributes such as `disabled: false`, so checking for attribute presence gives the expected result. [Attribute namespaces](https://github.com/DioxusLabs/dioxus/pull/5851) · [Native boolean attributes](https://github.com/DioxusLabs/dioxus/pull/5913)

### Native document reads during render (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Alpha.3 applies Dioxus Native mutations after the VirtualDOM pass, so document reads during a render observe the previous state. `NodeHandle` calls such as `set_focus`, `scroll_to`, and `get_client_rect` can run during that pass without the former double-borrow panic. [Native mutation timing](https://github.com/DioxusLabs/dioxus/pull/5943)

### Native pointer IDs (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

With Blitz `0.3.0-beta.6`, native integrations must handle `BlitzPointerId` as a struct with a `PointerKind`. Pen pointers have their own IDs. [Blitz update](https://github.com/DioxusLabs/dioxus/pull/6153) · [Pen pointer IDs](https://github.com/DioxusLabs/dioxus/pull/6125)

### Android activity lookup (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

In alpha.3, `manganis::android::with_activity` uses the current activity and can return `None` when no activity has been set. Changes to dark mode, font scale, or density preserve the activity and webview. [Android activity lifecycle](https://github.com/DioxusLabs/dioxus/pull/5936)

## Implementing renderers and LiveView integrations

### VirtualDom loop for custom renderers (architecture-internals)

Implement `WriteMutations` for the renderer's mutation sink, then rebuild into it once before waiting for work and rendering updates. Convert platform event data with `HtmlEventConverter` and forward events through `Runtime::handle_event` using the target's `ElementId`.

```rust
use dioxus_core::{VirtualDom, WriteMutations};

async fn drive(mut vdom: VirtualDom, mut renderer: impl WriteMutations) {
    vdom.rebuild(&mut renderer);
    loop {
        vdom.wait_for_work().await;
        vdom.render_immediate(&mut renderer);
    }
}
```

### Custom renderer mutation stack (docsite-guides-deploy-depth)

Register the host root at `ElementId(0)` and put it on the stack before applying the first edits. Loading a template or creating a placeholder or text node pushes a node, while append, insert, and replace operations consume the specified number of nodes from the stack.

### Template instances and node IDs (docsite-guides-deploy-depth)

Clone the selected template root on each load and keep placeholders where the template's child-index paths identify dynamic nodes or text. Keep an `ElementId`-to-node mapping for subsequent edits, updating it when Dioxus reuses an ID after removal.

### Custom renderer elements and namespaces (docsite-guides-deploy-depth)

A custom renderer can use its own elements and attributes with RSX. Use the HTML and SVG helper definitions as a model for your namespace and handle that namespace when building renderer nodes.

### Owned HTML event listeners (0.7)

Custom renderers now accept owned `ListenerCallback` values for HTML events. For payload type `Data` and conversion marker `Marker`, declare the helper parameter as `listener: impl dioxus_core::prelude::SuperInto<dioxus_core::ListenerCallback<Data>, Marker>`. [Migration guide](https://dioxuslabs.com/learn/0.7/migration/to_07/#owned-event-listener-type-only-applies-to-custom-renderers)

### Document and history for custom renderers (0.6)

Implement the `dioxus::document::Document` trait to integrate `Title`, `Script`, and `eval` with a custom renderer. The `dioxus::history` abstraction gives custom renderers access to `Link` and `Router` without a renderer-specific router feature.

### Running LiveView on an existing WebSocket (architecture-internals)

Use `LiveViewPool::launch_virtualdom` with the connected socket and a factory that creates a fresh virtual DOM for that client.

```rust
pool.launch_virtualdom(ws, || VirtualDom::new(App)).await
```

### Client-side input handlers in LiveView (docsite-guides-platforms)

Use a quoted event attribute with a JavaScript string to handle a latency-sensitive interaction directly in the browser.

```rust
rsx! {
    input { "oninput": "console.log('input changed!')" }
}
```

## Rust hot-patching and state

### Rust hot-patching (0.7.0)

Run `dx serve --hot-patch` to apply edits to Rust components, event handlers, and server functions while the app runs. In an ordinary Rust project, wrap a recurring entry point in `subsecond::call`, and recreate or migrate any live state whose struct fields change.

```rust
fn main() {
    loop {
        std::thread::sleep(std::time::Duration::from_secs(1));
        subsecond::call(|| tick());
    }
}

fn tick() {
    println!("Edit this message while the app is running");
}
```

### Workspace hot-patching (0.7.4-update-2)

Rust hot-patching with `dx serve --hot-patch` now supports Cargo workspaces. [Workspace hot-patching change](https://github.com/DioxusLabs/dioxus/pull/5291)

### Rust hot-patching for differently named binaries (0.7.10)

Rust hot-patching now works when a binary target's crate name differs from its Cargo package name. [Release notes](https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.10)

### Subsecond setup for custom entry points (architecture-internals)

Call `dioxus_devtools::connect_subsecond()` at startup in a synchronous non-Dioxus process to receive patches. For an async entry point, `serve_subsecond_with_args` drops and recreates the application future on a patch, so pass state that must survive through its argument.

```rust
dioxus_devtools::serve_subsecond_with_args(state, |state| async move {
    app_main(state).await
})
.await;
```

### Hot-patching static and thread-local state (architecture-internals)

Applying a Rust patch resets thread-local variables in the application crate to their initial values and retains thread-local state in unchanged dependencies. Restart the process to pick up edits to ordinary static initializers.

### Linux hot-patch linker search paths (0.7.5)

On Linux, hot-patch linking now forwards `-B` search paths so patches can use the configured toolchain paths. [Linker argument change](https://github.com/DioxusLabs/dioxus/pull/5443)

### WebAssembly hot-patch application (0.7.8-update-2)

Update to 0.7.8 if you use WebAssembly hot-patching. The release fixes a race that could cause undefined behavior while applying a patch. [Release notes](https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.8)

### WebAssembly hot-patching with C dependencies (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

WebAssembly hot-patching now works for builds with C dependencies. [WebAssembly hot-patching fix](https://github.com/DioxusLabs/dioxus/pull/5556)

## Testing, SSR handlers, and contributor tooling

### Comparing RSX fragments in unit tests (docsite-guides-testing-tips)

Pass each `Element` to `dioxus_ssr::render_element` and compare the resulting HTML strings. This checks whether different RSX expressions produce the same markup in a Rust unit test.

```rust
use dioxus::prelude::*;
use dioxus_ssr::render_element;

#[test]
fn repeated_rsx_matches_literal_markup() {
    let literal = rsx! {
        div { "Item" }
        div { "Item" }
    };
    let repeated = rsx! {
        for _ in 0..2 {
            div { "Item" }
        }
    };
    assert_eq!(render_element(literal), render_element(repeated));
}
```

### Testing hooks with a headless VirtualDom (docsite-guides-testing-tips)

Mount a test component with `rebuild_in_place()` and drain ready work with `render_immediate(&mut NoOpMutations)` while `wait_for_work().now_or_never()` returns `Some`. Use `in_scope(ScopeId::ROOT, ...)` to read the root render generation or capture a callback from `schedule_update()` that queues a root rerender.

```rust
use dioxus::{dioxus_core::NoOpMutations, prelude::*};
use futures::FutureExt;

#[test]
fn hook_value_survives_a_rerender() {
    fn Harness() -> Element {
        let generation = dioxus::core::generation();
        let initial_generation = use_hook(|| generation);
        assert_eq!(initial_generation, 0);
        rsx! { div {} }
    }

    let mut dom = VirtualDom::new(Harness);
    dom.rebuild_in_place();

    let rerender = dom.in_scope(ScopeId::ROOT, dioxus::core::schedule_update);
    rerender();
    while dom.wait_for_work().now_or_never().is_some() {
        dom.render_immediate(&mut NoOpMutations);
    }

    assert_eq!(dom.in_scope(ScopeId::ROOT, dioxus::core::generation), 2);
}
```

### Rendering a component in a custom HTTP handler (docsite-guides-tools-utilities)

Call `rebuild_in_place()` on a fresh `VirtualDom` before passing it to `dioxus_ssr::render`. Return the rendered string as the HTML response from your own server, which you can start with `cargo run`.

```rust
use axum::response::Html;
use dioxus::prelude::*;

async fn app_endpoint() -> Html<String> {
    fn app() -> Element {
        rsx! { div { "Hello world" } }
    }

    let mut dom = VirtualDom::new(app);
    dom.rebuild_in_place();
    Html(dioxus_ssr::render(&dom))
}
```

### Keeping a VirtualDom on one thread during SSR (docsite-guides-router)

A `VirtualDom` is `!Send`. In an async handler that must be `Send`, render it to a string and drop it before any `.await` that would carry it across suspension. For retained state, keep the DOM on its own thread and communicate with it through channels.

### Test an app against a local Dioxus checkout (docsite-beyond)

In the app’s `Cargo.toml`, point the dependency at the checkout’s `packages/dioxus` directory, then run `dx serve` from the app. This dependency declaration assumes the app and checkout are sibling directories.

```toml
[dependencies]
dioxus = { path = "../dioxus/packages/dioxus", features = ["web", "router"] }
```

### Linux dependencies for workspace checks (docsite-beyond)

The contributor guide lists these native build dependencies for Ubuntu/Debian. The Dioxus checkout also provides a Nix flake at its root.

```sh
sudo apt install libgdk3.0-cil libatk1.0-dev libcairo2-dev libpango1.0-dev \
  libgdk-pixbuf2.0-dev libsoup-3.0-dev libjavascriptcoregtk-4.1-dev libwebkit2gtk-4.1-dev
```

### Run the workspace’s browser tests (docsite-beyond)

The Playwright suite in `packages/playwright-tests` covers the web renderer, LiveView, and fullstack. Run these commands from the root of the checkout.

```sh
cd packages/playwright-tests
npm ci
npm install -D @playwright/test
npx playwright test
```

### Formatting RSX from Rust (architecture-internals)

Pass the original Rust source, its parsed `syn::File`, and `IndentOptions` to `dioxus_autofmt::try_fmt_file` to obtain replacement text with byte ranges in the original source. For an isolated RSX block, use `dioxus_autofmt::fmt_block(block, indent_level, options)`.
