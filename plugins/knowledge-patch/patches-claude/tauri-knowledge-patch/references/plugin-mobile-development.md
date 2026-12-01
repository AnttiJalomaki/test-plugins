# Plugin and Mobile Development

## Plugin setup and configuration

### Plugin scaffolding

*(plugin-development)*

Run `plugin new` with `--android` and/or `--ios` to generate the native library projects. Add `--no-api` to skip the npm package and keep the Rust API.

```sh
npx @tauri-apps/cli plugin new example --android --ios --no-api
```

### Plugin setup and compatibility

*(2.0.0-migration)*

Plugin setup closures now take a second argument of type `PluginApi`. Official plugin major versions track the Tauri major, and individual plugins can introduce API breaks in a minor release.

### Typed plugin configuration

*(plugin-development)*

Set the app's `plugins.example` object in `tauri.conf.json`, for example `{"plugins":{"example":{"timeout":30}}}`. Use `tauri::plugin::Builder::<R, Config>::new("example")` with a Serde `Deserialize` type and read it from `api.config()` in setup. Use `Option<Config>` as the builder's configuration type to allow the object to be absent.

### Plugin navigation hook

*(plugin-development)*

A plugin can veto webview navigation with `tauri::plugin::Builder::on_navigation`. For example, `.on_navigation(|_, url| url.scheme() != "forbidden")` cancels requests to the `forbidden` scheme.

## Command permissions and typed scopes

### Generated plugin command permissions

*(plugin-development)*

Register the Rust command with the plugin builder's `.invoke_handler(tauri::generate_handler![commands::ping])`. The plugin crate's `build.rs` below generates `allow-ping` and `deny-ping`. Grant `example:allow-ping` in the app capability to enable `invoke('plugin:example|ping')`.

```rust
const COMMANDS: &[&str] = &["ping"];

fn main() {
    tauri_plugin::Builder::new(COMMANDS).build();
}
```

### Plugin default permission set

*(plugin-development)*

Define the plugin's `[default]` set in a TOML file under its `permissions/` directory. A consumer grants this set with `example:default` in an app capability.

```toml
[default]
description = "Allows pinging the example plugin."
permissions = ["allow-ping"]
```

### Typed scopes and schema generation

*(plugin-development)*

Inject `tauri::ipc::CommandScope<'_, Entry>` or `tauri::ipc::GlobalScope<'_, Entry>` into a Rust command and read its rules with `.allows()` and `.denies()`. To publish the scope shape to consumers, derive `schemars::JsonSchema` for `Entry` in `src/scope.rs` and add `schemars = "0.8"` to both dependencies and build dependencies.

```rust
#[path = "src/scope.rs"]
mod scope;

fn main() {
    tauri_plugin::Builder::new(&["ping"])
        .global_scope_schema(schemars::schema_for!(scope::Entry))
        .build();
}
```

## Native commands, configuration, and events

### Native mobile plugin calls

*(2.0.0-migration)*

Expose Kotlin methods to the frontend with `@Command` on Android and implement a `Plugin` subclass in Swift on iOS. A Rust command can also invoke the native plugin code.

### Native configuration and lifecycle

*(plugin-development)*

In Android's `load(webView: WebView)`, read typed config with `getConfig(Config::class.java)` and mark `Config` with `@InvokeArg`. In iOS's `load(webview: WKWebView)`, use `try parseConfig(Config.self)` with a `Decodable` type.

On Android, override `onNewIntent(intent: Intent)` to handle a deep link or notification intent when an existing activity is relaunched.

### Native command arguments and results

*(plugin-development)*

Use the native method name in `PluginHandle::run_mobile_plugin`, serialize the request fields with their native names, and deserialize the response in Rust. On Android, decode the payload with `invoke.parseArgs(OpenArgs::class.java)` and mark both `OpenArgs` and nested argument classes with `@InvokeArg`. On iOS, expose the method as `@objc func openCamera(_ invoke: Invoke) throws` and call `try invoke.parseArgs(OpenArgs.self)` with `Decodable` types, including for nested objects.

```rust
let photo: Photo = handle.run_mobile_plugin("openCamera", request)?;
```

For Kotlin `suspend` work, launch it from a custom coroutine scope inside the command method.

### Native permission requests

*(plugin-development)*

On Android, declare groups in `@TauriPlugin(permissions = [...])` using entries such as `Permission(strings = [Manifest.permission.POST_NOTIFICATIONS], alias = "postNotification")` to get `checkPermissions` and `requestPermissions` commands. On iOS, implement those methods and resolve a map from permission aliases to state strings.

```ts
import { invoke, type PermissionState } from '@tauri-apps/api/core';

const { postNotification } = await invoke<{ postNotification: PermissionState }>(
  'plugin:example|checkPermissions',
);
if (postNotification.startsWith('prompt')) {
  await invoke('plugin:example|requestPermissions', { permissions: ['postNotification'] });
}
```

### Native plugin events

*(plugin-development)*

Emit a plugin event with `trigger("camera", payload)` on Android using a `JSObject`, or with `trigger("camera", data: ["open": true])` on iOS. Subscribe by plugin and event name using `addPluginListener` from `@tauri-apps/api/core`.

```js
import { addPluginListener } from '@tauri-apps/api/core';

const listener = await addPluginListener('example', 'camera', ({ open }) => {
  console.log(open);
});
```

### Android plugin response serialization

*(2026-09-tauri-apps-tauri-release-notes)*

`Invoke.resolveObject` and other values serialized through the Android plugin JSON mapper now send `JSObject` and `JSArray` as ordinary JSON objects and arrays. Remove frontend unwrapping of `nameValuePairs` or `values` that was added for the old serialization.

