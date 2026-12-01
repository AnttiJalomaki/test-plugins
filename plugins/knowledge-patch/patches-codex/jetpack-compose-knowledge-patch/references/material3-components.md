# Material 3 Components

- [App bars, toolbars, scaffold, and snackbars](#app-bars-toolbars-scaffold-and-snackbars)
- [Bottom sheets and dismissal](#bottom-sheets-and-dismissal)
- [Buttons, chips, sliders, checkboxes, and list items](#buttons-chips-sliders-checkboxes-and-list-items)
- [Carousels, refresh, and progress](#carousels-refresh-and-progress)
- [Date, time, and numeric pickers](#date-time-and-numeric-pickers)
- [Navigation, rails, tabs, and panes](#navigation-rails-tabs-and-panes)
- [Text fields and search](#text-fields-and-search)
- [Theming, colors, typography, and shapes](#theming-colors-typography-and-shapes)
- [Tooltips, dialogs, and menus](#tooltips-dialogs-and-menus)

## App bars, toolbars, scaffold, and snackbars

### App bar item overflow (1.4.0-alpha13 to alpha14)

*Source: `compose-material3-releases-part-001`.*

`AppBarRow` handles overflow when its actions exceed the available width or the configured maximum item count. Use `AppBarColumn` for the vertical arrangement.

### App bar visibility during touch exploration (1.4.0-alpha08 to alpha09)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

When a service such as TalkBack enables touch exploration, floating toolbars stay expanded and visible and bottom app bars stay visible. Scroll-driven layouts can therefore retain their bars while touch exploration is active. [Floating toolbars](https://android-review.googlesource.com/#/q/I02172a3c568b628c3ef4070140b2bef0f317d5d3) · [Bottom app bars](https://android-review.googlesource.com/#/q/I4b34d33c477a95790b8a519c01d02adecb3450b6)

### Flexible app bars (1.5.0-alpha23)

*Source: `compose-material3-releases-part-001`.*

Use `MediumFlexibleTopAppBar` or `LargeFlexibleTopAppBar` for a subtitle, or `TwoRowsTopAppBar` for separate collapsed and expanded content and heights. `FlexibleBottomAppBar` exposes the content arrangement and height, and these variants graduated from the expressive opt-in in alpha23.

### Floating toolbar accessibility actions (1.4.0-alpha08)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

The expand and collapse accessibility actions are attached to the FAB on toolbars with a FAB, and to the main content on toolbars without one. Target that node when testing the actions. [Toolbar accessibility actions](https://android-review.googlesource.com/#/q/I2642077e03ca8784e6889272b816ac170d4dc61d)

### Floating toolbars (1.5.0-alpha22)

*Source: `compose-material3-releases-part-001`.*

The expressive `FloatingToolbar` APIs graduated from experimental. Use `floatingToolbarVerticalNestedScroll` to update expansion as scroll crosses a threshold, or supply `FloatingToolbarScrollBehavior` to hide the whole toolbar when using an attached FAB.

### Material 3 app bar APIs

*Source: `2026-11-jetpack-compose-release-notes`.*

Rename `isAtTop` arguments on `TopAppBarDefaults` scroll behaviors to `isAtStart`. `TopAppBarScrollBehavior` and `BottomAppBar` graduate to stable APIs in Material 3 1.5.0.

### Multiline snackbar alignment (1.5.0-alpha14)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

Set `isSnackbarStylingFixEnabled = true` to opt into the updated `Snackbar` alignment for multiline messages. [Snackbar layout flag](https://android-review.googlesource.com/#/q/I37d6306d8ca13aeff670af79631a45138ea84ec2)

### Scaffold focus traversal (1.4.0-alpha01)

*Source: `compose-material3-releases-part-002`.*

Focus traverses the top bar, bottom bar, floating action button, content, and snackbar in that order.

### Scaffold insets for floating content (1.4.0-alpha15)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

`Scaffold` now applies its horizontal insets to the snackbar and floating action button. Remove slot-level horizontal inset padding if you added it to compensate for the old placement. [Scaffold insets](https://android-review.googlesource.com/#/q/Ib7c305b334fa739b9201dd6d5ca66ef66db88f1b)

### Scroll-state-aware top app bars (1.5.0-alpha22 to alpha27)

*Source: `compose-material3-releases-part-001`.*

For pinned or enter-always top app bars, pass the content's `ScrollableState`, as in `TopAppBarDefaults.pinnedScrollBehavior(scrollableState = listState)`, so the behavior can handle reversed and initially scrolled content. Alpha27 removes the legacy overloads, and `TopAppBarDefaults.snapAnimationSpec` and `flingAnimationSpec` expose the default specs for customized behavior.

### Top app bar scrolling with reversed content

*Source: `material3-1.4.0`.*

Use `TopAppBarDefaults.enterAlwaysScrollBehavior(reverseLayout = true)` with a reverse-layout scrollable.

## Bottom sheets and dismissal

### Bottom sheet Back handling with the keyboard open (1.3.1)

*Source: `compose-material3-releases-part-002`.*

Bottom sheets register their Back callback at `PRIORITY_DEFAULT`, letting the input method dismiss the keyboard first.

### Bottom sheet anchors and motion

*Source: `2026-11-jetpack-compose-release-notes`.*

`BottomSheetScaffold` preserves the `PartiallyExpanded` anchor selected through `rememberBottomSheetState` across changes in layout height. `BottomSheetScaffold` and `ModalBottomSheet` also use `MaterialTheme.motionScheme` during dragging and nested scrolling.

### Bottom sheet state

*Source: `material3-1.4.0`.*

Migrate direct `SheetState` construction from a density argument to positional and velocity thresholds. Read `SheetState.isAnimationRunning` to detect an in-progress sheet transition.

### Drag anchor recalculation (1.5.0-alpha14)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

`ComposeMaterial3Flags.isAnchoredDraggableComponentsInvalidationFixEnabled` controls the fix for missed anchor recalculation in `BottomSheetScaffold`, `ModalBottomSheet`, `SwipeToDismissBox`, and `WideNavigationRail`. [Anchor invalidation flag](https://android-review.googlesource.com/#/q/I9acb1dfdcac30d07d7bed9d5032142f718103296)

### Drag anchor recovery flag (1.5.0-alpha16 to alpha21)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

`isAnchoredDraggableComponentsAnchorRecoveryEnabled` was introduced to handle ambiguous targets in `ModalBottomSheet`, `BottomSheetScaffold`, `SwipeToDismissBox`, and `WideNavigationRail`. Remove assignments to this flag when upgrading to alpha21, which removes it. [Flag introduction](https://android-review.googlesource.com/#/q/I5b0e588c072344c3a6d714684b6c9f73adeafc98) · [Flag removal](https://android-review.googlesource.com/#/q/Ia416719592d05f705e67eb7351a70d1aaf335363)

### Drag offset initialization (1.5.0-alpha14)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

Set `isAnchoredDraggableComponentsStrictOffsetCheckEnabled = false` to defer content placement until a drag offset is initialized. This is a workaround for offset initialization exceptions in `BottomSheetScaffold`, `ModalBottomSheet`, `SwipeToDismissBox`, and `WideNavigationRail`. [Offset check flag](https://android-review.googlesource.com/#/q/I368705ceaf1c74785c552f1448257acd1267907f)

### Keyboard insets in modal sheets (1.5.0-alpha19)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

`ModalBottomSheet` stops applying `imePadding` unconditionally. Use `contentWindowInsets` to control how the sheet content responds to the on-screen keyboard. [IME inset change](https://android-review.googlesource.com/#/q/Ied80163ecfcd8aa555758933f5c6e7f3467622ab)

### Modal bottom sheet content insets (1.3.0)

*Source: `compose-material3-releases-part-002`.*

Replace the `windowInsets` argument with a `contentWindowInsets` lambda so the supplied insets resolve inside the sheet window. For example, pass `contentWindowInsets = { WindowInsets.safeDrawing }` to apply the safe drawing insets to the sheet content.

### Modal bottom sheet controls

*Source: `material3-1.4.0`.*

`ModalBottomSheet` can disable sheet gestures, and `ModalBottomSheetProperties` can disable dismissal by scrim click or set system bar appearance on Android. `BottomSheetDefaults.windowInsets` now includes the top safe-drawing inset, and expanded sheets can honor a supplied top inset.

### Modal sheet system bar defaults (1.4.0-alpha03)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

On Android, the default status and navigation bar appearance for `ModalBottomSheet` follows the sheet's content color instead of the system dark theme. [System bar defaults](https://android-review.googlesource.com/#/q/Ib874e2b06477ef077534e5af31c1c7be97a4e134)

### Scaffold sheet anchors (1.5.0-alpha14)

*Source: `compose-material3-releases-part-001`.*

Setting `sheetPeekHeight = 0.dp` on `BottomSheetScaffold` disables the partially expanded anchor after the first layout pass. Use `confirmValueChange` to veto transitions and observe the state through `snapshotFlow` for side effects.

### Sheet target value fallback (1.5.0-alpha02 to alpha14)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

`BottomSheetScaffold` falls back to `Expanded` for its target when no other anchors exist. From alpha14, `SheetState.targetValue` prefers the current anchor when its offset is valid, preserving the initial value at startup. [Missing anchors](https://android-review.googlesource.com/#/q/I73d5ede5fb3138d9f074bf405f04b6b5bc4788a3) · [Initial target](https://android-review.googlesource.com/#/q/Ied2c47456acd9118bac9faec21017fcb35ff9441)

### Standalone bottom sheets (1.5.0-alpha15)

*Source: `compose-material3-releases-part-001`.*

Use the standalone `BottomSheet` when placing a sheet directly in your composition, with `Scrim` available when building a modal presentation. `BottomSheet` also provides control over whether it handles Back.

### Swipe-to-dismiss callback

*Source: `material3-1.4.0`.*

Move side effects that should run after dismissal from the deprecated `SwipeToDismissBoxState.confirmValueChange` to `SwipeToDismissBox`'s `onDismissed` callback.

### Swipe-to-dismiss gesture availability (1.4.0-alpha17)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

`SwipeToDismissBox` keeps drag behavior enabled until the state settles at a dismissed anchor. A drag across an anchor can still reverse before settling. [Settled-state behavior](https://android-review.googlesource.com/#/q/3844e079efd0f392f65e2ba9368b87d6ad5c7e01)

### Unified bottom sheet state (1.5.0-alpha20 to alpha21)

*Source: `compose-material3-releases-part-001`.*

Replace `rememberModalBottomSheetState` and `rememberStandardBottomSheetState` with `rememberBottomSheetState`. Explicitly choose whether `BottomSheet` and `ModalBottomSheet` have a `PartiallyExpanded` anchor, which remains available across layout changes, or set `isBottomSheetPartiallyExpandedDeterministicEnabled = false` for the legacy behavior.

### Vertical drag handle (1.4.0)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

Use `VerticalDragHandle()` as a resize affordance. Customize its size, color, and shape with `DragHandleSizes`, `DragHandleColors`, and `DragHandleShapes`. The handle distinguishes pressed and dragged states. [Handle API](https://developer.android.com/reference/kotlin/androidx/compose/material3/VerticalDragHandle.composable#VerticalDragHandle(androidx.compose.ui.Modifier,androidx.compose.material3.DragHandleSizes,androidx.compose.material3.DragHandleColors,androidx.compose.material3.DragHandleShapes,androidx.compose.foundation.interaction.MutableInteractionSource)) · [Interaction states](https://android-review.googlesource.com/#/q/I787b99318e0385608e02e358ff97adb34263c0f1)

## Buttons, chips, sliders, checkboxes, and list items

### Button group overflow and compression (1.5.0-alpha22 to alpha25)

*Source: `compose-material3-releases-part-001`.*

`ButtonGroup` overflows excess buttons into a dropdown menu, and `ButtonGroupScope` is sealed. Use the scope's `Modifier.animateWidth` on children that participate in the compression animation, passing a `Dp` for an explicit `compressionLimit` in place of the former `PaddingValues`.

### Button group overflow visibility (1.5.0-alpha06)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

In the overflow menu API, rename `isExpanded` to `isShowing` and `initialIsExpanded` to `initialIsShowing`. [Visibility property](https://android-review.googlesource.com/#/q/I86309e968189b22d482e24a6b4d91f0275bbfeec) · [Initial visibility](https://android-review.googlesource.com/#/q/I6e67c1d0238c065a62bb8be6d2c82f4618832a5a)

### Checkbox drawing strokes (1.4.0-alpha07)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

Use the checkbox overload with `Stroke` parameters to customize the checkmark and the outline independently. [Checkbox stroke API](https://android-review.googlesource.com/#/q/I65a88a59b14b903f0bfeec293a3a723e0e5b4ac8)

### Checkbox styling default

*Source: `2026-11-jetpack-compose-release-notes`.*

Material 3 1.5.0 uses the revised checkbox box size and indicator alignment by default. Set `ComposeMaterial3Flags.isCheckboxStylingFixEnabled = false` to retain the previous styling during migration.

### Checkbox styling migration (1.5.0-alpha10)

*Source: `compose-material3-releases-part-001`.*

Set `ComposeMaterial3Flags.isCheckboxStylingFixEnabled = true` to opt into the updated checkbox size and indicator colors. If you instantiate `CheckboxColors` directly, migrate positional calls because `disabledCheckmarkColor` moved to the end of the parameter list.

### Chip arrangement and shape changes (1.5.0-alpha15 to alpha18)

*Source: `compose-material3-releases-part-001`.*

Replace `horizontalSpacing` with `horizontalArrangement` on assist and filter chips, including their elevated variants. `FilterChip`, `ElevatedFilterChip`, and `InputChip` also have shape-morphing overloads.

### Components available in common source (1.3.0)

*Source: `compose-material3-releases-part-002`.*

`AlertDialog`, `ModalBottomSheet`, and `DropdownMenu` are available from the common source set.

### Display cutout insets

*Source: `material3-1.4.0`.*

Defaults for inset-aware Material 3 components now account for `WindowInsets.displayCutout`. Pass explicit `windowInsets` to a component when you handle the cutout in your own layout.

### Explicit graphics-shapes dependency (1.4.0-beta02)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

Material 3 stopped bringing in `graphics-shapes` transitively. Declare it directly if your code uses its polygon or morph APIs. [Dependency removal](https://android-review.googlesource.com/q/I219e0896c984379610dde86d5a87fae20273eb3c)

### Expressive and component override APIs

*Source: `material3-1.4.0`.*

If you used APIs tagged `ExperimentalMaterial3ExpressiveApi` or `ExperimentalMaterial3ComponentOverrideApi` in a 1.4 alpha, move to the 1.5 alpha line to keep using them.

### Expressive list items (1.5.0-alpha23)

*Source: `compose-material3-releases-part-001`.*

Use the expressive standard or segmented list items for interactive and non-interactive rows, including grouping with segmented styling. The older non-expressive overload is deprecated, and `isExpressiveListItemHeightBasedOnTextLinesFixEnabled` controls the migration to minimum heights based on line count.

### Expressive opt-in and component overrides (1.5.0-alpha18 to alpha25)

*Source: `compose-material3-releases-part-001`.*

`Material3ExpressiveApi` marks expressive APIs that can be used without opt-in. The 1.5 alpha line removed the experimental `ComponentOverride` APIs across alpha23 and alpha25.

### Expressive toggle buttons (1.5.0-alpha25 to alpha27)

*Source: `compose-material3-releases-part-001`.*

Replace `TonalToggleButton` with `FilledTonalToggleButton` and `ToggleButtonDefaults.shapes` with `shapesFor`. The toggle button family now offers overloads with a `ButtonSize` and a dedicated `icon` slot, and its defaults use `colors()` and `border()`.

### Interactive list item alignment

*Source: `2026-11-jetpack-compose-release-notes`.*

Use the `verticalAlignment` parameter and `InteractiveListItemDefaults.verticalAlignment()` to configure how content aligns vertically in an interactive list item.

### Interactive size alignment lines (1.5.0-alpha09)

*Source: `compose-material3-releases-part-001`.*

Align adjacent content to the visual edge of a component enlarged by `Modifier.minimumInteractiveComponentSize` using `MinimumInteractiveTopAlignmentLine` or `MinimumInteractiveLeftAlignmentLine`. These lines report the edges before touch-target padding was added.

### Non-null scrollbar state (1.5.0-alpha24)

*Source: `compose-material3-releases-part-001`.*

The Material 3 scrollbar requires a non-null `ScrollIndicatorState`. When reading a nullable `ScrollableState.scrollIndicatorState`, render the scrollbar only when that state is available.

### Predictive Back for Material components (1.3.0)

*Source: `compose-material3-releases-part-002`.*

`ModalBottomSheet` and `SearchBar` support Predictive Back on Android 14 and later. `ModalDrawerSheet` and `DismissibleDrawerSheet` offer opt-in support on the same versions.

### Slider orientations and centered tracks (1.4.0-alpha06 to alpha14)

*Source: `compose-material3-releases-part-001`.*

`VerticalSlider` supports vertical input, and `CenteredTrack` starts the active track at the center. A customized `Track` can also supply external track corners and track icons.

### Slider snapping and track corners

*Source: `material3-1.4.0`.*

Set `SliderState.shouldAutoSnap = false` when a custom value animation needs to pass between the step values. The `RangeSlider` track API accepts `trackCornerSize` to customize the rounding.

### Slider state savers (1.5.0-alpha25)

*Source: `compose-material3-releases-part-001`.*

Use the `SliderState.Saver` and `RangeSliderState.Saver` overloads that take `steps` when saving custom state. `SliderState` no longer implements the public `DraggableState` interface.

### Split button layout migration (1.5.0-alpha25)

*Source: `compose-material3-releases-part-001`.*

Migrate calls to the deprecated `SplitButtonLayout` to `SplitButton`.

### State-backed Material 3 sliders

*Source: `2026-11-jetpack-compose-release-notes`.*

The stateless `Slider` and `RangeSlider` overloads are deprecated in Material 3 1.5.0. Use the stable state-backed overloads and pass the now-required `onValueChange` by name because its position changed. Pass `onValueChangeFinished` to the composable as well, and rename `RangeSliderState.activeRangeStart` and `activeRangeEnd` to `startValue` and `endValue`.

```kotlin
val sliderState = remember { SliderState(value = 0.5f) }
Slider(state = sliderState, onValueChange = {})
```

### Surface container color defaults (1.3.0)

*Source: `compose-material3-releases-part-002`.*

Components such as `DropdownMenu`, `DatePicker`, and `TextField` now default to `surfaceContainer`, `surfaceContainerHigh`, and `surfaceContainerHighest`, respectively. Customize the corresponding theme role or pass an explicit container color to change that default independently of tonal elevation.

### TextButton padding (1.5.0-alpha14 to alpha15)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

Alpha14 introduces `isTextButtonContentPaddingFixEnabled` to opt into the updated `TextButton` padding. Alpha15 uses the new padding by default, so set the flag to `false` to retain the old layout. [Opt-in](https://android-review.googlesource.com/#/q/Ib986e0ffd0c55fe04a47696749f2922c0d7c856a) · [Default change](https://android-review.googlesource.com/#/q/I66c8e7f63fd431ab067d388aec4fd436c30e697a)

## Carousels, refresh, and progress

### Carousel item masks (1.3.0)

*Source: `compose-material3-releases-part-002`.*

Use `CarouselItemScope`'s `maskClip` and `maskBorder` to shape and outline items while respecting their carousel masks. `CarouselItemInfo` exposes the rectangle used to clip the item.

### Carousel width and parallax

*Source: `2026-11-jetpack-compose-release-notes`.*

Rename `maxItemWidth` to `preferredItemWidth` in `HorizontalCenteredHeroCarousel` calls. Use the experimental `Modifier.carouselParallaxScrollEffect` with a lazy grid for multi-aspect carousel layouts.

### Centered hero carousel and scroll controls

*Source: `material3-1.4.0`.*

`HorizontalCenteredHeroCarousel` centers the hero item. Observe `CarouselState.currentItem` and use the state's scroll functions to navigate programmatically, with `userScrollEnabled = false` if users should be unable to scroll it directly.

### Indeterminate wavy progress (1.4.0-alpha01)

*Source: `compose-material3-releases-part-002`.*

The indeterminate overloads of `LinearWavyProgressIndicator` and `CircularWavyProgressIndicator` expose `amplitude` and `waveSpeed` to tune the wave height and motion independently.

### Morphing loading indicators

*Source: `2026-11-jetpack-compose-release-notes`.*

The experimental `LoadingIndicator` and `ContainedLoadingIndicator` morph through a sequence of `RoundedPolygon` shapes and support determinate and indeterminate progress. Use `PullToRefreshDefaults.LoadingIndicator` in a pull-to-refresh indicator slot.

### Multi-aspect carousels (1.5.0-alpha11)

*Source: `compose-material3-releases-part-001`.*

Use a multi-aspect carousel with a lazy grid to lay out items with different aspect ratios. Multi-browse and uncontained carousel APIs became stable in the same release.

### Pull-to-refresh gesture gating (1.5.0-alpha15)

*Source: `compose-material3-releases-part-001`.*

`PullToRefreshBox` accepts `enabled` to gate pull gestures and a `threshold` in `Dp` to set the required pull distance.

### Pull-to-refresh indicator defaults

*Source: `material3-1.4.0`.*

Use `PullToRefreshDefaults.indicatorShape` and `PullToRefreshDefaults.indicatorContainerColor` in place of `shape` and `containerColor`, and use `indicatorMaxDistance` for the indicator's maximum travel. Custom `PullToRefreshState` implementations must now provide `isAnimating`.

### Pull-to-refresh state and nested scroll (1.3.0)

*Source: `compose-material3-releases-part-002`.*

When migrating from `PullToRefreshContainer`, let `PullToRefreshBox` or `Modifier.pullToRefresh` handle nested scrolling and pass your own `isRefreshing` state. `PullToRefreshState` reports pull progress as a fraction of the refresh threshold.

## Date, time, and numeric pickers

### Date picker dialog in shared code (1.4.0-alpha05)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

`DatePickerDialog` is available in the common source set, so shared composables can host the picker inside its Material dialog. [Common dialog API](https://android-review.googlesource.com/#/q/I7dceda6b682e488b82c0e64d2310fb9e38f1b8cd)

### Date picker focus and locale

*Source: `material3-1.4.0`.*

Replace the date-input `requestFocus` Boolean with the optional `focusRequester` argument on `DatePicker` and `DateRangePicker`. When you set a locale on the state, supply localized `title` and `headline` content yourself because their defaults still use the platform locale.

### Date picker state with java.time

*Source: `material3-1.4.0`.*

`DatePicker` and `DateRangePicker` and their state APIs are stable. On API 26+ or with desugaring, initialize either state with `java.time` dates and months and use its date and month extensions to read or update it. `getDisplayedMonth()` returns a non-null `YearMonth`.

```kotlin
val state = rememberDatePickerState(LocalDate.of(2025, 9, 24), YearMonth.of(2025, 9))
DatePicker(state = state)
```

### Explicit date range endpoint (1.4.0-alpha18)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

Pass the end date explicitly to the `java.time` range initializer. Use `null` for a range with only a start date. Millisecond date values represent midnight UTC on the selected day. [Date range API](https://android-review.googlesource.com/#/q/I121b3e8edc705f864210a7f25f3d46552c7ffbce)

```kotlin
val range = rememberDateRangePickerState(LocalDate.of(2025, 9, 24), null)
DateRangePicker(state = range)
```

### Programmatic date changes in input mode (1.4.0-alpha12)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

The date input field now updates when the selected date changes programmatically, including while the picker is in text input mode. [Date input synchronization](https://android-review.googlesource.com/#/q/I6c8d1488c71391474c7cbc78629f0e88723d7528)

### Scroll field

*Source: `2026-11-jetpack-compose-release-notes`.*

Use `ScrollField` for a numeric wheel picker with keyboard and screen reader support.

### Time picker dialog and state

*Source: `material3-1.4.0`.*

`TimePickerDialog` can host `TimePicker`, `TimeInput`, or content that switches between them. Replace `TimePickerState.isAfternoon` with the read-only extension property `isPm`.

### Time picker input and restored selection (1.5.0-alpha08 to alpha26)

*Source: `compose-material3-releases-part-001`.*

Custom `TimePickerState` implementations must expose `hourInput` and `minuteInput` for raw input while `hour` and `minute` hold the last valid time. From alpha26 the state restores the active selection mode, and its factory accepts `initialSelection`.

### Updating date pickers from state (1.3.1)

*Source: `compose-material3-releases-part-002`.*

Both date pickers reflect programmatic changes to `displayedMonthMillis` and refresh the UI when given a new `SelectableDates` instance.

### Vibrant time picker dialog (1.5.0-alpha24 to alpha27)

*Source: `compose-material3-releases-part-001`.*

The expressive time picker supports scrolling to select a time and can show scroll or text input in an uncontained dialog. In alpha27, replace `RichTimePickerDialog` with `VibrantTimePickerDialog`, use `vibrantColors()` from `TimePickerDefaults` or `TimeInputDefaults`, and rename the dialog defaults to `vibrantContainerColor` and `vibrantShape`.

## Navigation, rails, tabs, and panes

### Adaptive navigation suite imports (1.0.0-alpha03)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

Import `NavigationSuiteScaffold` and its related Kotlin APIs from `androidx.compose.material3.adaptive.navigationsuite`. The Gradle artifact is still `androidx.compose.material3:material3-adaptive-navigation-suite`. [Package migration](https://android-review.googlesource.com/#/q/I7eff77fcda4cd4d6c22361d922fb439ce7ba3a19)

### Adaptive pane navigation (1.0.0-alpha05 to alpha06)

*Source: `compose-material3-releases-part-001`.*

`ThreePaneScaffoldNavigator` supports history-aware scaffold calculation and configurable back navigation. An entry can include destination content alongside its pane role.

### Levitated pane scrim (1.5.0-alpha04)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

Replace the adaptive pane API's `Scrim()` calls with `LevitatedPaneScrim()`. [Scrim rename](https://android-review.googlesource.com/#/q/I090e1d157101c385c0fefab8d9c48b0d59599053)

### Navigation drawer keyboard and Back behavior (1.5.0-alpha04 to alpha20)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

Opening the drawer moves keyboard focus to its content. Escape closes it and dismissed drawer content is skipped during focus traversal. From alpha20, Predictive Back can dismiss a drawer while it is still opening. [Keyboard navigation](https://android-review.googlesource.com/#/q/Idb995d9885535c8b1a28a846bf0b9d8a38466b5c) · [Predictive Back](https://android-review.googlesource.com/#/q/I714ae1ff710b8514a18a4b9191cf55d3709baadd)

### Navigation labels with start-aligned icons (1.5.0-alpha26)

*Source: `compose-material3-releases-part-001`.*

`NavigationItem` with a start-aligned icon now uses the selected icon color for its selected label. Override `selectedTextColorStartIconPosition` on the item colors from `ShortNavigationBarItemDefaults` or `WideNavigationRailItemDefaults` to customize that layout independently of top-aligned icons.

### Navigation suite layouts

*Source: `material3-1.4.0`.*

Use the new `navigationSuiteType` API with the `NavigationSuiteScaffold` and `NavigationSuiteScaffoldLayout` overloads for the expanded set of layouts. These overloads also accept optional primary-action content.

### Navigation suite visibility and insets

*Source: `compose-material3-releases-part-001`.*

Use `NavigationSuiteType.None` to omit the navigation component, or pass a `NavigationSuiteScaffoldState` to the stateful scaffold or layout to animate its visibility. From adaptive navigation suite 1.0.0-alpha07, the scaffold consumes insets for its content by default.

### Scrollable tab row divider width (1.4.0-beta01)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

The default divider in `PrimaryScrollableTabRow` and `SecondaryScrollableTabRow` spans the row even when the tabs occupy less space. [Divider behavior](https://android-review.googlesource.com/#/q/Ic1e9c6b97f7c26ca7c3d2865e384e9e1d6527e17)

### Scrollable tab rows

*Source: `material3-1.4.0`.*

Migrate `TabRow` and `ScrollableTabRow` to the primary or secondary variants. In an indicator slot, use `Modifier.tabIndicatorOffset(selectedTabIndex)` from `TabIndicatorScope`, and set the minimum tab width on the scrollable row when the default is too wide.

### Selected label color for horizontal navigation items

*Source: `2026-11-jetpack-compose-release-notes`.*

To retain the previous selected label color for a navigation item with a start-aligned icon, set `selectedTextColorStartIconPosition = MaterialTheme.colorScheme.secondary` in its item colors.

### Selected navigation label color

*Source: `material3-1.4.0`.*

`NavigationBarItem` and `NavigationRailItem` now use `colorScheme.secondary` for the selected label. To retain the earlier color, pass `selectedTextColor = MaterialTheme.colorScheme.onSurface` to the corresponding item defaults' `colors()`.

### Wide navigation rail arrangement and modal color (1.4.0-alpha06 to alpha18)

*Source: `jetpack-compose-1.4.0-compose-material3-releases-part-001`.*

Replace `WideNavigationRailArrangement` with an `Arrangement.Vertical`, such as `Arrangement.spacedBy(12.dp)`. Set `modalContentColor` in the rail colors to style modal rail content separately. [Arrangement migration](https://android-review.googlesource.com/#/q/Id034135613504c56601b4101f95633c1e3089d08) · [Modal rail color](https://android-review.googlesource.com/#/q/Id60c51d3de934f9aee73ecf940b94c871cde90b8)

### Wide navigation rail bottom padding (1.5.0-alpha26)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

`WideNavigationRail` now defaults to zero bottom padding. Pass `contentPadding = PaddingValues(start = 0.dp, top = 44.dp, end = 0.dp, bottom = 44.dp)` to restore the previous spacing. [Padding change](https://android-review.googlesource.com/#/q/I572bb9f18fcb772426dcd09ece5f9663c1fbc6da)

### Wide navigation rails

*Source: `material3-1.4.0`.*

Use `WideNavigationRailState` for expansion and collapse, and pass the expansion state to the required `railExpanded` parameter on `WideNavigationRailItem`. Migrate `DismissibleModalWideNavigationRail` to `ModalWideNavigationRail` and find the modal defaults in `WideNavigationRailDefaults`.

## Text fields and search

### Date picker text colors (1.4.0-alpha02)

*Source: `compose-material3-releases-part-002`.*

`DatePickerColors` takes precedence over conflicting color values in the theme's typography. The header and title APIs expose `contentColor` for explicit overrides.

### Default Material hyperlink styling (1.4.0-alpha15)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

Material 3 `Text` applies Material link styling by default to hyperlinks in an `AnnotatedString`. [Link styling default](https://android-review.googlesource.com/#/q/I782887c4bf08d3be9e53df8af308c5879144c37c)

### Expanded search bar layouts (1.5.0-alpha18 to alpha23)

*Source: `compose-material3-releases-part-001`.*

Use `rememberSearchBarWithGapState` in place of `rememberWithGapSearchBarState` for `ExpandedDockedSearchBarWithGap`. The docked variant and `ExpandedFullScreenContainedSearchBar` graduated from experimental in alpha23.

### Expressive text field styling (1.5.0-alpha21)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

For an expressive filled field, pass `shape = TextFieldDefaults.roundedShape` and `colors = TextFieldDefaults.tonalColors()`. `OutlinedTextFieldDefaults` exposes the same pair for outlined fields. [Text field presets](https://android-review.googlesource.com/#/q/Id9185e6356df12f82e08953120846a6a1a34515a)

### Material 3 secure text defaults

*Source: `2026-11-jetpack-compose-release-notes`.*

`SecureTextField` and `OutlinedSecureTextField` now default to `TextObfuscationMode.System`, which follows the system password visibility setting. Pass `textObfuscationMode = TextObfuscationMode.RevealLastTyped` to retain unconditional last-character reveal.

### Material text-field decorators and labels

*Source: `material3-1.4.0`.*

Use the Material decorators with `TextFieldDecorator` to give a custom state-based field filled or outlined styling. Set `labelPosition = TextFieldLabelPosition.Attached(alwaysMinimize = true)` to show a minimized label alongside the placeholder even when unfocused, and read `labelMinimizedProgress` from the label scope to follow the animation.

### Search bar animation specs (1.5.0-alpha13)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

Use `animationSpecForContentExpand` and `animationSpecForContentCollapse` to tune the search bar content's opening and closing animations independently. [Search bar animation API](https://android-review.googlesource.com/#/q/I033a5fc3e829c992a5c051d74390ee2ddfe1329d)

### Search bar scrolling (1.5.0-alpha06 to alpha26)

*Source: `compose-material3-releases-part-001`.*

Read scroll offsets from `SearchBarScrollState` after their removal from `SearchBarScrollBehavior`. `AppBarWithSearch` supports scrolled colors, and its input field defaults to a transparent container.

### Search bar state and expanded views

*Source: `material3-1.4.0`.*

Share a `SearchBarState` between the collapsed `SearchBar`, the state-based `InputField` overload, and an `ExpandedFullScreenSearchBar` or `ExpandedDockedSearchBar`. The expanded view opens in a separate window, and `TopSearchBar` adds inset handling and scroll behavior to the collapsed bar.

### State colors for custom text fields (1.5.0-alpha01)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

`TextFieldColors` exposes its state-based color resolution methods publicly, so custom fields can reuse them when resolving colors for focus, error, and enabled states. [Public color methods](https://android-review.googlesource.com/#/q/I03165f12203751534e4b5d119ff969012c9059fd)

### State-based search bar migration (1.5.0-alpha24)

*Source: `compose-material3-releases-part-001`.*

`SearchBarState` and the slot-based `SearchBar` APIs became stable, and the overloads that take `expanded` and `onExpandedChange` are deprecated. `AppBarWithSearch`, the replacement for `TopSearchBar` with navigation and action slots, requires `@ExperimentalMaterial3Api` again.

### State-driven Material text color (1.5.0-alpha04)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

Material 3 `Text` accepts a `ColorProducer` for color that changes independently of the text content. Read the changing state inside the producer. [Text color overloads](https://android-review.googlesource.com/#/q/I9ff250bbfbb5a6012ce3d9c80572fc8c96a7747e)

```kotlin
Text("Status", color = ColorProducer { tintState.value })
```

### Text field label placement (1.5.0-alpha21)

*Source: `compose-material3-releases-part-001`.*

Migrate `TextFieldLabelPosition.Attached` to `Inside` or `Cutout` for the intended label placement, including an inside label on an outlined field. Replace `OutlinedTextFieldDefaults.contentPadding()` with `contentPaddingWithLabel()` or `contentPaddingWithoutLabel()` to match the chosen layout.

## Theming, colors, typography, and shapes

### Color scheme construction

*Source: `material3-1.4.0`.*

For direct `ColorScheme` construction, use the overload that includes both surface container roles and fixed color roles. `ColorScheme.contentColorFor` now resolves `surfaceDim` to `onSurface`.

### Default font family for typography (1.5.0-alpha16 to alpha19)

*Source: `compose-material3-releases-part-001`.*

Supply a default family with `Typography(defaultFontFamily = appFontFamily)` when building the theme. It fills in styles that omit `fontFamily` and preserves any explicitly chosen family.

### Inset focus rings and the ripple artifact (1.5.0-alpha24)

*Source: `compose-material3-releases-part-001`.*

In Material 3, provide a `RippleThemeConfiguration` through `LocalRippleThemeConfiguration` to opt into inset focus rings in place of the opacity-based focus indication. Projects that use ripples directly can migrate from `material-ripple` to `androidx.compose.material3:material3-ripple` without taking a dependency on the Material 3 components.

### Material shape presets

*Source: `2026-11-jetpack-compose-release-notes`.*

Experimental `MaterialShapes` exposes normalized `RoundedPolygon` presets. Use `toShape()` or `toPath()` to convert a preset or a `Morph` into a Compose shape or path.

### Ripple configuration migration (1.3.0)

*Source: `compose-material3-releases-part-002`.*

Replace the early alpha's `RippleConfiguration(isEnabled = false)` with `CompositionLocalProvider(LocalRippleConfiguration provides null) { content() }` to disable Material 3 ripples for a subtree.

### Stable expressive theming

*Source: `2026-11-jetpack-compose-release-notes`.*

The Material 3 expressive theme and light color scheme graduate to stable APIs in 1.5.0.

### Stable ripple configuration

*Source: `2026-11-jetpack-compose-release-notes`.*

`LocalRippleThemeConfiguration` and `RippleThemeConfiguration` are stable in Material 3 1.5.0, so callers can drop opt-ins used solely for those APIs.

### Theme data and motion (1.5.0-alpha15 to alpha27)

*Source: `compose-material3-releases-part-001`.*

Read theme data through `MaterialTheme.LocalMaterialTheme.current`, or use `currentValueOf(MaterialTheme.LocalMaterialTheme)` in a composition-local accessor scope. In composables, migrate from the removed `MaterialTheme.LocalMotionScheme` to `MaterialTheme.motionScheme`.

### Theme motion schemes

*Source: `material3-1.4.0`.*

Material 3 components use the theme's `MotionScheme`, with presets from `MotionScheme.standard()` and `MotionScheme.expressive()`. A `CompositionLocalConsumerModifierNode` can read the active scheme with `currentValueOf(MotionTheme.LocalMotionScheme)`.

### Themeless Material primitives (1.0.0-alpha01)

*Source: `compose-material3-releases-part-001`.*

Use `androidx.compose.material3:material3-common` to build your own Material components with `TonalPalette`, `Icon`, or `LocalMinimumInteractiveComponentSize` independently of a Material 3 theme.

### Typography line height defaults (1.2.0)

*Source: `compose-material3-releases-part-002`.*

Material 3 typography defaults to `includeFontPadding = false`. Its text styles specify line heights in `sp` and use `LineHeightStyle.Alignment.Center` with `LineHeightStyle.Trim.None`.

## Tooltips, dialogs, and menus

### Basic dialog opt-in (1.5.0-alpha25)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

`BasicAlertDialog` is stable, so callers can remove `@OptIn(ExperimentalMaterial3Api::class)` when this was their only experimental API. [Dialog stabilization](https://android-review.googlesource.com/#/q/If157c5fd4972a9e9cfdd95bda85389f100b2816c)

### Cascading menu positioning (1.5.0-alpha18 to alpha23)

*Source: `compose-material3-releases-part-001`.*

Pass anchor-relative position providers to `rememberDropdownMenuPopupPositionProvider` to place cascading submenus. Implement custom X and Y placement candidates with `MenuAnchorPositionScope` and remove the old `transformOriginState` and `DropdownMenuPopup` offset arguments.

### Dialog sizing for precision pointers (1.5.0-alpha16 to alpha20)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

`ComposeMaterial3Flags.isPrecisionPointerComponentSizingEnabled` enables the pointer-specific dialog padding introduced in alpha16. The public `shouldUsePrecisionPointerComponentSizing` getter was removed in alpha20. [Dialog padding](https://android-review.googlesource.com/#/q/Ib96525c4b2d3e8877ee0fd89d2489c15b00dc20a) · [Getter removal](https://android-review.googlesource.com/#/q/I882c34bf096bf1b50f71b0b9e69895d7ec5dea0c)

### Dropdown menu offset direction (1.2.0)

*Source: `compose-material3-releases-part-002`.*

The X component of `DropdownMenu`'s `offset` follows the local layout direction. The Y component keeps its sign when the menu opens above the anchor.

### Exposed dropdown menu anchors (1.3.0)

*Source: `compose-material3-releases-part-002`.*

Replace `ExposedDropdownMenu`'s deprecated `focusable` argument with a `MenuAnchorType` on the anchor, for example `Modifier.menuAnchor(anchorType, enabled = canOpenMenu)`. Choose the type for the anchor's editability to get the corresponding focus and accessibility behavior.

### Exposed dropdown menu import (1.5.0-alpha26)

*Source: `compose-material3-releases-part-001`.*

`ExposedDropdownMenu` moved from a member of `ExposedDropdownMenuBoxScope` to an extension on that scope. Add `import androidx.compose.material3.ExposedDropdownMenu` where explicit imports are used.

### Expressive dropdown menu items (1.5.0-alpha25 to alpha27)

*Source: `compose-material3-releases-part-001`.*

Replace the expressive checked and selected `DropdownMenuItem` overloads with `CheckableDropdownMenuItem` and `SelectableDropdownMenuItem`, and migrate named `trailingIcon` arguments on the expressive overloads to `trailingContent`. The shaped ordinary item accepts `MenuItemColors`, with `MenuDefaults.itemVibrantColors()` for the vibrant scheme.

### Keyboard access to exposed menus (1.4.0-alpha17)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

A keyboard can open the `ExposedDropdownMenu` popup and reach its menu content even when the anchor is an editable text field. [Keyboard access](https://android-review.googlesource.com/#/q/46ead03680650cd163468745e6438564d8dbc83a)

### Tooltip focus and dismissal

*Source: `material3-1.4.0`.*

`TooltipBox` now defaults to `focusable = false` and accepts `hasAction` for tooltips with interactive content. Use `onDismissRequest` to handle a click outside the tooltip.

### Tooltip positioning and carets

*Source: `material3-1.4.0`.*

Replace `rememberPlainTooltipPositionProvider` and `rememberRichTooltipPositionProvider` with `rememberTooltipPositionProvider`. Tooltips can place a custom caret on any side of the anchor, and custom shapes can use the anchor layout coordinates from `TooltipScope` in place of the deprecated `drawCaret` API.

### Tooltip width limits (1.4.0-alpha02)

*Source: `compose-material3-releases-part-002`.*

Set `maxWidth` on a plain or rich tooltip to override its width limit. Plain tooltips default to `200.dp` and rich tooltips to `320.dp`.

### Tooltip window bounds (1.5.0-alpha24)

*Source: `jetpack-compose-1.3.2-compose-material3-releases-part-001`.*

Tooltip placement is clamped to the window bounds. A tooltip near an edge can shift inward on small windows or at large font scales. [Placement change](https://android-review.googlesource.com/#/q/I421ff39c3f5cc3f84992f2102ebe5bac8ad008f9)
