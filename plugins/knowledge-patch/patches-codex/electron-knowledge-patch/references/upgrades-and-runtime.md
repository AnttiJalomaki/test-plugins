# Upgrades and runtime

## Runtime and platform support

### Runtime versions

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

Electron 42 has reached end of support (2026-10-electron-release-notes-1).

### Upgrade target

*Electron 41.0.0.*

When upgrading to Electron 41, install `41.0.2` to pick up the high-priority fixes that followed `41.0.0`.

### Read-only runtime versions

*breaking-changes-part-002.*

In Electron 2.0, `process.versions.electron` and `process.versions.chrome` become read-only.

### Minimum macOS versions

*Electron 38.0.0.*

Electron 38 requires macOS 12 (Monterey) or later.

*breaking-changes.*

Electron 44 requires macOS 13 (Ventura) or later.

### 32-bit binaries and companion artifacts

*Electron 43.0.0.*

Electron 43 is the last series with prebuilt binaries for Windows x86 (`win32-ia32`) and Linux ARM (`linux-armv7l`). Support for those targets ends with Electron 43 in January 2027.

*breaking-changes.*

Starting with Electron 44, releases for Windows x86 and Linux ARMv7 no longer include `chromedriver`, `mksnapshot`, or `ffmpeg`. The Electron headers CDN stops publishing Windows x86 `node.lib` as well.

## Installing and building Electron apps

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

*41.10.5-43.4.1.*

Electron 43.4.1 can complete installation through npm when the OS blocks the native ZIP extractor from loading, for example under Windows Smart App Control.

### Linux ARM download names

*breaking-changes-part-002.*

Starting with Electron 2.0, use `electron-v<version>-linux-armv7l.zip` in scripts that download the Linux ARMv7 build. The duplicate `electron-v<version>-linux-arm.zip` filename was retired.

### C++20 for native add-ons

*breaking-changes-part-001.*

Starting in Electron 33, build native add-ons in C++20 mode. Build images using GCC 9 or earlier may need GCC 10 or later.

### ANGLE packaging

*breaking-changes-part-001.*

Electron 44 statically links ANGLE on all platforms. Remove references to the separate `libEGL` and `libGLESv2` libraries (`.so`, `.dylib`, or `.dll`) from packaging scripts and any steps that used to swap in a different ANGLE build.

### macOS debug-symbol archives

*Electron 40.0.0.*

macOS debug symbols now ship as `dsym.tar.xz` instead of `dsym.zip`. Update symbol download and extraction scripts to expect the new suffix and extract it with an xz-capable tool, for example `tar -xJf dsym.tar.xz`.

### Electron Packager ASAR default

*Electron 39.0.0.*

Electron Packager v19 creates an ASAR archive by default.

### Assets directory

*Electron 38.0.0.*

Use `app.getPath('assets')` to locate the assets directory used by Electron to resolve resources.

### Custom V8 snapshots in the main process

*41.10.5-43.4.1.*

Electron 42.9.3 and 43.4.1 restore main-process support for custom V8 snapshots on macOS arm64, Linux x64, and Windows x64. This applies to `electron-mksnapshot` and the `loadBrowserProcessSpecificV8Snapshot` fuse.

### WebAssembly trap-handler fuse

*Electron 41.0.0.*

Enable the `WasmTrapHandlers` fuse to use V8 trap handlers for WebAssembly.

## ASAR integrity and filesystem access

### Integrity validation and the macOS digest

*Electron 39.0.0.*

ASAR integrity validation is now stable. When enabled, it checks the packaged `app.asar` against its build-time hash at runtime and terminates the app if the hash is missing or mismatched.

*Electron 41.0.0.*

If your macOS app uses ASAR integrity, embed a digest so Electron can validate the integrity metadata at launch. Run this with `@electron/asar` 4.1.0 or later, then re-sign the app.

```bash
asar integrity-digest on /path/to/YourApp.app
```

### Packed file descriptors, directories, and links

*2026-10-electron-release-notes-1.*

In Electron 45, opening a packed file with `fs.open()`, `fs.openSync()`, or `fs.promises.open()` returns an archive-entry descriptor usable by Node's `fs` methods. Raw descriptor consumers such as native add-ons and child-process stdio fail with `EBADF` and need a file outside the archive, while write-mode opens and `fs.fchmod()`, `fs.fchown()`, and `fs.futimes()` fail with `EACCES`.

*2026-10-electron-release-notes-1.*

Electron 45 supports `fs.opendir()` and `fs.readlink()` inside ASAR archives. `fs.createReadStream()`, `fs.copyFile()`, and `fs.cp()` can read packed files directly.

### Downloads from ASAR archives

*41.10.5-43.4.1.*

Electron 42.9.2 and 43.4.1 support downloading files stored inside an ASAR archive, including saving a packaged PDF through the built-in viewer.

## Distributing updates

### Auto-updater feed options

*breaking-changes-part-002.*

Electron 2.0 deprecates `autoUpdater.setFeedURL(url, headers)`. Pass the feed URL and headers in a single options object.

```js
autoUpdater.setFeedURL({ url, headers })
```

### MSIX auto-updates

*Electron 41.0.0.*

`autoUpdater` now supports Windows MSIX packages. An update server can serve MSIX and Squirrel.Mac using essentially the same JSON response format. MSIX support is also available in `39.5.0` and `40.2.0`.

### Resumable macOS updates

*2026-10-electron-release-notes-1.*

In Electron 44.7.0 and 45.0.0, `autoUpdater` streams downloads to disk and resumes interrupted downloads on the next update check. It applies a binary delta when the feed provides one for the currently installed version.
