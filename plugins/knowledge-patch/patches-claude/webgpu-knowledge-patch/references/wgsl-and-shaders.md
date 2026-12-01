# WGSL language and shaders

## Subgroups and uniformity

### Experimental subgroup feature migration

(`chrome-133`)

Request `"subgroups"` for experimental subgroup support. `"chromium-experimental-subgroups"` and `"chromium-experimental-subgroup-uniform-control-flow"` were removed, and `"subgroups-f16"` was deprecated. To use `f16` values in subgroup operations, request both `"subgroups"` and `"shader-f16"` in `requiredFeatures`.

### Stable WGSL subgroups

(`chrome-134`)

Subgroups are now stable, and `adapter.info.subgroupMinSize` and `adapter.info.subgroupMaxSize` give the size bounds for an adapter that exposes `"subgroups"`. In compute and fragment shaders, `enable subgroups;` makes collective operations and the `subgroup_invocation_id` and `subgroup_size` built-ins available.

```wgsl
enable subgroups;

@group(0) @binding(0) var<storage, read_write> products: array<u32>;

@compute @workgroup_size(32)
fn main(@builtin(local_invocation_index) index: u32,
        @builtin(subgroup_invocation_id) lane: u32) {
  products[index] = subgroupExclusiveMul(lane + 1u);
}
```

### WGSL subgroup ID and count

(`chrome-144`)

In compute shaders, `@builtin(subgroup_id)` identifies the invocation’s subgroup within its workgroup, and `@builtin(num_subgroups)` gives the workgroup’s subgroup count. For fixed-width subgroup slots, use `subgroup_id * subgroup_size + subgroup_invocation_id` and allow for gaps when a subgroup is partially filled.

```js
if (!navigator.gpu?.wgslLanguageFeatures.has("subgroup_id")) {
  throw new Error("WGSL subgroup ID and count unavailable");
}
const adapter = await navigator.gpu.requestAdapter();
if (!adapter?.features.has("subgroups")) {
  throw new Error("Subgroups unavailable");
}
const device = await adapter.requestDevice({ requiredFeatures: ["subgroups"] });

const module = device.createShaderModule({ code: `
  enable subgroups;
  requires subgroup_id;

  @group(0) @binding(0) var<storage, read_write> groups: array<vec2u, 64>;

  @compute @workgroup_size(64)
  fn main(@builtin(local_invocation_index) i: u32,
          @builtin(subgroup_id) id: u32,
          @builtin(num_subgroups) count: u32) {
    groups[i] = vec2u(id, count);
  }
` });
```

### WGSL subgroup uniformity

(`chrome-145`)

With `subgroup_uniformity`, WGSL checks uniform control flow for subgroup and quad built-ins at subgroup scope. Check `navigator.gpu.wgslLanguageFeatures.has("subgroup_uniformity")` before using subgroup-uniform conditions, such as a branch on `subgroup_id`, to guard these calls.

```wgsl
enable subgroups;
requires subgroup_id;

@group(0) @binding(0) var<storage, read_write> elected: atomic<u32>;

@compute @workgroup_size(64)
fn main(@builtin(subgroup_id) id: u32) {
  if (id == 0u) {
    if (subgroupElect()) {
      atomicAdd(&elected, 1u);
    }
  }
}
```

### Implicit subgroup enablement

(`2026-09-chrome-webgpu-release-notes`)

`enable subgroup_size_control;` now also enables `subgroups` in WGSL.

## Memory layout and typed views

### WGSL member alignment validation

(`chrome-133`)

WGSL now rejects an explicit `@align(n)` that is smaller than the struct member’s required alignment. For a `vec4f` member, `@align(16)` satisfies the alignment requirement.

```wgsl
struct Params {
  @align(16) value: vec4f,
}
```

### Standard layout for uniform buffers

(`chrome-144`)

With `uniform_buffer_standard_layout`, uniform buffers follow the same layout constraints as storage buffers, including natural array strides and nested-struct member offsets. Check `navigator.gpu.wgslLanguageFeatures.has("uniform_buffer_standard_layout")` and declare the requirement in shaders that depend on this layout.

```wgsl
requires uniform_buffer_standard_layout;

struct Inner {
  value: f32,
}

struct Uniforms {
  inner: Inner,            // Byte offset 0.
  scale: f32,              // Byte offset 4.
  weights: array<f32, 2>,  // Byte offset 8, stride 4.
}

@group(0) @binding(0) var<uniform> u: Uniforms;

@fragment
fn main() -> @location(0) vec4f {
  return vec4f(u.inner.value, u.scale, u.weights[0], u.weights[1]);
}
```

### WGSL buffer views

(`2026-09-chrome-webgpu-release-notes`)

Check `navigator.gpu.wgslLanguageFeatures.has("buffer_view")` and declare `requires buffer_view;` to reinterpret uniform, storage, or workgroup memory. `bufferView<T>()` returns a typed pointer at a byte offset, `bufferArrayView<array<T>>()` bounds an array view by an explicit element count, and `bufferLength()` returns the size in bytes.

```wgsl
requires buffer_view;

// Bind at least 12 bytes at group 0, binding 0.
@group(0) @binding(0) var<storage> data: buffer;

@fragment
fn main() -> @location(0) vec4f {
  let first = *bufferView<f32>(&data, 0);
  let rest = bufferArrayView<array<f32>>(&data, 4, 2);
  return vec4f(first, (*rest)[0], (*rest)[1], 1.0);
}
```

### Uniform loads from workgroup atomics

(`chrome-137`)

WGSL's `workgroupUniformLoad()` now accepts a pointer to an atomic in workgroup memory. It loads the value atomically and returns the same value to every invocation in the workgroup.

