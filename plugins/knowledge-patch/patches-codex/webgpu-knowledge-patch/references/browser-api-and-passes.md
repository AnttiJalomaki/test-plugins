# Browser API, pipeline, and pass behavior

## Device creation and interface validation

### Successful device requests consume the adapter (chrome-140)

After `GPUAdapter.requestDevice()` succeeds, later calls on that adapter reject their promises. Call `navigator.gpu.requestAdapter()` again before requesting another device.

### Undefined values for unknown required limits (chrome-133)

`requestDevice()` now ignores unknown `requiredLimits` keys whose value is `undefined`. This lets you pass through an adapter limit that may be absent.

```js
const adapter = await navigator.gpu.requestAdapter();
const device = await adapter.requestDevice({
  requiredLimits: { someLimit: adapter.limits.someLimit },
});
```

### Inter-stage limit migration

`maxInterStageShaderComponents` was deprecated in chrome-133, with removal targeted for Chrome 135, and was removed in chrome-135. Use `maxInterStageShaderVariables` and count inter-stage variables when checking shader interfaces against the device limit.

## Buffers and bind group layouts

### Size errors for buffers mapped at creation (chrome-138)

`GPUDevice.createBuffer()` now throws a synchronous `RangeError` when `mappedAtCreation` is `true` and `size` is not a multiple of four bytes. Handle the exception at the call site if your code previously relied on a GPU validation error scope.

```js
device.createBuffer({
  size: 42,
  usage: GPUBufferUsage.STORAGE,
  mappedAtCreation: true,
}); // Throws RangeError.
```

### Experimental synchronous buffer mapping in workers (chrome-145)

Launch the browser with `--enable-features=WebGPUMapSyncOnWorkers` to try `GPUBuffer.mapSync()` in a worker. It blocks until the buffer is mapped. Use `mapAsync()` as a fallback when the method is unavailable.

```js
const buffer = device.createBuffer({
  size: 4,
  usage: GPUBufferUsage.COPY_DST | GPUBufferUsage.MAP_READ,
});

if ("mapSync" in GPUBuffer.prototype) {
  buffer.mapSync(GPUMapMode.READ);
} else {
  await buffer.mapAsync(GPUMapMode.READ);
}
const data = new Uint32Array(buffer.getMappedRange()).slice();
buffer.unmap();
```

### Whole-buffer copies (chrome-137)

For equal-sized buffers, pass just the source and destination to `GPUCommandEncoder.copyBufferToBuffer()` to copy the entire buffer. Both offsets default to zero.

```js
encoder.copyBufferToBuffer(source, destination);
```

### Direct buffer binding resources (chrome-138)

A bind group entry can take a `GPUBuffer` directly as its `resource`, with offset zero and the full buffer size. Use a `GPUBufferBinding` object to specify an offset or size.

```js
const bindGroup = device.createBindGroup({
  layout: pipeline.getBindGroupLayout(0),
  entries: [{ binding: 0, resource: buffer }],
});
```

### Unused bind group slots in pipeline layouts (chrome-135)

Pass `null` in `bindGroupLayouts` to leave a slot unused while preserving the indices of later bind groups.

```js
const pipelineLayout = device.createPipelineLayout({
  bindGroupLayouts: [group0Layout, null, group2Layout],
});
```

## Vertex input and viewports

### BGRA and single-component vertex formats (chrome-133)

Use `GPUVertexAttribute.format: "unorm8x4-bgra"` for BGRA-encoded vertex colors with the same shader input as `"unorm8x4"`. Single-component attributes can now use `"uint8"`, `"sint8"`, `"unorm8"`, `"snorm8"`, `"uint16"`, `"sint16"`, `"unorm16"`, `"snorm16"`, and `"float16"`.

### Packed signed normalized vertex format (2026-12-chrome-webgpu-documentation)

Use `"snorm10-10-10-2"` for a four-byte vertex attribute with three signed normalized 10-bit components and one signed normalized 2-bit component. The shader receives a `vec4<f32>`.

```js
const vertexBufferLayout = {
  arrayStride: 4,
  attributes: [{ shaderLocation: 0, offset: 0, format: "snorm10-10-10-2" }],
};
```

### Viewports beyond render-target bounds (chrome-135)

`GPURenderPassEncoder.setViewport()` now accepts negative origins and viewports that extend beyond the render target. This viewport extends eight pixels past each edge of `colorTexture`.

