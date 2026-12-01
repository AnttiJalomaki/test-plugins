# Platform, UI, and Runtime Migration

## Large screens and virtual displays

### Large-screen sizing exceptions and opt-out (api-36)

At target API 36, Android 16 ignores fixed portrait or landscape settings, resizability, and aspect ratio limits in full-screen and multi-window on displays at least `sw600dp`, with exceptions for games declared via `android:appCategory` and users who choose the app’s default aspect ratio behavior. Apply this property inside an `<activity>` or `<application>` to retain compatibility mode through target API 36.

```xml
<property android:name="android.window.PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY"
          android:value="true" />
```

### Large-screen sizing opt-out expires at target API 37 (api-37)

`android.window.PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY` loses its effect at target API 37, so it can no longer preserve orientation, resizability, or aspect-ratio restrictions on displays at least `sw600dp`.

### Sizing overrides on virtual displays (api-36)

On Android 16, a virtual device owner can override an app’s orientation, resizability, and aspect ratio restrictions on select virtual devices it manages, regardless of the app’s target SDK. Test projected layouts at the orientations and window sizes of the destination display.

## Activity recreation and keyboard visibility

### Fewer configuration changes recreate activities (api-37)

Android 17 stops recreating activities by default for changes to keyboard, keyboard visibility, navigation, touchscreen, or color mode, and for `uiMode` transitions into or out of desk mode. If an activity relies on recreation to reload resources for these events, opt in with `android:recreateOnConfigChanges`.

### Restore keyboard visibility explicitly after recreation (api-37)

Android 17 uses default IME visibility after an unhandled configuration change instead of carrying forward the previous visibility. To show the keyboard after recreation, set `android:windowSoftInputMode="stateAlwaysVisible"` or request it in `onCreate()`.

## Navigation, pointer capture, and accessibility

### Predictive back in three-button navigation (api-36)

On Android 16, test system predictive back animations in a migrated app with three-button navigation by long-pressing the Back button.

### Captured touchpads default to relative events (api-37)

On Android 17, `View.requestPointerCapture()` reports touchpad movement and scrolling like a captured mouse. Use `view.requestPointerCapture(View.POINTER_CAPTURE_MODE_ABSOLUTE)` if you need raw finger positions.

### Accessibility metadata for IME composition (api-37)

IMEs can set candidate selection on composing text using `TextAttribute.Builder.setTextSuggestionSelected()`. Custom editors can read `TextAttribute.isTextSuggestionSelected()` and use `AccessibilityEvent.setTextChangeTypes()` for `TYPE_VIEW_TEXT_CHANGED`, which standard API 37-targeted `TextView` handles automatically and accessibility services can read with `getTextChangeTypes()`.

## Runtime reflection and field mutation

### MessageQueue reflection compatibility (api-37)

At target API 37 or higher, Android 17 switches `android.os.MessageQueue` implementations. Audit libraries and tools that reflect on its private fields or methods, which may break with this change.

### Static final fields cannot be mutated (api-37)

When targeting API 37 or higher on Android 17, writes to `static final` fields throw `IllegalAccessException` via reflection and crash the app via JNI setters such as `SetStaticLongField()`.

## Notifications, widgets, windows, and chooser layout

### Custom notification view size limits (api-37)

Android 17 enforces size limits on custom notification views.

### Widgets can use external display metrics (api-37)

Use `OPTION_APPWIDGET_DISPLAY_ID` to obtain display-specific metrics for a widget. `RemoteViews.setViewPadding` now accepts dimensions in units such as dp or sp.

### Interactive pinned windows in desktop mode (api-37)

Desktop apps can request an interactive, always-on-top pinned window through interactive picture-in-picture. This requires `USE_PINNED_WINDOWING_LAYER` and PiP permissions.

### Interactive chooser resting bounds (api-37)

Call `ChooserSession.getInitialRestingBounds()` to obtain the interactive chooser's resting position when laying out the app around it.
