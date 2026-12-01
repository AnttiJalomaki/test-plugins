# Rendering, GPU backends, and WebXR

## Renderer setup, output, and targets

### CanvasTarget rendering and disposal

**r181.** Use `CanvasTarget` to render to another canvas with the same `WebGPURenderer`, for example when drawing separate views into separate canvases.

**r184.** Dispose an individual `CanvasTarget` to release the renderer's cached resources for that target.

### Cubemap depth textures (docs)

`CubeDepthTexture` provides a cubemap texture for depth data. [CubeDepthTexture](https://threejs.org/docs/pages/CubeDepthTexture.html)

### Depth input for WebGL output effects (2026-10-three-release-notes)

An effect configured with `WebGLRenderer.setEffects()` can declare `needsDepthTexture` to request the scene depth texture.

### Depth-only WebGPU render targets (2026-10-three-release-notes)

`WebGPURenderer` can render to a target with a depth attachment and zero color attachments, for passes that only produce depth.

### Explicit WebGPU render-target initialization (r183)

Call `renderer.initRenderTarget(target)` to initialize a render target before its first render. `CubeRenderTarget` is exported from `three/webgpu` for cube rendering.

### Independent render-target clones (r174)

`RenderTarget.clone()` creates independent texture resources. Keep using the original target when subsequent operations need the same texture contents. [r174](https://github.com/mrdoob/three.js/wiki/Migration-Guide#173--174)

### Native half-precision arrays (r178)

The renderers add initial support for JavaScript `Float16Array` inputs.

### NodeMaterial compatibility in WebGLRenderer (r184)

The classic `WebGLRenderer` recognizes `NodeMaterial` through a compatibility layer.

### Output pass clearing (r174)

The renderer disables `autoClear` during its output pass. Clear the destination explicitly when the output pass needs to start from an empty target.

### Renderer initialization result (r174)

`await renderer.init()` now evaluates to the initialized renderer instance.

### Scene depth in WebGLOutput (r184)

`WebGLOutput` attaches a `DepthTexture` to its scene render target, so output effects can sample scene depth.

### Volume render targets (docs)

Core provides `RenderTarget3D` for rendering to a volume texture. [RenderTarget3D](https://threejs.org/docs/pages/RenderTarget3D.html)

### WebGL output buffers and effects (r182)

Set `outputBufferType` when constructing a `WebGLRenderer` to choose its output buffer type, as in `new WebGLRenderer({ outputBufferType: HalfFloatType })`. Use `renderer.setEffects()` to configure the renderer's output effects.

### WebGL render-target color space (r184)

`WebGLRenderer` renders into render targets in the working color space. Interpret intermediate color values in that space when sampling or reading the target.

### WebGL viewport and scissor units (2026-10-three-release-notes)

`WebGLRenderer.setViewport()` and `setScissor()` apply the renderer's pixel ratio when drawing to the canvas. Pass render-target pixel coordinates when a render target is bound.

### WebGPU asynchronous compilation (r184)

`WebGPURenderer.compileAsync()` now compiles without blocking. Start compilation ahead of a render and await its promise before relying on the compiled pipelines.

### WebGPU compatibility mode and negotiation

**r176.** Use the `compatibilityMode` option to request WebGPU's compatibility feature set.

```js
const renderer = new WebGPURenderer({ compatibilityMode: true });
```

**r183.** Adapter selection starts in compatibility mode and upgrades to core when supported. The renderer disables antialiasing when it stays in compatibility mode.

### WebGPU drawing pipelines (2026-10-three-release-notes)

The WebGPU addons provide `StandardDrawingPipeline`, `MeshletDrawingPipeline`, and `VisibilityBufferDrawingPipeline` for standard, meshlet, and visibility-buffer rendering.

### WebGPU HDR output (r180)

`WebGPURenderer` supports HDR output.

### WebGPU transform precision (r176)

Set `renderer.highPrecision = true` to improve transform precision in scenes with large world coordinates.

### WebGPURenderer output target (r174)

Call `renderer.setOutputRenderTarget(target)` to direct the renderer's final output pass to a render target, including the output color conversion and tone mapping.

## Draws, attachments, buffers, and compute

### GLBufferAttribute normalization (r178)

Set `attribute.normalized = true` on an integer `GLBufferAttribute` to normalize its values when the shader reads them as floats.

### Indirect draw offsets (r182)

Use `geometry.setIndirect(indirectAttribute, byteOffset)` to select a draw command at a byte offset within an indirect buffer.

### Indirect WebGPU compute dispatch (r181)

WebGPU compute supports `dispatchWorkgroupsIndirect`, so workgroup counts can come from a GPU buffer populated by an earlier compute pass.

### Instance counts on Mesh and Sprite (r177)

With `WebGPURenderer`, set `count` on a `Mesh` or `Sprite` to control how many instances it draws.

### Material output nodes with multiple render targets (r175)

`WebGPURenderer` honors `material.outputNode` when rendering with multiple render targets, so a custom material output still applies in an MRT pass.

### Multisampled MRT in the WebGL backend (r178)

The WebGL backend of `WebGPURenderer` supports multisampling on render targets with multiple color attachments.

### Partial GPU buffer readback (r184)

`WebGPURenderer.getArrayBufferAsync()` supports reading a range of a GPU buffer when the CPU only needs part of the result.

### Partial instance attribute uploads (r181)

`InstanceNode` now honors `updateRanges` on instance attributes. Mark the changed component ranges with `addUpdateRange()` when updating part of an attribute.

### Render bundles: transparency, MRT, and instancing

**r175.** WebGPU render bundles now support transparent objects.

**r181.** WebGPU render bundles can now be used in passes that write to multiple render targets.

**r185.** `WebGPURenderer` supports `InstancedMesh` in render bundles.

### Storage-backed instances (r182)

`InstanceNode` supports `StorageInstancedBufferAttribute`, so instance data can come from a storage buffer populated by a compute pass.

### WebGL array textures with MRT (r179)

`WebGLRenderer` supports multiple render targets backed by 2D array textures.

### WebGL multi-draw fallback (r184)

The WebGL backend of `WebGPURenderer` can render batched draws on devices that lack the `WEBGL_multi_draw` extension. [#33238](https://github.com/mrdoob/three.js/pull/33238)

### WebGL position attribute binding (r185)

`WebGLRenderer` binds `position` to attribute location `0`. Account for this binding when assigning attribute locations in custom shaders.

### WebGL readback from multiple render targets (r177)

`WebGLRenderer.readRenderTargetPixels()` can read an individual color attachment from a render target with multiple color attachments.

### WebGPU buffer attribute disposal (2026-10-three-release-notes)

Call `attribute.dispose()` to release resources for a buffer attribute used by `WebGPURenderer`. This applies to storage buffer attributes and ordinary buffer attributes.

### WebGPU compute dispatch dimensions (2026-10-three-release-notes)

Choose either `count` or `dispatchSize` for a compute dispatch. `WebGPURenderer` throws if both are supplied.

### WebGPU secondary-attachment blending

**r182.** Secondary color attachments now use opaque blending. A transparent material can blend into the primary attachment while writing opaque values into the others.

**r183.** WebGPU supports a separate blend mode for each color attachment in an MRT pass. Configure blending on the secondary attachments when they need to composite their outputs.

### WebGPU storage-backed index attributes (r178)

`WebGPURenderer` accepts a storage buffer attribute as a geometry index, so a compute shader can populate the indices used for drawing.

### Zero-count WebGPU draws (r176)

Set `object.count = 0` to suppress drawing a count-based object such as an `InstancedMesh` while keeping it in the scene.

## Texture uploads, copies, formats, and storage

### Automatic mipmap updates (2026-10-three-release-notes)

Set `texture.mipmapsAutoUpdate = false` when you manage mipmap updates yourself.

### Compressed textures in WebGPU (2026-10-three-release-notes)

`WebGPURenderer` accepts `CompressedCubeTexture` and uncompressed data supplied through compressed texture objects. A `CompressedTexture` constructed without mipmaps now starts with an empty `mipmaps` array.

### EAC-compressed textures (r182)

Both renderers expand support for EAC formats, including single- and dual-channel compressed texture data.

### External GPU textures (r180)

`ExternalTexture` can wrap an existing `GPUTexture` for use with `WebGPURenderer`. It also supports `copy()` and `clone()`.

### Manual WebGPU mipmaps (r180)

`WebGPURenderer` accepts manually supplied mipmaps for both regular and cube textures.

### Mipmap generation and texture filters (r170)

`Texture.generateMipmaps = true` generates mipmaps regardless of the texture's filter settings. Set `generateMipmaps = false` for textures that should skip mipmap generation. [r170](https://github.com/mrdoob/three.js/wiki/Migration-Guide#169--170)

### Mipmaps after WebGPU framebuffer copies (r177)

On the WebGPU backend, `copyFramebufferToTexture()` now generates mipmaps when the destination texture has mipmap generation enabled. Subsequent passes can sample the copied image at lower mip levels. [#31163](https://github.com/mrdoob/three.js/pull/31163)

### Normalized 16-bit textures (r184)

The renderers support the normalized 16-bit formats covered by `EXT_texture_norm16`. `KTX2Loader` can load unsigned normalized RGBA textures with 16 bits per channel.

### Partial array texture layer uploads

**r180.** The WebGL backend of `WebGPURenderer` honors `layerUpdates`, so uploads can be limited to the changed layers of an array texture.

**r184.** The WebGPU backend now honors `layerUpdates` on array textures, so updates can be restricted to the changed layers.

**r185.** The WebGPU backend extends partial layer uploads to compressed array textures. Mark the changed layers in `layerUpdates` before requesting an upload. [#33417](https://github.com/mrdoob/three.js/pull/33417)

### Partial texture updates (r177)

Use a texture's `updateRanges` to identify the portions of its data that need uploading after a change.

### Premultiplied texture uploads in WebGPU (r177)

The WebGPU backend now honors `texture.premultiplyAlpha` when uploading textures.

### Rendering to WebGPU mip levels (r180)

`WebGPURenderer` honors the selected mip level when rendering into a render target, including with MSAA enabled.

### StorageTexture mipmaps (r181)

`StorageTexture` supports manually created mip levels, so a compute workflow can supply its own mip chain for a texture it writes.

### Texture dimensions (r177)

Read a texture's dimensions through its `width`, `height`, and `depth` properties.

### Unfilterable float32 storage textures (r184)

`WebGPURenderer` supports float32 `StorageTexture` use without float32 filtering. Use texel loads when reading from an unfilterable texture.

### WebGPU storage textures (r178)

Use `Storage3DTexture` for a writable volume texture or `StorageArrayTexture` for writable texture-array layers.

### WebGPU texture copy support and conventions

**r175.** `WebGPURenderer.copyTextureToTexture()` supports 3D textures with the WebGPU and WebGL backends.

**r181.** `WebGPURenderer.copyTextureToTexture()` now follows the `WebGLRenderer` conventions, which lets code that copies textures use the same calling convention on both renderers.

### WebGPU texture support (r185)

`WebGPURenderer` can render into texture array layers and supports all BPTC compressed formats.

## Blending, depth, shadows, and backend state

### Alpha-to-coverage shadows in WebGL (r176)

`WebGLRenderer` now accounts for `material.alphaToCoverage` in the shadow pass for alpha-cutout materials.

### Antialiasing for transmission (r182)

`WebGLRenderer` matches the transmission render target's multisample count to the canvas sample count. Changing canvas antialiasing can also change the appearance of transmissive materials. [#32444](https://github.com/mrdoob/three.js/pull/32444)

### Bump maps in wireframe rendering (r185)

The renderers skip bump mapping when drawing a wireframe. Use a filled material to preview its bump map. [#33777](https://github.com/mrdoob/three.js/pull/33777)

### Dynamic WebGPU shadow-map types (r181)

Change `renderer.shadowMap.type` on an existing renderer to switch shadow-map algorithms at runtime.

### Material transparency in WebGPURenderer (r176)

`WebGPURenderer` now handles `material.transparent` the same way as `WebGLRenderer`. Enable `transparent` for materials that need normal alpha blending with their opacity. [#30862](https://github.com/mrdoob/three.js/pull/30862)

### Multiply and subtractive material blending (r178)

Set `material.premultipliedAlpha = true` when using `MultiplyBlending` or `SubtractiveBlending`. [r178](https://github.com/mrdoob/three.js/wiki/Migration-Guide#177--178)

### Polygon offset in the WebGPU backend (r174)

The WebGPU backend honors `material.polygonOffset` and its factor and units settings.

### Premultiplied alpha in WebGPURenderer (r185)

If compositing changes after upgrading, use an opaque `scene.background` or set an opaque clear color with `renderer.setClearColor(0x000000, 1)`. Use a transparent background or clear alpha when the canvas needs to composite with the surrounding HTML. [#33369](https://github.com/mrdoob/three.js/issues/33369)

### Renderer blending (r178)

All renderers use corrected blending formulas. Existing material settings can produce different composited colors after upgrading.

### Reversed depth and logarithmic depth

**r183.** `WebGPURenderer` adds basic reversed-depth support, and TSL's viewport depth helpers account for reversed depth when reconstructing view-space Z. Use `ReversedDepthFuncs` to look up the reversed comparison for a depth function.

**r184.** With `reversedDepthBuffer` enabled, the WebGPU backend uses `depth32float` in place of `depth24plus` for its default depth format.

**2026-10-three-release-notes.** When both depth modes are enabled, the renderers use reversed depth and ignore logarithmic depth.

### Reversed depth with cascaded shadows (r185)

`CSMShadowNode` supports reversed-depth rendering.

### Shadow camera layers (r176)

The shadow pass uses the shadow camera's layers when they are configured. Otherwise, it inherits the render camera's layers.

### Stencil reference in the WebGPU backend (r174)

The WebGPU backend supports setting the stencil reference used for stencil comparisons.

### Transmissive shadow maps (r183)

Use `renderer.shadowMap.transmitted` to enable transmissive shadow maps in `WebGPURenderer`.

### WebGL pixel storage state (r184)

Route custom WebGL 2 pixel-storage settings through the renderer's state, as in `renderer.state.pixelStorei(gl.UNPACK_ALIGNMENT, 1)`. [#33227](https://github.com/mrdoob/three.js/pull/33227)

### WebGPU PCF shadows (r182)

PCF shadow filtering uses Vogel disk sampling with interleaved gradient noise. Existing scenes using PCF can show a different shadow edge pattern after upgrading.

### WebGPU shadow bias (r183)

Recheck WebGPU shadow bias values after upgrading. Reduce or remove compensating bias if the new shadow calculation no longer needs it to avoid shadow acne. [r183](https://github.com/mrdoob/three.js/wiki/Migration-Guide#182--183)

### Wireframe shading in WebGL (r178)

`WebGLRenderer` skips flat shading when the material has wireframe enabled.

## WebXR and multiple views

### Dynamic ArrayCamera views (r173)

With `WebGPURenderer`, you can add or remove entries in `ArrayCamera.cameras` after creating the camera.

### Multiview rendering (r176)

`WebGPURenderer` supports multiview rendering on compatible devices, allowing stereo views to render together. [r176](https://github.com/mrdoob/three.js/releases/tag/r176)

### Per-eye WebXR layers (r179)

`WebXRManager` disables the right-eye layer on the left-eye camera and the left-eye layer on the right-eye camera. Put an eye-specific object on its intended eye's layer. [#31437](https://github.com/mrdoob/three.js/pull/31437)

### Render-target resizing during WebXR (r175)

The renderer disallows render-target resizing while XR is active. Set the target dimensions before entering XR.

### WebXR grip updates (r184)

`WebXRController` can dispatch grip update events when enabled, allowing listeners to respond to grip pose updates.

### WebXR raw camera access (r179)

`WebXRManager` supports the WebXR Raw Camera Access module, so sessions with the `camera-access` feature can read camera images as textures.

### WebXR renderer access, output, and native backend

**r173.** `WebGPURenderer` now exposes `renderer.xr` for WebXR rendering, with support for XR layers and multisampling.

**r174.** WebXR rendering now applies `renderer.toneMapping` and `renderer.outputColorSpace`.

**r185.** `WebGPURenderer` can run WebXR on its native WebGPU backend, with a fallback path for XR configurations without WebGPU support.
