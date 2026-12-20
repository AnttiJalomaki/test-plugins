# Components, Reactivity, Events, and Hooks

- [Signals, context, and memos](#signals-context-and-memos)
- [Reactive stores and lenses](#reactive-stores-and-lenses)
- [Component props and callbacks](#component-props-and-callbacks)
- [Events and file inputs](#events-and-file-inputs)
- [Hooks, actions, and resources](#hooks-actions-and-resources)
- [Error and suspense boundaries](#error-and-suspense-boundaries)
- [Prerelease 0.8.0-alpha.0](#prerelease-080-alpha0)
- [Prerelease 0.8.0-alpha.1](#prerelease-080-alpha1)
- [Prerelease 0.8.0-alpha.1 crate docs](#prerelease-080-alpha1-crate-docs)
- [Prerelease 0.8.0-alpha.3](#prerelease-080-alpha3)
- [Prerelease 0.8.0-alpha.4](#prerelease-080-alpha4)

## Signals, context, and memos

### Signals across threads
Version boundary: Added in 0.5

Use `let state = use_signal_sync(|| 0);` for a `Send + Sync` signal handle you can copy into another thread. Ordinary signals can hold `!Send` data.

Source: <https://dioxuslabs.com/blog/release-050>

### Signal dependencies in handlers and hooks
Version boundary: Changed in 0.5.0

Reads made only in an event handler or spawned task do not subscribe the component to the signal. Hooks such as `use_memo` and `use_future` automatically track signals read inside the hook.

```rust
let count = use_signal(|| 0);
let doubled = use_memo(move || count() * 2);
```

Source: <https://dioxuslabs.com/blog/release-050#smarter-subscriptions>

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

### Stale global signal cache entries
Version boundary: Changed in 0.7.3

Dioxus Signals now automatically rebuilds stale cache entries for global signals.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.3>

### Replacing context at runtime
Version boundary: unversioned, documented as of 2026-12-20

`dioxus::core::provide_context(new_theme)` replaces the current component's context entry for that type if present. Context replacement is nonreactive.

Source: dioxus-docsite-0.7-essentials-basics.md

### Global signal isolation
Version boundary: unversioned, documented as of 2026-12-20

Each app instance gets its own value for a global signal, including separate instances used in SSR or multi-window desktop apps.

Source: dioxus-docsite-0.7-essentials-basics.md

### Reading memos after a batched write
Version boundary: unversioned, documented as of 2026-12-20

Dioxus batches writes within a runtime step where possible, and an `.await` that yields lets the runtime process pending UI updates. Reading a memo immediately after writing one of its dependencies recomputes the memo on demand.

Source: dioxus-docsite-0.7-essentials-basics.md

## Reactive stores and lenses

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

### Synchronized stores
Version boundary: Added in 0.7.2

`dioxus-stores` exposes the `SyncStore` type alias and the `use_store_sync` hook for synchronized stores.

Source: dioxus-0.7.2.md

### Cargo feature for store re-exports
Version boundary: unversioned, documented as of 2026-01-17

With default features disabled, enable the `signals` Cargo feature to import `dioxus::stores`.

```toml
[dependencies]
dioxus = { version = "0.7.3", default-features = false, features = ["signals"] }
```

Source: <https://docs.rs/dioxus/0.7.3/dioxus/>

### Parent store notifications
Version boundary: Changed in 0.7.6

Marking a child store dirty now notifies its parent store.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Stores for enum variants
Version boundary: unversioned, documented as of 2026-12-20

Deriving `Store` on an enum generates variant accessors. In this example `status.is_loading()` checks the active variant, and `status.ready()` returns an optional store for the string payload.

```rust
#[derive(Store)]
enum Status {
    Loading,
    Ready(String),
}
```

Source: 04-SIGNALS.md

### Destructuring struct stores
Version boundary: unversioned, documented as of 2026-12-20

A struct with `#[derive(Store)]` gets `transpose()`, which returns a struct of field stores. For `TodoItem { checked, contents }`, use `let TodoItemStoreTransposed { checked, contents } = item.transpose();` to bind both field stores at once.

Source: 04-SIGNALS.md

### Generic store lens bounds
Version boundary: unversioned, documented as of 2026-12-20

For a helper that accepts stores backed by different lenses, use `Store<User, impl Readable<Target = User>>` to read or `Store<User, impl Writable<Target = User>>` to write. A nested struct must derive `Store` for its fields to be accessible through generated lenses.

Source: dioxus-docsite-0.7-essentials-basics.md

### Keeping a lens through an optional field
Version boundary: unversioned, documented as of 2026-12-20

Use `user.address().transpose()` to turn a store of `Option<T>` into an optional store of `T`. The inner store retains its lens, so it can track a narrower path through the value.

Source: dioxus-docsite-0.7-essentials-basics.md

### Passing map entries as reactive props
Version boundary: unversioned, documented as of 2026-12-20

On a `Store<HashMap<K, V>>`, `.iter()` yields entry lenses. An RSX loop can pass each entry lens to a `ReadSignal<V>` prop with `for (id, user) in users.iter() { UserRow { key: "{id}", user } }`. A `ReadStore<V>` prop preserves access to generated field lenses when `V` derives `Store`.

Source: dioxus-docsite-0.7-essentials-basics.md

### Store methods with receiver-specific bounds
Version boundary: unversioned, documented as of 2026-12-20

`#[store]` converts the impl into an extension trait. It adds a `Readable` lens bound for `&self`, a `Writable` bound for `&mut self`, and no automatic bound for `self`.

```rust
#[derive(Store)]
struct User {
    name: String,
}

#[store]
impl<Lens> Store<User, Lens> {
    fn name_copy(&self) -> String {
        self.name().cloned()
    }

    fn clear_name(&mut self) {
        self.name().take();
    }
}
```

Source: dioxus-docsite-0.7-essentials-basics.md

## Component props and callbacks

### Read-only signal props for non-cloneable values
Version boundary: unversioned, documented as of 2024-03-21

Props implement `Clone` and `PartialEq` for memoization. Declare a non-cloneable prop as `ReadOnlySignal<T>` and Dioxus wraps the value passed by the caller.

```rust
struct Label(String);

#[component]
fn Show(label: ReadOnlySignal<Label>) -> Element {
    let label = label.read();
    rsx! { "{label.0}" }
}

fn App() -> Element {
    rsx! { Show { label: Label("Hello".into()) } }
}
```

Source: <https://docs.rs/dioxus/0.5/dioxus/>

### Clone bounds on generic props
Version boundary: Changed in 0.7.6

Dioxus relaxes the `Clone` bounds it generates for props with generic parameters.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Callbacks carry the Dioxus runtime
Version boundary: unversioned, documented as of 2026-12-20

`EventHandler` and `Callback` activate their captured Dioxus runtime when called. This allows runtime functions inside callbacks invoked by code such as filesystem watchers, where the runtime would otherwise be absent.

Source: dioxus-docsite-0.7-essentials-basics.md

### Building and spreading component props
Version boundary: unversioned, documented as of 2026-12-20

Build props outside RSX with the builder generated by `#[derive(Props)]`. Pass the result with `..props` and place explicit field overrides before the spread.

```rust
let props = CardProps::builder().title("Default".to_string()).build();
rsx! { Card { title: "Chapter 1".to_string(), ..props } }
```

Source: dioxus-docsite-0.7-essentials-ui.md

### Required optional props
Version boundary: unversioned, documented as of 2026-12-20

A prop of type `Option<T>` defaults to `None` when omitted. Annotate it with `#[props(!optional)]` to require callers to supply the prop, as in `#[props(!optional)] label: Option<String>`.

Source: dioxus-docsite-0.7-essentials-ui.md

## Events and file inputs

### Native web events
Version boundary: Added in 0.5

Inside a web `onclick` handler, `let native: web_sys::MouseEvent = event.web_event();` retrieves the underlying browser event for use with browser APIs or other libraries.

Source: <https://dioxuslabs.com/blog/release-050>

### Desktop file-drop events
Version boundary: Changed in 0.5

Desktop file drops now go through the Dioxus event system, so components can handle them as events.

Source: <https://dioxuslabs.com/blog/release-050>

### Element resize events
Version boundary: Added in 0.6

Add `onresize: move |event| { if let Ok(size) = event.get_border_box_size() { println!("{size:?}"); } }` to an RSX element to read its border-box dimensions on resize.

Source: <https://dioxuslabs.com/blog/release-060#tracking-size-with-onresize>

### Element visibility events
Version boundary: Added in 0.6

Attach `onvisible: move |_| println!("Visibility changed")` to an element to receive visibility events in RSX without setting up a JavaScript observer yourself.

Source: <https://dioxuslabs.com/blog/release-060#tracking-visibility-with-onvisible>

### Relative paths for web files
Version boundary: Changed in 0.7.2

The file-path accessor on `WebFileData` now returns the browser's `webkitRelativePath`. The accessor previously returned the filename.

Source: dioxus-0.7.2.md

### Auxiliary clicks and scroll completion
Version boundary: Added in 0.7.3

In RSX, use `onauxclick` for auxiliary-button clicks and `onscrollend` for the end of scrolling.

Source: dioxus-0.7.3.md

### Full paths in file-drop handlers
Version boundary: Changed in 0.7.3

File-drop handlers now receive the full paths of dropped files.

Source: dioxus-0.7.3.md

### Web event handler panics
Version boundary: Changed in 0.7.6

In Dioxus Web, a panic during event handling no longer leaves the page unusable.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Autofill events of the wrong type
Version boundary: Changed in 0.7.6

Autofill event handling ignores events of the wrong type when downcasting them.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Directory selection in file inputs
Version boundary: unversioned, documented as of 2026-12-20

Use `input { type: "file", directory: true }` to let the user pick a folder. Dioxus maps the `directory` prop to browser-specific attributes.

Source: dioxus-docsite-0.7-essentials-basics.md

### Raw events on the web renderer
Version boundary: unversioned, documented as of 2026-12-20

In a web event handler, call `event.as_web_event()` to retrieve the underlying `web-sys` event.

Source: dioxus-docsite-0.7-essentials-advanced.md

## Hooks, actions, and resources

### Action equality
Version boundary: Added in 0.7.6

`Action` implements `PartialEq`, so action handles can be compared with `==`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Replacing a pending action
Version boundary: unversioned, documented as of 2026-12-20

`use_action` takes a callback that returns a future yielding a `Result`. Calling `.call(input)` cancels any pending task for that action and starts a replacement, and `.value()` exposes the result as `Some(Ok(value))` or `Some(Err(error))` when available. Plain async event handlers start a separate task for every invocation.

```rust
let mut action = use_action(|n: u32| async move { dioxus::Ok(n + 1) });
rsx! { button { onclick: move |_| { action.call(1); }, "Run" } }
```

Source: dioxus-docsite-0.7-essentials-basics.md

### Resource restarts and result updates
Version boundary: unversioned, documented as of 2026-12-20

`use_resource` subscribes to signal reads while polling its future and restarts when a dependency changes, so the future must be cancel safe. Readers rerun even if the restarted future returns the same value.

Source: dioxus-docsite-0.7-essentials-basics.md

### Rerendering from custom hook state
Version boundary: unversioned, documented as of 2026-12-20

Changing state stored with `use_hook` alone leaves rerender scheduling to the caller. Call `dioxus::core::needs_update()` from the component's event handler to queue a rerender of that component.

Source: dioxus-docsite-0.7-essentials-advanced.md

## Error and suspense boundaries

### Throwing errors to a parent boundary
Version boundary: Added in 0.5

Use `.throw()?` on a `Result` with a `Debug` error to return early and make the error available to an enclosing `ErrorBoundary`. Its `handle_error` callback renders the fallback, and boundaries can be nested.

```rust
fn Parent() -> Element {
    rsx! { ErrorBoundary { handle_error: |err| rsx! { "{err}" }, Child {} } }
}

fn Child() -> Element {
    let value: u32 = "invalid".parse().throw()?;
    rsx! { "{value}" }
}
```

Source: <https://dioxuslabs.com/blog/release-050>

### Suspense boundaries and HTML streaming
Version boundary: Added in 0.6

Use `.suspend()?` on a resource in a child component to render the nearest `SuspenseBoundary` fallback while the future is pending. Suspense works on desktop and mobile too, and fullstack web can stream each resolved boundary as its futures finish.

```rust
fn App() -> Element {
    rsx! {
        SuspenseBoundary {
            fallback: |_: SuspenseContext| rsx! { "Loading…" },
            Article {}
        }
    }
}

fn Article() -> Element {
    let title = use_resource(|| async { "Article" }).suspend()?;
    rsx! { "{title}" }
}
```

Source: <https://dioxuslabs.com/blog/release-060#suspense-and-html-streaming-for-the-web>

### `dioxus::Result` and `dioxus::Ok`
Version boundary: unversioned, documented as of 2024-12-09

Use `dioxus::Result<T>` for a result with `CapturedError` as its error type and `dioxus::Ok(value)` to construct a successful result without specifying the error type.

```rust
fn initial_count() -> dioxus::Result<u32> {
    dioxus::Ok(0)
}
```

Source: <https://docs.rs/dioxus/0.6/dioxus/#functions>

### Signal extension trait for results
Version boundary: Added in 0.7.4

Dioxus Signals adds the `WritableResultExt` trait for writable handles holding a `Result`.

Source: dioxus-0.7.4.md

### Cloning captured errors
Version boundary: unversioned, documented as of 2026-03-28

You can clone a `dioxus::CapturedError` to share the underlying `anyhow::Error`.

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Forwarding errors from a boundary
Version boundary: unversioned, documented as of 2026-12-20

In an `ErrorBoundary` fallback, call `.error()` on the `ErrorContext` to get the current error. Returning `Err(err.into())` forwards that error to an enclosing boundary.

Source: dioxus-docsite-0.7-essentials-basics.md

### Suspending or throwing from a loader
Version boundary: unversioned, documented as of 2026-12-20

`use_loader` takes a reactive future yielding `Result<T, E>` and returns `Result<Loader<T>, Loading>`. Applying `?` suspends on pending work and propagates errors to an error boundary. For independent requests, call each loader before applying `?` so an early return cannot delay starting the next one.

```rust
let breeds = use_loader(|| async {
    reqwest::get("https://dog.ceo/api/breeds/list/all").await?.text().await
})?;
```

Source: dioxus-docsite-0.7-essentials-basics.md

### Loading views supplied by a suspended child
Version boundary: unversioned, documented as of 2026-12-20

A child can supply a task-specific loading view with `with_loading_placeholder` while it suspends. The enclosing `SuspenseBoundary` may choose to render that view in place of its default.

Source: dioxus-docsite-0.7-essentials-basics.md

## Prerelease 0.8.0-alpha.0

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

### Visibility in store derives
Version boundary: Changed in 0.8.0-alpha.0

Store derives now enforce the declared visibility of fields and methods.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Non-bubbling desktop events
Version boundary: Changed in 0.8.0-alpha.0

Dioxus Desktop now preserves forwarding for non-bubbling events.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

## Prerelease 0.8.0-alpha.1

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

### Selection events
Version boundary: Added in 0.8.0-alpha.1

Dioxus supports handlers for selection events.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Readable lens bound for mapped signals
Version boundary: Changed in 0.8.0-alpha.1

Creating a `ReadStore` from a `MappedMutSignal` now requires `Lens: Readable`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Before-input events
Version boundary: Added in 0.8.0-alpha.1

Dioxus supports handlers for the `beforeinput` event.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Clipboard paste data
Version boundary: Added in 0.8.0-alpha.1

Clipboard events expose the pasted data to handlers.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

## Prerelease 0.8.0-alpha.1 crate docs

> **Prerelease (`dioxus-0.8.0-alpha.1-docs`):** This guidance may change before stable release.

### Cargo features for hooks, signals, and RSX elements
Version boundary: unversioned, documented as of 2026-07-31

The `hooks`, `signals`, and `html` features are enabled by default and expose `dioxus::hooks`, `dioxus::signals`, and `dioxus::html`, respectively. The `html` feature provides the default RSX elements. Select these features explicitly to retain the three modules in a custom feature set.

```toml
[dependencies]
dioxus = { version = "0.8.0-alpha.1", default-features = false, features = ["hooks", "signals", "html"] }
```

Source: <https://docs.rs/dioxus/0.8.0-alpha.1/dioxus/>

## Prerelease 0.8.0-alpha.3

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Named keyboard keys
Version boundary: Changed in 0.8.0-alpha.3

With keyboard-types 0.8, migrate `Key::Enter` matches to `Key::Named(NamedKey::Enter)`. `NamedKey` is re-exported alongside `Key` from `dioxus::prelude`, `dioxus-html`, and `dioxus_native::prelude`.

```rust
use dioxus::prelude::{Key, NamedKey};

fn is_enter(key: Key) -> bool {
    matches!(key, Key::Named(NamedKey::Enter))
}
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

## Prerelease 0.8.0-alpha.4

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### Opaque return types in stores
Version boundary: Added in 0.8.0-alpha.4

Methods handled by `#[store]` can return `impl Trait`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Pointer capture
Version boundary: Added in 0.8.0-alpha.4

Use `MountedData::set_pointer_capture` and `MountedData::release_pointer_capture` to start and end capture on web, desktop, and Dioxus Native. The element continues receiving that pointer's events after the pointer leaves its bounds.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>
