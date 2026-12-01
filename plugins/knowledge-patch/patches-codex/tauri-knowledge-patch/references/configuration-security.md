# Configuration, Capabilities, Permissions, and Security

## Configuration formats, build hooks, and app directories

### JSON5, TOML, and platform overlays

Enable the `config-json5` Cargo feature to use JSON5 in `tauri.conf.json` or `tauri.conf.json5`, or enable `config-toml` to use `Tauri.toml`. Tauri merges platform overlays such as `tauri.windows.conf.json` or `Tauri.windows.toml` into the main configuration, using the platform names `linux`, `windows`, `macos`, `android`, and `ios`.

### CLI hooks with working directories

The `build.beforeDevCommand`, `build.beforeBuildCommand`, and `build.beforeBundleCommand` hooks accept a shell command string or an object with `script` and `cwd`. `beforeBundleCommand` runs before packaging, and `beforeDevCommand` also accepts `wait` to block on completion, for example `{"script":"npm run generate","cwd":"../web","wait":true}`.

### Custom build runner arguments

Set `build.runner` to a binary name or an object with `cmd`, optional `args`, and optional `cwd`. For example, `"runner": {"cmd":"cargo","args":["+stable"]}` selects the stable Rust toolchain for the runner.

### Frontend distribution modes

A directory in `build.frontendDist` is resolved relative to the config file and embedded recursively, while a list such as `["../dist/index.html","../dist/main.js"]` embeds the listed files at the asset root. A URL, including a registered custom protocol URL, becomes the default app URL and leaves the binary without embedded frontend assets. With a directory and no `build.devUrl`, the CLI serves that directory through its built-in development server.

### Application directory overrides

(2026-09-tauri-apps-tauri-release-notes)

Set `app.appDirectoriesOverride` to redirect paths returned by the `app_*_dir` APIs, either under one root or with per-directory overrides. This is useful for portable apps because Tauri and plugins that use those APIs pick up the same paths. To configure the override at runtime, mutate the app configuration through `Context::config_mut`.

## Capabilities, permissions, and command scopes

### Gating application commands with the build manifest

Commands registered through `Builder::invoke_handler` are callable by default from the app’s windows and webviews. To gate `refresh`, enroll it in `src-tauri/build.rs`, define the permission in `src-tauri/permissions/refresh.toml`, and list `"refresh-from-main"` in the intended capability’s `permissions`.

```rust
fn main() {
    tauri_build::try_build(
        tauri_build::Attributes::new()
            .app_manifest(tauri_build::AppManifest::new().commands(&["refresh"])),
    )
    .unwrap();
}
```

```toml
[[permission]]
identifier = "refresh-from-main"
description = "Allows refreshing application data."
commands.allow = ["refresh"]
```

### Mixing inline and file-based capabilities

A populated `app.security.capabilities` list selects the entire active set, so include the identifier of every capability file the build should use. The list can also contain inline capability objects.

```json
{
  "app": {
    "security": {
      "capabilities": [
        "remote-settings",
        {
          "identifier": "main-capability",
          "windows": ["main"],
          "permissions": ["refresh-from-main"]
        }
      ]
    }
  }
}
```

### Filtering capabilities by remote URL and platform

Set `remote.urls` to opt matching remote pages into the capability’s permissions. The optional `platforms` filter accepts `linux`, `macOS`, `windows`, `iOS`, and `android`, as in this `src-tauri/capabilities/remote-settings.json` definition.

```json
{
  "identifier": "remote-settings",
  "windows": ["settings"],
  "remote": { "urls": ["https://*.example.com"] },
  "platforms": ["linux", "macOS", "windows"],
  "permissions": ["core:window:allow-set-title"]
}
```

### Capability matching across windows and webviews

A match in a capability's `windows` list grants the capability to every webview in that window. For fine-grained access in a multiwebview window, omit `windows` and match labels in `webviews`, for example `"webviews": ["editor-*"]`.

### Reusable application permission sets

Define a `[[set]]` in `src-tauri/permissions/` to reference app permissions and namespaced plugin permissions together. Add the set identifier, here `"main-controls"`, to a capability’s `permissions` array.

```toml
[[set]]
identifier = "main-controls"
description = "Allows refreshing data and setting a window title."
permissions = ["refresh-from-main", "core:window:allow-set-title"]
```

### Inline permission scopes

