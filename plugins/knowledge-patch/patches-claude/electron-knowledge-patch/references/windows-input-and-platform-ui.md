# Windows, Input, and Platform UI

## Clipboard migration

### Renderer clipboard access

*Electron 40.0.0.*

Direct use of Electron's `clipboard` API from renderer code is deprecated. Move the clipboard calls into a preload script and expose the operations the renderer needs through `contextBridge`.

*Attribution: `breaking-changes`.*

Electron 44 removes direct access to the `clipboard` module in renderers, including unsandboxed ones. Use `navigator.clipboard` for standard clipboard operations in renderer code.

### Asynchronous clipboard items

*Attribution: `breaking-changes-part-001`.*

In Electron 44, await `clipboard.readText()`, `clipboard.writeText()`, and `clipboard.has(mimeType)`, and write related formats atomically in one `clipboard.write()` call. Replace `availableFormats()` by calling `clipboard.read()` and inspecting each item's `types`, then call `getType(mimeType)` to read a format, usually as a `Blob`.

```js
const { app, clipboard, ClipboardItem } = require('electron')

app.whenReady().then(async () => {
  await clipboard.write([new ClipboardItem({
    'text/plain': 'Hello',
    'text/html': '<strong>Hello</strong>',
  })])
  const items = await clipboard.read()
  const item = items.find(({ types }) => types.includes('text/html'))
  if (item) {
    const html = await item.getType('text/html')
    console.log(await html.text())
  }
})
```

### Clipboard format migration

*Attribution: `breaking-changes-part-001`.*

Replace Electron 44's removed format-specific helpers with `read()` and `write()` using `text/html`, `text/rtf`, `image/png` or `image/jpeg`, and `electron application/findtext` for macOS Find text. For raw system formats, pass a MIME string such as `electron application/osclipboard;format="public/utf8-plain-text"` to `has()`, `getType()`, or the `ClipboardItem` constructor, wrapping bytes in a `Blob` on write.

### Clipboard bookmarks

*Attribution: `breaking-changes-part-001`.*

The Electron 44 format `electron application/bookmark` takes a `{ title, url }` object in `new ClipboardItem({ 'electron application/bookmark': { title, url } })`. Reading that format with `getType('electron application/bookmark')` resolves to the same object shape.

### Native file references on the clipboard

*Attribution: `breaking-changes-part-001`.*

In Electron 44, `text/uri-list` maps to the native file clipboard format so file references can be copied between Electron and other apps. Write a CRLF-separated list of `file://` URIs, for example `new ClipboardItem({ 'text/uri-list': paths.map(path => pathToFileURL(path).href).join('\r\n') })` with `pathToFileURL` from `node:url`.

### Linux selection clipboard

*Attribution: `breaking-changes-part-001`.*

Electron 44 removes the clipboard type argument. On Linux, replace `clipboard.readText('selection')` with `await clipboard.selection.readText()` and use the same `clipboard.selection` namespace for `read()`, `write()`, `writeText()`, `has()`, and `clear()`.

## Window creation, popups, and navigation

### Popup dimensions

*Electron 37.0.0.*

Use `innerWidth` and `innerHeight` in the `window.open()` feature string to size a popup.

```js
window.open('about:blank', '_blank', 'innerWidth=640,innerHeight=480');
```

### Resizable window.open popups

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

### Fractional popup opacity

*Attribution: `2026-10-electron-release-notes-2`.*

In Electron 45.2.0, `window.open()` preserves fractional opacity values in its feature string, such as `'opacity=0.5'`.

### Sandbox inheritance for opened windows

*Attribution: `41.10.5-43.4.1`.*

In Electron 41.10.6, 42.9.2, and 43.4.1, a window opened by a sandboxed top-level frame inherits the opener's sandbox restrictions.

### Popup sandbox boundaries

*Attribution: `2026-10-electron-release-notes-1`.*

In Electron 45, a `window.open()` child with a different sandbox setting runs in its own renderer process and loses its opener relationship. To preserve that relationship when the opener is deliberately unsandboxed, set `overrideBrowserWindowOptions.webPreferences.sandbox: false` in its `setWindowOpenHandler()` result.

