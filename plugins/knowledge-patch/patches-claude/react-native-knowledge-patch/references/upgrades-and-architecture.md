# Upgrades and architecture

## Build requirements and release upgrades

### Build-tool versions

*Source batch: `0.77-0.81`.*

0.81 requires Node.js 20.19.4 or newer and Xcode 16.1 or newer for iOS builds. React Native builds against Kotlin 2.0.21 in 0.77 and 2.1.20 in 0.80.

### Build-tool requirements

*Source batch: `0.82-0.85`.*

0.82 upgrades the Android Gradle wrapper to 9.0.0. 0.84 requires Node.js 22.11 or later, and 0.85 supports the 20.x line from 20.19.4, the 22.x line and 24 or later.

### React and Metro versions

*Source batch: `2026-10-react-react-native-release-notes`.*

React Native 0.88.0 integrates React 19.3.0 and raises the minimum Metro version to 0.87.1.

### Skipped patch release

*Source batch: `0.86.2`.*

React Native 0.86.1 was never published because of a Maven issue. Upgrade directly from 0.86.0 to 0.86.2.

## iOS core builds and legacy interoperability

### Experimental precompiled iOS builds

*Source batch: `0.77-0.81`.*

In 0.80, set `RCT_USE_RN_DEP=1` during pod installation to use prebuilt third-party dependencies. To also use prebuilt React Native core in 0.81, run the following command and use source builds when you need to step into core code.

```sh
RCT_USE_RN_DEP=1 RCT_USE_PREBUILT_RNCORE=1 bundle exec pod install
```

For the 0.81 release's Xcode 26 beta workaround, set `SWIFT_ENABLE_EXPLICIT_MODULES=NO` in the Xcode project.

### Precompiled iOS core by default

*Source batch: `0.82-0.85`.*

Starting in 0.84, `pod install` uses the prebuilt React Native core `.xcframework` by default. Run `RCT_USE_PREBUILT_RNCORE=0 bundle exec pod install` to build core from source.

### Debugging precompiled iOS core

*Source batch: `0.82-0.85`.*

From 0.83, refresh the CocoaPods cache, deintegrate the pods, and reinstall with `RCT_SYMBOLICATE_PREBUILT_FRAMEWORKS=1` and both prebuilt-build flags enabled. After stopping at a breakpoint, load the matching device or simulator `React.framework.dSYM` from `Pods/React-Core-prebuilt/React.xcframework` with LLDB's `add-dsym <path-to-dSYM>`. [Release instructions](https://reactnative.dev/blog/2025/12/10/react-native-0.83#experimental---debug-your-precompiled-binaries-on-ios)

### Compiling out Legacy Architecture code on iOS

*Source batch: `0.82-0.85`.*

0.83 introduces `RCT_REMOVE_LEGACY_ARCH=1` for source builds during `bundle exec pod install`. In 0.84, iOS builds omit this code by default and retain the interoperability layer. To restore the compiled code for a native dependency, install pods with `RCT_USE_PREBUILT_RNCORE=0 RCT_REMOVE_LEGACY_ARCH=0`.

### iOS legacy interoperability switches

*Source batch: `2026-10-react-react-native-release-notes`.*

CocoaPods and SwiftPM builds can set `RCT_REMOVE_LEGACY_MODULE_INTEROP` and `RCT_REMOVE_LEGACY_COMPONENT_INTEROP` to opt out of the corresponding legacy layers. Both flags default to off, and enabling both removes `RCTGetModuleClasses`, `RCTRegisterModule` and static module registration.

### iOS prebuilt headers

*Source batch: `2026-10-react-react-native-release-notes`.*

The prebuilt `ReactNativeHeaders` artifact now contains the core React Native headers. Use `ReactNativeDependenciesHeaders.xcframework` for third-party headers when integrating the prebuilt artifacts directly, or get them through the `ReactNativeDependencies` pod.

## JavaScript engines and symbolication

### JavaScriptCore engine migration

*Source batch: `0.77-0.81`.*