```wgsl
@group(0) @binding(0) var<storage, read_write> result: array<u32, 4>;
var<workgroup> counter: atomic<u32>;

@compute @workgroup_size(4)
fn main(@builtin(local_invocation_index) index: u32) {
  if (index == 0u) {
    atomicStore(&counter, 42u);
  }
  result[index] = workgroupUniformLoad(&counter);
}
```

## Immediate data and encoder state

### WGSL immediates

(`chrome-149-150`)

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

### WGSL immediate declarations

(`chrome-149-150-guide`)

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

### Explicit immediate layouts

(`chrome-149-150-guide`)

Set `immediateSize` on an explicit pipeline layout to cover the full WGSL size, including padding. It defaults to zero and is capped by `device.limits.maxImmediateSize`, whose default is 64 bytes. All shader stages share one byte range, so size it for the largest immediate declaration used by the pipeline.

```js
// Params takes 32 bytes, with scale at byte 0 and color at byte 16.
const layout = device.createPipelineLayout({ bindGroupLayouts: [], immediateSize: 32 });
```

### Partial writes and draw validation

(`chrome-149-150-guide`)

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

### Immediate state in render bundles

Call `setImmediates()` on the bundle encoder to supply the bundle's own values.
Both pass and bundle encoders copy the supplied bytes at encoding time.
`executeBundles()` clears the render pass's immediate slots, so set the required
values again before the next direct draw (`chrome-149-150-guide`).

Each render bundle starts execution with all immediate slots unset, even when
several bundles run in the same `executeBundles()` call. You can call
`setImmediates()` on a bundle encoder before `setPipeline()`
(`gpuweb-immediate-data`).

## Shader inputs and outputs

### WGSL linear indexing

(`chrome-147-148`)

Check `navigator.gpu.wgslLanguageFeatures.has("linear_indexing")` before declaring `requires linear_indexing;` in WGSL. The extension adds two `u32` compute inputs that flatten the dispatch grid with X varying fastest: `global_invocation_index` for each invocation and `workgroup_index` shared by all invocations in a workgroup.

```wgsl
requires linear_indexing;

@group(0) @binding(0) var<storage, read_write> workgroupForInvocation: array<u32>;

@compute @workgroup_size(4, 2)
fn main(@builtin(global_invocation_index) invocation: u32,
        @builtin(workgroup_index) workgroupIndex: u32) {
  workgroupForInvocation[invocation] = workgroupIndex;
}
```

### WGSL primitive index

(`chrome-142`)

Request the adapter's `"primitive-index"` feature and declare `enable primitive_index;` in WGSL to read `@builtin(primitive_index)` as a `u32` fragment input. The index starts at zero, advances once per primitive, and resets for each drawn instance.

```js
const adapter = await navigator.gpu.requestAdapter();
if (!adapter?.features.has("primitive-index")) {
  throw new Error("Primitive index unavailable");
}
const device = await adapter.requestDevice({ requiredFeatures: ["primitive-index"] });
const fragmentModule = device.createShaderModule({ code: `
  enable primitive_index;

  @fragment
  fn main(@builtin(primitive_index) index: u32) -> @location(0) vec4f {
    if (index == 1u) {
      return vec4f(1, 0, 0, 1);
    }
    return vec4f(0, 0, 1, 1);
  }
` });
```

### WGSL conservative fragment depth

(`2026-12-chrome-webgpu-documentation`)

Check `navigator.gpu.wgslLanguageFeatures.has("fragment_depth")` and declare `requires fragment_depth;`. Use `@builtin(frag_depth, less)` or `@builtin(frag_depth, greater)` to constrain the output relative to the rasterizer's interpolated depth and allow early depth testing.

```wgsl
requires fragment_depth;

@fragment
fn main() -> @builtin(frag_depth, less) f32 {
  return 0.0f;
}
```

### WGSL swizzle assignment

(`2026-09-chrome-webgpu-release-notes`)

Check `navigator.gpu.wgslLanguageFeatures.has("swizzle_assignment")` and declare `requires swizzle_assignment;` to assign several components of a mutable vector in one statement.

```wgsl
requires swizzle_assignment;

@fragment
fn main() -> @location(0) vec4f {
  var color = vec4f(0.0, 0.0, 0.0, 1.0);
  color.rb = vec2f(1.0, 0.5);
  return color;
}
```

## Textures and samplers in shaders

### Explicit-level sampling of 1D textures

(`chrome-140`)

WGSL's `textureSampleLevel()` now accepts a `texture_1d<f32>` with a scalar coordinate and an explicit mip level. This lets vertex shaders sample 1D textures with a sampler.

```wgsl
@group(0) @binding(0) var tex: texture_1d<f32>;
@group(0) @binding(1) var texSampler: sampler;

@vertex
fn main(@location(0) coord: f32) -> @builtin(position) vec4f {
  let height = textureSampleLevel(tex, texSampler, coord, 0.0).r;
  return vec4f(coord * 2.0 - 1.0, height, 0.0, 1.0);
}
```

### WGSL texture and sampler `let` bindings

(`chrome-146`)

The WGSL language feature `texture_and_sampler_let` allows function-local `let` bindings for textures and samplers. Check `navigator.gpu.wgslLanguageFeatures.has("texture_and_sampler_let")` before using it.

```wgsl
@group(0) @binding(0) var tex: texture_2d<f32>;
@group(0) @binding(1) var texSampler: sampler;

@fragment
fn main(@location(0) uv: vec2f) -> @location(0) vec4f {
  let image = tex;
  let filter = texSampler;
  return textureSample(image, filter, uv);
}
```

### Texture format tier 1 detection in WGSL

(`2026-09-chrome-webgpu-release-notes`)

`navigator.gpu.wgslLanguageFeatures.has("texture_formats_tier1")` now reports support for the WGSL extension. Use the underscore spelling for this check.
