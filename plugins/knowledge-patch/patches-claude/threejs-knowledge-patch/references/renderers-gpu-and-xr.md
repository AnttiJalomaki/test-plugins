# Renderers, GPU Backends, and XR

## Initialization, compatibility, and compilation

### NodeMaterial compatibility in WebGLRenderer

(r184) The classic `WebGLRenderer` recognizes `NodeMaterial` through a compatibility layer.

### Renderer initialization and synchronous methods

(r174) `await renderer.init()` now evaluates to the initialized renderer instance.

(r181) `renderAsync()` and `computeAsync()` are deprecated, and `waitForGPU()` was removed. Await renderer initialization once and then use `render()` or `compute()`.

```js
await renderer.init();
renderer.render(scene, camera);
```

(r181) Replace `clearAsync()`, `initTextureAsync()`, and `hasFeatureAsync()` with `clear()`, `initTexture()`, and `hasFeature()` after the renderer initializes. `renderer.setAnimationLoop()` handles initialization before running its callback.

### WebGPU asynchronous compilation

(r184) `WebGPURenderer.compileAsync()` now compiles without blocking. Start compilation ahead of a render and await its promise before relying on the compiled pipelines.

### WebGPU compatibility mode

(r176) Use the `compatibilityMode` option to request WebGPU's compatibility feature set.

```js
const renderer = new WebGPURenderer({ compatibilityMode: true });
```

(r183) Adapter selection starts in compatibility mode and upgrades to core when supported. The renderer disables antialiasing when it stays in compatibility mode.

### WebGPU transform precision

(r176) Set `renderer.highPrecision = true` to improve transform precision in scenes with large world coordinates.

## Output, color, blending, and canvas targets

### Antialiasing for transmission

(r182) `WebGLRenderer` matches the transmission render target's multisample count to the canvas sample count. Changing canvas antialiasing can also change the appearance of transmissive materials. [#32444](https://github.com/mrdoob/three.js/pull/32444)

### Canvas targets and disposal

(r181) Use `CanvasTarget` to render to another canvas with the same `WebGPURenderer`, for example when drawing separate views into separate canvases.

(r184) Dispose an individual `CanvasTarget` to release the renderer's cached resources for that target.

### Material output nodes with multiple render targets

(r175) `WebGPURenderer` honors `material.outputNode` when rendering with multiple render targets, so a custom material output still applies in an MRT pass.

### Material transparency in WebGPURenderer

