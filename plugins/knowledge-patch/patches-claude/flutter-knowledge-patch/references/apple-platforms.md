# Apple platform integration

## Deployment targets and build hosts

### Apple deployment minimums

(3.32-guide)

Flutter 3.32 announces iOS 13 and macOS 10.15 as the minimum deployment targets for the next stable release, up from iOS 12 and macOS 10.14.

(3.47)

Flutter 3.47 raises the minimum deployment targets to iOS 15 and macOS 12.

### Xcode version requirement

(3.44.0)

Flutter requires Xcode 15 or later and recommends Xcode 16 or later. Update build hosts that still use Xcode 14. [Xcode version check](https://github.com/flutter/flutter/pull/180531)

### Native Flutter tools on Apple Silicon

(3.44-guide)

Flutter's macOS command-line tools, including the binaries that communicate with iOS devices, run natively on Apple Silicon. You can install and run Flutter on these Macs without Rosetta.

### ARM64-only macOS builds

(3.47)

Run `flutter config --enable-macos-arm64-only` to opt in to ARM64-only macOS builds. Flutter now warns when building on x64 macOS hosts or targeting both architectures.

## Swift Package Manager

### Swift Package Manager by default

(3.44-guide)

Building or running an iOS or macOS app automatically migrates its Xcode project to Swift Package Manager. Flutter warns and falls back to CocoaPods for plugins that still require it. [SwiftPM migration](https://blog.flutter.dev/saying-goodbye-to-cocoapods-swift-package-manager-is-soon-the-default-in-flutter-645a92714a57)

### SwiftPM dependencies for plugins

(3.44-guide)

If your Flutter plugin adopted SwiftPM during the 2024 pilot, add `FlutterFramework` as a dependency in its `Package.swift`. [SwiftPM for plugin authors](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-plugin-authors)

### SwiftPM package scoring

(3.44)

Packages with Swift Package Manager support now earn additional pub.dev points. [SwiftPM for plugin authors](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-plugin-authors)

### Swift packages for iOS add-to-app

(3.44-guide)

Run `flutter build swift-package` to package a Flutter app or module for integration into an existing iOS project. [iOS add-to-app setup](https://docs.flutter.dev/add-to-app/ios/project-setup)

### Manual SwiftPM integration in Xcode

(apple-platform-migrations)

If automatic migration fails, open `ios/Runner.xcworkspace` or `macos/Runner.xcworkspace` and add `Flutter/ephemeral/Packages/FlutterGeneratedPluginSwiftPackage` from that platform directory as a local package dependency. Add its product to `Runner` under **Frameworks, Libraries, and Embedded Content**. [Manual integration](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers#add-to-a-flutter-app-manually)

For each flavor’s scheme, add a **Build → Pre-actions** run script named **Run Prepare Flutter Framework Script** and set **Provide build settings from** to `Runner`. For a custom target, link the package product to that target and select it as the source of the pre-action’s build settings. [Custom Xcode targets](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers#add-to-a-custom-xcode-target)

On iOS, use this pre-action.

```sh
"$FLUTTER_ROOT/packages/flutter_tools/bin/xcode_backend.sh" prepare
```

On macOS, use this pre-action.

```sh
"$FLUTTER_ROOT"/packages/flutter_tools/bin/macos_assemble.sh prepare
```

### Remove SwiftPM integration

(apple-platform-migrations)

SwiftPM integration requires Flutter 3.24 or later. To undo the Xcode migration, disable SwiftPM, run `flutter clean`, then remove `FlutterGeneratedPluginSwiftPackage` from the project’s **Package Dependencies** and the target’s **Frameworks, Libraries, and Embedded Content**, and delete **Run Prepare Flutter Framework Script** from the scheme’s **Build → Pre-actions**. [Removal steps](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers#how-to-remove-swift-package-manager-integration)

### Regenerate configuration after raising the deployment target

(apple-platform-migrations)

If a SwiftPM plugin requires a higher OS version, increase the app target’s **Minimum Deployments** in Xcode, then regenerate the configuration with `flutter build ios --config-only` or `flutter build macos --config-only` for the affected platform. [Deployment target steps](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers#how-to-use-a-swift-package-manager-flutter-plugin-that-requires-a-higher-os-version)

### CocoaPods diagnostics

(3.44.0)

`flutter doctor` now reports CocoaPods issues as warnings. Builds that need CocoaPods can still fail if it is missing or unusable. [CocoaPods diagnostics](https://github.com/flutter/flutter/pull/184511)

## Scene lifecycle and native hosts

### UIScene migration and launch requirements

(3.38-guide)

Migrate existing iOS apps to `UIScene` before building with the SDK following iOS 26, which requires the scene lifecycle for launch. Use the manual guide or opt in to experimental automatic migration with `flutter config --enable-uiscene-migration`. [App migration](https://docs.flutter.dev/release/breaking-changes/uiscenedelegate#migration-guide-for-flutter-apps)

Plugins that consume application lifecycle events need to adopt scene lifecycle events. Native hosts embedding Flutter can migrate to forward scene events to their Flutter plugins. [Plugin migration](https://docs.flutter.dev/release/breaking-changes/uiscenedelegate#migration-guide-for-flutter-plugins) · [Add-to-app migration](https://docs.flutter.dev/release/breaking-changes/uiscenedelegate#migration-guide-for-adding-flutter-to-existing-app-add-to-app)

(3.41-guide)

Flutter now enables the `UIScene` lifecycle by default. Check custom `AppDelegate` lifecycle code when upgrading an existing iOS runner. [Migration guide](https://docs.flutter.dev/release/breaking-changes/uiscenedelegate)

(3.47)

UIKit apps built with Xcode 27 fail at launch if they still use the legacy app lifecycle. Flutter migrates most projects during the build, while custom native `AppDelegate` code and plugins that rely on the legacy lifecycle require manual migration. [UIScene migration guide](https://docs.flutter.dev/release/breaking-changes/uiscene-lifecycle-ios)

### Read-only iOS scene delegate property

(3.41.0)

`FlutterSceneLifeCycleProvider.sceneLifeCycleDelegate` is now read-only through the protocol. Custom hosts should initialize the delegate in their provider implementation. [Scene lifecycle provider](https://github.com/flutter/flutter/pull/177240)

### Apple plugin view controllers

(3.38.0)

On iOS and macOS, use `FlutterPluginRegistrar.viewController` to access the registrar’s associated view controller. [Registrar view controller](https://github.com/flutter/flutter/pull/174168)

## Signing, device deployment, and templates

### iOS archive signing

(3.32.0)

Building an Xcode archive can now update provisioning and register devices. Flutter can persist the selected provisioning profile in `flutter config` for manual code signing.

### Manual iOS export signing

(3.41.0)

For an iOS project with `CODE_SIGN_STYLE=Manual`, `flutter build ipa` can generate `ExportOptions.plist` automatically for the export. [Manual signing export options](https://github.com/flutter/flutter/pull/177888)

### Xcode 26 physical-device deployment

(3.38-guide)

On physical iOS devices, `flutter run` can use Xcode 26's `devicectl` for install, launch, and debug without opening the Xcode app in most cases. Use `flutter config --no-enable-lldb-debugging` to opt out. [Flutter on the latest iOS](https://docs.flutter.dev/platform-integration/ios/ios-latest)

### Objective-C iOS app template removal

(3.35.0)

Remove `-i objc` from scripts that create iOS apps. The generated iOS app uses Swift. [Objective-C app template removal](https://github.com/flutter/flutter/pull/169547)

## Native text, scrolling, and extensions

### Native iOS paste behavior

(3.32-guide)

iOS fields with standard context-menu actions use the system text-selection menu by default. Users can paste from another app through that menu without a confirmation dialog.

### Single-line text scrolling on iOS

(3.35-guide)

Single-line text fields on iOS now follow native behavior by ignoring user scrolling gestures.

### iOS status bar taps

(3.44.0)

Tapping the iOS status bar scrolls a primary scroll view only if it can be hit-tested. This matters when an app keeps covered scroll views mounted. [Status bar tap behavior](https://github.com/flutter/flutter/pull/182391)

### Custom Control Center toggles on iOS

(release-and-news-catalogs)

Flutter 3.24 supports shipping a custom toggle through an iOS app extension. Users on iOS 18 can add the toggle when customizing Control Center. [iOS app extensions](https://docs.flutter.dev/platform-integration/ios/app-extensions)
