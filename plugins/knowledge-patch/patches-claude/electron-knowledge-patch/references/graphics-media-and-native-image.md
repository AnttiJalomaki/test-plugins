# Graphics, Media, and NativeImage

## Display and audio capture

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

### Display capture permissions

*Attribution: `2026-10-electron-release-notes-1`.*

In Electron 45, screen, window, and tab capture requests arrive at `session.setPermissionRequestHandler()` as `display-capture`. Update handlers that only allow `media` to handle `display-capture` for permitted screen sharing.

### Exclude local playback from display capture

*Attribution: `41.10.5-43.4.1`.*

In Electron 43.4.0, loopback audio granted by `session.setDisplayMediaRequestHandler()` honors the renderer's `restrictOwnAudio` constraint. Set it to exclude the app's own playback from the capture.

```js
const stream = await navigator.mediaDevices.getDisplayMedia({
  video: true,
  audio: { restrictOwnAudio: true },
});
```

### Capturing a WebContents with getUserMedia

*Attribution: `2026-09-electron-release-notes`.*

In Electron 42.11.3, 43.7.0, and 44.3.0, WebContents IDs require `chromeMediaSource: 'tab'` in `getUserMedia()` constraints. Pass the ID from the target's `webContents.getMediaSourceId()`, or grant the target through `session.setDisplayMediaRequestHandler()`.

```js
function captureTab(sourceId) {
  return navigator.mediaDevices.getUserMedia({
    video: { mandatory: { chromeMediaSource: 'tab', chromeMediaSourceId: sourceId } },
  });
}
```

## Offscreen rendering and shared textures

### GPU shared textures for offscreen rendering

*Electron 34.0.0.*

Offscreen rendering can use GPU-accelerated shared textures for consumers that need the rendered output on the GPU.

### Shared-texture paint payload

*Electron 39.0.0.*

For offscreen rendering with shared textures, read `sharedTextureHandle`, `planes`, and `modifier` from the texture payload's `handle` object in the `paint` event.

### HDR offscreen rendering

*Electron 39.0.0.*

Offscreen rendering supports the `RGBAF16` output format with the scRGB HDR color space.

### NV12 offscreen output

*Electron 43.0.0.*

Offscreen rendering now supports `nv12` as an output pixel format.

### External shared textures as video frames

*Electron 40.0.0.*

Electron can now import an external shared texture as a WebCodecs `VideoFrame`.

### NV12 shared-texture imports

*Electron 41.0.0.*

Shared-texture imports accept NV12. This is also available in Electron 40 updates.

### Additional shared-texture import formats

*Electron 42.0.0.*

Shared-texture imports now accept `nv16` and the 10-bit YUV format `p010le`.

### Offscreen rendering scale factor

*Electron 42.0.0.*

Offscreen rendering now defaults to a device scale factor of `1.0`, independent of the primary display. Set `webPreferences.offscreen.deviceScaleFactor` to control the rendered pixel size.

```js
const win = new BrowserWindow({
  webPreferences: { offscreen: { deviceScaleFactor: 2 } },
});
```

### Offscreen capture scale

*Attribution: `2026-09-electron-release-notes`.*

In Electron 43.7.1 and 44.4.0, `webContents.capturePage()` uses the offscreen window's `webPreferences.offscreen.deviceScaleFactor` for the resulting image, independent of the display scale.

### Select dropdowns in macOS offscreen windows

*Attribution: `2026-11-electron-release-notes`.*

Electron 44.11.5 renders HTML `<select>` dropdowns in offscreen windows on macOS. [Electron 45 change](https://github.com/electron/electron/pull/53716)

## Native images and color

### NativeImage bitmap extraction

*Electron 36.0.0.*

Replace deprecated `image.getBitmap()` calls with `image.toBitmap()`. Both methods return a newly allocated copy of the bitmap.

### Native image encoding

*Attribution: `breaking-changes-part-002`.*

Electron 2.0 removes the `toPng` and `toJpeg` methods on `NativeImage` instances. Use `toPNG` and `toJPEG`.

### Bitmap color normalization and output color space

*Electron 43.0.0.*

When a source image has a color profile, `nativeImage` now normalizes its pixel values to sRGB. Code that compares raw pixel values can see changes when loading images with embedded profiles.

*Attribution: `breaking-changes`.*

In Electron 43, pass `colorSpace` to `NativeImage.toBitmap()` to choose the output color space. To preserve the previous pixel values, specify the source image's original profile, such as Display P3.

```js
const { nativeImage } = require('electron');
const image = nativeImage.createFromPath('photo.png');
const bitmap = image.toBitmap({
  colorSpace: { primaries: 'p3', transfer: 'srgb', matrix: 'rgb', range: 'full' },
});
```

### PNG data URL color profiles

*Attribution: `breaking-changes-part-001`.*

From Electron 31, `NativeImage.toDataURL()` preserves the PNG's color-space data in the encoded output.

### SF Symbols as named images

*Electron 40.0.0.*

On macOS, `nativeImage.createFromNamedImage('star.fill')` creates an image from an SF Symbol by name. This support is also available in Electron 39 updates.

### Named-image HSL options

*Electron 42.0.0.*

Passing a bare HSL array to `nativeImage.createFromNamedImage()` is deprecated. Pass the array under `hslShift` in the options object.

```js
const image = nativeImage.createFromNamedImage(imageName, { hslShift: [0, 1, -1] });
```

### Thumbnail sizing

*Attribution: `breaking-changes-part-001`.*

From Electron 24, `nativeImage.createThumbnailFromPath(path, { width, height })` treats the dimensions as the target size on Windows and macOS. A smaller source image can now be upscaled on Windows.

## Printing, PDF viewing, and video frames

### Printer information fields removed

*Attribution: `breaking-changes`.*

Electron 36 removes `isDefault` and `status` from `PrinterInfo`.

### Printer-default page size

*Electron 41.0.0.*

Use `webContents.print({ usePrinterDefaultPageSize: true })` to select the printer's default page size.

### Print an individual frame to PDF

*Attribution: `41.10.5-43.4.1`.*

Electron 42.9.0 and 43.4.0 add `printToPDF()` to `WebFrameMain`. Call it on the target frame from the main process to generate a PDF buffer for that frame.

```js
const frame = win.webContents.mainFrame.frames[0];
const pdf = await frame.printToPDF({});
```

### PDF viewing in in-memory sessions

*Attribution: `41.10.5-43.4.1`.*

Electron 43.4.1 renders PDFs in the built-in viewer for in-memory sessions, so a window that displays PDFs can use a partition without the `persist:` prefix.

### Copy or save a video frame

*Electron 43.0.0.*

Use `webContents.copyVideoFrameAt(x, y)` to copy a video frame at the given coordinates to the clipboard or `webContents.saveVideoFrameAs(x, y)` to save it to a file.
