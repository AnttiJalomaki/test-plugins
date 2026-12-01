# Sessions, Networking, and Extensions

## Preload scripts and service workers

### Sandboxed preload polyfills

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 45 removes the `events`, `timers`, and `url` modules and the `Buffer`, `setImmediate`, and `clearImmediate` globals from sandboxed preloads. Bundle polyfills for the APIs the preload uses.

### Session preload registration

*Electron 35.0.0.*

Replace `setPreloads` and `getPreloads` with `registerPreloadScript`, `unregisterPreloadScript`, and `getPreloadScripts` to manage scripts individually. Set `type: 'service-worker'` to target the preload realm of service workers, including Manifest V3 extension workers, and use `ipcRenderer` in the preload with the corresponding worker's `ServiceWorkerMain.ipc` in the main process.

```js
const path = require('node:path');
const { app, session } = require('electron');

app.whenReady().then(() => {
  session.defaultSession.registerPreloadScript({
    type: 'frame',
    id: 'app-preload',
    filePath: path.join(__dirname, 'preload.js'),
  });
});
```

### Session preload filters

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 44.10.0 and 45.1.0 add `matches`, `excludeMatches`, `includeGlobs`, `excludeGlobs`, and `matchOriginAsFallback` to `session.registerPreloadScript()`.

```js
ses.registerPreloadScript({
  type: 'frame',
  filePath: preloadPath,
  matches: ['https://app.example/*'],
  excludeMatches: ['https://app.example/admin/*'],
});
```

### Preloads in embedded extension pages

*Attribution: `2026-10-electron-release-notes-1`.*

In Electron 45, a `chrome-extension://` document gets window and session preload scripts when it is a top-level frame or runs inside the DevTools frontend. Extension frames embedded in ordinary pages follow the `nodeIntegrationInSubFrames` preference.

### Dynamic ESM imports in preloads

*Electron 39.0.0.*

Preload scripts can now use dynamic `import()` with `contextIsolation: false`. This support is also available in updates to Electron 37 and 38.

### Service worker lifecycle and lookup

*Electron 35.0.0.*

Use `session.serviceWorkers.getInfoFromVersionID(versionId)` for worker metadata and `getWorkerFromVersionID(versionId)` for a `ServiceWorkerMain` instance. Listen for `running-status-changed` on `session.serviceWorkers` to track changes and call `startWorkerForScope(scope)` to start a stopped worker.

### Context bridge getter exceptions

*Attribution: `2026-09-electron-release-notes`.*

In Electron 43.5.1 and 44.1.1, a property getter that throws while an object crosses `contextBridge` propagates its exception to the caller. Catch it around the bridge call if the getter can fail.

### Worker Node.js integration inheritance

*Attribution: `41.10.5-43.4.1`.*

In Electron 41.10.6, 42.9.2, and 43.4.1, `<webview>` guests and windows created by `window.open()` inherit `nodeIntegrationInWorker` from the embedder. The embedder's preference now also governs Node.js integration in workers in those guests and windows.

### Worker Node.js integration in subframes

*Attribution: `2026-09-electron-release-notes`.*

In Electron 42.11.3, 43.7.0, and 44.3.0, `nodeIntegrationInWorker` applies only if the creating frame itself has Node.js integration. Subframes that need to create Node-enabled workers also require `nodeIntegrationInSubFrames`.

## Extensions

### Session extension APIs

*Electron 36.0.0.*

Call `loadExtension`, `removeExtension`, `getExtension`, and `getAllExtensions` on `session.extensions`. Subscribe to `extension-loaded`, `extension-unloaded`, and `extension-ready` on the same object. The methods and events on `session` itself are deprecated.

### Chrome extensions on custom schemes

*Electron 42.0.0.*

Set the `allowExtensions` privilege when registering a custom scheme that Chrome extensions need to access.

```js
const { protocol } = require('electron');

protocol.registerSchemesAsPrivileged([
  { scheme: 'myapp', privileges: { allowExtensions: true } },
]);
```

### Extension tab metadata

*Attribution: `2026-09-electron-release-notes`.*

Starting in Electron 42.11.1, 43.5.1, and 44.1.1, `chrome.tabs.query()` exposes a tab's `url` and `title` only to extensions with the `tabs` permission or host access for that tab. Handle missing fields in extensions that can run with limited permissions.

### Extension CSS in fallback frames

*Electron 43.0.0.*

`chrome.scripting.insertCSS()` and `chrome.scripting.removeCSS()` can now affect frames whose URL cannot be matched directly, such as `about:blank` and `data:` frames, when the extension can access the page that created them. Narrow the target, frame IDs, or match patterns if those frames should be excluded.

