# Migration

## Configuration and plugin migration

### Configuration paths

*(2.0.0-migration)*

Move `tauri.pattern` to `app.security.pattern` and `build.withGlobalTauri` to `app.withGlobalTauri`. The old `build.devPath` becomes `build.devUrl`, which accepts only a URL, while `build.distDir` becomes `build.frontendDist` and its Rust type changes from `AppUrl` to `FrontendDist`.

### Bundle configuration

*(2.0.0-migration)*

Move the old `tauri.bundle.dmg`, `.deb`, and `.appimage` objects to `bundle.macOS.dmg`, `bundle.linux.deb`, and `bundle.linux.appimage`, respectively. Replace per-bundle license fields with `bundle.license` and `bundle.licenseFile`.

### Updater configuration and removed options

*(2.0.0-migration)*

Move updater settings out of `tauri.bundle.updater` into `plugins.updater`. The core `UpdaterEvent` type was removed, so code listening for it needs to migrate along with the configuration.

*(stable-v1-to-v2-migration)*

Remove the v1 updater's `active` and `dialog` options. For a frontend-controlled update, use `check()` from `@tauri-apps/plugin-updater` and call `downloadAndInstall()` on the returned update when ready to apply it.

### CLI argument configuration and matches

*(stable-v1-to-v2-migration)*

Move `tauri.cli` to `plugins.cli` and initialize the Rust plugin with `.plugin(tauri_plugin_cli::init())`. Replace `App::get_cli_matches` with `app.cli().matches()?` after importing `tauri_plugin_cli::CliExt`.

## Capabilities and filesystem scopes

### Replacing the allowlist and enforcing scopes

*(2.0.0-migration)*

Replace the v1 allowlist with capabilities that assign command permissions and scopes to windows and webviews. Tauri checks permission before dispatch and attaches the configured scope, and the receiving command must interpret and enforce that scope itself.

*(stable-v1-to-v2-migration)*

Running `cargo tauri migrate` with the v2 CLI converts the existing v1 allowlist into a capability file under `src-tauri/capabilities`.

### Scope types and filesystem plugin access

*(2.0.0-migration)*

Replace `tauri::scope::{FsScope, GlobPattern, FsScopeEvent}` with `tauri::scope::fs::{Scope, Pattern, Event}`. Core IPC, HTTP, and shell scope types were removed, and filesystem scope checks now resolve symlinks.

*(stable-v1-to-v2-migration)*

Import `tauri_plugin_fs::FsExt` to access the filesystem plugin's scope when migrating Rust code that used `Manager::fs_scope`.

## Cargo features and build environments

### Cargo feature migration

*(2.0.0-migration)*

Rename `default-tls` to `native-tls` or select `rustls-tls`, replace `window-data-url` with `webview-data-url`, and drop the removed `reqwest-*` features. Drop `linux-protocol-headers` because Linux protocol headers are now enabled by default, and opt into `linux-libxdo` if native Linux menu items need Cut, Copy, Paste, or Select All.

*(stable-v1-to-v2-migration)*

Replace the v1 `reqwest-native-tls-vendored` Cargo feature with `native-tls-vendored` to keep using vendored native TLS.

*(stable-v1-to-v2-migration)*

Enable the `linux-protocol-body` Cargo feature to let IPC use request bodies on Linux custom protocols. This requires WebKitGTK 2.40 or later.

### Production checks and automation

*(2.0.0-migration)*

Use `#[cfg(not(dev))]` for production-only Rust code that used to check the application’s `custom-protocol` feature, or use `tauri::is_dev()` for a runtime check. Rename `TAURI_AUTOMATION` to `TAURI_WEBVIEW_AUTOMATION` in automation environments.

### Renamed CLI and bundler environment variables

*(stable-v1-to-v2-migration)*

Update build scripts and CI variables that use these v1 names.

- `TAURI_SKIP_DEVSERVER_CHECK` → `TAURI_CLI_NO_DEV_SERVER_WAIT`
- `TAURI_DEV_SERVER_PORT` → `TAURI_CLI_PORT`
- `TAURI_PATH_DEPTH` → `TAURI_CLI_CONFIG_DEPTH`
- `TAURI_DEV_WATCHER_IGNORE_FILE` → `TAURI_CLI_WATCHER_IGNORE_FILENAME`
- `TAURI_FIPS_COMPLIANT` → `TAURI_BUNDLER_WIX_FIPS_COMPLIANT`
- `TAURI_TRAY` → `TAURI_LINUX_AYATANA_APPINDICATOR`
- `TAURI_APPLE_DEVELOPMENT_TEAM` → `APPLE_DEVELOPMENT_TEAM`
- `TAURI_PLATFORM_VERSION` → `TAURI_ENV_PLATFORM_VERSION`
- `TAURI_PLATFORM_TYPE` → `TAURI_ENV_PLATFORM_TYPE`

