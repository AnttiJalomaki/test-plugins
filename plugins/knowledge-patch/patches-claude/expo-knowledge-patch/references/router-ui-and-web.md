# Router, UI, and Web

## Routing migrations

### Expo Router migration from React Navigation (SDK 56)

Expo Router now ships its own navigation implementation. Migrate direct `@react-navigation/*` imports in Router apps. Run `npx expo-codemod sdk-56-expo-router-react-navigation-replace src`, replacing `src` with your source directory. Expo Doctor warns when it finds both routing libraries installed. [Router migration guide](https://docs.expo.dev/router/migrate/sdk-55-to-56/)

### Router headless tab reset (SDK 55)

Rename the `reset` prop in headless tabs to `resetOnFocus`.

## Native navigation and safe areas

### Router native tabs (SDK 55)

Native tabs handle safe-area insets by default on iOS and Android and add `listeners` and `screenListeners` for tab events. On iOS, tabs and headers can use Xcode asset catalog icons with `renderingMode`.

### Router native stack and sheets (SDK 55)

On iOS, the native interactive zoom transition is enabled by default, `Stack.Toolbar` exposes native toolbar actions and menus, and form sheet headers adopt Liquid Glass on iOS 26+. SplitView and Android form sheet footers are experimental.

### Experimental Android Router stack features (SDK 56)

Android now supports experimental `Stack.Toolbar` using the iOS API. Experimental Stack v5 adds initial support for Material-style headers and predictive back.

### iPhone Duo navigation and safe areas (SDK 58; 2026-10-expo-release-notes)

iOS can place native bars in a vertical rail on either edge of the display when you use Expo Router's `Stack` or `NativeTabs`, or SwiftUI navigation through Expo UI's `Host`. Run `npx expo install react-native-safe-area-context` to update safe-area handling, and apply horizontal insets with `SafeAreaView` where content needs them, including inside scroll views. [iPhone Duo support](https://expo.dev/changelog/sdk-58#iphone-duo-support)

## Expo UI components and native state

### Expo UI for Jetpack Compose (SDK 55)

The Compose API is now beta and defines native views using the functional DSL, for example `View("MyView") { props -> }`. Compose components accept a `modifiers` array built with `@expo/ui/jetpack-compose/modifiers`, and `Icon` can render Material Symbols XML with `<Icon source={require('./icon.xml')} tintColor="red" size={24} />`.

### Expo UI for SwiftUI (SDK 55)

The SwiftUI beta replaces `DateTimePicker` with `DatePicker`, `Switch` with `Toggle`, and `CircularProgress` and `LinearProgress` with `ProgressView`. `DatePicker` supports `range` and custom labels, and Expo UI now supports custom SwiftUI views and modifiers.

### Stable Expo UI and universal components (SDK 56)

The SwiftUI and Jetpack Compose APIs are stable. Expo UI is included in Expo Go and the default project template. Universal components such as `Host`, `TextInput`, `Slider`, and `BottomSheet` can share a layout across Android, iOS, and web. Web support is experimental. [Universal Expo UI components](https://docs.expo.dev/versions/v56.0.0/sdk/ui/universal/)

### Expo UI native state and worklet callbacks (SDK 56)

Use `useNativeState` to drive SwiftUI or Compose state from JavaScript. On both platforms, `TextField` can take that native state as `value` and a `WorkletCallback` as `onValueChange` for synchronous controlled input. [SwiftUI state](https://docs.expo.dev/versions/v56.0.0/sdk/ui/swift-ui/usenativestate/) · [Compose state](https://docs.expo.dev/versions/v56.0.0/sdk/ui/jetpack-compose/usenativestate/)

### Compose dynamic colors and symbols (SDK 56)

`useMaterialColors` reads Material 3 dynamic colors that follow the system theme. Compose `Icon` can use symbols imported from `@expo/material-symbols`.

### Expo UI community component replacements (SDK 56)

For example, use `import DateTimePicker from '@expo/ui/community/datetime-picker'`. Replacements also cover bottom sheet, masked view, menu, pager view, picker, segmented control, and slider. Check the prop compatibility of the replacement before changing the import. [Supported replacements](https://docs.expo.dev/versions/v56.0.0/sdk/ui/drop-in-replacements/)

## Adaptive SwiftUI layouts and events

### Adaptive SwiftUI layouts (SDK 58; 2026-10-expo-release-notes)

Expo UI's SwiftUI `ArrangementView` arranges a primary and secondary view side by side or as an overlay as the fold and device pose change. Use window size for custom layouts that adapt to folding and split view. [ArrangementView](https://docs.expo.dev/versions/v58.0.0/sdk/ui/swift-ui/arrangementview/)

### SwiftUI hinge events (SDK 58; 2026-10-expo-release-notes)

Attach the `onHingeChange` modifier to an individual SwiftUI view to react to hinge changes. A handler created with `useWorkletCallback` runs on the UI thread. [onHingeChange](https://docs.expo.dev/versions/v58.0.0/sdk/ui/swift-ui/modifiers/#onhingechangehandler)

## Blur and glass effects

### Stable Android blur (SDK 55)

Wrap the background content in `BlurTargetView` when adopting the new Android blur API. Rename `BlurView`'s `experimentalBlurMethod` prop to `blurMethod`. [Android blur example](https://docs.expo.dev/versions/v55.0.0/sdk/blur-view/#basic-blurview-usage-with-android-support)

### Liquid Glass availability (SDK 58; 2026-10-expo-release-notes)

`expo-glass-effect` reports `isLiquidGlassAvailable` as `true` in apps built with the iOS 27 SDK. [Liquid Glass availability change](https://github.com/expo/expo/pull/49850)

## Web rendering, loaders, and DOM components

### Router web rendering and server types (SDK 55)

Expo Router adds alpha server-side rendering and experimental data loaders. Replace the removed `ExpoRequest` and `ExpoResponse` exports from `expo-router/server` with the standard `Request` and `Response` types.

### Router streaming SSR and metadata (SDK 56)

On web, enabling `unstable_useServerRendering` now streams server-rendered output. Export `generateMetadata` for metadata on the initial page load, and use `<Head>` for updates after hydration. [Server rendering metadata](https://docs.expo.dev/router/web/server-rendering/#metadata)

### Router loader helpers (SDK 56)

`createStaticLoader` passes only route params. `createServerLoader` always supplies a `request` and throws if used during static generation. [Server API](https://docs.expo.dev/versions/v56.0.0/sdk/server/#createstaticloaderfn)

### Router loading fallback (SDK 56)

Export `SuspenseFallback` from a `_layout` route to override its default loading UI. The fallback can receive route parameters.

```tsx
import { Stack } from 'expo-router';
import { ActivityIndicator } from 'react-native';

export function SuspenseFallback() { return <ActivityIndicator />; }
export default function Layout() { return <Stack />; }
```

### DOM component WebView default (SDK 56)

DOM components now use `@expo/dom-webview` by default. Remove `react-native-webview` if it was installed only to support DOM components, or keep it and opt out of the new default. [DOM component setup](https://docs.expo.dev/guides/dom-components/#usage)
