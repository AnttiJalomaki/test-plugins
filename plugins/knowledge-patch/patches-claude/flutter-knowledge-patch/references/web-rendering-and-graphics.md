# Web, rendering, and graphics

## Wasm setup, hosting, and compatibility

### Web initialization for older projects

(flutter-flutter-wasm-docs-current)

Before enabling Wasm on an older Flutter web project, update `web/index.html` to the web initialization scheme for Flutter 3.22 and later. [Web initialization requirement](https://docs.flutter.dev/platform-integration/web/wasm#modify-the-index-page)

### Browser renderer compatibility

(flutter-flutter-wasm-docs-current)

Use Chromium 119 or later to test the Wasm renderer. The Flutter 3.47.2 docs flag renderer bugs that block Flutter/Wasm in Firefox 120 and later and in Safari, even where WasmGC is available. [Browser compatibility](https://docs.flutter.dev/platform-integration/web/wasm#learn-more-about-browser-compatibility)

### Single-threaded and threaded Wasm hosting

(3.29.0; rendering-and-web)

Flutter web builds can run Wasm single-threaded with standard HTTP response headers. Serve the app with cross-origin isolation headers to enable multithreaded Wasm. For threaded Wasm rendering, Flutter accepts `credentialless` or `require-corp` as the `Cross-Origin-Embedder-Policy` value. Pair either value with `Cross-Origin-Opener-Policy: same-origin`. [Wasm hosting headers](https://docs.flutter.dev/platform-integration/web/wasm#serve-the-built-output-with-an-http-server)

```http
Cross-Origin-Embedder-Policy: credentialless
Cross-Origin-Opener-Policy: same-origin
```

### Cross-origin-isolated web development

(3.41.0)

Run `flutter run -d chrome --wasm --cross-origin-isolation` to enable cross-origin isolation on the development server and exercise threaded Wasm rendering where supported. [Cross-origin isolation flag](https://github.com/flutter/flutter/pull/180026)

### WebAssembly in Chrome extensions

(3.41.0)

Flutter forces single-threaded Wasm rendering when the app runs inside a Chrome extension. [Chrome extension threading](https://github.com/flutter/flutter/pull/179400)

### Detecting the active Wasm build

(rendering-and-web)

Use the compile-time `dart.tool.dart2wasm` flag to tell whether the browser loaded the Wasm build or the JavaScript fallback. [Wasm browser detection](https://docs.flutter.dev/platform-integration/web/wasm#open-the-app-in-a-compatible-web-browser)

```dart
const isRunningWithWasm = bool.fromEnvironment('dart.tool.dart2wasm');
```

### WebAssembly readiness checks

(3.35-guide)

JavaScript web builds now run a Wasm compilation dry run and report compatibility findings as console warnings. Use the disable flag to skip the check.

```sh
flutter build web --no-wasm-dry-run
```

### Locate incompatible transitive imports

(flutter-flutter-wasm-docs-current)

When a build reports `Target dart2wasm failed`, look above the Flutter tool stack trace for the compiler’s `Context:` and `Detailed import paths` output. It shows the dependency chain and the file that imports the unsupported library. [Compiler dependency tree](https://docs.flutter.dev/platform-integration/web/wasm#2-isolate-the-compiler-dependency-tree)

### Legacy web library deprecations

(dart-3.7.0)

Dart 3.7 deprecates `dart:html`, `dart:indexed_db`, `dart:js`, `dart:js_util`, `dart:web_audio`, and `dart:web_gl`. Use `dart:js_interop` for JavaScript interoperability and `package:web` for browser APIs when migrating to WebAssembly-compatible libraries.

### Conditional imports during interop migration

(flutter-flutter-wasm-docs-current)

Keep a legacy JavaScript implementation available during migration by guarding it with `dart.library.js` and supplying the Wasm-compatible implementation under `dart.library.js_interop`. [Legacy import migration](https://docs.flutter.dev/platform-integration/web/wasm#3-migrate-legacy-imports)

```dart
import 'fallback.dart'
    if (dart.library.js) 'legacy_web_interop.dart'
    if (dart.library.js_interop) 'wasm_web_interop.dart';
```

## Wasm builds and debugging

### Release Wasm debugging

(flutter-flutter-wasm-docs-current)

Release Wasm builds strip debug symbols and omit source maps by default. Use `--source-maps` to generate `main.dart.wasm.map` for error tracking, or `--no-strip-wasm` to retain function names in browser stack traces. [Wasm production debugging](https://docs.flutter.dev/platform-integration/web/wasm#wasm-production-debugging)

```sh
flutter build web --wasm --source-maps
flutter build web --wasm --no-strip-wasm
```

### Experimental deferred loading for Wasm

(3.47)

On the main channel, build with the deferred-loading flag to split a Flutter Wasm app into modules that load on demand.

```sh
flutter build web --release --wasm --enable-wasm-deferred-loading
```

### Release Wasm optimization default

(3.32.0)

Release Wasm builds now default to `-O2`.

### Web minification control

(3.35.0)

Use `flutter build web --no-minify` to disable compiler minification. The flag also works with `--wasm`, whose minification default now matches JavaScript builds. [JavaScript flag](https://github.com/flutter/flutter/pull/169102) · [Wasm flag](https://github.com/flutter/flutter/pull/171211) · [Wasm default](https://github.com/flutter/flutter/pull/171710)

### Disabling deprecated JavaScript interop

(2026-11-flutter-release-notes)

Pass `--no-deprecated-js-interop` to disable deprecated JavaScript interop in a Flutter web build. [WebAssembly guide](https://docs.flutter.dev/platform-integration/web/wasm)

```sh
flutter build web --no-deprecated-js-interop
```

## Web development and deployment

### Web hot reload defaults and flag migration

(3.32-guide)

Opt in for a Chrome debug run, then press `r` to hot reload or `R` to hot restart. For VS Code, add `"-d", "chrome", "--web-experimental-hot-reload"` to the launch configuration's `args`.

```sh
flutter run -d chrome --web-experimental-hot-reload
```

(3.35-guide)

Chrome debug runs now enable stateful hot reload by default. Remove `--web-experimental-hot-reload` from launch configurations. To opt out for one run, pass the flag below.

```sh
flutter run -d chrome --no-web-experimental-hot-reload
```

(3.38-guide)

`flutter run -d web-server` now enables stateful hot reload by default for browsers opened manually, including multiple connected browsers. Temporarily opt out with `flutter run -d web-server --no-web-experimental-hot-reload`. [Web hot reload](https://docs.flutter.dev/platform-integration/web/building#hot-reload-web)

(3.44-guide)

Remove `--web-hot-reload` from launch configurations that explicitly enable web hot reload. [Flag deprecation](https://github.com/flutter/flutter/pull/181884)

### Web development configuration and proxy

(3.38-guide)

Place `web_dev_config.yaml` at the project root to configure the `flutter run` web server's host, port, TLS certificate, and headers. Configure proxy paths in the same file to forward requests to another server while the browser calls endpoints on the Flutter dev server's origin. [Web development configuration](https://docs.flutter.dev/platform-integration/web/web-dev-config-file)

### Web development setting precedence

(3.41.0)

Web headers and HTTPS settings passed on the command line take precedence over their counterparts in `web_dev_config.yaml`. [Web CLI precedence](https://github.com/flutter/flutter/pull/179639)

### Chrome debug launch sandbox

(3.41.0)

`flutter run -d chrome` now launches Chrome with its sandbox enabled by default. [Chrome launch flags](https://github.com/flutter/flutter/pull/178670)

### Web base path in debug runs

(3.44-guide)

Use `flutter run -d chrome --base-href /app/` to test a web app under the same base path as its production build. [Web run support](https://github.com/flutter/flutter/pull/180692)

### Web development server file scope

(3.44.0)

The web development server now limits file serving to the project. Local files outside the project are no longer available through that server. [Development server file scope](https://github.com/flutter/flutter/pull/180699)

### Web entrypoint URL setting

(3.35.0)

In custom web bootstrap configuration, change `entryPointBaseUrl` to `entrypointBaseUrl` to keep loading the compiled app from the configured base URL. [Entrypoint option rename](https://github.com/flutter/flutter/pull/170166)

### Static asset URLs for web builds

(3.38.0)

Pass `flutter build web --static-assets-url=https://cdn.example.com/` to specify a URL for static assets served separately from the app. [Web build asset URL](https://github.com/flutter/flutter/pull/171638)

### Web template variables

(3.41.0)

Pass `flutter build web --web-define=APP_TITLE=Example` to substitute a build-time value in a web template. [Web template definitions](https://github.com/flutter/flutter/pull/175805)

### Generated web service worker

(3.41.0)

Flutter deprecated `--pwa-strategy` and changed the generated service worker to clean up its own registration. Supply a custom service worker if your web app relies on offline caching. [Service worker cleanup](https://github.com/flutter/flutter/pull/176834) · [PWA flag deprecation](https://github.com/flutter/flutter/pull/177613)

### Content hashes for web assets

(2026-11-flutter-release-notes)

Use `--web-content-hash` to give built web assets content hashes for cache busting. [Web deployment](https://docs.flutter.dev/deployment/web)

```sh
flutter build web --web-content-hash
```

## Web images and forms

### Web image fallback

(3.29.0)

The automatic HTML image fallback from the 3.28 beta is off by default in 3.29. Set `Image.network`'s `webHtmlElementStrategy` to `WebHtmlElementStrategy.fallback` to try an HTML image element on fetch failure, or use `WebHtmlElementStrategy.prefer` to try the element first.

### Autofill in Safari on iOS 26

(3.44)

Flutter web now preserves autofill across focus changes within a form in Safari on iOS 26. [Safari autofill change](https://github.com/flutter/flutter/pull/182024)

## Renderer selection

### iOS Impeller requirement

(3.29.0)

Flutter 3.29 removes the iOS Skia backend and makes Impeller mandatory. The engine ignores the `FLTEnableImpeller` opt-out in `Info.plist`.

### Android Impeller fallback

(3.29.0)

On Android devices without a working Vulkan driver, Flutter 3.29 automatically uses Impeller with OpenGLES. Android emulators and devices affected by the MediaTek/PowerVR Vulkan disablement also use the OpenGLES backend.

### Android renderer cutoff

(3.32-guide)

Starting in Flutter 3.29.3, Android API 28 and below use Skia, while API 29 and above default to Impeller. Where Impeller is active, devices with MediaTek chips below API 31, PowerVR GPUs older than CXT, and Samsung XClipse GPUs without Vulkan 1.3 use OpenGLES.

### Android fallback without Vulkan

(flutter-impeller-docs-current)

The Flutter 3.47.2 documentation specifies that Android devices without Vulkan support automatically fall back to the legacy OpenGL renderer. [Android Impeller support](https://docs.flutter.dev/perf/impeller#android)

### Android Impeller opt-out

(3.38.0)

The Android opt-out via `--no-enable-impeller` is deprecated. [Impeller opt-out deprecation](https://github.com/flutter/flutter/pull/173375)

### Desktop Impeller defaults and opt-outs

(rendering-and-web)

The Flutter 3.41.5 and 3.44.0 docs describe macOS Impeller as opt-in. Run `flutter run --enable-impeller` when debugging, or add this entry under the top-level `<dict>` in `Info.plist` for deployment. [macOS Impeller settings](https://docs.flutter.dev/perf/impeller#macos)

```xml
<key>FLTEnableImpeller</key>
<true />
```

(3.47)

Impeller is now the default on macOS, Windows, and Linux. macOS also enables wide-gamut color by default on supported hardware. [Impeller](https://docs.flutter.dev/perf/impeller)

- macOS temporarily opts out by setting `FLTEnableImpeller` to false in `Info.plist`.
- On Windows, call `project.set_impeller_switch(flutter::ImpellerSwitch::Disabled);` in `main.cpp`.
- On Linux, call `fl_dart_project_set_enable_impeller(project, FALSE);` in `my_application.cc`.

(flutter-impeller-docs-current)

Pass `--no-enable-impeller` to `flutter run` to disable Impeller for a debug run on macOS, Linux, or Windows. [macOS](https://docs.flutter.dev/perf/impeller#macos) · [Linux](https://docs.flutter.dev/perf/impeller#linux) · [Windows](https://docs.flutter.dev/perf/impeller#windows)

```sh
flutter run --no-enable-impeller
```

## Shaders and GPU resources

### Shader backdrop filters

(3.29.0)

With Impeller, pass `ImageFilter.shader(shader)` to `BackdropFilter` to apply a custom fragment shader to the content behind a widget.

```dart
ClipRect(
  child: BackdropFilter(
    filter: ui.ImageFilter.shader(shader),
    child: child,
  ),
)
```

### Synchronous and floating-point shader textures

(3.41-guide)

Use `dart:ui`'s `decodeImageFromPixelsSync` when you need to bind a texture in the same frame. Flutter supports floating-point textures up to 128 bits per pixel, and `Picture.toImageSync` can render to a specific format such as single-channel 32-bit float.

```dart
import 'dart:ui' as ui;

ui.Image bindFloatTexture(ui.Picture picture, ui.FragmentShader shader) {
  final image = picture.toImageSync(
    128,
    128,
    targetFormat: ui.TargetPixelFormat.rFloat32,
  );
  shader.setImageSampler(0, image);
  return image;
}
```

### Named shader uniforms

(3.41.0)

Set a scalar uniform by its shader name with `shader.getUniformFloat('uTime').set(1.0)`. Name-based access also supports vector uniforms and image samplers, including on the web. [Float uniforms](https://github.com/flutter/flutter/pull/176728) · [Vector uniforms](https://github.com/flutter/flutter/pull/179927) · [Sampler uniforms](https://github.com/flutter/flutter/pull/176749) · [Web support](https://github.com/flutter/flutter/pull/176980)

### Shader sampler filtering

(3.41.0)

Choose the sampling quality for an image bound to a shader, for example `shader.setImageSampler(0, image, filterQuality: FilterQuality.low)`. [Sampler filter quality](https://github.com/flutter/flutter/pull/179760)

### Shader matrix and array uniforms

(3.44.0)

Look up matrix uniforms by name on mobile, desktop, and web, for example with `shader.getUniformMat4('uTransform')`. Web also supports name-based lookup of uniform arrays, including matrix arrays. [Mobile and desktop matrices](https://github.com/flutter/flutter/pull/182117) · [Array lookup](https://github.com/flutter/flutter/pull/180647) · [Web matrices and matrix arrays](https://github.com/flutter/flutter/pull/182249)

### Skia shader diagnostics

(3.44-guide)

The shader compiler now warns when a fragment shader uses features incompatible with Skia, so you can catch renderer compatibility problems at build time. [Shader compiler diagnostics](https://github.com/flutter/flutter/pull/183146)

### OpenGLES render-to-texture coordinates

(3.47)

Remove backend-specific texture-coordinate flips from fragment shaders that sample render-to-texture outputs on OpenGLES. The vertex shader now performs the adjustment. [OpenGLES migration](https://docs.flutter.dev/release/breaking-changes/opengles-render-to-texture-top-down)

### Automatic blur tile mode

(breaking-change-guides)

From Flutter 3.29, `ImageFilter.blur` selects a tile mode automatically when `tileMode` is omitted. Pass `tileMode` explicitly when the blur needs a specific edge behavior. [Blur tile mode guide](https://docs.flutter.dev/release/breaking-changes/image-filter-blur-tilemode)

### Flutter GPU resource creation failures

(3.32.0)

Flutter GPU now throws on resource creation failures. Handle the exception where you allocate GPU resources if the app can recover from a failed allocation.

### Experimental Flutter GPU opt-in

(3.35.0)

Flutter GPU is off by default. Pass `--enable-flutter-gpu` to `flutter run` for an opt-in launch, or set `FLTEnableFlutterGPU` to true in the macOS runner's `Info.plist`. [Runtime default](https://github.com/flutter/flutter/pull/165337) · [Tool and macOS opt-in](https://github.com/flutter/flutter/pull/171404)

### SkSL bundling removal

(3.32.0)

Remove SkSL bundle inputs such as `--bundle-sksl-path` from build scripts. The tooling no longer bundles SkSL or uses the iOS SkSL build target.

## Shapes, fonts, and color

### Rounded superellipses across renderers

(3.32-guide)

Use `RoundedSuperellipseBorder` for a widget shape, `ClipRSuperellipse` for clipping, or the drawing APIs `Canvas.drawRSuperellipse`, `Canvas.clipRSuperellipse`, and `Path.addRSuperellipse`. Flutter 3.32 renders the shape on iOS and Android and falls back to a rounded rectangle elsewhere.

(3.35.0)

Web rendering now supports `RSuperellipse`, so web apps can render the same rounded superellipse shapes used on mobile. [Web shape support](https://github.com/flutter/flutter/pull/171489)

### Font registration order

(3.38.0)

`FontLoader.load()` registers fonts in the order you pass them to `addFont()`, even when the font-data futures finish in a different order. [Font loading order](https://github.com/flutter/flutter/pull/174253)

### Variable font weights

(3.41.0)

`TextStyle.fontWeight` now sets the `wght` axis of variable fonts. Review text styles that also set the weight through `fontVariations`. [Variable-font weight resolution](https://github.com/flutter/flutter/pull/175771)

### macOS Display P3 output

(3.44.0)

Flutter on macOS now supports Display P3 output for wide-gamut colors. [macOS wide-gamut support](https://github.com/flutter/flutter/pull/181769)
