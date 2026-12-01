# Native Modules and Integration

## iOS scene integration

### UIKit scene life cycle (SDK 58; 2026-10-expo-release-notes)

Expo apps now use the UIKit scene life cycle so they launch on iOS 27. If you customize `AppDelegate.swift`, migrate it for the changed delivery of app delegate callbacks. [Scene life cycle migration](https://expo.fyi/ios-scene-lifecycle)

### Scene-aware geometry and popovers (SDK 58; 2026-10-expo-release-notes)

Replace reads of `UIScreen.main` geometry in native modules with the scene-aware helpers in `expo-modules-core`. Use `SceneGeometry.anchorPopover` to position popovers on regular-width displays. [Geometry helpers](https://github.com/expo/expo/pull/48168) · [Popover anchoring](https://github.com/expo/expo/pull/50433)

## Authoring modules and generating types

### Native module authoring (SDK 55)

Expo Modules Core adopts Swift 6 language mode, supports `ArrayBuffer` across the JavaScript/native boundary, and adds `StaticFunction` and `StaticAsyncFunction` to module `Class` definitions.

### Inline Expo modules (SDK 56)

Add Swift or Kotlin Expo modules alongside the app's JavaScript or TypeScript. With inline modules configured, prebuild sets up the native projects so they can build and autolink the modules. [Inline module setup](https://docs.expo.dev/modules/inline-modules-reference/)

### TypeScript generation from Swift modules (SDK 56)

The `expo-type-information` CLI has three watchable commands. `module-interface` generates types, a module class, typed views, and an `index.ts` from a module root or Swift file paths. `inline-modules-interface` scans the project for Swift inline modules, while `short-module-interface` targets one Swift module. Both produce a generated TypeScript file and a stable file for custom edits. [Type generation reference](https://docs.expo.dev/modules/type-generation-reference/)

### Native module scaffolding (SDK 56)

Use the `create-expo-module` subcommand `addPlatformSupport` to scaffold missing platform support based on an existing module's features. Local modules now omit `index.ts` by default. Pass `--barrel` to generate it.

## Embedding Expo in native hosts

### Isolated brownfield integration (SDK 55)

`expo-brownfield` adds a config plugin and CLI to package an Expo app as an Android AAR or iOS XCFramework so the host team can integrate it without a Node.js environment. The package also provides bidirectional messaging between the native host and Expo app.

### Brownfield iOS frameworks and host modules (SDK 56)

Set `ios.multipleFrameworks: true` in the `expo-brownfield` plugin to embed multiple isolated Expo apps in one iOS host. This experimental option gives each framework a unique Swift module name and Objective-C symbol prefix. The plugin now uses prebuilt React Native frameworks by default on iOS. Use `buildReactNativeFromSource` to opt out. To expose host TurboModules to the embedded app, pass a `turboModuleClasses` dictionary to `ReactNativeHostManager.initialize`.
