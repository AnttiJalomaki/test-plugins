# Components, Reactivity, Events, and Hooks

- [Signals and context](#signals-and-context)
- [Stores and lenses](#stores-and-lenses)
- [Component props and memoization](#component-props-and-memoization)
- [Actions, resources, and custom hooks](#actions-resources-and-custom-hooks)
- [Error boundaries and loaders](#error-boundaries-and-loaders)
- [Event defaults and callbacks](#event-defaults-and-callbacks)
- [Input and element events](#input-and-element-events)

## Signals and context

### Signals across threads
Version boundary: Added in 0.5

Use `let state = use_signal_sync(|| 0);` for a `Send + Sync` signal handle you can copy into another thread. Ordinary signals can hold `!Send` data.

Source: <https://dioxuslabs.com/blog/release-050>

### Replacing Fermi atoms
Version boundary: Changed in 0.5

Replace a Fermi atom with `static COUNT: GlobalSignal<i32> = Signal::global(|| 0);`. Reading `COUNT` during rendering subscribes that component, so rendering can use `rsx! { "{COUNT}" }` without a separate `use_read_atom` call.

Source: <https://dioxuslabs.com/blog/release-050>

### Runtime calls and owned elements
Version boundary: Changed in 0.5.0

With the component `Scope` parameter gone, runtime functions can be called directly in event handlers and spawned futures, for example `spawn(async { let theme: String = consume_context(); println!("{theme}"); });` from a component with a `String` in context. An `Element` is now `'static`, so it can be stored in a hook or provided through context.

Source: <https://dioxuslabs.com/blog/release-050#goodbye-scopes-and-lifetimes>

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

### Readable lens bound for mapped signals

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.1

Creating a `ReadStore` from a `MappedMutSignal` now requires `Lens: Readable`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Replacing context at runtime
Version boundary: unversioned, documented as of 2026-12-20

`dioxus::core::provide_context(new_theme)` replaces the current component's context entry for that type if present. Context replacement is nonreactive.

Source: dioxus-docsite-0.7-essentials-basics.md

### Global signal isolation
Version boundary: unversioned, documented as of 2026-12-20

Each app instance gets its own value for a global signal, including separate instances used in SSR or multi-window desktop apps.

Source: dioxus-docsite-0.7-essentials-basics.md

## Stores and lenses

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

### Parent store notifications
Version boundary: Changed in 0.7.6

Marking a child store dirty now notifies its parent store.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Visibility in store derives

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.0

Store derives now enforce the declared visibility of fields and methods.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Opaque return types in stores

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Added in 0.8.0-alpha.4

Methods handled by `#[store]` can return `impl Trait`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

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

## Component props and memoization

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

### Read-only signal type
Version boundary: Deprecated in 0.7.0

Replace `ReadOnlySignal<T>` with `ReadSignal<T>` for read-only signal props. `ReadSignal` defaults to unsynchronized storage.

Source: dioxus-0.7.0.md

### Clone bounds on generic props
Version boundary: Changed in 0.7.6

Dioxus relaxes the `Clone` bounds it generates for props with generic parameters.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Non-exhaustive component props

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.0

`#[component]` marks generated props `#[non_exhaustive]`. Downstream crates cannot construct those props with struct literals.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Reading memos after a batched write
Version boundary: unversioned, documented as of 2026-12-20

Dioxus batches writes within a runtime step where possible, and an `.await` that yields lets the runtime process pending UI updates. Reading a memo immediately after writing one of its dependencies recomputes the memo on demand.

Source: dioxus-docsite-0.7-essentials-basics.md

## Actions, resources, and custom hooks

### `use_drop` in the prelude
Version boundary: Added in 0.7.2

The `dioxus::prelude::*` import now brings `use_drop` into scope.

Source: dioxus-0.7.2.md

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

## Error boundaries and loaders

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

### Fallible components and event handlers
Version boundary: Changed in 0.6

`Element` now holds a `Result`, so standard errors can propagate to the nearest `ErrorBoundary` with `?`, for example `let value: f64 = input.parse()?;` in a component. An async event handler can likewise use `request_data().await?` and finish with `Ok(())`. Replace `VNode::None` with `rsx! {}` for empty output.

Source: <https://dioxuslabs.com/blog/release-060>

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

## Event defaults and callbacks

### Native web events
Version boundary: Added in 0.5

Inside a web `onclick` handler, `let native: web_sys::MouseEvent = event.web_event();` retrieves the underlying browser event for use with browser APIs or other libraries.

Source: <https://dioxuslabs.com/blog/release-050>

### Synchronous default prevention
Version boundary: Changed in 0.6

Replace `dioxus_prevent_default: "onclick"` with `onclick: move |event| event.prevent_default()`. Synchronous event dispatch, including on desktop, lets the handler decide whether to cancel the default action.

Source: <https://dioxuslabs.com/blog/release-060#synchronous-prevent-default>

### Default prevention in asynchronous handlers
Version boundary: Changed in 0.7.0

`prevent_default()` must be called synchronously to have an effect. If a handler returns a future, cancel the default action before returning that future.

Source: dioxus-0.7.0.md

### Web event handler panics
Version boundary: Changed in 0.7.6

In Dioxus Web, a panic during event handling no longer leaves the page unusable.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Autofill events of the wrong type
Version boundary: Changed in 0.7.6

Autofill event handling ignores events of the wrong type when downcasting them.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Named keyboard keys

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.3

With keyboard-types 0.8, migrate `Key::Enter` matches to `Key::Named(NamedKey::Enter)`. `NamedKey` is re-exported alongside `Key` from `dioxus::prelude`, `dioxus-html`, and `dioxus_native::prelude`.

```rust
use dioxus::prelude::{Key, NamedKey};

fn is_enter(key: Key) -> bool {
    matches!(key, Key::Named(NamedKey::Enter))
}
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### Pointer capture

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Added in 0.8.0-alpha.4

Use `MountedData::set_pointer_capture` and `MountedData::release_pointer_capture` to start and end capture on web, desktop, and Dioxus Native. The element continues receiving that pointer's events after the pointer leaves its bounds.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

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

### Callbacks carry the Dioxus runtime
Version boundary: unversioned, documented as of 2026-12-20

`EventHandler` and `Callback` activate their captured Dioxus runtime when called. This allows runtime functions inside callbacks invoked by code such as filesystem watchers, where the runtime would otherwise be absent.

Source: dioxus-docsite-0.7-essentials-basics.md

### Raw events on the web renderer
Version boundary: unversioned, documented as of 2026-12-20

In a web event handler, call `event.as_web_event()` to retrieve the underlying `web-sys` event.

Source: dioxus-docsite-0.7-essentials-advanced.md

## Input and element events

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

### Auxiliary clicks and scroll completion
Version boundary: Added in 0.7.3

In RSX, use `onauxclick` for auxiliary-button clicks and `onscrollend` for the end of scrolling.

Source: dioxus-0.7.3.md

### Full paths in file-drop handlers
Version boundary: Changed in 0.7.3

File-drop handlers now receive the full paths of dropped files.

Source: dioxus-0.7.3.md

### Selection events

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Version boundary: Added in 0.8.0-alpha.1

Dioxus supports handlers for selection events.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Before-input events

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Version boundary: Added in 0.8.0-alpha.1

Dioxus supports handlers for the `beforeinput` event.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Clipboard paste data

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Version boundary: Added in 0.8.0-alpha.1

Clipboard events expose the pasted data to handlers.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Native pointer IDs

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

`BlitzPointerId` is now a struct containing a `PointerKind`, and pen pointers have their own IDs.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Resize events in Dioxus Native

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Added in 0.8.0-alpha.4

Dioxus Native now supports the `onresize` element event.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Directory selection in file inputs
Version boundary: unversioned, documented as of 2026-12-20

Use `input { type: "file", directory: true }` to let the user pick a folder. Dioxus maps the `directory` prop to browser-specific attributes.

Source: dioxus-docsite-0.7-essentials-basics.md

### Synthetic form events
Version boundary: Added in 0.8.0-alpha.2

Dioxus can construct a synthetic form event, so a caller can supply form event data without a browser-generated event.

Source: <https://github.com/DioxusLabs/dioxus/releases>
