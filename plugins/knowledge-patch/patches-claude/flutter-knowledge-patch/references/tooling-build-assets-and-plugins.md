# Flutter tooling, builds, assets, and plugins

## Widget previews

### Widget previews: experimental setup and stable capabilities

(3.32.0)

Widget previews are experimental in Flutter 3.32.0. Annotate a widget factory with `@Preview()` and run `flutter widget-preview start` from the project directory. The tool discovers annotated factories and renders them in a browser-based preview environment.

```dart
import 'package:flutter/widget_previews.dart';
import 'package:flutter/widgets.dart';

@Preview()
Widget logoPreview() => const FlutterLogo(size: 48);
```

(3.47)

Widget previews are stable. The abstract `PreviewThemeData` API supports applying multiple theme layers in order, and web previews synchronize the project's `web/` files so they can use its customized `index.html`.

### Widget preview configuration

(3.35.0)

Replace the `height` and `width` arguments on `@Preview` with `size: Size(width, height)`. Previews can set `theme` and `brightness`, supply localizations, and run in pub workspaces or projects with Dart part files. [Preview sizing](https://github.com/flutter/flutter/pull/168063) · [Appearance](https://github.com/flutter/flutter/pull/167001) · [Localizations](https://github.com/flutter/flutter/pull/169229) · [Workspaces](https://github.com/flutter/flutter/pull/171538) · [Part files](https://github.com/flutter/flutter/pull/171027)

### Widget previews in IDEs

(3.38-guide)

The experimental Widget Previewer can run inside VS Code, IntelliJ, and Android Studio. It filters previews to the selected source file by default and can display previews from a single project or Pub workspace. [Widget Previewer](https://docs.flutter.dev/tools/widget-previewer)

### Widget preview filtering

(3.44-guide)

The experimental Widget Previewer can filter previews by group, name, script URI, or package URI. [Widget Previewer](https://docs.flutter.dev/tools/widget-previewer)

### Reusable widget preview annotations

(3.38-guide)

Extend `Preview` to define a reusable annotation, set `group` to organize related previews, or use `MultiPreview` to generate several variants from one annotation. [Widget Previewer](https://docs.flutter.dev/tools/widget-previewer)

```dart
import 'package:flutter/widget_previews.dart';

class CompactPreview extends Preview {
  const CompactPreview() : super(group: 'Compact');
}
```

### Widget preview annotation arguments

(3.38-guide)

`@Preview` now accepts private constants as arguments. Callback arguments such as `wrapper` and `theme` still need public, statically accessible names. [Widget Previewer](https://docs.flutter.dev/tools/widget-previewer)

### Widget Preview Inspector

(3.41-guide)

The experimental Widget Previewer includes a Flutter Inspector for layout and state. If project widgets are missing, open the Inspector settings and add your project's package directory.

### Native imports in widget previews

(3.41-guide)

Preview dependencies can import `dart:ffi` or `dart:io`. Calling those APIs displays an error in the preview, so use conditional imports to provide web-compatible implementations. [Conditional imports](https://dart.dev/tools/pub/create-packages#conditionally-importing-and-exporting-library-files)

### Widget preview CLI for IDE integrations

(3.38.0)

Move `--dtd-url` from the global Flutter options to `flutter widget-preview start --dtd-url=<uri>`. The subcommand also supports `--machine` for tool consumers. [DTD option placement](https://github.com/flutter/flutter/pull/173712) · [Machine mode](https://github.com/flutter/flutter/pull/173654)

## DevTools, IDEs, and profiling

### DevTools widget selection

(3.29.0)

The new inspector is enabled by default and can automatically refresh on hot reload and navigation. On-device widget selection stays active across taps until you exit selection mode, which you can do with the on-device button.

### DevTools severity filtering

(3.29.0)

The Logging tool can filter by severity and displays severity, category, zone, and isolate metadata.

### Flutter Property Editor

(3.32-guide)

Edit widget properties and read their API documentation in the Flutter Property Editor sidebar in VS Code or the tool window in Android Studio and IntelliJ.

### Offline network inspection

(3.32-guide)

The DevTools Network screen now supports offline use.

### IDE compatibility

(3.35-guide)

IDE support for Flutter SDKs before 3.13 is deprecated. Flutter IntelliJ plugin M87 adds support for Android Studio Meerkat and Narwhal and makes the plugin installable in CLion, GoLand, and PyCharm.

### IDE checks in flutter doctor

(3.38.0)

`flutter doctor` no longer validates IDE installations. [Doctor validation change](https://github.com/flutter/flutter/pull/171924)

### DevTools WebAssembly default

(3.41-guide)

DevTools now uses the Wasm build by default. Use its settings dialog to switch back to the JavaScript build.

### Text layout debugging

(3.38.0)

Set `debugPaintTextLayoutBoxes = true` from `package:flutter/rendering.dart` in a debug run to draw text layout boxes. [Text layout debug flag](https://github.com/flutter/flutter/pull/168876)

### Deep link validation in DevTools

(release-and-news-catalogs)

DevTools can validate iOS deep links starting with Flutter 3.27. Android deep link validation has been available since Flutter 3.22. [Validate deep links](https://docs.flutter.dev/tools/devtools/deep-links)

### Microtask profiling

(3.35.0)

Run `flutter run --profile --profile-microtasks` to record Dart microtask activity while profiling an app. [Run flag](https://github.com/flutter/flutter/pull/170877) · [Dart microtask events](https://github.com/flutter/flutter/pull/171035)

### Runtime SDK version

(3.32.0)

Read `const String.fromEnvironment('FLUTTER_VERSION')` to include the Flutter SDK version used to build the app in diagnostics.

## Assets and project metadata

### Project feature flags

(3.35.0)

Set supported Flutter feature flags in the app's `pubspec.yaml`. Use `flutter doctor -v` to inspect enabled flags. [Project feature flags](https://github.com/flutter/flutter/pull/167953) · [SwiftPM flag](https://github.com/flutter/flutter/pull/168433) · [Doctor output](https://github.com/flutter/flutter/pull/171307)

```yaml
flutter:
  config:
    enable-swift-package-manager: false
```

### Explicit dependencies and build dependency closure

(3.32.0)

Flutter enables `--explicit-package-dependencies` by default. Declare each package the app imports in the app's `pubspec.yaml`, including when the app is part of a workspace.

(3.35.0)

Flutter bundles assets and plugins only from the app's transitive dependency graph. The tool removes the `--explicit-package-dependencies` option and its opt-out, so delete either spelling from scripts. [Bundling scope](https://github.com/flutter/flutter/pull/160443) · [Flag removal](https://github.com/flutter/flutter/pull/169950)

### Generated localization imports and synthetic package removal

(3.32.0)

To migrate off `package:flutter_gen`, set `synthetic-package: false` in `l10n.yaml` and import `app_localizations.dart` from the configured output directory in your app. Use `flutter: {generate: true}` in `pubspec.yaml` to enable generation.

(3.35.0)

The localization generator removes support for the synthetic `package:flutter_gen` package. Remove any remaining `synthetic-package: true` settings from `l10n.yaml`. [Synthetic package removal](https://github.com/flutter/flutter/pull/169893)

### Plugin metadata file removal

(3.35.0)

Flutter stops generating `.flutter-plugins`, and its Android Gradle integration stops reading it. Migrate scripts that read it to `.flutter-plugins-dependencies`. [Generation removal](https://github.com/flutter/flutter/pull/169320) · [Gradle handling](https://github.com/flutter/flutter/pull/169317) · [Metadata consumer migration](https://github.com/flutter/flutter/pull/169319)

### SDK version file migration

(3.38-guide)

Update SDK inspection scripts that read the root `version` file to read `bin/cache/flutter.version.json` instead. [SDK version file change](https://github.com/flutter/flutter/pull/172793)

### Asset manifest generation

(3.38-guide)

Flutter builds now omit `AssetManifest.json` by default. Update scripts and runtime code that expect that JSON file to exist. [Asset manifest change](https://github.com/flutter/flutter/pull/172594)

### Platform-specific assets

(3.41-guide)

Set `platforms` on an asset entry in `pubspec.yaml` to bundle it only for those targets. Omit the field for assets shared by all targets.

```yaml
flutter:
  assets:
    - path: assets/logo.png
    - path: assets/web_worker.js
      platforms: [web]
    - path: assets/desktop_icon.png
      platforms: [windows, linux, macos]
```

### Absolute asset paths rejected

(3.38.0)

Use package-relative paths such as `assets/logo.png` in the `flutter.assets` list in `pubspec.yaml`. Flutter tooling now errors on absolute asset entries. [Asset path validation](https://github.com/flutter/flutter/pull/174230)

### Build-time asset transformations

(release-and-news-catalogs)

Flutter 3.22 supports custom transformations that convert assets to another format during the build. [Transforming assets at build time](https://docs.flutter.dev/ui/assets/asset-transformation)

### Duplicate shader declarations

(3.41.0)

Declare a shader under `flutter.shaders` in `pubspec.yaml`. The build now fails if the same shader is also listed under `flutter.assets`. [Shader validation](https://github.com/flutter/flutter/pull/176866)

### Shader flavors and transformers

(3.44.0)

Shader entries in `pubspec.yaml` can use `flavors` to limit which builds bundle a shader and `transformers` to process it at build time. [Shader asset options](https://github.com/flutter/flutter/pull/181889)

```yaml
flutter:
  shaders:
    - path: shaders/effect.frag
      flavors:
        - staging
```

### Lockfiles for new projects

(3.44.0)

`flutter create` now generates a `pubspec.lock` to preserve the pinned dependency versions for the new project. [Project lockfile generation](https://github.com/flutter/flutter/pull/175352)

## Build hooks and code assets

### Build hooks, native assets, and data assets

(3.35.0)

Native assets advance to preview. Build hooks can consume user defines from the pubspec, with workspace builds taking those settings from the workspace root. [Preview status](https://github.com/flutter/flutter/pull/169194) · [Pubspec user defines](https://github.com/flutter/flutter/pull/166940) · [Workspace configuration](https://github.com/flutter/flutter/pull/166977)

(3.38.0)

Flutter enables Dart build hooks and code assets on stable. Flutter also adds support for bundling data assets produced by build hooks. [Stable build hooks](https://github.com/flutter/flutter/pull/176285) · [Data assets](https://github.com/flutter/flutter/pull/174685)

### Build-hook toolchain requirements

(3.41.0)

Android builds can run hooks without an NDK when the hooks have no native compilation to perform. Unit tests can also run build hooks without Flutter requiring a native compiler toolchain up front. [Android NDK requirement](https://github.com/flutter/flutter/pull/180594) · [Unit-test toolchain requirement](https://github.com/flutter/flutter/pull/178954)

### Package build-hook entry point

(dart-3.11-tooling-guide)

Put the hook in `hook/build.dart`, which `dart run`, `dart build`, and `dart test` discover automatically. The `hooks` package's `build` function reads a `BuildInput` and writes the result through a `BuildOutputBuilder`. This C example uses `dart pub add hooks code_assets native_toolchain_c logging` and expects `src/<package-name>.c`. [Hook layout](https://dart.dev/tools/hooks#introduction) · [Automatic bundling](https://dart.dev/tools/hooks#generate-assets) · [C build hook](https://dart.dev/tools/hooks#create-hook)

```dart
import 'package:hooks/hooks.dart';
import 'package:logging/logging.dart';
import 'package:native_toolchain_c/native_toolchain_c.dart';

Future<void> main(List<String> args) async {
  await build(args, (input, output) async {
    final packageName = input.packageName;
    await CBuilder.library(
      name: packageName,
      assetName: '$packageName.dart',
      sources: ['src/$packageName.c'],
    ).run(input: input, output: output, logger: Logger(packageName));
  });
}
```

### Build-hook inputs and files

(dart-3.11-tooling-guide)

Read `input.assets` and `input.metadata` for outputs from direct dependencies. Their hooks run first, so packages using hooks cannot form dependency cycles. Store generated and downloaded files in `input.outputDirectoryShared`. [Build hooks](https://dart.dev/tools/hooks#build-hooks) · [Shared output directory](https://pub.dev/documentation/hooks/latest/hooks/HookInput/outputDirectoryShared.html)

### Build-hook environment

(dart-3.11-tooling-guide)

Hooks inherit only `PATH`, `HOME`, `USERPROFILE`, `SYSTEMDRIVE`, `SYSTEMROOT`, `WINDIR`, `PROGRAMDATA`, `TEMP`, `TMP`, `TMPDIR`, `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`, `LIBCLANG_PATH`, `ANDROID_HOME`, `ANDROID_NDK`, `ANDROID_NDK_HOME`, `ANDROID_NDK_LATEST_HOME`, `ANDROID_NDK_ROOT`, and variables starting with `NIX_`. Changes to those variables invalidate the hook cache. [Hook environment](https://dart.dev/tools/hooks#environment-variables)

### Code asset IDs and FFI bindings

(dart-3.11-tooling-guide)

A hook emits code assets under its own package as `package:<package-name>/<asset-name>`. `@Native` defaults to the declaring library's URI, so a `native_add_library` package using the hook above can bind its exported C `add` symbol in `lib/native_add_library.dart`. Set `assetId:` explicitly if the binding lives under a different URI. [Referencing assets](https://dart.dev/tools/hooks#reference-assets)

```dart
import 'dart:ffi';

@Native<Int32 Function(Int32, Int32)>()
external int add(int a, int b);
```

## Plugins and machine tooling

### Plugin declarations without native code

(3.35-guide)

Remove `pluginClass: none` from a platform entry in a plugin's `pubspec.yaml` when that platform has no native code. Recent Flutter releases accept platform entries that omit `pluginClass`.

### Dart plugin registration metadata

(3.38.0)

Omit `dartPluginClass` from a plugin platform declaration when it has no Dart registration class. Explicit `dartPluginClass: none` now produces a warning. [Dart plugin metadata warning](https://github.com/flutter/flutter/pull/172315)

### FFI plugin template deprecation

(3.44-guide)

The `plugin_ffi` template is deprecated. Use the plugin template with FFI support for new plugins. [Template change](https://github.com/flutter/flutter/pull/181588)

### MCP server on the stable SDK channel

(3.35-guide)

The stable Dart SDK now includes the experimental Dart and Flutter MCP server. Connected clients can inspect a running widget tree, run analysis, and manage dependencies. [MCP server setup](https://dart.dev/tools/mcp-server)

### Reading package files through MCP

(dart-3.11.0)

MCP clients can use `read_package_uris` to resolve `package:` URIs in the context of a project and read the corresponding files from its dependencies. [Dart 3.11 release announcement](https://dart.dev/blog/announcing-dart-3-11)

### Hot reload through MCP

(3.44-guide)

A connected Dart and Flutter MCP client can automatically discover running Dart and Flutter apps and trigger hot reload after editing an app. [MCP server](https://docs.flutter.dev/ai/mcp-server)

### Dependency search through MCP

(3.44)

MCP clients can search files inside a project's package dependencies without full access to the local pub cache. [Dart and Flutter MCP server](https://docs.flutter.dev/ai/mcp-server)

### Tooling endpoints from machine output

(3.38.0)

JSON clients of `flutter run --machine` can read `app.dtd` and `app.devTools` events to discover the Dart Tooling Daemon and DevTools endpoints. Web applications also report a DTD URI. [Machine events](https://github.com/flutter/flutter/pull/176655) · [Web DTD URI](https://github.com/flutter/flutter/pull/177321)

### Custom-device configuration

(3.35.0)

Custom-device command templates can interpolate `${buildMode}`, `${icuDataPath}`, and `${engineRevision}`. `flutter attach` can discover an engine already running on a custom device. [Command substitutions](https://github.com/flutter/flutter/pull/164455) · [Attach discovery](https://github.com/flutter/flutter/pull/170635)

### Dart Development Service flag migration

(3.35.0)

Use `--no-dds` in place of `--disable-dds` and `--dds` in place of `--no-disable-dds`. The tool warns when it sees either legacy flag. [DDS flag migration](https://github.com/flutter/flutter/pull/172790)

### Dart defines in flutter assemble

(3.38.0)

Use `--dart-define=APP_ENV=staging` or `-D APP_ENV=staging` with `flutter assemble`. The old `--define` and `-d` options are deprecated. [Assemble define flags](https://github.com/flutter/flutter/pull/172510)

## AI packages and server integration

### Firebase AI package migration

(3.32-guide)

The `firebase_ai` client SDK supersedes `firebase_vertexai` and supports both the Gemini Developer API and Vertex AI. Existing `firebase_vertexai` apps continue to work during the migration.

### Server-managed prompt templates

(3.44)

The `firebase_ai` client supports Server Prompt Templates, so Flutter apps can invoke prompts managed on the server and update the template independently of the app release. [Server Prompt Templates](https://firebase.google.com/docs/ai-logic/server-prompt-templates/get-started?api=dev#high-level-use-template-in-code)

### Genkit Dart preview

(3.44)

Genkit runs on Dart servers and in Flutter clients. Register a provider plugin in `Genkit(plugins: ...)` and pass a provider model reference to `generate`. This example takes the configured model ID as its command-line argument. [Genkit Dart announcement](https://dart.dev/blog/announcing-genkit-dart-build-full-stack-ai-apps-with-dart-and-flutter)

```dart
import 'package:genkit/genkit.dart';
import 'package:genkit_google_genai/genkit_google_genai.dart';

Future<void> main(List<String> args) async {
  final ai = Genkit(plugins: [googleAI()]);
  final response = await ai.generate(
    model: googleAI.gemini(args.single),
    prompt: 'Summarize how Flutter lays out widgets.',
  );
  print(response.text);
}
```

### Dart in Cloud Functions for Firebase

(dart-3.12.0)

Cloud Functions for Firebase has experimental Dart support. Put data models and validation rules in a shared Dart package so both your Flutter app and your functions can import them. [Dart 3.12 announcement](https://dart.dev/blog/announcing-dart-3-12#cloud-functions)

### GenUI client functions

(3.47)

`genui` 0.10.0 supports A2UI client-side functions for validation and derived values that the client can evaluate locally. Protocol types such as expressions and catalog entries are available in `a2ui_core`.

## SDK installation and release planning

### Stable Linux SDK archive

(3.47.0)

The stable Linux SDK archive was released on 2026-08-12 with Dart 3.13.0 at Flutter revision `4cf24164269a5ebf0c16a028a00727d0e77bbb05`. For a pinned Linux installation, use `stable/linux/flutter_linux_3.47.0-stable.tar.xz` and verify its SHA-256 digest is `26cd99d3d94b1367e6b50535a18aeef0282c10a535bbe3ec493534dcdab75296`.

### Stable release branch cutoffs

(release-and-news-catalogs)

Land a Dart or Flutter change by the branch cutoff for it to ship in the targeted stable release. The 2026 cutoffs were January 6 for Flutter 3.41 (February), April 7 for 3.44 (May), July 7 for 3.47 (August), and October 6 for 3.50 (November). [Public release windows](https://docs.flutter.dev/install/archive#public-release-windows)

### Beta release cadence

(release-and-news-catalogs)

Flutter beta usually ships on the first Wednesday of the month, and a fix typically reaches beta about two weeks after landing on the main channel. Roughly every third beta is promoted to stable. [SDK archive](https://docs.flutter.dev/install/archive#overview)

### SDK installation from the main channel

(release-and-news-catalogs)

The archive provides installation bundles for stable and beta. To install from the `main` channel, clone the branch and run `flutter --version` to download the SDK dependencies. [Main channel](https://docs.flutter.dev/install/archive#main-channel)

```sh
git clone -b main https://github.com/flutter/flutter.git
./flutter/bin/flutter --version
```

### SDK build provenance

(release-and-news-catalogs)

Use the SDK archive’s **Provenance** field to retrieve SLSA build provenance for an SDK download as JSON. [SDK archive](https://docs.flutter.dev/install/archive#overview)