### Tab-scoped extension network rules

*Attribution: `2026-10-electron-release-notes-1`.*

In Electron 45.1.0, `chrome.webRequest` listeners receive the tab ID for tab requests, and tab-restricted `chrome.declarativeNetRequest` rules can match those requests.

### Extension sync storage

*Attribution: `2026-10-electron-release-notes-2`.*

Electron 45.2.0 supports `chrome.storage.sync` as a separate, device-local storage area for extensions. It uses Chrome's sync storage quotas.

### Managed extension storage

*Attribution: `2026-11-electron-release-notes`.*

Electron 45.3.0 supports `chrome.storage.managed` in extensions. Read it with `await chrome.storage.managed.get(null)`. The storage area is read-only and writes reject.

### DevTools extension startup

*Attribution: `2026-11-electron-release-notes`.*

Electron 44.11.4 and 45.3.3 make `chrome.devtools` available before the extension's `devtools_page` runs.

## Requests, headers, proxies, and downloads

### Web request URL filters

*Electron 35.0.0.*

An empty `WebRequestFilter.urls` array no longer selects every URL. Use the explicit match pattern when a listener should see all URLs.

```js
const filter = { urls: ['<all_urls>'] };
```

### Web request URL exclusions

*Electron 36.0.0.*

Use `excludeUrls` in a `webRequest` filter to skip URLs that would otherwise match `urls`.

```js
const filter = {
  urls: ['https://example.com/*'],
  excludeUrls: ['https://example.com/static/*'],
};
```

### Fetch Metadata headers on net requests

*Attribution: `breaking-changes-part-001`.*

In Electron 44, `net.request()` rejects `Sec-Fetch-Dest` values of `document`, `frame`, `iframe`, and `fencedframe` unless the request also sets `Sec-Fetch-Mode: navigate`.

### Host resolver switch

*Electron 39.0.0.*

Replace the deprecated Chromium switch `--host-rules` with `--host-resolver-rules`.

### Request routing around custom protocol handlers

*Electron 40.0.0.*

Set `bypassCustomProtocolHandlers: true` in the `net.request` options to skip custom protocol handlers for that request. This option is also available in Electron 38 and 39 updates.

```js
const request = net.request({
  url: 'https://example.com/',
  bypassCustomProtocolHandlers: true,
});
request.end();
```

### Request and download initiators

*Attribution: `2026-09-electron-release-notes`.*

Electron 43.7.0 and 44.4.0 expose `initiatorOrigin` on `webRequest` details and protocol handler requests. Get a download's initiator with `DownloadItem.getInitiatorOrigin()` and read the new trailing `frame` argument on the session's `will-download` and `preconnect` events.

```js
ses.on('will-download', (_event, item, _contents, frame) => {
  console.log(item.getInitiatorOrigin(), frame?.url);
});
```

### Response headers in net.fetch

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 44.7.0 and 45.0.0 preserve multiple `Set-Cookie` headers in `net.fetch()` responses and handle non-ASCII response headers without the previous uncatchable `TypeError`.

### Upload stream errors in net.fetch

*Attribution: `2026-11-electron-release-notes`.*

In Electron 44.11.0 and 45.3.0, an upload stream error rejects the `net.fetch()` promise. Handle it by awaiting the request inside a `try` block with a `catch` handler.

### Request header removal during redirects

*Attribution: `2026-11-electron-release-notes`.*

