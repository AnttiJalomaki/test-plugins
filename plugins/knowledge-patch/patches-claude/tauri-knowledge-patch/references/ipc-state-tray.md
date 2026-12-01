# IPC, State, and Tray Icons

## Commands and serialization

### Borrowed arguments in async commands

*(ipc-state-and-tray)*

Use a `Result<T, E>` return type when an async command takes a borrowed argument such as `&str` or `State<'_, T>`. This counter uses state registered with `.manage(tokio::sync::Mutex::new(0_u32))`.

```rust
use tauri::State;
use tokio::sync::Mutex;

#[tauri::command]
async fn increment(state: State<'_, Mutex<u32>>) -> Result<u32, ()> {
    let mut counter = state.lock().await;
    *counter += 1;
    Ok(*counter)
}
```

### Raw command requests

*(ipc-state-and-tray)*

Pass an `ArrayBuffer` or `Uint8Array` directly as the second argument to `invoke` to send a binary body. Inject `tauri::ipc::Request` to match `InvokeBody::Raw` on the Rust side and access any request headers through `request.headers()`.

```rust
use tauri::ipc::{InvokeBody, Request};

#[tauri::command]
fn count_bytes(request: Request<'_>) -> Result<usize, &'static str> {
    match request.body() {
        InvokeBody::Raw(bytes) => Ok(bytes.len()),
        _ => Err("expected a binary body"),
    }
}
```

```js
import { invoke } from '@tauri-apps/api/core';

const byteCount = await invoke('count_bytes', new Uint8Array([1, 2, 3]));
```

### Custom IPC serialization and DPI values

*(2.1.0)*

When serializing an object passed to `invoke`, Tauri uses the return value of its `[SERIALIZE_TO_IPC_FN]()` method if present. The `dpi` module adds `Size` and `Position`, and its `PhysicalSize`, `LogicalSize`, `PhysicalPosition`, and `LogicalPosition` values can now go directly to commands that accept their Rust equivalents.

```javascript
import { invoke, SERIALIZE_TO_IPC_FN } from '@tauri-apps/api/core';

const point = {
  [SERIALIZE_TO_IPC_FN]() {
    return { x: 10, y: 20 };
  },
};

await invoke('move_to', { point });
```

### JavaScript invoke headers

*(2.5.0)*

`invoke` now sends headers supplied as a `Headers` instance in its third argument. Non-ASCII characters in `options.headers` cause the call to throw.

```javascript
import { invoke } from '@tauri-apps/api/core';

await invoke('load_data', {}, {
  headers: new Headers({ 'X-Request-Id': '123' }),
});
```

### Invoke bindings for Rust WASM frontends

*(ipc-state-and-tray)*

With `app.withGlobalTauri` enabled, bind `window.__TAURI__.core.invoke` under two Rust names so calls can omit the JavaScript argument object or pass one explicitly.

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(js_namespace = ["window", "__TAURI__", "core"], js_name = invoke)]
    async fn invoke_without_args(cmd: &str) -> JsValue;

    #[wasm_bindgen(js_namespace = ["window", "__TAURI__", "core"])]
    async fn invoke(cmd: &str, args: JsValue) -> JsValue;
}
```

### Command metadata

*(2026-11-tauri-apps-tauri-release-notes)*

Use `tauri::command_metadata!(greet)` for a `#[tauri::command]` named `greet`. The `tauri::ipc::CommandMetadata` exposes the command's name, documentation, deprecation information, and argument names.

### Specta types for raw IPC

*(2026-11-tauri-apps-tauri-release-notes)*

Enable the `specta` Cargo feature to describe commands that accept `tauri::ipc::Request` or return `tauri::ipc::Response` in generated bindings. Both types export as references to named stand-ins, like `Channel`.

## Managed state

### Managed-state removal is deprecated

*(2.3.0)*

`Manager::unmanage` is deprecated because removing a managed value can invalidate outstanding references. For state that must be cleared or replaced at runtime, keep a container such as `Mutex<Option<T>>` registered and update its contents under the lock.

