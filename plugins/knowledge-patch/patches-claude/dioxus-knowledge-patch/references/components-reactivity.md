# Components, Reactivity, Events, and Hooks

Use the topic sections below; parenthetical labels preserve the source context for version-specific guidance and examples.

## Signals, context, and lifetime

### Runtime calls and owned elements (0.5)

An `Element` can now be stored in a hook or provided through context because it is `'static`. Free runtime functions such as `consume_context::<T>()` also work in Dioxus-spawned futures and event handlers.

### Signal subscriptions and shared state (0.5)

A component subscribes when it reads a signal during render, so a parent can pass a signal to a child and leave the subscription to the child. For subtree state, pair `use_context_provider(|| Signal::new(0))` with `use_context::<Signal<i32>>()` in descendants.

### Signal ownership on unmount (0.5.0)

A signal created by `use_signal` belongs to the component that created it. Unmounting that component drops the stored value even if another component still holds a copy of the signal handle.

### Thread-safe signal and store handles (0.5; 0.7.2)

(0.5) Use `use_signal_sync(|| 0)` when a signal handle must cross a Rust thread boundary. The handle is `Copy` and uses thread-safe storage.

(0.7.2) Use `use_store_sync` from `dioxus-stores` when a store handle needs to cross a thread boundary. The hook returns a `SyncStore<T>`.

```rust
use dioxus_stores::{use_store_sync, SyncStore};

let count: SyncStore<u32> = use_store_sync(|| 0);
```

### Global signals replace Fermi atoms (0.5.0)

Use a lazily initialized `GlobalSignal<T>` in place of a Fermi atom and read it directly from the component. A `use_memo` closure that reads the signal automatically tracks it as a dependency.

```rust
use dioxus::prelude::*;

static COUNT: GlobalSignal<i32> = Signal::global(|| 0);

fn HalfCount() -> Element {
    let half = use_memo(move || COUNT() / 2);
    rsx! { "{half}" }
}
```

### Global state per application instance (docsite-essentials-basics)

Each app instance gets its own value for a `GlobalSignal`, including separate instances used for server rendering or desktop windows. Use `static DOUBLE: GlobalMemo<i32> = Memo::global(|| COUNT() * 2);` for derived state that tracks a global signal within that instance.

### Replacing context at runtime (docsite-essentials-basics)

`dioxus::core::provide_context(new_value)` replaces the current scope's entry for the value's type. For reactive updates, provide a signal through context and update its value, since replacing a context entry triggers no subscriptions.

### Reading a memo after a write (docsite-essentials-basics)

If you write a dependency and immediately read the memo, the read recomputes the dirty memo synchronously. An event handler can use the updated result in the same step, before queued effects run.

### Writable result signals (0.7.4)

