# Native extension migrations

## Android extension APIs and lifecycle

### Android native signature changes

*Source batch: `0.77-0.81`.*

In 0.77, Android `ReadableArray` reference-type getters are nullable, `ReactHost.createSurface()` is non-null, and `DevSupportManagerBase.getCurrentContext()` becomes `getCurrentReactContext()`. In 0.78, `RootView` parameters become non-null after the Kotlin migration, so update overrides accordingly.

### Android native extension changes

*Source batch: `0.82-0.85`.*

0.82 removes `JSONArguments` and stubs `MessageQueueThreadPerfStats`. 0.84 removes legacy classes including `LazyReactPackage`, `CxxModuleWrapper`, `BridgeDevSupportManager` and `LayoutAnimationController`. In 0.85, `ReactTextUpdate` becomes internal, `UIManagerHelper` and `ReactZIndexedViewGroup` are deprecated, `CatalystInstanceImpl` is removed, and `NativeViewHierarchyManager` is stubbed out. Libraries that still implement `RCTEventEmitter` can compile against `receiveTouches` again in 0.85, where its default implementation is a no-op. [0.84 Android removals](https://reactnative.dev/blog/2026/02/11/react-native-0.84#android)

### ReactFragment Fabric option

*Source batch: `2026-10-react-react-native-release-notes`.*

`ReactFragment.fabricEnabled` is deprecated on Android.

### Android extra-window lifecycle

*Source batch: `0.86.0`.*

Android native modules can use `ExtraWindowEventListener` to react when extra windows, such as `Modal` dialogs, are created or destroyed. [Listener API](https://github.com/facebook/react-native/commit/58fec1fa8d351c40a68cb0da807c49c7c2c96a80)

## TurboModule registration, Codegen, and calls

### TurboModules through NativeModules

*Source batch: `0.77-0.81`.*

Starting in 0.77, JavaScript code using `NativeModules` can also load TurboModules through that object, easing migration of existing native modules.

### Swift-compatible iOS TurboModule registration

*Source batch: `0.77-0.81`.*

From 0.79, map each module's JavaScript name to its native class in `package.json` under `codegenConfig.ios.modulesProvider`. For a pure C++ TurboModule, name an Objective-C++ class conforming to `RCTModuleProvider` that constructs the C++ module in `getTurboModule:` using `params.jsInvoker`, which allows registration with a Swift app delegate.

```json
{"codegenConfig":{"ios":{"modulesProvider":{"SampleModule":"SampleModuleProvider"}}}}
```

### C++ TurboModule enum values

*Source batch: `0.86.0`.*

Codegen now preserves the enum values declared in TurboModule specs when generating C++ bindings. Review native code that relies on the previously generated values.

### Async native calls during startup

*Source batch: `2026-10-react-react-native-release-notes`.*

Async `CallInvoker` work queued during startup now runs after the JavaScript bundle finishes evaluating.

### iOS Codegen discovery

*Source batch: `2026-10-react-react-native-release-notes`.*

Codegen now discovers third-party component libraries without an iOS-specific configuration. Component discovery skips `node_modules` and symlink traversal.

## ArrayBuffer ownership and bindings

### ArrayBuffer in Java TurboModules

*Source batch: `2026-10-react-react-native-release-notes`.*

Borrowed `ArrayBuffer` bytes are valid only during the synchronous call that receives them. Copy them inside that call with `ArrayBuffer.arrayBufferWithCopiedBytes` for later use, since subsequent `bytes` or `size` access throws `IllegalStateException` and a previously obtained `ByteBuffer` can read freed memory. [Ownership contract](https://github.com/react/react-native/commit/d84c13d5111eef037a196e8e9d5393cfb0d17982)

### ArrayBuffer in Objective-C and C++ TurboModules

*Source batch: `2026-10-react-react-native-release-notes`.*

Use `NSMutableData *` in Objective-C TurboModule methods that take or return a JavaScript `ArrayBuffer`. Codegen accepts `EventEmitter<ArrayBuffer>` for C++ TurboModules.

## C++ and iOS headers, types, and build flags

### C++ native extension changes

*Source batch: `0.82-0.85`.*

In 0.82, use `<react/bridging/CallbackWrapper.h>` and `<react/bridging/LongLivedObject.h>` for those headers. In 0.84, `JSBigString` implements `jsi::Buffer` directly in place of `BigStringBuffer`. In 0.85, use the underlying types directly for the removed `ShadowNode` pointer and list aliases, `SharedImageManager` and `ContextContainer::Shared`.

### Public C++ headers

*Source batch: `2026-10-react-react-native-release-notes`.*

Use the umbrella headers `<React/FeatureFlags.h>`, `<React/RendererBridging.h>` and `<React/Timing.h>` as public entry points for their respective APIs.

### iOS native extension changes

*Source batch: `0.82-0.85`.*

0.84 changes the `RCTImage` response observer declarations to use reference-counted pointers. In 0.85, migrate host runtime delegate methods from the deprecated `RCTHostRuntimeDelegate` to `RCTHostDelegate`.

### New Architecture C++ build flags

*Source batch: `0.77-0.81`.*

In 0.81, libraries with custom CMake files need `RN_SERIALIZABLE_STATE` and the matching React Native C++ flags. After declaring the library target, apply them with `target_compile_reactnative_options(myLibraryName PRIVATE)`.

### Android Fabric text alignment

*Source batch: `0.77-0.81`.*

In 0.81, Android Fabric components that use the C++ text API set `textAlignVertical` on paragraph attributes from `ParagraphAttributes.h` because the setting applies to the outer text view.