(r176) `WebGPURenderer` now handles `material.transparent` the same way as `WebGLRenderer`. Enable `transparent` for materials that need normal alpha blending with their opacity. [#30862](https://github.com/mrdoob/three.js/pull/30862)

### Output pass clearing

(r174) The renderer disables `autoClear` during its output pass. Clear the destination explicitly when the output pass needs to start from an empty target.

### Premultiplied alpha in WebGPURenderer

(r185) If compositing changes after upgrading, use an opaque `scene.background` or set an opaque clear color with `renderer.setClearColor(0x000000, 1)`. Use a transparent background or clear alpha when the canvas needs to composite with the surrounding HTML. [#33369](https://github.com/mrdoob/three.js/issues/33369)

### Renderer blending

(r178) All renderers use corrected blending formulas. Existing material settings can produce different composited colors after upgrading.

### WebGL output buffers, effects, and depth input

(r182) Set `outputBufferType` when constructing a `WebGLRenderer` to choose its output buffer type, as in `new WebGLRenderer({ outputBufferType: HalfFloatType })`. Use `renderer.setEffects()` to configure the renderer's output effects.

(r184) `WebGLOutput` attaches a `DepthTexture` to its scene render target, so output effects can sample scene depth.

(2026-10-three-release-notes) An effect configured with `WebGLRenderer.setEffects()` can declare `needsDepthTexture` to request the scene depth texture.

### WebGL pixel storage state

(r184) Route custom WebGL 2 pixel-storage settings through the renderer's state, as in `renderer.state.pixelStorei(gl.UNPACK_ALIGNMENT, 1)`. [#33227](https://github.com/mrdoob/three.js/pull/33227)

### WebGL render-target color space

(r184) `WebGLRenderer` renders into render targets in the working color space. Interpret intermediate color values in that space when sampling or reading the target.

### WebGL viewport and scissor units

(2026-10-three-release-notes) `WebGLRenderer.setViewport()` and `setScissor()` apply the renderer's pixel ratio when drawing to the canvas. Pass render-target pixel coordinates when a render target is bound.

### WebGPU HDR output

(r180) `WebGPURenderer` supports HDR output.

### WebGPU MRT blending

(r182) Secondary color attachments now use opaque blending. A transparent material can blend into the primary attachment while writing opaque values into the others.

(r183) WebGPU supports a separate blend mode for each color attachment in an MRT pass. Configure blending on the secondary attachments when they need to composite their outputs.

### WebGPU output buffer types

(r173) Use `colorBufferType` to choose the intermediate color buffer type and `outputType` to choose the WebGPU backend's canvas output type.

```js
import { HalfFloatType, UnsignedByteType, WebGPURenderer } from 'three/webgpu';

const renderer = new WebGPURenderer({
  colorBufferType: HalfFloatType,
  outputType: UnsignedByteType,
});
```

(r182) Replace `renderer.getColorBufferType()` with `renderer.getOutputBufferType()`.

(r182) In the `WebGPURenderer` constructor, replace the `colorBufferType` option with `outputBufferType`. [r182](https://github.com/mrdoob/three.js/wiki/Migration-Guide#181--182)

### WebGPURenderer output target

(r174) Call `renderer.setOutputRenderTarget(target)` to direct the renderer's final output pass to a render target, including the output color conversion and tone mapping.

## Render targets, copies, and readback

### Array texture layer updates

(r180) The WebGL backend of `WebGPURenderer` honors `layerUpdates`, so uploads can be limited to the changed layers of an array texture.

(r184) The WebGPU backend now honors `layerUpdates` on array textures, so updates can be restricted to the changed layers.

(r185) The WebGPU backend extends partial layer uploads to compressed array textures. Mark the changed layers in `layerUpdates` before requesting an upload. [#33417](https://github.com/mrdoob/three.js/pull/33417)

### Depth-only WebGPU render targets

(2026-10-three-release-notes) `WebGPURenderer` can render to a target with a depth attachment and zero color attachments, for passes that only produce depth.

### Independent render-target clones

(r174) `RenderTarget.clone()` creates independent texture resources. Keep using the original target when subsequent operations need the same texture contents. [r174](https://github.com/mrdoob/three.js/wiki/Migration-Guide#173--174)

### Mipmaps after WebGPU framebuffer copies

(r177) On the WebGPU backend, `copyFramebufferToTexture()` now generates mipmaps when the destination texture has mipmap generation enabled. Subsequent passes can sample the copied image at lower mip levels. [#31163](https://github.com/mrdoob/three.js/pull/31163)

### Multisampled MRT in the WebGL backend

(r178) The WebGL backend of `WebGPURenderer` supports multisampling on render targets with multiple color attachments.

### Partial GPU buffer readback

(r184) `WebGPURenderer.getArrayBufferAsync()` supports reading a range of a GPU buffer when the CPU only needs part of the result.

### Rendering to WebGPU mip levels

(r180) `WebGPURenderer` honors the selected mip level when rendering into a render target, including with MSAA enabled.

### Texture copy conventions and 3D textures

(r175) `WebGPURenderer.copyTextureToTexture()` supports 3D textures with the WebGPU and WebGL backends.

(r181) `WebGPURenderer.copyTextureToTexture()` now follows the `WebGLRenderer` conventions, which lets code that copies textures use the same calling convention on both renderers.

### Volume render targets

(docs) Core provides `RenderTarget3D` for rendering to a volume texture. [RenderTarget3D](https://threejs.org/docs/pages/RenderTarget3D.html)

### WebGL array textures with MRT

(r179) `WebGLRenderer` supports multiple render targets backed by 2D array textures.

### WebGL readback from multiple render targets

(r177) `WebGLRenderer.readRenderTargetPixels()` can read an individual color attachment from a render target with multiple color attachments.

### WebGPU target initialization and cube targets

(r183) Call `renderer.initRenderTarget(target)` to initialize a render target before its first render. `CubeRenderTarget` is exported from `three/webgpu` for cube rendering.

(r183) Replace `WebGLCubeRenderTarget` with `CubeRenderTarget` in cube passes rendered by `WebGPURenderer`. Support for the WebGL target was removed.

## Depth and shader integration

### GeometricContext in custom WebGL shaders

(r157) Update shaders that reuse three.js lighting chunks or patch them with `onBeforeCompile()` to remove references to the deleted `GeometricContext` struct. [#26805](https://github.com/mrdoob/three.js/pull/26805)

### Inverse view transforms in WebGL shaders

(r185) Replace deprecated `inverseTransformDirection()` calls with `transformNormalByInverseViewMatrix()` for normals and `transformDirectionByInverseViewMatrix()` for direction vectors. [#33351](https://github.com/mrdoob/three.js/pull/33351)

### Packed normal maps in WebGL

(r184) `WebGLRenderer` supports packed normal maps, extending support beyond the TSL normal-map path.

### Polygon offset in the WebGPU backend

(r174) The WebGPU backend honors `material.polygonOffset` and its factor and units settings.

### Reversed and logarithmic depth together

(2026-10-three-release-notes) When both depth modes are enabled, the renderers use reversed depth and ignore logarithmic depth.

### Stencil reference in the WebGPU backend

(r174) The WebGPU backend supports setting the stencil reference used for stencil comparisons.

### WebGL position attribute binding

(r185) `WebGLRenderer` binds `position` to attribute location `0`. Account for this binding when assigning attribute locations in custom shaders.

### WebGL reversed-depth names

(r175) `WebGLRenderer` now honors the `reverseDepthBuffer: true` constructor option.

(r179–r180) Use `reversedDepthBuffer` in the `WebGLRenderer` constructor in r179 and later. From r180, test `USE_REVERSED_DEPTH_BUFFER` and `USE_LOGARITHMIC_DEPTH_BUFFER` in custom GLSL in place of `USE_REVERSEDEPTHBUF` and `USE_LOGDEPTHBUF`. [r179](https://github.com/mrdoob/three.js/wiki/Migration-Guide#178--179) · [r180](https://github.com/mrdoob/three.js/wiki/Migration-Guide#179--180)

### WebGL vertex texture define removal

(r182) `WebGLRenderer` no longer defines `SUPPORTS_VERTEX_TEXTURES`. Update custom shaders that conditionally compile vertex texture reads based on that define.

### WebGPU reversed depth

(r183) `WebGPURenderer` adds basic reversed-depth support, and TSL's viewport depth helpers account for reversed depth when reconstructing view-space Z. Use `ReversedDepthFuncs` to look up the reversed comparison for a depth function.

(r184) With `reversedDepthBuffer` enabled, the WebGPU backend uses `depth32float` in place of `depth24plus` for its default depth format.

### Wireframe shading in WebGL

(r178) `WebGLRenderer` skips flat shading when the material has wireframe enabled.

## Compute, buffers, and draw pipelines

### Indirect WebGPU compute dispatch

(r181) WebGPU compute supports `dispatchWorkgroupsIndirect`, so workgroup counts can come from a GPU buffer populated by an earlier compute pass.

### Native half-precision arrays

(r178) The renderers add initial support for JavaScript `Float16Array` inputs.

### Render bundle support

(r175) WebGPU render bundles now support transparent objects.

(r181) WebGPU render bundles can now be used in passes that write to multiple render targets.

(r185) `WebGPURenderer` supports `InstancedMesh` in render bundles.

### WebGL multi-draw fallback

(r184) The WebGL backend of `WebGPURenderer` can render batched draws on devices that lack the `WEBGL_multi_draw` extension. [#33238](https://github.com/mrdoob/three.js/pull/33238)

### WebGPU buffer attribute disposal

(2026-10-three-release-notes) Call `attribute.dispose()` to release resources for a buffer attribute used by `WebGPURenderer`. This applies to storage buffer attributes and ordinary buffer attributes.

### WebGPU compute dispatch dimensions

(2026-10-three-release-notes) Choose either `count` or `dispatchSize` for a compute dispatch. `WebGPURenderer` throws if both are supplied.

### WebGPU drawing pipelines

(2026-10-three-release-notes) The WebGPU addons provide `StandardDrawingPipeline`, `MeshletDrawingPipeline`, and `VisibilityBufferDrawingPipeline` for standard, meshlet, and visibility-buffer rendering.

### WebGPU storage-backed index attributes

(r178) `WebGPURenderer` accepts a storage buffer attribute as a geometry index, so a compute shader can populate the indices used for drawing.

## Cameras and WebXR

### Dynamic ArrayCamera views

(r173) With `WebGPURenderer`, you can add or remove entries in `ArrayCamera.cameras` after creating the camera.

### Multiview rendering

(r176) `WebGPURenderer` supports multiview rendering on compatible devices, allowing stereo views to render together. [r176](https://github.com/mrdoob/three.js/releases/tag/r176)

### Per-eye WebXR layers

(r179) `WebXRManager` disables the right-eye layer on the left-eye camera and the left-eye layer on the right-eye camera. Put an eye-specific object on its intended eye's layer. [#31437](https://github.com/mrdoob/three.js/pull/31437)

### Render-target resizing during WebXR

(r175) The renderer disallows render-target resizing while XR is active. Set the target dimensions before entering XR.

### WebXR grip updates

(r184) `WebXRController` can dispatch grip update events when enabled, allowing listeners to respond to grip pose updates.

### WebXR raw camera access

(r179) `WebXRManager` supports the WebXR Raw Camera Access module, so sessions with the `camera-access` feature can read camera images as textures.

### WebXR renderer and backend support

(r173) `WebGPURenderer` now exposes `renderer.xr` for WebXR rendering, with support for XR layers and multisampling.

(r174) WebXR rendering now applies `renderer.toneMapping` and `renderer.outputColorSpace`.

(r185) `WebGPURenderer` can run WebXR on its native WebGPU backend, with a fallback path for XR configurations without WebGPU support.

## Inspector and diagnostics

### Inspector controls, recording, and memory

(r181) Use `Inspector` to debug a running WebGPU render. The updated WebGPU examples demonstrate it.

(r184) Use the Inspector's Timeline to record and export renderer commands. The Memory tab exposes memory information, and Settings can enable stack trace capture.

(r182, r184) The Inspector adds a mini-panel for parameters in r182. Its parameter controls accept strings as of r184. [#32257](https://github.com/mrdoob/three.js/pull/32257) · [#33156](https://github.com/mrdoob/three.js/pull/33156)

### WebGPU shader diagnostics

(r185) `WebGPURenderer` surfaces uncaptured GPU errors and WGSL diagnostics when debugging rendering or shader compilation. [#33418](https://github.com/mrdoob/three.js/pull/33418)
