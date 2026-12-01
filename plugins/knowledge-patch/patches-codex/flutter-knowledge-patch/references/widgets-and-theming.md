# Widgets and theming

## Theme and decoration migration

### Material component theme migration

(3.32-guide)

Use `CardThemeData`, `DialogThemeData`, and `TabBarThemeData` for `ThemeData.cardTheme`, `dialogTheme`, and `tabBarTheme`. Move the deprecated `ThemeData.indicatorColor` to `ThemeData(tabBarTheme: const TabBarThemeData(indicatorColor: Colors.blue))`.

### Material component theme data

(3.35-guide)

For the `ThemeData` slots `appBarTheme`, `bottomAppBarTheme`, and `inputDecorationTheme`, use `AppBarThemeData`, `BottomAppBarThemeData`, and `InputDecorationThemeData`, respectively.

### Local input decoration themes

(3.41.0)

`TextField` and `DropdownButtonFormField` now inherit a local `InputDecorationTheme`. The same applies to `DateRangePickerDialog` and `InputDatePickerFormField`. [Text field](https://github.com/flutter/flutter/pull/176300) · [Dropdown field](https://github.com/flutter/flutter/pull/176564) · [Date range dialog](https://github.com/flutter/flutter/pull/177086) · [Date field](https://github.com/flutter/flutter/pull/177090)

### Input decoration hint sizing

(breaking-change-guides)

Move `InputDecoration(maintainHintHeight: ...)` to `InputDecoration(maintainHintSize: ...)` in Flutter 3.32 and later. [Hint sizing migration](https://docs.flutter.dev/release/breaking-changes/deprecate-inputdecoration-maintainhintheight)

### Shape-based Material input borders

(3.44-guide)

Use `ShapedInputBorder` in an input decoration to draw the border from a `ShapeBorder`, such as `RoundedSuperellipseBorder`. [ShapedInputBorder](https://main-api.flutter.dev/flutter/material/ShapedInputBorder-class.html)

### Colored `ListTile` wrappers

(breaking-change-guides)

Flutter 3.44 reports a debug error when a colored widget wraps a `ListTile`. Remove the colored wrapper if this diagnostic appears. [ListTile color guide](https://docs.flutter.dev/release/breaking-changes/list-tile-color-warning)

### Wide-gamut Cupertino colors

(breaking-change-guides)

Flutter 3.38 adds wide-gamut support to `CupertinoDynamicColor`, so appearance-dependent colors can use a wide gamut. [Cupertino color guide](https://docs.flutter.dev/release/breaking-changes/wide-gamut-cupertino-dynamic-color)

## Forms, dropdowns, and autocomplete

### Dropdown form field initial value

(breaking-change-guides)

On `DropdownButtonFormField`, change `value: selected` to `initialValue: selected` when supplying the field's starting selection. Flutter 3.35 deprecates `value`. [Dropdown form field migration](https://docs.flutter.dev/release/breaking-changes/deprecate-dropdownbuttonformfield-value)

### Dropdown option nullability

(3.41.0)

`DropdownMenu` now requires a non-nullable type argument. Migrate `DropdownMenu<String?>` to `DropdownMenu<String>` and give any explicit empty choice a non-null value. [DropdownMenu type bound](https://github.com/flutter/flutter/pull/176711)

(3.44.0)

`DropdownMenu` accepts nullable type arguments again, reverting the 3.41 restriction. Existing menus can use `DropdownMenu<String?>` for nullable option values. [DropdownMenu type-bound revert](https://github.com/flutter/flutter/pull/181074)

### `DropdownButton` enabled state

(breaking-change-guides)

The guide catalog lists an upcoming `DropdownButton` API that adds `enabled` and makes `onChanged` optional. Set `enabled: false` to disable the button. [DropdownButton migration](https://docs.flutter.dev/release/breaking-changes/dropdownbutton-enabled-property)

### Custom form error widgets

(3.32-guide)

Supply a `FormField.errorBuilder` to render validation errors with your own widget. The validator continues to supply the error text.

### Form-field reset callbacks

(3.35-guide)

Set `FormField.onReset` to clear field-specific state when the field resets, including during `FormState.reset()`.

### Revalidation after an error

(3.41.0)

Set `autovalidateMode: AutovalidateMode.onUserInteractionIfError` to revalidate on user interaction once a field has an error. [Form revalidation mode](https://github.com/flutter/flutter/pull/175515)

### Clearing form validation errors

(3.44.0)

Call `formKey.currentState?.clearError()` to clear validation errors while keeping field values, or call `fieldKey.currentState?.clearError()` for one field. Use `FormState.fields` to inspect the registered field states. [Clearing errors](https://github.com/flutter/flutter/pull/180752) · [Registered fields](https://github.com/flutter/flutter/pull/180815)

### Programmatic DropdownMenu opening

(3.38.0)

Pass a `MenuController` to `DropdownMenu.menuController` to open or close the menu from another control. [Dropdown menu controller](https://github.com/flutter/flutter/pull/175039)

### Selection-only dropdowns

(3.41.0)

Use `DropdownMenu.selectOnly` when the field should take values exclusively from the menu entries. [Selection-only dropdown](https://github.com/flutter/flutter/pull/179189)

### Space-aware autocomplete placement

(3.41-guide)

Set `RawAutocomplete.optionsViewOpenDirection` to `OptionsViewOpenDirection.mostSpace` to open the options above or below the field according to the space available.

### Autocomplete with an existing selection

(3.41.0)

`RawAutocomplete` can show options with a value already selected, so users can choose a replacement directly. [Autocomplete selection behavior](https://github.com/flutter/flutter/pull/177705)

## Menus, tooltips, and search

### Unstyled anchored menus

(3.32-guide)

Use the widgets-layer `RawMenuAnchor`, the primitive behind Material's `MenuAnchor`, to give an anchored menu its own styling.

### RawMenuAnchor close callback order

(3.44-guide)

`RawMenuAnchor` invokes close callbacks in a different order. Check custom close logic that depends on callback sequencing against the migration guide. [RawMenuAnchor close order](https://docs.flutter.dev/release/breaking-changes/raw-menu-anchor-close-order)

### Cupertino anchored menus

(3.44-guide)

Use `CupertinoMenuAnchor` to attach a Cupertino-style menu to a widget. [CupertinoMenuAnchor](https://main-api.flutter.dev/flutter/cupertino/CupertinoMenuAnchor-class.html)

### Material menu animations and hover delay

(3.44-guide)

Set `animated: true` on `MenuAnchor` to opt in to Material 3 menu transitions. Set `SubmenuButton.hoverOpenDelay` to control how long a pointer must hover before its submenu opens. [Menu animations](https://github.com/flutter/flutter/pull/176494)

### Search view open callbacks

(3.32-guide)

Use `viewOnOpen` on `SearchAnchor` or `onOpen` on `SearchAnchor.bar` to react when the search view opens.

### Tooltip constraints and custom presentation

(3.32.0)

Replace `Tooltip(height: 32, ...)` with `Tooltip(constraints: const BoxConstraints(minHeight: 32), ...)` to preserve the minimum height. The constraints can also bound the tooltip's width.

(3.41.0)

Use `RawTooltip` to supply a tooltip widget with your own styling. Material `Tooltip` also supports custom placement. [Raw tooltip](https://github.com/flutter/flutter/pull/177678) · [Tooltip placement](https://github.com/flutter/flutter/pull/175047)

## Widget interaction and appearance

### Material hover cursors

(3.29.0)

`Chip`, `Tooltip`, and `ReorderableListView` now accept a `mouseCursor` to customize the pointer shown on hover.

### Material button cursors

(3.41.0)

Material buttons use the basic arrow cursor by default on native platforms and the click cursor on the web. Use a button style such as `TextButton.styleFrom(enabledMouseCursor: SystemMouseCursors.click)` to restore the pointing hand on native platforms. [Button cursor defaults](https://github.com/flutter/flutter/pull/171796)

### Icon button visual states

(3.38-guide)

Pass a `WidgetStatesController` to `IconButton.statesController` to control visual states programmatically. [Icon button state controller](https://github.com/flutter/flutter/pull/169821)

### State controllers for Material list tiles

(3.44-guide)

`RadioListTile`, `CheckboxListTile`, and `SwitchListTile` accept a `WidgetStatesController` for programmatic control of visual states. [List tile state controllers](https://github.com/flutter/flutter/pull/180367)

### Badge count limit

(3.38-guide)

Set `Badge.count(count: 100, maxCount: 99)` to display `99+` when the count exceeds the configured maximum. [Badge count limit](https://github.com/flutter/flutter/pull/171054)

### InkWell long-press release

(3.38-guide)

Set `InkWell.onLongPressUp` to trigger an action when the user lifts their finger after a recognized long press. [Long-press release callback](https://github.com/flutter/flutter/pull/173221)

### SnackBar action timeout

(3.38-guide)

A `SnackBar` with an action now stays visible until it is dismissed or the action is used. Code that needs timed dismissal for an actionable snackbar must manage dismissal explicitly. [SnackBar dismissal change](https://github.com/flutter/flutter/pull/173084)

### Material progress animation controllers

(3.38.0)

Pass an `AnimationController` via `controller` on `CircularProgressIndicator` or `LinearProgressIndicator` to control its indeterminate animation. [Progress animation controller](https://github.com/flutter/flutter/pull/174605)

## Cupertino controls

### Cupertino navigation-bar bottom widgets

(3.29.0)

Both Cupertino navigation bars accept a `bottom` widget, such as a search field. The sliver bar snaps between expanded and collapsed states, and its `bottomMode` controls whether the bottom widget scrolls away or stays visible.

```dart
const CupertinoSliverNavigationBar(
  largeTitle: Text('Inbox'),
  bottom: PreferredSize(
    preferredSize: Size.fromHeight(44),
    child: CupertinoSearchTextField(),
  ),
)
```

### Momentary Cupertino segments

(3.38-guide)

Set `isMomentary: true` on `CupertinoSlidingSegmentedControl` when tapping a segment should trigger an action without persisting the selection. [Momentary selection](https://github.com/flutter/flutter/pull/164262)

### Selectable Cupertino dates

(3.38.0)

Use `CupertinoDatePicker.selectableDayPredicate` to restrict the dates a user can select. Pass `selectableDayPredicate: (day) => day.weekday != DateTime.sunday` to exclude Sundays. [Cupertino date predicate](https://github.com/flutter/flutter/pull/171334)

### Superellipse focus halos

(3.44)

`CupertinoFocusHalo` supports superellipse outlines for focus indicators on superellipse-shaped controls. [Superellipse halo support](https://github.com/flutter/flutter/pull/180724)

### Custom calendar systems

(3.32-guide)

Pass a custom `calendarDelegate` to `CalendarDatePicker` to supply date calculations and calendar navigation for another calendar system.

## Expandable content and carousels

### Expansion widgets, controllers, and animation style

(3.32-guide)

Use the widgets-layer `Expansible` to build a custom-styled expandable section. Replace the deprecated `ExpansionTileController` with `ExpansibleController` for both `ExpansionTile` and custom expansions.

(3.41.0)

Replace separate `Expansible` animation settings with an `AnimationStyle`. For example, `AnimationStyle(duration: const Duration(milliseconds: 200), curve: Curves.easeOut, reverseCurve: Curves.easeIn)` configures the timing and curves together. [Expansible animation migration](https://github.com/flutter/flutter/pull/177966)

### Carousel looping and item tracking

(3.44-guide)

`CarouselView` supports infinite scrolling and provides an `onIndexChanged` callback. Use `CarouselController.leadingItem` to read the current leading item. [CarouselView](https://main-api.flutter.dev/flutter/material/CarouselView-class.html)

### Scrollable tab bar controller

(3.44.0)

Supply a `TabBarScrollController` via `TabBar.scrollController` to observe or control the scroll position of a scrollable tab bar. The `TabController` continues to manage tab selection. [Tab bar scroll controller](https://github.com/flutter/flutter/pull/180389)

## Fonts

### Variable font weights

(3.41.0)

`TextStyle.fontWeight` now sets the `wght` axis of variable fonts. Review text styles that also set the weight through `fontVariations`. [Variable-font weight resolution](https://github.com/flutter/flutter/pull/175771)

### Font registration order

(3.38.0)

`FontLoader.load()` registers fonts in the order you pass them to `addFont()`, even when the font-data futures finish in a different order. [Font loading order](https://github.com/flutter/flutter/pull/174253)
