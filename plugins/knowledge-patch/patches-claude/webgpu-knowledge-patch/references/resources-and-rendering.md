# Resources, textures, copies, and rendering

## Validation changes

### Size errors for buffers mapped at creation

(`chrome-138`)

`GPUDevice.createBuffer()` now throws a synchronous `RangeError` when `mappedAtCreation` is `true` and `size` is not a multiple of four bytes. Handle the exception at the call site if your code previously relied on a GPU validation error scope.

```js
device.createBuffer({
  size: 42,
  usage: GPUBufferUsage.STORAGE,
  mappedAtCreation: true,
}); // Throws RangeError.
```

### Blending on 32-bit float targets

(`chrome-134`)

The `"float32-filterable"` feature no longer makes 32-bit float render targets blendable. Enable `"float32-blendable"` on the device before creating a pipeline that blends into those targets.

### Read-only `bgra8unorm` storage bindings

Read-only storage bindings with `"bgra8unorm"` were deprecated in `chrome-140`,
which advises write-only storage access with this format. Read-only storage
bindings using `"bgra8unorm"` fail validation in `chrome-143`.

## Bindings and copies

### Unused bind group slots in pipeline layouts

(`chrome-135`)

Pass `null` in `bindGroupLayouts` to leave a slot unused while preserving the indices of later bind groups.

```js
const pipelineLayout = device.createPipelineLayout({
  bindGroupLayouts: [group0Layout, null, group2Layout],
});
```

### Direct buffer binding resources

(`chrome-138`)

A bind group entry can take a `GPUBuffer` directly as its `resource`, with offset zero and the full buffer size. Use a `GPUBufferBinding` object to specify an offset or size.

```js
const bindGroup = device.createBindGroup({
  layout: pipeline.getBindGroupLayout(0),
  entries: [{ binding: 0, resource: buffer }],
});
```

### Direct texture bindings and render attachments

(`chrome-140`)

Pass a `GPUTexture` directly to use its default view. This works for bind group entry `resource`, color attachment `view` and `resolveTarget`, and depth/stencil attachment `view`.

```js
const bindGroup = device.createBindGroup({
  layout: pipeline.getBindGroupLayout(0),
  entries: [{ binding: 0, resource: texture }],
});
```

### Whole-buffer copies

(`chrome-137`)

For equal-sized buffers, pass just the source and destination to `GPUCommandEncoder.copyBufferToBuffer()` to copy the entire buffer. Both offsets default to zero.

```js
encoder.copyBufferToBuffer(source, destination);
```

### Texture views in external texture bindings

(`chrome-137`)

A bind group entry for an `externalTexture` layout can now take a compatible 2D `GPUTextureView` of a single subresource. A shader can keep the same `texture_external` declaration for imported video and intermediate textures.

```js
const bindGroup = device.createBindGroup({
  layout: externalTextureLayout,
  entries: [{ binding: 0, resource: texture.createView() }],
});
```

### External texture dimensions for `VideoFrame`

(`chrome-133`)

An external texture imported from a `VideoFrame` now uses `displayWidth` and `displayHeight` as its apparent size. Use those dimensions when computing `textureLoad()` coordinates for the imported texture.

### Orientation in external-image copies

(`chrome-133`)

`GPUQueue.copyExternalImageToTexture()` now respects non-default source orientations, including when the source is an `ImageBitmap` created with `imageOrientation: "from-image"`.

## Transient render attachments

### Transient render attachments

(`chrome-146`)

Combine `GPUTextureUsage.TRANSIENT_ATTACHMENT` with `GPUTextureUsage.RENDER_ATTACHMENT` for textures whose contents are needed only within one render pass. Clear the attachment at the start of the pass and discard its contents at the end.

```js
if ("TRANSIENT_ATTACHMENT" in GPUTextureUsage) {
  const texture = device.createTexture({
    size: [width, height],
    format: "rgba8unorm",
    usage: GPUTextureUsage.RENDER_ATTACHMENT | GPUTextureUsage.TRANSIENT_ATTACHMENT,
  });
  const pass = encoder.beginRenderPass({
    colorAttachments: [{
      view: texture.createView(),
      loadOp: "clear",
      storeOp: "discard",
    }],
  });
  pass.end();
}
```

### Transient texture and view validation

(`chrome-146-guides`)

A transient texture must be 2D with one mip level and one array layer, and both the texture and its views must use exactly `GPUTextureUsage.RENDER_ATTACHMENT | GPUTextureUsage.TRANSIENT_ATTACHMENT`. Passing `TRANSIENT_ATTACHMENT` in the `usage` of `GPUCanvasContext.configure()` throws a `TypeError`.

### Transient depth/stencil attachments and multisample resolves

(`chrome-146-guides`)

Use `"clear"` and `"discard"` for the load and store operations of each depth or stencil aspect present in a transient attachment. A multisample `resolveTarget` must use a texture created without the transient usage bit.

```js
const pass = encoder.beginRenderPass({
  colorAttachments: [],
  depthStencilAttachment: {
    view: transientDepthStencilTexture.createView(), // depth24plus-stencil8
    depthLoadOp: "clear",
    depthStoreOp: "discard",
    depthClearValue: 1,
    stencilLoadOp: "clear",
    stencilStoreOp: "discard",
    stencilClearValue: 0,
  },
});
pass.end();
```

