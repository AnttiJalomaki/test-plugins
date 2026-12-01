# Platforms and integration

## Linux deployment

### WebGPU rollout on Linux

(`chrome-144`)

WebGPU is rolling out on Linux, starting with Gen12 and newer GPUs and using the Vulkan backend.

### WebGPU on Linux Wayland

(`chrome-147-148`)

Linux WebGPU support now extends to Wayland with the May 2024 or newer graphics drivers covered by issue 442791440. [Driver coverage](https://developer.chrome.com/blog/new-in-webgpu-147-148?hl=en)

## Android application bindings

### Kotlin WebGPU bindings for Android

(`chrome-144`)

The first alpha of the Kotlin WebGPU bindings is available through Jetpack in the `androidx.webgpu` package.

## WebXR integration

### Experimental WebGPU support in WebXR

(`chrome-135`)

WebGPU integration with WebXR is available for developer testing on Windows and Android.

## Canvas and DOM integration

### HTML-in-Canvas with WebGPU

(`2026-10-chrome-webgpu-release-notes`)

Set `content="drawable"` on the canvas and mark child elements with `drawable` so they can be drawn independently. After drawing an element in WebGPU, optionally pass a `DOMMatrix` matching its rendered placement to `canvas.updateElementGeometry()` to synchronize its DOM geometry with the pixels.

```html
<canvas id="canvas" width="600" height="400" content="drawable">
  <div id="label" drawable>Score</div>
</canvas>
```

```js
// After drawing the label at (24, 16) in WebGPU.
const canvas = document.getElementById("canvas");
const label = document.getElementById("label");
const canvasTransform = new DOMMatrix().translate(24, 16);
canvas.updateElementGeometry(label, { canvasTransform });
```

### Linear canvas color spaces

(`2026-12-chrome-webgpu-documentation`)

Set `colorSpace` in `GPUCanvasContext.configure()` to `"srgb-linear"` or `"display-p3-linear"` to render directly into an extended-range linear color space.

```js
context.configure({
  device,
  format: "rgba16float",
  colorSpace: "display-p3-linear",
});
```

### WebGPU canvas image export

(`chrome-136`)

Right-click a WebGPU canvas and choose **Save Image As…** or **Copy Image** to export the image.
