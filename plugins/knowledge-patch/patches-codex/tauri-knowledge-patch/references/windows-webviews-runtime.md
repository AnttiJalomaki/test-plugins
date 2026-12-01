# Windows, Webviews, and Application Runtime

## Window creation, appearance, parenting, and badges

### Per-webview developer tools

(2.1.0)

Set `devtools` on an entry in `app.windows` or in JavaScript webview creation options to control developer tools for that webview. In Rust, use `WebviewWindowBuilder::devtools` or `WebviewBuilder::devtools`, for example `.devtools(false)` when building a webview with developer tools disabled.

### Initial webview focus

(2.1.0)

Webviews take focus on creation by default. Set `.focused(false)` on `WebviewBuilder` to create a webview without taking focus.

### Windows window class names

(2.1.0)

Set `windowClassname` on an entry in `app.windows`, for example `{ "label": "main", "windowClassname": "ExampleMainWindow" }`, to choose the native window class on Windows. The same setting is available through `WindowBuilder::window_classname` and `WebviewWindowBuilder::window_classname`.

### Native resize handles on Windows

(2.3.0)

Undecorated Windows windows with shadows now have native resize handles outside the client area.

### macOS traffic-light positioning

(2.4.0)

Set `trafficLightPosition` on a window with an overlay title bar to position the close, minimize, and zoom buttons. For a window created in Rust, use `WebviewWindowBuilder::traffic_light_position`.

```json
{
  "app": {
    "windows": [{
      "label": "main",
      "titleBarStyle": "Overlay",
      "trafficLightPosition": { "x": 16, "y": 20 }
    }]
  }
}
```

### Window size at creation

(2.5.0)

Set `preventOverflow` on a configured window to keep its initial size within the monitor bounds. In Rust, both `WindowBuilder` and `WebviewWindowBuilder` offer `prevent_overflow()` and `prevent_overflow_with_margin(...)` for extra clearance.

```json
{
  "app": {
    "windows": [{ "label": "main", "preventOverflow": true }]
  }
}
```

### Parent window labels

Set a window's `parent` to another window's label, for example `{"label":"inspector","parent":"main"}` in `app.windows`. The parent becomes the owner on Windows, where minimizing it hides the owned window and destroying it closes the owned window. Linux creates a transient window, and macOS creates a child window.

### Windows redirection bitmap

(2026-09-tauri-apps-tauri-release-notes)

Set `"noRedirectionBitmap": true` in an `app.windows` entry to disable the window's redirection bitmap on Windows. The Rust equivalents are `WindowBuilder::no_redirection_bitmap` and `WebviewWindowBuilder::no_redirection_bitmap`.

### Fullscreen on a selected monitor

(2026-09-tauri-apps-tauri-release-notes)

Use `Window::set_fullscreen_on_monitor` or `WebviewWindow::set_fullscreen_on_monitor` to enter fullscreen on the monitor containing a given physical position. JavaScript's `setFullscreenOnMonitor` requires `core:window:allow-set-fullscreen-on-monitor` in the calling webview's capability.

### macOS activation at launch

(2026-09-tauri-apps-tauri-release-notes)

Use `tauri::Builder::activate_ignoring_other_apps` to control whether the app activates at launch while another app is active.

### Liquid Glass window effects

(2026-09-tauri-apps-tauri-release-notes)

Use the `Regular` or `Clear` window effect on macOS for Liquid Glass. On macOS 27.0 and newer, enable the window effects `interactive` option to make the glass respond visually to user interaction.

### macOS transparency and fullscreen

(2026-09-tauri-apps-tauri-release-notes)

Tauri 2.12.1 supports transparent and fullscreen windows in standard macOS builds. If you enabled `macos-private-api` and `app.macOSPrivateAPI` for those window options, you can drop both settings.

### Platform-specific window and mobile badge counts

(2.2.0)

On `Window` and `WebviewWindow`, use `set_badge_count` on Linux, macOS, and iOS, `set_badge_label` on macOS, and `set_overlay_icon` on Windows.

(2026-11-tauri-apps-tauri-release-notes)

JavaScript's `Window#setBadgeCount` now sets the app icon badge on iOS through the core window plugin. The JavaScript and Rust badge-count setters are no-ops on Android.

## Browsing profiles, storage, extensions, and network settings

### Browsing profiles, legacy data stores, and data directories

(2026-11-tauri-apps-tauri-release-notes)

Set `profileIdentifier` in a window config entry or JavaScript webview options, or call `profile_identifier` on `WebviewBuilder` or `WebviewWindowBuilder`. It selects a WebKit data store on macOS and iOS, or a WebView2 named profile on Windows, where webviews can share a data directory and browser process while isolating cookies and storage.

List and delete profiles with `AppHandle::fetch_profile_identifiers` and `AppHandle::remove_profile`, or `fetchProfileIdentifiers` and `removeProfile` in JavaScript. Migrate from the deprecated `dataStoreIdentifier` options, `data_store_identifier` builder methods, and `fetchDataStoreIdentifiers` and `removeDataStore` APIs (`fetch_data_store_identifiers` and `remove_data_store` in Rust).

