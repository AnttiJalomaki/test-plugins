# Notifications, Security, and Packaging

## Packaging, ASAR, and updates

### ANGLE packaging

*Attribution: `breaking-changes-part-001`.*

Electron 44 statically links ANGLE on all platforms. Remove references to the separate `libEGL` and `libGLESv2` libraries (`.so`, `.dylib`, or `.dll`) from packaging scripts and any steps that used to swap in a different ANGLE build.

### Electron Packager ASAR default

*Electron 39.0.0.*

Electron Packager v19 creates an ASAR archive by default.

### Stable ASAR integrity

*Electron 39.0.0.*

ASAR integrity validation is now stable. When enabled, it checks the packaged `app.asar` against its build-time hash at runtime and terminates the app if the hash is missing or mismatched.

### macOS ASAR integrity digest

*Electron 41.0.0.*

If your macOS app uses ASAR integrity, embed a digest so Electron can validate the integrity metadata at launch. Run this with `@electron/asar` 4.1.0 or later, then re-sign the app.

```bash
asar integrity-digest on /path/to/YourApp.app
```

### ASAR file descriptors

*Attribution: `2026-10-electron-release-notes-1`.*

In Electron 45, opening a packed file with `fs.open()`, `fs.openSync()`, or `fs.promises.open()` returns an archive-entry descriptor usable by Node's `fs` methods. Raw descriptor consumers such as native add-ons and child-process stdio fail with `EBADF` and need a file outside the archive, while write-mode opens and `fs.fchmod()`, `fs.fchown()`, and `fs.futimes()` fail with `EACCES`.

### ASAR directory and link operations

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 45 supports `fs.opendir()` and `fs.readlink()` inside ASAR archives. `fs.createReadStream()`, `fs.copyFile()`, and `fs.cp()` can read packed files directly.

### Downloads from ASAR archives

*Attribution: `41.10.5-43.4.1`.*

Electron 42.9.2 and 43.4.1 support downloading files stored inside an ASAR archive, including saving a packaged PDF through the built-in viewer.

### Auto-updater feed options

*Attribution: `breaking-changes-part-002`.*

Electron 2.0 deprecates `autoUpdater.setFeedURL(url, headers)`. Pass the feed URL and headers in a single options object.

```js
autoUpdater.setFeedURL({ url, headers })
```

### MSIX auto-updates

*Electron 41.0.0.*

`autoUpdater` now supports Windows MSIX packages. An update server can serve MSIX and Squirrel.Mac using essentially the same JSON response format. MSIX support is also available in `39.5.0` and `40.2.0`.

### Resumable macOS updates

*Attribution: `2026-10-electron-release-notes-1`.*

In Electron 44.7.0 and 45.0.0, `autoUpdater` streams downloads to disk and resumes interrupted downloads on the next update check. It applies a binary delta when the feed provides one for the currently installed version.

## Notifications

### macOS notification signing

*Electron 42.0.0.*

The switch to `UNNotification` requires a code-signed app to display notifications on macOS. A notification from an unsigned app emits `failed` on its `Notification` instance.

### macOS notification history and grouping

*Electron 42.0.0.*

Call `Notification.getHistory()` to retrieve notification history. Pass `id` and `groupId` to the `Notification` constructor to assign a custom identifier and group notifications in Notification Center.

### macOS delivered notification removal

*Electron 43.0.0.*

On macOS, use `Notification.remove()` to remove one delivered notification from Notification Center, `Notification.removeGroup()` to remove a group, or `Notification.removeAll()` to clear the app's delivered notifications.

### Windows notification options

*Electron 42.0.0.*

Set `id`, `groupId`, and `groupTitle` on Windows notifications to identify and group them. The `urgency` option now also applies on Windows and is available in updates to Electron 41.

### Windows notification dismissal reason

*Electron 41.0.0.*

Read the `reason` property on a Windows `Notification` dismissal event to determine why the notification closed. This is also available in Electron 40 updates.

### Windows notification actions

*Electron 41.0.0.*

Windows notifications support buttons, select dropdowns, and replies. These actions are also available in Electron 40 updates.

