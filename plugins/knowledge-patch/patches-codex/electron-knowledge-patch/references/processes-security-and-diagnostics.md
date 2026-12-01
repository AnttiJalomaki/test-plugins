# Processes, security, and diagnostics

## Permission decisions and requesting frames

### Permission checks without a WebContents

*breaking-changes-part-001.*

Since Electron 13, the first argument to a `session.setPermissionCheckHandler()` callback can be `null`. Use the callback's `requestingOrigin` and, when needed, the `embeddingOrigin` or `securityOrigin` in the details object to make permission decisions.

### Device permission origins and subframes

*breaking-changes-part-001.*

In Electron 20, the `session.setDevicePermissionHandler()` callback receives the requesting `origin` in the details object in place of a `WebFrameMain`. Base device permission decisions on that origin.

*2026-09-electron-release-notes.*

In Electron 42.11.3, 43.7.0, and 44.3.0, `session.setPermissionCheckHandler()` receives the subframe's requesting origin and the owning `WebContents` for `hid` and `usb` checks.

### Paste permission and frame attribution

*Electron 35.0.0.*

Permission handling now applies to `document.execCommand('paste')`. This is also available in 34.1.0.

*2026-09-electron-release-notes.*

Electron 42.11.3, 43.7.0, and 44.3.0 attribute pending `openExternal` requests to the original frame's origin even if the frame has gone away. `pointerLock` and `keyboardLock` report the requesting frame, and `document.execCommand('paste')` requires user activation in the calling frame. A follow-up in 42.11.9, 43.7.6, and 44.5.0 corrects attribution for additional `pointerLock` requests from iframes.

### Display capture permissions

*2026-10-electron-release-notes-1.*

In Electron 45, screen, window, and tab capture requests arrive at `session.setPermissionRequestHandler()` as `display-capture`. Update handlers that only allow `media` to handle `display-capture` for permitted screen sharing.

### File System API grant lifecycle

*Electron 39.0.0.*

File System API grant status can now persist within a session. This support is also available in updates to Electron 37 and 38.

*2026-09-electron-release-notes.*

In Electron 42.11.3, 43.7.0, and 44.3.0, permission requests and the `file-system-access-restricted` event use the requesting document. Grants reset when the origin's last page closes, and in-memory sessions support write access.

### Webview popup policy for modifier-clicks

*2026-09-electron-release-notes.*

In Electron 42.11.3, 43.7.0, and 44.3.0, modifier-clicks that open a new window require `allowpopups` on the `<webview>`. Allowed popup navigations use the clicking document as the initiator.

## Sandboxing, Node integration, and the context bridge

### Opened-window sandbox inheritance and boundaries

*41.10.5-43.4.1.*

In Electron 41.10.6, 42.9.2, and 43.4.1, a window opened by a sandboxed top-level frame inherits the opener's sandbox restrictions.

*2026-10-electron-release-notes-1.*

In Electron 45, a `window.open()` child with a different sandbox setting runs in its own renderer process and loses its opener relationship. To preserve that relationship when the opener is deliberately unsandboxed, set `overrideBrowserWindowOptions.webPreferences.sandbox: false` in its `setWindowOpenHandler()` result.

### Worker Node.js integration inheritance and subframes

*41.10.5-43.4.1.*

In Electron 41.10.6, 42.9.2, and 43.4.1, `<webview>` guests and windows created by `window.open()` inherit `nodeIntegrationInWorker` from the embedder. The embedder's preference now also governs Node.js integration in workers in those guests and windows.

*2026-09-electron-release-notes.*

In Electron 42.11.3, 43.7.0, and 44.3.0, `nodeIntegrationInWorker` applies only if the creating frame itself has Node.js integration. Subframes that need to create Node-enabled workers also require `nodeIntegrationInSubFrames`.

### Context bridge getter exceptions

*2026-09-electron-release-notes.*

In Electron 43.5.1 and 44.1.1, a property getter that throws while an object crosses `contextBridge` propagates its exception to the caller. Catch it around the bridge call if the getter can fail.

### Browser-side activation for injected scripts

*2026-10-electron-release-notes-1.*

In Electron 45, `webContents.executeJavaScript(code, true)` grants browser-side user activation, allowing injected code to call APIs that check for that activation.

## Frame identity and lifecycle

### Frame references in event callbacks

*breaking-changes-part-001.*

Since Electron 33, read frame-valued properties such as `event.senderFrame` synchronously at the start of the listener. Reading the property after an `await` can return `null` if the sender navigated cross-origin.

### Frame unloading and destruction

*Electron 34.0.0.*

Use `WebFrameMain.detached` to detect a frame that is unloading and `WebFrameMain.isDestroyed()` to check for destruction. During unload, `webFrameMain.fromId(processId, frameId)` no longer returns a frame that belongs to a different process or routing ID.

### Frame tokens

*Electron 38.0.0.*

