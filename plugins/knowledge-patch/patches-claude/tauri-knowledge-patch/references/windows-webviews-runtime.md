# Windows, Webviews, and Application Runtime

## Webview creation, scripting, and browser behavior

### Per-webview developer tools

*(2.1.0)*

Set `devtools` on an entry in `app.windows` or in JavaScript webview creation options to control developer tools for that webview. In Rust, use `WebviewWindowBuilder::devtools` or `WebviewBuilder::devtools`, for example `.devtools(false)` when building a webview with developer tools disabled.

### Initial webview focus

*(2.1.0)*

Webviews take focus on creation by default. Set `.focused(false)` on `WebviewBuilder` to create a webview without taking focus.

### Disabling webview JavaScript

*(2.4.0)*

Call `.disable_javascript()` on `WebviewBuilder` or `WebviewWindowBuilder` to turn off JavaScript execution in the new webview.

### Initialization scripts in subframes

*(2.5.0)*

Use `initialization_script_on_all_frames(script)` on `WebviewBuilder` or `WebviewWindowBuilder` to inject an initialization script into both the main frame and subframes. Runtime code using `WebviewAttributes` has the same method.

### String arguments for Rust scripts

*(2.5.0)*

`Webview::eval` and `WebviewWindow::eval` accept `impl Into<String>`, so they can take ownership of a generated script directly. `Builder::invoke_system` accepts its script argument as `AsRef<str>`.

### Link previews on macOS and iOS

*(2.5.0)*

Set `.allow_link_preview(false)` on `WebviewBuilder` or `WebviewWindowBuilder` to disable WebKit link previews. They are enabled by default.

### iOS keyboard accessory views

*(2.5.0)*

On iOS, use `with_input_accessory_view_builder` on `WebviewBuilder` or `WebviewWindowBuilder` to supply a native view above the keyboard for webview text input.

### Browser extension paths

*(2.2.0)*

On Linux and Windows, set `.extensions_path(...)` on `WebviewWindowBuilder` or `WebviewBuilder` to point the webview at its browser extensions.

### WebView2 options shared by a data directory

*(configuration-reference)*

Windows webviews sharing a data directory must agree on `additionalBrowserArgs`, `browserExtensionsEnabled`, and `scrollBarStyle`. Custom `additionalBrowserArgs` replace the default Wry arguments, and `"scrollBarStyle": "fluentOverlay"` requires WebView2 Runtime 125.0.2535.41 or newer.

### Webview proxy configuration

*(configuration-reference)*

Set `proxyUrl` on an `app.windows` entry to an HTTP or SOCKS5 proxy, for example `"proxyUrl": "socks5://127.0.0.1:1080"`. On macOS this requires the `macos-proxy` Cargo feature and macOS 14 or newer.

### Windows browser shortcuts

*(2026-11-tauri-apps-tauri-release-notes)*

Set `"browserAcceleratorKeys": false` on an `app.windows` entry to disable browser shortcuts such as F5, Ctrl+R, Ctrl+F, and Ctrl+P on Windows. The Rust equivalents are `.browser_accelerator_keys(false)` on `WebviewBuilder` and `WebviewWindowBuilder`.

### Webview zoom with the mouse wheel

*(2.4.0)*

Set `zoomHotkeysEnabled: true` on a window to enable mouse-wheel zoom alongside keyboard zoom. Zooming in also recognizes `Ctrl`+`+` or `Cmd`+`+` on layouts such as Swedish.

### Background throttling

*(2.3.0)*

WebKit webviews can override the default policy for throttling pages in the background.

*(configuration-reference)*

Use `backgroundThrottling` in an `app.windows` entry to choose `"disabled"`, `"throttle"`, or `"suspend"`. The setting is supported on macOS 14+ and iOS 17+.

## Browsing profiles and cookies

### Webview profiles, data directories, and legacy data stores

*(2026-11-tauri-apps-tauri-release-notes)*

Set `profileIdentifier` in a window config entry or JavaScript webview options, or call `profile_identifier` on `WebviewBuilder` or `WebviewWindowBuilder`. It selects a WebKit data store on macOS and iOS, or a WebView2 named profile on Windows, where webviews can share a data directory and browser process while isolating cookies and storage.