### Deprecated invoke message state access

*(2026-09-tauri-apps-tauri-release-notes)*

`InvokeMessage::state` and `InvokeMessage::state_ref` are deprecated. In a command, inject the managed value as a `tauri::State<'_, T>` argument.

### Unregistered command state

*(2.2.0)*

Invoking a command that requests `State<T>` for an unregistered type now returns an invocation error to the caller.

## Channels and queued responses

### Cloning IPC channels

*(2.4.0)*

A `tauri::ipc::Channel<TSend>` can now be cloned independently of whether the payload type `TSend` implements `Clone`.

### Webview ownership of queued IPC data

*(2026-09-tauri-apps-tauri-release-notes)*

Starting in 2.11.6 and 2.12.0, queued channel payloads and large invoke responses are readable only by the webview they belong to. Closing that webview purges its queued data.

### JavaScript channel handler errors

*(2026-10-tauri-apps-tauri-release-notes)*

Starting in 2.12.3, a JavaScript `Channel` continues delivering messages if its `onmessage` handler throws. The exception is rethrown asynchronously and still surfaces as an uncaught error.

## Event delivery and cleanup

### Events with pre-serialized JSON

*(2.3.0)*

Use `Emitter::emit_str` when the event payload is already serialized. Tauri uses the JSON directly, so an object encoded in the text arrives as an object in the listener.

```rust
use tauri::Emitter;

app.emit_str("status-changed", String::from(r#"{"ready":true}"#))?;
```

### Event delivery to multiple webview windows

*(ipc-state-and-tray)*

Use `Emitter::emit_filter` to select listeners by target kind and label. Match `EventTarget::WebviewWindow` when targeting listeners registered on webview windows.

```rust
use tauri::{AppHandle, Emitter, EventTarget};

fn publish_status(app: &AppHandle, status: &str) -> tauri::Result<()> {
    app.emit_filter("job-status", status, |target| {
        matches!(target, EventTarget::WebviewWindow { label }
            if label == "main" || label == "status")
    })
}
```

### Listener cleanup on window and webview destruction

*(2026-09-tauri-apps-tauri-release-notes)*

Destroying a window or webview removes Rust `listen` and `once` handlers registered on that target. Destroying a webview also removes its JavaScript event listeners from the backend.

## Tray creation and interaction

### JavaScript tray callbacks

*(ipc-state-and-tray)*

With the `tray-icon` Cargo feature enabled, create a tray icon with `TrayIcon.new` and use its `action` callback for pointer events. Attach a separate `action` to each menu item to receive its selected item ID.

```js
import { defaultWindowIcon } from '@tauri-apps/api/app';
import { Menu } from '@tauri-apps/api/menu';
import { TrayIcon } from '@tauri-apps/api/tray';

const menu = await Menu.new({
  items: [{ id: 'status', text: 'Status', action: (id) => console.log(id) }],
});

const tray = await TrayIcon.new({
  icon: (await defaultWindowIcon()) ?? undefined,
  menu,
  action: (event) => {
    if (event.type === 'Click') console.log(event.button, event.buttonState);
  },
});
```

### Application-wide tray icon events

*(2.2.0)*

Register `tauri::Builder::on_tray_icon_event` to handle events from any tray icon in the application.

### Tray menus on left click

*(2.2.0)*

Use `TrayIconBuilder::show_menu_on_left_click(false)` to disable opening the tray menu on left click. It replaces the deprecated `TrayIconBuilder::menu_on_left_click`, and Windows now supports both the builder setting and the runtime setter `TrayIcon::set_show_menu_on_left_click`.

### Right-click and manual tray menus

*(2026-11-tauri-apps-tauri-release-notes)*