In Electron 44.11.5, header removals made in `webRequest.onBeforeSendHeaders` take effect on redirected requests. [Electron 45 backport](https://github.com/electron/electron/pull/55922)

### Session proxies after a network service restart

*Attribution: `2026-11-electron-release-notes`.*

Electron 44.11.5 retains the configuration applied through `session.setProxy()` when the network service restarts, including when the app was launched with proxy command-line switches. [Electron 45 backport](https://github.com/electron/electron/pull/55810)

### Download directory default

*Electron 43.0.0.*

File downloads now open in the user's Downloads directory by default. If that directory is missing, Electron uses the user's home directory.

## Custom protocols

### Custom protocol URLs on Windows

*Attribution: `breaking-changes-part-001`.*

From Electron 33, Windows paths embedded in custom URLs, such as `other://C:\myapp\index.html`, break in legacy `registerFileProtocol()` and in `baseURLForDataURL`. Use a URL such as `other://app/index.html` and map its pathname to a local file inside `protocol.handle()`, returning `net.fetch(pathToFileURL(localPath).href)`.

### Privileged protocol scheme validation

*Attribution: `2026-09-electron-release-notes`.*

Electron 44.4.0 validates names passed to `protocol.registerSchemesAsPrivileged()`. Use a bare RFC 3986 scheme such as `my-app`, starting with an ASCII letter and continuing with letters, digits, `+`, `-`, or `.`.

### Protocol response sessions

*Electron 37.0.0.*

`ProtocolResponse.session` no longer accepts `null` to create an isolated session. To preserve that behavior, pass a session created with `session.fromPartition(randomUUID())`, using `randomUUID` from `node:crypto`.

### Opaque responses from legacy protocol handlers

*Attribution: `41.10.5-43.4.1`.*

In Electron 41.10.6, 42.9.2, and 43.4.1, `registerFileProtocol()` and `registerHttpProtocol()` return opaque responses to cross-origin `no-cors` fetches, matching `protocol.handle()`. Use a CORS-enabled request and response if the renderer needs to read the body.

### Directory-backed custom protocols

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 44.6.0 and 45.0.0 add experimental `protocol.registerSource()` to serve a custom scheme directly from directories on disk. In 44.10.0 and 45.1.0, these schemes follow the same fetch rules as `protocol.handle()` schemes. [API change](https://github.com/electron/electron/pull/54521)

### Local and custom-scheme requests from Web Workers

*Attribution: `2026-11-electron-release-notes`.*

In Electron 44.11.5, non-network requests from Web Workers, including `file://` and custom schemes, go through applicable `protocol.handle()` and `webRequest` handlers. [Electron 45 backport](https://github.com/electron/electron/pull/55826)

### Linux protocol handler information

*Electron 43.0.0.*

`app.getApplicationInfoForProtocol(url)` now works on Linux to look up information about the default app for a URL's protocol.

## Authentication and certificate trust

### Client certificates for non-window requests

*Attribution: `breaking-changes-part-001`.*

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

### WebSocket authentication

*Electron 41.0.0.*

Handle WebSocket authentication challenges in the `webContents` `login` event. This is also available in Electron 39 and 40 updates.

### TLS trust for revoked RSA intermediates

*Attribution: `2026-11-electron-release-notes`.*

Electron 44.11.2 and 45.3.1 reject certificate chains through the revoked RSA intermediates identified in the trust change. Serve a chain through a trusted intermediate if your endpoint uses an affected certificate. [Certificate trust change](https://github.com/electron/electron/pull/55743)

## Storage, cookies, and compression dictionaries

### Storage quota migration

*Electron 36.0.0.*

Drop the deprecated quota selector from `session.clearStorageData()` calls. The `syncable` quota type was removed, leaving `temporary` as the only type.

*Electron 42.0.0.*

`session.clearStorageData()` no longer accepts the `quotas` option.

### WebSQL directory cleanup

*Attribution: `breaking-changes-part-001`.*

Electron 32 deletes the `databases` subdirectory of `app.getPath('userData')` on first run. If the app stores its own data there, move it before launching under the newer version.

### Storage Access API opt-in

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 45 disables `document.requestStorageAccessFor()` by default. To restore it temporarily, set `webPreferences.enableBlinkFeatures` to `'RequestStorageAccessFor'`.

### File System API grants

*Electron 39.0.0.*

File System API grant status can now persist within a session. This support is also available in updates to Electron 37 and 38.

*Attribution: `2026-09-electron-release-notes`.*

In Electron 42.11.3, 43.7.0, and 44.3.0, permission requests and the `file-system-access-restricted` event use the requesting document. Grants reset when the origin's last page closes, and in-memory sessions support write access.

### Cookie change causes

*Electron 41.0.0.*

Update handlers for the cookies `changed` event to recognize these `cause` values.

- `inserted` for a new cookie.
- `explicit` for deletion.
- `inserted-no-change-overwrite` for an identical cookie with the same name, domain, path, value, and attributes.
- `inserted-no-value-change-overwrite` for an overwrite that updates attributes, such as expiration, while keeping the value.

### Cookie persistence on quit

*Attribution: `2026-11-electron-release-notes`.*

Electron 45.3.2 saves cookies eligible for disk persistence even when they are set shortly before the app quits.

### Session shared compression dictionaries

*Electron 34.0.0.*

Use `session.getSharedDictionaryUsageInfo()` to inspect overall usage and `session.getSharedDictionaryInfo(options)` to inspect dictionaries for an isolation key. Clear the session’s Brotli and Zstandard shared dictionaries with `session.clearSharedDictionaryCache()`, or clear one isolation key with `session.clearSharedDictionaryCacheForIsolationKey(options)`.
