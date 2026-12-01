---
name: tauri-knowledge-patch
description: Tauri
version: "2.13.0"
license: MIT
metadata:
  author: Nevaberry
---


# Tauri Compatibility Guidance

Use this skill when migrating a Tauri application, configuring command access,
working with windows or webviews, developing plugins, or packaging an application.
Use the topic references for complete API details, platform conditions, and examples.

## Reference index

| Reference | Topics |
| --- | --- |
| [Migration](references/migration.md) | Configuration moves, allowlist migration, origins, Cargo features, events, menus, sidecars, and removed APIs |
| [Configuration and security](references/configuration-security.md) | Config formats, hooks, capabilities, permissions, scopes, asset protocol, CSP, isolation, and headers |
| [Core plugins](references/core-plugins.md) | Dialogs, filesystem access, HTTP grants, stores, updater signing, feeds, and installation |
| [IPC, state, and tray](references/ipc-state-tray.md) | Command arguments, raw IPC, channels, managed state, events, menus, and tray icons |
| [Plugin and mobile development](references/plugin-mobile-development.md) | Plugin setup, generated permissions, typed scopes, native calls, mobile toolchains, and Android activities |
| [Project setup and distribution](references/project-distribution.md) | Scaffolding, Rust and native dependencies, build/bundle separation, resources, signing, and installers |
| [Windows, webviews, and runtime](references/windows-webviews-runtime.md) | Profiles, navigation, scripts, window options, event loops, restarts, paths, and platform integration |
| [Verso runtime](references/verso-runtime.md) | Experimental backend setup, supported integration features, and document-start scripts |

## Breaking changes and migration

### Configuration and origins

- Move `tauri.pattern` to `app.security.pattern` and `build.withGlobalTauri`
  to `app.withGlobalTauri`.
- Replace `build.devPath` with URL-only `build.devUrl`; replace `build.distDir`
  with `build.frontendDist`, whose Rust type is `FrontendDist` instead of `AppUrl`.
- Move updater settings from `tauri.bundle.updater` to `plugins.updater`.
  The core `UpdaterEvent` type was removed; remove the updater's `active` and `dialog` options.
- The default custom-protocol scheme changed from `https` to `http` on Windows
  and Android. Update affected origin checks and CSP entries.
- For a Windows app migrating from the v1 HTTPS origin, set `useHttpsScheme`
  to `true` to retain IndexedDB, localStorage, and cookies. Apps that used
  `dangerousUseHttpScheme` have their data on the HTTP origin.

### Permissions and command scopes

- `cargo tauri migrate` with the v2 CLI converts the v1 allowlist into a capability
  file under `src-tauri/capabilities`.
- Capabilities assign command permissions and scopes to windows and webviews.
  Tauri checks permission before dispatch and attaches the scope; the receiving
  command must interpret and enforce that scope itself.
- Commands registered with `Builder::invoke_handler` are callable by default
  from app windows and webviews. To gate one, enroll it in the build manifest,
  define its permission, and grant that permission in the intended capability.
- A populated `app.security.capabilities` list selects the entire active set.
  Include every capability-file identifier the build should use.
- A `windows` match grants the capability to every webview in that window.
  For access by webview label, omit `windows` and match `webviews`.

### Rust types, state, and event loops

- Move types from `tauri::command` to `tauri::ipc`; keep `#[tauri::command]`.
- For the v1 window abstraction with a webview, use `WebviewWindow` and
  `WebviewWindowBuilder`. Multiple webviews in one native window require `unstable`.
- `WebviewWindow::url()` returns a `Result`. `App::handle()` and
  `Manager::app_handle()` borrow the handle; clone it when ownership is needed.
- `Manager::unmanage` is deprecated because removing managed values can invalidate
  outstanding references. Keep a container such as `Mutex<Option<T>>` registered
  and update its contents under the lock.
- `InvokeMessage::state` and `InvokeMessage::state_ref` are deprecated.
  Inject managed values with a `tauri::State<'_, T>` command argument.
- Use `App::run_return` for an exit code and host cleanup after the loop finishes.
  On iOS it falls back to `App::run`; `App::run_iteration` is deprecated because
  calling it in a loop can busy-wait.
