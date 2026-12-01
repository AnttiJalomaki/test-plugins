# Graphics, media, and NativeImage

## Clipboard migration and formats

### Renderer clipboard deprecation and removal

*Electron 40.0.0.*

Direct use of Electron's `clipboard` API from renderer code is deprecated. Move the clipboard calls into a preload script and expose the operations the renderer needs through `contextBridge`.

*breaking-changes.*

Electron 44 removes direct access to the `clipboard` module in renderers, including unsandboxed ones. Use `navigator.clipboard` for standard clipboard operations in renderer code.

### Asynchronous clipboard items

*breaking-changes-part-001.*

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

*breaking-changes-part-001.*

Replace Electron 44's removed format-specific helpers with `read()` and `write()` using `text/html`, `text/rtf`, `image/png` or `image/jpeg`, and `electron application/findtext` for macOS Find text. For raw system formats, pass a MIME string such as `electron application/osclipboard;format="public/utf8-plain-text"` to `has()`, `getType()`, or the `ClipboardItem` constructor, wrapping bytes in a `Blob` on write.

### Clipboard bookmarks

*breaking-changes-part-001.*

The Electron 44 format `electron application/bookmark` takes a `{ title, url }` object in `new ClipboardItem({ 'electron application/bookmark': { title, url } })`. Reading that format with `getType('electron application/bookmark')` resolves to the same object shape.

### Native file references on the clipboard

*breaking-changes-part-001.*

In Electron 44, `text/uri-list` maps to the native file clipboard format so file references can be copied between Electron and other apps. Write a CRLF-separated list of `file://` URIs, for example `new ClipboardItem({ 'text/uri-list': paths.map(path => pathToFileURL(path).href).join('\r\n') })` with `pathToFileURL` from `node:url`.

### Linux selection clipboard

*breaking-changes-part-001.*

Electron 44 removes the clipboard type argument. On Linux, replace `clipboard.readText('selection')` with `await clipboard.selection.readText()` and use the same `clipboard.selection` namespace for `read()`, `write()`, `writeText()`, `has()`, and `clear()`.

## NativeImage encoding, bitmap data, and color profiles

### NativeImage bitmap extraction

*Electron 36.0.0.*

Replace deprecated `image.getBitmap()` calls with `image.toBitmap()`. Both methods return a newly allocated copy of the bitmap.

### Color normalization and bitmap output color space

*Electron 43.0.0.*

When a source image has a color profile, `nativeImage` now normalizes its pixel values to sRGB. Code that compares raw pixel values can see changes when loading images with embedded profiles.

*breaking-changes.*

In Electron 43, pass `colorSpace` to `NativeImage.toBitmap()` to choose the output color space. To preserve the previous pixel values, specify the source image's original profile, such as Display P3.

```js
const { nativeImage } = require('electron');
const image = nativeImage.createFromPath('photo.png');
const bitmap = image.toBitmap({
  colorSpace: { primaries: 'p3', transfer: 'srgb', matrix: 'rgb', range: 'full' },
});
```

### PNG data URL color profiles

*breaking-changes-part-001.*

From Electron 31, `NativeImage.toDataURL()` preserves the PNG's color-space data in the encoded output.

### Native image encoding

*breaking-changes-part-002.*

Electron 2.0 removes the `toPng` and `toJpeg` methods on `NativeImage` instances. Use `toPNG` and `toJPEG`.

### Named images and HSL options

*Electron 40.0.0.*

On macOS, `nativeImage.createFromNamedImage('star.fill')` creates an image from an SF Symbol by name. This support is also available in Electron 39 updates.

*Electron 42.0.0.*

Passing a bare HSL array to `nativeImage.createFromNamedImage()` is deprecated. Pass the array under `hslShift` in the options object.

```js
const image = nativeImage.createFromNamedImage(imageName, { hslShift: [0, 1, -1] });
```

### Thumbnail sizing

*breaking-changes-part-001.*

From Electron 24, `nativeImage.createThumbnailFromPath(path, { width, height })` treats the dimensions as the target size on Windows and macOS. A smaller source image can now be upscaled on Windows.

## Offscreen rendering and shared textures

### GPU shared textures and paint payloads

*Electron 34.0.0.*

Offscreen rendering can use GPU-accelerated shared textures for consumers that need the rendered output on the GPU.

*Electron 39.0.0.*

For offscreen rendering with shared textures, read `sharedTextureHandle`, `planes`, and `modifier` from the texture payload's `handle` object in the `paint` event.

### External texture imports and video formats

*Electron 40.0.0.*

Electron can now import an external shared texture as a WebCodecs `VideoFrame`.

