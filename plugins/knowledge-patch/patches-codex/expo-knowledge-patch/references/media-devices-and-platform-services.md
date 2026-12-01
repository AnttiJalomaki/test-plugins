# Media, Devices, and Platform Services

## Expo AV removal from Expo Go (SDK 55)

Expo Go drops `expo-av`, so migrate playback and recording to `expo-video` and `expo-audio`.

## Video playback migration (SDK 55)

Replace `allowsFullscreen` on `VideoView` with `fullscreenOptions={{ enable: true }}` and migrate thumbnail generation from `expo-video-thumbnails` to `generateThumbnailsAsync` in `expo-video`. For track bitrate, use `averageBitrate` and `peakBitrate` in place of deprecated `bitrate`.

## Audio playlists and background recording (SDK 55)

`expo-audio` adds playlists, native preloading, lock-screen controls, and background recording. iOS adds `shouldRouteThroughEarpiece`, and web now supports recording input selection, metering, media controls, and audio sampling.

## Microphone streams and live audio (SDK 56)

Use `useAudioStream` in `expo-audio` for real-time microphone buffers. Live audio exposes `isLive`, `currentOffsetFromLive`, and `error` on `AudioStatus`, and iOS accepts the `isLiveStream` lock-screen option. `playsInSilentMode` now works on Android too.

## Android edge-to-edge and system bars (SDK 55)

Remove `edgeToEdgeEnabled` from app config because edge-to-edge is mandatory when targeting Android 16 or newer. Move bar configuration to the `expo-navigation-bar` and `expo-status-bar` config plugins and remove calls to the deprecated no-op navigation bar background, border, behavior, position, and button-style APIs and status bar `backgroundColor`, `translucent`, and `networkActivityIndicatorVisible` APIs.

## Status and navigation bar controls (SDK 56)

Use the new `NavigationBar` component from `expo-navigation-bar`, for example `<NavigationBar style="auto" hidden={false} />`. Both bar components merge instances in mount order and expose `setStyle()` and `setHidden()` for imperative use. Both config plugins accept options such as `{ "style": "light", "hidden": false }`.

## Notification migration (SDK 55)

Move the removed `notification` app config field to the `expo-notifications` config plugin to avoid a prebuild error. Android push notification calls now throw in Expo Go and require a development build.

## Clipboard listener payloads (SDK 55)

Read clipboard text with `getStringAsync()` after a change event. The listener payload's deprecated `content` property has been removed.

## Carrier data removal on iOS (SDK 55)

`expo-cellular` removes deprecated carrier constants. Carrier methods on iOS now return `null`.

## Stable Android blur (SDK 55)

Wrap the background content in `BlurTargetView` when adopting the new Android blur API. Rename `BlurView`'s `experimentalBlurMethod` prop to `blurMethod`. [Android blur example](https://docs.expo.dev/versions/v55.0.0/sdk/blur-view/#basic-blurview-usage-with-android-support)

## Experimental inbound sharing (SDK 55)

The `expo-sharing` config plugin adds a share extension target on iOS and intent filters on Android for receiving content from other apps. JavaScript receives sharing requests through deep links.

## Alpha iOS widgets and Live Activities (SDK 55)

`expo-widgets` builds iOS widgets and Live Activities with `@expo/ui` SwiftUI layouts. Its shared objects let JavaScript update widget timelines, manage Live Activities, and listen for push-to-start tokens.

## Stable iOS widgets and Live Activities (SDK 56)

`expo-widgets` is stable. Widgets and Live Activities now have full access to the environment and can render without pre-rendering.

## iPhone resizing and orientation locks (2026-10-expo-release-notes; SDK 58)

The iOS 27 SDK makes iPhone apps resizable, including apps with `requireFullScreen` enabled. iOS 27 may ignore `ScreenOrientation.lockAsync()` while the app is resizable. [Orientation locks on iOS 27 and later](https://docs.expo.dev/versions/v58.0.0/sdk/screen-orientation/#orientation-locks-on-ios-27-and-later)

## Foldable hinge state (2026-10-expo-release-notes; SDK 58)

`expo-hinge` exposes the hinge angle and closed, partially open, or fully open state through `useHinge()`, `getHinge()`, and `addHingeListener()` on iOS 27.1 or later and Android 11 or later on foldables. Use hinge state for interactions such as enabling a tabletop camera shutter. [Hinge API](https://docs.expo.dev/versions/v58.0.0/sdk/hinge/)

```tsx
import { useHinge } from 'expo-hinge'
import { Text } from 'react-native'

export default function HingeStatus() {
  const hinge = useHinge()
  return <Text>{JSON.stringify(hinge)}</Text>
}
```

## Safari haptics (SDK 56)

`expo-haptics` now supports Safari on web.

## GLB assets (SDK 56)

`expo-asset` now supports GLB model assets for 3D and AR.