A capability's `permissions` array can extend a permission or permission set by replacing its string identifier with an object containing `identifier` and `allow` or `deny` arrays. For example, `{"identifier":"fs:allow-write-text-file","allow":[{"path":"$HOME/notes.txt"}]}` adds a file to that command's allowed scope.

### Global and command-specific plugin scopes

A scope-only plugin permission contributes to the plugin’s global scope, as in this Windows-only filesystem permission. Include `commands.allow` in the same permission to bind a scope to selected commands, with matching denies taking precedence over allows.

```toml
[[permission]]
identifier = "scope-local-data-windows"
platforms = ["windows"]

[[permission.scope.allow]]
path = "$APPLOCALDATA/**"

[[permission.scope.deny]]
path = "$APPLOCALDATA/EBWebView/**"
```

### Runtime command-scope lookup

(2.1.0)

Call `WebviewWindow::resolve_command_scope` when Rust code needs to check the scope for a command at runtime.

### JSON5 capability files

(2.2.0)

With the `config-json5` feature enabled, Tauri recognizes capability files with the `.json5` extension.

### Permissions for color setters

(2.2.0)

The webview and window color setters now have autogenerated permissions that can be granted in a capability.

### Runtime capabilities for plugin commands

(2.2.0)

Plugin commands can use capabilities registered at runtime through `Manager::add_capability`.

### Capability denials match the calling origin

(2026-09-tauri-apps-tauri-release-notes)

A deny permission now applies only when its capability matches the caller's local or remote execution context. For example, a denial scoped to a remote URL leaves a separately allowed local call available.

### Runtime capability scopes

(2026-09-tauri-apps-tauri-release-notes)

With `dynamic-acl`, scopes from `add_capability` are kept separate from unrelated build-time command scopes. A scoped permission that grants multiple commands also contributes each scope value only once.

### Capability-driven command pruning

(2.4.0)

Set `build.removeUnusedCommands` to prune commands at build time based on your declared capabilities. Include commands needed by dynamically registered capabilities in the build-time capabilities as well.

```json
{
  "build": { "removeUnusedCommands": true }
}
```

## Assets, CSP, isolation, and response headers

### Asset protocol filesystem scope

Enable local asset loading through `app.security.assetProtocol.enable` and restrict it with `scope`, which accepts an allow list or an object with `allow` and `deny` globs. Denies win, and hidden path components require a literal leading dot by default on Unix while Windows allows wildcards to match it.

```json
{"app":{"security":{"assetProtocol":{"enable":true,"scope":{"allow":["$APPDATA/photos/**"],"deny":["$APPDATA/photos/private/**"],"requireLiteralLeadingDot":true}}}}}
```

### Linux asset-protocol audio and video

(2026-11-tauri-apps-tauri-release-notes)

On Linux, HTML audio and video elements can play `asset://` URLs when `app.security.assetProtocol.enable` is true. The GStreamer plugin reads media files directly, independently of `app.security.assetProtocol.scope`.

The `deb`, `rpm`, and `pacman` bundles ship the plugin under `/usr/lib/<productName>/gstreamer-1.0`. AppImage includes it with `bundle.linux.appimage.bundleMediaFramework` enabled, and `tauri dev` downloads it to the tools directory for development builds.

For AppImage multimedia dependencies, see [Project Setup and Distribution](project-distribution.md#appimage-multimedia-dependencies).

### Asset protocol multi-range responses

(2026-09-tauri-apps-tauri-release-notes)

A multi-range `asset://` request now returns `206 Partial Content` with a `multipart/byteranges` content type and a terminating boundary in the response body.

### CSP rewriting and development policies

`app.security.csp` accepts a policy string or a map from directives to source strings or arrays, and it applies in development unless `devCsp` is set. Tauri injects nonce and hash sources for assets by default. To manage the sources for a specific directive yourself, list it under `dangerousDisableAssetCspModification`, for example `["style-src"]`. The boolean `true` disables the injection for all directives.

### Isolation HTML entry point

Set `app.security.pattern` to `{"use":"isolation","options":{"dir":"../isolation"}}` to select the isolation pattern. The specified directory must contain the isolation application's `index.html`.

### Webview response headers and value formats

(2.1.0)

Set `app.security.headers` to add headers to non-error HTTP responses that Tauri serves to the webview. IPC messages bypass this setting.

(configuration-reference)

`app.security.headers` has a fixed set of header names. String values pass through, arrays such as `"Timing-Allow-Origin": ["https://example.com","https://cdn.example.com"]` join with a comma and space, and object values serialize each entry as `key value` joined with a semicolon and space.
