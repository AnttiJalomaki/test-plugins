# Upgrades and Runtime

## Platform requirements and upgrade targets

### macOS minimum versions

*Electron 38.0.0.*

Electron 38 requires macOS 12 (Monterey) or later.

*Attribution: `breaking-changes`.*

Electron 44 requires macOS 13 (Ventura) or later.

### 32-bit binaries and companion artifacts

*Electron 43.0.0.*

Electron 43 is the last series with prebuilt binaries for Windows x86 (`win32-ia32`) and Linux ARM (`linux-armv7l`). Support for those targets ends with Electron 43 in January 2027.

*Attribution: `breaking-changes`.*

Starting with Electron 44, releases for Windows x86 and Linux ARMv7 no longer include `chromedriver`, `mksnapshot`, or `ffmpeg`. The Electron headers CDN stops publishing Windows x86 `node.lib` as well.

### Upgrade target

*Electron 41.0.0.*

When upgrading to Electron 41, install `41.0.2` to pick up the high-priority fixes that followed `41.0.0`.

## Installing and downloading Electron

### Electron binary installation

*Electron 42.0.0.*

The npm package downloads its binary into `node_modules` the first time its CLI runs, for example through `npx electron`. Package installation supports `--ignore-scripts`, and `ELECTRON_SKIP_BINARY_DOWNLOAD` has been removed. To fetch the binary during setup, run the installer explicitly.

```sh
npm install --save-dev --ignore-scripts electron
npx install-electron
```

Set `ELECTRON_INSTALL_PLATFORM` and `ELECTRON_INSTALL_ARCH` when downloading a binary for a different target.

```sh
ELECTRON_INSTALL_PLATFORM=win32 ELECTRON_INSTALL_ARCH=arm64 npx install-electron
```

### Proxy support during Yarn installation

*Electron 43.0.0.*

Using a proxy is now supported when installing Electron with `yarn install`.

### Binary installation when native ZIP extraction is blocked

*Attribution: `41.10.5-43.4.1`.*

Electron 43.4.1 can complete installation through npm when the OS blocks the native ZIP extractor from loading, for example under Windows Smart App Control.

### Linux ARM download names

*Attribution: `breaking-changes-part-002`.*

Starting with Electron 2.0, use `electron-v<version>-linux-armv7l.zip` in scripts that download the Linux ARMv7 build. The duplicate `electron-v<version>-linux-arm.zip` filename was retired.

### macOS debug-symbol archives

*Electron 40.0.0.*

macOS debug symbols now ship as `dsym.tar.xz` instead of `dsym.zip`. Update symbol download and extraction scripts to expect the new suffix and extract it with an xz-capable tool, for example `tar -xJf dsym.tar.xz`.

## Native builds and runtime configuration

### C++20 for native add-ons

*Attribution: `breaking-changes-part-001`.*

Starting in Electron 33, build native add-ons in C++20 mode. Build images using GCC 9 or earlier may need GCC 10 or later.

### Custom V8 snapshots in the main process

*Attribution: `41.10.5-43.4.1`.*

Electron 42.9.3 and 43.4.1 restore main-process support for custom V8 snapshots on macOS arm64, Linux x64, and Windows x64. This applies to `electron-mksnapshot` and the `loadBrowserProcessSpecificV8Snapshot` fuse.

### WebAssembly trap-handler fuse

*Electron 41.0.0.*

Enable the `WasmTrapHandlers` fuse to use V8 trap handlers for WebAssembly.

### Assets directory

*Electron 38.0.0.*

Use `app.getPath('assets')` to locate the assets directory used by Electron to resolve resources.

### Command-line case handling

*Electron 36.0.0.*

`app.commandLine` lowercases switches and arguments. Read app-specific arguments from `process.argv` to preserve their original case. Switches added through `app.commandLine` stay in the main process.

### Disable Node's global navigator

*Electron 37.0.0.*

Electron accepts the Node flag `--no-experimental-global-navigator` to disable Node's global `navigator`.

### Node.js TypeScript transformation

*Electron 41.0.0.*

Electron accepts the Node.js `--experimental-transform-types` flag to transform TypeScript constructs that require JavaScript output.

### Read-only runtime versions

*Attribution: `breaking-changes-part-002`.*

In Electron 2.0, `process.versions.electron` and `process.versions.chrome` become read-only.

## Embedded runtime versions

| Electron | Chromium | Node.js | V8 |
| --- | --- | --- | --- |
| 34.0.0 | `132.0.6834.83` | `20.18.1` | `13.2` |
| 35.0.0 | `134.0.6998.44` | `22.14.0` | `13.5` |
| 36.0.0 | `136.0.7103.48` | `22.14.0` | `13.6` |
| 37.0.0 | `138.0.7204.35` | `22.16.0` | `13.8` |
| 38.0.0 | `140.0.7339.41` | `22.18.0` | `14.0` |
| 39.0.0 | `142.0.7444.52` | `22.20.0` | `14.2` |
| 40.0.0 | `144.0.7559.60` | `24.11.1` | `14.4` |
| 41.0.0 | `146.0.7680.65` | `24.14.0` | `14.6` |
| 42.0.0 | `148.0.7778.96` | `24.15.0` | `14.8` |
| 43.0.0 | `150.0.7871.46` | `24.17.0` | `15.0` |
| 45.0.0 | `156.0.8078.48` | `24.22.0` | `15.6` |

Electron 42 has reached end of support. (Attribution: `2026-10-electron-release-notes-1`.)