Replace renderer-side `webFrame.routingId` and `webFrame.findFrameByRoutingId(routingId)` with `webFrame.frameToken` and `webFrame.findFrameByToken(frameToken)`. In the main process, call `webFrameMain.fromFrameToken(processId, frameToken)` to look up the corresponding `WebFrameMain`.

### Isolated world discovery

*2026-10-electron-release-notes-1.*

In Electron 45, use `webFrame.getIsolatedWorlds()` to discover existing isolated worlds and listen for `isolated-world-created` to discover new ones.

## Authentication, certificates, and encrypted storage

### Client certificates for non-window requests

*breaking-changes-part-001.*

In Electron 44, the `app` event `select-client-certificate` also handles `net` requests and utility processes started with `respondToAuthRequestsFromMainProcess: true`, with `webContents` set to `null`. Electron now uses the first matching platform certificate by default, so call `event.preventDefault()` and then `callback()` with no argument to continue without a certificate.

```js
const { app } = require('electron')

app.on('select-client-certificate', (event, webContents, _url, _certificates, callback) => {
  if (webContents === null) {
    event.preventDefault()
    callback()
  }
})
```

### Utility-process login challenges

*breaking-changes-part-001.*

In Electron 33, utility processes created with `respondToAuthRequestsFromMainProcess: true` can trigger the `app` event `login` with a `null` `webContents` argument. Check it before accessing window-specific state.

### WebSocket authentication

*Electron 41.0.0.*

Handle WebSocket authentication challenges in the `webContents` `login` event. This is also available in Electron 39 and 40 updates.

### WebAuthn platform authenticators on macOS

*Electron 42.0.0.*

On macOS, supply your app's keychain access group to `app.configureWebAuthn({ touchID: { keychainAccessGroup } })` to enable Touch ID as a WebAuthn platform authenticator. The session emits `select-webauthn-account` for discoverable-credential selection. This is also available in Electron 41 updates.

*2026-10-electron-release-notes-1.*

