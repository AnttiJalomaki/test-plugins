# UI components and styling

## Style migrations and compositing

### Absolute fill styles

*Source batch: `0.82-0.85`.*

0.85 removes `StyleSheet.absoluteFillObject`. Use `StyleSheet.absoluteFill` for the standard fill style, or define absolute positioning offsets directly for custom layouts.

### Background styling

*Source batch: `2026-10-react-react-native-release-notes`.*

Migrate `experimental_backgroundSize`, `experimental_backgroundPosition` and `experimental_backgroundRepeat` to `backgroundSize`, `backgroundPosition` and `backgroundRepeat`.

### CSS string validation

*Source batch: `0.77-0.81`.*

In 0.79, use units for nonzero lengths in shadow and filter strings, such as `1px 1px black` or `blur(2px)`. Write `hwb(0 0% 100%)` with spaces between its arguments.

### New Architecture view styles

*Source batch: `0.77-0.81`.*

In 0.77, `display: 'contents'` lets a wrapper receive bubbled pointer events while its children lay out as if they were direct children of the wrapper's parent. Set `boxSizing: 'content-box'` to exclude padding and borders from declared dimensions, or set `isolation: 'isolate'` on an ancestor to confine descendant `mixBlendMode` effects to its stacking context.

### Additive blending

*Source batch: `0.86.0`.*

Set `style={{mixBlendMode: 'plus-lighter'}}` on a `View` to use additive compositing.

## Images and source dimensions

### Android XML drawables in Image

*Source batch: `0.77-0.81`.*

In 0.78, `Image` can load build-time Android vector or shape drawables with `<Image source={require('./icon.xml')} style={{width: 24, height: 24}} />`. Set both dimensions explicitly, and rebuild the Android app when adding or moving a drawable because Metro cannot serve the XML over the network.

### Legacy iOS Image load dimensions

*Source batch: `0.77-0.81`.*

On the iOS Legacy Architecture, 0.78 switches `Image` load-event width and height from logical units to source pixels.

### Android image source dimensions

*Source batch: `0.86.0`.*

On Android, `Image.getSize` and `Image.getSizeWithHeaders` now return the original source image dimensions.

## Text, input, and native colors

### Variable font axes

*Source batch: `2026-10-react-react-native-release-notes`.*

For a variable font, set axes by tag on `Text` on Android and iOS, for example `<Text style={{fontVariationSettings: {wght: 650}}}>Title</Text>`. Android supports `fontVariationSettings` on `TextInput` too.

### Android autofill hints

*Source batch: `0.86.0`.*

Android `TextInput` supports additional `autoComplete` hints and now uses `androidx.autofill` 1.3.0. [Autofill change](https://github.com/facebook/react-native/commit/ac598aff2b388d4fac9f42a2e2cef73542d2531d)

### Android input accessory deprecation

*Source batch: `2026-10-react-react-native-release-notes`.*

`InputAccessoryView` is deprecated on Android.

### Platform color fallback

*Source batch: `2026-10-react-react-native-release-notes`.*

`PlatformColor` supports a lazy raw color fallback when none of the native color tokens resolve. [Fallback API](https://github.com/react/react-native/commit/65008fcdd000d9f55229798526de15cdc2749523)

### Platform API coverage in 0.84

*Source batch: `0.82-0.85`.*

0.84 adds HEIC and HEIF image support and supports `PlatformColor` in animated output ranges. On Android, `onKeyDown` and `onKeyUp` support hardware keyboards and TV remotes.

## Pressable and Modal

### Pressable listeners in hidden Activity trees

*Source batch: `0.82-0.85`.*

0.83 brings React 19.2's `<Activity>` to React Native. In 0.85, `Pressable` keeps its event listeners mounted inside an `Activity` in `hidden` mode.

### Android ripple theme colors

*Source batch: `0.86.0`.*

On `Pressable`, set `android_ripple={{color: PlatformColor('?attr/colorControlHighlight')}}` to use a native theme color for the ripple.

### Modal container styling

*Source batch: `0.86.0`.*

`Modal` forwards `style` to its inner container `View`. The `transparent` and `backdropColor` props still control the backdrop.

## Experimental layout animation

### Native-driver layout animations

*Source batch: `0.82-0.85`.*

Starting with 0.85.1 on the experimental release level, the Shared Animation Backend lets `Animated` drive layout properties such as `width`, Flexbox and position with `useNativeDriver: true`. [Experimental release level setup](https://reactnative.dev/docs/releases/release-levels)

```jsx
const width = useAnimatedValue(100)
// Render <Animated.View style={{width, height: 100}} />.
Animated.timing(width, {toValue: 200, duration: 250, useNativeDriver: true}).start()
```
