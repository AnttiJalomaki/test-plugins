# Processes, Diagnostics, and Runtime Behavior

## Renderer and frame diagnostics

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

### Native heap profiling

*Electron 42.0.0.*

`contentTracing` now supports heap profiling, including in Electron 41 updates.

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 45 removes `contentTracing.enableHeapProfiling()`. Pass `nativeHeapProfiling` to `contentTracing.startRecording()` to profile the native heap for the duration of a trace and read the output as Perfetto protobuf.

### Node network inspection

*Electron 37.0.0.*

Electron accepts the Node option `--experimental-network-inspection` to enable network inspection in the Node inspector.

### Node.js inspector network resources

*Electron 43.0.0.*

Electron now accepts the Node.js flag `--experimental-inspector-network-resource` for inspecting network resources.

### Saving files in DevTools

*Attribution: `2026-10-electron-release-notes-2`.*

In Electron 44.10.1 and 45.2.0, DevTools **Save** reuses the chosen file and **Save As** prompts for a destination. On Linux, canceling the save dialog preserves the unsaved state.

## Frame identity and lifecycle

### Frame references in event callbacks

*Attribution: `breaking-changes-part-001`.*

Since Electron 33, read frame-valued properties such as `event.senderFrame` synchronously at the start of the listener. Reading the property after an `await` can return `null` if the sender navigated cross-origin.

### Frame unloading and destruction

*Electron 34.0.0.*

Use `WebFrameMain.detached` to detect a frame that is unloading and `WebFrameMain.isDestroyed()` to check for destruction. During unload, `webFrameMain.fromId(processId, frameId)` no longer returns a frame that belongs to a different process or routing ID.

### Frame tokens

*Electron 38.0.0.*

Replace renderer-side `webFrame.routingId` and `webFrame.findFrameByRoutingId(routingId)` with `webFrame.frameToken` and `webFrame.findFrameByToken(frameToken)`. In the main process, call `webFrameMain.fromFrameToken(processId, frameToken)` to look up the corresponding `WebFrameMain`.

### Isolated world discovery

*Attribution: `2026-10-electron-release-notes-1`.*

In Electron 45, use `webFrame.getIsolatedWorlds()` to discover existing isolated worlds and listen for `isolated-world-created` to discover new ones.

### PDF detection through the frame tree

*Electron 41.0.0.*

Inspect the frame tree to detect PDFs. The PDF viewer now renders in an out-of-process iframe within the existing `WebContents`.

### Browser-side activation for injected scripts

*Attribution: `2026-10-electron-release-notes-1`.*

In Electron 45, `webContents.executeJavaScript(code, true)` grants browser-side user activation, allowing injected code to call APIs that check for that activation.

## Utility processes and child processes

### Utility-process fatal error reports

*Electron 34.0.0.*

Listen for `error` on the utility process to receive diagnostics for V8 fatal errors.

### Utility process unhandled rejections

*Electron 37.0.0.*

An unhandled rejection now emits a warning and leaves the utility process running. Restore exit-on-rejection behavior in the utility process with an `unhandledRejection` handler.

```js
process.on('unhandledRejection', () => {
  process.exit(1);
});
```

### Utility-process exit and output delivery

*Electron 37.0.0.*

`process.exit()` now terminates a utility process synchronously. Pending output from calls such as `console.log()` can be lost at exit.

*Attribution: `2026-09-electron-release-notes`.*

Electron 42.11.9, 43.7.6, and 44.5.0 deliver piped `stdout` and `stderr` data already written by a utility process immediately before it exits.

### Utility process shutdown events

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 42.11.15, 43.8.0, 44.8.0, and 45.0.0 deliver messages sent with `process.parentPort.postMessage()` just before a utility process exits. Electron 43.8.4, 44.10.0, and 45.1.0 emit the utility process `exit` event when the app quits during its launch.

### Child-process memory eviction

*Electron 40.0.0.*

Child-process exit handling can now receive `'memory-eviction'` as the exit reason.

### Child-process launch errors

*Attribution: `2026-09-electron-release-notes`.*

Electron 44.5.0 adds `details.systemErrorCode` to the `app` event `child-process-gone` for launch failures. Read it alongside `details.reason` when logging a failed launch.

### Utility-process login challenges

*Attribution: `breaking-changes-part-001`.*

In Electron 33, utility processes created with `respondToAuthRequestsFromMainProcess: true` can trigger the `app` event `login` with a `null` `webContents` argument. Check it before accessing window-specific state.

### Utility-process network sessions

*Electron 43.0.0.*

`net.request()` can now use Electron sessions from a utility process.

### macOS utility process TCC disclaiming

*Electron 41.0.0.*

Enable TCC disclaiming for a macOS utility process with the `disclaim: true` option to `utilityProcess.fork()`. This is also available in Electron 39 and 40 updates.

### macOS child_process.fork and the RunAsNode fuse

*Attribution: `2026-09-electron-release-notes`.*

In Electron 44.4.0, `child_process.fork()` throws on macOS if the RunAsNode fuse is disabled. Check this combination in packaged apps that launch Node children.

### GTK backend for spawned processes

*Attribution: `2026-09-electron-release-notes`.*

On Linux, Electron 43.7.6 and 44.5.0 keep Electron's `GDK_BACKEND` setting out of spawned processes. Pass an explicit value in the child's environment if it needs a specific GTK backend.

### Local Prompt API provider

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 45 lets apps implement the Prompt API through the `localAIHandler` module in a utility process. [Local AI handler change](https://github.com/electron/electron/pull/50659)

## Crash reporting

### Linux child-process crash reports

*Attribution: `breaking-changes-part-001`.*

From Electron 16, starting the crash reporter on Linux automatically covers child processes. Remove `process.crashReporter.start()` calls in Node child processes to avoid starting an extra reporter.

### Windows Error Reporting helper

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 45 includes `electron_wer.dll` so `crashReporter` can capture `__fastfail` and other crashes that bypass the in-process handler. When packaging a renamed executable such as `MyApp.exe`, ship the helper next to it as `MyApp_wer.dll`.

## System memory and renderer power

### macOS system memory

*Electron 38.0.0.*

On macOS, `process.getSystemMemoryInfo()` now returns `fileBacked` and `purgeable` fields.

### Available memory on Linux

*Attribution: `2026-10-electron-release-notes-1`.*

`process.getSystemMemoryInfo().available` exposes Linux's `MemAvailable` from `/proc/meminfo`. The field is also backported to the 42, 43, and 44 series.

### Renderer wake locks

*Attribution: `2026-10-electron-release-notes-1`.*

In Electron 45, set `webPreferences.disableWakeLocks: true` to disable wake locks for a renderer.
