# Native Dawn and Emdawnwebgpu

## Native API migrations

### Dawn compute state rename

(`chrome-133`)

Use `WGPUComputeState` for the compute pipeline’s compute state. It replaces `WGPUProgrammableStageDescriptor`.

### Unused Dawn vertex buffer layouts

(`chrome-133`)

`wgpu::VertexStepMode::VertexBufferNotUsed` was removed. Mark an unused vertex buffer layout with `stepMode` set to `wgpu::VertexStepMode::Undefined` and `attributeCount` set to zero.

```cpp
wgpu::VertexBufferLayout unused{
    .stepMode = wgpu::VertexStepMode::Undefined,
    .attributeCount = 0,
};
```

### Dawn limit structures

(`chrome-135`)

Use `WGPULimits` in place of `WGPURequiredLimits` and `WGPUSupportedLimits`. Limit fields are now directly on `WGPULimits`.

### Dawn texel-copy struct renames

(`chrome-135`)

Update native copy descriptors to use the new type names.

- `WGPUImageCopyBuffer` becomes `WGPUTexelCopyBufferInfo`.
- `WGPUImageCopyTexture` becomes `WGPUTexelCopyTextureInfo`.
- `WGPUTextureDataLayout` becomes `WGPUTexelCopyBufferLayout`.

### Dawn WGSL language feature query

(`chrome-134`)

Call `instance.GetWGSLLanguageFeatures()` on a `wgpu::Instance` in place of `EnumerateWGSLLanguageFeatures()`.

### Dawn WGSL feature query return type

(`chrome-140`)

`wgpuInstanceGetWGSLLanguageFeatures()` now returns `void`. Remove checks of its former `WGPUStatus` return value.

### Dawn callback cancellation status

(`chrome-136`)

Use `CallbackCancelled` in place of `InstanceDropped` in callback status checks. Associated work such as pipeline compilation can continue after callback cancellation.

### Dawn error scope callback

(`chrome-136`)

Use `wgpu::PopErrorScopeStatus::Error` in place of `wgpu::PopErrorScopeStatus::EmptyStack`. The callback now includes an error message.

### Queue work-done callback messages

(`chrome-139`)

Update `WGPUQueueWorkDoneCallback` implementations to accept the new `message` argument alongside the status.

### Removed native texture-format features

(`chrome-145`)

Replace requests for `wgpu::FeatureName::R8UnormStorage` and
`wgpu::FeatureName::Snorm16TextureFormats` with
`wgpu::FeatureName::TextureFormatsTier1`. Tier 1 omits resolve support for
16-bit signed normalized formats.

## Bindings, limits, and adapter properties

### Dawn binding layout defaults

(`chrome-134`)

For an active binding layout, Dawn now resolves `Undefined` to `Uniform` for `wgpu::BufferBindingType`, `Filtering` for `wgpu::SamplerBindingType`, `Float` for `wgpu::TextureSampleType`, and `WriteOnly` for `wgpu::StorageTextureAccess`.

### Dawn depth texture sampler validation

(`chrome-135`)

Dawn now rejects filtering samplers used to sample depth textures. Use a non-filtering sampler for ordinary sampling or a comparison sampler for depth comparisons.

### Dawn adapter subgroup size bounds

(`chrome-135`)

In native code, read `subgroupMinSize` and `subgroupMaxSize` from `WGPUAdapterInfo`.

### Higher Dawn per-stage resource limit tiers

(`chrome-146`)

Dawn adds a tier of 16 for `maxStorageBuffersPerShaderStage` and 48 for `maxSampledTexturesPerShaderStage`. Check the adapter's limits before requesting either tier.

### Multiple Dawn devices per adapter

(`chrome-140`)

Require `wgpu::InstanceFeatureName::MultipleDevicesPerAdapter` when creating a Dawn instance so each adapter from that instance can create multiple devices.

```cpp
const auto feature = wgpu::InstanceFeatureName::MultipleDevicesPerAdapter;
wgpu::InstanceDescriptor descriptor{};
descriptor.requiredFeatureCount = 1;
descriptor.requiredFeatures = &feature;
wgpu::Instance instance = wgpu::CreateInstance(&descriptor);
```

### Dawn DRM adapter properties

(`chrome-147-148`)

On Vulkan, `wgpu::FeatureName::AdapterPropertiesDRM` lets native applications query an adapter’s Linux Direct Rendering Manager (DRM) information.

### DXGI adapter LUID

(`2026-12-chrome-webgpu-documentation`)

In native code, use `WGPUAdapterPropertiesD3D` to query the locally unique identifier (LUID) of a WebGPU adapter's underlying DXGI adapter.

## Surface configuration and presentation

### Dawn surface present-mode defaulting

(`chrome-142`)