```js
pass.setViewport(-8, -8, colorTexture.width + 16, colorTexture.height + 16, 0, 1);
```

## Immediate data and encoder state

### WGSL immediates (chrome-149-150)

Check `navigator.gpu.wgslLanguageFeatures` for `"immediate_address_space"`, then use `var<immediate>` and `pass.setImmediates()` to pass small values directly to a shader before drawing. A pipeline created with `layout: "auto"` infers the required `immediateSize` from the shader.

```js
function drawTriangle(device, pass, format) {
  if (!navigator.gpu?.wgslLanguageFeatures.has("immediate_address_space")) {
    throw new Error("WGSL immediates unavailable");
  }

  const module = device.createShaderModule({ code: `
    requires immediate_address_space;
    var<immediate> color: vec4f;

    @vertex fn vs(@builtin(vertex_index) i: u32) -> @builtin(position) vec4f {
      const positions = array(vec2f(0, 1), vec2f(-1, -1), vec2f(1, -1));
      return vec4f(positions[i], 0, 1);
    }

    @fragment fn fs() -> @location(0) vec4f {
      return color;
    }
  ` });
  const pipeline = device.createRenderPipeline({
    layout: "auto",
    vertex: { module, entryPoint: "vs" },
    fragment: { module, entryPoint: "fs", targets: [{ format }] },
  });

  pass.setPipeline(pipeline);
  pass.setImmediates(0, new Float32Array([1, 0, 0, 1]));
  pass.draw(3);
}
```

### WGSL immediate declarations (chrome-149-150-guide)

Declare immediates at module scope as read-only variables without initializers. Their types must be concrete, constructible, and host-shareable, with no arrays even in nested members. Each entry point can statically use at most one immediate variable, including references through called functions.

```wgsl
requires immediate_address_space;

struct Params {
  scale: f32,
  color: vec4f,
}
var<immediate> params: Params;

@fragment fn fs() -> @location(0) vec4f {
  return params.scale * params.color;
}
```

### Explicit immediate layouts (chrome-149-150-guide)

Set `immediateSize` on an explicit pipeline layout to cover the full WGSL size, including padding. It defaults to zero and is capped by `device.limits.maxImmediateSize`, whose default is 64 bytes. All shader stages share one byte range, so size it for the largest immediate declaration used by the pipeline.

```js
// Params takes 32 bytes, with scale at byte 0 and color at byte 16.
const layout = device.createPipelineLayout({ bindGroupLayouts: [], immediateSize: 32 });
```

### Partial writes and draw validation (chrome-149-150-guide)

The destination offset and the number of bytes copied by `setImmediates()` must be multiples of four. The optional source offset and size count elements for a `TypedArray` and bytes for other buffer sources.

Each encoder starts with every slot unset. Before a draw or dispatch, set every four-byte slot used by any shader stage in the pipeline. Padding-only slots can be left unset, and pipelines with the same `immediateSize` can reuse the values already set.

```js
// pipeline uses the explicit layout and the fragment shader above.
const values = new Float32Array([0.5, 1, 0, 0, 1]);
pass.setPipeline(pipeline);
pass.setImmediates(0, values, 0, 1);  // scale at bytes 0–3
pass.setImmediates(16, values, 1, 4); // color at bytes 16–31
pass.draw(3);
```

### Render bundle immediate state

**chrome-149-150-guide:**

Call `setImmediates()` on the bundle encoder to supply the bundle's own values. Both pass and bundle encoders copy the supplied bytes at encoding time. `executeBundles()` clears the render pass's immediate slots, so set the required values again before the next direct draw.

**gpuweb-immediate-data:**

Each render bundle starts execution with all immediate slots unset, even when several bundles run in the same `executeBundles()` call. You can call `setImmediates()` on a bundle encoder before `setPipeline()`.

## Canvas integration and image export

### HTML-in-Canvas with WebGPU (2026-10-chrome-webgpu-release-notes)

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

### Linear canvas color spaces (2026-12-chrome-webgpu-documentation)

Set `colorSpace` in `GPUCanvasContext.configure()` to `"srgb-linear"` or `"display-p3-linear"` to render directly into an extended-range linear color space.

```js
context.configure({
  device,
  format: "rgba16float",
  colorSpace: "display-p3-linear",
});
```

### WebGPU canvas image export (chrome-136)

Right-click a WebGPU canvas and choose **Save Image As…** or **Copy Image** to export the image.