(2.2.0)

On macOS, use `WebviewWindowBuilder::data_store_identifier` or `WebviewBuilder::data_store_identifier` to select a webview data store by identifier.

(configuration-reference)

In `app.windows`, `dataDirectory` is relative to the app data directory followed by the window label. Use the Rust builder's `data_directory` method for an absolute path, and use `dataStoreIdentifier` with an array of exactly 16 bytes on macOS 14+ and iOS 17+.

(2026-11-tauri-apps-tauri-release-notes)

The `dataDirectory` and legacy `dataStoreIdentifier` settings now take effect in window configuration and JavaScript webview options on their supported platforms.

### WebView2 options shared by a data directory

Windows webviews sharing a data directory must agree on `additionalBrowserArgs`, `browserExtensionsEnabled`, and `scrollBarStyle`. Custom `additionalBrowserArgs` replace the default Wry arguments, and `"scrollBarStyle": "fluentOverlay"` requires WebView2 Runtime 125.0.2535.41 or newer.

### Browser extension paths

(2.2.0)

On Linux and Windows, set `.extensions_path(...)` on `WebviewWindowBuilder` or `WebviewBuilder` to point the webview at its browser extensions.

### Background throttling policy and configuration

(2.3.0)

WebKit webviews can override the default policy for throttling pages in the background.

(configuration-reference)

Use `backgroundThrottling` in an `app.windows` entry to choose `"disabled"`, `"throttle"`, or `"suspend"`. The setting is supported on macOS 14+ and iOS 17+.

### Webview proxy configuration

Set `proxyUrl` on an `app.windows` entry to an HTTP or SOCKS5 proxy, for example `"proxyUrl": "socks5://127.0.0.1:1080"`. On macOS this requires the `macos-proxy` Cargo feature and macOS 14 or newer.

## Cookies, navigation, permissions, and browser behavior

### Webview cookie access

(2.4.0)

Read cookies from Rust with `Webview::cookies()` or `WebviewWindow::cookies()`. Use `Webview::cookies_for_url(url)` to retrieve cookies applicable to a specific URL.

### Disabling webview JavaScript

(2.4.0)

Call `.disable_javascript()` on `WebviewBuilder` or `WebviewWindowBuilder` to turn off JavaScript execution in the new webview.

### Navigation through shared references

(2.3.0)

`Webview::navigate` and `WebviewWindow::navigate` now take `&self`, so navigation works through shared references.

### App-bound webview navigation

(2026-09-tauri-apps-tauri-release-notes)

Set `"limitNavigationsToAppBoundDomains": true` in an `app.windows` entry to restrict that webview's navigation to app-bound domains. For webviews created in Rust, use `WebviewBuilder::limit_navigations_to_app_bound_domains` or `WebviewWindowBuilder::limit_navigations_to_app_bound_domains`.

### New-window URL matching

(2026-11-tauri-apps-tauri-release-notes)

Use `WindowConfig::on_new_window` to configure webview new-window handling declaratively. Its `urls` scope matches globs by default and uses the URLPattern spec when the `url-pattern` Cargo feature is enabled.

### Webview permission decisions

(2026-09-tauri-apps-tauri-release-notes)

Tauri exposes Wry's permission handler for requests such as `DisplayCapture`, `Midi`, `LocalFonts`, `FileSystemAccess`, and `Autoplay`. Return `PermissionResponse::Allow`, `PermissionResponse::Deny`, or `PermissionResponse::Default` to delegate to the webview's default behavior.

### Windows browser shortcuts

(2026-11-tauri-apps-tauri-release-notes)

Set `"browserAcceleratorKeys": false` on an `app.windows` entry to disable browser shortcuts such as F5, Ctrl+R, Ctrl+F, and Ctrl+P on Windows. The Rust equivalents are `.browser_accelerator_keys(false)` on `WebviewBuilder` and `WebviewWindowBuilder`.

### Webview zoom with the mouse wheel

(2.4.0)

Set `zoomHotkeysEnabled: true` on a window to enable mouse-wheel zoom alongside keyboard zoom. Zooming in also recognizes `Ctrl`+`+` or `Cmd`+`+` on layouts such as Swedish.

### Link previews on macOS and iOS

(2.5.0)

Set `.allow_link_preview(false)` on `WebviewBuilder` or `WebviewWindowBuilder` to disable WebKit link previews. They are enabled by default.

## Scripts, keyboard views, protocols, and child layout

### Initialization scripts in subframes

(2.5.0)

Use `initialization_script_on_all_frames(script)` on `WebviewBuilder` or `WebviewWindowBuilder` to inject an initialization script into both the main frame and subframes. Runtime code using `WebviewAttributes` has the same method.

### iOS keyboard accessory views

(2.5.0)

On iOS, use `with_input_accessory_view_builder` on `WebviewBuilder` or `WebviewWindowBuilder` to supply a native view above the keyboard for webview text input.

### String arguments for Rust scripts

(2.5.0)

`Webview::eval` and `WebviewWindow::eval` accept `impl Into<String>`, so they can take ownership of a generated script directly. `Builder::invoke_system` accepts its script argument as `AsRef<str>`.

