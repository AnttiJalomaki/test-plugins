# Compose Multiplatform

## Dependencies, compiler requirements, and previews

### Compose Gradle dependency aliases

(compose-multiplatform-1.10-1.11) The Compose Multiplatform Gradle plugin deprecated aliases such as `compose.ui` in 1.10. Use the Maven coordinates from the deprecation notices in your version catalog, for example `org.jetbrains.compose.ui:ui:1.10.3` for `compose.ui`. [Migration guide](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#deprecated-dependency-aliases)

### Android Gradle plugin minimum

(compose-multiplatform-1.7-1.8) Compose Multiplatform 1.7 raises the minimum Android Gradle plugin version to 8.1.0. Upgrade the plugin when migrating an Android project from AGP 7. [Upgrade requirement](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#minimum-agp-version-raised-to-8-1-0)

### Compose versions for AGP 9.0.0

(compose-multiplatform-1.10-1.11) Use Compose Multiplatform 1.9.3 or 1.10.0 when migrating a project to Android Gradle Plugin 9.0.0. [Compose compatibility](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#support-for-agp-9-0-0)

### Kotlin baseline for 1.8 native and web libraries

(compose-multiplatform-1.7-1.8) Consuming native or web KLIBs built with Compose Multiplatform 1.8 requires Kotlin 2.1.0 or newer. Library maintainers upgrading to 1.8 should rebuild and publish with Kotlin 2.1.x. [K2 compatibility](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#full-migration-of-compose-multiplatform-to-the-k2-compiler)

### Kotlin version for native and web

(compose-multiplatform-1.10-1.11) Use Kotlin 2.2.20 or newer for the latest Compose Multiplatform 1.10 features when targeting native or web. [Kotlin requirement](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#minimum-kotlin-version-increased)

### Shared Compose runtime artifact

(compose-multiplatform-1.9) Use `androidx.compose.runtime:runtime` directly for all Compose Multiplatform targets. `org.jetbrains.compose.runtime:runtime` remains a compatible alias. [Runtime artifact](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#multiplatform-targets-in-androidx-compose-runtime-runtime)

### Independent Material 3 versions and Expressive theming

(compose-multiplatform-1.9) The Compose plugin's `compose.material3` alias selects stable Material 3 version 1.9.0, whose API drops the experimental Expressive and component-override APIs. To use `MaterialExpressiveTheme` with a custom `motionScheme`, declare the alpha dependency explicitly and opt in with `@OptIn(ExperimentalMaterial3ExpressiveApi::class)`. [Material 3 versioning](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#decoupled-material3-versioning) · [Expressive theme](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#material-3-expressive-theme)

```kotlin
implementation("org.jetbrains.compose.material3:material3:1.9.0-alpha04")
```

### Explicit Material icons dependency

(compose-multiplatform-1.7-1.8) Material in 1.8.2 drops its transitive dependency on `material-icons-core`. If your code still uses those icons, add `implementation("org.jetbrains.compose.material:material-icons-core:1.7.3")` to its dependencies. [Material icons migration](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#implicit-dependency-on-material-icons-core-removed)

### Common previews and preview parameters

(compose-multiplatform-1.10-1.11) In `commonMain`, import `androidx.compose.ui.tooling.preview.Preview` for previews across platforms. Migrate from the deprecated `org.jetbrains.compose.ui.tooling.preview.Preview` and `androidx.compose.desktop.ui.tooling.preview.Preview` imports. [Preview migration](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#unified-preview-annotation)

(compose-multiplatform-1.9) IntelliJ IDEA and Android Studio recognize `@Preview` parameters `name`, `group`, `widthDp`, `heightDp`, `locale`, `showBackground`, and `backgroundColor`. The dimensions set maximum bounds in dp, and `backgroundColor` takes a 32-bit ARGB value. [Preview parameters](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#parameters-for-the-preview-annotation)

## Compose compiler behavior and diagnostics

### Default arguments on composables

(2.1.20-guide) Compile the module declaring an open `@Composable` with Kotlin 2.1.20 or newer to get correct default-argument wrappers for downstream callers. Composables compiled with older Kotlin versions use compatibility mode, which can warn at compile time and crash at runtime. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#support-for-parameters-with-default-values-in-open-composable-functions)

(2.2-tooling-guide) The Compose compiler now errors if the configured Kotlin language version is below 2.1 for default arguments on abstract composables or below 2.2 for default arguments on open composables. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#language-version-restrictions-for-default-parameters)

### Restartability of final composable overrides

(2.1.20-guide) Compose can restart or skip overrides that are final or declared in final classes. Apply `@NonRestartableComposable` to preserve the previous behavior for an affected function. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#final-overridden-functions-are-allowed-to-be-restartable)

### Compose source information defaults

(2.1.20-guide) The Compose compiler Gradle plugin now includes source information by default across all platforms. Remove a duplicate source-information option from `freeCompilerArgs` to avoid a build failure. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#source-information-included-by-default)

### Composable function references

(2.2-language-guide) The Compose compiler now accepts a callable reference to a composable function, as in `val content: @Composable (String) -> Unit = ::Text`. [Guide](https://kotlinlang.org/docs/whatsnew22.html#support-for-composable-function-references)

### Compose compiler feature flag defaults

(2.2-language-guide) `PausableComposition` and `OptimizeNonSkippingGroups` are enabled by default, with opt-outs such as `ComposeFeatureFlag.PausableComposition.disabled()`. `StrongSkipping` and `IntrinsicRemember` feature flags are deprecated. [Guide](https://kotlinlang.org/docs/whatsnew22.html#compose-compiler)

### Composable target mismatch warnings in K2

(2.2-tooling-guide) The Compose compiler now warns in K2 when a composable call crosses incompatible targets, such as calling a vector `Path` inside the UI content of `Box`. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#composable-target-warnings-for-the-k2-compiler)

### Compose compiler metrics and reports by target

(2.2.0) Starting in 2.2.10, look in target-specific subdirectories under the configured Compose compiler metrics and reports destinations. Update scripts that collect these files from multiplatform builds to look under the target subdirectories. [KT-68646](https://youtrack.jetbrains.com/issue/KT-68646)

### Compose stability inference

(2.4.10) The Compose compiler restores stable classification for affected classes that 2.4 reported as `runtime` or `Uncertain`. [b/522127447](https://issuetracker.google.com/issues/522127447)

### Diagnostic stack traces and mapping fixes

(2.3-language-guide) With Compose runtime 1.10 or later, call `Composer.setDiagnosticStackTraceMode(ComposeStackTraceMode.GroupKeys)` before initializing composables. Kotlin's Compose compiler Gradle plugin appends group-key mappings to the R8 mapping file unless you set `includeComposeMappingFile.set(false)` in `composeCompiler {}`. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#compose-compiler-stack-traces-for-minified-android-applications)

(2.3.0) Kotlin 2.3.10 restores Compose stack trace mappings for project files and fixes a `produceReleaseComposeMapping` failure on Java 25 class files (`Unsupported class file major version 69`). [KT-83099](https://youtrack.jetbrains.com/issue/KT-83099) · [KT-83266](https://youtrack.jetbrains.com/issue/KT-83266)

(2.3.0) Use Kotlin 2.3.21 if Compose's `MergeMappingFileTask` clears R8 artifacts on AGP 9.1 or later. [KT-85257](https://youtrack.jetbrains.com/issue/KT-85257)

## Navigation and back gestures

### Predictive back migration

(compose-multiplatform-1.10-1.11) Replace `PredictiveBackHandler` with `NavigationBackHandler` from `org.jetbrains.androidx.navigationevent:navigationevent-compose`. Pass a remembered event state, handle cancellation and completion separately, and read gesture progress from the in-progress transition. [Migration guide](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#deprecated-predictivebackhandler)

```kotlin
@Composable
fun HandleBack(onProgress: (Float) -> Unit, onCancel: () -> Unit, onDone: () -> Unit) {
    val state = rememberNavigationEventState(NavigationEventInfo.None)
    NavigationBackHandler(
        state = state,
        isBackEnabled = true,
        onBackCancelled = onCancel,
        onBackCompleted = onDone,
    )
    LaunchedEffect(state.transitionState) {
        val transition = state.transitionState
        if (transition is NavigationEventTransitionState.InProgress) {
            onProgress(transition.latestEvent.progress)
        }
    }
}
```

### Navigation 3 on non-Android targets

(compose-multiplatform-1.10-1.11) Compose Multiplatform 1.10 introduced Alpha support through `org.jetbrains.androidx.navigation3:navigation3-ui`, `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-navigation3`, and `org.jetbrains.compose.material3.adaptive:adaptive-navigation3`. Browser history and address-bar routing for Navigation 3 were deferred beyond 1.10. [Navigation 3 support](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#support-for-navigation-3)

### iOS end-edge pan gestures

(compose-multiplatform-1.10-1.11) Configure navigation from the trailing screen edge with `EndEdgePanGestureBehavior`, which defaults to `Disabled`. The start edge always handles back gestures. [Gesture behavior](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#support-for-navigation-3)

### Escape in desktop browsers

(compose-multiplatform-1.10-1.11) In Compose web apps, Escape can now navigate back and dismiss dialogs, popups, and widgets such as Material 3's `SearchBar`. [Web keyboard behavior](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#support-for-navigation-3)

### Common Material navigation

(compose-multiplatform-1.7-1.8) The `material-navigation` library can be used in common code. For the 1.7 release line, the guide pairs `org.jetbrains.compose.material:material-navigation:1.7.0-beta02` with `org.jetbrains.androidx.navigation:navigation-compose:2.8.0-alpha10` in `commonMain`. [Material navigation](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#material-navigation)

### Navigation 2.9 SavedState arguments

(compose-multiplatform-1.7-1.8) In a string-route destination, read arguments through the `SavedState` reader when upgrading to Navigation 2.9.x. Import `androidx.savedstate.read` and replace `entry.arguments?.getString("userid")` with `entry.arguments?.read { getStringOrNull("userid") }`. [SavedState migration](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#migration-from-bundle-to-savedstate-in-navigation)

### iOS Navigation deep links

(compose-multiplatform-1.7-1.8) With Compose Multiplatform 1.8.2 and `org.jetbrains.androidx.navigation:navigation-compose:2.9.2`, register deep links on destinations and use the `NavController` to navigate to them on iOS. [iOS deep links](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#deep-linking)

### Browser navigation binding and migration

(compose-multiplatform-1.7-1.8) Connect the main `NavController` to `window.bindToNavigation(navController)` on Kotlin/JS or Kotlin/Wasm for Back and Forward navigation, URL updates, and direct links. Pass `getBackStackEntryPath` to customize route-to-fragment mapping. [Browser controls](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#browser-controls-supported-in-the-navigation-library)

(compose-multiplatform-1.9) On Kotlin/JS and Kotlin/Wasm, migrate the deprecated `window.bindToNavigation(navController)` call to the suspending extension on `NavController`. [Browser navigation binding](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#simplified-api-for-binding-to-the-navigation-graph)

```kotlin
LaunchedEffect(navController) {
    navController.bindToBrowserNavigation()
}
```

## Resources, images, fonts, and packaging

### Desktop Java resource loaders

(compose-multiplatform-1.7-1.8) The Compose UI Java-resource versions of `painterResource()`, `loadImageBitmap()`, `loadSvgPainter()`, and `loadXmlImageVector()`, along with `ClassLoaderResourceLoader`, are deprecated in 1.7. Migrate packaged assets to the multiplatform resource library and use its generated accessors. [Resource migration](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#java-resources-api-is-deprecated-in-favor-of-the-multiplatform-resource-library)

### Compose resources in Android assets

(compose-multiplatform-1.7-1.8) In 1.7, Compose resources are packaged as Android assets. Pass `Res.getUri("files/index.html")` to a WebView or media component to read a packaged resource directly. Resource-backed Android Studio previews work in Android source sets with compatible AGP versions such as 8.5.2. [Android assets](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#resources-packed-into-android-assets)

### Test-only Compose resources

(compose-multiplatform-1.7-1.8) Put test assets in the test source set's `composeResources` directory, for example `src/commonTest/composeResources`. The generated accessors are scoped to that test source set, and the assets are packaged for test runs only. [Test resources](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#support-for-multiplatform-test-resources)

### Decode images from byte arrays

(compose-multiplatform-1.7-1.8) Call `bytes.decodeToImageBitmap()` for JPEG, PNG, BMP, or WebP, or `bytes.decodeToImageVector()` for XML vectors. Use `bytes.decodeToSvgPainter()` on targets other than Android. [Image decoders](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#functions-for-converting-byte-arrays-into-imagebitmap-or-imagevector)

### Compose resources in XCFrameworks

(compose-multiplatform-1.7-1.8) With Kotlin Gradle plugin 2.2 or newer, generated XCFrameworks embed Compose resources for distribution with the framework. [XCFramework resource packaging](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#compose-resources-in-xcframeworks)

### Compose resources in the Android library target

(compose-multiplatform-1.7-1.8) With AGP 8.8.0 or newer, enable Android resources in the `androidLibrary` target so it packages generated Compose assets. Leaving resources disabled can result in `MissingResourceException` at runtime. [Android library resources](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#support-for-multiplatform-resources-in-the-androidlibrary-target)

```kotlin
kotlin {
    androidLibrary {
        androidResources.enable = true
    }
}
```

### Rename the generated resource class

(compose-multiplatform-1.7-1.8) Set `compose.resources { nameOfResClass = "MyRes" }` in `build.gradle.kts` to give a module's generated resource accessor class a distinct name. [Resource class name](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#option-to-change-the-generated-res-class-name)

### Preload Compose resources on web

(compose-multiplatform-1.7-1.8) Compose Multiplatform 1.8.2 provides experimental `preloadFont()`, `preloadImageBitmap()`, and `preloadImageVector()` APIs to load and cache resources before they are displayed. [Web resource preloading](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#preloading-of-resources)

### Web resource cache lifetime

(compose-multiplatform-1.10-1.11) Compose caches successful static-asset and string-resource responses in the Web Cache API. It clears this cache on each app launch or page refresh. [Web resource caching](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#resource-caching)

### Variable fonts across platforms

(compose-multiplatform-1.7-1.8) Compose Multiplatform 1.8.2 supports variable font axes such as weight and width on all targets, so shared typography can use one font asset for multiple variants. [Variable font support](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#variable-fonts)

### Automatic font fallback on web

(compose-multiplatform-1.12.0) When the app's fonts lack a character, Compose for web downloads the matching Noto font subset on demand and recomposes the affected text. This covers scripts such as Japanese, Arabic, and Devanagari, as well as emoji, without bundling those fonts. [Release announcement](https://blog.jetbrains.com/kotlin/2026/08/compose-multiplatform-1-12-0/#automatic-font-fallback-for-web)

## Shared layout, drawing, and text

### Common Material 3 adaptive layouts and navigation

(compose-multiplatform-1.7-1.8) In 1.7, add the modules you use from `org.jetbrains.compose.material3.adaptive` to `commonMain`. The 1.7.3 release lists `adaptive`, `adaptive-layout`, and `adaptive-navigation` at version `1.0.0`. Add `implementation(compose.material3AdaptiveNavigationSuite)` for the navigation suite. [Dependency versions](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#dependencies) · [Adaptive modules](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#material3-adaptive-adaptive) · [Navigation suite](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#material3-material3-adaptive-navigation-suite)

### Common Material 3 window size classes

(compose-multiplatform-1.7-1.8) Add `implementation("org.jetbrains.compose.material3:material3-window-size-class:1.7.3")` to `commonMain` for `WindowSizeClass` types. Call `calculateWindowSizeClass()` from platform-specific code such as `desktopMain`. [Window size classes](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#material3-material3-window-size-class)

### Popup and dialog properties

(compose-multiplatform-1.10-1.11) Pass `PopupProperties` to `Popup` because overloads without it now produce a deprecation error. `PopupProperties.usePlatformDefaultWidth` and `usePlatformInsets` are stable, as are `DialogProperties.usePlatformInsets`, `useSoftwareKeyboardInset`, and `scrimColor`. [Popup and dialog APIs](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#stable-popup-and-dialog-properties)

### Interop view sizing

(compose-multiplatform-1.10-1.11) `SwingPanel` sizes itself from the embedded Swing component's minimum, preferred, and maximum dimensions. On iOS, UIKit interop can size content using the native fitting size, including SwiftUI content hosted in a `UIHostingController`. [Interop sizing](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#autosizing-interop-views)

### Custom shadows in shared UI

(compose-multiplatform-1.9) Use `Modifier.dropShadow` before the background for an outer shadow and `Modifier.innerShadow` for inset shadows, including gradient fills. Use `DropShadowPainter` and `InnerShadowPainter` to draw the corresponding shadows directly. [Shadow APIs](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#customizable-shadows)

### Line-height alignment across platforms

(compose-multiplatform-1.7-1.8) `LineHeightStyle.Alignment` now applies on all targets. Material 3 defaults to `Alignment.Center` for text with a specified `lineHeight`, including on non-Android targets. [Line-height alignment](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#line-height-alignment)

### Text context menu opt-in

(compose-multiplatform-1.9) At the application entry point, set `ComposeFoundationFlags.isNewContextMenuEnabled = true` to enable custom context menus for `SelectionContainer` and `BasicTextField`. The implementation is complete on iOS and web, with initial desktop support. [Context menus](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#new-context-menu-api)

### Suspending clipboard API

(compose-multiplatform-1.7-1.8) Migrate from `ClipboardManager` to `Clipboard` for suspending clipboard operations, including web access. Common-code support for clip data is limited by the current API. [Clipboard API](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#new-clipboard-interface)

## iOS hosting, rendering, and native interaction

### Required iOS refresh-rate setting

(compose-multiplatform-1.7-1.8) Set `CADisableMinimumFrameDurationOnPhone` to Boolean `true` in the host app's `Info.plist`. Compose now crashes if the key is missing or false. To bypass that check, set `enforceStrictPlistSanityCheck = false` in the `ComposeUIViewController` configuration. [iOS plist requirement](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#disabling-minimum-frame-duration-on-ios-is-mandatory)

### Preferred iOS frame rate

(compose-multiplatform-1.9) Use `Modifier.preferredFrameRate(FrameRateCategory.High)` or give a non-negative rate such as `Modifier.preferredFrameRate(30f)`. The highest request in the composable tree wins, subject to the device's supported rates. [Frame rate configuration](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#frame-rate-configuration)

### Concurrent rendering on iOS

(compose-multiplatform-1.10-1.11) Compose Multiplatform 1.11 enables concurrent rendering by default on iOS, moving rendering tasks to a dedicated thread. [Release guide](https://blog.jetbrains.com/kotlin/2026/05/compose-multiplatform-1-11-0/#native-text-input-on-ios)

### iOS controller lifecycle callbacks

(compose-multiplatform-1.7-1.8) `ComposeUIViewControllerDelegate` produces a deprecation error in 1.8.2. Host the Compose controller as a child and override the relevant lifecycle methods in its parent `UIViewController`. [Controller delegate migration](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#deprecated-composeuiviewcontrollerdelegate-on-ios)

### iOS popup and dialog layers

(compose-multiplatform-1.7-1.8) Remove the `platformLayers` option from iOS configuration in 1.8.2. Popups and dialogs can now draw outside their parent container by default. [Layering change](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#removed-obsolete-platformlayers-option-on-ios)

### iOS interop touches and scrolling

(compose-multiplatform-1.7-1.8) Starting in 1.7.3, touches over a UIKit or SwiftUI interop view are held for 150 ms by default. Movement past the threshold during that interval lets the Compose parent intercept the sequence. Otherwise, the native view handles the rest. In 1.8.2, nested native and Compose scrolling follows iOS gesture routing, and a modal Compose controller with non-scrollable content can be dismissed by swiping down. [Touch routing](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#ios-touch-interop) · [Scrolling interop](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#improved-touch-handling-for-scrolling-interop-views)

### UIKit interop overlays

(compose-multiplatform-1.10-1.11) Opt in with `@OptIn(ExperimentalComposeUiApi::class)` and pass `properties = UIKitInteropProperties(placedAsOverlay = true)` to `UIKitView` or `UIKitViewController`. The native view layers above overlapping composables, enabling transparent backgrounds and native shader effects. [Overlay placement](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#overlay-placement-for-interop-views)

### iOS window insets

(compose-multiplatform-1.10-1.11) Use `WindowInsetsRulers` to measure or position layouts against system UI and keyboard insets. Read `WindowInsets.captionBar` from a composable context because its getter is now `@Composable`. [Insets APIs](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#window-insets)

### iOS keyboard traits and input views

(compose-multiplatform-1.9) Pass `PlatformImeOptions` through a text field's `KeyboardOptions.platformImeOptions` to set UIKit traits such as keyboard type, autocorrection, and return-key behavior. [iOS IME options](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#ime-options)

```kotlin
BasicTextField(
    value = email,
    onValueChange = onEmailChange,
    keyboardOptions = KeyboardOptions(
        platformImeOptions = PlatformImeOptions {
            keyboardType(UIKeyboardTypeEmailAddress)
        }
    )
)
```

(compose-multiplatform-1.10-1.11) Use `PlatformImeOptions` to configure the native responder's input and accessory views for a Compose text field. `UIResponder.inputView` replaces the system keyboard, and `UIResponder.inputAccessoryView` attaches to the system keyboard or the custom input view. [IME configuration](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#improved-ime-configuration)

### Native iOS text input

(compose-multiplatform-1.10-1.11) Compose Multiplatform 1.11 adds experimental opt-in text input backed by `UIView`, with native caret movement, selection handles, and system menu actions such as Autofill and Translate. [Release guide](https://blog.jetbrains.com/kotlin/2026/05/compose-multiplatform-1-11-0/#native-text-input-on-ios)

### iOS accessibility tree configuration

(compose-multiplatform-1.7-1.8) Remove `AccessibilitySyncOptions` when upgrading to 1.8.2. Compose now builds the iOS accessibility tree on demand, so VoiceOver and Voice Control can request it without a configured sync mode. [Accessibility tree change](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#loading-accessibility-tree-on-demand)

### iOS drag-and-drop transfer data

(compose-multiplatform-1.7-1.8) In 1.8.2, iOS implements `dragAndDropSource` and `dragAndDropTarget`. Supply a list of native `UIDragItem` objects to `DragAndDropTransferData`, for example `DragAndDropTransferData(listOf(UIDragItem.fromString(text)))`. The iOS transfer API supports `String` and `NSObject`. [iOS drag-and-drop](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#drag-and-drop)

## Desktop windows and input

### Desktop window and dialog state v2

(compose-multiplatform-1.12.0) The experimental `WindowState` and `DialogState` APIs in `androidx.compose.ui.window.v2` distinguish requested state from current state because changes are asynchronous. They support screen selection, custom positioning and sizing, minimum and maximum sizes, and positioning dialogs relative to their parent window.

```kotlin
val windowState = rememberWindowState(
    initialBoundsProvider = WindowBoundsProvider(
        positionProvider = WindowPositionProvider.CenteredOnScreen,
        sizeProvider = WindowSizeProvider.Fixed(DpSize(400.dp, 200.dp))
    )
)
```

Use `WindowSizeProvider.Unconstrained` to size the window to its content initially while allowing content with `fillMaxSize()` to expand when the user enlarges the window. [Window and dialog API v2](https://kotlinlang.org/docs/multiplatform/compose-desktop-top-level-windows-management.html#window-and-dialog-api-v2)

### Desktop window configuration before display

(compose-multiplatform-1.9) Use the `init` block on `SwingFrame` or `SwingDialog` to set properties that require a window that has yet to be displayed, such as `java.awt.Window.setType`, or to register listeners before display. Use `LaunchedEffect(window)` for settings that can be applied after creation. [Desktop window initialization](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#configuring-windows-before-display)

### Desktop drag-and-drop migration

(compose-multiplatform-1.7-1.8) Replace `Modifier.onExternalDrag` with `Modifier.dragAndDropTarget` and import `DragData` from `androidx.compose.ui.draganddrop`. The old modifier produces a deprecation error in 1.7 and is removed in 1.8. [Desktop drag-and-drop migration](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#deprecated-modifier-onexternaldrag-on-desktop)

### Desktop ComposePanel VSync override

(compose-multiplatform-1.7-1.8) Construct `ComposePanel(renderSettings = RenderSettings(isVsyncEnabled = false))` to request that its rendering backend disable VSync. This can trade lower input latency for visible tearing. [Render settings](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#render-settings-for-composepanel)

## Web integration and distribution

### Wasm page setup

(compose-multiplatform-1.7-1.8) Remove the `skiko.js` script reference from `index.html` for Compose Multiplatform 1.7 Kotlin/Wasm apps. Keep it for Kotlin/JS apps. [Wasm setup](https://www.jetbrains.com/docs/multiplatform/whats-new-compose-170.html#skiko-js-is-redundant-for-kotlin-wasm-applications)

### HTML interop over the Compose canvas

(compose-multiplatform-1.9) Use `WebElementView` inside `ComposeViewport`, which replaces the deprecated `CanvasBasedWindow`. The DOM element overlays the canvas and intercepts input in the area sized by its Compose modifier. [HTML interop](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#new-api-for-embedding-html-content)

```kotlin
@Composable
fun EmbeddedPage(url: String) {
    WebElementView(
        factory = { document.createElement("iframe") as HTMLIFrameElement },
        modifier = Modifier.fillMaxSize(),
        update = { iframe -> iframe.src = url }
    )
}
```

### Default web accessibility

(compose-multiplatform-1.9) Web accessibility is on by default and exposes description labels, heading semantics, and button navigation and activation, with gaps for interop views, scrollable containers, sliders, and traversal indexes. To opt out, pass `configure = { isA11YEnabled = false }` to `ComposeViewport`. [Web accessibility](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#accessibility-support)

### Browser pointer icons

(compose-multiplatform-1.7-1.8) On web targets, use the experimental `PointerIcon.fromKeyword("context-menu")` with `Modifier.pointerHoverIcon` to select a cursor by its CSS keyword. [Browser cursors](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#setting-the-browser-cursor)

### Kotlin/Wasm distribution with Kotlin/JS fallback

(compose-multiplatform-1.9) Run `./gradlew composeCompatibilityBrowserDistribution` to package both web targets together. The distribution falls back to Kotlin/JS in browsers that lack the Wasm features required by the app. [Web distribution](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#unified-web-distribution)

## UI testing and coroutine scheduling

### Compose UI testing v2

(compose-multiplatform-1.10-1.11) On non-Android targets, migrate the deprecated `runComposeUiTest`, `runSkikoComposeUiTest`, and `runDesktopComposeUiTest` to their v2 counterparts, which queue coroutine work on `StandardTestDispatcher` by default. Pass `effectContext` to provide a composition coroutine context such as a custom dispatcher or motion duration scale. [Testing changes](https://blog.jetbrains.com/kotlin/2026/05/compose-multiplatform-1-11-0/#compose-ui-testing-v2)

```kotlin
@OptIn(ExperimentalTestApi::class)
@Test
fun showsGreeting() = runComposeUiTest(effectContext = StandardTestDispatcher()) {
    setContent { BasicText("Hello") }
    onNodeWithText("Hello").assertExists()
}
```

### Suspending UI test bodies

(compose-multiplatform-1.9) `runComposeUiTest` accepts a suspending block, so tests can call `awaitIdle()`. The runner skips delays on each target, blocks on JVM and Native, and returns a `Promise` on JS and Wasm, so return the runner's result from a web test. [Suspending UI tests](https://kotlinlang.org/docs/multiplatform/whats-new-compose-190.html#runcomposeuitest-with-suspend-lambda)

```kotlin
@OptIn(ExperimentalTestApi::class)
@Test
fun showsGreeting() = runComposeUiTest {
    setContent { Text("Hello") }
    awaitIdle()
    onNodeWithText("Hello").assertExists()
}
```

### Test idleness with delayed coroutines

(compose-multiplatform-1.7-1.8) In 1.8.2, `waitForIdle()`, `awaitIdle()`, and `runOnIdle()` can report idle while composition coroutines are suspended in `delay()`. After the effect starts, advance virtual time explicitly, for example `mainClock.advanceTimeBy(1001)` for a pending `delay(1000)`. [Coroutine delays in tests](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#new-handling-of-coroutine-delays-in-tests)

### Test actions on the UI thread

(compose-multiplatform-1.7-1.8) `runOnIdle { ... }` now runs its action on the UI thread and returns without a second idle wait. Call `waitForIdle()` afterward if the action schedules UI work your next assertion depends on. [runOnIdle change](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#implementation-of-runonidle-aligned-with-android)

### Test clock frame boundaries

(compose-multiplatform-1.7-1.8) In 1.8.2, advancing the test clock triggers recomposition, layout, and drawing only when the advance reaches a virtual frame boundary. Ensure the advance reaches the next frame before asserting rendered state. Test frames are 16 ms apart. [Test rendering change](https://kotlinlang.org/docs/multiplatform/whats-new-compose-180.html#advancing-time-in-tests-is-decoupled-from-rendering)

## Desktop Hot Reload and app inspection

### Bundled desktop Hot Reload

(compose-multiplatform-1.10-1.11) The Compose Multiplatform Gradle plugin enables bundled Hot Reload for desktop targets on Kotlin 2.1.20 or newer. Remove a separate Hot Reload plugin declaration to use the bundled version, or keep it to use the explicitly declared version. [Desktop setup](https://kotlinlang.org/docs/multiplatform/whats-new-compose-110.html#compose-hot-reload-integration)

### Compose Hot Reload MCP server

(compose-multiplatform-1.12.0) Compose Hot Reload includes an experimental MCP server that lets a connected client trigger reloads, take screenshots, inspect the running app's semantics tree, simulate clicks and text input, and read application logs. [Connection instructions](https://github.com/JetBrains/compose-hot-reload#mcp-server-for-ai-agents)