## Rust APIs and window callbacks

### IPC command arguments

*(2.0.0-migration)*

Import types previously in `tauri::command` from `tauri::ipc` and keep using the `#[tauri::command]` macro. Command payloads are no longer flattened into the IPC envelope, so arguments named `cmd`, `callback`, `error`, `options`, and `payload` now work.

### Window and webview separation

*(2.0.0-migration)*

For the v1 window abstraction that includes a webview, migrate to `WebviewWindow` and `WebviewWindowBuilder`, with the `unstable` feature required for multiple webviews in one native window. Rename `WebviewWindowBuilder::owner_window` and `parent_window` to `owner_raw` and `parent_raw`, respectively, and handle the `Result` returned by `WebviewWindow::url()`.

### Drag-and-drop events

*(2.0.0-migration)*

Replace `WindowEvent::FileDrop` with `WindowEvent::DragDrop`, and use `disable_drag_drop_handler` in place of `disable_file_drop_handler`. The frontend events are `tauri://drag-enter`, `tauri://drag-over`, `tauri://drag-drop`, and `tauri://drag-leave`, with positions available for hover and drop.

### Setup, page loading, and window callbacks

*(2.0.0-migration)*

Configured windows and the setup hook run when the event loop is ready. `Builder::on_page_load` takes references to the webview and payload and fires at both load start and finish, while `Builder::on_window_event` passes the window and event directly in place of `GlobalWindowEvent`.

### Event loop and exit cleanup

*(2.0.0-migration)*

`App::run_iteration` now takes a callback and returns nothing. `AppHandle::exit` and `restart` use `RunEvent::ExitRequested` and `RunEvent::Exit`, and a manual call to `cleanup_before_exit` must be followed by immediate exit.

### Custom asset providers

*(2.0.0-migration)*

Use `Context<R>` and `Assets<R>` for runtime `R`, with `Context::assets()` returning a trait reference. Replace `assets_mut` with `Context::set_assets` to swap providers, and use the `Assets::setup` hook for provider initialization.

### Rust handles and process arguments

*(2.0.0-migration)*

`App::handle()` and `Manager::app_handle()` now borrow the handle, so clone it when an owned handle is needed. Replace `Env.args` with `Env.args_os`, whose `OsString` entries now start with the executable path.

### Platform integration

*(2.0.0-migration)*

Linux uses the configured `identifier` as the GTK application ID by default, with `enableGtkAppId: false` to opt out. On macOS and iOS, handle incoming deep links with `RunEvent::Opened`, and on macOS, use `RunEvent::Reopen` for Dock clicks.

## Events, menus, and sidecars

### Broadcast and targeted events

*(stable-v1-to-v2-migration)*

`emit` now broadcasts to all listeners. To send to a specific target, use Rust's `emit_to` or JavaScript's `emitTo`. Replace Rust's `listen_global` with `listen_any` to receive events regardless of target. JavaScript's top-level `listen()` also observes all targets unless its options specify one, while `WebviewWindow.listen()` scopes the listener to that webview window.

### Rust menu setup and callbacks

*(stable-v1-to-v2-migration)*

`Builder::menu` now takes a closure so `tauri::menu::MenuBuilder` can construct the menu with a manager. Register menu callbacks through `App::on_menu_event` or `AppHandle::on_menu_event` and compare `event.id()` with the item's ID. In JavaScript, move `onMenuClicked` handlers into the menu's item definitions.

```rust
use tauri::menu::MenuBuilder;

let builder = tauri::Builder::default().menu(|app| MenuBuilder::new(app).build());
```

### Sidecar command migration

*(stable-v1-to-v2-migration)*

Move v1 sidecar command and argument rules into the shell plugin's permission scopes and remove the `process-command-api` Cargo feature. For Rust child processes, use `tauri_plugin_shell::ShellExt` and receive output and lifecycle events through the receiver returned by `spawn()`, with variants from `tauri_plugin_shell::process::CommandEvent`.
