# Runtime Upgrades and Tooling

## Runtime and native build requirements

### Build and runtime requirements (SDK 55)

SDK 55 requires the New Architecture, so remove `newArchEnabled` from your app config. Supported Node.js ranges are `^20.19.4`, `^22.13.0`, `^24.3.0`, and `^25.0.0`, and iOS builds require Xcode 26 or newer (26.2 by default on EAS) with an iOS deployment minimum of 15.1.

### SDK-aligned package versions (SDK 55)

Expo SDK packages now share the SDK major version. For example, `expo-camera@^55.0.0` is the release line for SDK 55.

### Runtime and native build requirements (SDK 56)

SDK 56 uses React Native 0.85 and React 19.2. Native iOS builds require Xcode 26.4, which is also the default for EAS Build and Workflows profiles with no `image` specified. The minimum deployment targets are iOS and tvOS 16.4 and macOS 13.4. Set `s.platforms = { :ios => '16.4' }` in custom Expo module podspecs.

### SDK 58 runtime and iOS build target (SDK 58; 2026-10-expo-release-notes)

SDK 58 includes React Native 0.88 and is built for iOS 27. [SDK 58 release notes](https://expo.dev/changelog/sdk-58)

## Hermes configuration

### Hermes v1 opt-in (SDK 55)

To opt into Hermes v1, build React Native from source with the `app.json` settings below and pin the compiler in `package.json` with `"overrides": {"hermes-compiler": "250829098.0.4"}` for npm or the corresponding `resolutions` entry for Yarn. Defer the opt-in for Android monorepos until the React Native issue is resolved. [React Native issue #1235](https://github.com/reactwg/react-native-releases/issues/1235)

```json
{"expo":{"plugins":[["expo-build-properties",{"buildReactNativeFromSource":true,"useHermesV1":true}]]}}
```

### Hermes v1 is on by default (SDK 56)

Set `useHermesV1: false` in `expo-build-properties` to opt out of Hermes v1. With Hermes v1, importing `react-native-reanimated` can increase memory use even if the app never calls it. Enable worklets bundle mode to work around that regression. [Worklets bundle mode](https://docs.swmansion.com/react-native-worklets/docs/bundleMode/)

## Precompiled native builds

### Precompiled iOS modules (SDK 56)

Supported Expo modules now use prebuilt XCFrameworks by default in local and EAS iOS builds. Set `EXPO_USE_PRECOMPILED_MODULES=0` in the relevant build environment to build them from source. EAS Build also provides prebuilt iOS artifacts for some community libraries, including `react-native-reanimated` and `react-native-screens`.

### Experimental precompiled headers for Android codegen (SDK 56)

Set `android.usePrecompiledHeaders` in `expo-build-properties` to enable CMake precompiled headers for the C++ code generated for autolinked native modules.

```json
{"expo":{"plugins":[["expo-build-properties",{"android":{"usePrecompiledHeaders":true}}]]}}
```

## App config, plugins, and package selection

### Dynamic app config loading (SDK 55)

`app.config.ts` now uses the project's TypeScript installation for transpilation. Dynamic config loading follows Node.js module loading and experimentally accepts `.mjs`, `.cjs`, `.cts`, and `.mts`.

### Typed config plugins (SDK 56)

Import an Expo package's typed config plugin from `expo-<name>/plugin` in `app.config.ts`. The `plugins` list now accepts paths to local `.ts` plugins, and Expo can load `.mjs` and `.cjs` plugins.

### TypeScript version selected by Expo (SDK 56)

New templates and `npx expo install --fix` select TypeScript 6.0.3. To retain a different version, add `typescript` to `expo.install.exclude` in `package.json`.

### Vector icon dependencies (SDK 56)

The `expo` package dropped its dependency on `@expo/vector-icons`. Add it explicitly to keep using it, or run `npx @react-native-vector-icons/codemod` to migrate to scoped packages such as `@react-native-vector-icons/material-design-icons`.

## Metro resolution and file discovery

### Metro resolution defaults (SDK 55)

`expo.experiments.autolinkingModuleResolution` now defaults to `true` in monorepos so Metro resolves autolinked native modules consistently. `EXPO_USE_FAST_RESOLVER` is obsolete because Metro now has a single resolver implementation.

### Metro filesystem and watcher defaults (SDK 56)

On-demand filesystem discovery is enabled by default, so Metro can resolve files beyond `watchFolders`, including packages in Bun or pnpm global virtual stores. Use `onDemandFilesystem: false` to opt out. Metro defaults to the Node.js watcher and crawler. Set `resolver.useWatchman: true` in Metro config to use Watchman. `import.meta` support is enabled automatically. [On-demand filesystem](https://github.com/expo/expo/pull/45391)

## Development builds and debugging

### Experimental native Log Box (SDK 55)

Set `EXPO_UNSTABLE_LOG_BOX=1` and rebuild your native development app to enable the experimental Log Box. Web enables the new UI by default, and native support requires a development build.

### Dev launcher config (SDK 56)

The dev launcher plugin accepts `defaultLaunchURL`, `skipOnboarding`, and `showMenuAtLaunch` to configure the initial development build experience.
