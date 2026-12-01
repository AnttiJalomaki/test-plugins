# Platform, Window, and Interop

Use the version labels in headings and prose to scope each migration. Source identifiers are attributions.

## Compose hosts and Android View interoperability

### Android View interop (0.1.0-dev16 to dev17)

*Source: `compose-ui-releases-part-004`.*

Migrate `setViewContent` to `setContent` in dev16. In dev17, use the new `AndroidView` API to embed leaf Views in Compose as `emitView` is deprecated and the old `AndroidView` overloads are removed.

### AndroidView container attachment (1.13.0-alpha01)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

With `isDelayAndroidViewsHandlerCreationEnabled` enabled, the host creates the container `ViewGroup` when the first `AndroidView` is added. Disable the flag if an integration needs that container to attach as soon as the `ComposeView` attaches to the window. [Container creation flag](https://android-review.googlesource.com/#/q/I306a380190e5f47c94a886d0911d7d3f5d30a6bf)

### AndroidView update timing (1.6)

*Source: `compose-ui-releases-part-002`.*

The first `AndroidView.update` call runs after the view attaches. Put initialization needed before attachment in the `factory` callback.

### AndroidViewBinding reuse (1.5–1.6)

*Source: `compose-ui-releases-part-002`.*

Use `onReset` and `onRelease` on `AndroidViewBinding` to prepare a bound view for reuse and clean it up when released. Starting in 1.6, fragments inflated through `FragmentContainerView` are removed synchronously during release.

### AppCompat and Fragment requirements for ComposeView (1.0.0-beta02)

*Source: `compose-ui-releases-part-003`.*

`androidx.compose.ui:ui` stops pulling in AppCompat and Fragment. Apps hosting `ComposeView` through either library need version 1.3 or later of the host library to install the lifecycle and saved-state owners that Compose needs.

### Bringing embedded Android views into view

*Source: `jetpack-compose-1.10.0-compose-foundation-releases-part-001`.*

`requestRectangleOnScreen` calls from views hosted by `AndroidView` now propagate to Compose. An embedded `EditText` can use this path to stay visible inside a Compose scroll container. [View interop change](https://android-review.googlesource.com/#/q/Ibbf4c7255eff71357780058986ded41dbff03c48)

### Clearing all ComposeView content (1.11.0-alpha03)

*Source: `jetpack-compose-1.8.1-compose-ui-releases-part-001`.*

Removing the last composable from a `ComposeView` also clears its previously drawn content. Tests that switch the host to empty content can expect the old drawing to disappear. [Empty content rendering fix](https://android-review.googlesource.com/#/q/I8b3820ded1d89a3b4968384e6965ca47075cedff)

### ComposeView disposal in pooling containers (1.2.0-alpha06)

*Source: `compose-ui-releases-part-003`.*

`ViewCompositionStrategy.Default` now accounts for pooling containers such as `RecyclerView`, where a detached child can be reused. In this alpha the strategy is named `DisposeOnDetachedFromWindowIfNotInPoolingContainer`.

### ComposeView in fragment transitions (1.11.0-beta01)

*Source: `jetpack-compose-1.9.1-compose-ui-releases-part-001`.*

This release fixes an exception that could occur when a fragment transition included a `ComposeView`. [Fragment transition fix](https://android-review.googlesource.com/#/q/Ia425fd55b8c369d2661925238fe674520713bb52)

### ComposeViewContext attachment and replacement (1.12.0-alpha03)

*Source: `compose-ui-releases-part-001`.*

You can create a `ComposeViewContext` before its reference View is attached. Attach the reference View before `setContent()`, and expect the composition to be recreated when its context changes.

### ComposeViews inside an existing composition (1.0.0-alpha12)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

A `ComposeView` hosted within the View hierarchy of an existing composition now creates a child of that composition, allowing the nested content to inherit its composition locals. [Parent composition behavior](https://android-review.googlesource.com/#/q/I92883a1532c4166de8d3551fc342b0533325375d)

### Composing before view attachment (1.11.0)

*Source: `1.11.0`.*

Call `AbstractComposeView.createComposition(composeViewContext)` with a `ComposeViewContext` to start composing before the view is attached to the Android view hierarchy.

### Fling velocity in Android View scroll containers (1.13.0-alpha01)

*Source: `jetpack-compose-1.8.3-compose-foundation-releases-part-001`.*

Fast scrolling in Compose content nested inside an Android `ScrollView` or `CoordinatorLayout` now calculates the correct velocity. [Nested velocity fix](https://android-review.googlesource.com/#/q/I0f01748498ac88957c49906755782065516a85e5)

### Fragments inside AndroidViewBinding (1.0.0-beta04)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

When a fragment hosts the `ComposeView`, fragments inflated by `AndroidViewBinding` through `FragmentContainerView` are nested under that host fragment. This allows their state to survive configuration changes with the Fragment 1.3.2 dependency. [Nested fragments](https://android-review.googlesource.com/#/q/I70eb0831fb6b756e2968e713e181193969d49b9a) · [Fragment dependency](https://android-review.googlesource.com/#/q/I0743d383564ee28429ad0074f58de79c0e98ada0)

### Lifecycle and saved state in embedded Views (1.1.0-alpha06)

*Source: `compose-ui-releases-part-003`.*

`AndroidView` propagates `LocalLifecycleOwner` and `LocalSavedStateRegistryOwner` to the embedded View through `ViewTreeLifecycleOwner` and `ViewTreeSavedStateRegistryOwner`. View code can look these owners up in the tree.

### Lifecycle owner import (1.7.0-alpha05)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Import `androidx.lifecycle.compose.LocalLifecycleOwner` from `androidx.lifecycle:lifecycle-runtime-compose`. This lets modules that use the composition local get it from Lifecycle. [Lifecycle owner move](https://android-review.googlesource.com/#/q/I6c41b92eb6aaab67e7d733dfe3fe0b429b46becf)

### Measuring an unattached ComposeView (1.12.0-alpha03)

*Source: `jetpack-compose-1.11.4-compose-ui-releases-part-001`.*

You can measure a `ComposeView` before it attaches to a window, such as when a host needs to size it before insertion. [Unattached measurement](https://android-review.googlesource.com/#/q/I9b2c56e548f3bdb6d5fba9b17f416e62276d03f4)

### Nested fling callback order with Android Views (1.9.0-alpha04)

*Source: `jetpack-compose-1.8.1-compose-ui-releases-part-001`.*

`NestedScrollInteropConnection` now dispatches fling callbacks in the order expected by the Android View system. Check callback order when migrating a custom View parent that handles nested flings from Compose. [Fling ordering fix](https://android-review.googlesource.com/#/q/I56ad4f04e5b29aceb7d7ceeb40976ad17aaf9ce0)

### Reusing embedded surfaces in lazy lists (1.7.6)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

`AndroidEmbeddedExternalSurface` now resets correctly when a lazy list reuses its item, resolving cases where the reused surface stayed stuck. [Surface reset fix](https://developer.android.com/jetpack/androidx/releases/compose-foundation#1.7.6)

### Rotary input in embedded Android views (1.8.0-alpha05)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-001`.*

An Android View embedded in Compose can receive rotary events when the View has focus. [Rotary input interop](https://android-review.googlesource.com/#/q/I4d53a569bdf935d66aa38ce2d7d1fb437b864a6b)

### Shared Android view context migration (1.12.0-alpha01)

*Source: `jetpack-compose-1.11.1-compose-ui-releases-part-001`.*

Remove `ExperimentalComposeViewContextApi` opt-ins and assignments to the removed `AndroidComposeUiFlags` properties `isSharedComposeViewContextEnabled`, `isSharedAccessibilityManagerEnabled`, `isSharedClipboardManagerEnabled`, `isSharedDrawingEnabled`, `isSharedFontEnabled`, `isSharedHapticsEnabled`, `isSharedViewConfigurationEnabled`, and `isSharedWindowInfoEnabled`. [Stable context API](https://android-review.googlesource.com/#/q/I32eca0ca231b38241e6b46ba6b222a8f183cb968) · [Shared context flag removal](https://android-review.googlesource.com/#/q/Ic522a536ac97f70ecc26b9827608da02019cf2c2)

### Touch streams in embedded Android Views (1.0.0-alpha06)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

A child Android View that accepts `ACTION_DOWN` continues to receive subsequent touch events even if its `onTouchEvent` returns `false` on a later action. Decide whether to accept the stream when handling `ACTION_DOWN`. [Motion event dispatch](https://android-review.googlesource.com/#/q/I94c5ae24d8fd33d8e2f3d0086ed53654a0a57fea)

## Dialog and popup windows

### Android dialog and popup windows (1.11.0)

*Source: `1.11.0`.*

Dialogs and popups accept custom `windowToken` and `windowType` values. An Android service can display a dialog in an overlay window by setting `windowType` in `DialogProperties`.

### Android popup window flags (1.7)

*Source: `compose-ui-releases-part-002`.*

The Android `PopupProperties` constructor accepts `flags` from `WindowManager.LayoutParams`. Use it when the standard popup properties cannot express the window flags the popup needs.

### Custom popup dismissal (1.1.0-alpha06)

*Source: `compose-ui-releases-part-003`.*

In this alpha, migrate `PopupProperties.dismissOnClickOutside` to `dismissOnOutsideClick`, whose callback receives the click position and the anchor bounds. Use those inputs to keep a popup open when a tap lands on its anchor.

### Dialog and popup blur and scrims (1.13.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Set `blurBehindRadius` and `scrimAlpha` on `DialogProperties` or `PopupProperties`. Dialogs also support `backgroundBlurRadius` and `windowShape`, which can clip the background blur to rounded corners.

### Dialog and popup elevation limit (1.3)

*Source: `compose-ui-releases-part-002`.*

The supported elevation for Compose dialogs and popups dropped from 30.dp to 8.dp, including custom windows. Use at most 8.dp so accessibility services on Android versions before 12 can interact with the full window content.

### Dialog insets at target SDK 35 (1.8.0)

*Source: `1.8.0`.*

Compose dialogs honor `DialogProperties.decorFitsSystemWindows` when targeting SDK 35 or newer. Set it to `false` on dialogs that should lay out into system window insets.

### Dialog theme for edge-to-edge windows (1.9.0-alpha01)

*Source: `compose-ui-releases-part-002`.*

Dialogs with `DialogProperties(decorFitsSystemWindows = false)` honor the host theme’s `android:dialogTheme` attribute. Set it in the host theme with `<item name="android:dialogTheme">@style/AppDialogTheme</item>`.

### Dialog window titles (1.9.0-alpha03)

*Source: `jetpack-compose-1.11.2-compose-ui-releases-part-001`.*

Use `DialogProperties(windowTitle = "Filters")` to set the Android dialog window title. Replace the earlier alpha’s `dialogContentTitle` argument with `windowTitle`. [Dialog title rename](https://android-review.googlesource.com/#/q/Ibd27b029ffa636af03a26a1bd73e90aa96ae3574)

### Display cutouts in full-screen dialogs (1.9.0-alpha04)

*Source: `jetpack-compose-1.11.4-compose-ui-releases-part-001`.*

A full-screen dialog can draw into the display cutout with `DialogProperties(decorFitsSystemWindows = false, usePlatformDefaultWidth = false)`. [Dialog cutout behavior](https://android-review.googlesource.com/#/q/I9e9758a01b07a7943030f33c20720fe24186e0d6)

### Material theme inheritance in overlays (0.1.0-dev15)

*Source: `compose-ui-releases-part-004`.*

Popups, dialogs, and menus inherit the surrounding `MaterialTheme`. A theme applied around the caller now reaches the overlay content.

### Nested popup anchoring (1.10.0-alpha05)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

A `Popup` nested inside another popup now anchors to its parent popup. [Nested popup placement](https://android-review.googlesource.com/q/Id46039870362618073d66e6cc88d50430e953aff)

### Popup positioning bounds (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Update custom `PopupPositionProvider` implementations to use `IntBounds` for layout bounds in integer pixels.

### Popup positioning coordinates (1.11.0)

*Source: `1.11.0`.*

A custom `PopupPositionProvider` now receives relative anchor coordinates, so review any offset compensation that assumed absolute coordinates. With `clippingEnabled = false`, popups can use the full window bounds for edge-to-edge placement.

### Popup positioning from changing state (1.6)

*Source: `compose-ui-releases-part-002`.*

A popup now updates its position when snapshot state read by `PopupPositionProvider.calculatePosition` changes. Read the changing offset inside the calculation to reposition the popup while it is showing.

### Popup width setting (1.0.0-rc01)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

Rename the `useDefaultMaxWidth` argument on `PopupProperties` to `usePlatformDefaultWidth`. [Popup property rename](https://android-review.googlesource.com/#/q/I0571008fba7541d07511b95f31e1854849f36124)

## Platform services, surfaces, and feedback

### Android child layout flag removal (1.12.0-alpha01)

*Source: `jetpack-compose-1.11.2-compose-ui-releases-part-001`.*

Remove assignments to `AndroidComposeUiFlags.isForceChildLayoutAfterMeasurementEnabled` when upgrading. The flag controlled whether measured Android child views always received a layout call during the same layout pass. [Flag removal](https://android-review.googlesource.com/#/q/I7fd257b27134a6855328919afb98c427f016be50) · [Layout behavior](https://android-review.googlesource.com/#/q/Ib4fe9663b7b13312cb9258a65edddd45016eaeec)

### Android click sounds (1.13.0-alpha01)

*Source: `jetpack-compose-1.8.1-compose-foundation-releases-part-001`.*

Clickable Compose elements now play Android interaction sound effects automatically. [Click sound change](https://android-review.googlesource.com/#/q/Ia72f88c95decc66b7d4aae212f4805989074d0be)

### Android clipboard interop (1.12)

*Source: `compose-ui-releases-part-001`.*

Use the Android `Clipboard.nativeClipboardManager` extension in place of `Clipboard.nativeClipboard`. Replace the deprecated `NativeClipboard` alias with `android.content.ClipboardManager`, and use the `AndroidClipboard` interface to supply a mock in tests.

### Android clipboard service lookup (1.11.0-beta02)

*Source: `jetpack-compose-1.8.1-compose-ui-releases-part-001`.*

`Clipboard` and `ClipboardManager` request the Android clipboard service on their first method call. In tests that substitute the system service, set up the substitute before that call. [Clipboard lookup change](https://android-review.googlesource.com/#/q/If0016b703b6f2b465c8e7cee444077888393177e)

### Android rendering surfaces (1.6)

*Source: `compose-foundation-releases-part-002`.*

Use `AndroidExternalSurface` for a `SurfaceView`-backed rendering surface with an independent Z order. Use `AndroidEmbeddedExternalSurface` for a `TextureView`-backed surface when the rendered content needs to be composited and transformed within the UI.

### Android UI mode constants

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-001`.*

Replace references to the prerelease `UiModes` object with `AndroidUiModes` when using constants accepted by the `UiMode` annotation. [Constant rename](https://android-review.googlesource.com/#/q/Ia0a77c5e36cf9e7f62b42c2d01d69e750d00286d)

### Cache windows in lazy lists (1.9.1)

*Source: `jetpack-compose-1.9.0-compose-foundation-releases-part-001`.*

On the 1.9 release line, use Foundation 1.9.1 or later for lazy lists using `LazyLayoutCacheWindow`. This release fixes a crash in that configuration. [Lazy list cache fix](https://android-review.googlesource.com/#/q/c39f5f3af766384c4517d9e4f684840239b1d5ab)

### Cache windows on lazy grid state (1.9.0)

*Source: `jetpack-compose-1.8.3-compose-foundation-releases-part-001`.*

In Foundation 1.9, pass a `LazyLayoutCacheWindow` to `LazyGridState` or `rememberLazyGridState` to configure the grid's cache around the viewport. [Lazy grid cache window overloads](https://android-review.googlesource.com/#/q/I511510d5db20c6c810b1ff4872db6ff3af8738e5)

```kotlin
@OptIn(ExperimentalFoundationApi::class)
@Composable
fun CachedGrid(window: LazyLayoutCacheWindow, content: LazyGridScope.() -> Unit) {
    LazyVerticalGrid(
        columns = GridCells.Fixed(2),
        state = rememberLazyGridState(cacheWindow = window),
        content = content,
    )
}
```

### Clipboard entries (1.7)

*Source: `compose-foundation-releases-part-002`.*

Read `clipboardManager.getClip()?.clipMetadata` for metadata and use a null result from `getClip()` to detect an empty clipboard. Call `clipboardManager.setClip(null)` to clear it.

### Haptic feedback (1.8.0)

*Source: `1.8.0`.*

On Android, `LocalHapticFeedback` supplies feedback when the vibrator reports support. New types include `Confirm`, `Reject`, `ContextClick`, `GestureEnd`, `GestureThresholdActivate`, `SegmentFrequentTick`, `SegmentTick`, `ToggleOn`, `ToggleOff`, and `VirtualKey`.

### Haptic feedback on older Android versions

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-001`.*

Compose uses `ViewCompat` fallback behavior when requesting newer haptic feedback constants on Android versions that lack them. [Haptic fallback](https://android-review.googlesource.com/#/q/Ib5a00de6fb838ff6501d5c6a0213aa9badf59cdf)

### Interaction sounds (1.12.0)

*Source: `1.12.0`.*

Compose plays click and navigation sounds according to Android system sound settings. Disable them for a subtree with `SoundEffectOnInteraction` from `androidx.compose.ui.platform`.

```kotlin
SoundEffectOnInteraction(enabled = false) {
    Button(onClick = {}) { Text("Silent button") }
}
```

### Lazy list and staggered grid cache windows

*Source: `2026-11-jetpack-compose-release-notes-supplement-1`.*

Move `LazyLayoutCacheWindow` configuration from the scroll state holder, such as `rememberLazyListState`, to the lazy layout composable. The default prefetch window ahead of the visible items is sized from the viewport, and custom ahead and behind windows control prefetching and offscreen retention. [Release notes](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release)

### Long screenshots in scroll containers (1.7.0-alpha06 to alpha07)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

Alpha06 adds Android scroll capture for Compose scroll containers behind `ComposeFeatureFlag_LongScreenshotsEnabled`. Alpha07 removes the opt-in flag and fixes sticky header rendering in long screenshots of `LazyColumn`. [Scroll capture](https://android-review.googlesource.com/#/q/I2b0552d34c530b127d64ac58f48a0fa399b3edde) · [Flag removal](https://android-review.googlesource.com/#/q/I28648d10fcd1293913a289ea21e64611248693a6) · [Sticky headers](https://android-review.googlesource.com/#/q/I8d239dddc5301c16a76b348edfab482adcdd157d)

### Nested scroll delta interop

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-001`.*

The experimental `isNestedScrollInteropIntegerPropagationEnabled` flag controls integer scroll delta propagation between Compose and the Android View system. [Nested scroll interop flag](https://android-review.googlesource.com/#/q/If83167b8ea1aff41f6dd6ff823a2d43c6bb86f65)

### Nested scrolling between Compose and Views (1.2.0-alpha07 to alpha08)

*Source: `compose-ui-releases-part-003`.*

Alpha07 lets a Compose child send nested-scroll deltas to a cooperating View parent. Alpha08 adds the reverse direction, so a Compose parent can receive deltas from a nested-scrolling View child.

### Shared coroutine context and window information (1.11.0-alpha05)

*Source: `jetpack-compose-1.8.2-compose-ui-releases-part-001`.*

With `AndroidComposeUiFlags.isSharedComposeViewContextEnabled` enabled, `ComposeView` instances sharing a `ComposeViewContext` share its `CoroutineContext`. In this alpha, `AndroidComposeUiFlags.isSharedWindowInfoEnabled` controls whether `WindowInfo` also comes from the shared context. [Coroutine context sharing](https://android-review.googlesource.com/#/q/I9364d1ce727c0ebbdad7aa29ae454bed0ae418c5) · [WindowInfo sharing](https://android-review.googlesource.com/#/q/I3b364aecc1ff6966a5e3d7f3dc88281e40d26b18)

### System dark theme (0.1.0-dev16)

*Source: `compose-foundation-releases-part-003`.*

`isSystemInDarkTheme()` follows the system dark theme setting. On versions before Android 10 it now ignores battery saver, so toggling battery saver alone leaves the theme result unchanged.

### Window-scoped recomposition (1.0.0-alpha12)

*Source: `compose-foundation-releases-part-003`.*

`AbstractComposeView` gets a window-scoped recomposer tied to the window's `ViewTreeLifecycleOwner`; recomposition and `withFrameNanos` animation ticks pause while the host lifecycle is stopped. Replace process-level observation through `Recomposer.current()` with `Recomposer.runningRecomposers`, a `StateFlow` of read-only `RecomposerInfo` values.

## Window geometry, insets, and system state

### Common-code inset ruler type (1.9.0-beta01)

*Source: `jetpack-compose-1.9.0-compose-ui-releases-part-001`.*

Replace the earlier `InsetsRulers` type with `WindowInsetsRulers`. The renamed type is available in common code, so shared layout code can use it in inset-aware placement. [Inset ruler type change](https://android-review.googlesource.com/#/q/I2f0c6aebeca80fc181e843da78743bf2a5289501)

### ComposeView inset consumption (1.9.0)

*Source: `1.9.0`.*

`AbstractComposeView.consumeWindowInsets` now defaults to `false`, letting child views receive insets adjusted for their size and position. Set `composeView.consumeWindowInsets = true` on a host that should consume them.

### Display cutout insets (material3-1.4.0)

*Source: `material3-1.4.0`.*

Defaults for inset-aware Material 3 components now account for `WindowInsets.displayCutout`. Pass explicit `windowInsets` to a component when you handle the cutout in your own layout.

### Host window focus (1.0.0-alpha08)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

`WindowManager.isWindowFocused` reports whether the Compose host window has focus. Use `WindowFocusObserver.onWindowFocusChanged` when code needs a callback as that state changes. [Window focus API](https://android-review.googlesource.com/#/q/I53b2a702b81215dc5a5536144a752e1c93ab056e)

### Keyboard inset animation (1.2.0-beta03 and 1.4.0-alpha01)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

`WindowInsets.ime` reports keyboard insets from Android API 23 and animates them from API 30. Use `WindowInsets.imeAnimationSource` and `WindowInsets.imeAnimationTarget` to read the start and end insets during the animation. [Platform support](https://android-review.googlesource.com/#/q/Ia7fc002bde64074be7a176121483bff3017f24a8) · [Animation endpoints](https://android-review.googlesource.com/#/q/I356f1bac4ac4ff311573eb8df7227098b9186c20)

### Stable window inset ruler opt-out (1.12.0-alpha01)

*Source: `jetpack-compose-1.11.3-compose-ui-releases-part-001`.*

Remove the experimental opt-in if it was needed solely for `ComposeView.disableWindowInsetsRulers()`. [Ruler opt-out stabilization](https://android-review.googlesource.com/#/q/Ia81a51bcc17a5447dbc8683926ca4dd973e1b46c)

### System cross-window blur state

*Source: `2026-11-jetpack-compose-release-notes-supplement-1`.*

Read `WindowInfo.isCrossWindowBlurEnabled` to decide whether to use cross-window blur or show a fallback. [Release notes](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release)

### Window geometry (1.10.0)

*Source: `1.10.0`.*

Read `WindowInsets.cutoutPath` for the shape of the display cutout. `WindowInfo` also provides the container size in dp for layout decisions.

### Window inset animation API

*Source: `compose-foundation-releases-part-001`.*

Migrate the prerelease ruler API’s `WindowInsetsAnimationProperties` and `getAnimationProperties()` to `WindowInsetsAnimation` and `getAnimation()`. The `WindowInsets` visibility and animation APIs become stable in 1.13.0-alpha01.

### Window inset compatibility switch

*Source: `jetpack-compose-1.10.0-compose-foundation-releases-part-001`.*

Set `ComposeFoundationLayoutFlags.isWindowInsetsOptimizationEnabled = false` if an upgrade changes inset behavior and the layout needs the previous implementation. [Window inset switch](https://android-review.googlesource.com/#/q/I8e9129e7cdafc6bc4da61c0b3c0883dbf5376ef5)

### Window inset recalculation (1.8.0)

*Source: `1.8.0`.*

Apply `Modifier.recalculateWindowInsets()` to a positioned container so its descendants can use inset padding when an ancestor already positioned it relative to the insets without consuming them.

### Window inset rulers (1.9.0)

*Source: `1.9.0`.*

Use `WindowInsetsRulers.innermostOf()` to combine inset rulers and `maximum` to get bounds regardless of visibility, with ruler values provided only where insets overlap the `ComposeView` content. Read display cutout bounds with `getDisplayCutoutBounds()` from `PlacementScope`.

### Window inset rulers (1.11.0)

*Source: `1.11.0`.*

Replace the removed `ComposeUiFlags.areWindowInsetsRulersEnabled` flag with `composeView.disableWindowInsetsRulers()` on each host where rulers should be disabled.

### Window inset rulers temporarily disabled (1.9.0-alpha02)

*Source: `jetpack-compose-1.8.1-compose-ui-releases-part-001`.*

`WindowInsetsRulers` are disabled in this alpha. Use the existing `WindowInsets` APIs for inset-aware layout when targeting this build. [Ruler disablement](https://android.googlesource.com/platform/frameworks/support/+/ba709fb65635975c04fdc78ca9ecb09a0f8d1402)
