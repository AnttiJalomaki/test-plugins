# Desktop and embedding

## Threads and native calls

### Desktop platform and UI thread merging

(3.32-guide)

Merge the UI and platform threads to call platform-thread-only native APIs directly through Dart FFI. In `windows/runner/main.cpp`, add this in `wWinMain` after creating the Dart project and before starting the engine.

```cpp
project.set_ui_thread_policy(flutter::UIThreadPolicy::RunOnPlatformThread);
```

On macOS, add this inside the top-level `<dict>` in `macos/Runner/Info.plist`.

```xml
<key>FLTEnableMergedPlatformUIThread</key>
<true/>
```

(3.35.0)

Windows, macOS, and Linux now run Dart on the platform thread by default. Desktop code can call platform-thread-only native APIs directly through Dart FFI with the default runner configuration. [Windows](https://github.com/flutter/flutter/pull/167472) · [macOS](https://github.com/flutter/flutter/pull/166536) · [Linux](https://github.com/flutter/flutter/pull/162671)

### Mandatory mobile thread merging

(3.38-guide)

iOS and Android remove the thread-merging opt-out. Dart execution and the platform thread now share the same thread on both mobile platforms. [Thread merging](https://www.youtube.com/watch?v=miW7vCmQwnw)

### Windows plugin task posting

(3.47)

Windows plugins can use `FlutterEngine::PostPlatformThreadTask` to coordinate background work with the platform thread.

### Runtime engine identity

(3.32.0)

Read `PlatformDispatcher.instance.engineId` from `dart:ui` to identify the engine running the current app instance in a multi-engine host.

## Windows, displays, and content sizing

### Content-sized add-to-app views

(3.41-guide)

Enable `isAutoResizable` on the iOS `FlutterViewController`. On Android, enable content sizing in the manifest and use wrap-content sizing on the `FlutterView` width or height. The root widget must accept unbounded constraints on each content-sized axis. [iOS setup](https://docs.flutter.dev/add-to-app/ios/add-flutter-screen#content-sized-views) · [Android setup](https://docs.flutter.dev/add-to-app/android/add-flutter-view#content-sized-views)

### Experimental desktop windowing

(3.41-guide)

The experimental desktop APIs add popup and tooltip windows, dialog windows on Linux, macOS, and Windows, and support for testing multi-window apps. [Multiple windows example](https://github.com/flutter/flutter/tree/master/examples/multiple_windows)

(3.44-guide)

With main-channel desktop windowing enabled, Material's `showDialog` opens a separate child window where supported. macOS supports popup windows, and Linux can size windows to their content. [Desktop windowing example](https://github.com/flutter/flutter/tree/master/examples/multiple_windows)

(3.47)

Linux and Windows now support popup windows, and the content-sizing API supports regular and dialog windows. Read `windowHandle` on a platform-specific controller to access the native `HWND`, `NSWindow`, or `GtkWindow`. [Linux popups](https://github.com/flutter/flutter/pull/185866) · [Windows popups](https://github.com/flutter/flutter/pull/184516)

### Windows display enumeration

(3.38-guide)

Flutter on Windows now exposes connected displays and their properties, including resolution, refresh rate, and physical size. Code that needs to place windows across monitors can use these details. [Windows display support](https://github.com/flutter/flutter/pull/164460)

## Desktop builds and input

### Windows build toolchain

(3.41.0)

Flutter's Windows build tooling now recognizes Visual Studio 2026. [Visual Studio 2026 support](https://github.com/flutter/flutter/pull/177458)

### Desktop build configuration only

(3.38.0)

Run `flutter build linux --config-only` or `flutter build windows --config-only` to generate the Flutter project build configuration as a separate step. [Desktop configuration flag](https://github.com/flutter/flutter/pull/172239)

### Windows and Linux flavors

(3.47)

Build with `flutter build windows --flavor staging` or `flutter build linux --flavor staging`. Use `flavors` on asset entries in `pubspec.yaml` to bundle them only for the selected flavors. [Desktop flavor changes](https://github.com/flutter/flutter/pull/187034) · [Tooling changes](https://github.com/flutter/flutter/pull/187029)

```yaml
flutter:
  assets:
    - path: assets/staging/logo.png
      flavors:
        - staging
```

### Linux software rendering

(3.35.0)

The Linux embedder now supports software rendering. Use `flutter run -d linux --enable-software-rendering` to exercise that path. [Linux software renderer](https://github.com/flutter/flutter/pull/166307)

### Windows stylus input

(3.44-guide)

Flutter apps on Windows can receive stylus input with pressure and rotation. [Windows pen input](https://github.com/flutter/flutter/pull/165323)

### Linux stylus input

(3.47)

Flutter on Linux now reports stylus pressure and rotation. [Linux stylus support](https://github.com/flutter/flutter/pull/186831)

## Custom devices

### Custom-device configuration

(3.35.0)

Custom-device command templates can interpolate `${buildMode}`, `${icuDataPath}`, and `${engineRevision}`. `flutter attach` can discover an engine already running on a custom device. [Command substitutions](https://github.com/flutter/flutter/pull/164455) · [Attach discovery](https://github.com/flutter/flutter/pull/170635)
