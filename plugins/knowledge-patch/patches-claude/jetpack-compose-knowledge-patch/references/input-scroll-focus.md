# Input, Scrolling, and Focus

Use the version labels in headings and prose to scope each migration. Source identifiers are attributions.

## Click targets, indications, and press feedback

### Combined click modifier migration (1.8)

*Source: `jetpack-compose-1.8.0-compose-foundation-releases-part-001`.*

Replace direct use of the removed experimental `CombinedClickableNode` with `Modifier.combinedClickable`. [Node removal](https://android-review.googlesource.com/#/q/I4b658dabfefb13eb5bff42029502486ab89b7a6f)

### Custom indication drawing (1.0.0-alpha12 to beta01)

*Source: `compose-foundation-releases-part-003`.*

Supply an `Indication` instance to `LocalIndication` in place of a factory lambda. Move interaction-driven animation and state changes to `rememberUpdatedIndication`, keep `IndicationInstance.drawIndication()` focused on drawing, and pass an explicit `indication` to `Modifier.indication`.

### Custom indications (1.9.0)

*Source: `1.9.0`.*

On recompilation, the overloads of `clickable`, `combinedClickable`, `selectable`, `toggleable`, and `triStateToggleable` that read `LocalIndication` will crash with legacy `Indication` implementations. Migrate to `IndicationNodeFactory`, pass the legacy instance to an overload with an explicit `indication` parameter, or temporarily set `ComposeFoundationFlags.isNonComposedClickableEnabled = false`.

### Immediate tap dispatch (1.8.0)

*Source: `1.8.0`.*

Tap gesture detectors now dispatch coroutines immediately by default. To restore the previous dispatch timing, set `ComposeFoundationFlags.isDetectTapGesturesImmediateCoroutineDispatchEnabled = false`.

### Interaction events (1.0.0-beta01)

*Source: `compose-foundation-releases-part-003`.*

Replace `interactionState = remember { InteractionState() }` with `interactionSource = remember { MutableInteractionSource() }`. Migrate `Interaction.Pressed in interactionState` to `interactionSource.collectIsPressedAsState()` and collect `interactionSource.interactions` when you need the individual events.

### Press feedback in draggable containers (1.11.0)

*Source: `1.11.0`.*

With `isDelayPressesUsingGestureConsumptionEnabled`, containers that handle drag gestures can delay press feedback while the gesture is resolved. This now includes containers built with `Modifier.draggable`.

### Press feedback in scrollable content (1.0.0-beta08)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

`clickable` and `toggleable` delay the ripple by a tap timeout in scrollable content, allowing the gesture to become a scroll or drag before showing press feedback. [Press feedback change](https://android-review.googlesource.com/#/q/Ia27044999597dd9411344119a7b77180943d9a25)

### Repeated long clicks on deep presses (1.11.0-alpha06)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-001`.*

If a deep press triggers repeated `combinedClickable` long clicks on this alpha, set `ComposeFoundationFlags.isNonSuspendingPointerInputInCombinedClickableEnabled = false`. [Release notes](https://developer.android.com/jetpack/androidx/releases/compose-foundation#1.11.0-alpha06)

### Ripple indication for clicks (0.1.0-dev15)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Remove the deprecated `Modifier.ripple` when migrating a click target. With `MaterialTheme` in scope, `clickable` supplies the default ripple. For a custom color, size, or bounded ripple, pass a `RippleIndication` through the `indication` parameter. [Ripple migration](https://android-review.googlesource.com/#/q/I663b2fcbdc3079343b54dcf713f5d467e39b87a5)

### Tap arbitration across nodes (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

`DoubleTapGestureFilter` now disambiguates `SingleTapGestureFilter` across the tree, including filters attached to different nodes.

## Drag anchors and fling behavior

### Anchored drag overscroll deltas (1.8)

*Source: `jetpack-compose-1.8.0-compose-foundation-releases-part-001`.*

An `OverscrollEffect` supplied to `Modifier.anchoredDraggable` receives deltas restricted to the drag axis. Remove cross-axis filtering added to work around the earlier two-dimensional deltas. [Overscroll delta fix](https://android-review.googlesource.com/#/q/Ie52c0db5e85eef359cf82b2f88713a31cf6802f4)

### Anchored drag state (1.7)

*Source: `compose-foundation-releases-part-002`.*

Observe `settledValue` when work should happen only after settling at an anchor, since `currentValue` now changes as the drag crosses anchors. During a drag, `targetValue` changes at the midpoint between anchors regardless of the configured positional threshold, and the horizontal modifier reverses drag deltas by default in RTL.

### Anchored draggable destinations (1.8.0)

*Source: `1.8.0`.*

`AnchoredDraggableState` deprecates `confirmValueChange`. Omit unavailable destinations from the active anchor set and use an `OverscrollEffect` for feedback when the user drags toward an unavailable destination.

### Confirmation callbacks in anchored drags (1.10.0-alpha02)

*Source: `jetpack-compose-1.9.0-compose-foundation-releases-part-001`.*

`Modifier.anchoredDraggable` again invokes `confirmValueChange` for callers that still supply the callback. [Anchored drag callback fix](https://android-review.googlesource.com/#/q/Iff7cc0e6a7da0b37b69e59d3578928f9c2c654ab)

### Custom fling behavior (1.0.0-beta01 to beta05)

*Source: `compose-foundation-releases-part-003`.*

Replace `FlingConfig` with `FlingBehavior` to implement a custom suspending fling. Handle `initialVelocity == 0f` in `performFling`, which can be called at zero velocity from beta03, and ensure implementations meet the `@Stable` contract from beta05.

### Drag priority in nested draggables (1.11.0-alpha05)

*Source: `jetpack-compose-1.9.0-compose-foundation-releases-part-001`.*

With `isNestedDraggablesTouchConflictFixEnabled` enabled, nested draggables favor vertical drags when the gesture could be claimed on either axis. [Nested drag conflict behavior](https://android-review.googlesource.com/#/q/I273c7a603dcbbd0fe302c7e4589343bbdae26bb9)

### Draggable event consumption (1.13.0-alpha01 and alpha02)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

`isDraggableZeroDeltaConsumptionEnabled` controls the handling of zero-delta events. With `ComposeFoundationFlags.isDraggableInitialPassConsumptionFixEnabled` enabled, a down event consumed during the initial pass starts dragging immediately in the main pass. [Zero-delta flag](https://android-review.googlesource.com/#/q/I50eb1d11564c198bd8e73d3bd52053f7270ce605) · [Initial-pass flag](https://android-review.googlesource.com/#/q/I6a77fa35639d31a932f336f77306d67869d50864)

### Empty draggable anchors (1.10.0-alpha01)

*Source: `compose-foundation-releases-part-001`.*

Custom `DraggableAnchors` implementations should return `Float.NaN` from both `minPosition()` and `maxPosition()` when empty. Callers should check for `NaN` before using these values as bounds.

### Fling continuation in nested scrolling (1.9.0)

*Source: `jetpack-compose-1.8.3-compose-foundation-releases-part-001`.*

The `isFlingCancellationWithNestedScrollFixEnabled` flag restores fling continuation for nested scrollables whose child remains in composition. [Nested fling behavior](https://android-review.googlesource.com/#/q/I467f4a8974a752d63bd3d6ab62e6eb751f5e2ccc)

### Fling velocity after a drag (1.7.2)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

`Modifier.draggable` accounts for the initial down event when calculating fling velocity. This fixes flings that were slower than expected. [Drag fix](https://developer.android.com/jetpack/androidx/releases/compose-foundation#1.7.2)

### Frequently changing anchored drag state

*Source: `jetpack-compose-1.10.0-compose-foundation-releases-part-001`.*

`AnchoredDraggableState.offset`, `requireOffset()`, and `progress` are marked `@FrequentlyChangingValue`. Read the offset in a placement lambda when it only affects placement. [Anchored drag annotations](https://android-review.googlesource.com/#/q/I0553910e71876e3354ee4f94080d5fecfd8cb032)

### Minimum fling velocity (1.9.0-alpha03)

*Source: `jetpack-compose-1.11.2-compose-ui-releases-part-001`.*

Read `LocalViewConfiguration.current.minimumFlingVelocity` when a custom gesture handler needs the configured lower bound for starting a fling. [Fling velocity threshold](https://android-review.googlesource.com/#/q/I11aab07292b0c3545149da8b4ac88bdc24154ae1)

### Nested gesture and fling handoff (1.8.0)

*Source: `1.8.0`.*

An ancestor drag handler can pick up a gesture after its child gives it up. A nested scrollable that hits its bounds passes on its remaining fling velocity, and detaching a scrollable during a fling now cancels the fling and dispatches `onPostFling` with the remaining velocity.

### Snap fling overshoot (1.10.0)

*Source: `1.10.0`.*

A bouncy spring passed as `snapAnimationSpec` can now overshoot during the final snap. The approach phase still clamps overshoot.

### Trackpad scroll flings (1.11.0-beta01)

*Source: `jetpack-compose-1.9.4-compose-foundation-releases-part-001`.*

Trackpad scrolling can now continue as a fling after the scroll gesture ends. [Trackpad fling support](https://android-review.googlesource.com/#/q/I55f8a17d6c2578003c20f263ae459acfc155406a)

## Focus routing, bounds, and restoration

### Cancelling focus entry or exit (1.8.0-alpha08)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-001`.*

In a `FocusProperties.onEnter` or `onExit` callback, call `cancelFocusChange()` to block the pending focus move. This replaces `FocusEnterExitScope.cancelFocus()`. [Focus callback rename](https://android-review.googlesource.com/#/q/I89959589e5302fbda9782426938cade81a96f65e)

### Custom focus rectangle

*Source: `jetpack-compose-1.10.0-compose-foundation-releases-part-001`.*

Set `FocusProperties.focusRect` when only part of a focusable layout should count for focus traversal and for keeping the focused item in view during scrolling. [Focus rectangle API](https://android-review.googlesource.com/#/q/Id6555453fe54b4a11db6a6ff90ebaa486b02f395)

```kotlin
val modifier = Modifier
    .focusProperties { focusRect = Rect(0f, 0f, 80f, 40f) }
    .focusable()
```

### Empty focus bounds in Android interop (1.8.3)

*Source: `compose-ui-releases-part-002`.*

A `ComposeView` with no focusable content returns an empty focus rectangle, so Android focus search can skip it when handling actions such as IME Next. Remove references to the retired `ComposeUiFlags.isGetFocusedRectReturnEmptyEnabled` flag.

### Experimental focus modifiers (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Replace `FocusModifier` with `Modifier.focus`, `Modifier.focusRequester`, and `Modifier.focusObserver` for attaching, requesting, and observing focus. Opt in with `@OptIn(ExperimentalFocus::class)` and migrate `FocusState` and `FocusDetailedState` to `FocusState2`.

### Experimental focus tracking flag (1.9.0-beta02)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

Remove overrides of the experimental `isTrackFocusEnabled` flag when upgrading from a build that exposed it. [Focus tracking flag removal](https://android-review.googlesource.com/#/q/I003fd13c5c0c5a6062ab86d6d23a050bd4ab907e)

### Extensible focus, pointer, and accessibility values (1.0.0-beta07 to beta09)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-003`.*

`KeyEventType` and `FocusDirection` become inline classes in beta07, `PointerType` follows in beta08, and `Role` and `LiveRegionMode` follow in beta09. Use the named constants and add an `else` branch to `when` expressions that depended on enum exhaustiveness. [Key events](https://android-review.googlesource.com/#/q/Id670a0f006c4219bbedef9e4f1b01e703b89cb2d) · [Focus direction](https://android-review.googlesource.com/#/q/Ib6d03c672268e89eb67b5f3de7c29763872f5686) · [Pointer types](https://android-review.googlesource.com/#/q/If50588eb1ea4ed4bafbcbd00689e57c09b021232) · [Accessibility values](https://android-review.googlesource.com/#/q/Id189080b0537dde66639fc87f08ec5f46a449a97)

### Focus entry, exit, and restoration (1.8.0)

*Source: `1.8.0`.*

Migrate `FocusProperties.enter` and `exit` to `onEnter` and `onExit`, whose callbacks use a receiver scope. `Modifier.focusRestorer(fallback = requester)` takes a non-null `FocusRequester` and defaults to `FocusRequester.Default`, and both `FocusRequester` and `FocusTargetModifierNode` accept a `FocusDirection` in `requestFocus`.

### Focus event dispatch opt-out (1.10.0-beta01)

*Source: `jetpack-compose-1.8.3-compose-ui-releases-part-001`.*

Compose uses optimized focus change dispatch by default. Set the feature flag `isOptimizedFocusEventDispatchEnabled = false` to restore the previous dispatch behavior. [Focus dispatch flag](https://android-review.googlesource.com/#/q/I919fb47196d36a3d7425e082098b0ce0b3d3b0e6)

### Focus in custom modifier nodes (1.10.0)

*Source: `1.10.0`.*

`FocusTargetModifierNode.requestFocus()` can now transfer focus to a child when the node itself cannot take focus. Use `DelegatableNode.requestFocusForChildInRootBounds()` to request focus on a child overlapping a rectangle in root coordinates.

### Focus restoration after reuse or repeated saves

*Source: `jetpack-compose-1.11.2-compose-ui-releases-part-001`.*

Compose UI 1.11.0-beta02 restores focus when lazy containers reuse focus nodes or groups. In 1.12.0-alpha03, `focusRestorer` also restores focus correctly after multiple save calls for the same layout. [Lazy focus reuse](https://android-review.googlesource.com/#/q/I18d3632de3a3e9b54650de40b90dc0622f2b4e7f) · [Repeated focus saves](https://android-review.googlesource.com/#/q/I10277d5126ca12f3e93858d2c1cf0dc2f54f53eb)

### Focus restoration and item keys (1.9.0-alpha01)

*Source: `compose-ui-releases-part-002`.*

`focusRestorer` no longer pins the previously focused item in this alpha. Give lazy items stable keys so a restored item retains its composition identity after it scrolls out of view or moves.

### Focus search in lazy layouts (1.8.2)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-001`.*

Foundation 1.8.2 fixes a division-by-zero crash when a lazy layout calculates how many offscreen items to load during focus search. The fix covers all layouts backed by `LazyLayoutBeyondBoundsState`. [Focus search fix](https://android-review.googlesource.com/#/q/I09bae509c111236b9db1426a80a46f0af6f0344a)

### Focus search in local coordinates (1.13.0-alpha02)

*Source: `jetpack-compose-1.11.3-compose-ui-releases-part-001`.*

Use `requestFocusForChildInLocalBounds` when the focus-search rectangle is in the calling node’s local coordinate space. [Local bounds helper](https://android-review.googlesource.com/#/q/Ib1a485a91e8612ef1e2f70f67d9ea71a6a6a6964)

### Focus targets and observers (1.0.0-alpha09 to beta08)

*Source: `compose-foundation-releases-part-003`.*

Replace `focusObserver` with `onFocusChanged` or `onFocusEvent`. In beta08, replace `focusModifier()` with `focusTarget()` and update enum-based handlers for the new `FocusState` interface.

### Focused bounds queries (1.13.0-alpha01)

*Source: `compose-foundation-releases-part-001`.*

`Modifier.onFocusedBoundsChanged` is now a no-op. Call `FocusTargetModifierNode.getFocusedRect()` when you need the focused bounds.

### Focused rectangles in custom editors (1.2.0-alpha03)

*Source: `compose-ui-releases-part-003`.*

`TextInputSession.notifyFocusedRect` and `TextInputService.notifyFocusedRect` are deprecated and no longer called. Use `BringIntoViewRequester` to keep the focused editor or its target rectangle visible.

### Focused view removal flag (1.9.0-alpha04)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

Remove assignments to the deprecated `ComposeUiFlags.isRemoveFocusedViewFixEnabled` flag. Compose now ignores its value. [Focused view flag deprecation](https://android-review.googlesource.com/#/q/I5032840c5419ce8802619df0cfc5226d9fdd62ea)

### Indirect pointer naming and mouse or touchpad focus clearing

*Source: `1.10.0`; `jetpack-compose-1.11.2-compose-ui-releases-part-001`.*

In Compose 1.10.0, the indirect touch APIs were renamed to indirect pointer APIs. A mouse or touchpad press inside a `ComposeView` but outside the focused node clears focus by default; this behavior is also documented for 1.10.0-alpha01. Set `composeView.isClearFocusOnPointerDownEnabled = false` to preserve focus on those presses.

[Focus clearing behavior](https://android-review.googlesource.com/#/q/I6322b0a63e80042f6a558104d0684443e5dc161f)

### Initial focus in non-touch mode

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-001`.*

Set `ComposeUiFlags.isInitialFocusOnFocusableAvailable = true` to let Compose assign initial focus when a focusable item becomes available in non-touch mode, such as when navigating with a keyboard or D-pad. [Initial focus flag](https://android-review.googlesource.com/#/q/Ib9178bdb9380090a7fadbee553d8a6d6603938e9)

### Opting out of child focus routing

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-001`.*

Set `ComposeUiFlags.isRequestFocusOnNonFocusableFocusTargetEnabled = false` to keep requests to a non-focusable `FocusTargetModifierNode` from being forwarded to its children. [Focus routing flag](https://android-review.googlesource.com/#/q/Icca5ccb8c6c4e4960cbc42af724532d62cf5b84a)

### Text field focus callbacks (0.1.0-dev17)

*Source: `compose-ui-releases-part-004`.*

Move `TextField`'s removed `onFocusChanged` callback to `Modifier.focusObserver`. Update callbacks from `FocusState2` to its replacement, `FocusState`.

## Lazy layouts, paging, and prefetch

### Custom lazy layout prefetching (1.9.0)

*Source: `1.9.0`.*

For custom layouts built with the now-stable `LazyLayout`, `LazyLayoutItemProvider`, and `LazyLayoutMeasureScope`, use `LazyLayoutPrefetchState()` with `schedulePrecomposition` or `schedulePrecompositionAndPremeasure`. Compose handles scheduling internally, and custom `PrefetchScheduler` implementations are deprecated.

### Custom pager flings (1.6–1.7)

*Source: `compose-foundation-releases-part-002`.*

Pager accepts `TargetedFlingBehavior`, whose `performFling` callback reports the remaining distance to the target. For a custom scroll driven by `PagerState.scroll`, call `updateTargetPage` within the scroll block to publish the intended destination and `updateCurrentPage` to jump to a page during the operation.

### Disposal of offscreen lazy items (1.0.0-beta07)

*Source: `jetpack-compose-1.11.1-compose-runtime-releases-part-002`.*

`LazyColumn` and `LazyRow` can keep up to two previously visible items composed after they scroll offscreen, delaying item disposal. [Lazy item lifetime change](https://android-review.googlesource.com/#/q/Ie5555c9a7031dc9bd31f452a0ed9b28d8a337f5f)

### Drag sources in lazy lists (1.9.0-rc01)

*Source: `jetpack-compose-1.8.0-compose-ui-releases-part-001`.*

Lazy list items using `Modifier.dragAndDropSource` no longer disappear prematurely when the list scrolls. [Lazy list drag source fix](https://android-review.googlesource.com/#/q/dc3bcd33dbcbeb32ce9c2815a4ed3c1ade234b29)

### Initial viewport in custom prefetch strategies (1.9.0)

*Source: `jetpack-compose-1.8.0-compose-foundation-releases-part-001`.*

`LazyListPrefetchStrategy.onVisibleItemsUpdated` and `LazyGridPrefetchStrategy.onVisibleItemsUpdated` now report the initial visible items. Custom strategies can use that callback to initialize prefetch before the user scrolls. [Initial viewport callback](https://android-review.googlesource.com/#/q/If2cfa51541b20f0646131241beb215e6e8c1f671)

### Keeping lazy items composed (1.4)

*Source: `compose-foundation-releases-part-002`.*

Call `LocalPinnableContainer.current?.pin()` to keep the current lazy item composed after it scrolls out of view. Call `release()` on the returned handle once the item can be disposed.

### Key lookup in custom lazy layouts

*Source: `jetpack-compose-1.10.0-compose-foundation-releases-part-001`.*

Use `LazyLayoutKeyIndexMap` and its default factory to map between item keys and indices in a custom `LazyLayoutItemProvider`. [Key-index map API](https://android-review.googlesource.com/#/q/I4fd0c2861acc2d0eb69d3be619a5fa9c3464d539)

### Lazy cache refill without scrolling (1.13.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

The cache ahead of the viewport now refills if the visible item count changes while the scroll position stays fixed. Set `isCacheWindowLookaheadCheckEnabled = false` to disable the check. This flag was originally named `isCacheWindowVisibleItemCountCheckEnabled`. [Refill behavior](https://android-review.googlesource.com/#/q/I67b5a376315654b34a988d1e5141b2b251cfbd01) · [Flag rename](https://android-review.googlesource.com/#/q/I2ea06145059191d1fb9c5dffd1822c82944a7c61)

### Lazy grid cache configuration (1.13.0-alpha01)

*Source: `compose-foundation-releases-part-001`.*

Pass `LazyLayoutCacheWindow` to the lazy grid composable. Passing a cache window or a `LazyGridPrefetchStrategy` through `LazyGridState` is deprecated, and `LazyLayoutCacheWindow` is now stable.

### Lazy list DSL migration (1.0.0-alpha09 to alpha12)

*Source: `compose-foundation-releases-part-003`.*

Replace `LazyColumnFor` and `LazyRowFor` and their indexed variants with `LazyColumn` or `LazyRow` and `items` or `itemsIndexed` inside the DSL. Import the list or array extension explicitly, such as `androidx.compose.foundation.lazy.items`, and add `key = { item -> item.id }` in alpha12 so remembered state follows reordered items.

### Lazy list names and viewport sizing (0.1.0-dev16)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Rename `LazyColumnItems` to `LazyColumnFor` and `LazyRowItems` to `LazyRowFor`. Use the fill-parent modifiers from the item’s `LazyItemScope` to match the viewport along the scrolling axis, where the item is measured with an unbounded maximum and `Modifier.fillMaxSize()` cannot fill that axis. [List renames](https://android-review.googlesource.com/#/q/I84f843793994276f1ccb9f21464c4b74629aaf12) · [Item scope](https://android-review.googlesource.com/#/q/Ibd3b21685641c22f7deaab1bb71785d8d6135058)

### Lazy list position after removals (1.0.0-alpha04)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

When a data change removes the visible item near the end of `LazyColumnFor` or `LazyRowFor`, the list scrolls back to keep remaining items visible and avoid trailing empty space. [Scroll adjustment](https://android-review.googlesource.com/#/q/I220abfb686295685653eb28019318ea671eb6755)

### Lazy scrolling with AdapterList (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

`AdapterList` composes and lays out only visible items. This release supports vertical lists and has limited handling of changes to its children.

### LazyLayout item provider lambda (1.6.0-alpha03)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

Pass a lambda that returns the current `LazyLayoutItemProvider` when migrating from the deprecated overload that accepted the provider object directly. [Provider lambda](https://android-review.googlesource.com/#/q/I42a5a3d5933deaccac5b5fc6df15c47194cf8b05)

```kotlin
LazyLayout(itemProvider = { provider }, measurePolicy = measurePolicy)
```

### Negative offsets in lazy scrolling (1.1.0-rc01 and 1.2.0-alpha04)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

`scrollToItem` and `animateScrollToItem` accept negative offsets on `LazyListState` from 1.1.0-rc01 and on `LazyGridState` from 1.2.0-alpha04. [List offsets](https://android-review.googlesource.com/#/q/Iceb907f268a19db3e9315154ebd136764ad975a3) · [Grid offsets](https://android-review.googlesource.com/#/q/I025c608ce2eef36f90ad657bba78229b62bcd725)

### Nested scrolling in reverse-layout pagers (1.11.0-beta02)

*Source: `jetpack-compose-1.9.4-compose-foundation-releases-part-001`.*

Use `isReverseLayoutNestedScrollConnectionInPagerFixEnabled` to control the nested-scroll fix for pagers configured with `reverseLayout = true`. [Pager fix flag](https://android-review.googlesource.com/#/q/I07404a4390573e7b338e7a971060199a2d32f58e)

### Non-scroll caching option (1.13.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Rename references to `enableNonScrollCaching` to `isNonScrollCachingEnabled`. [Option rename](https://android-review.googlesource.com/#/q/I7a54b2932575c999f7c0a9ead983a6aeb0e954d5)

### Pager bring-into-view policy (1.13.0-alpha01)

*Source: `compose-foundation-releases-part-001`.*

Pass `bringIntoViewSpec` directly to `HorizontalPager` or `VerticalPager` to override how it scrolls a child into view. `LocalBringIntoViewSpec` also becomes stable on Android.

### Pager prefetch default

*Source: `jetpack-compose-1.10.0-compose-foundation-releases-part-001`.*

The one-viewport prefetch cache introduced in alpha01 was disabled in rc01 via `isCacheWindowForPagerEnabled`. The 1.10.0 default is to prefetch one item in the scroll direction. [Cache window introduction](https://android-review.googlesource.com/#/q/I4d45ece5bab78dc241618d29d3701e5463789aa6) · [Default change](https://android-review.googlesource.com/#/q/Iffdec7dd9d2c7f8f967f0e8d415a1dd9bade7341)

### Pausable composition in prefetch (1.10.6)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

`ComposeFoundationFlags.isPausableCompositionInPrefetchEnabled` now defaults to `false` in the 1.10 release line. [Prefetch default](https://android-review.googlesource.com/#/q/I739608e313cf41b74bee5ea900951b6c28652b85)

### Results from custom lazy prefetch (1.9.0)

*Source: `jetpack-compose-1.9.0-compose-foundation-releases-part-001`.*

Custom `LazyListPrefetchStrategy` and `LazyGridPrefetchStrategy` implementations can use the prefetch result scopes to read the indices and sizes of prefetched items when prefetch completes. [Prefetch result scopes](https://android-review.googlesource.com/#/q/Iad80ca8c87d1d2823f87cb40fc81579c4f6f484c)

### Staggered grid prefetch default (1.13.0-alpha01)

*Source: `jetpack-compose-1.12.0-compose-foundation-releases-part-001`.*

Lazy staggered grids use a cache window for prefetch. Set `isUsingCacheWindowInStaggeredGrids = false` to restore the previous prefetch behavior. [Staggered grid cache](https://android-review.googlesource.com/#/q/I1c70d5a1df9d903c161ea016fd86cf32c9cd2481)

## Pointer, keyboard, and gesture input

### Android motion events in Compose (0.1.0-dev16)

*Source: `jetpack-compose-1.10.0-compose-ui-releases-part-004`.*

Use `PointerInteropModifier` to receive Android `MotionEvent` objects in Compose when integrating code that handles input like an Android View. [Pointer interop API](https://android-review.googlesource.com/#/q/Ieb08cb00b2a70e3b4263640200cb2219b1fa728c)

### Axis-specific pointer slop (1.9.0)

*Source: `jetpack-compose-1.8.0-compose-foundation-releases-part-001`.*

Custom pointer input handlers can await slop on one axis with the public `awaitHorizontalPointerSlopOrCancellation` and `awaitVerticalPointerSlopOrCancellation` APIs. Consume the change in the callback when claiming the gesture. [Pointer slop APIs](https://android-review.googlesource.com/#/q/I6968be9620a13a21deb2cd4c3201bc3ca0f72353)

```kotlin
Modifier.pointerInput(onHorizontalSlop) {
    awaitEachGesture {
        val down = awaitFirstDown()
        awaitHorizontalPointerSlopOrCancellation(down.id, down.type) { change, overSlop ->
            change.consume()
            onHorizontalSlop(overSlop)
        }
    }
}
```

### Combined multitouch callback (1.0.0-alpha09)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

In a suspending pointer input block, pass one callback to `detectMultitouchGestures` to receive the centroid, pan, zoom, and rotation together. For example, `detectMultitouchGestures { _, _, zoom, _ -> scale *= zoom }` applies only the zoom delta. [Callback change](https://android-review.googlesource.com/#/q/Ie6e1c2d7496ed0aabc6a5256f859c91cc39a08dc)

### Directional pan gating (1.6.0-alpha02)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

`Modifier.transformable` passes an `Offset` to `canPan`. A transformable child in a vertical scroller can use that delta to accept horizontal pans. [Pan delta API](https://android-review.googlesource.com/#/q/I692aa5bf43084658ca6a20175869d9d593986f2b)

```kotlin
Modifier.transformable(
    state = transformState,
    canPan = { delta -> kotlin.math.abs(delta.x) > kotlin.math.abs(delta.y) }
)
```

### Drag orientation and touch slop (1.9)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

Use the `detectDragGestures` overload with `orientationLock` to recognize a drag along a chosen axis. Return `false` from `shouldAwaitTouchSlop` to begin immediately. [Gesture detector overload](https://android-review.googlesource.com/#/q/Iadb0d52c5faf9d37a294f5ea6b529615a0ec8c0e)

```kotlin
import androidx.compose.foundation.gestures.Orientation
import androidx.compose.foundation.gestures.detectDragGestures
import androidx.compose.ui.Modifier
import androidx.compose.ui.input.pointer.pointerInput

fun Modifier.horizontalDrag(onDelta: (Float) -> Unit): Modifier =
    pointerInput(onDelta) {
        detectDragGestures(orientationLock = Orientation.Horizontal) { _, delta ->
            onDelta(delta.x)
        }
    }
```

### Drag velocity cap (1.6.0-alpha05 to beta01)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

`Modifier.draggable` caps its reported release velocity using Compose’s `maximumFlingVelocity`. Read the limit as a `Float` starting in beta01. [Velocity cap](https://android-review.googlesource.com/#/q/Ibf974df663c88da673be5c549fbae31303c6ba14) · [Limit type](https://android-review.googlesource.com/#/q/I8adc73327ca3c0d43a9ea31d871ddae1da5e9496)

### Drag-and-drop targets (1.6)

*Source: `compose-foundation-releases-part-002`.*

Supply an explicit `object : DragAndDropTarget` implementation to `Modifier.dragAndDropTarget`, and use `shouldStartDragAndDrop` to decide which sessions it accepts. Handle the drop in the object's `onDrop` override, which reports whether it consumed the drop.

### Experimental key input (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Migrate key handlers from the deprecated `KeyEvent` to `KeyEvent2`. Key-input APIs are now experimental.

### Extensible input values (1.0.0-beta08)

*Source: `compose-foundation-releases-part-003`.*

`NestedScrollSource`, `KeyboardType`, and `ImeAction` become inline classes. Add an `else` branch to `when` expressions that previously relied on the enum entries being exhaustive.

### Indirect pointer history (1.13.0-alpha01)

*Source: `compose-ui-releases-part-001`.*

Indirect pointer changes now carry historical input samples. The older experimental `IndirectPointerEvent` helper function was removed.

### Indirect pointer navigation flag removal (1.12.0-alpha01)

*Source: `jetpack-compose-1.11.4-compose-ui-releases-part-001`.*

Remove assignments to `ComposeUiFlags.isIndirectPointerNavigationGestureDetectorEnabled` when upgrading. [Flag removal](https://android-review.googlesource.com/#/q/I82be398ae4b272d986c150e35f786a319ce1028e)

### Key event type (0.1.0-dev16 to dev17)

*Source: `compose-ui-releases-part-004`.*

Use `KeyEvent` again from dev16, when `KeyEvent2` is deprecated. Dev17 removes `KeyEvent2` and exposes the Unicode character produced by a key and its meta-key state on `KeyEvent`.

### Low-level pointer input (1.0.0-alpha05 to alpha11)

*Source: `compose-foundation-releases-part-003`.*

Migrate `PointerInputFilter.onPointerInput` to `onPointerEvent` and mutate the supplied event's consumption data in place from alpha06. In suspending handlers, await the down event separately before calling an `await…TouchSlopOrCancellation` helper from alpha08, and use `awaitPointerEventScope` in place of `handlePointerInput` from alpha09.

### Mouse-wheel consumption in Android view interop (1.11.0-alpha02)

*Source: `jetpack-compose-1.11.1-compose-ui-releases-part-001`.*

Compose reports a wheel event as consumed only if Compose handled the scroll. Dispatched but unhandled wheel events can still reach the surrounding Android view hierarchy. [Scroll consumption change](https://android-review.googlesource.com/#/q/I5e0c4c048f3cc3888e43d5c8288d1f120e6d9c5a)

### Native indirect touch events require opt-in (1.9.0-beta01)

*Source: `jetpack-compose-1.8.1-compose-ui-releases-part-001`.*

Access to `IndirectTouchEvent.nativeEvent` became experimental. Code using the underlying platform event needs to opt in on this release. [Native event API change](https://android-review.googlesource.com/#/q/I6fda5888d1edf6d30dc5c7f47b3a3e89b5faab17)

### Numeric keypad navigation (1.11.0-alpha05)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

Compose recognizes numeric-keypad movement keys for keyboard navigation. [Keypad support](https://android-review.googlesource.com/#/q/I1ff128370417cc7b837ae09a4f47521473cca698)

### Pointer event consumption (1.2)

*Source: `compose-foundation-releases-part-002`.*

Use `PointerInputChange.consume()` and `isConsumed` in place of partial consumption. `copy()` shares consumption with the original change, so construct a new `PointerInputChange` when its consumption state must be independent.

### Pointer input after re-placement (1.11.0-alpha03)

*Source: `jetpack-compose-1.7.8-compose-ui-releases-part-001`.*

Custom layouts can leave children that use `Modifier.pointerInput` unplaced during one layout pass and place them again with working pointer input on a later pass. [Pointer input and placement](https://android.googlesource.com/platform/frameworks/support/+/d0742b05497028e54cb3ccddc5a666e976c82825)

### Pointer offsets in drag velocity tracking (1.9.0-alpha02)

*Source: `jetpack-compose-1.9.0-compose-ui-releases-part-001`.*

Drag gestures use corrected pointer offsets when feeding samples to the velocity tracker. Set `isAdjustPointerInputChangeOffsetForVelocityTrackerEnabled = false` to compare drag velocity with the earlier behavior. [Pointer offset fix](https://android.googlesource.com/platform/frameworks/support/+/0d93eda9a0bb69ac0c19ce59e18db1eaf5254ddb)

### Programmatic swipe-to-reveal gestures (1.12.0-beta01)

*Source: `compose-foundation-releases-part-001`.*

Use `RevealState.drag` and `SwipeToRevealDragScope` to drive the reveal offset programmatically. Pass `flingBehavior` to `SwipeToReveal` to customize how the gesture settles.

### Settled drag targets at a shared offset (1.11.0-alpha04)

*Source: `jetpack-compose-1.8.0-compose-foundation-releases-part-001`.*

When several anchors share an offset and the drag has settled there, `AnchoredDraggableState.targetValue` returns `currentValue`. Adding another anchor at that offset no longer changes the reported target while settled. [Shared-offset target fix](https://android-review.googlesource.com/#/q/I66a7a227dbb1df035eb81d30f9e7b54d502e2d90)

### Software keyboard control (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Use the `SoftwareKeyboardController` supplied to the `onTextInputStarted` callback to show or hide the keyboard.

### Software keyboard controller (1.0.0-beta02 to beta04)

*Source: `compose-foundation-releases-part-003`.*

Replace the text field's `onTextInputStarted` callback with `LocalSoftwareKeyboardController.current`. In beta04, switch to `controller?.show()` and `controller?.hide()` and supply a fake in tests with `CompositionLocalProvider(LocalSoftwareKeyboardController provides controller) { … }`.

### Suspending gesture detectors (1.0.0-alpha12 to beta08)

*Source: `compose-foundation-releases-part-003`.*

Migrate `tapGestureFilter` and `dragGestureFilter` to `Modifier.pointerInput` with `detectTapGestures` and `detectDragGestures`. In beta08 the drag detectors consume position changes automatically, so remove `change.consumePositionChange()` from their `onDrag` callbacks.

### Touch targets beyond the clip region (1.1.0-alpha04)

*Source: `compose-ui-releases-part-003`.*

Clipping can leave a hit area outside the clip region to preserve the minimum touch target. Inspect `SemanticsNode.touchBoundsInRoot` to check the bounds with that expansion applied.

### Trackpad pointer events (1.11.0)

*Source: `1.11.0`.*

Cursor movement from tablet and laptop trackpads is generally reported as mouse input. Handle `PointerEventType.PanStart`, `PanMove`, and `PanEnd` for platform pan gestures, and `ScaleStart`, `ScaleChange`, and `ScaleEnd` for platform scale gestures.

### Unmatched hardware key releases (1.6.0-beta01)

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-002`.*

A `ComposeView` ignores a hardware key-up event unless it received the matching key-down event. A key release after focus crosses into another `ComposeView` may therefore go undelivered to the newly focused handler. [Key dispatch change](https://android-review.googlesource.com/#/q/Ib37b434b9275c1e828b980f5124956cc2ef45047)

### Velocity tracker migration (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.3-compose-ui-releases-part-001`.*

Remove references to the deleted `ExperimentalVelocityTrackerApi` annotation. The `isVelocityTrackerMinSampleSizeFixEnabled` flag controls the tracker’s minimum sample size fix. [Annotation removal](https://android-review.googlesource.com/#/q/I6f9c6c85e7adffaca203806b0a202e0ef4ac6b60) · [Velocity tracker flag](https://android-review.googlesource.com/#/q/Ic9b51b17b70b7f1cf46546ce0676671a8e889e78)

### Window keyboard modifiers (1.3)

*Source: `compose-ui-releases-part-002`.*

Read `LocalWindowInfo.current.keyboardModifiers` to observe modifier keys in composition. Observe `WindowInfo.keyboardModifiers` with `snapshotFlow` when a coroutine needs changes.

### Zoom gesture control (0.1.0-dev16)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Migrate `ZoomableState` to `ZoomableController`. Supply a custom animation curve to `smoothScale`, gate gestures with `enabled`, or observe gesture starts with `onZoomStarted`. [Zoom API change](https://android-review.googlesource.com/#/q/If8b8fa81e13136f225a94b87f55d7f1c51fb6747)

## Scroll containers and nested scrolling

### Android scroll notifications (1.9.0)

*Source: `1.9.0`.*

The `isOnScrollChangedCallbackEnabled` flag enables scroll notifications from Compose to Android `ViewTreeObserver` listeners. In a custom scroll modifier node, call `dispatchOnScrollChanged()` on the `DelegatableNode`.

### Custom bring-into-view animation (1.9)

*Source: `jetpack-compose-1.7.8-compose-foundation-releases-part-001`.*

Foundation 1.9 again honors a custom `BringIntoViewSpec.scrollAnimationSpec` in scroll containers, including callers that still override the deprecated property. [Animation spec restoration](https://android-review.googlesource.com/#/q/I1436a3212c8f637935259243253f70db1163e584)

### Custom bring-into-view responders (1.8.0-alpha07)

*Source: `compose-ui-releases-part-002`.*

Use `BringIntoViewResponderModifierNode` to handle descendant bring-into-view requests in a custom modifier node, including requests that need platform-level handling.

### Custom overscroll interception (1.4)

*Source: `compose-foundation-releases-part-002`.*

Implement `OverscrollEffect.applyToScroll` and `applyToFling` around the supplied scroll and fling callbacks when migrating from the former pre/post hooks. Control whether to invoke the effect at the dispatch site after removing `OverscrollEffect.isEnabled`.

### Custom overscroll nodes (1.8)

*Source: `compose-foundation-releases-part-001`.*

Implement `OverscrollEffect.node: DelegatableNode` in place of `effectModifier`. Call `rememberOverscrollEffect()` to obtain the effect from the current `LocalOverscrollFactory` when migrating from `ScrollableDefaults.overscrollEffect`.

### Custom scroll indicator modifiers (1.11.0)

*Source: `1.11.0`.*

Attach a custom indicator with `Modifier.scrollIndicator` and implement `ScrollIndicatorFactory` to supply the indicator's appearance and behavior.

### Drag and scroll state migration (1.0.0-alpha11 to beta01)

*Source: `jetpack-compose-1.8.2-compose-foundation-releases-part-003`.*

Pass `rememberDraggableState { delta -> offset += delta }` as `Modifier.draggable`'s `state` when migrating a delta callback. The `canDrag` parameter was removed from both `draggable` and `scrollable`, and `scrollable` takes a `Scrollable` in place of `ScrollableController`. [Draggable state](https://android-review.googlesource.com/#/q/Ica70f33e73b6691375c9bdf07d008bae7546d48a) · [Drag gating](https://android-review.googlesource.com/#/q/Ic4bec74b6fb3a9306abe4fdee7c6961ad3a62d77) · [Scroll gating](https://android-review.googlesource.com/#/q/Id66e70ac186ffbdd05e2a62af26c7a41e85f02e9) · [Scrollable interface](https://android-review.googlesource.com/#/q/I4f5a5189b90cdff631ffb7166ce2e847b92db205)

### Frequently changing scroll values (1.10.0)

*Source: `1.10.0`.*

`ScrollState.value` and `PagerState.currentPageOffsetFraction` are now marked `@FrequentlyChangingValue`. Read them in a layout, drawing, or layer lambda when only that phase needs the changing value.

### Index-based scroll requests (1.7)

*Source: `compose-foundation-releases-part-002`.*

Call `requestScrollToItem(index)` on lazy list, grid, or staggered-grid state, or `requestScrollToPage(index)` on `PagerState`. These non-suspending requests override key-based position retention for the next remeasure, so they can be used when replacing the data and choosing a new visible index together.

### Layout-aware overscroll effects (1.8)

*Source: `jetpack-compose-1.8.0-compose-foundation-releases-part-001`.*

A custom overscroll effect whose node implements `LayoutModifierNode` can now participate in layout when attached inside a scrolling container. [Overscroll layout fix](https://developer.android.com/jetpack/androidx/releases/compose-foundation#1.8.0-beta02)

### Nested bring-into-view responders (1.2.0-alpha04)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

A custom `BringIntoViewResponder` immediately returns the rectangle that its parent should bring into view. Compose propagates the request to the parent using that rectangle. [Responder contract](https://android-review.googlesource.com/#/q/I8e66acfde483dd1a3b67dbf37cc815967eae746a)

### Nested scroll dispatcher scopes and detachment (1.13.0-alpha01)

*Source: `compose-foundation-releases-part-001`; `jetpack-compose-1.9.4-compose-ui-releases-part-001`.*

`NestedScrollDispatcher.coroutineScope` returns a cancelled scope before attachment and after detachment. Use `dispatcher.coroutineScopeOrNull()` for a nullable lookup of the dispatcher’s parent scope. When the parent scope is unavailable during layout-node detachment, `NestedScrollDispatcher.coroutineScopeOrNull()` returns `null`; earlier builds could throw `IllegalStateException` during that lookup.

[Detachment fix](https://android-review.googlesource.com/#/q/I55634aa105e0e2acde209ee126b844470c2ccb7e)

### Nested scroll scope flag removal (1.13.0-alpha01)

*Source: `jetpack-compose-1.11.3-compose-ui-releases-part-001`.*

Remove overrides of `isClearNestedScrollCoroutineScopeFixEnabled` when upgrading from a 1.12 prerelease that exposed it. [Flag removal](https://android-review.googlesource.com/#/q/Iedfd7dbc2135c79f85b42fab5196f8f2fdb8e986)

### Nested scroll source migration (1.7)

*Source: `compose-ui-releases-part-002`.*

Replace checks for `NestedScrollSource.Drag` and `Fling` with `UserInput` and `SideEffect`. `UserInput` includes wheel and keyboard input, and `SideEffect` includes animations. Compose UI 1.7.0-rc01 requires Foundation 1.7.0-rc01 or newer for compatible scroll dispatch.

### Overscroll factories and rendering (1.8.0)

*Source: `1.8.0`.*

Replace `LocalOverscrollConfiguration` with `LocalOverscrollFactory`. Disable overscroll with `LocalOverscrollFactory provides null`, or customize glow with `LocalOverscrollFactory provides rememberPlatformOverscrollFactory(color, padding)`. To render an effect outside a scrollable, pass `effect.withoutVisualEffect()` as the scrollable's `overscrollEffect` and put `Modifier.overscroll(effect.withoutEventHandling())` on the drawing container.

### Programmatic scrolling (1.0.0-alpha11 to beta01)

*Source: `compose-foundation-releases-part-003`.*

Launch scroll calls in a coroutine after the non-suspending overloads are removed in alpha12. In beta01, rename `smoothScrollBy()` to `animateScrollBy()`, `ScrollState.smoothScrollTo()` to `animateScrollTo()`, and `LazyListState.snapToItemIndex()` to `scrollToItem()`.

### Reverse-layout scroll indicators (1.12.0-alpha03)

*Source: `compose-foundation-releases-part-001`.*

Foundation implementations of `ScrollIndicatorState` now report offsets from the visual start in reversed layouts. Remove any offset inversion that compensated for the previous behavior.

### Scroll axis for indirect pointer input

*Source: `jetpack-compose-1.10.0-compose-foundation-releases-part-001`.*

Indirect pointer input supports choosing the coordinate axis used for scrolling. [Scroll axis support](https://android-review.googlesource.com/#/q/I58e7c4acc58c38d1690d5267f7f26b7d5cb83d13)

### Scroll container migration (2020-07-22)

> **Prerelease (`jetpack-compose-1.9.5-compose-ui-releases-part-004`):** This guidance may change before stable release.

*Source: `jetpack-compose-1.9.5-compose-ui-releases-part-004`.*

Replace `VerticalScroller` and `HorizontalScroller` with `ScrollableColumn` and `ScrollableRow`, or apply `Modifier.verticalScroll` and `Modifier.horizontalScroll` to custom content. Replace `ScrollerPosition` with `ScrollState`.

### Scroll indicators (1.10.0)

*Source: `1.10.0`.*

Read `ScrollableState.scrollIndicatorState` to drive a custom scroll indicator. Foundation supplies it for `ScrollState`, lazy lists, lazy grids, staggered grids, and pager.

### Scroll limits in custom state (1.4.0-alpha03)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-002`.*

Use `canScrollForward` and `canScrollBackward` to query a `ScrollableState` for available scroll range. Both default to `true`, so a custom state should override them when it can determine its limits. [Directional scroll state](https://android-review.googlesource.com/#/q/Idf1a066bdd86d2205d4bd5bab121c73059ada054)

### Scrollable areas (1.10.0)

*Source: `1.10.0`.*

Use `Modifier.scrollableArea(state = state, orientation = Orientation.Vertical)` for a custom scroll container that clips to its bounds and resolves scroll direction from the orientation, layout direction, and `reverseScrolling`.

### Shared scrolling interface (1.0.0-alpha09)

*Source: `jetpack-compose-1.9.3-compose-foundation-releases-part-003`.*

Accept `Scrollable` in custom scrolling code that works with both `ScrollState` and `LazyListState`. `smoothScrollBy` is now an extension on that interface. [Shared scrolling API](https://android-review.googlesource.com/#/q/I2153bebb540136618210dc0e3980eae788c01392)

### Two-dimensional scrolling (1.9.0)

*Source: `1.9.0`.*

Use `Modifier.scrollable2D` with a `Scrollable2DState` to consume horizontal and vertical deltas together. To check whether scrolling is possible in a direction, pass an `Offset` to `Scrollable2DState.canScroll`.