### Transient texture view formats

(`chrome-149-150`)

When creating a texture with `GPUTextureUsage.TRANSIENT_ATTACHMENT`, omit `viewFormats` or pass `viewFormats: []`. A nonempty list fails validation.

## Texture formats and channel selection

### Texture format capability tiers

(`chrome-142`)

`"texture-formats-tier1"` adds `"r16unorm"`, `"r16snorm"`, `"rg16unorm"`, `"rg16snorm"`, `"rgba16unorm"`, and `"rgba16snorm"` as blendable render attachments with multisampling and `"read-only"` or `"write-only"` storage access, and adds render attachment, blending, multisampling, and resolve support to `"r8snorm"`, `"rg8snorm"`, and `"rgba8snorm"`.
Requesting `"texture-formats-tier2"` enables tier 1 as well and adds `"read-write"` storage access for selected formats, including `"r8unorm"`, which gains `"read-only"` and `"write-only"` access in tier 1.

```js
const adapter = await navigator.gpu.requestAdapter();
if (!adapter) throw new Error("WebGPU adapter unavailable");

const tier = ["texture-formats-tier2", "texture-formats-tier1"]
  .find((feature) => adapter.features.has(feature));
const device = await adapter.requestDevice({ requiredFeatures: tier ? [tier] : [] });
```

### Texture component swizzle

(`chrome-143`)

Request the adapter's `"texture-component-swizzle"` feature, then pass `swizzle` to `GPUTexture.createView()` to remap the channels a shader reads. The four characters specify output red, green, blue, and alpha in order. Each character selects a source channel (`r`, `g`, `b`, or `a`) or a constant (`0` or `1`).

```js
const adapter = await navigator.gpu.requestAdapter();
if (!adapter?.features.has("texture-component-swizzle")) {
  throw new Error("Texture component swizzle unavailable");
}
const device = await adapter.requestDevice({
  requiredFeatures: ["texture-component-swizzle"],
});
const texture = device.createTexture({
  size: [1, 1],
  format: "r8unorm",
  usage: GPUTextureUsage.TEXTURE_BINDING,
});
const grayscaleView = texture.createView({ swizzle: "rrr1" });
```

### Sliced 3D texture compression

(`chrome-139`)

BC and ASTC formats can now be used in 3D textures. Check for the sliced-3D feature on the adapter and request it together with the matching base compression feature.

```js
const adapter = await navigator.gpu.requestAdapter();
if (!adapter) throw new Error("WebGPU adapter unavailable");

const requiredFeatures = [];
if (adapter.features.has("texture-compression-bc-sliced-3d")) {
  requiredFeatures.push("texture-compression-bc", "texture-compression-bc-sliced-3d");
}
if (adapter.features.has("texture-compression-astc-sliced-3d")) {
  requiredFeatures.push("texture-compression-astc", "texture-compression-astc-sliced-3d");
}
const device = await adapter.requestDevice({ requiredFeatures });
```

### Compressed textures with unaligned dimensions

(`2026-12-chrome-webgpu-documentation`)

Request `"texture-compression-unaligned"` alongside the feature for the chosen compression family to create textures whose dimensions are not multiples of the format's block dimensions. This example creates a 7 by 5 BC1 texture.

```js
const adapter = await navigator.gpu.requestAdapter();
const requiredFeatures = ["texture-compression-bc", "texture-compression-unaligned"];
if (!adapter || !requiredFeatures.every((feature) => adapter.features.has(feature))) {
  throw new Error("Unaligned BC textures unavailable");
}

const device = await adapter.requestDevice({ requiredFeatures });
const texture = device.createTexture({
  size: [7, 5],
  format: "bc1-rgba-unorm",
  usage: GPUTextureUsage.TEXTURE_BINDING,
});
```

## Vertex formats and viewports

### BGRA and single-component vertex formats

(`chrome-133`)

Use `GPUVertexAttribute.format: "unorm8x4-bgra"` for BGRA-encoded vertex colors with the same shader input as `"unorm8x4"`. Single-component attributes can now use `"uint8"`, `"sint8"`, `"unorm8"`, `"snorm8"`, `"uint16"`, `"sint16"`, `"unorm16"`, `"snorm16"`, and `"float16"`.

### Packed signed normalized vertex format

(`2026-12-chrome-webgpu-documentation`)

Use `"snorm10-10-10-2"` for a four-byte vertex attribute with three signed normalized 10-bit components and one signed normalized 2-bit component. The shader receives a `vec4<f32>`.

```js
const vertexBufferLayout = {
  arrayStride: 4,
  attributes: [{ shaderLocation: 0, offset: 0, format: "snorm10-10-10-2" }],
};
```

### Viewports beyond render-target bounds

(`chrome-135`)

`GPURenderPassEncoder.setViewport()` now accepts negative origins and viewports that extend beyond the render target. This viewport extends eight pixels past each edge of `colorTexture`.

```js
pass.setViewport(-8, -8, colorTexture.width + 16, colorTexture.height + 16, 0, 1);
```

## Worker buffer mapping

### Experimental synchronous buffer mapping in workers

(`chrome-145`)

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