The separately released `@react-native-community/javascriptcore` package is available starting with 0.79 and becomes required for JavaScriptCore apps in 0.81, when built-in JavaScriptCore is removed. [Installation guide](https://github.com/react-native-community/javascriptcore#installation)

### iOS third-party JavaScriptCore builds

*Source batch: `0.86.0`.*

Pod installation skips Hermes pods when `USE_THIRD_PARTY_JSC` is enabled.

### Experimental Hermes V1 opt-in

*Source batch: `0.82-0.85`.*

With source builds in 0.82 and 0.83, override `hermes-compiler` to `250829098.0.1` and `250829098.0.4` respectively using npm `overrides` or Yarn `resolutions`. On Android set `hermesV1Enabled=true` in `android/gradle.properties` and use the React Native source build. On iOS use `RCT_HERMES_V1_ENABLED=1 bundle exec pod install` with precompiled core disabled. [`0.83` Gradle setup](https://reactnative.dev/blog/2025/12/10/react-native-0.83#experimental---hermes-v1)

### Hermes V1 opt-out in 0.84

*Source batch: `0.82-0.85`.*

With Hermes V1 now the default, pin `hermes-compiler` to `0.15.0` to use the previous Hermes release. On Android set `hermesV1Enabled=false` and build React Native from source. On iOS use `RCT_HERMES_V1_ENABLED=0 RCT_USE_PREBUILT_RNCORE=0 bundle exec pod install`.

### Hermes V1 version

*Source batch: `0.86.2`.*

React Native 0.86.2 ships Hermes V1 `250829098.0.16`. For native crash symbolication, use the Hermes V1 dSYM for the matching Debug or Release build.

### Hermes iOS symbolication

*Source batch: `2026-10-react-react-native-release-notes`.*

Use the Hermes V1 dSYM for `260318099.0.4` with React Native 0.88.0 and `260318099.0.5` with 0.88.1. Select the Debug or Release archive that matches the app build. [0.88.0 assets](https://github.com/react/react-native/releases/tag/v0.88.0) · [0.88.1 assets](https://github.com/react/react-native/releases/tag/v0.88.1)

## iOS app lifecycle and embedding

### iOS dependency provider

*Source batch: `0.77-0.81`.*

The 0.77 Community Template defaults to `AppDelegate.swift`. When upgrading an Objective-C++ app delegate, import `<ReactAppDependencyProvider/RCTAppDependencyProvider.h>` and set `self.dependencyProvider = [RCTAppDependencyProvider new];` before calling the superclass launch method.

### iOS embedding from a view controller

*Source batch: `0.77-0.81`.*

In 0.78, a view controller can retain an `RCTReactNativeFactory` and its `RCTDefaultReactNativeFactoryDelegate` subclass to host React Native directly. Have the delegate supply the JavaScript bundle through `sourceURL(for:)` and `bundleURL()`, then initialize the controller's view with the name registered in `AppRegistry`.

```swift
let factory = RCTReactNativeFactory(delegate: reactNativeDelegate)
view = factory.rootViewFactory.view(withModuleName: "MyApp")
```

### iOS scene lifecycle

*Source batch: `2026-10-react-react-native-release-notes`.*

React Native supports the `SceneDelegate` lifecycle on iOS. [Lifecycle support](https://github.com/react/react-native/commit/7bfe32fd331449270eafc5f0d71bade125097d59) · [Example app migrations](https://github.com/react/react-native/commit/609bdddabf9bfd87f6056a6f96eef52c9ee99266)

## SwiftPM integration

### SwiftPM deployment target

*Source batch: `2026-10-react-react-native-release-notes`.*

Generated SwiftPM manifests use the app's `IPHONEOS_DEPLOYMENT_TARGET`, so a dependency with a higher minimum iOS version can be autolinked when the app targets that version.

### SwiftPM build settings

*Source batch: `2026-10-react-react-native-release-notes`.*

In 0.88.1, `spm add` and `spm update` write build settings to `ReactNativeSPM/ReactNativeSPM.xcconfig` and build scripts to `ReactNativeSPM/Scripts/`. In a custom xcconfig beside that directory, add `#include "ReactNativeSPM/ReactNativeSPM.xcconfig"`, and add `$(inherited)` to target settings that override React Native's values.

### SwiftPM scheme upgrade

*Source batch: `2026-10-react-react-native-release-notes`.*

Run `npx react-native spm update` once after upgrading an existing SwiftPM project to 0.88.1 to regenerate the scheme's Sync SPM Autolinking pre-action.