*Electron 41.0.0.*

Shared-texture imports accept NV12. This is also available in Electron 40 updates.

*Electron 42.0.0.*

Shared-texture imports now accept `nv16` and the 10-bit YUV format `p010le`.

### HDR and NV12 offscreen output

*Electron 39.0.0.*

Offscreen rendering supports the `RGBAF16` output format with the scRGB HDR color space.

*Electron 43.0.0.*

Offscreen rendering now supports `nv12` as an output pixel format.

### Offscreen rendering and capture scale

*Electron 42.0.0.*

Offscreen rendering now defaults to a device scale factor of `1.0`, independent of the primary display. Set `webPreferences.offscreen.deviceScaleFactor` to control the rendered pixel size.

```js
const win = new BrowserWindow({
  webPreferences: { offscreen: { deviceScaleFactor: 2 } },
});
```

*2026-09-electron-release-notes.*

In Electron 43.7.1 and 44.4.0, `webContents.capturePage()` uses the offscreen window's `webPreferences.offscreen.deviceScaleFactor` for the resulting image, independent of the display scale.

### Select dropdowns in macOS offscreen windows

*2026-11-electron-release-notes.*

Electron 44.11.5 renders HTML `<select>` dropdowns in offscreen windows on macOS. [Electron 45 change](https://github.com/electron/electron/pull/53716)

## Audio, display capture, and video frames

### macOS desktop audio capture

*Electron 39.0.0.*

On macOS 14.2 and later, add `NSAudioCaptureUsageDescription` to your app's `Info.plist` for desktop audio capture through `desktopCapturer`. Electron now uses CoreAudio Tap by default and returns a dead audio stream without an error or warning if the key is missing.

```xml
<key>NSAudioCaptureUsageDescription</key>
<string>Capture system audio during screen sharing.</string>
```

To restore the previous capture path, disable the Chromium feature at startup in the main process.

```js
app.commandLine.appendSwitch(
  'disable-features',
  'MacCatapLoopbackAudioForScreenShare',
);
```

### Exclude local playback from display capture

*41.10.5-43.4.1.*

In Electron 43.4.0, loopback audio granted by `session.setDisplayMediaRequestHandler()` honors the renderer's `restrictOwnAudio` constraint. Set it to exclude the app's own playback from the capture.

```js
const stream = await navigator.mediaDevices.getDisplayMedia({
  video: true,
  audio: { restrictOwnAudio: true },
});
```

### Capturing a WebContents with getUserMedia

*2026-09-electron-release-notes.*

In Electron 42.11.3, 43.7.0, and 44.3.0, WebContents IDs require `chromeMediaSource: 'tab'` in `getUserMedia()` constraints. Pass the ID from the target's `webContents.getMediaSourceId()`, or grant the target through `session.setDisplayMediaRequestHandler()`.

```js
function captureTab(sourceId) {
  return navigator.mediaDevices.getUserMedia({
    video: { mandatory: { chromeMediaSource: 'tab', chromeMediaSourceId: sourceId } },
  });
}
```

### Copy or save a video frame

*Electron 43.0.0.*

Use `webContents.copyVideoFrameAt(x, y)` to copy a video frame at the given coordinates to the clipboard or `webContents.saveVideoFrameAs(x, y)` to save it to a file.

## Printing and PDF viewing

### Printer information fields removed

*breaking-changes.*

Electron 36 removes `isDefault` and `status` from `PrinterInfo`.

### Printer-default page size

*Electron 41.0.0.*

Use `webContents.print({ usePrinterDefaultPageSize: true })` to select the printer's default page size.

### PDF detection through the frame tree

*Electron 41.0.0.*

Inspect the frame tree to detect PDFs. The PDF viewer now renders in an out-of-process iframe within the existing `WebContents`.

### Print an individual frame to PDF

*41.10.5-43.4.1.*

Electron 42.9.0 and 43.4.0 add `printToPDF()` to `WebFrameMain`. Call it on the target frame from the main process to generate a PDF buffer for that frame.

```js
const frame = win.webContents.mainFrame.frames[0];
const pdf = await frame.printToPDF({});
```

### PDF viewing in in-memory sessions

*41.10.5-43.4.1.*

Electron 43.4.1 renders PDFs in the built-in viewer for in-memory sessions, so a window that displays PDFs can use a partition without the `persist:` prefix.

## CSS rendering and inserted styles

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

*2026-11-electron-release-notes.*

Electron 44.11.5 and 45.2.2 let `webContents.removeInsertedCSS()` remove a stylesheet inserted with `cssOrigin: 'user'`. Pass the key returned by `insertCSS()`.