List and delete profiles with `AppHandle::fetch_profile_identifiers` and `AppHandle::remove_profile`, or `fetchProfileIdentifiers` and `removeProfile` in JavaScript. Migrate from the deprecated `dataStoreIdentifier` options, `data_store_identifier` builder methods, and `fetchDataStoreIdentifiers` and `removeDataStore` APIs (`fetch_data_store_identifiers` and `remove_data_store` in Rust).

*(configuration-reference)*

In `app.windows`, `dataDirectory` is relative to the app data directory followed by the window label. Use the Rust builder's `data_directory` method for an absolute path, and use `dataStoreIdentifier` with an array of exactly 16 bytes on macOS 14+ and iOS 17+.

*(2.2.0)*

On macOS, use `WebviewWindowBuilder::data_store_identifier` or `WebviewBuilder::data_store_identifier` to select a webview data store by identifier.

*(2026-11-tauri-apps-tauri-release-notes)*

The `dataDirectory` and legacy `dataStoreIdentifier` settings now take effect in window configuration and JavaScript webview options on their supported platforms.

### Webview cookie access

*(2.4.0)*

Read cookies from Rust with `Webview::cookies()` or `WebviewWindow::cookies()`. Use `Webview::cookies_for_url(url)` to retrieve cookies applicable to a specific URL.

## Navigation and permission decisions

### Navigation through shared references

*(2.3.0)*

`Webview::navigate` and `WebviewWindow::navigate` now take `&self`, so navigation works through shared references.

### App-bound webview navigation

*(2026-09-tauri-apps-tauri-release-notes)*

Set `"limitNavigationsToAppBoundDomains": true` in an `app.windows` entry to restrict that webview's navigation to app-bound domains. For webviews created in Rust, use `WebviewBuilder::limit_navigations_to_app_bound_domains` or `WebviewWindowBuilder::limit_navigations_to_app_bound_domains`.

### New-window URL matching

*(2026-11-tauri-apps-tauri-release-notes)*

Use `WindowConfig::on_new_window` to configure webview new-window handling declaratively. Its `urls` scope matches globs by default and uses the URLPattern spec when the `url-pattern` Cargo feature is enabled.

### Webview permission decisions

*(2026-09-tauri-apps-tauri-release-notes)*

Tauri exposes Wry's permission handler for requests such as `DisplayCapture`, `Midi`, `LocalFonts`, `FileSystemAccess`, and `Autoplay`. Return `PermissionResponse::Allow`, `PermissionResponse::Deny`, or `PermissionResponse::Default` to delegate to the webview's default behavior.

## Origins and custom protocols

### Custom protocol handlers, HTTPS, and Windows storage migration

*(2.0.0-migration)*

Return `http::Response` directly from a `register_uri_scheme_protocol` handler and construct a response with status 400 or higher for errors. On Windows and Android the default custom-protocol scheme changed from `https` to `http`, so update origin checks and CSP entries that depend on the old scheme.

```rust
tauri::Builder::default().register_uri_scheme_protocol("example", |_context, _request| {
    tauri::http::Response::builder()
        .status(404)
        .body(Vec::<u8>::new())
        .expect("valid 404 response")
});
```

*(2.1.0)*

Set `useHttpsScheme` on an entry in `app.windows` to serve its custom protocols at `https://<scheme>.localhost` on Windows and Android. For a webview built in Rust, set `.use_https_scheme(true)` on its `WebviewWindowBuilder` or `WebviewBuilder`.

```json
{
  "app": {
    "windows": [{ "label": "main", "useHttpsScheme": true }]
  }
}
```

*(stable-v1-to-v2-migration)*

When upgrading a Windows app that used the v1 HTTPS origin, set `useHttpsScheme` to `true` to retain access to its IndexedDB, localStorage, and cookies. Apps that already used v1's `dangerousUseHttpScheme` have their data on the HTTP origin.

### Default app URL on macOS, iOS, and Linux

*(2026-11-tauri-apps-tauri-release-notes)*

The app now loads at `tauri://localhost/` on macOS, iOS, and Linux. Include the trailing slash when comparing against `location.href`.

## Filesystem paths and asset delivery

### Application directory overrides

*(2026-09-tauri-apps-tauri-release-notes)*

