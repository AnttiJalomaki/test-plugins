# CLI, Platforms, Bundling, and Tooling

- [CLI installation and project templates](#cli-installation-and-project-templates)
- [Serving and development configuration](#serving-and-development-configuration)
- [Build layout and file watching](#build-layout-and-file-watching)
- [Diagnostics and logs](#diagnostics-and-logs)
- [Editor and debugger tools](#editor-and-debugger-tools)
- [Desktop setup and compatibility](#desktop-setup-and-compatibility)
- [Desktop windows and dialogs](#desktop-windows-and-dialogs)
- [Mobile development and tooling](#mobile-development-and-tooling)
- [Mobile plugins and configuration](#mobile-plugins-and-configuration)
- [Web, JavaScript, and WASM builds](#web-javascript-and-wasm-builds)
- [Web deployment](#web-deployment)
- [Distribution and bundle settings](#distribution-and-bundle-settings)
- [Bundle files and build targets](#bundle-files-and-build-targets)
- [Binary stripping](#binary-stripping)
- [Signing and installers](#signing-and-installers)

## CLI installation and project templates

### Project templates in `dx new`
Version boundary: Changed in 0.5.0

`dx new` offers Web, Desktop, Mobile, TUI, and Fullstack templates. The default scaffold includes assets, CSS, and basic deployment configuration.

Source: <https://dioxuslabs.com/blog/release-050#updates-to-the-dioxus-template>

### Starter choices in `dx new`
Version boundary: Added in 0.6.0

Run `dx new my-app` and select Bare-Bones for a minimal scaffold, Jumpstart for a basic structure with components and a few pages, or Workspace for separate web, desktop, and mobile crates.

Source: dioxus-0.6.0-blog.md

### Direct CLI installation
Version boundary: Added in 0.7.0

Install the CLI binary with `curl -fsSL https://dioxus.dev/install.sh | bash` without first installing `cargo binstall`. The CLI issues a one-time notice when an update is available, and `dx self-update` installs the update.

Source: <https://dioxuslabs.com/blog/release-070#improved-version-management-experience>

### CLI installer shell and destination
Version boundary: Changed in 0.7.3

`install.sh` can run under `sh` and uses `CARGO_HOME` for installation when the variable is set.

Source: dioxus-0.7.3.md

### Refreshing dependencies after upgrading
Version boundary: Changed in 0.7.5

The release corrects minimum dependency requirements in the affected crates, including a minimum of `futures` 0.3.32. The main `dioxus` crate stayed at its previous version, so the release recommends running `cargo update` manually to refresh `Cargo.lock`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.5>

### CLI version reporting and self-update
Version boundary: Changed in 0.7.9

`dx --version` now reports an up-to-date Git SHA. A `dioxus-cli` installed with `cargo install` now includes the version information that `self-update` needs.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.9>

### Installing the CLI from source

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.0

When building the CLI from source, you must install it with `--locked`.

```sh
cargo install dioxus-cli --version 0.8.0-alpha.0 --locked
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Installing the CLI without `--locked`

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.1

Source installs of the CLI can omit `--locked`.

```sh
cargo install dioxus-cli --version 0.8.0-alpha.1
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Missing Cargo binary directory

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.1

Dioxus creates Cargo's binary directory if it is missing.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Fonts in development templates

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.1

Development templates avoid Google Fonts.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Template selection and workspace handling in `dx new`

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.3

`dx new --yes` selects the first sub-template when `--subtemplate` is omitted, and template generation removes hook scripts from the generated project. Inside an existing workspace, `dx new` leaves the root manifest's formatting intact and skips adding projects already matched by a member glob or projects with their own `[workspace]`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### Prebuilt CLI on Linux

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

Static musl builds of `dx` are available again, and GNU builds require glibc 2.35 or later. The installer script automatically selects musl on systems with older glibc.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Scaffolding with a GitHub template
Version boundary: unversioned, documented as of 2026-12-20

Pass a GitHub template as `gh:owner/repository` to `dx new --template`.

```sh
dx new --template gh:dioxuslabs/dioxus-template
```

Source: dioxus-docsite-0.7-guides-tools-utilities.md

### CLI support for other Rust projects
Version boundary: Added in 0.7

Rust projects outside Dioxus can use `dx` to bundle apps for web, desktop, and mobile. The CLI can also extract and optimize assets declared with `asset!()` in those projects.

Source: <https://dioxuslabs.com/blog/release-070>

### CLI and framework version mismatch warnings
Version boundary: Added in 0.7

When the installed CLI and the project's Dioxus version are incompatible, the CLI warns and displays instructions for updating.

Source: <https://dioxuslabs.com/blog/release-070>

## Serving and development configuration

### Interactive CLI controls
Version boundary: Added in 0.6

Press `r` to rebuild, `v` for verbose logs, or `t` for trace logs. The CLI receives WASM panics and tracing logs, and debug symbols let you jump from stack frames to source in your editor.

Source: <https://dioxuslabs.com/blog/release-060>

### CLI telemetry opt-out
Version boundary: Added in 0.7.0

The CLI collects anonymized telemetry by default. You can opt out with `dx config set disable-telemetry true`, the `TELEMETRY=false` environment setting, or the `disable-telemetry` Cargo feature when building the CLI.

Source: <https://dioxuslabs.com/blog/release-070#basic-telemetry>

### Cargo feature selection through `dx`
Version boundary: Changed in 0.7.3

`dx` forwards `--all-features` to Cargo and honors `--no-default-features` by leaving default features disabled. It adds `dioxus/*` fallback features only for crates that depend on `dioxus`.

Source: dioxus-0.7.3.md

### Launch timing for native targets
Version boundary: Changed in 0.7.4

The CLI waits for a native target to finish building before opening it. It retries TCP connections during server startup to avoid showing the loading page.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.4>

### Address shown by `dx serve`
Version boundary: Changed in 0.7.6

When you specify a serve address, `dx serve` displays that address in its output.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Platform flags for `dx serve`
Version boundary: unversioned, documented as of 2026-05-01

Use `--web`, `--desktop`, `--ios`, or `--android` directly on `dx serve` to select the target platform.

```sh
dx serve --desktop
```

Source: <https://docs.rs/dioxus/0.7.7/dioxus/>

### Forwarded host in the development proxy

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.2

The development server sets `X-Forwarded-Host` on proxied requests.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.2>

### Path prefixes for development proxies
Version boundary: unversioned, documented as of 2026-12-20

In `[[web.proxy]]`, the path in `backend` selects which requests the dev server forwards. This example forwards requests under `/api/` to port 8000, preserving the request path and query as-is.

```toml
[[web.proxy]]
backend = "http://localhost:8000/api/"
```

Source: dioxus-docsite-0.7-guides.md

### Logger levels at launch
Version boundary: unversioned, documented as of 2026-12-20

The logger installed by `dioxus::launch` defaults to DEBUG in development and INFO in release. To initialize it early or choose a level, call `dioxus::logger::init(tracing::Level::INFO)` before launch.

Source: dioxus-docsite-0.7-guides.md

### HTTPS settings for the CLI
Version boundary: unversioned, documented as of 2026-12-20

Under `web.https`, set `enabled = true` to turn on HTTPS and `mkcert = true` to generate certificates with the `mkcert` CLI. Use `key_path` and `cert_path` to specify the key and certificate files.

Source: dioxus-docsite-0.7-guides-tools-utilities.md

### Cargo defaults when switching starter platforms
Version boundary: unversioned, documented as of 2026-12-20

In a scaffolded app with platform features, selecting a platform replaces the default Cargo feature selection. For example, `dx serve --desktop` builds with `--no-default-features --features desktop`, so a starter with `default = ["web"]` can switch to desktop without editing the manifest.

Source: dioxus-docsite-0.7-tutorial.md

### Running without hot reload
Version boundary: unversioned, documented as of 2026-12-20

Use `dx run` to run the project with hot reload disabled.

Source: dioxus-docsite-0.7-tutorial.md

## Build layout and file watching

### CLI output directory
Version boundary: Changed in 0.6

The CLI replaced `outdir` with `target/dx` for its output.

Source: <https://dioxuslabs.com/blog/release-060#interactive-command-line-tools>

### File changes during builds
Version boundary: Changed in 0.7.2

The CLI queues file changes that arrive while a build is in progress.

Source: dioxus-0.7.2.md

### Development file watching

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.0

The development watcher now reacts to changes in `Cargo.toml` and updates what it watches dynamically. Rebuilds are triggered by changes to paths from both `watch_path` under `[web.watcher]` and Cargo's dependency information.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Environment variables passed from `dx` to apps

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

Generic `dx`-to-app environment variables now live in `dx-env`, and `dioxus-cli-config` re-exports them. These variables use the `DX_*` prefix, as in `DX_DEVSERVER_IP` and `DX_ASSET_ROOT`, while `dx` sets both names and apps fall back to the old `DIOXUS_*` names.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Cargo build and target directories

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

`dx` supports Cargo's newer build directory layout and honors `build.build-dir` when resolving the build directory and invalidating fingerprints. Projects and worktrees that share a Cargo target directory keep their intermediate files separate.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### Default workspace package and static assets
Version boundary: unversioned, documented as of 2026-12-20

Under `[application]`, `sub_package` selects the workspace package to build by default. The CLI copies the contents of `asset_dir` into the output directory after a build or serve.

```toml
[application]
sub_package = "my-crate"
asset_dir = "public"
```

Source: dioxus-docsite-0.7-guides-tools-utilities.md

## Diagnostics and logs

### JSON CLI logs
Version boundary: Added in 0.6

Pass `--json-output` to a `dx` command, such as `dx bundle --json-output`, to consume its logs as JSON in CI.

Source: <https://dioxuslabs.com/blog/release-060#json-output-for-ci--cli>

### Web build feedback during development
Version boundary: Added in 0.6.0

In development mode, web apps display a loading screen with build progress and show a toast with the build status after a rebuild.

Source: dioxus-0.6.0-blog.md

### Raw JSON build diagnostics
Version boundary: Added in 0.7.1

Run `dx build --raw-json-diagnostics` to emit raw JSON build diagnostics.

Source: dioxus-0.7.1.md

### Web app logs in `dx serve`

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.3

`dx serve` displays web app logs as plain text at their original log levels. DEBUG messages are hidden unless verbose mode is on.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### CLI JSON output types
Version boundary: unversioned, documented as of 2026-12-20

The wire types emitted in CLI JSON mode are unstable and live in the workspace's `packages/dx-wire-format` crate.

Source: dioxus-docsite-0.7-beyond.md

### Diagnosing missing build tools
Version boundary: unversioned, documented as of 2026-12-20

Run `dx doctor` to see which toolchains and platform-specific build tools DX can detect and which are missing.

Source: dioxus-docsite-0.7-getting-started.md

### Inspecting CLI build arguments
Version boundary: unversioned, documented as of 2026-12-20

Run `dx print` to get structured project information for external tools, including the Cargo and linker arguments that the CLI sets.

Source: dioxus-docsite-0.7-guides-tools-utilities.md

## Editor and debugger tools

### Formatter configuration
Version boundary: Changed in 0.6

`dx fmt` now respects `rustfmt.toml` settings and supports `#[rustfmt::skip]`.

Source: <https://dioxuslabs.com/blog/release-060#smaller-changes>

### Rust Analyzer completions in incomplete RSX
Version boundary: Changed in 0.6.0

Rust Analyzer can offer completions in incomplete `rsx!` blocks, including Rust expressions used as attribute values. Completing an element name can also insert its braces.

Source: dioxus-0.6.0-blog.md

### Debugger attachment from `dx serve`
Version boundary: Added in 0.7.0

Press `d` during `dx serve` to attach the debugger on web, desktop, or mobile from a VS Code-based setup. Web debugging launches Chrome with a debugger attached and uses the DWARF symbols extension to show demangled Rust symbols.

Source: <https://dioxuslabs.com/blog/release-070#integrated-debugger>

### VS Code Insiders detection
Version boundary: Added in 0.7.1

`dx doctor` recognizes VS Code Insiders when checking the development environment.

Source: dioxus-0.7.1.md

### Shell completions
Version boundary: Added in 0.7.6

Run `dx completions` to generate shell completions for the Dioxus CLI.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Cursor debug sessions
Version boundary: Added in 0.7.6

Cursor is available as an editor option for Dioxus CLI debug sessions.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Comments in the RSX formatter
Version boundary: Changed in 0.7.6

The formatter preserves indentation in commented-out RSX blocks and handles comments in more expression types.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Programmatic RSX formatting
Version boundary: unversioned, documented as of 2026-12-20

`dioxus-autofmt` provides `try_fmt_file(contents, &parsed_file, options)` for tools that already have a parsed `syn::File`. The formatted blocks carry start and end byte offsets into the original source, so a tool can apply the replacements to the corresponding ranges.

Source: 03-RSX.md

### HTML input and RSX output with dx translate
Version boundary: unversioned, documented as of 2026-12-20

Pass an HTML file with `--file` or literal HTML with `--raw`. The command writes RSX to stdout by default. Use `--output` to write a file and `--component` to wrap the result in a component.

```sh
dx translate --file index.html --component --output index.rs
```

Source: dioxus-docsite-0.7-guides.md

## Desktop setup and compatibility

### Linux WebView dependencies
Version boundary: unversioned, documented as of 2026-12-20

Linux WebView apps require WebKitGTK and xdotool, which should be included as dependencies of distributed `.deb` and `.rpm` packages. The Ubuntu setup uses `libwebkit2gtk-4.1-dev` and `libxdo-dev`, Arch uses `webkit2gtk-4.1` and `xdotool`, and Fedora needs `libxdo-devel` in addition to the Linux prerequisites for Tauri.

Source: dioxus-docsite-0.7-getting-started.md

### Desktop setup on WSL
Version boundary: unversioned, documented as of 2026-12-20

For the documented WSL 2 setup, install the Linux dependencies and set `export DISPLAY=:0` in your shell startup file. File dialogs need a fallback such as `zenity`, and some desktop functionality may still be unavailable.

Source: dioxus-docsite-0.7-getting-started.md

### Wry version in Dioxus Desktop
Version boundary: Changed in 0.8.0-alpha.0

Dioxus Desktop updates its Wry dependency from `0.53.5` to `0.54.4`.

Source: <https://github.com/DioxusLabs/dioxus/releases>

### Linux desktop editing menu items

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.2

On Linux, Dioxus Desktop links `libxdo` only when `linux-libxdo` is enabled. If your app uses the predefined Copy, Cut, Paste, or Select All menu items, enable the feature through a direct dependency on `dioxus-desktop`. The feature is available only through that crate.

```toml
[dependencies]
dioxus-desktop = { version = "=0.8.0-alpha.2", features = ["linux-libxdo"] }
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.2>

### Linux desktop libxdo dependency

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Removed in 0.8.0-alpha.3

Remove `linux-libxdo` from the `dioxus-desktop` feature list. Linux builds can also drop the `libxdo-dev` system package.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### Desktop window features and events

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.3

Wry always enables transparency and fullscreen, leaving the `dioxus-desktop` Cargo features `transparent` and `fullscreen` as no-ops. In the re-exported tao, handle `Suspended` and `Resumed` on `WindowEvent` after their move from `Event`. Tao and wry use `windows` 0.62, which drops Windows 7 support.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### Desktop image formats
Version boundary: Changed in 0.8.0-alpha.4

Dioxus Desktop disables the default format features of its `image` dependency and enables PNG and ICO explicitly.

Source: <https://github.com/DioxusLabs/dioxus/releases>

## Desktop windows and dialogs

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

### Showing the main window from the tray
Version boundary: Added in 0.7.4

Desktop apps can configure whether clicking the tray icon shows the main app window.

Source: dioxus-0.7.4.md

### Non-bubbling desktop events

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.0

Dioxus Desktop now preserves forwarding for non-bubbling events.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

## Mobile development and tooling

### Serving iOS and Android apps
Version boundary: Added in 0.6

Run `dx serve --platform ios` or `dx serve --platform android` with the iOS Simulator or Android NDK installed, respectively. Mobile apps can now use a normal `fn main() { dioxus::launch(App); }` entry point in place of the 0.5 `cdylib` with its custom `start_app` binding.

Source: <https://dioxuslabs.com/blog/release-060#android-and-ios-support-for-dx-serve>

### Hot reload on Android devices
Version boundary: Added in 0.7.0

`dx serve --platform android` can serve to a physical Android device with markup and asset hot reload and Rust hot-patching. The CLI uses `adb reverse` for the device's connection to the development server.

Source: <https://dioxuslabs.com/blog/release-070#adb-reverse-proxy-for-device-hot-reload>

### Android application identity
Version boundary: Changed in 0.7.0

The generated Android `applicationId` now follows `bundle.identifier` in the Dioxus config.

Source: dioxus-0.7.0.md

### Android minimum SDK
Version boundary: Changed in 0.7.0

The Android minimum SDK defaults to 28 and can be set with `min_sdk_version` in the Dioxus config.

Source: dioxus-0.7.0.md

### Dioxus Native on the iOS Simulator
Version boundary: Changed in 0.7.1

Dioxus Native apps can run on the iOS Simulator.

Source: dioxus-0.7.1.md

### iOS Simulator on Intel Macs
Version boundary: Changed in 0.7.4

Dioxus apps can use the iOS Simulator on Intel Macs.

Source: dioxus-0.7.4.md

### Current Android activity

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.3

`manganis::android::with_activity` tracks the current activity and returns `None` if no activity has been set. Changes to settings such as dark mode, font scale, and density preserve the activity and webview.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.3>

### Android library page alignment

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.4

`dx` links Android libraries with 16 KB page alignment.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.4>

### iOS simulator toolchain on Arm Macs
Version boundary: unversioned, documented as of 2026-12-20

Install Xcode, an iOS SDK and simulator, and the Arm64 Rust targets for the device and simulator.

```sh
rustup target add aarch64-apple-ios aarch64-apple-ios-sim
```

Source: dioxus-docsite-0.7-getting-started.md

### Android emulator toolchain
Version boundary: unversioned, documented as of 2026-12-20

For Android emulator development, set `JAVA_HOME`, `ANDROID_HOME`, and `NDK_HOME`, and make the `emulator` tool available on `PATH`. Install the Android SDK, NDK, and an emulator, then add the Rust targets listed by the guide.

```sh
rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
```

Source: dioxus-docsite-0.7-getting-started.md

### Mobile rendering options
Version boundary: unversioned, documented as of 2026-12-20

Mobile apps can use the platform WebView or the experimental WGPU renderer. Native Android animations and widgets are currently unsupported, and the WebView supports CSS animations and styling.

Source: dioxus-docsite-0.7-guides-platforms.md

### Additional Android SDK tools
Version boundary: unversioned, documented as of 2026-12-20

The Android setup also calls for SDK Command-line Tools and CMake. Install both from the SDK Tools tab in Android Studio’s SDK Manager.

Source: dioxus-docsite-0.7-guides-platforms.md

### Viewing mobile app logs
Version boundary: unversioned, documented as of 2026-12-20

Dioxus sends Android logs to logcat and iOS logs to oslog. To view logs from a physical Android device, enable developer options and USB debugging on the device and run `adb -d logcat`.

Source: dioxus-docsite-0.7-guides-tools-utilities.md

### Automatic mobile simulator launch
Version boundary: Changed in 0.7

When you launch a mobile app for simulation, `dx` opens the iOS Simulator or Android emulator automatically.

Source: <https://dioxuslabs.com/blog/release-070>

### iPad simulator support
Version boundary: Changed in 0.7

Run `dx serve --platform ios` with an iPad simulator open. The app scales and adapts to the iPadOS environment.

Source: <https://dioxuslabs.com/blog/release-070>

### Android JNI alias in the prelude
Version boundary: Changed in 0.8.0-alpha.4

Importing the prelude on Android no longer brings the Manganis JNI alias into scope as `Result`.

Source: <https://github.com/DioxusLabs/dioxus/releases>

## Mobile plugins and configuration

### Mobile manifest and plist settings
Version boundary: Added in 0.7.0

Set fields of the generated `AndroidManifest.xml` and `Info.plist` in the Dioxus TOML config, including settings for permissions, entitlements, and URL schemes.

Source: <https://dioxuslabs.com/blog/release-070#customize-androidmanifestxml-and-infoplist>

### Full mobile build configuration
Version boundary: Changed in 0.7.4

`Dioxus.toml` can now customize all aspects of iOS and Android builds, including full `Info.plist` and `AndroidManifest.xml` customization and permission settings. The CLI schema in `packages/cli/schema.json` lists the available fields.

Source: dioxus-0.7.4.md

### Native mobile FFI
Version boundary: Added in 0.7.4

Use `manganis::ffi` for native plugins written in Kotlin, Java, or Swift. Dioxus bundles the relevant source files and generates the Rust interfaces.

Source: dioxus-0.7.4.md

### iOS widget bundling
Version boundary: Added in 0.7.4

Dioxus can bundle iOS widgets, enabling features such as Live Activities.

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

### Unified permissions in Dioxus.toml
Version boundary: unversioned, documented as of 2026-12-20

Replace the removed `permission!()` macro with entries in the app's `[permissions]` table, and document native plugin requirements so app developers can declare them there. The CLI maps these entries to each platform's permission identifiers and usage descriptions, with notifications handled only at runtime on iOS and macOS.

```toml
[permissions]
location = { precision = "fine", description = "Track your runs" }
notifications = { description = "Send alerts when you arrive" }
```

Source: 12-MANIFEST-SYSTEM.md

### Unified deep links and platform additions
Version boundary: unversioned, documented as of 2026-12-20

Set custom schemes and Universal Link or Android App Link hosts under `[deep_links]`, where an empty `paths` list matches all paths. Platform settings extend those entries, and verified Android App Links require `assetlinks.json`.

```toml
[deep_links]
schemes = ["myapp"]
hosts = ["example.com"]
paths = ["/app/*"]

[ios]
url_schemes = ["myapp-ios"]

[[android.intent_filters]]
actions = ["android.intent.action.VIEW"]
categories = ["android.intent.category.DEFAULT", "android.intent.category.BROWSABLE"]
auto_verify = true

[[android.intent_filters.data]]
scheme = "https"
host = "example.com"
path_prefix = "/app"
```

Source: 12-MANIFEST-SYSTEM.md

### Background execution settings
Version boundary: unversioned, documented as of 2026-12-20

The `[background]` table takes boolean flags for `location`, `audio`, `fetch`, `remote-notifications`, `voip`, `bluetooth`, and `processing`. Declare additional iOS background modes and Android foreground service types under their platform tables.

```toml
[background]
location = true
remote-notifications = true

[ios]
background_modes = ["external-accessory"]

[android]
foreground_service_types = ["location", "mediaPlayback"]
```

Source: 12-MANIFEST-SYSTEM.md

### Apple plist, entitlement, and document type tables
Version boundary: unversioned, documented as of 2026-12-20

Use `[ios.plist]` and `[macos.plist]` for plist keys, the corresponding `[ios.entitlements]` and `[macos.entitlements]` tables for entitlements, and `ios.raw.info_plist` or `macos.raw.info_plist` for raw XML. Openable formats use `[[ios.document_types]]` or `[[macos.document_types]]`, with `name` and `extensions`.

```toml
[ios]
deployment_target = "15.0"

[[ios.document_types]]
name = "My Document"
extensions = ["mydoc"]
role = "Editor"

[macos]
minimum_system_version = "11.0"
category = "public.app-category.productivity"
frameworks = ["CoreLocation.framework"]

[macos.plist]
LSUIElement = true

[macos.entitlements]
"com.apple.security.app-sandbox" = true
```

Source: 12-MANIFEST-SYSTEM.md

### Android manifest additions
Version boundary: unversioned, documented as of 2026-12-20

The `[android]` table accepts `target_sdk` and `features`. Use `android.queries.packages` for Android 11+ package visibility, `[android.permissions]` for extra permissions beyond the unified table, and `android.raw.manifest` for raw XML.

```toml
[android.queries]
packages = ["com.other.app"]

[android.permissions]
"android.permission.FOREGROUND_SERVICE" = { description = "Run background service" }
```

Source: 12-MANIFEST-SYSTEM.md

## Web, JavaScript, and WASM builds

### Name retention in WASM builds
Version boundary: Added in 0.7.4

The build pipeline can pass `keep_names` through to the WASM build.

Source: dioxus-0.7.4.md

### WebAssembly optimization on Windows ARM64
Version boundary: Added in 0.7.5

The Dioxus CLI supports running `wasm_opt` on AArch64 Windows hosts.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.5>

### FreeBSD detection for esbuild
Version boundary: Added in 0.7.6

The CLI detects FreeBSD as an `esbuild` target.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### JavaScript module detection in the CLI
Version boundary: Changed in 0.7.7

The CLI detects whether a JavaScript snippet is an ES module (ESM), CommonJS (CJS), UMD, or plain JavaScript and selects the corresponding `esbuild` flags. Only ESM snippets are bundled.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.7>

### npm registry for esbuild downloads

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.0

The CLI respects `NPM_CONFIG_REGISTRY` when downloading `esbuild`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Custom web index template
Version boundary: unversioned, documented as of 2026-12-20

A custom web `index.html` must include `<div id="main"></div>` as the app mount point. Hot reload still works with a custom template.

Source: dioxus-docsite-0.7-guides-platforms.md

### Styles and scripts for development builds
Version boundary: unversioned, documented as of 2026-12-20

Put development-only `style` and `script` entries under `[web.resource.dev]`. The dev server loads these entries with `dx serve` and skips them with `dx serve --release`.

```toml
[web.resource.dev]
script = ["./public/debug.js"]
```

Source: dioxus-docsite-0.7-guides.md

### WebAssembly optimization settings
Version boundary: unversioned, documented as of 2026-12-20

For release builds, `[web.wasm_opt]` defaults to level `"4"` for aggressive speed optimization. Use `"z"` for aggressive size optimization or `"s"` for size optimization, and set `debug = true` to retain debug symbols in the WASM file.

```toml
[web.wasm_opt]
level = "z"
debug = true
```

Source: dioxus-docsite-0.7-guides.md

### Regenerating the web index on rebuild
Version boundary: unversioned, documented as of 2026-12-20

Set `reload_html = true` under `[web.watcher]` to regenerate `index.html` every time the application rebuilds.

Source: dioxus-docsite-0.7-guides-tools-utilities.md

### JavaScript bundler
Version boundary: Changed in 0.7.4

`dx` switched its JavaScript bundler from SWC to `esbuild`.

Source: <https://github.com/DioxusLabs/dioxus/releases>

## Web deployment

### Slashes in web base paths
Version boundary: Changed in 0.7.2

Dioxus trims surrounding slashes when resolving a web base path.

Source: dioxus-0.7.2.md

### GitHub Pages under a repository path
Version boundary: unversioned, documented as of 2026-12-20

For a GitHub Pages project site, set `[web.app].base_path` to the repository name and configure Pages to publish `docs/`. Bundle into `docs/`, move the contents of `docs/public/` up one level, and copy `index.html` to `404.html` so the client router can handle direct visits to nested routes.

```toml
[web.app]
base_path = "your_repo"
```

```sh
dx bundle --out-dir docs
mv docs/public/* docs/
cp docs/index.html docs/404.html
```

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### Brotli precompression of web assets
Version boundary: unversioned, documented as of 2026-12-20

The CLI precompresses web assets with Brotli by default in release mode. Set `pre_compress = false` under `[web]` in `Dioxus.toml` to disable it.

Source: dioxus-docsite-0.7-guides.md

### Release web bundle path for container builds
Version boundary: unversioned, documented as of 2026-12-20

For the tutorial's `hot_dog` app, the release web bundle is at `target/dx/hot_dog/release/web/`. Use that directory as the source for the Docker copy from the build stage.

Source: dioxus-docsite-0.7-tutorial.md

## Distribution and bundle settings

### Bundling for web and mobile
Version boundary: Added in 0.6

`dx bundle` now supports web, iOS, and Android targets. The release lists a `/public` folder for web, `.ipa` and `.app` for iOS, and `.apk` for Android.

Source: <https://dioxuslabs.com/blog/release-060#web-ios-and-android-bundle-support>

### Crate-relative icon paths
Version boundary: Changed in 0.7.2

The CLI always resolves icon paths relative to the crate, regardless of the directory where you run `dx`.

Source: dioxus-0.7.2.md

### Windows app icons
Version boundary: Added in 0.7.6

Both `dx serve` and `dx bundle` bundle the app icon on Windows.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Bundling on AArch64 Alpine Linux

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.0

Bundling now works on AArch64 Alpine Linux.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Bundle application name

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.2

The CLI reads the bundle's application name from `application.name` in `Dioxus.toml`.

```toml
[application]
name = "My App"
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.2>

### No-downloads setting during bundling

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Version boundary: Changed in 0.8.0-alpha.2

Bundling now honors the runtime no-downloads setting.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.2>

### Desktop package formats
Version boundary: unversioned, documented as of 2026-12-20

`dx bundle` builds desktop packages for the host platform and architecture. Repeat `--package-types` to request multiple formats, as in `dx bundle --desktop --package-types macos --package-types dmg` on macOS. Linux supports AppImage, RPM, and DEB, and Windows supports MSI and EXE.

Source: dioxus-docsite-0.7-getting-started.md

### Bundle publisher and icons
Version boundary: unversioned, documented as of 2026-12-20

Set the publisher and the list of icon paths under `[bundle]` in `Dioxus.toml`.

```toml
[bundle]
publisher = "Example"
icon = ["assets/icon.png"]
```

Source: dioxus-docsite-0.7-getting-started.md

### Reading bundle paths from JSON output
Version boundary: unversioned, documented as of 2026-12-20

The last line of CLI JSON output is the command result. For `dx bundle`, decode its string-valued `json` field and read the `BundleOutput.bundles` array to obtain the artifact paths.

```sh
dx bundle --desktop --json-output --verbose |
  tail -n 1 |
  jq -r '.json | fromjson | .BundleOutput.bundles[]'
```

Source: dioxus-docsite-0.7-getting-started.md

### Bundle icon formats
Version boundary: unversioned, documented as of 2026-12-20

Bundle icons must be square. Include an `.icns` icon for macOS, an `.ico` icon for Windows, and a 32-bit RGBA `.png` icon for Linux.

Source: dioxus-docsite-0.7-guides-tools-utilities.md

## Bundle files and build targets

### Frameworks in app bundles
Version boundary: Changed in 0.7.0

The CLI picks up linker `-framework` flags and bundles the linked frameworks automatically.

Source: <https://dioxuslabs.com/blog/release-070#improved-build-and-bundling>

### Linux musl builds
Version boundary: Changed in 0.7.2

Dioxus can build for Linux musl targets using vendored `libgit2`.

Source: dioxus-0.7.2.md

### Filenames when bundling with WASM splitting
Version boundary: Changed in 0.7.6

Bundling with `wasm_split` uses content-hash-based filenames.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Custom linker on Windows

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Version boundary: Removed in 0.8.0-alpha.0

Dioxus removed `rust-lld` as a custom linker on Windows.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.0>

### Resource directories in bundles

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Version boundary: Added in 0.8.0-alpha.1

The bundler can copy directories as resources.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

### Extra resources and binaries
Version boundary: unversioned, documented as of 2026-12-20

List extra files or globs in `[bundle].resources` and extra binaries, such as helper tools, in `[bundle].external_bin`.

```toml
[bundle]
resources = ["main.css", "header.svg", "**/*.png"]
external_bin = ["tools/helper"]
```

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### Target suffixes for sidecar binaries
Version boundary: unversioned, documented as of 2026-12-20

For `external_bin = ["tools/helper"]` under `[bundle]`, the bundler looks for a file with the target triple appended, such as `tools/helper-aarch64-apple-darwin`. The app can access the bundled binary by its unsuffixed name, `helper`.

Source: dioxus-docsite-0.7-guides-tools-utilities.md

### BSD support in the CLI and asset resolver
Version boundary: Changed in 0.8.0-alpha.4

This release fixes BSD compatibility in `dx` and `dioxus-asset-resolver`, including on FreeBSD.

Source: <https://github.com/DioxusLabs/dioxus/releases>

## Binary stripping

### Cargo profile stripping
Version boundary: Changed in 0.7.2

The CLI overrides Cargo's `strip` setting even when the selected profile explicitly enables it. The CLI handles stripping with LLVM.

Source: dioxus-0.7.2.md

### Implicit Cargo strip defaults
Version boundary: Changed in 0.8.0-alpha.2

When `dx` strips binaries itself and the Cargo profile leaves `strip` unset, it follows Cargo's implicit stripping default.

Source: <https://github.com/DioxusLabs/dioxus/releases>

## Signing and installers

### macOS app signing
Version boundary: Changed in 0.7.2

Dioxus now code-signs macOS apps.

Source: dioxus-0.7.2.md

### Server backend signing on macOS
Version boundary: Changed in 0.7.3

On macOS, the CLI can code-sign any server backend.

Source: dioxus-0.7.3.md

### FIPS flag for Windows installer builds
Version boundary: Changed in 0.7.5

When building Windows installers with WiX, Dioxus passes the FIPS compliance flag to `candle.exe`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.5>

### macOS signing and notarization
Version boundary: Changed in 0.7.8

This release fixes macOS code signing and notarization for app distribution.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.8>

### Debian package files and launcher template
Version boundary: unversioned, documented as of 2026-12-20

`[bundle.deb.files]` maps destinations in the Debian package to source paths relative to the current working directory. The optional `desktop_template` is a Handlebars file with `categories`, optional `comment`, `exec`, `icon`, and `name` available.

```toml
[bundle.deb]
desktop_template = "packaging/app.desktop.hbs"

[bundle.deb.files]
"/usr/share/example/example.conf" = "packaging/example.conf"
```

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### Debian package relationships and scripts
Version boundary: unversioned, documented as of 2026-12-20

Use `[bundle.deb]` for the `depends`, `provides`, `conflicts`, and `replaces` lists and for the `pre_install_script`, `post_install_script`, `pre_remove_script`, and `post_remove_script` paths. The `priority` field defaults to `optional`.

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### macOS bundle files and signing
Version boundary: unversioned, documented as of 2026-12-20

`[bundle.macos.files]` maps destinations within the app's `Contents` directory to source paths relative to the current working directory. Under `[bundle.macos]`, set `info_plist_path` to supply a plist, and use `hardened_runtime = false` if you need a less strict ad-hoc signature.

```toml
[bundle.macos]
info_plist_path = "packaging/Info.plist"
hardened_runtime = true

[bundle.macos.files]
"Resources/example.conf" = "packaging/example.conf"
```

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### WiX upgrade identity and MSI version
Version boundary: unversioned, documented as of 2026-12-20

Under `[bundle.windows.wix]`, an `upgrade_code` GUID must stay the same across updates so Windows recognizes them as the same app. The bundler derives the MSI version from the package version unless you set `version`, for example `version = "1.2.3.4"`, with an optional fourth field, a maximum of 255 for each of the first two fields, and a maximum of 65,535 for each remaining field.

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### Windows WebView installation modes
Version boundary: unversioned, documented as of 2026-12-20

Set `webview_install_mode` under `[bundle.windows]` to `Skip`, `DownloadBootstrapper`, `EmbedBootstrapper`, `OfflineInstaller`, or `FixedRuntime`. The two bootstrapper modes and the offline installer take a `silent` boolean, as in `webview_install_mode = { EmbedBootstrapper = { silent = true } }`, and `FixedRuntime` takes a `path`.

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### NSIS install scope and WebView2 updates
Version boundary: unversioned, documented as of 2026-12-20

Select NSIS with `dx bundle --package-types nsis`, and set `install_mode` under `[bundle.windows.nsis]` to `CurrentUser`, `PerMachine`, or `Both`. If you set `minimum_webview2_version` there and the installed WebView2 is older, the installer tries to trigger a WebView2 update.

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### Custom Windows signing command
Version boundary: unversioned, documented as of 2026-12-20

Windows bundle signing defaults to the Windows-only `signtool.exe`. To use another signer, set `cmd` and `args` under `[bundle.windows.sign_command]` and include `%1` where Dioxus should substitute the path of the binary being signed.

```toml
[bundle.windows.sign_command]
cmd = "sign-cli"
args = ["--arg1", "--arg2", "%1"]
```

Source: dioxus-docsite-0.7-guides-deploy-depth.md

### macOS deployment target and signing inputs
Version boundary: unversioned, documented as of 2026-12-20

Under `[bundle.macos]`, `minimum_system_version` defaults to `"10.13"`, and an `exception_domain` must be lowercase with no port or protocol. Set `signing_identity` to the keychain identity name, `provider_short_name` to the provider's short name, and `entitlements` to the path of the entitlements file.

Source: dioxus-docsite-0.7-guides-tools-utilities.md

### Windows signing certificate and timestamping
Version boundary: unversioned, documented as of 2026-12-20

Under `[bundle.windows]`, `certificate_thumbprint` takes the signing certificate's SHA-1 thumbprint, and `digest_algorithm` selects the file digest used for signing. Set `timestamp_url` to the timestamp server and `tsp = true` to use the Time-Stamp Protocol.

Source: dioxus-docsite-0.7-guides-tools-utilities.md
