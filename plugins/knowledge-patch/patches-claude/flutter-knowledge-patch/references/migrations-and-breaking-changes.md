# Migrations and breaking changes

## Standalone design libraries

### Standalone Material and Cupertino migration and deprecation

(3.44)

Flutter 3.44 freezes the Material and Cupertino libraries bundled in the SDK. The next stable release is scheduled to deprecate those copies as the independently versioned `material_ui` and `cupertino_ui` packages become available for migration. [Code freeze](https://blog.flutter.dev/flutters-material-and-cupertino-code-freeze-d32d94c59c38) · [Package transition](https://github.com/flutter/flutter/issues/172932)

(3.47)

The `material_ui` and `cupertino_ui` 1.0 packages are available as an opt-in migration. Run the fix to rewrite SDK design-library imports. If the dependency update fails, add the packages you use with `flutter pub add material_ui` or `flutter pub add cupertino_ui`, then rerun the fix.

```sh
dart fix --apply --code=migrate_design_widgets
```

For published packages, ship the migration as a major release. Deprecation of the SDK design libraries is scheduled for the November stable release. [Material UI](https://pub.dev/packages/material_ui) · [Cupertino UI](https://pub.dev/packages/cupertino_ui)

(2026-11-flutter-release-notes)

Flutter 3.50 formally deprecates the Material and Cupertino libraries bundled in the SDK. [Migration guide](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui)

### Material compatibility bridge

(3.47)

If a dependency still imports the SDK's Material library, wrap your app's routed content in `MaterialUiCompatibilityBridge` from `package:material_ui/material_ui.dart`.

```dart
MaterialApp(
  builder: (context, child) => MaterialUiCompatibilityBridge(child: child!),
  home: const SizedBox.shrink(),
)
```

### Standalone design localizations

(3.47)

With standalone Material, set `MaterialApp(localizationsDelegates: GlobalMaterialLocalizations.delegates)` using the delegate list from `package:material_ui/material_ui.dart`. The list includes the Material, Cupertino, and Widgets delegates. The standalone Cupertino package also provides its own translated strings and delegates.

## Component themes and layout contracts

### Material component theme data migration

(3.32-guide)

Use `CardThemeData`, `DialogThemeData`, and `TabBarThemeData` for `ThemeData.cardTheme`, `dialogTheme`, and `tabBarTheme`. Move the deprecated `ThemeData.indicatorColor` to `ThemeData(tabBarTheme: const TabBarThemeData(indicatorColor: Colors.blue))`.

(3.35-guide)

For the `ThemeData` slots `appBarTheme`, `bottomAppBarTheme`, and `inputDecorationTheme`, use `AppBarThemeData`, `BottomAppBarThemeData`, and `InputDecorationThemeData`, respectively.

### Forms in sliver lists

(3.35-guide)

`Form` now requires box layout. To place a box-based form in a `CustomScrollView.slivers` list, put it inside a `SliverToBoxAdapter`.

### PipelineOwner subclassing

(3.32.0)

`PipelineOwner` is now a Dart `base` class. Declare subclasses outside Flutter's library as `base`, `final`, or `sealed`, for example `final class AppPipelineOwner extends PipelineOwner {}`. Code that used `implements PipelineOwner` must extend it or use composition.

### Constant icon data

(3.44.0)

Create custom icon definitions as constants, for example `const IconData(0xe001, fontFamily: 'MyIcons')`. `IconData` is now `final`, so external code must use composition for additional icon metadata. [IconData restrictions](https://github.com/flutter/flutter/pull/181345)

### Colored `ListTile` wrappers

(breaking-change-guides)

Flutter 3.44 reports a debug error when a colored widget wraps a `ListTile`. Remove the colored wrapper if this diagnostic appears. [ListTile color guide](https://docs.flutter.dev/release/breaking-changes/list-tile-color-warning)

## Widget API migrations

### `describeEnum` removal

(flutter-flutter-breaking-changes-current)

Flutter 3.47 removes `describeEnum`. For an enum value, replace `describeEnum(value)` with `value.name`. [Enum migration](https://docs.flutter.dev/release/breaking-changes/remove-describeEnum)

### Dropdown form field initial value

(breaking-change-guides)

On `DropdownButtonFormField`, change `value: selected` to `initialValue: selected` when supplying the field's starting selection. Flutter 3.35 deprecates `value`. [Dropdown form field migration](https://docs.flutter.dev/release/breaking-changes/deprecate-dropdownbuttonformfield-value)

### Input decoration hint sizing

(breaking-change-guides)

Move `InputDecoration(maintainHintHeight: ...)` to `InputDecoration(maintainHintSize: ...)` in Flutter 3.32 and later. [Hint sizing migration](https://docs.flutter.dev/release/breaking-changes/deprecate-inputdecoration-maintainhintheight)

### Tooltip constraints

(3.32.0)

Replace `Tooltip(height: 32, ...)` with `Tooltip(constraints: const BoxConstraints(minHeight: 32), ...)` to preserve the minimum height. The constraints can also bound the tooltip's width.

### SnackBar action timeout

(3.38-guide)

A `SnackBar` with an action now stays visible until it is dismissed or the action is used. Code that needs timed dismissal for an actionable snackbar must manage dismissal explicitly. [SnackBar dismissal change](https://github.com/flutter/flutter/pull/173084)

### RawMenuAnchor close callback order

(3.44-guide)

`RawMenuAnchor` invokes close callbacks in a different order. Check custom close logic that depends on callback sequencing against the migration guide. [RawMenuAnchor close order](https://docs.flutter.dev/release/breaking-changes/raw-menu-anchor-close-order)

### ReorderableListView callback migration

(3.44-guide)

Replace `onReorder` with `onReorderItem`. The new callback supplies the insertion index after removal, so remove the item at `oldIndex` and insert it directly at `newIndex`, including for downward moves. [Reorder callback](https://github.com/flutter/flutter/pull/178242)

### Separated-list item indices

(breaking-change-guides)

In `ListView.separated` and `SliverList.separated`, replace `findChildIndexCallback` with `findItemIndexCallback`. Return the index in the item list, counting only items. [Separated list migration](https://docs.flutter.dev/release/breaking-changes/separated-builder-find-child-index-callback)

## Text input API removals and deprecations

### Text input connection styling

(breaking-change-guides)

Flutter 3.44 deprecates `TextInputConnection.setStyle`, which affects custom text input clients that call it directly. [Text input styling guide](https://docs.flutter.dev/release/breaking-changes/deprecate-text-input-connection-set-style)

### System context menu deprecation

(breaking-change-guides)

Flutter 3.32 deprecates `SystemContextMenuController.show`. Review direct calls in custom system context menu code. [System context menu guide](https://docs.flutter.dev/release/breaking-changes/system_context_menu_controller_show)

### Editable text caret callback

(release-and-news-catalogs)

Flutter 3.13 removed the `onCaretChanged` callback from editable text. [Caret scrolling migration](https://docs.flutter.dev/release/breaking-changes/editable-text-scroll-into-view)

## Package support planning

### Scheduled package support changes

(3.29.0)

Flutter announced April 30, 2025 as the planned end of its support for `ios_platform_images`, `css_colors`, `palette_generator`, `flutter_image`, `flutter_adaptive_scaffold`, and `flutter_markdown`.