Electron 45 extends `app.configureWebAuthn()` on macOS to enable iCloud Keychain passkeys. Once enabled, `navigator.credentials.create()` and `navigator.credentials.get()` show the native passkey UI. [WebAuthn change](https://github.com/electron/electron/pull/51563)

### macOS geolocation switch

*Electron 41.0.0.*

Launch a macOS app with `--disable-geolocation` to disable location services for that app.

### TLS trust for revoked RSA intermediates

*2026-11-electron-release-notes.*

Electron 44.11.2 and 45.3.1 reject certificate chains through the revoked RSA intermediates identified in the trust change. Serve a chain through a trusted intermediate if your endpoint uses an affected certificate. [Certificate trust change](https://github.com/electron/electron/pull/55743)

### Asynchronous safe storage and synchronous API deprecation

*Electron 42.0.0.*

Use the new asynchronous `safeStorage` APIs to access additional storage backends.

*2026-10-electron-release-notes-1.*

Electron 45 deprecates `safeStorage.isEncryptionAvailable()`, `encryptString()`, and `decryptString()` ahead of their removal in 46. Use `isAsyncEncryptionAvailable()`, `encryptStringAsync()`, and `decryptStringAsync()` from the same module, including `decryptStringAsync()` for existing ciphertext.

## Utility processes and child processes

### Utility process unhandled rejections

*Electron 37.0.0.*

An unhandled rejection now emits a warning and leaves the utility process running. Restore exit-on-rejection behavior in the utility process with an `unhandledRejection` handler.

```js
process.on('unhandledRejection', () => {
  process.exit(1);
});
```

### Utility-process exit, output, and messages

*Electron 37.0.0.*

`process.exit()` now terminates a utility process synchronously. Pending output from calls such as `console.log()` can be lost at exit.

*2026-09-electron-release-notes.*

Electron 42.11.9, 43.7.6, and 44.5.0 deliver piped `stdout` and `stderr` data already written by a utility process immediately before it exits.

*2026-10-electron-release-notes-1.*

Electron 42.11.15, 43.8.0, 44.8.0, and 45.0.0 deliver messages sent with `process.parentPort.postMessage()` just before a utility process exits. Electron 43.8.4, 44.10.0, and 45.1.0 emit the utility process `exit` event when the app quits during its launch.

### Utility-process fatal error reports

*Electron 34.0.0.*

Listen for `error` on the utility process to receive diagnostics for V8 fatal errors.

### Child-process memory eviction

*Electron 40.0.0.*

Child-process exit handling can now receive `'memory-eviction'` as the exit reason.

### Child-process launch errors

*2026-09-electron-release-notes.*

Electron 44.5.0 adds `details.systemErrorCode` to the `app` event `child-process-gone` for launch failures. Read it alongside `details.reason` when logging a failed launch.

### macOS utility process TCC disclaiming

*Electron 41.0.0.*

Enable TCC disclaiming for a macOS utility process with the `disclaim: true` option to `utilityProcess.fork()`. This is also available in Electron 39 and 40 updates.

### macOS child_process.fork and the RunAsNode fuse

*2026-09-electron-release-notes.*

In Electron 44.4.0, `child_process.fork()` throws on macOS if the RunAsNode fuse is disabled. Check this combination in packaged apps that launch Node children.

### Utility-process network sessions

*Electron 43.0.0.*

`net.request()` can now use Electron sessions from a utility process.

### Local Prompt API provider

*2026-10-electron-release-notes-1.*

Electron 45 lets apps implement the Prompt API through the `localAIHandler` module in a utility process. [Local AI handler change](https://github.com/electron/electron/pull/50659)

## Crash reports, tracing, and debugging

### JavaScript stacks from hung renderers

*Electron 34.0.0.*

Call `webContents.mainFrame.collectJavaScriptCallStack()` when the renderer emits `unresponsive` to diagnose long-running JavaScript. Enable the Chromium feature at startup and serve the target document with the `Document-Policy: include-js-call-stacks-in-crash-reports` response header.

```js
const { app } = require('electron');

app.commandLine.appendSwitch(
  'enable-features',
  'DocumentPolicyIncludeJSCallStacksInCrashReports',
);

app.on('web-contents-created', (_, contents) => {
  contents.on('unresponsive', async () => {
    const stack = await contents.mainFrame.collectJavaScriptCallStack();
    console.log(stack);
  });
});
```

### Renderer out-of-memory diagnostics

*Electron 42.0.0.*

Electron can now capture JavaScript stack traces when a renderer runs out of memory.

### Console message event

*Electron 35.0.0.*

Read console details from the `console-message` event object, including the originating `frame` and `lineNumber`. The `level` field is now a string with values `info`, `warning`, `error`, and `debug`.

```js
webContents.on('console-message', ({ level, message, lineNumber, sourceId, frame }) => {
  console.log(level, message, lineNumber, sourceId, frame);
});
```

### Plugin crash event removed

*Electron 38.0.0.*

`webContents` no longer emits `plugin-crashed`.

### Long animation frame script attribution

*Electron 41.0.0.*

Launch with `--enable-features=AlwaysLogLOAFURL` to enable script attribution for `long-animation-frame` entries. This is also available in Electron 39 and 40 updates.

### Heap profiling in traces

*Electron 42.0.0.*

`contentTracing` now supports heap profiling, including in Electron 41 updates.

*2026-10-electron-release-notes-1.*

Electron 45 removes `contentTracing.enableHeapProfiling()`. Pass `nativeHeapProfiling` to `contentTracing.startRecording()` to profile the native heap for the duration of a trace and read the output as Perfetto protobuf.

### Linux child-process crash reports

*breaking-changes-part-001.*

From Electron 16, starting the crash reporter on Linux automatically covers child processes. Remove `process.crashReporter.start()` calls in Node child processes to avoid starting an extra reporter.

### Windows Error Reporting helper

*2026-10-electron-release-notes-1.*

Electron 45 includes `electron_wer.dll` so `crashReporter` can capture `__fastfail` and other crashes that bypass the in-process handler. When packaging a renamed executable such as `MyApp.exe`, ship the helper next to it as `MyApp_wer.dll`.

### Saving files in DevTools

*2026-10-electron-release-notes-2.*

In Electron 44.10.1 and 45.2.0, DevTools **Save** reuses the chosen file and **Save As** prompts for a destination. On Linux, canceling the save dialog preserves the unsaved state.

## Runtime switches, memory, and wake locks

### Command-line case handling

*Electron 36.0.0.*

`app.commandLine` lowercases switches and arguments. Read app-specific arguments from `process.argv` to preserve their original case. Switches added through `app.commandLine` stay in the main process.

### Disable Node's global navigator

*Electron 37.0.0.*

Electron accepts the Node flag `--no-experimental-global-navigator` to disable Node's global `navigator`.

### Node inspector network options

*Electron 37.0.0.*

Electron accepts the Node option `--experimental-network-inspection` to enable network inspection in the Node inspector.

*Electron 43.0.0.*

Electron now accepts the Node.js flag `--experimental-inspector-network-resource` for inspecting network resources.

### Node.js TypeScript transformation

*Electron 41.0.0.*

Electron accepts the Node.js `--experimental-transform-types` flag to transform TypeScript constructs that require JavaScript output.

### System memory fields

*Electron 38.0.0.*

On macOS, `process.getSystemMemoryInfo()` now returns `fileBacked` and `purgeable` fields.

*2026-10-electron-release-notes-1.*

`process.getSystemMemoryInfo().available` exposes Linux's `MemAvailable` from `/proc/meminfo`. The field is also backported to the 42, 43, and 44 series.

### Renderer wake locks

*2026-10-electron-release-notes-1.*

In Electron 45, set `webPreferences.disableWakeLocks: true` to disable wake locks for a renderer.