`showMenuOnRightClick` defaults to `true`. Set it to `false` in `app.trayIcon` or `TrayIcon.new`, use `.show_menu_on_right_click(false)` on `TrayIconBuilder` before creation, or change it at runtime with `set_show_menu_on_right_click(false)` or JavaScript's `setShowMenuOnRightClick(false)`. Call `TrayIcon::show_menu` or `await tray.showMenu()` to open the menu at the cursor on demand.

### Linux tray clicks and tooltips

*(2026-11-tauri-apps-tauri-release-notes)*

Enable the `linux-ksni` Cargo feature to use the StatusNotifierItem D-Bus backend on Linux. It provides `TrayIconEvent::Click` for left and middle clicks and enables tray tooltips.

### Saving macOS tray positions

*(2026-11-tauri-apps-tauri-release-notes)*

Set `app.trayIcon.autosaveName`, `TrayIconBuilder::autosave_name`, or `autosaveName` in `TrayIcon.new` to give each macOS tray icon a stable key. The system restores the user's menu bar position by that key even if icons are created in a different order.

## Menu actions and callbacks

### Menu item and window callbacks

*(2026-11-tauri-apps-tauri-release-notes)*

Register a per-item callback with `handler` on `MenuItemBuilder`, `CheckMenuItemBuilder`, or `IconMenuItemBuilder`. Callbacks registered through `WindowBuilder::on_menu_event` or `WebviewWindowBuilder::on_menu_event` are removed when the window closes.

### Predefined menu actions

*(2026-11-tauri-apps-tauri-release-notes)*

`PredefinedMenuItem` adds `section_header`, `paste_and_match_style`, `delete`, `zoom`, `actual_size`, `zoom_in`, `zoom_out`, `start_speaking`, `stop_speaking`, `start_dictation`, and `emoji_and_symbols`. In JavaScript, use the PascalCase equivalents in `PredefinedMenuItemOptions.item`. `Zoom` is the macOS name for the maximize action.

### Linux editing menu actions

*(2026-11-tauri-apps-tauri-release-notes)*

The `linux-libxdo` Cargo feature is a no-op in 2.13, so you can remove it and the `libxdo-dev` build dependency. Linux dispatches predefined editing actions through GTK, using WebKitGTK editing commands when a webview has focus.

## Tray and menu images

### Template images for tray icons

*(2026-11-tauri-apps-tauri-release-notes)*

Use `iconIsTemplate` in `app.trayIcon` or `TrayIcon.new` in place of `iconAsTemplate`. Setting either name to `true` makes macOS render the icon as a template. Use `TrayIconBuilder::icon_templated` or `TrayIcon::set_icon_templated` (`setIconTemplated` in JavaScript) to update the image and template flag together, and `TrayIcon::icon_is_template` to read the flag. Migrate from the deprecated `icon_as_template`, `set_icon_as_template`, and `set_icon_with_as_template` methods and their JavaScript equivalents.

### Template images for menu icons

*(2026-11-tauri-apps-tauri-release-notes)*

On macOS, use `IconMenuItem::set_icon_templated` or `Submenu::set_icon_templated` to let the system recolor a menu icon. Both types expose `icon_is_template` to read the state.

### Platform-native tray and menu icons

*(2026-11-tauri-apps-tauri-release-notes)*

Use `TrayIconBuilder::native_icon` or `TrayIcon::set_native_icon` with a variant such as `NativeIcon::StatusAvailable`, or use `nativeIcon` in `TrayIcon.new` and `setNativeIcon` in JavaScript. Known variants map to freedesktop, AppKit, and stock Windows shell icons. `IconMenuItem::set_native_icon` and `Submenu::set_native_icon` now use the same platform mappings.

### Menu and tray input errors

*(2026-09-tauri-apps-tauri-release-notes)*

Incorrect menu item kinds now return `tauri::Error::UnexpectedMenuKind`, and a `Predefined` item passed to `menu:new` must supply its `item` option or the call returns an error. Converting an image to a menu or tray icon returns `tauri::Error::InvalidIcon` if its RGBA buffer does not match the image dimensions.