Set `app.appDirectoriesOverride` to redirect paths returned by the `app_*_dir` APIs, either under one root or with per-directory overrides. This is useful for portable apps because Tauri and plugins that use those APIs pick up the same paths. To configure the override at runtime, mutate the app configuration through `Context::config_mut`.

### Cloneable path resolver

*(2.3.0)*

`PathResolver` now implements `Clone`, so code that borrows a resolver can obtain an owned copy.

### Android home directory

*(2.1.0)*

`PathResolver::home_dir()` is now available on Android.

### Android content URI filenames

*(2.4.0)*

Pass Android `content://` URIs returned by file dialogs directly to `basename` and `extname` from `@tauri-apps/api/path`. In Rust, use `PathResolver::file_name` to resolve the filename from a content URI on Android and from the filesystem path on other platforms.

### Android video directory

*(2026-09-tauri-apps-tauri-release-notes)*

`$VIDEO` and `video_dir()` now resolve to the app-specific Movies directory. When migrating existing files, look for data written by earlier releases in external cache storage.

### Empty path normalization

*(2026-09-tauri-apps-tauri-release-notes)*

`normalize('')` from `@tauri-apps/api/path` now resolves to `'.'`, matching `join('')`.

### Sidecar binary paths

*(2026-11-tauri-apps-tauri-release-notes)*

Use `PathResolver::resolve_external_bin` in Rust or `resolveExternalBin` from `@tauri-apps/api/path` to resolve a binary listed in `bundle.externalBin`.

### Webview-aware file URL conversion in Rust

*(2026-09-tauri-apps-tauri-release-notes)*

Use `Webview::convert_file_src` or `WebviewWindow::convert_file_src` to generate a file URL from Rust. The method uses the target webview's `useHttpsScheme` setting to select the scheme.

### Relative asset lookup paths

*(2.4.0)*

`tauri::AssetResolver::get` and `get_for_scheme` now preserve the first character of paths passed without a leading slash, such as `index.html`.

### Asset protocol multi-range responses

*(2026-09-tauri-apps-tauri-release-notes)*

A multi-range `asset://` request now returns `206 Partial Content` with a `multipart/byteranges` content type and a terminating boundary in the response body.

### Linux asset-protocol audio and video

*(2026-11-tauri-apps-tauri-release-notes)*

On Linux, HTML audio and video elements can play `asset://` URLs when `app.security.assetProtocol.enable` is true. The GStreamer plugin reads media files directly, independently of `app.security.assetProtocol.scope`.

The `deb`, `rpm`, and `pacman` bundles ship the plugin under `/usr/lib/<productName>/gstreamer-1.0`. AppImage includes it with `bundle.linux.appimage.bundleMediaFramework` enabled, and `tauri dev` downloads it to the tools directory for development builds.

## Window geometry, appearance, and platform integration

### Windows window class names

*(2.1.0)*

Set `windowClassname` on an entry in `app.windows`, for example `{ "label": "main", "windowClassname": "ExampleMainWindow" }`, to choose the native window class on Windows. The same setting is available through `WindowBuilder::window_classname` and `WebviewWindowBuilder::window_classname`.

### Window size at creation

*(2.5.0)*

Set `preventOverflow` on a configured window to keep its initial size within the monitor bounds. In Rust, both `WindowBuilder` and `WebviewWindowBuilder` offer `prevent_overflow()` and `prevent_overflow_with_margin(...)` for extra clearance.

```json
{
  "app": {
    "windows": [{ "label": "main", "preventOverflow": true }]
  }
}
```

### Native resize handles on Windows

*(2.3.0)*

Undecorated Windows windows with shadows now have native resize handles outside the client area.

### Parent window labels

*(configuration-reference)*

Set a window's `parent` to another window's label, for example `{"label":"inspector","parent":"main"}` in `app.windows`. The parent becomes the owner on Windows, where minimizing it hides the owned window and destroying it closes the owned window. Linux creates a transient window, and macOS creates a child window.

### macOS traffic-light positioning

*(2.4.0)*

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

### Windows redirection bitmap

*(2026-09-tauri-apps-tauri-release-notes)*

Set `"noRedirectionBitmap": true` in an `app.windows` entry to disable the window's redirection bitmap on Windows. The Rust equivalents are `WindowBuilder::no_redirection_bitmap` and `WebviewWindowBuilder::no_redirection_bitmap`.

### Fullscreen on a selected monitor

