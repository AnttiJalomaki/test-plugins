# Project Setup and Distribution

## Toolchain and native dependency compatibility

### Rust toolchains and native crate versions

*(2.0.0)*

Building with Tauri 2.0.0 requires Rust 1.78 or later.

*(2026-09-tauri-apps-tauri-release-notes)*

Tauri 2.12.0 moves to Rust edition 2024 and requires Rust 1.90 or newer.

*(2.2.0)*

Tauri now uses `webview2-com` 0.34 on Windows. If code using `with_webview` exchanges WebView2 COM types with Tauri, update its `webview2-com` dependency to 0.34 as well.

*(2.3.0)*

If `with_webview` code uses types from these crates, align its direct dependencies with the versions Tauri now uses. The new versions are `wry` 0.50, `windows` 0.60, `webview2-com` 0.36, and `objc2` 0.6.

*(2.5.0)*

Code that exchanges native Windows or WebView2 types with Tauri through `with_webview` should align its direct dependencies with `windows` 0.61 and `webview2-com` 0.37.

*(2026-09-tauri-apps-tauri-release-notes)*

Tauri 2.12 uses `windows` 0.62 and `webview2-com` 0.39 and drops Windows 7 support. If your `with_webview` code exchanges native types with Tauri, align your direct dependencies with those versions.

*(2026-11-tauri-apps-tauri-release-notes)*

Tauri 2.13 requires Rust 1.92 or newer. If your code exchanges native types with Tauri, match Tauri's versions of those crates (`gtk` 0.19, `webkit2gtk` 3, `wry` 0.58, `tao` 0.38, `muda` 0.22, and `tray-icon` 0.27).

### Minor-version locks for unstable crates

*(2026-09-tauri-apps-tauri-release-notes)*

Tauri 2.12 locks its unstable crates to specific minor versions. If you also depend on one directly, use the minor version selected by your Tauri release.

### Removed WebviewAttributes re-export

*(2.5.0)*

Tauri removed its re-export of `WebviewAttributes`. Code that needs the type for runtime integration should import it from `tauri-runtime`.

### Xcode 27 builds

*(2026-09-tauri-apps-tauri-release-notes)*

Tauri 2.12 updates `swift-rs` to support builds with Xcode 27.

## Project scaffolding

### Hosted scaffolding in Fish

*(project-setup-and-distribution)*

Use Fish's `psub` to pass the hosted `create-tauri-app` script to `sh`.

```fish
sh (curl -sSL https://create.tauri.app/sh | psub)
```

### Blazor and Sycamore templates

*(project-setup-and-distribution)*

In `create-tauri-app`, choose `.NET` followed by `Blazor` for a Blazor frontend, or `Rust` followed by `Sycamore` for a Sycamore frontend.

### Deno project setup

*(project-setup-and-distribution)*

Run `deno run -A npm:create-tauri-app` to invoke the scaffolder with Deno. For an existing Deno frontend, install the CLI as a development dependency, then use `deno task tauri` to initialize `src-tauri` and launch the app.

```sh
deno add -D npm:@tauri-apps/cli@latest
deno task tauri init
deno task tauri dev
```

## Build hooks, runners, and frontend assets

### CLI hooks with working directories

*(configuration-reference)*

The `build.beforeDevCommand`, `build.beforeBuildCommand`, and `build.beforeBundleCommand` hooks accept a shell command string or an object with `script` and `cwd`. `beforeBundleCommand` runs before packaging, and `beforeDevCommand` also accepts `wait` to block on completion, for example `{"script":"npm run generate","cwd":"../web","wait":true}`.

### Custom build runner arguments

*(configuration-reference)*

Set `build.runner` to a binary name or an object with `cmd`, optional `args`, and optional `cwd`. For example, `"runner": {"cmd":"cargo","args":["+stable"]}` selects the stable Rust toolchain for the runner.

### Frontend distribution modes

*(configuration-reference)*

A directory in `build.frontendDist` is resolved relative to the config file and embedded recursively, while a list such as `["../dist/index.html","../dist/main.js"]` embeds the listed files at the asset root. A URL, including a registered custom protocol URL, becomes the default app URL and leaves the binary without embedded frontend assets. With a directory and no `build.devUrl`, the CLI serves that directory through its built-in development server.

### Separate build and bundle commands

*(project-setup-and-distribution)*

Use `build --no-bundle` to compile once, then run `bundle` with the formats and configuration for each release channel. On macOS, this example creates an app bundle and DMG for direct distribution and uses a separate configuration file for the App Store app bundle.

```sh
cargo tauri build --no-bundle
cargo tauri bundle --bundles app,dmg
cargo tauri bundle --bundles app --config src-tauri/tauri.appstore.conf.json
```

## Binary names and application versions

### Main binary filename

*(configuration-reference)*

Set the top-level `mainBinaryName`, for example `"mainBinaryName": "notes-desktop"`, to rename the Cargo output during `tauri build` and point `tauri bundle` at the renamed binary. Give the name without its extension.

### Application and Apple bundle versions

*(configuration-reference)*

Set the top-level `version` to a semver string or the path to a `package.json` containing a version. On macOS and iOS this sets `CFBundleShortVersionString` and supplies the default `CFBundleVersion`, which you can override with `bundle.macOS.bundleVersion` or `bundle.iOS.bundleVersion`.

### Android version codes

