# Runtime, UI, and Scheduling

## Job quotas, periodic work, and alarms

### Job execution quotas and diagnostics (Android 16; api-36)

On Android 16, both regular and expedited jobs consume runtime quota in the active standby bucket, while a foreground service is running, and after the app leaves the top state if the job started there. Check `JobScheduler.getPendingJobReasonsHistory` for jobs that have yet to run and `JobParameters.getStopReason()` or `WorkInfo.getStopReason()` for jobs that stopped.

Use these compatibility overrides to test with the corresponding new quota rules disabled.

```sh
adb shell am compat enable OVERRIDE_QUOTA_ENFORCEMENT_TO_TOP_STARTED_JOBS com.example.app
adb shell am compat enable OVERRIDE_QUOTA_ENFORCEMENT_TO_FGS_JOBS com.example.app
```

### Abandoned jobs get a distinct stop reason (Android 16; api-36)

Android 16 reports `STOP_REASON_TIMEOUT_ABANDONED` when a job times out after its `JobParameters` were collected before completion was signaled, and repeated abandonment can reduce how often jobs run. Keep a strong reference to the parameters for the lifetime of asynchronous work and pass them to `jobFinished` on completion.

### Foreground job importance hint has no effect (Android 16; api-36)

On Android 16, the scheduler ignores `JobInfo.Builder.setImportantWhileForeground` and `JobInfo.isImportantWhileForeground()` always returns `false`.

### Missed fixed-rate executions are coalesced (Android 16; api-36)

For apps targeting API 36 or higher, `scheduleAtFixedRate` executes at most one missed invocation immediately when the app returns to a valid process lifecycle. Test this behavior with `STPE_SKIP_MULTIPLE_MISSED_PERIODIC_TASKS`.

### Exact idle alarms can use a listener (Android 17; api-37)

`AlarmManager.setExactAndAllowWhileIdle` has an overload that accepts an `OnAlarmListener` for direct callbacks during Doze or Battery Saver.

### UTC-offset change broadcast (Android 17; api-37)

Listen for `ACTION_TIMEZONE_OFFSET_CHANGED` when an app needs to respond to UTC-offset changes such as daylight saving transitions.

## Memory, profiling, and runtime compatibility

### App memory limits and diagnostics (Android 17; api-37)

Android 17 can enforce RAM-dependent app limits on supported devices. An affected process exit reports `ApplicationExitInfo.REASON_OTHER` with `MemoryLimiter:AnonSwap` in `getDescription()`, and profiling with `TRIGGER_TYPE_ANOMALY` can collect a heap dump when the limit is hit.

```sh
adb shell am memory-limiter status
adb shell am memory-limiter manual <pid> 30
adb shell am memory-limiter manual <pid> none
```

The manual limit is in MB. On supported devices, `adb shell am memory-limiter ignore <uid>` excludes the UID from automatic enforcement and `ignore none` clears the exclusions.

### New profiling triggers (Android 17; api-37)

`ProfilingManager` adds triggers for cold starts (`COLD_START`), out-of-memory events (`OOM`), and kills for excessive CPU use (`KILL_EXCESSIVE_CPU_USAGE`).

### MessageQueue reflection compatibility (Android 17; api-37)

At target API 37 or higher, Android 17 switches `android.os.MessageQueue` implementations. Audit libraries and tools that reflect on its private fields or methods, which may break with this change.

### Static final fields cannot be mutated (Android 17; api-37)

When targeting API 37 or higher on Android 17, writes to `static final` fields throw `IllegalAccessException` via reflection and crash the app via JNI setters such as `SetStaticLongField()`.

### 4 KB app compatibility on 16 KB devices (Android 16; api-36)

Android 16 can automatically run eligible 4 KB-aligned apps in compatibility mode on 16 KB devices and displays a launch dialog. Compile with SDK 36 and enable `android:pageSizeCompat` in the manifest to suppress the dialog when using this mode.

## Layout, windows, and predictive back

### Large-screen sizing exceptions and opt-out (Android 16; api-36)

At target API 36, Android 16 ignores fixed portrait or landscape settings, resizability, and aspect ratio limits in full-screen and multi-window on displays at least `sw600dp`, with exceptions for games declared via `android:appCategory` and users who choose the app’s default aspect ratio behavior. Apply this property inside an `<activity>` or `<application>` to retain compatibility mode through target API 36.

```xml
<property android:name="android.window.PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY"
          android:value="true" />
```

### Large-screen sizing opt-out expires at target API 37 (Android 17; api-37)

`android.window.PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY` loses its effect at target API 37, so it can no longer preserve orientation, resizability, or aspect-ratio restrictions on displays at least `sw600dp`.

### Sizing overrides on virtual displays (Android 16; api-36)

On Android 16, a virtual device owner can override an app’s orientation, resizability, and aspect ratio restrictions on select virtual devices it manages, regardless of the app’s target SDK. Test projected layouts at the orientations and window sizes of the destination display.

### Predictive back in three-button navigation (Android 16; api-36)

On Android 16, test system predictive back animations in a migrated app with three-button navigation by long-pressing the Back button.

### Interactive pinned windows in desktop mode (Android 17; api-37)

Desktop apps can request an interactive, always-on-top pinned window through interactive picture-in-picture. This requires `USE_PINNED_WINDOWING_LAYER` and PiP permissions.

### Interactive chooser resting bounds (Android 17; api-37)

Call `ChooserSession.getInitialRestingBounds()` to obtain the interactive chooser's resting position when laying out the app around it.

## Configuration changes, input, and accessibility

### Fewer configuration changes recreate activities (Android 17; api-37)

Android 17 stops recreating activities by default for changes to keyboard, keyboard visibility, navigation, touchscreen, or color mode, and for `uiMode` transitions into or out of desk mode. If an activity relies on recreation to reload resources for these events, opt in with `android:recreateOnConfigChanges`.

### Restore keyboard visibility explicitly after recreation (Android 17; api-37)

Android 17 uses default IME visibility after an unhandled configuration change instead of carrying forward the previous visibility. To show the keyboard after recreation, set `android:windowSoftInputMode="stateAlwaysVisible"` or request it in `onCreate()`.

### Captured touchpads default to relative events (Android 17; api-37)

On Android 17, `View.requestPointerCapture()` reports touchpad movement and scrolling like a captured mouse. Use `view.requestPointerCapture(View.POINTER_CAPTURE_MODE_ABSOLUTE)` if you need raw finger positions.

### Accessibility metadata for IME composition (Android 17; api-37)

IMEs can set candidate selection on composing text using `TextAttribute.Builder.setTextSuggestionSelected()`. Custom editors can read `TextAttribute.isTextSuggestionSelected()` and use `AccessibilityEvent.setTextChangeTypes()` for `TYPE_VIEW_TEXT_CHANGED`, which standard API 37-targeted `TextView` handles automatically and accessibility services can read with `getTextChangeTypes()`.

## Notifications and widgets

### Custom notification view size limits (Android 17; api-37)

Android 17 enforces size limits on custom notification views.

### Widgets can use external display metrics (Android 17; api-37)

Use `OPTION_APPWIDGET_DISPLAY_ID` to obtain display-specific metrics for a widget. `RemoteViews.setViewPadding` now accepts dimensions in units such as dp or sp.