*(2026-09-tauri-apps-tauri-release-notes)*

Use `Window::set_fullscreen_on_monitor` or `WebviewWindow::set_fullscreen_on_monitor` to enter fullscreen on the monitor containing a given physical position. JavaScript's `setFullscreenOnMonitor` requires `core:window:allow-set-fullscreen-on-monitor` in the calling webview's capability.

### Liquid Glass window effects

*(2026-09-tauri-apps-tauri-release-notes)*

Use the `Regular` or `Clear` window effect on macOS for Liquid Glass. On macOS 27.0 and newer, enable the window effects `interactive` option to make the glass respond visually to user interaction.

### macOS transparency and fullscreen

*(2026-09-tauri-apps-tauri-release-notes)*

Tauri 2.12.1 supports transparent and fullscreen windows in standard macOS builds. If you enabled `macos-private-api` and `app.macOSPrivateAPI` for those window options, you can drop both settings.

### Window badges and mobile badge behavior

*(2.2.0)*

On `Window` and `WebviewWindow`, use `set_badge_count` on Linux, macOS, and iOS, `set_badge_label` on macOS, and `set_overlay_icon` on Windows.

*(2026-11-tauri-apps-tauri-release-notes)*

JavaScript's `Window#setBadgeCount` now sets the app icon badge on iOS through the core window plugin. The JavaScript and Rust badge-count setters are no-ops on Android.

### Windows icons embedded in the executable

*(2026-09-tauri-apps-tauri-release-notes)*

Use `Image::from_app_icon_resource` for the packaged app icon, or `Image::from_icon_resource` with an `IconResource` ID or name for a specific icon. `tauri::generate_context!` now loads `default_window_icon` from the app icon resource, whose ID is `tauri_utils::platform::WINDOWS_APP_ICON_RESOURCE_ID`.

### Child webview layout on Linux

*(2026-11-tauri-apps-tauri-release-notes)*

With `unstable` enabled, `Window::add_child` places each webview at its requested bounds, clips it at the window edge, and keeps its position when `Webview::reparent` moves it. Webviews that resize with their window now use the area allocated by GTK, excluding space taken by the menu bar and Wayland client-side decorations.

## Event loops, exit, and restart

### Public exit-request type

*(2.3.0)*

Import `tauri::ExitRequestApi` when a function signature needs to name the API carried by `RunEvent::ExitRequested`.

### Returning event loops and restart delivery

*(2.4.0)*

Use `App::run_return` to receive the requested exit code and run host cleanup after the event loop finishes. On iOS it falls back to `App::run` behavior, and `App::run_iteration` is deprecated because calling it in a loop can busy-wait.

*(2.4.0)*

Use `AppHandle::request_restart()` when restart cleanup depends on reliable exit-event delivery. When `AppHandle::restart()` waits for the event loop, it now waits through delivery of `RunEvent::Exit` before restarting.

*(2.5.0)*

`App::run_return` now honors both `AppHandle::restart()` and `AppHandle::request_restart()`.

### macOS app relaunch behavior

*(2026-10-tauri-apps-tauri-release-notes)*

Starting in 2.12.2, `tauri::process::restart` and `AppHandle::restart` relaunch the macOS app bundle through LaunchServices (`open -n`). The new instance receives the original arguments and starts independently of the exiting process's standard streams and process group.

*(2026-11-tauri-apps-tauri-release-notes)*

Starting in 2.12.6, `tauri::process::restart` and `AppHandle::restart` relaunch the macOS app in the background, preserving focus in the user's active app.

### macOS activation at launch

*(2026-09-tauri-apps-tauri-release-notes)*

Use `tauri::Builder::activate_ignoring_other_apps` to control whether the app activates at launch while another app is active.

### Core app exit from JavaScript

*(2026-09-tauri-apps-tauri-release-notes)*

Grant `core:app:allow-exit` in the calling webview's capability and import `exit` from `@tauri-apps/api/app` to quit through the core `plugin:app|exit` command. On Android, `AppHandle::exit` and the process plugin's exit command now finish the activity so the system can run its close transition.

### Display handles from worker threads

*(2026-11-tauri-apps-tauri-release-notes)*

Off the main thread, `WryHandle::display_handle` now waits for the event loop to handle the request. If the main thread synchronously waits for a worker making this call, both threads can block.
