# Dart tooling and packages

## Formatting and fixes

### Formatter language-version detection

(dart-3.7.0)

`dart format` uses the new style at language version 3.7 or later and adds or removes trailing commas automatically. After raising the SDK lower bound in `pubspec.yaml`, run `dart pub get` before `dart format`, including in CI, so the formatter can read the package language version from `package_config.json`.

### Project-wide formatter width

(dart-3.7.0)

Set `formatter.page_width` in `analysis_options.yaml` to change the new formatter's line width for the project.

```yaml
formatter:
  page_width: 100
```

### Formatter exclusions

(dart-3.7.0)

Use `// dart format off` and `// dart format on` to preserve the formatting of a region.

```dart
void main() {
  // dart format off
  print(1   +   2);
  // dart format on
}
```

### Bulk fixes move to `dart fix`

(dart-3.7.0)

Dart 3.7 removes `dart format --fix`. Use `dart fix` for bulk fixes.

### Formatter layout and trailing commas

(dart-3.8.0)

Opt in to language version 3.8 in `pubspec.yaml` to get the updated layout, which can keep the start of an arrow callback on the same line as its argument name and the start of a method chain on the assignment line. To make a trailing comma force a line break, use the opt-in flag in the [formatter configuration](https://github.com/dart-lang/dart_style/wiki/Configuration).

### Dart 3.13 formatter output

(dart-language-roadmap)

At language version 3.13, `dart format` groups imports into separate sections, adds trailing commas to multiline extension type representation clauses, and adds blank lines around `mixin` and `extension type` declarations with braced bodies. [Dart 3.13 formatter changes](https://dart.dev/resources/language/evolution#dart-3-13)

## Analyzer plugins and diagnostics

### Analyzer plugin registration

(dart-3.10.0)

Register analyzer plugins under the top-level `plugins` key in `analysis_options.yaml`. Plugins can contribute diagnostics, quick fixes, and assists in IDEs, and their diagnostics also run under `dart analyze` and `flutter analyze`. [Analyzer plugins](https://dart.dev/tools/analyzer-plugins) · [Configuration correction](https://medium.com/@pattobrien/fwiw-you-enable-plugins-using-the-top-level-plugins-key-not-analyzer-plugins-as-this-fe76aafc754a)

```yaml
plugins:
  my_project_rules:
    path: ../my_project_rules
```

(dart-3.11-tooling-guide)

Use a Pub version constraint as the value for a published plugin, for example `my_plugin: ^1.0.0` under `plugins` in the package or workspace root's `analysis_options.yaml`. Restart the Dart Analysis Server after changing the plugin configuration. [Enable a plugin](https://dart.dev/tools/analyzer-plugins#enable-a-plugin)

### Analyzer plugin diagnostics

(dart-3.11-tooling-guide)

Plugin warnings are enabled by default. Plugin lint rules are opt-in under the plugin's `diagnostics` mapping, where `false` can override a rule enabled by included options. [Configure diagnostics](https://dart.dev/tools/analyzer-plugins#configure-diagnostics)

```yaml
plugins:
  my_plugin:
    path: ../my_plugin
    diagnostics:
      rule_1: true
      rule_2: false
```

Suppress a plugin diagnostic with `// ignore: my_plugin/rule_1` or `// ignore_for_file: my_plugin/rule_1`. The prefix is the plugin package name. [Suppress diagnostics](https://dart.dev/tools/analyzer-plugins#suppress-diagnostics)

### Analyzer plugin entry point

(dart-3.11-tooling-guide)

The server loads the top-level `plugin` variable from the plugin package's `lib/main.dart`. Depend on `analysis_server_plugin`, extend `Plugin`, and register the plugin's features in `register(PluginRegistry)`. [Set up the plugin package](https://dart.dev/tools/analyzer-plugins#set-up-the-plugin-package)

```dart
import 'package:analysis_server_plugin/plugin.dart';
import 'package:analysis_server_plugin/registry.dart';

final plugin = MyPlugin();

class MyPlugin extends Plugin {
  @override
  String get name => 'My plugin';

  @override
  void register(PluginRegistry registry) {}
}
```

### Analyzer plugin debugging

(dart-3.11-tooling-guide)

Use the Plugins screen in the analyzer diagnostics pages to see isolate crashes and stack traces. Plugin stdout is disconnected from the console, so write traces to a log file. [Debug a plugin](https://dart.dev/tools/analyzer-plugins#debug-a-plugin)

### Analysis server performance recording

(dart-3.12.0)

Run `dart info record-performance` to capture execution traces and CPU profiles from running Dart Analysis Server processes when analysis or code completion is slow. [Dart 3.12 announcement](https://dart.dev/blog/announcing-dart-3-12#analysis-server-performance-diagnostics)

## Deprecation policy

### Deprecated APIs in breaking releases

(dart-3.10.0)

Enable `remove_deprecations_in_breaking_versions` to flag deprecated declarations left in a breaking package release. A minor version bump before 1.0, such as 0.1.x to 0.2.0, also counts as breaking. [Lint rule](https://dart.dev/tools/linter-rules/remove_deprecations_in_breaking_versions/)

```yaml
linter:
  rules:
    - remove_deprecations_in_breaking_versions
```

### Use-specific deprecation annotations

(dart-3.10.0)

Choose `@Deprecated.extend`, `.implement`, `.subclass`, `.mixin`, or `.instantiate` to deprecate extension, implementation, extension and implementation together, mixin use, or instantiation, respectively. Use `@Deprecated.optional` on an optional parameter to signal that callers will need to pass it explicitly in a future release. [Dart 3.10 announcement](https://dart.dev/blog/announcing-dart-3-10)

```dart
@Deprecated.extend('Implement Transport instead.')
abstract class Transport {}

int retryCount({
  @Deprecated.optional('Pass attempts explicitly.') int attempts = 3,
}) => attempts;
```

## Dependency resolution and workspaces

### Version solving for Git dependencies

(dart-3.9.0)

In `pubspec.yaml`, set `git.tag_pattern` to the tag prefix and put `version` alongside `git`. Pub considers versions parsed from matching tags, such as `v2.0.1`, when solving the version constraint. [Git dependencies](https://dart.dev/tools/pub/dependencies#git-packages)

```yaml
dependencies:
  my_dependency:
    git:
      url: https://github.com/example/my_dependency
      tag_pattern: v
    version: ^2.0.1
```

### Git LFS for Pub dependencies

(dart-3.12.0)

Pub automatically fetches Git LFS files for Git dependencies when `git lfs` is installed. Use the standard `git:` dependency declaration in `pubspec.yaml`. [Dart 3.12 announcement](https://dart.dev/blog/announcing-dart-3-12#git-lfs-support)

### Root Flutter SDK upper bounds

(dart-3.9.0)

For root packages at language version 3.9 or later, Pub enforces the upper bound in `environment.flutter`. An exact version constraint pins the SDK used by `flutter pub get`. [Flutter SDK constraint change](https://github.com/flutter/flutter/issues/95472)

```yaml
environment:
  sdk: ^3.9.0
  flutter: 3.33.0
```

### Workspace package globs

(dart-3.11.0)

With an SDK lower bound of Dart 3.11 or later, the workspace root's `pubspec.yaml` can use a glob in `workspace` to include packages by directory. [Pub workspaces](https://dart.dev/tools/pub/workspaces)

```yaml
name: workspace
environment:
  sdk: ^3.11.0
workspace:
  - pkg/*
```

### Pub cache garbage collection

(dart-3.11.0)

Run `dart pub cache gc` to remove cached package versions unused by active projects tracked by `dart pub get` since Dart 3.9. The command lists those projects before prompting for confirmation, and projects outside the list need to run `dart pub get` again. [Dart 3.11 release announcement](https://dart.dev/blog/announcing-dart-3-11)

## Compilation and build commands

### Linux cross-compilation targets

(dart-3.8.0)

From Windows, macOS, or Linux, use `--target-os` and `--target-arch` with `dart compile exe` or `dart compile aot-snapshot` to build for native Linux. These commands target Linux ARM64.

```sh
dart compile exe --target-os=linux --target-arch=arm64 bin/main.dart
dart compile aot-snapshot --target-os=linux --target-arch=arm64 bin/main.dart
```

(dart-3.9.0)

Linux cross-compilation with `dart compile exe` and `dart compile aot-snapshot` now accepts `--target-arch=arm` for ARM32 and `--target-arch=riscv64` for RV64GC when used with `--target-os=linux`. [Cross-compilation flags](https://dart.dev/tools/dart-compile#cross-compilation-exe)

### Dart build preview command migration

(dart-3.9.0)

On the beta channel, replace `dart build -f exe <target>` with `dart build cli --target=<target>` when using the `dart build` preview.

```sh
dart build cli --target=bin/main.dart
```

## Package discovery, publishing, and skills

### Package downloads by version

(dart-3.7.0)

The pub.dev weekly downloads chart can show counts by package version. Package maintainers can use these counts to judge whether to backport fixes to older releases.

### Package search autocomplete

(dart-3.7.0)

In pub.dev search, press `Ctrl+Space` to bring up keyword suggestions or type a prefix such as `topic:` or `license:` to trigger suggestions automatically.

### Search liked packages

(dart-3.10.0)

Add `is:liked-by-me` to a pub.dev query, for example `http is:liked-by-me`, to restrict results to packages you have liked. [Liked packages](https://pub.dev/my-liked-packages)

### Disable manual publishing

(dart-3.10.0)

Clear **Enable manual publishing** in the package's **Admin** tab on pub.dev to block `dart pub publish` with personal credentials. The setting lets packages rely on automated publishing. [Dart 3.10 announcement](https://dart.dev/blog/announcing-dart-3-10)

### Package skills and linting

(2026-11-flutter-release-notes)

Packages can ship skills for coding agents. Use `package:skills_lint` to lint package skills. [Package skills](https://dart.dev/ai/package-skills) · [AI tools](https://docs.flutter.dev/ai/tools)
