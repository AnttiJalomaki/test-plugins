# Core Plugins

## Dialogs

### Dialog permission aliases

*(core-plugins)*

Use `dialog:allow-message` and `dialog:deny-message` to control message, ask, and confirm dialogs. The dedicated ask and confirm permissions are deprecated aliases scheduled for removal in v3.

### File picker callbacks and mobile support

*(core-plugins)*

On Android and iOS the dialog plugin supports file selection, while folder selection is desktop-only. In Rust, import `tauri_plugin_dialog::DialogExt` and use `app.dialog().file().pick_file(callback)` for a nonblocking picker or `blocking_pick_file()` to wait for the result, with `None` on dismissal.

## Filesystem access and operations

### Filesystem default access

*(core-plugins)*

`fs:default` permits recursive reads in AppConfig, AppData, AppLocalData, AppCache, and AppLog and lets the app create those base directories with `mkdir`. Grant `fs:allow-appdata-write-recursive` for writes under AppData, and account for the default deny rule protecting the Windows webview data folder at `$APPLOCALDATA/EBWebView`.

### Mobile filesystem setup

*(core-plugins)*

For Android external-storage directories, declare `android.permission.READ_EXTERNAL_STORAGE` and `android.permission.WRITE_EXTERNAL_STORAGE` in the generated Android manifest. On iOS, add `src-tauri/gen/apple/PrivacyInfo.xcprivacy` with an entry in `NSPrivacyAccessedAPITypes` whose `NSPrivacyAccessedAPIType` is `NSPrivacyAccessedAPICategoryFileTimestamp` and whose `NSPrivacyAccessedAPITypeReasons` array includes `C617.1`.

### Copy and rename base directories

*(core-plugins)*

For relative paths passed to `copyFile` or `rename`, set the source and destination bases separately using `fromPathBaseDir` and `toPathBaseDir`. For example, `await copyFile('notes.txt', 'notes.bak', { fromPathBaseDir: BaseDirectory.AppData, toPathBaseDir: BaseDirectory.Temp })` copies from app data into the temporary directory.

### Streaming text files

*(core-plugins)*

Await `readTextFileLines()` from `@tauri-apps/plugin-fs` and consume the returned async iterable to process large text files line by line.

```javascript
import { BaseDirectory, readTextFileLines } from '@tauri-apps/plugin-fs';

for await (const line of await readTextFileLines('app.log', { baseDir: BaseDirectory.AppLog })) {
  console.log(line);
}
```

### Filesystem watchers

*(core-plugins)*

Use `watch(path, callback, { baseDir, delayMs: 500 })` from `@tauri-apps/plugin-fs` to debounce filesystem events, or `watchImmediate(path, callback, { baseDir })` for immediate delivery. Set `recursive: true` to watch descendants of a directory.

## HTTP requests

### HTTP fetch URL grants

*(core-plugins)*

`http:default` grants the commands that implement the plugin's JavaScript `fetch`, with an empty URL allowlist. Extend it in the capability's `permissions` array with `{ "url": "..." }` entries for allowed patterns and optional exclusions.

```json
{
  "identifier": "http:default",
  "allow": [{ "url": "https://*.example.com" }],
  "deny": [{ "url": "https://private.example.com" }]
}
```

## Stores

### Store migration and shared instances

*(core-plugins)*

Migrate constructor-based JavaScript code to `await load('settings.json', options)` or `new LazyStore('settings.json')` for first-access loading, and use `StoreExt::store()` and `set()` with `serde_json::Value` in place of Rust's `with_store` and `insert`. JavaScript and Rust share the loaded store for a path, so later loads ignore new options.

### Store autosave

*(core-plugins)*

Set `autoSave` to a debounce interval in milliseconds, which defaults to 100, or to `false` to disable debounced saves. With autosave disabled, a graceful exit still saves changes, and `await store.save()` writes them immediately.

## Updater signing and artifacts

### Updater signing inputs

*(core-plugins)*

Put the generated public key contents in `plugins.updater.pubkey` for mandatory signature verification. Supply the private key contents or path as `TAURI_SIGNING_PRIVATE_KEY` in the build process environment outside `.env`, and set `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` if needed.

### Legacy updater artifacts

*(configuration-reference)*

Set `bundle.createUpdaterArtifacts` to `"v1Compatible"` to generate the legacy zipped updater artifacts. Use `true` for standard updater artifacts and their signatures.

### Native updater artifacts

*(core-plugins)*

For v2 releases, publish the regular `.AppImage` on Linux, `.app.tar.gz` on macOS, or the regular NSIS `.exe` or MSI `.msi` on Windows. Use the contents of the corresponding `.sig` file as the feed's `signature` value.

## Updater feeds and installation

### Updater endpoint routing

*(core-plugins)*

Production updater URLs use HTTPS by default, and an endpoint's 2xx response stops fallback to later URLs. In `plugins.updater.endpoints`, a template like `https://updates.example.com/{{target}}/{{arch}}/{{current_version}}` substitutes the OS name (`linux`, `windows`, or `darwin`), architecture, and running version.

### Updater response formats

*(core-plugins)*

In a static feed, put `version` at the root and put `url` and `signature` under each `platforms` key such as `darwin-aarch64`, since the updater validates every listed platform before comparing versions. A dynamic endpoint returns `204 No Content` for no update or `200 OK` with top-level `version`, `url`, and `signature`.

### Runtime updater overrides

*(core-plugins)*

For per-check release channels or signing keys, Rust's `UpdaterExt::updater_builder()` accepts `endpoints(...)` and `pubkey(...)` before `build()?.check().await?`. To select a build flavor, JavaScript accepts `check({ target: 'macos-universal' })`, and the Rust updater builder accepts `.target("macos-universal")`.

### Updater downgrade comparison

*(core-plugins)*

The updater accepts only newer versions by default. For a rollback feed, allow any different version with `.version_comparator(|current, release| release.version != current)` on the Rust updater builder before checking for updates.

### Windows updater installation

*(core-plugins)*

Set `plugins.updater.windows.installMode` to `"passive"` for the default unattended progress window, `"basicUi"` for interactive UI, or `"quiet"` for silent installation, which requires a per-user install or an already elevated app. The updater exits the Windows app before installation, so register cleanup through the Rust updater builder's `.on_before_exit(...)` hook.
