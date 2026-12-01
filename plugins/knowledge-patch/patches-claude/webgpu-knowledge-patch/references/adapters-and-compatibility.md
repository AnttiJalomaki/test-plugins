# Adapters, compatibility, features, and limits

## Device lifetime and limits

### Successful device requests consume the adapter

(`chrome-140`)

After `GPUAdapter.requestDevice()` succeeds, later calls on that adapter reject their promises. Call `navigator.gpu.requestAdapter()` again before requesting another device.

### Inter-stage variable limits

`maxInterStageShaderComponents` was deprecated in `chrome-133`, with removal
targeted for Chrome 135, and was removed in `chrome-135`. Use
`maxInterStageShaderVariables` and count inter-stage variables when checking
shader interfaces against the device limit.

### Undefined values for unknown required limits

(`chrome-133`)

`requestDevice()` now ignores unknown `requiredLimits` keys whose value is `undefined`. This lets you pass through an adapter limit that may be absent.

```js
const adapter = await navigator.gpu.requestAdapter();
const device = await adapter.requestDevice({
  requiredLimits: { someLimit: adapter.limits.someLimit },
});
```

### Compatibility-mode vertex storage-buffer limit

(`chrome-146-guides`)

`maxStorageBuffersInVertexStage` limits storage-buffer bindings in vertex shaders and can be zero on compatibility devices. Check the device's limit before selecting a shader variant that uses these bindings.

```js
const canUseVertexStorage = device.limits.maxStorageBuffersInVertexStage >= 1;
```

## Compatibility selection and validation

### Experimental compatibility-mode selection

(`chrome-133`)

`requestAdapter()` now takes `featureLevel: "compatibility"` in place of `compatibilityMode`, and the experimental `GPUAdapter.featureLevel` property replaces `isCompatibilityMode`. The supported levels are `"core"` (the default) and `"compatibility"`. Enable Unsafe WebGPU Support at `chrome://flags/#enable-unsafe-webgpu` to use compatibility mode in this release.

```js
const adapter = await navigator.gpu.requestAdapter({
  featureLevel: "compatibility",
});
if (adapter?.featureLevel === "compatibility") {
  const device = await adapter.requestDevice();
}
```

### Device feature for compatibility restrictions

(`chrome-136`)

With Unsafe WebGPU Support enabled, `"core-features-and-limits"` on the device lifts compatibility-mode feature and limit restrictions. A compatibility request can return a core-defaulting adapter, which enables the feature on every device. A compatibility-defaulting adapter can enable it on request if it advertises support.

The experimental `GPUAdapter.featureLevel` and `GPUAdapter.isCompatibilityMode` properties were removed. Request core capabilities when the adapter supports them and check the resulting device to determine which validation rules apply.

```js
async function requestDeviceWithOptionalCore(adapter) {
  const requiredFeatures = [];
  if (adapter.features.has("core-features-and-limits")) {
    requiredFeatures.push("core-features-and-limits");
  }
  const device = await adapter.requestDevice({ requiredFeatures });
  return {
    device,
    usesCoreFeaturesAndLimits: device.features.has("core-features-and-limits"),
  };
}
```

### Core feature availability

(`chrome-139`)

Core adapters and devices now expose `"core-features-and-limits"` in their `features` sets with the default browser configuration.

### Compatibility applications on core-only browsers

(`gpuweb-compatibility-mode`)

Applications that stay within the compatibility subset run unchanged in browsers that implement only core WebGPU. Run tests that expect compatibility-specific validation errors on a device with compatibility restrictions active.

## Compatibility availability on Android and the web

### Android compatibility mode with one flag

(`chrome-135`)

On Android, `chrome://flags/#enable-unsafe-webgpu` now enables all capabilities required for experimental compatibility mode. Compatibility mode can use the OpenGL ES backend on devices without Vulkan support.

### Compatibility-mode origin trial

(`chrome-139`)

Enable Experimental Web Platform Features at `chrome://flags/#enable-experimental-web-platform-features` for local testing. To enable compatibility mode for visitors, enroll your origin in the trial, which was scheduled to end in Chrome 145 on April 21, 2026.

### Android OpenGL ES 3.1 compatibility mode

(`chrome-146`)

OpenGL ES 3.1 is now a supported backend for WebGPU compatibility mode on Android in the default browser configuration.

## Adapter information

### Fallback adapter status

`GPUAdapter.isFallbackAdapter` was deprecated in `chrome-138` and removed in
`chrome-140`. Read `adapter.info.isFallbackAdapter` on a `GPUAdapter` or
`device.adapterInfo.isFallbackAdapter` when you only have a `GPUDevice`.
In `chrome-136`, that value was always `false` because fallback adapter support
had yet to ship.

### Experimental adapter power preference

(`chrome-137`)

With WebGPU Developer Features enabled at `chrome://flags/#enable-webgpu-developer-features`, `GPUAdapterInfo.powerPreference` can report `"low-power"` or `"high-performance"` depending on the adapter request. Read it through `adapter.info.powerPreference` or `device.adapterInfo.powerPreference`.

### GPU architecture strings

(`chrome-138`)

`GPUAdapterInfo.architecture` can now return `"blackwell"` or `"rdna4"` for GPUs in those families.