The `WritableResultExt` trait in `dioxus-signals` adds extension methods for writable values that contain a `Result`. [Trait addition](https://github.com/DioxusLabs/dioxus/pull/5338)

### Tasks that outlive a component (docsite-essentials-basics)

`spawn_forever` attaches a task to the root, so a child can start work that continues after it unmounts. Start it once with `use_hook(|| spawn_forever(async move { println!("Background task started"); }))` and give any captured signals the same lifetime as the task.

## Stores and projected state

### Nested stores and lens types at API boundaries (0.7.0; docsite-essentials-basics)

(0.7.0) Derive `Store` on your data and use the generated field methods to subscribe to or update a specific part of it. Collection operations track updates to individual entries, and `GlobalStore` is available from the prelude for shared nested state.

```rust
#[derive(Store)]
struct Counts {
    apples: u32,
    oranges: u32,
}

#[component]
fn Apples(counts: Store<Counts>) -> Element {
    let mut apples = counts.apples();
    rsx! { button { onclick: move |_| *apples.write() += 1, "{apples}" } }
}
```

(docsite-essentials-basics) A projected field has type `Store<T, Lens>`, so helpers can accept `Store<T, impl Readable<Target = T>>` or use `Writable<Target = T>` for mutation. In RSX, pass a map entry lens to a `ReadStore<T>` prop to keep its field accessors when `T` derives `Store`, or to a `ReadSignal<T>` prop to read the whole value.

```rust
rsx! {
    for (id, user) in users.iter() {
        UserRow { key: "{id}", user }
    }
}
```

### Matching variants through a store (architecture-internals)

Deriving `Store` on an enum generates a predicate for a unit variant and an optional store accessor for a payload variant. Call `transpose()` to get the generated projected view for a struct or enum store.

```rust
use dioxus::prelude::*;

#[derive(Store)]
enum Status {
    Loading,
    Ready(String),
}

fn StatusLine(status: Store<Status>) -> Element {
    match status.ready() {
        Some(message) => rsx! { p { "{message}" } },
        None => rsx! { p { "Loading…" } },
    }
}
```

### Optional store fields (docsite-essentials-basics)

For a field of type `Option<T>`, `header.subtitle().transpose()` yields an optional store lens into `T`. This lets you keep projecting into the inner value when it exists.

### Methods on store lenses (docsite-essentials-basics)

Apply `#[store]` to an `impl<Lens> Store<T, Lens>` block to make methods available on root and projected stores. The macro gives each `&self` method a `Readable` bound and each `&mut self` method a `Writable` bound, and uses explicit bounds for by-value `self` methods.

```rust
#[derive(Store)]
struct Header {
    title: String,
}

#[store]
impl<Lens> Store<Header, Lens> {
    fn clear_title(&mut self) {
        self.title().write().clear();
    }
}
```

### Opaque return types on store methods (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Methods generated by `#[store]` can now return `impl Trait`. For example, a method on a store can expose a return type of `impl Iterator<Item = String>` while keeping the concrete iterator type private. [Store method return types](https://github.com/DioxusLabs/dioxus/pull/5995)

### Parent store notifications (0.7.6)

Marking a child store dirty now notifies the parent store, so subscribers to the parent can observe the update. [Store notification fix](https://github.com/DioxusLabs/dioxus/pull/5365)

### Visibility of derived store accessors (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Access through a derived store now respects the declared visibility of fields and methods. Give members the visibility their callers need when exposing them through a store. [Store visibility change](https://github.com/DioxusLabs/dioxus/pull/5425)

### Store comparisons after signal coercion (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Coercing a store to a `ReadSignal` now preserves its comparison behavior. [Store coercion fix](https://github.com/DioxusLabs/dioxus/pull/5312)

### Readable lenses for mapped stores (0.8.0-alpha.1)

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Converting a `MappedMutSignal` into a `ReadStore` requires `Lens: Readable`. Add that bound to generic code performing the conversion. [ReadStore bound](https://github.com/DioxusLabs/dioxus/pull/5607)

## Props and callbacks

### Props for values without Clone (0.5)

Use `ReadOnlySignal<T>` for a component prop whose value lacks `Clone`. The call `Summary { report: Report(3) }` lets Dioxus wrap the value automatically.

```rust
#[derive(PartialEq)]
struct Report(u32);

#[component]
fn Summary(report: ReadOnlySignal<Report>) -> Element {
    let total = report.read().0;
    rsx! { "Total: {total}" }
}
```

### Automatic conversion of reactive props (docsite-essentials-basics)

A `ReadSignal<bool>` prop accepts a `Signal<bool>`, a `Memo<bool>`, or a plain `bool` passed through RSX. For example, `Validator { valid: true }` turns the plain value into a reactive prop that effects and memos inside `Validator` can track.

### Clone bounds on generic props (0.7.6)

Generated props can accept a generic argument that lacks `Clone` when the prop type can be cloned without that bound. [Generic props fix](https://github.com/DioxusLabs/dioxus/pull/5451)

### Required `Option` props (docsite-essentials-ui)

An `Option<T>` prop ordinarily defaults to `None`. Add `#[props(!optional)]` to require callers to pass `Some(value)` or `None` explicitly.

```rust
#[component]
fn Badge(#[props(!optional)] label: Option<String>) -> Element {
    rsx! { span { {label} } }
}

fn App() -> Element {
    rsx! { Badge { label: None } }
}
```

### Spreading component props (docsite-essentials-ui)

Reuse a complete props value with `..props`. For example, `Card { title: "Chapter 1", ..props }` sets `title` explicitly and takes the remaining fields from `props`.

### Passing collection data to child props (docsite-essentials-ui)

Props outlive the temporary borrow from iterating a signal-backed collection. Pass an owned field value, or give the child the signal handle and the item's index.

### Optional callback props (releases)

Dioxus 0.7.3 fixes optional callback props. Declare an optional handler as `Option<Callback<T>>` and omit the prop at the call site when no handler is needed. [Optional callback fix](https://github.com/DioxusLabs/dioxus/pull/5225)

```rust
use dioxus::prelude::*;

#[component]
fn NotifyButton(on_notify: Option<Callback<()>>) -> Element {
    rsx! {
        button {
            onclick: move |_| {
                if let Some(callback) = on_notify {
                    callback.call(());
                }
            },
            "Notify"
        }
    }
}

fn App() -> Element {
    rsx! { NotifyButton {} }
}
```

### Callback return values and runtime access (docsite-essentials-basics)

Declare a `Callback<I, O>` prop to accept a closure with a return value, then call it with `.call(input)` to get the `O`. Both `Callback` and `EventHandler` restore the originating runtime during invocation, so runtime functions such as `consume_context` also work when external code invokes the callback.

## Async actions, resources, and render errors

### Actions that replace pending work (docsite-essentials-basics)

`use_action` takes a callback that returns a future producing a `Result`. Calling `.call(input)` cancels any pending invocation and starts a new one, and `.value()` gives a reactive optional result.

```rust
fn DoubleButton() -> Element {
    let mut double = use_action(|value: u32| async move { dioxus::Ok(value * 2) });
    let label = match double.value() {
        Some(Ok(value)) => value.read().to_string(),
        Some(Err(_)) => String::from("Failed"),
        None => String::from("Double 21"),
    };
    rsx! { button { onclick: move |_| { double.call(21); }, "{label}" } }
}
```

### Equality for actions (0.7.6)

`Action` implements `PartialEq`, so action handles can be compared with `==` or used as fields in props that derive `PartialEq`. [Action equality](https://github.com/DioxusLabs/dioxus/pull/5488)

### Resource subscriptions and repeated results (docsite-essentials-basics)

`use_resource` tracks signal reads while polling its future and replaces the running future when a tracked signal changes. A rerun publishes the result even when it equals the previous one.

### Suspending a component on a resource (0.6)

Use `use_resource(...).suspend()?` to propagate a resource's pending state to the nearest `SuspenseBoundary`. The boundary renders its fallback on web and native clients, and a fullstack web server can stream resolved boundaries as their data becomes ready.

```rust
fn App() -> Element {
    rsx! {
        SuspenseBoundary {
            fallback: |_| rsx! { "Loading…" },
            Article {}
        }
    }
}

fn Article() -> Element {
    let title = use_resource(|| async { String::from("Article title") }).suspend()?;
    rsx! { h1 { "{title}" } }
}
```

### Fallible loaders (docsite-essentials-basics)

`use_loader` takes a closure that returns a future producing a `Result` and yields `Result<Loader<T>, Loading>`, so applying `?` suspends the component while pending or sends an error to an error boundary. Initialize independent loaders before applying `?` so they can start together.

```rust
let count = use_loader(|| async { dioxus::Ok(42_u32) });
let label = use_loader(|| async { dioxus::Ok(String::from("Items")) });
let (count, label) = (count?, label?);
```

### Child-provided suspense placeholders (docsite-essentials-basics)

Use `with_loading_placeholder` at the suspension site to pass a loading element to the enclosing `SuspenseBoundary`. The boundary can use it in place of its default loading view.

### Error boundaries and thrown results (0.5)

On failure, `.throw()?` on a `Result` with a `Debug` error exits the component and passes the error to the nearest enclosing `ErrorBoundary`. Its `handle_error` prop renders the fallback, and boundaries can be nested.

```rust
fn App() -> Element {
    rsx! {
        ErrorBoundary {
            handle_error: |error| rsx! { "Could not render: {error}" },
            ParseNumber {}
        }
    }
}

fn ParseNumber() -> Element {
    let number: i32 = "1.234".parse().throw()?;
    rsx! { "{number}" }
}
```

### Render results and fallible event handlers (0.6)

`Element` is now a result, so returning `rsx! {}` renders an empty component and `?` sends standard errors to an enclosing error boundary. Async event handlers can also propagate errors with `?` and return `dioxus::Ok(())` on success.

```rust
fn Counter() -> Element {
    let initial: u32 = "0".parse()?;
    let mut count = use_signal(|| initial);
    rsx! {
        button {
            onclick: move |_| async move {
                count.set("42".parse()?);
                dioxus::Ok(())
            },
            "{count}"
        }
    }
}
```

### Result type for captured errors (0.7.5-update-2)

Use `dioxus::Result<T>` when a helper should return the same error type as a fallible component. It defaults to `CapturedError`, which wraps an `anyhow::Error` in an `Arc` so the error can be cloned. [Result alias](https://docs.rs/dioxus/0.7.5/dioxus/type.Result.html) · [CapturedError](https://docs.rs/dioxus/0.7.5/dioxus/struct.CapturedError.html)

```rust
fn parse_count(input: &str) -> dioxus::Result<u32> {
    Ok(input.parse()?)
}
```

### Forwarding a captured error (docsite-essentials-basics)

In an error boundary's `handle_error` callback, get the captured error with `ErrorContext::error()`. Return `Err(err.into())` from the callback to pass that error to an enclosing boundary.

### Explicit rerenders for custom hook state (docsite-essentials-misc)

`use_hook` retains ordinary mutable state across renders. If the state is stored in a `Cell` or `RefCell`, call `dioxus::core::needs_update()` from the component's scope after a write to queue a rerender.

```rust
use std::{cell::Cell, rc::Rc};

fn Counter() -> Element {
    let count = use_hook(|| Rc::new(Cell::new(0u32)));
    let label = count.get();
    rsx! {
        button {
            onclick: move |_| {
                count.set(count.get() + 1);
                dioxus::core::needs_update();
            },
            "{label}"
        }
    }
}
```

## Element events, files, and mounted handles

### Native web events (0.5)

In a web `onclick` handler, use `let native: web_sys::MouseEvent = event.web_event();` to access browser-specific event data alongside the cross-platform event API.

### Element size and visibility events (0.6)

Attach `onresize` to the element you want to measure and use `event.get_border_box_size()` to read its border-box dimensions. Attach `onvisible` to observe the element's visibility changes.

### Auxiliary clicks and scroll completion (0.7.3)

Use `onauxclick` for clicks from a non-primary mouse button and `onscrollend` on a scrollable element to handle the end of scrolling.

```rust
use dioxus::prelude::*;

fn App() -> Element {
    rsx! {
        button { onauxclick: |_| {}, "Auxiliary click target" }
        div {
            style: "height: 5rem; overflow: auto",
            onscrollend: |_| {},
            div { style: "height: 15rem", "Scrollable content" }
        }
    }
}
```

### Web resize and visibility payloads (0.7.6)

The web renderer now converts browser resize and visibility payloads to the corresponding Dioxus event data types. [Web event conversion fix](https://github.com/DioxusLabs/dioxus/pull/5483)

### Web event-handler panic recovery (0.7.6)

A panic in a web event handler no longer leaves the page unable to handle later events. [Panic recovery](https://github.com/DioxusLabs/dioxus/pull/5489)

### Autofill event handling (0.7.6-update-2)

Dioxus now ignores unexpected event types when converting events for autofill. [Autofill event fix](https://github.com/DioxusLabs/dioxus/pull/5379)

### Directory selection (docsite-essentials-basics)

Set `directory: true` on a file input to request a folder picker using the browser's corresponding attribute.

```rust
rsx! { input { type: "file", directory: true } }
```

### Directory paths for browser files (0.7.2)

For browser directory selections, the `WebFileData` file path uses the browser's `webkitRelativePath`. Use that path to preserve the directory hierarchy when processing the selected files.

### Desktop file-drop events and paths (0.5; 0.7.3)

(0.5) Desktop forwards native file drops through the regular event system, so app components can handle them as events.

(0.7.3) Desktop `ondrop` handlers receive full filesystem paths for dropped files, which lets them open the original files directly.

### Selection events (0.8.0-alpha.1)

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Dioxus supports selection events, so components can respond to changes in text selection. [Selection event support](https://github.com/DioxusLabs/dioxus/pull/5570)

### Before-input events (0.8.0-alpha.1)

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Use `onbeforeinput` to handle an edit before it changes the input value. This handler blocks edits for which the event is cancelable. [Before-input event support](https://github.com/DioxusLabs/dioxus/pull/5581)

```rust
rsx! {
    input { onbeforeinput: move |event| event.prevent_default() }
}
```

### Paste event data (0.8.0-alpha.1)

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Clipboard events now expose pasted data to the `onpaste` handler. [Clipboard event data](https://github.com/DioxusLabs/dioxus/pull/5611)

### Mounted element handles (docsite-essentials-misc)

`onmounted` fires when an element first mounts and supplies a live handle. Use it to focus an input or scroll to the element as soon as it exists.

```rust
rsx! {
    input {
        onmounted: move |event| async move {
            let _ = event.set_focus(true).await;
        }
    }
}
```

### Pointer capture on mounted elements (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

On web, desktop, and Dioxus Native, call `MountedData::set_pointer_capture` for the active pointer when a drag starts so the element keeps receiving pointer events outside its bounds. Use `release_pointer_capture` for the same pointer when the drag ends. [Web and desktop capture](https://github.com/DioxusLabs/dioxus/pull/6121) · [Native capture](https://github.com/DioxusLabs/dioxus/pull/6135)

### Resize events in Dioxus Native (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Element-level `onresize` handlers now run in Dioxus Native. [Native resize support](https://github.com/DioxusLabs/dioxus/pull/6152)
