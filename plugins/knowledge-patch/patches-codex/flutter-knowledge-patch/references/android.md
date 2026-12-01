# Android platform integration

## SDKs, architectures, and build tools

### Android project defaults and validation

(3.32.0)

New Android project templates use Kotlin 2.1.0 and Gradle 8.12, and the tooling warns when the Android Gradle Plugin version is below 8.3. Flutter also validates the app's minimum SDK, so set `minSdk = flutter.minSdkVersion` in `android/app/build.gradle.kts` to adopt the SDK's supported minimum.

### Android SDK and build-tool minimums

(3.35-guide)

`flutter.minSdkVersion` is now API 24 (Android 7). Raise any hard-coded `minSdk` to at least 24. The 3.35 upgrade guidance sets the build-tool floor at Gradle 8.7.0, Android Gradle Plugin 8.6.0, and Java 17.

### Android 32-bit x86 deprecation and tooling removal

(3.35-guide)

Switch older 32-bit x86 emulators to x86_64 or ARM images. Flutter deprecates Android x86 while continuing to support x86_64 and 32-bit ARM.

(3.35.0)

The Flutter tool now rejects 32-bit x86 Android targets as unsupported. Remove `android-x86` from scripted target lists. [Tooling removal](https://github.com/flutter/flutter/pull/169884) · [Device reporting](https://github.com/flutter/flutter/pull/170282)

### Android target SDK 36

(3.35.0)

Apps using `flutter.targetSdkVersion` now target Android 16 (API 36). On Android 16 devices, the new target enforces edge-to-edge layout and can cause `SystemChrome.setPreferredOrientations` to be ignored on large displays. [Target SDK default](https://github.com/flutter/flutter/pull/168577) · [Edge-to-edge opt-out](https://github.com/flutter/flutter/pull/170816) · [Orientation restrictions](https://github.com/flutter/flutter/pull/171089)

### Android 17 large-screen layouts

(breaking-change-guides)

Android 17 ignores orientation and resizability restrictions on large screens. Make layouts adapt to rotation and window resizing on those devices. [Android large-screen behavior](https://docs.flutter.dev/release/breaking-changes/android-large-screens-restrictions-ignored)

### Android native page-size support

(3.38-guide)

Flutter's default Android NDK moves to r28 for 16 KB native library alignment. Review hard-coded NDK versions when preparing apps that target Android 15 or later for Google Play's 16 KB page-size requirement. [Android page sizes](https://developer.android.com/guide/practices/page-sizes)

### Android build-tool compatibility

(3.38-guide)

Flutter 3.38 CI tested Java 17, Kotlin Gradle Plugin 2.2.20, Android Gradle Plugin 8.11.1, and Gradle 8.14 together. AGP 8.11.1 requires Gradle 8.13 or later, and `flutter.compileSdkVersion` supplies API 36. [Flutter 3.38 Android dependency updates](https://blog.flutter.dev/whats-new-in-flutter-3-38-3f7b258f7228)

### Android Gradle Plugin compatibility

(3.41-guide)

Defer AGP 9 upgrades for Android plugin projects and Flutter apps that use plugins. Newly generated Flutter plugin projects use the Kotlin DSL for their Gradle files. [AGP 9 guidance](https://docs.flutter.dev/release/breaking-changes/migrate-to-agp-9) · [Compatibility issue](https://github.com/flutter/flutter/issues/181383)

### Built-in Kotlin in Android Gradle Plugin 9

(3.44-guide)

Remove the separate Kotlin Gradle plugin from Android app and plugin build files when migrating to AGP 9's built-in Kotlin. Migrate dependencies that still apply it before switching the app, and set `environment.flutter: '>=3.44.0'` in the pubspec of a migrated Flutter plugin. Flutter's compatibility support for the separate Kotlin plugin is temporary. [App migration](https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-app-developers) · [Plugin migration](https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-plugin-authors)

### Kotlin Gradle Plugin minimum

(3.44.0)

When using the separate Kotlin Gradle Plugin, use version 2.0.0 or later. Flutter's Android tooling treats lower versions as a build error. [Kotlin Gradle Plugin version check](https://github.com/flutter/flutter/pull/184385)

### Verified Android build tools

(3.47)

Flutter 3.47 verifies Java 17 with Kotlin Gradle Plugin 2.4.0, Android Gradle Plugin 9.1.0, and Gradle 9.3.1. AGP 9.1.0 requires Gradle 9.3.1 or later.

### Jetifier in Android templates

(3.38.0)

New Android projects omit the `android.enableJetifier` setting. Update any dependencies that still require Jetifier when adopting the new template. [Android template change](https://github.com/flutter/flutter/pull/173431)

## Build outputs and launch flags

### Preserving product-flavor and build-type ABI filters

(3.41.0)

Set `disable-abi-filtering=true` in `android/gradle.properties` to preserve the `abiFilters` configured by Android product flavors. [Product-flavor ABI filters](https://github.com/flutter/flutter/pull/177753)

(3.44-guide)

Flutter now puts its default ABI filters in `defaultConfig`. AGP 9 merges those filters with more specific settings, so set the Gradle property `disable-abi-filtering=true` when a build type supplies its own `abiFilters`. [Android build settings](https://docs.flutter.dev/deployment/flavors#add-unique-build-settings)

### Android app library symbols

(3.44.0)

Android builds now keep symbols in `libapp.so` by default, which changes what symbolication and packaging scripts receive. [Android symbol stripping default](https://github.com/flutter/flutter/pull/181275)

### Command-line flags for prebuilt Android release binaries

(flutter-flutter-breaking-changes-current)

An upcoming change restricts the flags accepted by prebuilt Android release binaries. Check launch scripts that pass flags to these binaries against the migration guide. [Android release flag restrictions](https://docs.flutter.dev/release/breaking-changes/restrict-command-line-flags-prebuilt-android-release-binaries)

## Renderer selection

### Android renderer and Vulkan fallback by SDK version

(3.29.0)

On Android devices without a working Vulkan driver, Flutter 3.29 automatically uses Impeller with OpenGLES. Android emulators and devices affected by the MediaTek/PowerVR Vulkan disablement also use the OpenGLES backend.

(3.32-guide)

Starting in Flutter 3.29.3, Android API 28 and below use Skia, while API 29 and above default to Impeller. Where Impeller is active, devices with MediaTek chips below API 31, PowerVR GPUs older than CXT, and Samsung XClipse GPUs without Vulkan 1.3 use OpenGLES.

(flutter-impeller-docs-current)

The Flutter 3.47.2 documentation specifies that Android devices without Vulkan support automatically fall back to the legacy OpenGL renderer. [Android Impeller support](https://docs.flutter.dev/perf/impeller#android)

### Android Impeller opt-out

(3.38.0)

The Android opt-out via `--no-enable-impeller` is deprecated. [Impeller opt-out deprecation](https://github.com/flutter/flutter/pull/173375)

## Native views and device integration

### Hybrid Composition++ for Android platform views

(3.44-guide)

Run `flutter run --enable-hcpp` to test Hybrid Composition++ with existing Android platform views, including views backed by `SurfaceView`. To opt in through `AndroidManifest.xml`, add the metadata below. HCPP requires compatible Android API and hardware support. [Platform view requirements](https://docs.flutter.dev/platform-integration/android/platform-views#hcpp)

```xml
<meta-data android:name="io.flutter.embedding.android.EnableHcpp"
           android:value="true" />
```

### Android display corner radii

(3.44-guide)

Read `MediaQuery.of(context).displayCornerRadii` to lay out content around the rounded corners of an Android display. [Display corner radii](https://main-api.flutter.dev/flutter/widgets/MediaQueryData/displayCornerRadii.html)

### Android screen-share protection

(3.35-guide)

Wrap sensitive UI in `SensitiveContent` to obscure the entire app screen during media projection on Android API 35 and later. [Sensitive content guide](https://docs.flutter.dev/platform-integration/android/sensitive-content)

### Android predictive back in fragment hosts

(3.44.0)

Android predictive back now works with `FlutterFragment` and `FlutterFragmentActivity`, extending support to apps that embed Flutter in a fragment. [Predictive back for fragments](https://github.com/flutter/flutter/pull/181124)