### Windows notification activation

*Electron 42.0.0.*

Register `Notification.handleActivation(callback)` to receive notification clicks, replies, and action-button activations on Windows, including when a notification launches the app.

### Linux notification actions

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 44.8.0 and 45.0.0 support `Notification` action buttons on Linux. Use the `actions` option and listen for the `action` event.

## Permissions, device access, and secure storage

### Permission checks without a WebContents

*Attribution: `breaking-changes-part-001`.*

Since Electron 13, the first argument to a `session.setPermissionCheckHandler()` callback can be `null`. Use the callback's `requestingOrigin` and, when needed, the `embeddingOrigin` or `securityOrigin` in the details object to make permission decisions.

### Device permission checks

*Attribution: `breaking-changes-part-001`.*

In Electron 20, the `session.setDevicePermissionHandler()` callback receives the requesting `origin` in the details object in place of a `WebFrameMain`. Base device permission decisions on that origin.

### HID and USB subframe permission checks

*Attribution: `2026-09-electron-release-notes`.*

In Electron 42.11.3, 43.7.0, and 44.3.0, `session.setPermissionCheckHandler()` receives the subframe's requesting origin and the owning `WebContents` for `hid` and `usb` checks.

### Programmatic paste permission

*Electron 35.0.0.*

Permission handling now applies to `document.execCommand('paste')`. This is also available in 34.1.0.

### Frame attribution for permission requests

*Attribution: `2026-09-electron-release-notes`.*

Electron 42.11.3, 43.7.0, and 44.3.0 attribute pending `openExternal` requests to the original frame's origin even if the frame has gone away. `pointerLock` and `keyboardLock` report the requesting frame, and `document.execCommand('paste')` requires user activation in the calling frame. A follow-up in 42.11.9, 43.7.6, and 44.5.0 corrects attribution for additional `pointerLock` requests from iframes.

### WebUSB and Web Serial blocklists

*Electron 37.0.0.*

WebUSB and Web Serial now enforce Chromium's device blocklists. The corresponding startup flags are `--disable-usb-blocklist` and `--disable-serial-blocklist`.

### HID device collections

*Electron 37.0.0.*

Electron exposes `HIDDevice.collections` so apps can inspect a device's HID collections.

### WebUSB device configurations

*Electron 39.0.0.*

Use `USBDevice.configurations` to enumerate the configurations supported by a WebUSB device.

### macOS geolocation switch

*Electron 41.0.0.*

Launch a macOS app with `--disable-geolocation` to disable location services for that app.

### Touch ID for WebAuthn

*Electron 42.0.0.*

On macOS, supply your app's keychain access group to `app.configureWebAuthn({ touchID: { keychainAccessGroup } })` to enable Touch ID as a WebAuthn platform authenticator. The session emits `select-webauthn-account` for discoverable-credential selection. This is also available in Electron 41 updates.

### iCloud Keychain passkeys

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 45 extends `app.configureWebAuthn()` on macOS to enable iCloud Keychain passkeys. Once enabled, `navigator.credentials.create()` and `navigator.credentials.get()` show the native passkey UI. [WebAuthn change](https://github.com/electron/electron/pull/51563)

### Asynchronous safe storage migration

*Electron 42.0.0.*

Use the new asynchronous `safeStorage` APIs to access additional storage backends.

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 45 deprecates `safeStorage.isEncryptionAvailable()`, `encryptString()`, and `decryptString()` ahead of their removal in 46. Use `isAsyncEncryptionAvailable()`, `encryptStringAsync()`, and `decryptStringAsync()` from the same module, including `decryptStringAsync()` for existing ciphertext.

## Content protection

### Content protection in Windows remote sessions

*Attribution: `2026-09-electron-release-notes`.*

In Electron 44.5.0, `win.setContentProtection(true)` also takes effect in Windows remote sessions.

### Content protection during picture-in-picture transitions

*Attribution: `2026-11-electron-release-notes`.*

In Electron 44.11.5, content protection keeps protected windows out of screen captures during picture-in-picture state changes. [Electron 45 change](https://github.com/electron/electron/pull/54612)