When configuring a `wgpu::Surface`, leave its present mode at `wgpu::PresentMode::Undefined` to use the default mode.

### Dawn surface presentation errors

(`chrome-140`)

`wgpuSurfacePresent()` returns a `WGPUStatus` error when the surface has no current texture.

## Buffer mapping

### Extended usage for Dawn write-mappable buffers

(`2026-09-chrome-webgpu-release-notes`)

Enable the experimental `wgpu::FeatureName::BufferMapWriteExtendedUsages` device feature to combine `wgpu::BufferUsage::MapWrite` with any other usage except `MapRead`. On Vulkan and D3D12, this lets you write directly into GPU-usable buffers such as storage buffers.

```cpp
// device has BufferMapWriteExtendedUsages enabled.
wgpu::BufferDescriptor descriptor{};
descriptor.size = 256;
descriptor.usage = wgpu::BufferUsage::MapWrite | wgpu::BufferUsage::Storage;
wgpu::Buffer buffer = device.CreateBuffer(&descriptor);
```

## Headers, libraries, and platform requirements

### Stable core WebGPU C header

(`chrome-141`)

The upstream `webgpu.h` now defines a stable core C API. Use the header shipped by the implementation you link against so its implementation-specific declarations match the library.

### Portable WebGPU C++ bindings

(`2026-09-chrome-webgpu-release-notes`)

Use `webgpu_upstream_cpp_headers` to use `webgpu_cpp.h` with any implementation of the upstream `webgpu.h` API.

### Static monolithic Dawn library by default

(`chrome-142`)

`DAWN_BUILD_MONOLITHIC_LIBRARY` now defaults to `STATIC`, generating the `libwebgpu*` library files. Set `-DDAWN_BUILD_MONOLITHIC_LIBRARY=OFF` when configuring CMake to retain the previous behavior.

### Apple platform requirements

Dawn requires macOS 13.0 or later in `2026-09-chrome-webgpu-release-notes`.
In `chrome-134`, Dawn's minimum Apple platform versions were macOS 11 and
iOS 14, and the Metal backend required Metal 2.3 or later.

### Prebuilt Dawn binaries

(`chrome-141`)

Dawn’s GitHub Actions artifacts now include prebuilt Android static libraries, an XCFramework for Apple platforms, and the headers needed to use them.

### Nightly Dawn binaries

(`chrome-145`)

Dawn now publishes unsigned nightly binaries alongside Emdawnwebgpu in its [release downloads](https://github.com/google/dawn/releases).

## Browser builds and JavaScript interoperation

### Browser bindings and the Emscripten port

For WebAssembly builds that use `webgpu.h` in the browser, migrate from
Emscripten's unmaintained `USE_WEBGPU` bindings to `emdawnwebgpu`, which implements
the latest standardized header over the browser API. Get the package from Dawn's
releases and follow its `README.md` for build instructions (`chrome-137`).

Dawn packages include a remotely hosted `emdawnwebgpu` port, and Emscripten 4.0.10
or later includes a snapshot. Replace `-sUSE_WEBGPU` with
`--use-port=emdawnwebgpu` in the build command (`chrome-138`).

```sh
emcc --use-port=emdawnwebgpu app.c -o app.html
```

### Dawn GLFW support for Emscripten

(`chrome-138`)

Dawn’s GLFW integration now supports CMake builds targeting Emscripten, so an `emdawnwebgpu` app can share its GLFW setup across native and browser builds.

### Shared-memory builds with `emdawnwebgpu`

(`chrome-139`)

Linking `emdawnwebgpu` with `-sSHARED_MEMORY` now passes the same flag to the compiler when building the port's `webgpu.cpp`.

### External textures in Emdawnwebgpu

(`chrome-145`)

Emdawnwebgpu now supports `wgpu::ExternalTexture`. Import it from JavaScript with an `HTMLVideoElement` or `VideoFrame` as the source, such as from an `EM_ASM` block in a C or C++ application.

## Shader tooling and diagnostics

### Float16 in SPIR-V-to-WGSL conversion

(`chrome-141`)

Tint’s SPIR-V frontend now supports 16-bit floating-point types when converting SPIR-V shaders to WGSL.

### Default SPIR-V validation on Android

(`chrome-146`)

Dawn now validates SPIR-V by default on Android.

### Failure-only Dawn shader dumps

(`chrome-140`)

Enable the `dump_shaders_on_failure` device toggle on Direct3D backends to emit shader dumps on failure.

### Dawn Metal trace capture

(`chrome-135`)

Run a Dawn application with `DAWN_TRACE_FILE_BASE` set to save a `.gputrace` file that you can open in Xcode’s Metal Debugger.

```sh
DAWN_TRACE_FILE_BASE=./capture ./app
```