### HTTPS custom protocols on Windows and Android

(2.1.0)

Set `useHttpsScheme` on an entry in `app.windows` to serve its custom protocols at `https://<scheme>.localhost` on Windows and Android. For a webview built in Rust, set `.use_https_scheme(true)` on its `WebviewWindowBuilder` or `WebviewBuilder`.

```json
{
  "app": {
    "windows": [{ "label": "main", "useHttpsScheme": true }]
  }
}
```

### Webview-aware file URL conversion in Rust

(2026-09-tauri-apps-tauri-release-notes)

Use `Webview::convert_file_src` or `WebviewWindow::convert_file_src` to generate a file URL from Rust. The method uses the target webview's `useHttpsScheme` setting to select the scheme.

### Default app URL on macOS, iOS, and Linux

(2026-11-tauri-apps-tauri-release-notes)

The app now loads at `tauri://localhost/` on macOS, iOS, and Linux. Include the trailing slash when comparing against `location.href`.

### Child webview layout on Linux

(2026-11-tauri-apps-tauri-release-notes)

With `unstable` enabled, `Window::add_child` places each webview at its requested bounds, clips it at the window edge, and keeps its position when `Webview::reparent` moves it. Webviews that resize with their window now use the area allocated by GTK, excluding space taken by the menu bar and Wayland client-side decorations.

## Event loop, exit, restart, and thread coordination

### Public exit-request type

(2.3.0)

Import `tauri::ExitRequestApi` when a function signature needs to name the API carried by `RunEvent::ExitRequested`.

### Returning from the event loop and honoring restarts

(2.4.0)

Use `App::run_return` to receive the requested exit code and run host cleanup after the event loop finishes. On iOS it falls back to `App::run` behavior, and `App::run_iteration` is deprecated because calling it in a loop can busy-wait.

(2.5.0)

`App::run_return` now honors both `AppHandle::restart()` and `AppHandle::request_restart()`.

### Restart event delivery

(2.4.0)

Use `AppHandle::request_restart()` when restart cleanup depends on reliable exit-event delivery. When `AppHandle::restart()` waits for the event loop, it now waits through delivery of `RunEvent::Exit` before restarting.

### Core app exit from JavaScript

(2026-09-tauri-apps-tauri-release-notes)

Grant `core:app:allow-exit` in the calling webview's capability and import `exit` from `@tauri-apps/api/app` to quit through the core `plugin:app|exit` command. On Android, `AppHandle::exit` and the process plugin's exit command now finish the activity so the system can run its close transition.

### macOS bundle relaunch and background focus

(2026-10-tauri-apps-tauri-release-notes)

Starting in 2.12.2, `tauri::process::restart` and `AppHandle::restart` relaunch the macOS app bundle through LaunchServices (`open -n`). The new instance receives the original arguments and starts independently of the exiting process's standard streams and process group.

(2026-11-tauri-apps-tauri-release-notes)

Starting in 2.12.6, `tauri::process::restart` and `AppHandle::restart` relaunch the macOS app in the background, preserving focus in the user's active app.

### Display handles from worker threads

(2026-11-tauri-apps-tauri-release-notes)

Off the main thread, `WryHandle::display_handle` now waits for the event loop to handle the request. If the main thread synchronously waits for a worker making this call, both threads can block.

## Paths, assets, and executable icons

### Android home directory

(2.1.0)

`PathResolver::home_dir()` is now available on Android.

### Cloneable path resolver

(2.3.0)

`PathResolver` now implements `Clone`, so code that borrows a resolver can obtain an owned copy.

### Android content URI filenames

(2.4.0)

Pass Android `content://` URIs returned by file dialogs directly to `basename` and `extname` from `@tauri-apps/api/path`. In Rust, use `PathResolver::file_name` to resolve the filename from a content URI on Android and from the filesystem path on other platforms.

### Android video directory

(2026-09-tauri-apps-tauri-release-notes)

`$VIDEO` and `video_dir()` now resolve to the app-specific Movies directory. When migrating existing files, look for data written by earlier releases in external cache storage.

### Empty path normalization

(2026-09-tauri-apps-tauri-release-notes)

`normalize('')` from `@tauri-apps/api/path` now resolves to `'.'`, matching `join('')`.

### Sidecar binary paths

(2026-11-tauri-apps-tauri-release-notes)

Use `PathResolver::resolve_external_bin` in Rust or `resolveExternalBin` from `@tauri-apps/api/path` to resolve a binary listed in `bundle.externalBin`.

### Relative asset lookup paths

(2.4.0)

`tauri::AssetResolver::get` and `get_for_scheme` now preserve the first character of paths passed without a leading slash, such as `index.html`.

### Windows icons embedded in the executable

(2026-09-tauri-apps-tauri-release-notes)

Use `Image::from_app_icon_resource` for the packaged app icon, or `Image::from_icon_resource` with an `IconResource` ID or name for a specific icon. `tauri::generate_context!` now loads `default_window_icon` from the app icon resource, whose ID is `tauri_utils::platform::WINDOWS_APP_ICON_RESOURCE_ID`.
