# JavaScript and observability

## Module setup and types

### JavaScript environment setup

Source batch: `2026-10-react-react-native-release-notes`.

Replace imports of the deprecated `react-native/Libraries/Core/InitializeCore` with `import 'react-native/setup-env';`.

### Deep imports and strict TypeScript types

Source batch: `0.77-0.81`.

Some internal modules converted to ES exports in 0.79, so a deep `require()` can now return the default export under `.default`, and named-only modules need a namespace or named import. In 0.80, deep imports trigger app-source warnings, so use root imports such as `import {ImageBackground} from 'react-native'` and opt into the generated, root-only Strict TypeScript API in `tsconfig.json`. [Strict TypeScript API guide](https://reactnative.dev/docs/strict-typescript-api)

### TypeScript module augmentation

Source batch: `2026-10-react-react-native-release-notes`.

Generated props and style types support TypeScript module augmentation, so libraries can extend those interfaces.

### Standard URL members

Source batch: `0.82-0.85`.

0.84 fills in standard `URL` properties such as `hash`, `host` and `pathname`, and `URLSearchParams` methods such as `get()`, `set()` and `delete()`.

## Errors and instrumentation

### Uncaught JavaScript error reporting

Source batch: `0.77-0.81`.

In 0.81, DevTools displays uncaught errors with their original message, stack and cause, plus an owner stack for component errors. Check whether error reporting that relies on `console.error` needs to account for errors now reported as uncaught.

### Unhandled promise rejections

Source batch: `0.82-0.85`.

In 0.82, unhandled promise rejections surface through uncaught JavaScript error reporting and can appear in the console and existing error-reporting integrations after an upgrade.

### Error reporting opt-out

Source batch: `0.86.0`.

Set `reportErrorsAsExceptions` to the boolean `false` to opt out of exception reporting. Replace falsy placeholders such as `null` or `0` with `false` when opting out.

### Component instrumentation hook argument

Source batch: `0.86.0`.

The second argument passed to the hook registered with `AppRegistry.setComponentProviderInstrumentationHook` is deprecated and now warns when called. Remove calls to that argument from instrumentation hooks.

### Owner stacks with Babel function-name transforms

Source batch: `0.82-0.85`.

0.82 supports React owner stacks even when the app uses `@babel/plugin-transform-function-name`.

## Performance and intersection observation

### Web Performance APIs

Source batch: `0.82-0.85`.

The 0.82 Canary support becomes stable in 0.83. Use `performance.mark()`, `performance.measure()` and `performance.getEntries*()` for timings, and `PerformanceObserver` for entries such as `event` and `longtask`, including in production builds.

### Event Timing threshold

Source batch: `0.86.0`.

Event observations now default to a 104 ms `durationThreshold`. To observe shorter events, use `observer.observe({type: 'event', durationThreshold: 16})` on a `PerformanceObserver` instance.

### Intersection Observer in Canary

Source batch: `0.82-0.85`.

0.83 Canary adds `IntersectionObserver` to asynchronously track intersections between a native element and an ancestor. [React Native `IntersectionObserver` API](https://reactnative.dev/docs/next/global-intersectionobserver)

## DevTools recording and inspection

### DevTools network and performance panels

Source batch: `0.82-0.85`.

0.83 records requests from `fetch`, `XMLHttpRequest` and `Image`, with initiator information and network events in the Performance timeline alongside React tracks and User Timing entries. Expo-specific request sources use the separate Expo Network panel, whose captures lack initiators and Performance integration. In 0.84 the in-app Element Inspector drops its legacy Perf and Network tabs.

### Renderer operations in DevTools traces

Source batch: `0.86.0`.

React Native DevTools performance traces include a dedicated track for renderer operations.

### DevTools screenshots

Source batch: `2026-10-react-react-native-release-notes`.

On the experimental release level, use the CDP command `Page.captureScreenshot` to capture an app screenshot. The Performance panel also supports screenshots in recordings on that release level.

### DevTools WebSocket inspection

Source batch: `2026-10-react-react-native-release-notes`.

The Canary release level adds WebSocket events to the DevTools Network panel.

### DevTools color-scheme emulation

Source batch: `0.86.0`.

Use the CDP command `Emulation.setEmulatedMedia` with `features: [{name: 'prefers-color-scheme', value: 'dark'}]` to emulate dark mode. Use `'light'` to emulate light mode.

## Debugger connections and LogBox

### DevTools desktop launch and concurrent clients

Source batch: `0.82-0.85`.

0.83 launches DevTools in a bundled desktop app, with browser fallback if the app download fails. 0.85 allows multiple simultaneous CDP connections, so DevTools and another debugger can stay attached to the same app.

### DevTools connections over HTTPS

Source batch: `0.86.0`.

DevTools derives its WebSocket scheme and port from the dev-server URL. On iOS, inspector and debugger connections also derive their scheme from the bundle URL, supporting HTTPS bundle servers.

### Android LogBox dismissal

Source batch: `0.86.0`.

The Android back button can dismiss LogBox notification toasts and the LogBox inspector overlay.