### Session inheritance for link-opened windows

*Attribution: `2026-10-electron-release-notes-1`.*

In Electron 42.11.16, 43.8.1, 44.9.0, and 45.0.0, windows opened by links use their opener's session and `webPreferences`.

### Webview popup policy for modifier-clicks

*Attribution: `2026-09-electron-release-notes`.*

In Electron 42.11.3, 43.7.0, and 44.3.0, modifier-clicks that open a new window require `allowpopups` on the `<webview>`. Allowed popup navigations use the clicking document as the initiator.

### Navigation history restoration

*Electron 35.0.0.*

Use `webContents.navigationHistory.restore` to restore saved navigation entries and select their active index, preserving the window's back and forward history.

### Focus on navigation

*Electron 41.0.0.*

Set `webPreferences: { focusOnNavigation: false }` in the window options to keep navigation from automatically focusing its `WebContents`. This is also available in Electron 40 updates.

### Saving and restoring window state

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 45 adds a cross-platform API to save and restore window state. [Window state API change](https://github.com/electron/electron/pull/51510)

### View bounds animation

*Electron 42.0.0.*

`View.setBounds()` now supports animated bounds changes.

### BrowserView autoresizing

*Attribution: `breaking-changes-part-001`.*

Electron 30 standardizes `BrowserView.setAutoResize()` across platforms. Recheck complex macOS layouts that compensated for the previous platform-specific sizing.

### Parented message dialogs

*Electron 38.0.0.*

When a parent window is supplied, the message dialog now centers on that window.

### Aborted message box results

*Attribution: `2026-11-electron-release-notes`.*

In Electron 44.11.6 and 45.5.0, the result of `dialog.showMessageBox()` includes `response` when its `signal` is aborted.

## Window decoration and desktop integration

### Native Wayland default

*Electron 38.0.0.*

On Linux, Electron defaults to `--ozone-platform=auto`, which selects native Wayland in a Wayland session. Replace the removed `ELECTRON_OZONE_PLATFORM_HINT` environment variable with an explicit `--ozone-platform=x11` launch flag if the app needs X11 compatibility through Xwayland.

### GTK 4 default on GNOME

*Electron 36.0.0.*

Electron now defaults to GTK 4 on GNOME. If a dependency loads GTK 3 or GTK 2 into the same process, select the matching GTK version with `--gtk-version=3` or `--gtk-version=2`. An app can set the switch at startup with `app.commandLine.appendSwitch('gtk-version', '3')`.

### Linux desktop environment variable

*Attribution: `breaking-changes`.*

Electron 38 removes `ORIGINAL_XDG_CURRENT_DESKTOP`. Read `process.env.XDG_CURRENT_DESKTOP` for the actual desktop environment, which Electron now preserves.

### KDE Plasma 6 trash backend

*Attribution: `2026-09-electron-release-notes`.*

Electron 44.5.0 defaults to `kioclient` for trash operations on KDE Plasma 6.

### Frameless Wayland windows

*Electron 41.0.0.*

On Wayland, frameless windows now have drop shadows and extended resize boundaries. Set `hasShadow: false` to remove those decorations.

```js
const win = new BrowserWindow({ frame: false, hasShadow: false });
```

### Linux frameless window corners

*Electron 43.0.0.*

Frameless windows now have rounded corners by default on Linux. Set `roundedCorners: false` to use square corners on any platform.

```js
const win = new BrowserWindow({ frame: false, roundedCorners: false });
```

### Windows window corners

*Electron 35.0.0.*

The `BrowserWindow` constructor's `roundedCorners` option now applies on Windows. Windows support is also available in 34.3.0.

### macOS inset title bar

*Attribution: `breaking-changes-part-002`.*

Electron 2.0 deprecates the hyphenated `hidden-inset` value. Use `new BrowserWindow({ titleBarStyle: 'hiddenInset' })`.

### macOS window button position

*Attribution: `breaking-changes-part-001`.*

In Electron 28, replace the traffic-light positioning methods with `win.setWindowButtonPosition(position)` and `win.getWindowButtonPosition()`. Pass `null` to reset the position and check for a `null` return value when there is no custom position.

### macOS camera housing compatibility

*Electron 35.0.0.*

Set `NSPrefersDisplaySafeAreaCompatibilityMode` to false in the application's top-level `Info.plist` dictionary to remove “Scale to fit below built-in camera” from its app options. This is also available in 34.1.0.

```xml
<key>NSPrefersDisplaySafeAreaCompatibilityMode</key>
<false/>
```

### macOS vibrancy

*Electron 35.0.0.*

`BrowserWindow.setVibrancy` accepts an optional argument to animate a change in vibrancy.

*Attribution: `breaking-changes-part-001`.*

Electron 27 removes the `setVibrancy()` values `light`, `medium-light`, `dark`, `ultra-dark`, and `appearance-based`.

### Resetting a window accent color

*Electron 40.0.0.*

After setting an accent color for a window, call `window.setAccentColor(null)` to make it follow the system accent color again. This reset is also available in Electron 38 and 39 updates.

### Linux system accent color

*Electron 39.0.0.*

`systemPreferences.getAccentColor()` now reads the system accent color on Linux.

### Aero Glass check

*Electron 35.0.0.*

`systemPreferences.isAeroGlassEnabled()` is deprecated and can be dropped. It has returned `true` since Electron 23.

### Windows fullscreen menus

*Electron 34.0.0.*

Electron 34 hides the menu bar while a window is in fullscreen on Windows.

### Windows session ending

*Electron 35.0.0.*

Listen for `query-session-end` to observe a pending Windows session end, and `session-end` to observe the session ending.

### Persistent macOS tray position

*Electron 38.0.0.*

Supply the same `guid` to the `Tray` constructor on each launch so macOS can restore the icon's position. This is also available in Electron 37.

### macOS login item attributes

*Attribution: `breaking-changes-part-001`.*

Electron 44 removes the `openAsHidden` option from `app.setLoginItemSettings()` and drops `openAsHidden`, `wasOpenedAsHidden`, and `restoreState` from the result of `app.getLoginItemSettings()`.

### macOS Dock attention

*Attribution: `breaking-changes-part-001`.*

Starting in Electron 31, `win.flashFrame(true)` bounces the Dock icon continuously until `win.flashFrame(false)`. Use `app.dock.bounce('informational')` for a single bounce.

### Linux dock badges and progress

*Attribution: `breaking-changes-part-001`.*

Electron 44 removes `app.isUnityRunning()`. Badge counts via `app.setBadgeCount()` or `app.badgeCount` now work only on macOS, and `BaseWindow.setProgressBar()` and `BrowserWindow.setProgressBar()` now work only on Windows and macOS.

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 45 restores `app.setBadgeCount()` and `win.setProgressBar()` on Linux docks and taskbars that implement the LauncherEntry D-Bus API. These integrations work without `libunity`.

### Linux workspace visibility

*Electron 37.0.0.*

On Linux, `win.isVisibleOnAllWorkspaces()` returns `false` while the window is hidden.

### Linux taskbar visibility

*Attribution: `breaking-changes-part-001`.*

Electron 20 removes Linux support for `skipTaskbar`. The former X11 window-manager hint has no direct Wayland equivalent.

### macOS app shims

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 44.9.0 and 45.0.0 support macOS app shims that show windows under another application's Dock icon. [App shim change](https://github.com/electron/electron/pull/55072)

*Attribution: `2026-11-electron-release-notes`.*

Electron 45.3.0 honors the `hasShadow: false` and `focusable` window options in macOS app shims. Use `win.setHasShadow()` to change the shadow after window creation.

## Menus and system context menus

### Menu popup positioning

*Attribution: `breaking-changes-part-002`.*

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

*Attribution: `breaking-changes-part-001`.*

In Electron 30, use `params.formControlType` in the `WebContents` event `context-menu`. The old `params.inputFormType` field was removed.

### macOS menu sublabels

*Electron 37.0.0.*

`MenuItem.sublabel` is displayed on macOS 14.4 and later.

### macOS menu roles

*Electron 37.0.0.*

On macOS, menu items can use `role: 'palette'` and `role: 'header'`.

### macOS menu item badges

*Attribution: `2026-09-electron-release-notes`.*

Electron 43.6.0 adds `MenuItem.badge` on macOS 14 and later. Use it to display a count or custom text beside the item's label.

### Accessible menu labels

*Electron 43.0.0.*

Set `accessibilityLabel` in the `MenuItem` constructor options to give screen readers a label for the item. The label is also exposed as a `MenuItem` property.

### Windows menu highlight colors

*Attribution: `2026-10-electron-release-notes-2`.*

Electron 45.2.0 adds `Menu.setHighlightColors()` to customize Windows menu highlights. [API change](https://github.com/electron/electron/pull/55493)

## Input, shortcuts, zoom, and selection

### Intercept mouse events

*Electron 37.0.0.*

Listen for `before-mouse-event` on a `WebContents` and call `event.preventDefault()` to suppress the mouse event.

### Scroll gestures

*Attribution: `breaking-changes-part-001`.*

In Electron 23, replace the removed `BrowserWindow` events `scroll-touch-begin`, `scroll-touch-edge`, and `scroll-touch-end` with the `WebContents` event `input-event`. Read the second argument's `type` for `gestureScrollBegin`, `gestureScrollUpdate`, and `gestureScrollEnd`, respectively.

### X11 screen coordinates

*Electron 37.0.0.*

On Linux X11, use `screen.dipToScreenPoint(point)` to convert a device-independent point to physical screen coordinates and `screen.screenToDipPoint(point)` for the reverse.

### Wayland mouse-event passthrough

*Attribution: `2026-09-electron-release-notes`.*

Electron 43.7.6 and 44.5.0 support `win.setIgnoreMouseEvents(true)` on Wayland. On X11, the setting takes effect immediately and survives window resizes.

### Wayland disabled and modal windows

*Attribution: `2026-09-electron-release-notes`.*

In Electron 43.7.6 and 44.5.0, `win.setEnabled(false)` blocks input on Wayland, and a modal child window blocks input to its parent.

### Suspend global shortcuts

*Electron 43.0.0.*

Call `globalShortcut.setSuspended(true)` to pause global shortcut handling and `globalShortcut.setSuspended(false)` to resume it. Read the current state with `globalShortcut.isSuspended()`.

### GNOME Wayland global shortcuts

*Attribution: `2026-10-electron-release-notes-1`.*

Electron 45 enables Chromium's `GlobalShortcutsPortalPreferredTrigger` by default on Linux so `globalShortcut` can register shortcuts on GNOME Wayland.

### Visual zoom limits

*Attribution: `breaking-changes-part-002`.*

Electron 2.0 removes `setZoomLevelLimits()` from `webContents`, `webFrame`, and `<webview>`. Call `setVisualZoomLevelLimits(1, 2)` on the same object to set the visual zoom range.

*Attribution: `2026-09-electron-release-notes`.*

In Electron 43.7.6 and 44.5.0, `setVisualZoomLevelLimits()` persists across navigations and applies to webviews. A minimum below `1` stops shrinking the page when the limit is set.

### Caret browsing per WebContents

*Attribution: `2026-09-electron-release-notes`.*

Electron 43.6.0 lets an app enable keyboard navigation and selection within page text by setting `win.webContents.caretBrowsingEnabled = true`.

### Selection end adjustment

*Attribution: `2026-10-electron-release-notes-2`.*

In Electron 44.10.1 and 45.2.0, `webContents.adjustSelection()` honors `end` when moving the end of the current selection.

### Centering selections on Windows and Linux

*Attribution: `2026-11-electron-release-notes`.*

Electron 44.11.6 supports calling `webContents.centerSelection()` to scroll the current selection into view on Windows and Linux. [Electron 45 change](https://github.com/electron/electron/pull/55915)

## Custom title bars and child views

### Linux Window Controls Overlay layout

*Electron 43.0.0.*

Frameless windows with Window Controls Overlay now follow the Linux desktop's native title-bar layout. Controls can appear on either side or both, and GNOME shows only the close button by default. Use the title-bar area variables to keep custom content clear of the buttons.

```css
.titlebar {
  position: fixed;
  left: env(titlebar-area-x, 0px);
  width: env(titlebar-area-width, 100%);
}
```

### Window Controls Overlay in BaseWindow views

*Attribution: `2026-09-electron-release-notes`.*

Electron 44.4.0 exposes `navigator.windowControlsOverlay` and the overlay's CSS environment variables to `WebContentsView` content hosted in a `BaseWindow`.

### macOS draggable region stacking

*Attribution: `breaking-changes-part-001`.*

In Electron 23, a draggable region stacked above a `no-drag` region takes precedence on macOS. Windows using `customButtonsOnHover` now also respect `-webkit-app-region` styling.

### Draggable region diagnostics

*Attribution: `2026-09-electron-release-notes`.*

Launch an unpackaged app in Electron 43.7.0 or 44.3.0 with `ELECTRON_DEBUG_DRAGGABLE_REGIONS=1` to visualize and log draggable regions while debugging a custom title bar.

### Draggable regions beneath child views

*Attribution: `2026-11-electron-release-notes`.*

Electron 44.11.5 clips a window's draggable regions where child `WebContentsView` instances cover them. [Electron 45 backport](https://github.com/electron/electron/pull/55822)

## File dialogs

### Remembering the last directory in file dialogs

*Attribution: `breaking-changes`.*

In Electron 43, `dialog.showOpenDialog()`, `dialog.showSaveDialog()`, and their synchronous variants stop restoring the last-used directory when `defaultPath` is omitted. To remember it, save the directory after a successful file selection and pass it as `defaultPath` on the next call.

### Linux file chooser portal version

*Attribution: `breaking-changes`.*

Electron 35 accepts version 3 of the XDG file chooser portal, but portal dialogs honor `defaultPath` only with version 4 or later. Launch with `--xdg-portal-required-version=4` if your app depends on that option.

### Linux hidden-file dialog option

*Electron 41.0.0.*

The `showHiddenFiles` dialog property is deprecated on Linux and scheduled for removal there.

*Electron 43.0.0.*

The `dialog` API no longer supports `showHiddenFiles` on Linux.

## Theme, accessibility, and styles

### Dark mode for system-integrated UI

*Electron 36.0.0.*

Read `nativeTheme.shouldUseDarkColorsForSystemIntegratedUI` for the dark-mode preference of system-integrated UI. This value is independent of the app's theme selection.

### macOS accessibility color preference

*Electron 42.0.0.*

Read `nativeTheme.shouldDifferentiateWithoutColor` to determine whether macOS requests cues in addition to color. This is also available in Electron 41 updates.

### Reduced transparency

*Attribution: `breaking-changes-part-001`.*

In Electron 33, replace `systemPreferences.accessibilityDisplayShouldReduceTransparency` with the cross-platform `nativeTheme.prefersReducedTransparency`.

### macOS selection color identifier

*Attribution: `breaking-changes-part-001`.*

In Electron 27, replace `systemPreferences.getColor('alternate-selected-control-text')` with `systemPreferences.getColor('selected-content-background')`.

### macOS animated-image autoplay preference

*Attribution: `2026-11-electron-release-notes`.*

In Electron 45.5.0, read `systemPreferences.getAnimationSettings().prefersAnimatedImagesStartPaused` to decide whether to start animated images paused. The flag reflects the macOS **Auto-play animated images** setting.

### System contrast preference in CSS

*Attribution: `2026-11-electron-release-notes`.*

The `prefers-contrast` media query reflects the system's contrast setting in Electron 44.11.6 and 45.5.0.

### CSS corner smoothing

*Electron 37.0.0.*

Electron supports `-electron-corner-smoothing` alongside `border-radius`, starting in version 36. Use a percentage from `0%` to `100%` or `system-ui` for `60%` on macOS and `0%` elsewhere.

```css
.card {
  border-radius: 24px;
  -electron-corner-smoothing: system-ui;
}
```

### Removing user-origin stylesheets

*Attribution: `2026-11-electron-release-notes`.*

Electron 44.11.5 and 45.2.2 let `webContents.removeInsertedCSS()` remove a stylesheet inserted with `cssOrigin: 'user'`. Pass the key returned by `insertCSS()`.
