# CLI, Platforms, Bundling, and Tooling

Use the topic sections below; parenthetical labels preserve the source context for version-specific guidance and examples.

## CLI installation, updates, and host compatibility

### CLI installation and updates (0.7.0)

Install the binary directly with `curl -fsSL https://dioxus.dev/install.sh | bash` and update it with `dx self-update`. The CLI warns when its version is incompatible with the project's Dioxus version.

### CLI installer shell and destination (0.7.3)

Run the downloaded installer with `sh install.sh`. When `CARGO_HOME` is set, the installer uses it to choose where to install the CLI.

### Locked CLI installation (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Use `--locked` when installing this prerelease of `dioxus-cli` from source so Cargo uses the release's dependency lockfile. [Release notes](https://github.com/DioxusLabs/dioxus/tree/v0.8.0-alpha.0)

```sh
cargo install dioxus-cli --version 0.8.0-alpha.0 --locked
```

### CLI installation without `--locked` (0.8.0-alpha.1)

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

The `git2` dependency pins allow source installs of `dioxus-cli` without `--locked`. [CLI installation fix](https://github.com/DioxusLabs/dioxus/pull/5575)

```sh
cargo install dioxus-cli --version 0.8.0-alpha.1
```

### CLI installation on a fresh setup (releases)

The 0.8.0-alpha.1 release creates Cargo's `bin` directory if it is missing when installing `dx`. [Installation fix](https://github.com/DioxusLabs/dioxus/pull/5696)

### CLI version reporting and self-update (0.7.9)

`dx --version` now reports the Git SHA for the build. Installing `dioxus-cli` with `cargo install` now records the CLI version, so `dx self-update` works for those installs. [Release notes](https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.9)

### ARM64 CLI downloads (releases)

For a pinned binary install of DX 0.7.10, download `dx-aarch64-pc-windows-msvc.zip` on ARM64 Windows or `dx-aarch64-unknown-linux-gnu.tar.gz` on ARM64 Linux with glibc. The release includes a matching `.sha256` file for each target. [Release downloads](https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.10)

### Linux CLI binaries (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Prebuilt GNU Linux DX binaries require glibc 2.35 or later. Static musl binaries are available again, and `install.sh` selects musl on systems with older glibc. [Linux CLI distribution](https://github.com/DioxusLabs/dioxus/pull/6052)

### Toolchain diagnostics (docsite-getting-started)

Run `dx doctor` to see which tools and target toolchains the CLI detects and which are missing for cross-platform builds.

### VS Code Insiders detection (0.7.1)

`dx doctor` recognizes Visual Studio Code Insiders when checking for an installed editor.

### Restored platform flag (0.7.1)

Dioxus CLI 0.7.1 restores `--platform`. If 0.7.0 rejects the flag, install the fixed CLI with `cargo binstall dioxus-cli@0.7.1 --force`.

### Linux musl builds (0.7.2)

Linux musl target builds use vendored `libgit2`.

### Bundling on ARM64 Alpine Linux (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

DX can now bundle applications on `aarch64` Alpine Linux. [Alpine bundling fix](https://github.com/DioxusLabs/dioxus/pull/5524)

### FreeBSD detection for esbuild (0.7.6)

The CLI recognizes FreeBSD when selecting an esbuild target. [FreeBSD target detection](https://github.com/DioxusLabs/dioxus/pull/5498)

### npm registry for esbuild (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

Set `NPM_CONFIG_REGISTRY` to choose the npm registry DX uses when it downloads `esbuild`. [Registry configuration fix](https://github.com/DioxusLabs/dioxus/pull/5558)

```sh
NPM_CONFIG_REGISTRY=https://registry.example.com dx build
```

## Scaffolding, workspaces, and platform selection

### Project and workspace templates (0.5.0; 0.6.0)

(0.5.0) `dx new` offers templates for web, desktop, mobile, TUI, and fullstack apps. The default scaffold includes starter assets, CSS, and basic deployment configuration.

(0.6.0) Select **Workspace** in the `dx new` prompts to scaffold separate Cargo crates for web, desktop, and mobile.

### Templates from GitHub (docsite-guides-router)

Use `dx new --template gh:owner/repository` to scaffold an app from a GitHub template.

### Scaffolding in an existing directory (docsite-guides-tools-utilities)

Run `dx init` from the directory you want to initialize. It scaffolds in the current directory by default and attempts to preserve the existing project.

### Noninteractive scaffolding and workspace membership (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

In alpha.3, `dx new --yes` selects the first subtemplate by default. Pass `--subtemplate` to select another, and expect `dx new` inside a workspace to leave the outer manifest unchanged when a members glob already covers the new project or the project declares its own `[workspace]`. [Template selection](https://github.com/DioxusLabs/dioxus/pull/5944) · [Workspace globs](https://github.com/DioxusLabs/dioxus/pull/5947) · [Independent workspaces](https://github.com/DioxusLabs/dioxus/pull/5948)

### Renderer selection and fullstack serving (0.5)

Use `dioxus::launch(App)` with Cargo features for the renderer. The CLI enables the corresponding project features when selecting a platform, and `dx serve --platform fullstack` builds the web client and Axum server in parallel with hot reloading.

```toml
[dependencies]
dioxus = "0.5"

[features]
default = []
desktop = ["dioxus/desktop"]
web = ["dioxus/web"]
fullstack = ["dioxus/fullstack"]
server = ["dioxus/axum"]
```

### Template features when switching platforms (docsite-getting-started)

In a scaffold with `default = ["web"]` and a separate `desktop` feature, `dx serve --desktop` invokes Cargo with `--no-default-features --features desktop`. The app's default web renderer stays disabled for that build.

### Fullstack serving from a web scaffold (docsite-getting-started)

Set `default = []` in the app's `[features]` when converting the web scaffold to fullstack. Restart with `dx serve --web` after the feature change to build both the browser client and the server.

### Platform shortcuts for `dx serve` (0.7.8-update-2)

Select a development target with `--web`, `--desktop`, `--ios`, or `--android`. [Quick start](https://docs.rs/dioxus/0.7.8/dioxus/#quick-start)

```sh
dx serve --desktop
```

### Workspace default package selection (0.7.1)

The CLI skips library-only packages in Cargo's `default-members` when choosing an app package to build.

### Default app package in a workspace (docsite-guides-router)

Set `sub_package = "my-app"` under `[application]` in `Dioxus.toml` to select the workspace package DX builds by default.

### Separate client and server packages (0.7.0)

Run `dx serve @client --package frontend @server --package backend` to develop a workspace with separate client and server crates.

### Build arguments for one side of a fullstack app (docsite-essentials-fullstack)

Scope Cargo options to one build with `@client` and `@server`. The builds can also use distinct profiles, such as `ios-dev` and `server-dev` in development.

```sh
dx serve @client --ios --features optimizations @server --bin server
```

### Cargo feature flags in DX (0.7.3)

`dx build --all-features` forwards `--all-features` to Cargo, and `dx build --no-default-features` keeps the package's default features disabled.

### Fallback features for Cargo packages (0.7.3)

The CLI adds fallback `dioxus/*` features only when the package being built depends on `dioxus`.

## Development rebuilds, debugging, logs, and formatting

### Development reload defaults (0.5)

`dx serve` enables hot reloading by default in development mode. When a desktop edit requires recompilation, the development session restores open windows' size and position.

### Hot reloading inside RSX (0.6)

Edits can hot reload inside `for` and `if` bodies and component children. You can edit formatted text and attribute strings, change string, number, and boolean literals passed to components, and reuse existing interpolated expressions elsewhere in the markup.

### Hot-patching by default (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

`dx serve` enables Rust hot-patching by default and picks up `Cargo.toml` edits during the development session. [Development watcher changes](https://github.com/DioxusLabs/dioxus/pull/5506)

### Additional rebuild triggers (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

DX now rebuilds when files under `[web.watcher].watch_path` change or when files listed in Cargo's dependency information change. Use `watch_path` in `Dioxus.toml` for extra build inputs. [Rebuild triggers](https://github.com/DioxusLabs/dioxus/pull/5042)

```toml
[web.watcher]
watch_path = ["templates"]
```

### File edits during builds (0.7.2)

During `dx serve`, the CLI queues file changes received while a build is running and processes them after the build finishes.

### Web build status in development (0.6.0)

During `dx serve`, web apps show a loading screen with build progress and display a status toast after a rebuild.

### Running without hot reload (docsite-guides-tools-utilities)

Use `dx run` to launch a project without starting hot reload.

### CLI build controls and logs (0.6)

In the interactive CLI, press `r` to rebuild, `v` for verbose logs, or `t` for trace logs. The CLI captures WASM tracing and panic output in the terminal, and builds with debug symbols can show source locations in stack traces.

### Debugger attachment (0.7.0)

Press `d` during `dx serve` to attach the debugger from a VS Code setup. Web debugging opens Chrome and can display Rust symbols with the DWARF extension installed.

### Cursor debugging (0.7.6)

Dioxus supports Cursor as an editor for CLI debug sessions. [Cursor debug support](https://github.com/DioxusLabs/dioxus/pull/5205)

### Web logs in `dx serve` (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Alpha.3 emits plain-text web app logs at their actual log level. Enable verbose logging to see DEBUG messages. [Web logging](https://github.com/DioxusLabs/dioxus/pull/5921)

### Tracing levels on launch (docsite-guides-router)

With the logger enabled, `dioxus::launch` sets up tracing at `DEBUG` in development and `INFO` in release. To choose the level yourself, call `dioxus::logger::init(tracing::Level::WARN)?` before launch from a function that can propagate the initialization error.

### Viewing mobile logs (docsite-guides-tools-utilities)

The Dioxus logger sends Android tracing output to logcat. On a USB-connected device with debugging enabled, read it with `adb -d logcat`. On iOS, the logger sends output to oslog.

### Writing all CLI logs to a file (docsite-guides-router)

Run `dx --log-to-file dx.log serve` to save the complete CLI log stream to `dx.log`.

### Raw compiler diagnostics from `dx build` (0.7.1)

Use `dx build --raw-json-diagnostics` to emit raw compiler diagnostics as JSON for tooling.

### Inspecting DX build arguments (docsite-guides-router)

The `dx print` command exposes structured project information for external tooling, including Cargo and linker arguments that DX sets.

### Shell completions (0.7.6)

Use `dx completions` to generate completion scripts for the CLI. [Shell completions](https://github.com/DioxusLabs/dioxus/pull/5232)

### RSX formatting controls (0.6)

`dx fmt` respects `rustfmt.toml` and `#[rustfmt::skip]`, so you can share formatting settings with Rust code or skip individual items.

### Comments in formatted RSX (0.7.6)

The formatter handles comments in more Rust expressions and preserves indentation in commented-out RSX blocks. [Expression comments](https://github.com/DioxusLabs/dioxus/pull/5461) · [RSX comment indentation](https://github.com/DioxusLabs/dioxus/pull/5464)

### Translating HTML into an RSX component (docsite-guides-router)

Use `dx translate --file index.html` or pass inline HTML with `--raw`. DX writes RSX to stdout by default. Use `--component` to wrap it in a component and `--output` to write the result to a file.

```sh
dx translate --file index.html --component --output generated.rs
```

### CLI telemetry opt-out (0.7.0)

CLI telemetry is enabled by default. Disable it persistently with `dx config set disable-telemetry true`, for an invocation with `TELEMETRY=false dx serve`, or at compile time with the `disable-telemetry` feature.

## Web development server and build settings

### Mount point in a custom web index (docsite-guides-platforms)

Include `<div id="main"></div>` in the custom `index.html` so the web renderer can mount the app. Hot reload works with the custom template.

### Client-side route fallback during development (docsite-guides-router)

Set `index_on_404 = true` so a direct request to a client-side route can load the app shell through `dx serve`. Set `reload_html = true` to regenerate `index.html` on each rebuild.

```toml
[web.watcher]
index_on_404 = true
reload_html = true
```

### Styles and scripts for development builds (docsite-guides-router)

The `style` and `script` lists under `[web.resource]` include stylesheets and scripts in the web page. Use the same keys under `[web.resource.dev]` to include files during `dx serve` and omit them during `dx serve --release`.

```toml
[web.resource]
style = ["/site.css"]

[web.resource.dev]
script = ["/dev-tools.js"]
```

### Development proxy prefixes (docsite-guides-router)

DX uses the path in the backend URL as the request prefix. With this config, a request to `/api/items?page=2` is forwarded to port 8000 with the same path and query.

```toml
[[web.proxy]]
backend = "http://localhost:8000/api/"
```

### Development proxy host header (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Starting in alpha.2, a backend behind the `dx serve` proxy can read the forwarded host from `X-Forwarded-Host`. [Proxy header](https://github.com/DioxusLabs/dioxus/pull/5627)

### HTTPS certificates for the development server (docsite-guides-router)

Under `web.https`, set `enabled = true` to serve over HTTPS. Set `mkcert = true` to generate a certificate with mkcert, or supply `key_path` and `cert_path` for an existing key and certificate.

### Web release asset precompression (docsite-guides-router)

DX precompresses release assets with Brotli by default. To disable it, set `pre_compress = false` under `[web]` in `Dioxus.toml`.

### WebAssembly optimization in release builds (docsite-guides-router)

The default `wasm-opt` level is 4 for speed. Set `level = "z"` to optimize aggressively for size or `level = "s"` for less aggressive size optimization, and enable `debug` to keep debug symbols in the release WebAssembly.

```toml
[web.wasm_opt]
level = "z"
debug = true
```

### WebAssembly function names (0.7.4)

The WebAssembly build supports `keep_names` to preserve function names in stack traces. [WebAssembly build change](https://github.com/DioxusLabs/dioxus/pull/5296)

### WebAssembly optimization on ARM64 Windows (0.7.5)

The CLI can run `wasm-opt` on ARM64 Windows (`aarch64-pc-windows-msvc`), enabling WebAssembly optimization on that host. [Windows ARM64 support](https://github.com/DioxusLabs/dioxus/pull/5442)

### DX environment variables (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Set generic DX-to-app environment variables with the `DX_` prefix, such as `DX_DEVSERVER_IP` and `DX_ASSET_ROOT`. The CLI sets both prefixes and apps fall back to the old `DIOXUS_` names. The variables now live in `dx-env` and remain available through `dioxus-cli-config`. [Environment variable names](https://github.com/DioxusLabs/dioxus/pull/6057) · [Environment crate](https://github.com/DioxusLabs/dioxus/pull/6056)

### Cargo build directories and shared target directories (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

DX now honors Cargo's `build.build-dir` when refreshing build fingerprints. When workspaces or worktrees share a target directory, DX keeps its intermediate files separate for each workspace. [Cargo build directory](https://github.com/DioxusLabs/dioxus/pull/6137) · [Shared target directories](https://github.com/DioxusLabs/dioxus/pull/6140)

### Windows linker selection (0.8.0-alpha.0)

> **Prerelease (`0.8.0-alpha.0`):** This guidance may change before stable release.

DX drops its custom `rust-lld` linker selection on Windows. [Windows linker change](https://github.com/DioxusLabs/dioxus/pull/5242)

### CLI-managed binary stripping (0.7.2)

The CLI overrides Cargo profile stripping even when the selected profile explicitly enables `strip`. It performs binary stripping itself with LLVM.

### Lockfile and offline controls (docsite-guides-router)

DX accepts `--locked` to require an unchanged `Cargo.lock` and `--offline` to run without network access. Use `dx --frozen build` to apply both constraints.

### Bundling with downloads disabled (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Alpha.2 makes `dx bundle` honor the CLI's runtime no-downloads setting. [Bundle download controls](https://github.com/DioxusLabs/dioxus/pull/5748)

## Desktop and mobile toolchains

### Linux desktop dependencies (docsite-getting-started)

Declare WebKitGTK and xdotool runtime dependencies when distributing a webview app as an RPM or DEB. For development, install `libxdo-dev` on Ubuntu, `libxdo-devel` on Fedora, or `xdotool` on Arch. The Ubuntu setup also includes `libayatana-appindicator3-dev`, `librsvg2-dev`, and `lld`.

### Desktop development in WSL (docsite-getting-started)

The documented WSL 2 setup uses the Linux webview dependencies and `export DISPLAY=:0` in the shell startup file. Install `zenity` for file dialogs.

### Android toolchain discovery (docsite-getting-started)

Set `JAVA_HOME`, `ANDROID_HOME`, and `NDK_HOME`, and make the Android SDK's `emulator` command available on `PATH`. Install the Rust targets for the devices and emulators you plan to use.

```sh
rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
```

### Android SDK packages (docsite-guides-platforms)

In Android Studio's SDK Manager, install the SDK, SDK Command-line Tools, NDK (Side by side), and CMake. Add the SDK's `platform-tools` directory to `PATH` for device tooling.

### iOS device and simulator toolchains (docsite-guides-platforms)

Install Xcode with the iOS SDK and command-line tools. Install `aarch64-apple-ios` for devices and `aarch64-apple-ios-sim` for ARM simulators.

```sh
rustup target add aarch64-apple-ios aarch64-apple-ios-sim
```

### Mobile serving from `main.rs` (0.6)

Use `dx serve --platform ios` or `dx serve --platform android` with the iOS Simulator or Android NDK installed. The CLI runs the same `main.rs` and `dioxus::launch(App)` entry point as on desktop, with RSX and asset hot reloading on mobile.

### Mobile device serving (0.7.0)

`dx serve --platform android` uses `adb reverse` to enable asset and markup reloads and Rust hot-patching on a connected device. The CLI starts simulators automatically when serving mobile targets, and `dx serve --platform ios` adapts to an open iPad simulator.

### iOS Simulator on Intel Macs (0.7.4-update-2)

You can use `dx serve --platform ios` to run a Dioxus app in the iOS Simulator on an Intel Mac. [Intel simulator fix](https://github.com/DioxusLabs/dioxus/pull/5268)

### Android library alignment (2026-11-dioxus-release-notes-alpha)

> **Prerelease (`2026-11-dioxus-release-notes-alpha`):** This guidance may change before stable release.

DX now links the Android libraries it builds with 16 KB page alignment. Rebuild with the new CLI to pick up the linker change. [Android library alignment](https://github.com/DioxusLabs/dioxus/pull/6051)

## Mobile plugins, permissions, and manifests

### Native mobile plugins (0.7.4)

Use `manganis::ffi` to write plugins in Kotlin, Java, or Swift. The build bundles the native source files into the app and generates Rust interfaces for calling the plugin.

### Native plugin extern blocks (architecture-internals-2)

The FFI design places `#[manganis::ffi("/src/ios")]` on an `extern "Swift"` block, or uses `extern "Kotlin"` with the Android source path. Declare plugin object types with `pub type` and use pointer-like or convertible values in signatures. Calls resolve at runtime through Objective-C or JNI, and native compilation runs after Rust compilation, so generated native headers are unavailable to that Rust build.

```rust
#[manganis::ffi("/src/ios")]
extern "Swift" {
    pub type SomeSwiftObject;
    pub fn do_thing_with_swift_object_swift(this: &SomeSwiftObject) -> Option<u32>;
}
```

### iOS widget bundling (0.7.4)

DX can bundle iOS widgets alongside the app, enabling features such as Live Activities.

### Mobile build configuration (0.7.4)

Configure the full iOS or Android build in `Dioxus.toml`. The CLI schema lists the available fields. [CLI configuration schema](https://github.com/DioxusLabs/dioxus/blob/main/packages/cli/schema.json)

### Apple and Android bundle configuration (0.7.0)

Use `Dioxus.toml` to customize the generated `AndroidManifest.xml` and Apple `Info.plist` files, including permissions, entitlements, and URL schemes. Android now uses `bundle.identifier` as the application ID and defaults to API level 28, which you can override with `bundle.android.min_sdk_version`.

### Unified permission declarations (architecture-internals-2)

Migrate `manganis::permission!()` calls to `[permissions]` in the app’s `Dioxus.toml`. Plugin libraries document their requirements so the app developer can declare them there. `location.precision` selects fine or coarse access on Android and maps either choice to the when-in-use usage description on Apple platforms. `background_location` has its own mapping to background access, and `notifications` adds `POST_NOTIFICATIONS` on Android while remaining a runtime permission on Apple platforms.

```toml
[permissions]
location = { precision = "fine", description = "Track your runs" }
camera = { description = "Take photos for your profile" }
```

### Deep links and platform additions (architecture-internals-2)

`[deep_links]` accepts custom `schemes`, universal-link or App Links `hosts`, and optional `paths` patterns. An empty path list matches all paths. Platform URL schemes and Android intent filters extend the shared settings. An Android filter with `auto_verify = true` requires `assetlinks.json`.

```toml
[deep_links]
schemes = ["myapp"]
hosts = ["example.com", "*.example.com"]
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

### Background capabilities (architecture-internals-2)

Use Boolean keys under `[background]` to declare shared background capabilities. The keys include `location`, `audio`, `fetch`, `remote-notifications`, `voip`, `bluetooth`, and `processing`. Add iOS-specific modes with `ios.background_modes` and Android foreground service types with `android.foreground_service_types`.

```toml
[background]
location = true
remote-notifications = true

[ios]
background_modes = ["external-accessory"]

[android]
foreground_service_types = ["location", "mediaPlayback"]
```

### Apple manifest entries and document types (architecture-internals-2)

Use `[ios.plist]` and `[macos.plist]` for typed `Info.plist` values and `[ios.entitlements]` and `[macos.entitlements]` for entitlements. Declare supported file extensions with `[[ios.document_types]]` or `[[macos.document_types]]`. For raw XML entries, use `ios.raw.info_plist` or `macos.raw.info_plist`.

```toml
[[ios.document_types]]
name = "My Document"
extensions = ["mydoc"]
role = "Editor"

[ios.plist]
ITSAppUsesNonExemptEncryption = false

[ios.entitlements]
"aps-environment" = "development"
```

### Additional Android manifest entries (architecture-internals-2)

Set `android.features` for hardware features and `android.queries.packages` for package visibility. Use fully qualified Android permission names under `[android.permissions]` and put additional XML in `android.raw.manifest`.

```toml
[android]
features = ["android.hardware.location.gps"]

[android.queries]
packages = ["com.other.app"]

[android.permissions]
"android.permission.FOREGROUND_SERVICE" = { description = "Run background service" }

[android.raw]
manifest = """
<uses-feature android:name="android.hardware.touchscreen" android:required="false" />
"""
```

## Bundle outputs, assets, and deployment

### Build directories and bundle artifacts (0.6; docsite-tutorial)

(0.6) Update scripts that rely on `outdir` to look under `target/dx`. `dx bundle` also supports APKs for Android, APP and IPA bundles for iOS, and a `public` directory for web builds.

(docsite-tutorial) `dx bundle --ios` produces an `.app` bundle, and `dx bundle --android` produces an `.apk`.

### Desktop package formats (docsite-getting-started)

Desktop bundling targets the host OS and architecture. Repeat `--package-types` to generate multiple formats in one invocation, for example an app bundle and disk image on macOS.

```sh
dx bundle --desktop --package-types macos --package-types dmg
```

### Bundling Rust projects without Dioxus (release-supplemental)

Use `dx bundle` to package other Rust projects for web, desktop, or mobile. DX can also extract and optimize assets declared with Manganis's `asset!()` macro in those projects. [Release notes](https://dioxuslabs.com/blog/release-070#dx-compatibility-with-any-project)

### Fullstack web bundle deployment (docsite-getting-started)

For a single-package app, deploy the `target/dx/<package>/release/web/` directory from `dx bundle --web --release` and run `server` beside its `public/` directory. The default launcher reads `IP` and `PORT` and binds to `127.0.0.1` by default, so set `IP=0.0.0.0` to accept connections forwarded into a container.

```sh
IP=0.0.0.0 PORT=8080 ./server
```

### Deploying a repository site on GitHub Pages (docsite-guides-deploy-depth)

Set `[web.app].base_path` to the repository name and configure Pages to publish the branch's `/docs` folder. Move the bundled static files to that folder's root and copy `index.html` to `404.html` so direct visits to client-side routes load the app.

```toml
[web.app]
base_path = "my-repo"
```

```bash
dx bundle --web --out-dir docs
(
    shopt -s dotglob
    mv docs/public/* docs/
)
cp docs/index.html docs/404.html
```

### JSON bundle output and path extraction (0.6; docsite-getting-started)

(0.6) Use `dx bundle --json-output` in automation to emit JSON messages that can be parsed for bundle paths.

(docsite-getting-started) In verbose JSON output, the last result line stores the bundle paths in an encoded JSON string under `json`. Decode it before reading `BundleOutput.bundles`.

```sh
dx bundle --desktop --json-output --verbose |
  tail -n 1 |
  jq -r '.json | fromjson | .BundleOutput.bundles[]'
```

### Bundle name in `Dioxus.toml` (2026-10-dioxus-release-notes-alpha)

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

In alpha.2, set `application.name` to control the application name used by `dx bundle`. [Bundle application name](https://github.com/DioxusLabs/dioxus/pull/5533)

```toml
[application]
name = "My App"
```

### Bundle publisher (docsite-tutorial)

Set `publisher` under `[bundle]` in `Dioxus.toml` to supply the publisher name for packaged releases.

### Bundle icon paths (0.7.2)

The CLI resolves relative icon paths from the crate being bundled. The same paths work when you invoke the CLI from a workspace root.

### Bundle icon formats (docsite-guides-tools-utilities)

List platform icons in the `[bundle].icon` array. Use square icons in ICNS for macOS, ICO for Windows, and 32-bit RGBA PNG for Linux. The Windows tray icon has its own setting, `bundle.windows.icon_path`, which defaults to `./icons/icon.ico`.

### Windows application icons (0.7.6)

On Windows, both `dx serve` and `dx bundle` include the configured application icon. [Windows app icons](https://github.com/DioxusLabs/dioxus/pull/3753)

### Extra files and executables in desktop bundles (docsite-guides-deploy-depth)

Use `[bundle].resources` to include additional files by path or glob and `[bundle].external_bin` to include companion executables.

```toml
[bundle]
resources = ["licenses/*.txt", "defaults.toml"]
external_bin = ["bin/my-helper"]
```

### Resource directories in bundles (0.8.0-alpha.1)

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

The bundler can copy directories listed in the bundle resources. [Directory resource support](https://github.com/DioxusLabs/dioxus/pull/5619)

```toml
[bundle]
resources = ["resources/"]
```

### Target suffixes for bundled sidecars (docsite-guides-router)

For `external_bin = ["bin/helper"]`, place the input binary at `bin/helper-aarch64-apple-darwin` when bundling for that target. The bundled executable is available at runtime by its base name, `helper`.

### Native library bundling (0.7.0)

The CLI bundles native dynamic libraries and Apple frameworks detected from linker arguments such as `-framework`.

## Linux, macOS, and Windows packaging

### Debian package files and maintainer scripts (docsite-guides-deploy-depth)

In `[bundle.deb.files]`, map each destination in the package to a source path relative to the bundler's working directory. Under `[bundle.deb]`, set `pre_install_script` or `post_install_script` to run scripts before or after unpacking, and `pre_remove_script` or `post_remove_script` to run scripts around removal.

```toml
[bundle.deb]
post_install_script = "packaging/postinst"

[bundle.deb.files]
"/usr/share/my-app/defaults.toml" = "packaging/defaults.toml"
```

### Debian package metadata and desktop entries (docsite-guides-deploy-depth)

Under `[bundle.deb]`, set package relationships with `depends`, `provides`, `conflicts`, and `replaces`, and set `changelog` to an uncompressed file that the bundler installs as `/usr/share/doc/<package>/changelog.gz`. Set `desktop_template` to a Handlebars file with access to `categories`, `exec`, `icon`, `name`, and an optional `comment`.

### macOS bundle content and signing (docsite-guides-deploy-depth)

Use `[bundle.macos]` to set `frameworks`, `minimum_system_version`, `info_plist_path`, and signing settings such as `signing_identity`, `entitlements`, and `hardened_runtime`. In `[bundle.macos.files]`, keys are destinations relative to the app's `Contents/` directory and values are source paths relative to the bundler's working directory.

```toml
[bundle.macos]
minimum_system_version = "12.0"

[bundle.macos.files]
"Resources/defaults.toml" = "packaging/defaults.toml"
```

### macOS license and exception domain (docsite-guides-tools-utilities)

Under `[bundle.macos]`, set `license` to the license file path, `provider_short_name` to the provider's short name, and `exception_domain` to a lowercase host with no scheme or port. The minimum macOS version defaults to `10.13`.

### macOS app signing (0.7.2)

The CLI code-signs macOS apps during bundling.

### macOS signing for server backends (0.7.3)

The CLI can code-sign server backend binaries on macOS.

### macOS signing and notarization (0.7.8)

DX 0.7.8 fixes macOS bundle signing and notarization. Update the CLI to 0.7.8 if your macOS packaging workflow is affected. [Signing and notarization fix](https://github.com/DioxusLabs/dioxus/pull/5528)

### Windows WebView2 installation modes (docsite-guides-deploy-depth)

Set `bundle.windows.webview_install_mode` to `Skip`, `DownloadBootstrapper`, `EmbedBootstrapper`, `OfflineInstaller`, or `FixedRuntime`. The two bootstrapper modes and the offline installer accept `silent`, and a fixed runtime takes a `path`.

```toml
[bundle.windows]
tsp = false
allow_downgrades = false
webview_install_mode = { OfflineInstaller = { silent = true } }
```

### Windows signing certificate and timestamp (docsite-guides-tools-utilities)

Under `[bundle.windows]`, use `certificate_thumbprint` for the signing certificate's SHA-1 thumbprint and `digest_algorithm` for the file digest. Set `timestamp_url` to the timestamp server and `tsp = true` to use the Time-Stamp Protocol.

### Custom Windows signing commands (docsite-guides-deploy-depth)

Supply the executable as `cmd` and its argument list as `args` under `[bundle.windows.sign_command]`. DX replaces `%1` with the binary path when it invokes the command, so you can select a signing tool available on your build host.

```toml
[bundle.windows.sign_command]
cmd = "sign-cli"
args = ["--arg1", "--arg2", "%1"]
```

### WiX installer upgrade identity and version (docsite-guides-deploy-depth)

Keep `bundle.windows.wix.upgrade_code` set to the same GUID across releases so Windows treats a new MSI as an upgrade. WiX derives the MSI version from the package version by default, and `bundle.windows.wix.version` overrides it with `major.minor.patch` or `major.minor.patch.build`, with the first two fields capped at 255 and the last two at 65,535.

### Windows MSI bundling in FIPS mode (0.7.5)

Windows MSI bundling passes the FIPS compliance flag to WiX's `candle.exe`, allowing installer builds on systems that enforce FIPS mode. [Bundling change](https://github.com/DioxusLabs/dioxus/pull/5439)

### NSIS install scope and WebView2 minimum (docsite-guides-deploy-depth)

Under `[bundle.windows.nsis]`, set `install_mode` to `"CurrentUser"`, `"PerMachine"`, or `"Both"` to select the available install scopes. Set `installer_hooks` to a hook file or `minimum_webview2_version` to have the installer attempt an update when the installed WebView2 is older.