## Mobile plugin call contexts and lifetimes

### Mobile plugin calls with a webview context

*(2026-11-tauri-apps-tauri-release-notes)*

Use `PluginHandle::run_mobile_plugin_with_webview` or `run_mobile_plugin_with_webview_async` to set `invoke.isContextual` and supply the calling webview's host through `invoke.viewController` on iOS or `invoke.activity` on Android. Use `Invoke.presentingViewController()` or `Plugin.presentingActivity(invoke)` to resolve the presentation host. These helpers return `nil` or `null` if the contextual host is gone. For calls without a webview context, iOS uses the most recently registered webview's controller and Android uses the activity that created the plugin.

A contextual call fails with `ORIGIN_UNAVAILABLE` if its webview disappears before native dispatch. On Android, contextual `startActivityForResult` and `startIntentSenderForResult` launch from the calling activity, return `RESULT_PENDING` if a request of the same kind is already pending for it, and return `ORIGIN_UNAVAILABLE` if the activity is destroyed before the result arrives.

### Late responses from mobile plugins

*(2026-10-tauri-apps-tauri-release-notes)*

Starting in 2.12.4, `PluginHandle::run_mobile_plugin` and `PluginHandle::run_mobile_plugin_async` discard responses on Android and iOS when the caller has stopped waiting. This includes responses that arrive after a timeout cancels the Rust async call.

### Calling Rust while the mobile webview is suspended

*(plugin-development)*

On Android, load the app's `cdylib` with `System.loadLibrary("app_lib")` and call it through JNI, for example by exporting `Java_com_example_ExamplePlugin_refreshState` as `extern "system"` for the Kotlin method `com.example.ExamplePlugin.refreshState`. On iOS, use a Swift declaration with `@_silgen_name("refresh_state")` and a matching unmangled Rust `extern "C"` export.

## Android activities and navigation

### Attaching a window to an Android activity

*(2026-11-tauri-apps-tauri-release-notes)*

Handle `RunEvent::ActivityRequested` when Android creates an activity with no attached window, such as a relaunch while a foreground service keeps the process alive. Pass the event's `activity_id` to `WebviewWindowBuilder::activity_id` or `WindowBuilder::activity_id` to attach the new window.

### Android activity lifecycle events

*(2026-09-tauri-apps-tauri-release-notes)*

`WindowEvent::Resumed` and `WindowEvent::Suspended` are now delivered only to the window for the matching activity.

### Android back navigation

*(2026-11-tauri-apps-tauri-release-notes)*

Tauri handles Android's Back action only while the webview has back history or a `back-button` listener is registered. Android handles Back itself when neither condition holds, enabling predictive back-to-home on Android 16. Plugins can track history changes with `Plugin.onWebViewHistoryChanged`.

### HTTPS app hostname on Android

*(2026-11-tauri-apps-tauri-release-notes)*

Set `app.androidTauriProtocolHostname`, for example `{"app":{"androidTauriProtocolHostname":"app.example.com"}}`, to serve the Android app at `https://app.example.com` for autofill credential association through Digital Asset Links. For other custom protocols, use `useHttpsScheme` to choose their URL scheme.

## Native build requirements

### Android Gradle and Kotlin upgrades

*(2026-09-tauri-apps-tauri-release-notes)*

Tauri 2.12 requires Gradle 8.13 or newer. For an older wrapper, delete `src-tauri/gen/android/gradle/wrapper/gradle-wrapper.properties` and rerun `tauri android init`. The 2.12 template uses Gradle 9.6.1, Android Gradle Plugin 9.3.1, and Kotlin 2.2. Migrate custom Gradle scripts from `kotlinOptions` to `compilerOptions` before using Kotlin 2.3 or later.

### Android plugin consumer ProGuard rules

*(2026-09-tauri-apps-tauri-release-notes)*

In a plugin's `build.gradle.kts`, remove the generated `buildTypes.release` block that uses `proguardFiles` and rename `proguard-rules.pro` to `consumer-rules.pro`. The updated template uses `consumerProguardFiles("consumer-rules.pro")` to pass those rules to the consuming app.

### Android 16 KB page alignment

*(plugin-development)*

NDK 28 or later normally produces 16 KB–aligned binaries. For older NDKs or an unaligned ARM64 Rust library, add this linker flag in `.cargo/config.toml`.

```toml
[target.aarch64-linux-android]
rustflags = ["-C", "link-arg=-Wl,-z,max-page-size=16384"]
```

### Swift entry points called from Rust

*(2026-10-tauri-apps-tauri-release-notes)*

Declare Swift `@_cdecl` functions called from Rust as `public` so Xcode 27 release builds keep their symbols available to the linker. The 2.12.3 iOS API and plugin templates use this visibility.

```swift
@_cdecl("example_plugin_entry")
public func examplePluginEntry() {}
```

## Mobile development servers

### iOS development server access

*(2026-10-tauri-apps-tauri-release-notes)*

Run `tauri ios dev --host` when the iOS app cannot reach the development server at `localhost`. The 2.12.4 CLI points to this flag in its connection error.

### Encoded paths in mobile development

*(2026-11-tauri-apps-tauri-release-notes)*

The 2.12.6 mobile development proxy forwards the original percent-encoded URL path to the development server.

### Android 17 development servers

*(2026-11-tauri-apps-tauri-release-notes)*

For `tauri android dev` on physical Android 17 devices, debug builds declare `ACCESS_LOCAL_NETWORK` and the CLI grants it so the app can reach the development server.
