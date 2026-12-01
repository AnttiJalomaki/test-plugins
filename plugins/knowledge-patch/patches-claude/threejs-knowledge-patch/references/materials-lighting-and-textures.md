# Materials, Lighting, and Textures

## Material APIs and appearance

### Bump maps and UV scale

(r158) `bumpScale` is independent of texture-coordinate scale in world space. Retune it where an older scene depended on UV scale for its apparent bump strength. [#26899](https://github.com/mrdoob/three.js/pull/26899)

### Bump maps in wireframe rendering

(r185) The renderers skip bump mapping when drawing a wireframe. Use a filled material to preview its bump map. [#33777](https://github.com/mrdoob/three.js/pull/33777)

### Clearcoat under rectangular area lights

(r183) `MeshPhysicalMaterial` now includes the clearcoat response to `RectAreaLight`.

### Color from a Kelvin temperature

(r184) The `ColorUtils` addon provides `setKelvin()` to set a color from a temperature in kelvins. [#33381](https://github.com/mrdoob/three.js/pull/33381)

### Compute integrated into NodeMaterial

(r175) `NodeMaterial` can integrate a `compute()` operation into the material's rendering path. This lets a material use a compute step to prepare data it needs for rendering.

### Emissive nodes on more materials

(2026-10-three-release-notes) Lambert, Phong, and Toon node materials accept `material.emissiveNode` for a custom TSL emissive term.

### Environment lighting for Lambert and Phong materials

(r183) `MeshLambertMaterial` and `MeshPhongMaterial` now respond to image-based lighting from `scene.environment`. An existing scene environment can change the appearance of these materials.

### Flat shading when normals are absent

(r183) WebGL rendering and TSL normal nodes fall back to flat shading for geometry without a `normal` attribute. Supply vertex normals when the surface should look smooth.

### Iridescence thickness bounds

(2026-10-three-release-notes) Set the minimum and maximum iridescence thickness separately on `MeshPhysicalMaterial`. The array-valued `iridescenceThicknessRange` property is deprecated.

### Line2NodeMaterial migrations

(r179) `Line2NodeMaterial.lineWidth` was removed. Drop references to the unused property when upgrading.

(r183) Replace `useColor` with `vertexColors`, as in `new Line2NodeMaterial({ vertexColors: true })`.

### Material JSON deserialization

(r185) For a standalone material, use `Material.fromJSON(material.toJSON())` to restore it from its JSON representation. `MaterialLoader` adds `registerMaterial()` for registering material types with the JSON loader.

### Material override control and copying

(r175) Set `material.allowOverride = false` on an object's material to keep that material active when `scene.overrideMaterial` is set.

(r182) `Material.copy()` preserves `allowOverride`. Copies of materials with `allowOverride = false` retain their protection from `scene.overrideMaterial`.

### MeshGouraudMaterial deprecation and replacement

(r173) The `MeshGouraudMaterial` addon is deprecated.

(r173) Use `MeshLambertMaterial` in place of `MeshGouraudMaterial`.

### MeshNormalNodeMaterial color space

(r174) `MeshNormalNodeMaterial` converts packed normals into the working color space. Include this conversion when comparing its output with values packed in a custom shader.

### MeshPostProcessingMaterial removal

(r183) Update materials that import or extend `MeshPostProcessingMaterial`, which was removed in r183. [r183](https://github.com/mrdoob/three.js/wiki/Migration-Guide#182--183)

### Multiply and subtractive material blending

(r178) Set `material.premultipliedAlpha = true` when using `MultiplyBlending` or `SubtractiveBlending`. [r178](https://github.com/mrdoob/three.js/wiki/Migration-Guide#177--178)

### NodeMaterial fragment masks

(r177) Set `material.maskNode` to a boolean TSL expression. Fragments for which the expression is false are discarded.

```js
import { MeshBasicNodeMaterial } from 'three/webgpu';
import { uv } from 'three/tsl';

const material = new MeshBasicNodeMaterial();
material.maskNode = uv().x.lessThan(0.5);
```

### NodeMaterial premultiplied alpha

(r178) `NodeMaterial` now applies `material.premultipliedAlpha` to its shader output.

### NodeMaterial vertex setup

(r177) `NodeMaterial` now calls the `setupVertex()` hook even when the material has a custom `vertexNode`.

### Normal-map unpacking

(r182) `NormalMapNode` adds basic support for unpacking encoded normal-map data in TSL.

### PBR appearance changes

(r182) Shading changes for intermediate metalness in `MeshStandardMaterial` and for sheen and blended iridescence in `MeshPhysicalMaterial`. Existing assets can render differently with the same material settings.

### PointsNodeMaterial replaces InstancedPointsNodeMaterial

(r173) Use `PointsNodeMaterial` where WebGPU code previously used `InstancedPointsNodeMaterial`.

### SpriteNodeMaterial transparency and size attenuation

(r174) `SpriteNodeMaterial.transparent` defaults to `true`. Set `transparent: false` when a sprite should use opaque rendering.

(r180) `SpriteNodeMaterial` now applies `sizeAttenuation` only with perspective cameras.

### Wireframe matcap materials

(r181) Create a matcap material with `new MeshMatcapMaterial({ wireframe: true })` to draw it as a wireframe.

### Working color-space conversion names

(r177) Replace `ColorManagement.fromWorkingColorSpace()` with `workingToColorSpace()` and `ColorManagement.toWorkingColorSpace()` with `colorSpaceToWorking()`. [r177](https://github.com/mrdoob/three.js/wiki/Migration-Guide#176--177)

## Lighting and environment maps

### Clustered lighting

(r185) The `ClusteredLighting` addon provides Forward+ clustered lighting for `WebGPURenderer`. Update code using the removed `TiledLighting` addon. Point lights that cast shadows continue through the material lighting path.

(2026-10-three-release-notes) `ClusteredLighting` supports spot lights and can run on the WebGL2 fallback backend.

### Custom spot-light attenuation

(r177) Set `spotLight.attenuationNode` to control how a spot light's intensity falls off with distance in the node renderer.

### Diffuse light baking

(2026-10-three-release-notes) The `LightMapper` addon bakes diffuse lighting using light probes or VXGI.

### Dynamic lighting addon

(docs) The lighting addons expose `DynamicLighting`, with `DynamicLightsNode` and `dynamicLights` available for TSL graphs. [DynamicLighting](https://threejs.org/docs/pages/DynamicLighting.html) · [DynamicLightsNode](https://threejs.org/docs/pages/DynamicLightsNode.html) · [dynamicLights](https://threejs.org/docs/pages/TSL.html#dynamicLights)

### Environment rotation

(r174) `WebGPURenderer` honors `scene.environmentRotation`, so rotating the environment can change image-based lighting without moving scene objects.

(r184) Background and environment-map rotations follow the same convention as object rotations. Recheck rotation values and any compensating transforms in existing scenes. [#33077](https://github.com/mrdoob/three.js/pull/33077) · [#33232](https://github.com/mrdoob/three.js/pull/33232)

### Float cube targets for light probes

(r179) `LightProbeGenerator.fromCubeRenderTarget()` accepts cube render targets with `FloatType` textures.

### Hemisphere lighting in world space

(r177) `HemisphereLightNode` evaluates the surface normal in world space. Rotating the camera leaves the hemisphere's sky-to-ground lighting aligned with the scene. [#31074](https://github.com/mrdoob/three.js/pull/31074)

### IES profiles and intensity

(r185) Replace `light.iesMap` on an existing `IESSpotLight` to change the light's photometric profile at runtime. [#33502](https://github.com/mrdoob/three.js/pull/33502)

(2026-10-three-release-notes) `IESLoader` and `IESSpotLight` support 2D and symmetric profiles. Photometric factors now scale candela values linearly, so recheck intensities tuned against earlier releases.

### Importance-sampled environment lighting

(docs) The TSL addons include `ImportanceSampledEnvironment` for importance sampling from an environment map and `EnvMapCDFGenerator` for generating the map's sampling distribution. [ImportanceSampledEnvironment](https://threejs.org/docs/pages/ImportanceSampledEnvironment.html) · [EnvMapCDFGenerator](https://threejs.org/docs/pages/EnvMapCDFGenerator.html)

### Light probe grids

(r184) Use `LightProbeGrid` for diffuse indirect lighting that varies with position. Objects in different parts of the grid can receive different indirect light.

(r185) `LightProbeGrid.bake()` accepts an indirect-bounces option to include additional diffuse light bounces in the probe bake.

(r186) In WebGL applications, update imports and references from `LightProbeGrid` to `LightProbeGridWebGL` and from `LightProbeGridHelper` to `LightProbeGridHelperWebGL`. [#33911](https://github.com/mrdoob/three.js/pull/33911)

(2026-10-three-release-notes) `LightProbeGrid` places probes at cell centers. Where multiple grids contain a fragment, the renderer samples the last matching grid.

### PBR lighting changes

(r181) Both renderers now apply multi-scattering energy compensation to direct lighting and change how they mix rough reflections from environment maps. Existing PBR materials can render differently with the same material and lighting settings.

### PMREM capture, initialization, layout, and RoomEnvironment

(r174) Pass `size` and `position` in the fifth argument to `PMREMGenerator.fromScene()` to control the cubemap face size and the point from which the scene is captured.

```js
import { Vector3 } from 'three';

const envMap = pmremGenerator.fromScene(scene, 0, 0.1, 100, {
  size: 512,
  position: new Vector3(0, 2, 0),
});
```

(r185) Await `renderer.init()` before using the WebGPU `PMREMGenerator` to generate an environment map.

(2026-10-three-release-notes) The WebGPU `PMREMGenerator` stores its result in cube render targets. Update custom environment sampling code that expects the packed CubeUV atlas.

(r183) The updated scene position of `RoomEnvironment` changes the lighting from PMREM maps generated from it. Check existing scenes after regenerating their environment maps.

### Projector lights in WebGPURenderer

(r177) Use `ProjectorLight` to project a texture onto surfaces when rendering with `WebGPURenderer`.

### Sky clouds, orientation, and color

(r183) `Sky` and `SkyMesh` support procedural clouds.

(r183 and r186) `Sky` and `SkyMesh` assume +Y up in r186, so remove writes to their former `up` uniform. The r183 removal of legacy gamma correction also changes their color, and matching the earlier look requires color correction outside the sky effect. [#32677](https://github.com/mrdoob/three.js/pull/32677) · [r186](https://github.com/mrdoob/three.js/wiki/Migration-Guide#185--186)

### SkyMesh type flag

(r182) Use `object.isSkyMesh` to identify a `SkyMesh`. The `isSky` flag is deprecated.

### Spot-light shadow aspect ratio

(r177) Set `spotLight.shadow.aspect` to adjust the aspect ratio of the light's shadow projection.

### Volumetric lighting in WebGPURenderer

(r174) `WebGPURenderer` supports volumetric lighting for illuminated volumes.

### WebGPU lighting switch

(r185) Set `renderer.lighting.enabled = false` to disable lighting in `WebGPURenderer`.

## Shadows

### Alpha-to-coverage shadows in WebGL

(r176) `WebGLRenderer` now accounts for `material.alphaToCoverage` in the shadow pass for alpha-cutout materials.

### Custom shadow nodes

(r183) Use `light.shadow.biasNode` for a TSL shadow bias and `material.maskShadowNode` to control which fragments cast shadows. Set `material.shadowPositionNode` explicitly when custom vertex positioning needs to apply in the shadow pass.

### Dynamic WebGPU shadow-map types

(r181) Change `renderer.shadowMap.type` on an existing renderer to switch shadow-map algorithms at runtime.

### PCF shadow filtering and migration

(r182) PCF shadow filtering uses Vogel disk sampling with interleaved gradient noise. Existing scenes using PCF can show a different shadow edge pattern after upgrading.

(r182 and r186) Set `renderer.shadowMap.type = PCFShadowMap` to keep soft PCF shadows. `PCFSoftShadowMap` was deprecated for `WebGLRenderer` in r182 and removed for `WebGPURenderer` in r186. [r182](https://github.com/mrdoob/three.js/wiki/Migration-Guide#181--182) · [#33987](https://github.com/mrdoob/three.js/pull/33987)

### Reversed depth with cascaded shadows

(r185) `CSMShadowNode` supports reversed-depth rendering.

### Shadow camera layers

(r176) The shadow pass uses the shadow camera's layers when they are configured. Otherwise, it inherits the render camera's layers.

### Tiled shadows

(docs) The TSL addons provide `TileShadowNode` and `TileShadowNodeHelper` for tiled shadows. [TileShadowNode](https://threejs.org/docs/pages/TileShadowNode.html) · [TileShadowNodeHelper](https://threejs.org/docs/pages/TileShadowNodeHelper.html)

(2026-10-three-release-notes) `TileShadowNode` accepts a `depthType` option for its depth-only target, supports reversed depth, and honors shadow camera layers.

### Transmissive shadow maps

(r183) Use `renderer.shadowMap.transmitted` to enable transmissive shadow maps in `WebGPURenderer`.

### WebGPU shadow bias

(r183) Recheck WebGPU shadow bias values after upgrading. Reduce or remove compensating bias if the new shadow calculation no longer needs it to avoid shadow acne. [r183](https://github.com/mrdoob/three.js/wiki/Migration-Guide#182--183)

## Texture sources, formats, and uploads

### Compressed textures in WebGPU

(2026-10-three-release-notes) `WebGPURenderer` accepts `CompressedCubeTexture` and uncompressed data supplied through compressed texture objects. A `CompressedTexture` constructed without mipmaps now starts with an empty `mipmaps` array.

### Cubemap depth textures

(docs) `CubeDepthTexture` provides a cubemap texture for depth data. [CubeDepthTexture](https://threejs.org/docs/pages/CubeDepthTexture.html)

### EAC-compressed textures

(r182) Both renderers expand support for EAC formats, including single- and dual-channel compressed texture data.

### External GPU textures

(r180) `ExternalTexture` can wrap an existing `GPUTexture` for use with `WebGPURenderer`. It also supports `copy()` and `clone()`.

### HTML textures

(r184) Use `HTMLTexture` to use an HTML element as a texture source in a 3D scene.

(r185) `HTMLTexture` handles the newer WICG HTML-in-Canvas API signatures.

### ImageUtils encoding

(r173) When `ImageUtils.getDataURL(image)` encodes an image, it uses `image/png` even for large images that previously triggered JPEG encoding.

(r175) Pass a MIME type as the second argument to `ImageUtils.getDataURL()` to select the format when it encodes an image.

```js
const jpegURL = ImageUtils.getDataURL(canvas, 'image/jpeg');
```

### Legacy texture formats removed

(r176) `LuminanceFormat` and `LuminanceAlphaFormat` were removed. Update texture creation and any shader reads that depend on the legacy channel layout.

### Manual WebGPU mipmaps

(r180) `WebGPURenderer` accepts manually supplied mipmaps for both regular and cube textures.

### Mipmap generation and automatic updates

(r170) `Texture.generateMipmaps = true` generates mipmaps regardless of the texture's filter settings. Set `generateMipmaps = false` for textures that should skip mipmap generation. [r170](https://github.com/mrdoob/three.js/wiki/Migration-Guide#169--170)

(2026-10-three-release-notes) Set `texture.mipmapsAutoUpdate = false` when you manage mipmap updates yourself.

### Normalized 16-bit textures

(r184) The renderers support the normalized 16-bit formats covered by `EXT_texture_norm16`. `KTX2Loader` can load unsigned normalized RGBA textures with 16 bits per channel.

### Partial texture updates

(r177) Use a texture's `updateRanges` to identify the portions of its data that need uploading after a change.

### Premultiplied texture uploads in WebGPU

(r177) The WebGPU backend now honors `texture.premultiplyAlpha` when uploading textures.

### StorageTexture mipmaps

(r181) `StorageTexture` supports manually created mip levels, so a compute workflow can supply its own mip chain for a texture it writes.

### Texture dimensions

(r177) Read a texture's dimensions through its `width`, `height`, and `depth` properties.

### Texture source class

(r186) Replace imports and instantiations of `Source` with `TextureSource`. [#34202](https://github.com/mrdoob/three.js/pull/34202)

### Unfilterable float32 storage textures

(r184) `WebGPURenderer` supports float32 `StorageTexture` use without float32 filtering. Use texel loads when reading from an unfilterable texture.

### WebCodecs video textures

(r173) Use `VideoFrameTexture` to render WebCodecs `VideoFrame` objects. `isVideoFrameTexture` identifies this texture type.

### WebGPU storage textures

(r178) Use `Storage3DTexture` for a writable volume texture or `StorageArrayTexture` for writable texture-array layers.

### WebGPU texture support

(r185) `WebGPURenderer` can render into texture array layers and supports all BPTC compressed formats.
