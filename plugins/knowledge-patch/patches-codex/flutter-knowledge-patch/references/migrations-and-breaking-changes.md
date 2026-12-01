# Migrations and breaking changes

## Standalone design libraries

### Bundled design-library deprecation and standalone migration

(2026-11-flutter-release-notes)

Flutter 3.50 formally deprecates the Material and Cupertino libraries bundled in the SDK. [Migration guide](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui)

(3.44)

Flutter 3.44 freezes the Material and Cupertino libraries bundled in the SDK. The next stable release is scheduled to deprecate those copies as the independently versioned `material_ui` and `cupertino_ui` packages become available for migration. [Code freeze](https://blog.flutter.dev/flutters-material-and-cupertino-code-freeze-d32d94c59c38) · [Package transition](https://github.com/flutter/flutter/issues/172932)

(3.47)

The `material_ui` and `cupertino_ui` 1.0 packages are available as an opt-in migration. Run the fix to rewrite SDK design-library imports. If the dependency update fails, add the packages you use with `flutter pub add material_ui` or `flutter pub add cupertino_ui`, then rerun the fix.

```sh
dart fix --apply --code=migrate_design_widgets
```

For published packages, ship the migration as a major release. Deprecation of the SDK design libraries is scheduled for the November stable release. [Material UI](https://pub.dev/packages/material_ui) · [Cupertino UI](https://pub.dev/packages/cupertino_ui)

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

## Framework types and removed APIs

### PipelineOwner subclassing

(3.32.0)

`PipelineOwner` is now a Dart `base` class. Declare subclasses outside Flutter's library as `base`, `final`, or `sealed`, for example `final class AppPipelineOwner extends PipelineOwner {}`. Code that used `implements PipelineOwner` must extend it or use composition.

### Constant icon data

(3.44.0)

Create custom icon definitions as constants, for example `const IconData(0xe001, fontFamily: 'MyIcons')`. `IconData` is now `final`, so external code must use composition for additional icon metadata. [IconData restrictions](https://github.com/flutter/flutter/pull/181345)

### `describeEnum` removal

(flutter-flutter-breaking-changes-current)

Flutter 3.47 removes `describeEnum`. For an enum value, replace `describeEnum(value)` with `value.name`. [Enum migration](https://docs.flutter.dev/release/breaking-changes/remove-describeEnum)

## Package support

### Scheduled package support changes

(3.29.0)

Flutter announced April 30, 2025 as the planned end of its support for `ios_platform_images`, `css_colors`, `palette_generator`, `flutter_image`, `flutter_adaptive_scaffold`, and `flutter_markdown`.