- Use `AppHandle::request_restart()` when cleanup needs reliable exit-event delivery.
  A manual `cleanup_before_exit` call must be followed by immediate exit.

### Dependencies and platform migrations

- Tauri 2.13 requires Rust 1.92 or newer. When exchanging native types with Tauri,
  match its versions of the native crates; see the dependency compatibility reference.
- Tauri 2.12 locks unstable crates to specific minor versions. If you also depend
  on one directly, use the minor version selected by your Tauri release.
- Import `WebviewAttributes` from `tauri-runtime`; Tauri removed its re-export.
- In Tauri 2.13, `linux-libxdo` is a no-op; you can remove it and `libxdo-dev`.
  Linux dispatches predefined editing actions through GTK and uses WebKitGTK
  editing commands when a webview has focus.
- Tauri 2.12.1 supports transparent and fullscreen windows in standard macOS builds.
  If enabled for those options, `macos-private-api` and `app.macOSPrivateAPI` can be dropped.
- Android plugin JSON serialization sends `JSObject` and `JSArray` as ordinary
  objects and arrays. Remove frontend unwrapping of `nameValuePairs` or `values`.
- Declare Swift `@_cdecl` functions called from Rust as `public` so Xcode 27
  release builds keep their symbols available to the linker.

### Deprecated profiles, dialog permissions, and tray options

- Use `profileIdentifier` or the builders' `profile_identifier` for browsing profiles.
  Migrate from `dataStoreIdentifier`, `data_store_identifier`, and the old
  data-store listing/removal APIs to the profile APIs in the runtime reference.
- Use `dialog:allow-message` and `dialog:deny-message` for message, ask, and confirm
  dialogs. Dedicated ask/confirm permissions are deprecated aliases scheduled for v3 removal.
- Use `TrayIconBuilder::show_menu_on_left_click` in place of `menu_on_left_click`.
- Use `iconIsTemplate` instead of `iconAsTemplate`; use `icon_templated` or
  `set_icon_templated` to update a tray image and its template flag together.

## Capabilities, assets, and security

Set `remote.urls` to opt matching remote pages into a capability's permissions.
A deny applies only when its capability matches the caller's local or remote context.
With `dynamic-acl`, scopes from `add_capability` stay separate from unrelated
build-time command scopes; a scoped multi-command permission contributes each value once.

`build.removeUnusedCommands` prunes commands using declared capabilities.
Include commands needed by dynamically registered capabilities in build-time capabilities too.
Use `WebviewWindow::resolve_command_scope` for runtime command-scope lookup.

Enable local assets with `app.security.assetProtocol.enable` and configure `scope`.
Denies win; hidden components require a literal leading dot by default on Unix,
while Windows allows wildcards to match it. For Linux HTML audio/video playback,
the GStreamer plugin reads media files independently of `app.security.assetProtocol.scope`.

`app.security.csp` applies in development unless `devCsp` is set. Tauri injects
nonce and hash sources by default; `dangerousDisableAssetCspModification` controls this.
`app.security.headers` adds headers to non-error responses served to the webview;
IPC messages bypass it.

## Commands, channels, and events

Use a `Result<T, E>` return type for an async command taking a borrowed argument
such as `&str` or `State<'_, T>`. An unregistered `State<T>` produces an invocation error.
Pass an `ArrayBuffer` or `Uint8Array` as `invoke`'s second argument for a binary body;
inject `tauri::ipc::Request` and match `InvokeBody::Raw` in Rust.

`invoke` serialization uses an object's `[SERIALIZE_TO_IPC_FN]()` return value when present.
It accepts a `Headers` instance in its third argument; non-ASCII `options.headers` throw.
Use `tauri::command_metadata!(greet)` for command metadata. The `specta` Cargo feature
supports raw `tauri::ipc::Request` and `tauri::ipc::Response` in generated bindings.

Queued channel payloads and large invoke responses belong to their webview;
closing it purges them. A JavaScript `Channel` continues delivery when `onmessage`
throws, rethrowing the exception asynchronously as an uncaught error.

