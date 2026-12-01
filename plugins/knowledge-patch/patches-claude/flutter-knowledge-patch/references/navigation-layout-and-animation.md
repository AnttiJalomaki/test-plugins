# Navigation, layout, and animation

## Routes, sheets, and overlays

### Cupertino sheets, nested navigation, and scrolling

(3.29.0)

`CupertinoSheetRoute` presents an iOS-style modal sheet with drag-to-dismiss. Use `showCupertinoSheet` with `useNestedNavigation: true` to navigate between pages inside the sheet.

```dart
showCupertinoSheet<void>(
  context: context,
  useNestedNavigation: true,
  builder: (context) => const CupertinoPageScaffold(
    child: Center(child: Text('Details')),
  ),
);
```

(3.32-guide)

Pass `enableDrag: false` to `CupertinoSheetRoute` or `showCupertinoSheet` to disable the drag-down dismissal gesture.

(3.44-guide)

Replace `showCupertinoSheet.builder` and `CupertinoSheetRoute.pageBuilder` with `scrollableBuilder`. In the builder, pass the supplied `ScrollController` to your scrollable so its scrolling coordinates with sheet dragging. [Sheet builder](https://main-api.flutter.dev/flutter/cupertino/CupertinoSheetRoute/scrollableBuilder.html)

### Completing removed routes and transition records

(3.32.0)

`NavigatorState.removeRoute` now calls `didComplete`, so a caller awaiting the removed route's push future resumes. Use `navigator.removeRoute(route, result)` to supply the value returned to that caller.

(breaking-change-guides)

In custom transition delegates, replace `record.markForRemove()` with `record.markForComplete()` when the route should complete as it leaves the navigator. [Route completion migration](https://docs.flutter.dev/release/breaking-changes/navigator-complete-route)

### Returning a result across multiple routes

(3.41-guide)

Use `Navigator.popUntilWithResult` to unwind multiple routes and return a value to the destination in one call.

### Route state dependencies

(3.35.0)

Use `ModalRoute.isActiveOf(context)`, `isFirstOf(context)`, `opaqueOf(context)`, or `popDispositionOf(context)` to subscribe to the specific route property a widget uses. [Route state aspects](https://github.com/flutter/flutter/pull/167324)

### Overlay layout information and root placement

(3.32.0)

Use `OverlayPortal.overlayChildLayoutBuilder` when an overlay needs the portal child's laid-out size and paint transform to position itself. Its `overlayChildBuilder` receives that layout information together with the target overlay's size.

(3.38-guide)

`OverlayPortal.overlayChildLayoutBuilder` can now target an overlay higher in the widget tree. Replace the deprecated `OverlayPortal.targetsRootOverlay` constructor with `OverlayPortal(overlayLocation: OverlayChildLocation.rootOverlay, ...)`. [Overlay placement change](https://github.com/flutter/flutter/pull/174239)

### Dialog focus, transitions, and fullscreen routing

(3.32.0)

Pass `requestFocus: false` to `showDialog` to keep it from requesting focus on entry. Set `animationStyle: AnimationStyle(duration: Duration(milliseconds: 150))` to customize the transition duration.

(3.35-guide)

`ModalRoute` and its subclasses now support `fullscreenDialog`. Pass `fullscreenDialog: true` to `showDialog` to give the dialog route fullscreen navigation behavior.

### Modal bottom sheet animation curves

(3.44.0)

Set `curve` and `reverseCurve` on `showModalBottomSheet`'s `sheetAnimationStyle` to change the opening and closing motion. For example, pass `sheetAnimationStyle: const AnimationStyle(curve: Curves.easeOut, reverseCurve: Curves.easeIn)`. [Bottom sheet curves](https://github.com/flutter/flutter/pull/181403)

## Android page transitions

### Predictive-back transitions and fallback

(3.38-guide; flutter-flutter-breaking-changes-current; 2026-12-flutter-framework-documentation)

`MaterialApp` enables predictive-back route transitions by default on Android (3.38-guide). [Predictive-back default](https://github.com/flutter/flutter/pull/173860)

To preserve that default in a custom `PageTransitionsTheme.builders` map, set `TargetPlatform.android` to `PredictiveBackPageTransitionsBuilder()`. The builder spelling follows the Flutter 3.38.0 implementation cited by the framework documentation. [Android page transition guide](https://docs.flutter.dev/release/breaking-changes/default-android-page-transition) · [Transition implementation](https://raw.githubusercontent.com/flutter/flutter/3.38.0/packages/flutter/lib/src/material/predictive_back_page_transitions_builder.dart)

On Android 14 (U) and later, `PredictiveBackPageTransitionsBuilder` reveals the destination route during a back gesture, which the user can cancel by dragging back toward the screen edge. On unsupported platforms and for button-driven or programmatic navigation, it uses `FadeForwardsPageTransitionsBuilder`.

### Fullscreen predictive-back transition

(2026-12-flutter-framework-documentation)

Set the Android entry in `PageTransitionsTheme.builders` to `PredictiveBackFullscreenPageTransitionsBuilder()` to select the fullscreen variant.

### Android predictive back in fragment hosts

(3.44.0)

Android predictive back now works with `FlutterFragment` and `FlutterFragmentActivity`, extending support to apps that embed Flutter in a fragment. [Predictive back for fragments](https://github.com/flutter/flutter/pull/181124)

### Upward page transition builders

(3.41.0)

`FadeUpwardsPageTransitionsBuilder` and `OpenUpwardsPageTransitionsBuilder` are available from `package:flutter/widgets.dart`, so widgets-layer code can use them directly. [Fade-upwards transition](https://github.com/flutter/flutter/pull/175560) · [Open-upwards transition](https://github.com/flutter/flutter/pull/177080)

## Scrolling and focus traversal

### Directional focus at scope edges

(3.32.0)

Set `FocusScopeNode(directionalTraversalEdgeBehavior: TraversalEdgeBehavior.closedLoop)` to let directional focus traversal wrap at the edges of a focus scope. Directional traversal defaults to `TraversalEdgeBehavior.stop`.

### Keyboard dismissal for scroll views

(3.32.0)

A scroll view with no explicit `keyboardDismissBehavior` takes its default from `ScrollBehavior.getKeyboardDismissBehavior(context)`. Override that method on your app's scroll behavior to return `ScrollViewKeyboardDismissBehavior.onDrag` and apply it through `MaterialApp.scrollBehavior`.

### Sliver paint order

(3.35-guide)

Set an explicit sliver paint order when overlapping slivers need a particular stacking order, such as a sticky header that must paint over the content below it. [Sliver paint order change](https://github.com/flutter/flutter/pull/164818)

### Directional scrollbar padding

(3.38.0)

`RawScrollbar.padding` accepts `EdgeInsetsGeometry`, so you can use `EdgeInsetsDirectional.only(end: 8)` to follow the ambient text direction. [Scrollbar padding type](https://github.com/flutter/flutter/pull/172056)

### Scroll cache extent migration

(3.44.0)

Use `ScrollCacheExtent` to configure the area a scroll view prepares outside the viewport. For example, `PageView(scrollCacheExtent: extent, children: pages)` accepts a `ScrollCacheExtent` for caching offscreen pages. [Scroll cache extent](https://github.com/flutter/flutter/pull/181092) · [PageView support](https://github.com/flutter/flutter/pull/180411)

(flutter-flutter-breaking-changes-current)

Flutter 3.44 deprecates `cacheExtent` and `cacheExtentStyle`. Use `ScrollCacheExtent` when migrating settings that use either parameter. [Scroll cache migration](https://docs.flutter.dev/release/breaking-changes/scroll-cache-extent)

### Scrollable tab bar controller

(3.44.0)

Supply a `TabBarScrollController` via `TabBar.scrollController` to observe or control the scroll position of a scrollable tab bar. The `TabController` continues to manage tab selection. [Tab bar scroll controller](https://github.com/flutter/flutter/pull/180389)

### Drag auto-scroll respects scroll physics

(3.47)

`EdgeDraggingAutoScroller` now follows the active scroll view's `ScrollPhysics`, so dragging at the edge of a locked list leaves it stationary.

## Layout and animation

### Dimension-specific media queries

(3.35.0)

Use `MediaQuery.widthOf(context)` or `MediaQuery.heightOf(context)` to rebuild for media-query changes to the dimension the widget reads. [MediaQuery dimensions](https://github.com/flutter/flutter/pull/167829)

### Device orientation in nested layouts

(3.41.0)

Use `DeviceOrientationBuilder(builder: (context, orientation) => Text(orientation.name))` to build using the enclosing `MediaQuery`'s orientation, even inside a layout with differently shaped constraints. [Device orientation builder](https://github.com/flutter/flutter/pull/177437)

### Zero-size widget layouts

(3.44)

`Hero`, `Icon`, `AnimatedPadding`, and `GridPaper` handle zero-width or zero-height constraints more reliably, including transitions that temporarily collapse a widget. [Hero](https://github.com/flutter/flutter/pull/180954) · [Icon](https://github.com/flutter/flutter/pull/181021) · [AnimatedPadding](https://github.com/flutter/flutter/pull/181235) · [GridPaper](https://github.com/flutter/flutter/pull/180906)

### Underdamped spring migration

(3.32-guide)

After upgrading, a spring with damping ratio below 1 and mass other than 1 can bounce differently because of the corrected spring formula. To preserve the old motion, recalculate the parameters with the tool linked in the migration guide. [Underdamped spring migration](https://docs.flutter.dev/release/breaking-changes/spring-description-underdamped)

### Declarative repeating animations

(3.41-guide)

Use `RepeatingAnimationBuilder<T>` with an `Animatable<T>` to loop a value without managing an animation controller. Set `repeatMode: RepeatMode.reverse` to alternate between forward and reverse playback.

```dart
RepeatingAnimationBuilder<Offset>(
  animatable: Tween<Offset>(begin: Offset.zero, end: const Offset(1, 0)),
  duration: const Duration(seconds: 1),
  repeatMode: RepeatMode.reverse,
  builder: (context, offset, child) =>
      FractionalTranslation(translation: offset, child: child),
  child: const FlutterLogo(),
)
```
