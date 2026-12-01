# Platform behavior

## System navigation and coordinates

### Android 16 system navigation

Source batch: `0.77-0.81`.

0.81 targets API 36 by default, with mandatory edge-to-edge and predictive back enabled by default. Set `edgeToEdgeEnabled=true` in `gradle.properties` to enable edge-to-edge on supported older Android releases, and migrate or temporarily opt out of predictive back if custom native code overrides `onBackPressed()`.

### Android navigation-bar contrast

Source batch: `0.86.0`.

React Native honors the Android theme's `enforceNavigationBarContrast` setting. Set it in the app theme with an item such as `<item name="android:enforceNavigationBarContrast">false</item>`.

### Android edge-to-edge measurements

Source batch: `0.86.0`.

React Native accounts for edge-to-edge when Android 15+ enforces it, even with `edgeToEdgeEnabled` unset. Edge-to-edge coordinates from `measureInWindow` are corrected, along with `Dimensions.get('window')` values on Android versions below 15 when edge-to-edge is enabled.

### Android back-event timestamps

Source batch: `0.86.0`.

`BackHandler` listeners for `hardwareBackPress` now receive an event with the native `timeStamp`.

```js
import {BackHandler} from 'react-native';

BackHandler.addEventListener('hardwareBackPress', event => {
  console.log(event.timeStamp);
  return false;
});
```

## Input and touch handling

### Android hardware play/pause events

Source batch: `0.86.0`.

Android now forwards hardware play/pause events to React Native. [Event change](https://github.com/facebook/react-native/commit/5087aa0dba4e06986b98007bc33ee16af11f9358)

### Android autofill hints

Source batch: `0.86.0`.

Android `TextInput` supports additional `autoComplete` hints and now uses `androidx.autofill` 1.3.0. [Autofill change](https://github.com/facebook/react-native/commit/ac598aff2b388d4fac9f42a2e2cef73542d2531d)

### Touches on zero-scale views

Source batch: `0.86.0`.

On Android and iOS, views with a non-invertible transform, such as `scaleX: 0` or `scaleY: 0`, are excluded from touch hit-testing.

### Android input accessory deprecation

Source batch: `2026-10-react-react-native-release-notes`.

`InputAccessoryView` is deprecated on Android.

## Status bars and iOS privacy

### Android status bars in modals

Source batch: `0.86.0`.

Android `StatusBar` configuration now applies to `Modal` windows.

### StatusBar with the iOS 27 SDK

Source batch: `2026-10-react-react-native-release-notes`.

In 0.88.1, `StatusBar` controls style and visibility on iOS 27 for apps built with the iOS 27 SDK and `UIViewControllerBasedStatusBarAppearance` set to `YES`. Custom root view controllers must return the `RCTStatusBarAppearance` values.

### iOS timing privacy manifest

Source batch: `0.86.0`.

The `React-timing` module now ships a privacy manifest declaring its use of `mach_absolute_time()`.

## Appearance and accessibility

### Resetting the app color scheme

Source batch: `0.82-0.85`.

In 0.82, the type for `Appearance.setColorScheme()` uses `'unspecified'` as the reset value. Call `Appearance.setColorScheme('unspecified')` to follow the system setting again.

### Accessibility defaults and focus

Source batch: `0.82-0.85`.

In 0.84, `Text` with `onPress` or `onLongPress` defaults to the `link` accessibility role. In 0.85, migrate from `AccessibilityInfo.setAccessibilityFocus` to `AccessibilityInfo.sendAccessibilityEvent`.