*(configuration-reference)*

Set `bundle.android.versionCode` to an integer from 1 to 2,100,000,000 to override the default calculation `major * 1_000_000 + minor * 1_000 + patch`. With `"autoIncrementVersionCode": true` in the same object, each build tries to increment the code saved in `tauri.properties`. Remove `/tauri.properties` from `src-tauri/gen/android/app/.gitignore` and commit the file to carry the counter across checkouts.

## Resources and bundler tools

### Resource destination mapping

*(configuration-reference)*

Use an object such as `"resources": {"docs/**/*.md":"help/"}` under `bundle` to choose resource destinations. A glob in that form copies matching files directly into the destination directory, while the list form preserves the directory structure.

### Absolute bundle paths on Windows

*(2026-11-tauri-apps-tauri-release-notes)*

Starting in 2.12.6, absolute paths and globs in `bundle.resources` and `bundle.externalBin` retain their drive letters or UNC shares. A resource glob such as `D:/assets/*` works from a project on `C:`.

### Project-local bundler tools

*(configuration-reference)*

Set `bundle.useLocalToolsDir` to `true` to cache tools such as WiX and NSIS in `target/.tauri/`. This works for build accounts that lack access to the default per-user cache.

## Linux packages

### AppImage multimedia dependencies

*(configuration-reference)*

Set `bundle.linux.appimage.bundleMediaFramework` to `true` to include additional GStreamer dependencies needed for audio and video playback.

### Linux desktop entry templates

*(configuration-reference)*

Set `bundle.linux.deb.desktopTemplate` or `bundle.linux.rpm.desktopTemplate` to a Handlebars template path. The available variables are `categories`, `comment` (optional), `exec`, `icon`, and `name`.

## Apple bundles

### macOS file type declarations

*(configuration-reference)*

In `bundle.fileAssociations`, use `contentTypes` to register support for existing uniform type identifiers and `exportedType` to declare a custom type, for example `{"ext":["note"],"exportedType":{"identifier":"org.example.note","conformsTo":["public.data"]}}`. The bundler writes these settings to `LSItemContentTypes` and `UTExportedTypeDeclarations`, respectively.

### Apple Info.plist merges

*(configuration-reference)*

Use `bundle.macOS.infoPlist` or `bundle.iOS.infoPlist` to merge a custom property list into the default one. Tauri also looks beside the configuration file for `Info.plist` on both platforms and `Info.ios.plist` on iOS.

### macOS deployment target

*(configuration-reference)*

Set `bundle.macOS.minimumSystemVersion` to `null` to omit both `LSMinimumSystemVersion` from the generated property list and `MACOSX_DEPLOYMENT_TARGET` from the environment. An empty string instead uses the default of `10.13`.

## Windows installers and signing

### Windows WebView2 installer modes

*(configuration-reference)*

Set `bundle.windows.webviewInstallMode` to an object such as `{"type":"offlineInstaller","silent":true}` for offline installs. The default `downloadBootstrapper` and the alternative `embedBootstrapper` require network access, `fixedRuntime` takes the extracted runtime directory as `path`, and `skip` omits installation. Updater bundles use `downloadBootstrapper`.

### NSIS installation scope

*(configuration-reference)*

Set `bundle.windows.nsis.installMode` to `"currentUser"`, `"perMachine"`, or `"both"`. The `both` mode always requests administrator access, even if the user chooses the per-user install.

### NSIS hook macros

*(configuration-reference)*

Set `bundle.windows.nsis.installerHooks` to an `.nsh` include defining any of `NSIS_HOOK_PREINSTALL`, `NSIS_HOOK_POSTINSTALL`, `NSIS_HOOK_PREUNINSTALL`, and `NSIS_HOOK_POSTUNINSTALL`. The hooks run around file, registry, and shortcut changes.

```nsis
!macro NSIS_HOOK_PREINSTALL
  MessageBox MB_OK "Starting installation"
!macroend
```

### NSIS downgrade enforcement

*(2026-10-tauri-apps-tauri-release-notes)*

With `bundle.windows.allowDowngrades` set to `false`, the 2.12.3 release blocks downgrades in silent (`/S`), passive (`/P`), and update (`/UPDATE`) modes. The 2.12.5 release extends that check to newer installations made with MSI.

### NSIS custom language string rename

*(2026-10-tauri-apps-tauri-release-notes)*

In 2.12.5, rename `choowHowToInstall` to `chooseHowToInstall` in translations supplied through `bundle.windows.nsis.customLanguageFiles`. A file that defines only the old spelling still works in this release.

### Custom Windows signing commands

*(configuration-reference)*

`bundle.windows.signCommand` replaces `%1` with the binary path. The string form splits at spaces, so use the object form for paths or arguments containing spaces, for example `{"cmd":"C:/Signing Tools/sign.exe","args":["%1"]}`.

### Stable WiX upgrade identity

*(configuration-reference)*

Pin `bundle.windows.wix.upgradeCode` to the GUID used by your existing MSI releases before renaming the product. The default GUID is derived from `productName`, and you can print it for the current name with `tauri inspect wix-upgrade-code`.

### MSI version limits

*(configuration-reference)*

Set `bundle.windows.wix.version` to override the MSI version derived from the app version. Use `major.minor.patch` or `major.minor.patch.build`, with major and minor at most 255 and patch and build at most 65,535.
