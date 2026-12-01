# Windows, menus, and platform integration

## Window creation, state, and navigation

### Window corners

*Electron 35.0.0.*

The `BrowserWindow` constructor's `roundedCorners` option now applies on Windows. Windows support is also available in 34.3.0.

*Electron 43.0.0.*

Frameless windows now have rounded corners by default on Linux. Set `roundedCorners: false` to use square corners on any platform.

```js
const win = new BrowserWindow({ frame: false, roundedCorners: false });
```

### Frameless Wayland windows

*Electron 41.0.0.*

On Wayland, frameless windows now have drop shadows and extended resize boundaries. Set `hasShadow: false` to remove those decorations.

```js
const win = new BrowserWindow({ frame: false, hasShadow: false });
```

### Saving and restoring window state

*2026-10-electron-release-notes-1.*

Electron 45 adds a cross-platform API to save and restore window state. [Window state API change](https://github.com/electron/electron/pull/51510)

### BrowserView autoresizing

*breaking-changes-part-001.*

Electron 30 standardizes `BrowserView.setAutoResize()` across platforms. Recheck complex macOS layouts that compensated for the previous platform-specific sizing.

### View bounds animation

*Electron 42.0.0.*

`View.setBounds()` now supports animated bounds changes.

### Focus on navigation

*Electron 41.0.0.*

Set `webPreferences: { focusOnNavigation: false }` in the window options to keep navigation from automatically focusing its `WebContents`. This is also available in Electron 40 updates.

### Navigation history restoration

*Electron 35.0.0.*

Use `webContents.navigationHistory.restore` to restore saved navigation entries and select their active index, preserving the window's back and forward history.

### Popup size, resizing, and opacity

*Electron 37.0.0.*

Use `innerWidth` and `innerHeight` in the `window.open()` feature string to size a popup.

```js
window.open('about:blank', '_blank', 'innerWidth=640,innerHeight=480');
```

*Electron 39.0.0.*

Popups opened with `window.open()` are now resizable regardless of the renderer's `resizable` feature. Set `overrideBrowserWindowOptions.resizable` in the main process to keep resizing opt-in.

```js
webContents.setWindowOpenHandler(({ features }) => ({
  action: 'allow',
  overrideBrowserWindowOptions: {
    resizable: features.split(',').some((feature) => feature.trim() === 'resizable=yes'),
  },
}));
```

*2026-10-electron-release-notes-2.*

In Electron 45.2.0, `window.open()` preserves fractional opacity values in its feature string, such as `'opacity=0.5'`.

### Session inheritance for link-opened windows

*2026-10-electron-release-notes-1.*

In Electron 42.11.16, 43.8.1, 44.9.0, and 45.0.0, windows opened by links use their opener's session and `webPreferences`.

### Windows session ending

*Electron 35.0.0.*

Listen for `query-session-end` to observe a pending Windows session end, and `session-end` to observe the session ending.

## Title bars, decorations, and embedded views

### macOS camera housing compatibility

*Electron 35.0.0.*

Set `NSPrefersDisplaySafeAreaCompatibilityMode` to false in the application's top-level `Info.plist` dictionary to remove “Scale to fit below built-in camera” from its app options. This is also available in 34.1.0.

```xml
<key>NSPrefersDisplaySafeAreaCompatibilityMode</key>
<false/>
```

### macOS inset title bar

*breaking-changes-part-002.*

Electron 2.0 deprecates the hyphenated `hidden-inset` value. Use `new BrowserWindow({ titleBarStyle: 'hiddenInset' })`.

### macOS window button position

*breaking-changes-part-001.*

In Electron 28, replace the traffic-light positioning methods with `win.setWindowButtonPosition(position)` and `win.getWindowButtonPosition()`. Pass `null` to reset the position and check for a `null` return value when there is no custom position.

### Vibrancy values and animation

*breaking-changes-part-001.*

Electron 27 removes the `setVibrancy()` values `light`, `medium-light`, `dark`, `ultra-dark`, and `appearance-based`.

*Electron 35.0.0.*

`BrowserWindow.setVibrancy` accepts an optional argument to animate a change in vibrancy.

### System and window accent colors

*Electron 39.0.0.*

`systemPreferences.getAccentColor()` now reads the system accent color on Linux.

*Electron 40.0.0.*

After setting an accent color for a window, call `window.setAccentColor(null)` to make it follow the system accent color again. This reset is also available in Electron 38 and 39 updates.

### Draggable region stacking and child views

*breaking-changes-part-001.*

In Electron 23, a draggable region stacked above a `no-drag` region takes precedence on macOS. Windows using `customButtonsOnHover` now also respect `-webkit-app-region` styling.

*2026-11-electron-release-notes.*

Electron 44.11.5 clips a window's draggable regions where child `WebContentsView` instances cover them. [Electron 45 backport](https://github.com/electron/electron/pull/55822)

### Draggable region diagnostics

*2026-09-electron-release-notes.*

Launch an unpackaged app in Electron 43.7.0 or 44.3.0 with `ELECTRON_DEBUG_DRAGGABLE_REGIONS=1` to visualize and log draggable regions while debugging a custom title bar.

### Window Controls Overlay layout and views

*Electron 43.0.0.*

Frameless windows with Window Controls Overlay now follow the Linux desktop's native title-bar layout. Controls can appear on either side or both, and GNOME shows only the close button by default. Use the title-bar area variables to keep custom content clear of the buttons.

```css
.titlebar {
  position: fixed;
  left: env(titlebar-area-x, 0px);
  width: env(titlebar-area-width, 100%);
}
```

*2026-09-electron-release-notes.*

Electron 44.4.0 exposes `navigator.windowControlsOverlay` and the overlay's CSS environment variables to `WebContentsView` content hosted in a `BaseWindow`.

### macOS app shims, shadows, and focus

*2026-10-electron-release-notes-1.*

Electron 44.9.0 and 45.0.0 support macOS app shims that show windows under another application's Dock icon. [App shim change](https://github.com/electron/electron/pull/55072)

*2026-11-electron-release-notes.*

Electron 45.3.0 honors the `hasShadow: false` and `focusable` window options in macOS app shims. Use `win.setHasShadow()` to change the shadow after window creation.

## Input, selection, zoom, and content protection

### Intercept mouse events

*Electron 37.0.0.*

Listen for `before-mouse-event` on a `WebContents` and call `event.preventDefault()` to suppress the mouse event.

### Scroll gestures

*breaking-changes-part-001.*

In Electron 23, replace the removed `BrowserWindow` events `scroll-touch-begin`, `scroll-touch-edge`, and `scroll-touch-end` with the `WebContents` event `input-event`. Read the second argument's `type` for `gestureScrollBegin`, `gestureScrollUpdate`, and `gestureScrollEnd`, respectively.

### Caret browsing and selection adjustments

*2026-09-electron-release-notes.*

Electron 43.6.0 lets an app enable keyboard navigation and selection within page text by setting `win.webContents.caretBrowsingEnabled = true`.

*2026-10-electron-release-notes-2.*

In Electron 44.10.1 and 45.2.0, `webContents.adjustSelection()` honors `end` when moving the end of the current selection.

*2026-11-electron-release-notes.*

Electron 44.11.6 supports calling `webContents.centerSelection()` to scroll the current selection into view on Windows and Linux. [Electron 45 change](https://github.com/electron/electron/pull/55915)

### Visual zoom limits and navigation

*breaking-changes-part-002.*

Electron 2.0 removes `setZoomLevelLimits()` from `webContents`, `webFrame`, and `<webview>`. Call `setVisualZoomLevelLimits(1, 2)` on the same object to set the visual zoom range.

*2026-09-electron-release-notes.*

In Electron 43.7.6 and 44.5.0, `setVisualZoomLevelLimits()` persists across navigations and applies to webviews. A minimum below `1` stops shrinking the page when the limit is set.

### Wayland mouse-event passthrough

*2026-09-electron-release-notes.*

Electron 43.7.6 and 44.5.0 support `win.setIgnoreMouseEvents(true)` on Wayland. On X11, the setting takes effect immediately and survives window resizes.

### Wayland disabled and modal windows

*2026-09-electron-release-notes.*

In Electron 43.7.6 and 44.5.0, `win.setEnabled(false)` blocks input on Wayland, and a modal child window blocks input to its parent.

### Content protection in remote sessions and picture-in-picture

*2026-09-electron-release-notes.*

In Electron 44.5.0, `win.setContentProtection(true)` also takes effect in Windows remote sessions.

*2026-11-electron-release-notes.*

In Electron 44.11.5, content protection keeps protected windows out of screen captures during picture-in-picture state changes. [Electron 45 change](https://github.com/electron/electron/pull/54612)

## Menus and context menus

### Windows fullscreen menus

*Electron 34.0.0.*

Electron 34 hides the menu bar while a window is in fullscreen on Windows.

### Aero Glass check

*Electron 35.0.0.*

`systemPreferences.isAeroGlassEnabled()` is deprecated and can be dropped. It has returned `true` since Electron 23.

### Menu popup positioning

*breaking-changes-part-002.*

In Electron 2.0, `menu.popup()` takes an options object after the window in place of the separate `x`, `y`, and `positioningItem` arguments.

```js
menu.popup(browserWindow, { x: 100, y: 200, positioningItem: 2 })
```

### macOS system context-menu items

*Electron 36.0.0.*

Pass a `WebFrameMain` as the `frame` option to `Menu.popup()` to enable Writing Tools, Autofill, and Services in a macOS context menu. Use `webContents.focusedFrame` to get the frame with focus.

```js
const { Menu } = require('electron');

win.webContents.on('context-menu', () => {
  const menu = Menu.buildFromTemplate([{ role: 'copy' }]);
  menu.popup({
    window: win,
    frame: win.webContents.focusedFrame ?? undefined,
  });
});
```

### Linux system context-menu event

*Electron 36.0.0.*

The `BrowserWindow` event `system-context-menu` is now supported on Linux.

### Context-menu form control type

*breaking-changes-part-001.*

In Electron 30, use `params.formControlType` in the `WebContents` event `context-menu`. The old `params.inputFormType` field was removed.

### macOS menu sublabels

*Electron 37.0.0.*

`MenuItem.sublabel` is displayed on macOS 14.4 and later.

### macOS menu roles

*Electron 37.0.0.*

On macOS, menu items can use `role: 'palette'` and `role: 'header'`.

### macOS menu item badges

*2026-09-electron-release-notes.*

Electron 43.6.0 adds `MenuItem.badge` on macOS 14 and later. Use it to display a count or custom text beside the item's label.

### Accessible menu labels

*Electron 43.0.0.*

Set `accessibilityLabel` in the `MenuItem` constructor options to give screen readers a label for the item. The label is also exposed as a `MenuItem` property.

### Windows menu highlight colors

*2026-10-electron-release-notes-2.*

Electron 45.2.0 adds `Menu.setHighlightColors()` to customize Windows menu highlights. [API change](https://github.com/electron/electron/pull/55493)

## Dialogs and file selection

### Message dialog placement and aborted results

*Electron 38.0.0.*

When a parent window is supplied, the message dialog now centers on that window.

*2026-11-electron-release-notes.*

In Electron 44.11.6 and 45.5.0, the result of `dialog.showMessageBox()` includes `response` when its `signal` is aborted.

### Remembering the last directory in file dialogs

*breaking-changes.*

In Electron 43, `dialog.showOpenDialog()`, `dialog.showSaveDialog()`, and their synchronous variants stop restoring the last-used directory when `defaultPath` is omitted. To remember it, save the directory after a successful file selection and pass it as `defaultPath` on the next call.

### Linux hidden-file dialog deprecation and removal

*Electron 41.0.0.*

The `showHiddenFiles` dialog property is deprecated on Linux and scheduled for removal there.

*Electron 43.0.0.*

The `dialog` API no longer supports `showHiddenFiles` on Linux.

### Linux file chooser portal version

*breaking-changes.*

Electron 35 accepts version 3 of the XDG file chooser portal, but portal dialogs honor `defaultPath` only with version 4 or later. Launch with `--xdg-portal-required-version=4` if your app depends on that option.

## Notifications and activation

### macOS notification signing

*Electron 42.0.0.*

The switch to `UNNotification` requires a code-signed app to display notifications on macOS. A notification from an unsigned app emits `failed` on its `Notification` instance.

### macOS notification history, grouping, and removal

*Electron 42.0.0.*

Call `Notification.getHistory()` to retrieve notification history. Pass `id` and `groupId` to the `Notification` constructor to assign a custom identifier and group notifications in Notification Center.

*Electron 43.0.0.*

On macOS, use `Notification.remove()` to remove one delivered notification from Notification Center, `Notification.removeGroup()` to remove a group, or `Notification.removeAll()` to clear the app's delivered notifications.

### Windows notification dismissal reason

*Electron 41.0.0.*

Read the `reason` property on a Windows `Notification` dismissal event to determine why the notification closed. This is also available in Electron 40 updates.

### Windows notification actions, options, and activation

*Electron 41.0.0.*

Windows notifications support buttons, select dropdowns, and replies. These actions are also available in Electron 40 updates.

*Electron 42.0.0.*

Set `id`, `groupId`, and `groupTitle` on Windows notifications to identify and group them. The `urgency` option now also applies on Windows and is available in updates to Electron 41.

*Electron 42.0.0.*

Register `Notification.handleActivation(callback)` to receive notification clicks, replies, and action-button activations on Windows, including when a notification launches the app.

### Linux notification actions

*2026-10-electron-release-notes-1.*

Electron 44.8.0 and 45.0.0 support `Notification` action buttons on Linux. Use the `actions` option and listen for the `action` event.

## Theme and accessibility preferences

### Dark mode for system-integrated UI

*Electron 36.0.0.*

Read `nativeTheme.shouldUseDarkColorsForSystemIntegratedUI` for the dark-mode preference of system-integrated UI. This value is independent of the app's theme selection.

### macOS accessibility color preference

*Electron 42.0.0.*

Read `nativeTheme.shouldDifferentiateWithoutColor` to determine whether macOS requests cues in addition to color. This is also available in Electron 41 updates.

### Reduced transparency

*breaking-changes-part-001.*

In Electron 33, replace `systemPreferences.accessibilityDisplayShouldReduceTransparency` with the cross-platform `nativeTheme.prefersReducedTransparency`.

### macOS selection color identifier

*breaking-changes-part-001.*

In Electron 27, replace `systemPreferences.getColor('alternate-selected-control-text')` with `systemPreferences.getColor('selected-content-background')`.

### macOS animated-image autoplay preference

*2026-11-electron-release-notes.*

In Electron 45.5.0, read `systemPreferences.getAnimationSettings().prefersAnimatedImagesStartPaused` to decide whether to start animated images paused. The flag reflects the macOS **Auto-play animated images** setting.

### System contrast preference in CSS

*2026-11-electron-release-notes.*

The `prefers-contrast` media query reflects the system's contrast setting in Electron 44.11.6 and 45.5.0.

## Desktop integration and platform backends

### Native Wayland default

*Electron 38.0.0.*

On Linux, Electron defaults to `--ozone-platform=auto`, which selects native Wayland in a Wayland session. Replace the removed `ELECTRON_OZONE_PLATFORM_HINT` environment variable with an explicit `--ozone-platform=x11` launch flag if the app needs X11 compatibility through Xwayland.

### GTK 4 default on GNOME

*Electron 36.0.0.*

Electron now defaults to GTK 4 on GNOME. If a dependency loads GTK 3 or GTK 2 into the same process, select the matching GTK version with `--gtk-version=3` or `--gtk-version=2`. An app can set the switch at startup with `app.commandLine.appendSwitch('gtk-version', '3')`.

### Linux desktop environment variable

*breaking-changes.*

Electron 38 removes `ORIGINAL_XDG_CURRENT_DESKTOP`. Read `process.env.XDG_CURRENT_DESKTOP` for the actual desktop environment, which Electron now preserves.

### GTK backend for spawned processes

*2026-09-electron-release-notes.*

On Linux, Electron 43.7.6 and 44.5.0 keep Electron's `GDK_BACKEND` setting out of spawned processes. Pass an explicit value in the child's environment if it needs a specific GTK backend.

### X11 screen coordinates

*Electron 37.0.0.*

On Linux X11, use `screen.dipToScreenPoint(point)` to convert a device-independent point to physical screen coordinates and `screen.screenToDipPoint(point)` for the reverse.

### Linux workspace visibility

*Electron 37.0.0.*

On Linux, `win.isVisibleOnAllWorkspaces()` returns `false` while the window is hidden.

### Linux taskbar visibility

*breaking-changes-part-001.*

Electron 20 removes Linux support for `skipTaskbar`. The former X11 window-manager hint has no direct Wayland equivalent.

### Persistent macOS tray position

*Electron 38.0.0.*

Supply the same `guid` to the `Tray` constructor on each launch so macOS can restore the icon's position. This is also available in Electron 37.

### macOS Dock attention

*breaking-changes-part-001.*

Starting in Electron 31, `win.flashFrame(true)` bounces the Dock icon continuously until `win.flashFrame(false)`. Use `app.dock.bounce('informational')` for a single bounce.

### macOS login item attributes

*breaking-changes-part-001.*

Electron 44 removes the `openAsHidden` option from `app.setLoginItemSettings()` and drops `openAsHidden`, `wasOpenedAsHidden`, and `restoreState` from the result of `app.getLoginItemSettings()`.

### Linux Unity removal and dock integration restoration

*breaking-changes-part-001.*

Electron 44 removes `app.isUnityRunning()`. Badge counts via `app.setBadgeCount()` or `app.badgeCount` now work only on macOS, and `BaseWindow.setProgressBar()` and `BrowserWindow.setProgressBar()` now work only on Windows and macOS.

*2026-10-electron-release-notes-1.*

Electron 45 restores `app.setBadgeCount()` and `win.setProgressBar()` on Linux docks and taskbars that implement the LauncherEntry D-Bus API. These integrations work without `libunity`.

### Global shortcut suspension and GNOME Wayland support

*Electron 43.0.0.*

Call `globalShortcut.setSuspended(true)` to pause global shortcut handling and `globalShortcut.setSuspended(false)` to resume it. Read the current state with `globalShortcut.isSuspended()`.

*2026-10-electron-release-notes-1.*

Electron 45 enables Chromium's `GlobalShortcutsPortalPreferredTrigger` by default on Linux so `globalShortcut` can register shortcuts on GNOME Wayland.

### Linux protocol handler information

*Electron 43.0.0.*

`app.getApplicationInfoForProtocol(url)` now works on Linux to look up information about the default app for a URL's protocol.

### KDE Plasma 6 trash backend

*2026-09-electron-release-notes.*

Electron 44.5.0 defaults to `kioclient` for trash operations on KDE Plasma 6.
