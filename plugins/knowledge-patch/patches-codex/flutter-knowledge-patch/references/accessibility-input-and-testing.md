# Accessibility, input, and testing

## Semantics migration and structure

### Removed semantics properties

(3.35-guide)

Flutter removed `elevation` and `thickness` from `SemanticsConfiguration` and `SemanticsNode`.

### Semantics focusability deprecations

(breaking-change-guides)

Flutter 3.38 deprecates `SemanticsProperties.focusable` and `SemanticsConfiguration.isFocusable`. Check custom semantics implementations that use either property. [Semantics focusability guide](https://docs.flutter.dev/release/breaking-changes/deprecate-focusable)

### Mobile heading semantics

(breaking-change-guides)

The guide catalog lists an upcoming change to `Semantics.header` and `Semantics.headingLevel` on iOS and Android. Recheck screen-reader heading navigation on both platforms when adopting the change. [Heading semantics guide](https://docs.flutter.dev/release/breaking-changes/semantics-header-heading-level)

### Web semantics roles

(3.32-guide)

Wrap a subtree in `Semantics(role: role, child: child)` with a `SemanticsRole` that describes the subtree to assistive technology. Flutter 3.32 exposes these roles on the web.

### Sliver accessibility annotations

(3.38-guide)

Use `SliverSemantics` in a `CustomScrollView` to mark a sliver as a header or give it an accessibility label or role. [Sliver semantics](https://github.com/flutter/flutter/pull/167300)

### Offscreen sliver semantics

(3.35-guide)

Wrap a sliver in `SliverEnsureSemantics` to keep it represented in the accessibility tree when it scrolls out of view. [Offscreen sliver semantics change](https://github.com/flutter/flutter/pull/166889)

### Sliver accessibility index offsets

(3.38.0)

When several slivers contribute to one accessible list, pass the preceding semantic child count as `semanticIndexOffset` to `SliverList.builder`, `SliverGrid.builder`, or `SliverFixedExtentList.builder` so their indexes continue across sliver boundaries. [Sliver builder offsets](https://github.com/flutter/flutter/pull/174856)

### Android heading and expanded semantics

(3.38.0)

Android derives its accessibility heading property from `Semantics.headingLevel` and exposes the `expanded` flag for expandable controls. [Heading levels](https://github.com/flutter/flutter/pull/175416) · [Expanded state](https://github.com/flutter/flutter/pull/174981)

### Text locales in mobile accessibility

(3.38.0)

Set `Text.locale` when text needs a different language from its surroundings. The locale is included in text semantics, and both iOS and Android now support section locales in their accessibility bridges. [Text locale](https://github.com/flutter/flutter/pull/172034) · [iOS locale](https://github.com/flutter/flutter/pull/175005) · [Android locale](https://github.com/flutter/flutter/pull/173364)

### Composed semantics labels

(3.35-guide)

Use `SemanticsLabelBuilder` to combine multiple pieces of information into a single accessibility announcement. [Semantics label builder change](https://github.com/flutter/flutter/pull/171683)

### Semantics focus and text order

(3.47)

`BlockSemantics` now blocks keyboard focus as well as semantics. Nested spans in `Text.rich` appear in layout order in the semantics tree.

## Focus and accessibility hit testing

### Directional focus at scope edges

(3.32.0)

Set `FocusScopeNode(directionalTraversalEdgeBehavior: TraversalEdgeBehavior.closedLoop)` to let directional focus traversal wrap at the edges of a focus scope. Directional traversal defaults to `TraversalEdgeBehavior.stop`.

### Hidden-subtree focus and retained state

(3.35.0)

Set `maintainFocusability: false` on `Visibility` to exclude hidden children from focus even when retaining their state. `IndexedStack` now excludes its inactive children from focus. [Hidden-child focus](https://github.com/flutter/flutter/pull/159133)

(3.38.0)

Set `maintainState: true` whenever you set `maintainFocusability: true` on `Visibility`. The constructor now asserts this dependency. [Visibility assertion](https://github.com/flutter/flutter/pull/175552)

### Accessibility focus and hit testing

(3.41.0)

Use `Semantics(blockAccessibilityFocus: true, child: child)` to block accessibility focus. Set `Semantics.hitTestBehavior` to control how the node participates in accessibility hit testing. [Focus blocking](https://github.com/flutter/flutter/pull/175551) · [Semantics hit testing](https://github.com/flutter/flutter/pull/179352)

### Explicit iOS semantics activation

(3.38-guide)

Use `WidgetsFlutterBinding.instance.ensureSemantics()` after initializing the binding to keep semantics enabled on iOS while the returned handle is active. [iOS semantics activation](https://github.com/flutter/flutter/pull/174163)

## Announcements and preferences

### Form error announcements

(3.29.0)

When a screen reader is enabled, `Form` announces only the first validation error it encounters.

### Android accessibility announcements

(3.32-guide)

Android API 36 deprecates explicit announcement events. Use `Semantics(liveRegion: true, child: Text(status))` for polite announcements when status text changes, and account for the Flutter 3.32 limitation when the announcement must stay outside accessibility focus.

### Progress indicator announcements

(3.41-guide)

Assistive technologies can announce progress updates from `CircularProgressIndicator` and `LinearProgressIndicator` through native accessibility support.

(3.44)

Progress indicators now recognize percentage strings in `semanticsValue` for screen-reader announcements. For example, use `LinearProgressIndicator(value: 0.5, semanticsValue: '50%')`. [Percentage semantics](https://github.com/flutter/flutter/pull/183670)

### Web form validation feedback

(3.44-guide)

Flutter web exposes validation errors through `aria-description` for immediate screen-reader feedback.

### Web forced colors

(3.32-guide)

Set `ThemeData(useSystemColors: true)` to use the system palette when the browser is in forced-colors mode, such as Windows high contrast.

### Web text spacing

(3.41-guide)

Flutter web now respects users' text spacing overrides. Check layouts with those overrides enabled when text has a fixed amount of space.

### Reduced motion on the web

(3.44-guide)

Flutter web now honors the browser's `prefers-reduced-motion` setting and automatically disables animations when that preference is active. [Browser motion preference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)

### iOS accessibility playback and cursor preferences

(3.44-guide)

Read `AccessibilityFeatures` to respect iOS user preferences for auto-playing animated images, auto-playing video previews, and using a non-blinking cursor. [iOS accessibility preferences](https://github.com/flutter/flutter/pull/178102)

### Android accessibility preferences

(3.47)

On Android, `MediaQueryData.highContrast` and `MediaQueryData.invertColors` now reflect the device's accessibility settings automatically. [Android accessibility settings](https://github.com/flutter/flutter/pull/182263)

## Selection and pointer handling

### Subtree selection details

(3.29.0)

Inside a `SelectionArea` or `SelectableRegion`, wrap the subtree in a `SelectionListener` and supply a `SelectionListenerNotifier`. The notifier reports whether a selection exists or is collapsed and gives start and end offsets relative to the wrapped subtree.

```dart
SelectionListener(
  selectionNotifier: selectionNotifier,
  child: const Text('Select this text'),
)
```

### Selection interaction status

(3.29.0)

Use `SelectableRegionSelectionStatusScope.maybeOf(context)` inside a selection region to observe whether the user is still changing the selection or has finalized it.

### SelectableRegion layout and clipboard behavior

(3.44-guide)

On the web, `SelectableRegion` now passes all layout constraints through to its children. Copied multiline selections preserve line breaks. [Web layout](https://github.com/flutter/flutter/pull/184083) · [Multiline copying](https://github.com/flutter/flutter/pull/184421)

### Text field pointer-up handling

(3.32-guide)

Set `onTapUpOutside` to handle pointer-up events outside the text field's tap region. For example, `TextField(onTapUpOutside: (_) => FocusManager.instance.primaryFocus?.unfocus())` dismisses focus on release.

### Shared gesture position details

(3.35-guide)

Accept `PositionedGestureDetails` in a shared handler that needs the position from multiple kinds of pointer gesture callbacks. [Gesture details interface change](https://github.com/flutter/flutter/pull/160714)

## Text input and keyboards

### Text input connection styling

(breaking-change-guides)

Flutter 3.44 deprecates `TextInputConnection.setStyle`, which affects custom text input clients that call it directly. [Text input styling guide](https://docs.flutter.dev/release/breaking-changes/deprecate-text-input-connection-set-style)

### System context menu deprecation

(breaking-change-guides)

Flutter 3.32 deprecates `SystemContextMenuController.show`. Review direct calls in custom system context menu code. [System context menu guide](https://docs.flutter.dev/release/breaking-changes/system_context_menu_controller_show)

### Editable text caret callback

(release-and-news-catalogs)

Flutter 3.13 removed the `onCaretChanged` callback from editable text. [Caret scrolling migration](https://docs.flutter.dev/release/breaking-changes/editable-text-scroll-into-view)

### Keyboard dismissal for scroll views

(3.32.0)

A scroll view with no explicit `keyboardDismissBehavior` takes its default from `ScrollBehavior.getKeyboardDismissBehavior(context)`. Override that method on your app's scroll behavior to return `ScrollViewKeyboardDismissBehavior.onDrag` and apply it through `MaterialApp.scrollBehavior`.

### Native iOS paste behavior

(3.32-guide)

iOS fields with standard context-menu actions use the system text-selection menu by default. Users can paste from another app through that menu without a confirmation dialog.

### Single-line text scrolling on iOS

(3.35-guide)

Single-line text fields on iOS now follow native behavior by ignoring user scrolling gestures.

### Android stylus handwriting

(3.32-guide)

Android 14 and later support writing directly into Flutter text fields with a stylus. Set `stylusHandwritingEnabled: false` on `TextField` or `CupertinoTextField` to opt out, and replace `SelectionChangedCause.scribble` with `SelectionChangedCause.stylusHandwriting` for handwriting on either Android or iOS.

### Android keyboard language hints

(3.35.0)

Set `hintLocales: const [Locale('fr')]` on a `TextField` or `TextFormField` to suggest an input language to the Android keyboard independently of the app locale. [TextField hints](https://github.com/flutter/flutter/pull/165554) · [TextFormField hints](https://github.com/flutter/flutter/pull/170938)

### Inline predictive text on iOS

(3.44-guide)

Set `TextField(enableInlinePrediction: true)` to opt in to experimental native inline predictions. Users can press Space to accept a suggestion. [Inline prediction](https://main-api.flutter.dev/flutter/material/TextField/enableInlinePrediction.html)

### Autofill in Safari on iOS 26

(3.44)

Flutter web now preserves autofill across focus changes within a form in Safari on iOS 26. [Safari autofill change](https://github.com/flutter/flutter/pull/182024)

## Test matchers, comparators, and app lifecycle

### Accessibility test matchers and migration

(3.41-guide; breaking-change-guides)

Replace deprecated `containsSemantics` calls in widget tests with `isSemantics` from `flutter_test` to check semantics. Use `accessibilityAnnouncement` to match emitted announcements. [Semantics matcher migration](https://docs.flutter.dev/release/breaking-changes/deprecate-contains-semantics)

### Integration-test golden comparator

(breaking-change-guides)

Flutter 3.32 changes the default `goldenFileComparator` used by `integration_test`. Set a comparator explicitly if your tests depend on a particular implementation. [Integration-test golden comparator guide](https://docs.flutter.dev/release/breaking-changes/integration-test-default-golden-comparator)

### Web golden comparator deprecation

(breaking-change-guides)

Flutter 3.29 deprecates `WebGoldenComparator`, which affects golden test setups that reference the class directly. [Web golden comparator guide](https://docs.flutter.dev/release/breaking-changes/web-golden-comparator)

### Disabling test timeouts

(3.32.0)

Run `flutter test --ignore-timeouts` when debugging tests that would otherwise time out while execution is paused.

### Existing-app driver sessions

(3.35.0)

`flutter drive --use-existing-app` now leaves the attached app running after the test by default. Pass `--no-keep-app-running` to shut it down when the test ends. [Existing-app lifecycle](https://github.com/flutter/flutter/pull/167742)

### Keep integration test apps installed

(3.44.0)

Run `flutter test --no-uninstall integration_test/app_test.dart` to keep the app installed on the test device after the run. [Integration test uninstall flag](https://github.com/flutter/flutter/pull/182714)
