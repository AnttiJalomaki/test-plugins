# Metro, networking, and tooling

## Metro resolution, bundles, and CLI

### Community CLI shortcuts and log streaming

*Source batch: `0.77-0.81`.*

0.77 drops Metro's `a` and `i` shortcuts and turns off JavaScript log streaming. Run `run-android` and `run-ios` directly, and use `npx @react-native-community/cli start --client-logs` to opt back into streaming in 0.78.

### Metro package imports and exports

*Source batch: `0.77-0.81`.*

React Native 0.79 enables both `package.json` `"imports"` and `"exports"` resolution by default in Metro 0.82. Set `resolver.unstable_enablePackageExports = false` in `metro.config.js` if package export resolution breaks a dependency.

### Community CLI Metro hooks

*Source batch: `0.77-0.81`.*

In 0.81, `resolveRequest` and `getModulesRunBeforeMainModule` in Community CLI projects' `metro.config.js` take effect. Remove stale overrides if the upgrade changes module resolution or startup order unexpectedly.

### Android JavaScript bundle compression

*Source batch: `0.77-0.81`.*

0.79 stores the JavaScript bundle uncompressed in the APK by default. To reduce installed size, set `enableBundleCompression = true` in the `react { ... }` block of `android/app/build.gradle`.

### Android development server address

*Source batch: `0.82-0.85`.*

In 0.85, set `reactNativeDevServerIp` in `android/gradle.properties` to specify the development server IP at build time.

### Development bundle-load reporting

*Source batch: `0.86.0`.*

Custom development tooling can supply `global.__BUNDLE_LOADER_REPORTER__` to receive callbacks during development-mode bundle loads from Metro. [Reporter change](https://github.com/facebook/react-native/commit/1e0c1f886ba9de7541eeb753091715011c515c00)

## HTTPS development servers

### Metro TLS

*Source batch: `0.82-0.85`.*

In 0.85, set `server.tls` on the exported Metro configuration to serve bundles over HTTPS and Fast Refresh over WSS.

```js
const fs = require('fs')
config.server.tls = {
  ca: fs.readFileSync('ca.pem'),
  cert: fs.readFileSync('cert.pem'),
  key: fs.readFileSync('key.pem'),
}
```

### DevTools connections over HTTPS

*Source batch: `0.86.0`.*

DevTools derives its WebSocket scheme and port from the dev-server URL. On iOS, inspector and debugger connections also derive their scheme from the bundle URL, supporting HTTPS bundle servers.

## JavaScript environment, Babel, linting, and tests

### JavaScript environment setup

*Source batch: `2026-10-react-react-native-release-notes`.*

Replace imports of the deprecated `react-native/Libraries/Core/InitializeCore` with `import 'react-native/setup-env';`.

### Babel platform inlining

*Source batch: `2026-10-react-react-native-release-notes`.*

To inline `Platform.OS` and `Platform.select(...)` in a custom Babel setup, pass both options to the React Native preset, for example `{platform: 'ios', inlinePlatform: true}`.

### ESLint flat configuration

*Source batch: `0.82-0.85`.*

The React Native ESLint config supports ESLint 9 flat configuration in 0.84.

### Jest preset package

*Source batch: `0.82-0.85`.*

In 0.85, install `@react-native/jest-preset` as a development dependency and set `preset: '@react-native/jest-preset'` in the Jest configuration.

## Android debug builds

### Android optimized debug builds

*Source batch: `0.82-0.85`.*

Use `npx react-native run-android --mode debugOptimized` or `npx expo run:android --variant debugOptimized` to keep JavaScript DevTools with the optimized native build. Choose plain `debug` for C++ debugging. This build type was also backported to 0.81 and Expo SDK 54.

## Network customization and inspection APIs

### Networking interceptor deprecations

*Source batch: `0.82-0.85`.*

Android's `sendRequestInternal` is deprecated in 0.83. In 0.84, tooling that uses `XHRInterceptor` or `WebSocketInterceptor` should migrate to the CDP `Network` domain.

### iOS native request customization

*Source batch: `0.86.0`.*

Use `RCTHTTPRequestInterceptor` to selectively modify HTTP requests, `RCTSetCustomMultipartDataTaskRequestInterceptor` to modify multipart data-task requests before sending, and `SRWebSocketProvider` to selectively inject WebSocket headers. [HTTP](https://github.com/facebook/react-native/commit/0c7d780aa03e7a3fccd24553fdb59ce3219139b2) · [Multipart](https://github.com/facebook/react-native/commit/59b8886bb85f3c4c4b4ef55536d8ffeb4e5b3102) · [WebSocket](https://github.com/facebook/react-native/commit/f3aa8c21d1349b3c968c601ef89850427dfdcf64)

### Android WebSocket cookie headers

*Source batch: `0.86.0`.*

Android now forwards explicit `Cookie` headers from the `WebSocket` constructor's `headers` option. Pass one with `new WebSocket(url, [], {headers: {Cookie: 'session=example'}})`.

### Android default User-Agent

*Source batch: `2026-10-react-react-native-release-notes`.*

Android network requests now default to a `User-Agent` containing the app name and version, matching iOS.

### Android network inspection for third-party stacks

*Source batch: `2026-10-react-react-native-release-notes`.*

Android networking libraries can send network events to DevTools through the unstable reporting API. [Reporting API](https://github.com/react/react-native/commit/83d0be8958bf19120cd0cc92880175bfe5dbafbd)