`emit` broadcasts to all listeners; use `emit_to` or `emitTo` for a specific target.
Use `Emitter::emit_filter` with `EventTarget::WebviewWindow` for selected webview windows,
and `Emitter::emit_str` for already serialized JSON. Destroying a window or webview
removes its Rust `listen` and `once` handlers; webview destruction also removes
its JavaScript event listeners from the backend.

## Windows, webviews, and paths

Use `profileIdentifier` to select a WebKit data store on macOS/iOS or a named
WebView2 profile on Windows. Windows profiles can share a data directory and browser
process while isolating cookies and storage. List/delete profiles through
`fetchProfileIdentifiers` and `removeProfile`, or the corresponding `AppHandle` methods.

Use `WindowConfig::on_new_window` for declarative new-window handling: `urls` uses
globs by default and URLPattern with `url-pattern`. Use `limitNavigationsToAppBoundDomains`
to restrict a webview to app-bound domains. A permission handler can return
`PermissionResponse::Allow`, `PermissionResponse::Deny`, or `PermissionResponse::Default`.

On Windows, `"browserAcceleratorKeys": false` disables browser shortcuts such as
F5, Ctrl+R, Ctrl+F, and Ctrl+P. Use `initialization_script_on_all_frames(script)`
to inject into the main frame and subframes. WebKit link previews are enabled by
default; `.allow_link_preview(false)` disables them on macOS and iOS.

Set `app.appDirectoriesOverride` for one root or per-directory overrides of
`app_*_dir` paths; `Context::config_mut` supports runtime configuration.
Use `Webview::convert_file_src` or `WebviewWindow::convert_file_src` to honor that
webview's `useHttpsScheme`, and `PathResolver::resolve_external_bin` or
`resolveExternalBin` for binaries listed in `bundle.externalBin`.

## Plugins and mobile integration

Plugin setup receives `PluginApi`; official plugin major versions track Tauri's major,
but individual plugins can introduce API breaks in a minor release.
Generate plugin command permissions in `build.rs` and grant the namespaced permission
in the app capability. Typed `CommandScope` and `GlobalScope` expose `.allows()` and `.denies()`.

Use `run_mobile_plugin_with_webview` or `run_mobile_plugin_with_webview_async` for
a native call with the calling webview's host. Presentation helpers return `nil`
or `null` if that contextual host is gone; a webview lost before native dispatch
causes `ORIGIN_UNAVAILABLE`. Android contextual result requests can return `RESULT_PENDING`
when one of the same kind is already pending for the calling activity.

Handle `RunEvent::ActivityRequested` by passing `activity_id` to the new window's
builder. Android Back is handled by Tauri only with webview back history or a
`back-button` listener; otherwise Android handles it, enabling predictive back-to-home
on Android 16. Use `tauri ios dev --host` for an unreachable localhost development server.

## Stores, updates, and packaging

Load stores with `await load('settings.json', options)` or `new LazyStore('settings.json')`.
Rust and JavaScript share the loaded store for a path, so later loads ignore new options.
`autoSave` defaults to 100 milliseconds; `false` disables debounced saves, but graceful
exit still saves changes. `await store.save()` writes immediately.

Updater signature verification is mandatory: put public key contents in
`plugins.updater.pubkey` and supply `TAURI_SIGNING_PRIVATE_KEY` outside `.env`.
An endpoint's 2xx response stops fallback. Static feeds validate every listed platform
before comparing versions; dynamic endpoints return `204 No Content` or `200 OK`
with top-level `version`, `url`, and `signature`.

Use `build --no-bundle`, then `bundle` with each release channel's formats and config.
Pin `bundle.windows.wix.upgradeCode` to the existing MSI GUID before renaming a product.
The updater exits the Windows app before installation; register cleanup with `.on_before_exit(...)`.
See the distribution and plugin references for installer modes, signing, and artifact formats.

## Experimental Verso integration

The experimental `tauri-runtime-verso` backend replaces `tauri-runtime-wry`.
The March 2025 integration required building Verso for `versoview`; set its executable
path and optional Servo resource directory before creating any webview window,
and register `INVOKE_SYSTEM_SCRIPTS`. See the Verso reference for its supported features
and the window features that were planned for later support.
