# Migrations and deprecations

## Renderer initialization and output APIs

### Cube render targets in WebGPURenderer (r183)

Replace `WebGLCubeRenderTarget` with `CubeRenderTarget` in cube passes rendered by `WebGPURenderer`. Support for the WebGL target was removed.

### WebGL reversed-depth option and shader defines

**r175.** `WebGLRenderer` now honors the `reverseDepthBuffer: true` constructor option.

**r179–r180.** Use `reversedDepthBuffer` in the `WebGLRenderer` constructor in r179 and later. From r180, test `USE_REVERSED_DEPTH_BUFFER` and `USE_LOGARITHMIC_DEPTH_BUFFER` in custom GLSL in place of `USE_REVERSEDEPTHBUF` and `USE_LOGDEPTHBUF`. [r179](https://github.com/mrdoob/three.js/wiki/Migration-Guide#178--179) · [r180](https://github.com/mrdoob/three.js/wiki/Migration-Guide#179--180)

### WebGPU initialization and synchronous rendering APIs

**r181.** `renderAsync()` and `computeAsync()` are deprecated, and `waitForGPU()` was removed. Await renderer initialization once and then use `render()` or `compute()`.

```js
await renderer.init();
renderer.render(scene, camera);
```

**r181.** Replace `clearAsync()`, `initTextureAsync()`, and `hasFeatureAsync()` with `clear()`, `initTexture()`, and `hasFeature()` after the renderer initializes. `renderer.setAnimationLoop()` handles initialization before running its callback.

### WebGPU output buffer options and getters

**r173.** Use `colorBufferType` to choose the intermediate color buffer type and `outputType` to choose the WebGPU backend's canvas output type.

```js
import { HalfFloatType, UnsignedByteType, WebGPURenderer } from 'three/webgpu';

const renderer = new WebGPURenderer({
  colorBufferType: HalfFloatType,
  outputType: UnsignedByteType,
});
```

**r182.** In the `WebGPURenderer` constructor, replace the `colorBufferType` option with `outputBufferType`. [r182](https://github.com/mrdoob/three.js/wiki/Migration-Guide#181--182)

**r182.** Replace `renderer.getColorBufferType()` with `renderer.getOutputBufferType()`.

## Materials and lighting APIs

### Iridescence thickness bounds (2026-10-three-release-notes)

Set the minimum and maximum iridescence thickness separately on `MeshPhysicalMaterial`. The array-valued `iridescenceThicknessRange` property is deprecated.

### LightProbe deserialization (r182)

`LightProbe.fromJSON()` was removed. Use `ObjectLoader.parse()` to restore a serialized light probe.

### Line2NodeMaterial property removal (r179)

`Line2NodeMaterial.lineWidth` was removed. Drop references to the unused property when upgrading.

### Line2NodeMaterial vertex colors (r183)

Replace `useColor` with `vertexColors`, as in `new Line2NodeMaterial({ vertexColors: true })`.

### MeshGouraudMaterial deprecation and replacement

**r173.** The `MeshGouraudMaterial` addon is deprecated.

**r173.** Use `MeshLambertMaterial` in place of `MeshGouraudMaterial`.

### MeshPostProcessingMaterial removal (r183)

Update materials that import or extend `MeshPostProcessingMaterial`, which was removed in r183. [r183](https://github.com/mrdoob/three.js/wiki/Migration-Guide#182--183)

### PointsNodeMaterial replaces InstancedPointsNodeMaterial (r173)

Use `PointsNodeMaterial` where WebGPU code previously used `InstancedPointsNodeMaterial`.

### Soft PCF shadows (r182 and r186)

Set `renderer.shadowMap.type = PCFShadowMap` to keep soft PCF shadows. `PCFSoftShadowMap` was deprecated for `WebGLRenderer` in r182 and removed for `WebGPURenderer` in r186. [r182](https://github.com/mrdoob/three.js/wiki/Migration-Guide#181--182) · [#33987](https://github.com/mrdoob/three.js/pull/33987)

## TSL names, imports, and shader migrations

### Explicit tangent attributes (r182)

TSL no longer generates missing vertex tangents automatically. Supply the geometry's `tangent` attribute when a node requires it, or call `geometry.computeTangents()` on indexed geometry with positions, normals, and UVs.

### GeometricContext in custom WebGL shaders (r157)

Update shaders that reuse three.js lighting chunks or patch them with `onBeforeCompile()` to remove references to the deleted `GeometricContext` struct. [#26805](https://github.com/mrdoob/three.js/pull/26805)

### Interleaved gradient noise import (r181)

Update imports of the TSL interleaved gradient noise helper to use `PostProcessingUtils`.

### Inverse view transforms in WebGL shaders (r185)

Replace deprecated `inverseTransformDirection()` calls with `transformNormalByInverseViewMatrix()` for normals and `transformDirectionByInverseViewMatrix()` for direction vectors. [#33351](https://github.com/mrdoob/three.js/pull/33351)

### NodeBuilder observer rename (r173)

Update custom node code that accesses `builder.monitor` to use `builder.observer`.

### Normal packing in TSL (r185)

Replace `directionToColor()` with `packNormalToRGB()` and `colorToDirection()` with `unpackRGBToNormal()`. [#33715](https://github.com/mrdoob/three.js/pull/33715)

### Pixel-buffer-backed TSL storage (r171)

Use `storage(attribute, type, count).setPBO(true)` in place of the deprecated `storageObject()` helper. [r171](https://github.com/mrdoob/three.js/wiki/Migration-Guide#170--171)

### Projection depth helper rename (2026-10-three-release-notes)

Replace TSL calls to `getProjectionDepth()` with `projectionDepth()`.

### TSL alpha conversion and premultiplication rename

**r177.** Use `premult()` to multiply color channels by alpha and `unpremult()` to recover straight-alpha colors.

**r178.** Replace `premult(color)` with `premultiplyAlpha(color)`.

### TSL API migrations (r182)

Replace `DFGApprox` with `DFGLUT`. Use `Node` instances directly in TSL expressions and remove `nodeObject()` calls that wrap them.

### TSL fog factors (r172)

Replace `rangeFog(color, near, far)` with `fog(color, rangeFogFactor(near, far))` and `densityFog(color, density)` with `fog(color, densityFogFactor(density))`. [r172](https://github.com/mrdoob/three.js/wiki/Migration-Guide#171--172)

### TSL full-turn constant (r181)

Replace imports and uses of `PI2` with `TWO_PI`, as in `import { TWO_PI } from 'three/tsl';`.

### TSL node names (r179)

Replace affected TSL `node.label('name')` calls with `node.setName('name')`.

### TSL removed exports and back-side direction rename

**r175.** The TSL `modInt()` helper is deprecated.

**r185.** Remove uses of the TSL `string`, `arrayBuffer`, and `modInt` exports. Replace `directionToFaceDirection` with `negateOnBackSide`.

### TSL scene and scriptable nodes (r183)

Use TSL scene functions where custom code used `SceneNode` directly. The `scriptable` node and the `ScriptableNodeResources` export were removed.

### TSL texture coordinate migrations (r178)

Replace `TriplanarTexturesNode` with `triplanarTextures()` and `EquirectUVNode` with `equirectUV()`. Use the `matcapUV` constant in place of `MatcapUVNode`.

### TSL transformed names (r178)

The affected `transformed*` TSL identifiers drop the `transformed` prefix. Update imports and references to their unprefixed names.

### TSL varying and vertex-stage methods (r173)

Update chained calls from `node.varying()` to `node.toVarying()` and from `node.vertexStage()` to `node.toVertexStage()`.

### WebGL vertex texture define removal (r182)

`WebGLRenderer` no longer defines `SUPPORTS_VERTEX_TEXTURES`. Update custom shaders that conditionally compile vertex texture reads based on that define.

### Working color-space conversion names (r177)

Replace `ColorManagement.fromWorkingColorSpace()` with `workingToColorSpace()` and `ColorManagement.toWorkingColorSpace()` with `colorSpaceToWorking()`. [r177](https://github.com/mrdoob/three.js/wiki/Migration-Guide#176--177)

## Loader and asset migrations

### Asynchronous Draco export (r185)

Replace `DRACOExporter.parse()` with `await exporter.parseAsync(object, options)`. [#33789](https://github.com/mrdoob/three.js/pull/33789)

### Draco and KTX2 loader URLs (r185)

`DRACOLoader` and `KTX2Loader` use relative file URLs by default for the decoder and transcoder assets. `DRACOLoader` exports URLs for the glTF decoder and deprecates `setDecoderConfig()`.

### File and image-bitmap load results (r184)

Read the result of `FileLoader.load()` or `ImageBitmapLoader.load()` through the `onLoad` callback. Both `load()` methods now return `undefined`. [#33380](https://github.com/mrdoob/three.js/pull/33380)

### HDRLoader rename (r180)

Update imports and constructor calls from `RGBELoader` to `HDRLoader`.

```js
import { HDRLoader } from 'three/addons/loaders/HDRLoader.js';

const loader = new HDRLoader();
```

### KTX2 feature detection (r181)

Replace `KTX2Loader.detectSupportAsync()` with `detectSupport()` after WebGPU initialization. For setup outside the animation loop, use `await renderer.init()` followed by `loader.detectSupport(renderer)`. [r181](https://github.com/mrdoob/three.js/wiki/Migration-Guide#180--181)

### LDraw conditional line materials (r170)

Remove `LDrawLoader.setConditionalLineMaterial()` setup calls before loading LDraw assets. [r170](https://github.com/mrdoob/three.js/wiki/Migration-Guide#169--170)

### Legacy texture formats removed (r176)

`LuminanceFormat` and `LuminanceAlphaFormat` were removed. Update texture creation and any shader reads that depend on the legacy channel layout.

### LottieLoader deprecation (r176)

The `LottieLoader` addon is deprecated. Use the Lottie library directly for new integrations.

### LUT image flipping (r175)

`LUTImageLoader` takes only the loading manager in its constructor. Set `loader.flip = true` before loading a LUT that needs a vertical flip. [r175](https://github.com/mrdoob/three.js/wiki/Migration-Guide#174--175)

### LWOLoader deprecation (r185)

`LWOLoader` is deprecated.

### Package assets and external dependencies (r185)

The npm package omits `examples/fonts`. Serve any fonts your application uses as separate assets. `DRACOExporter`, `LottieLoader`, and `TTFLoader` use CDN dependencies in place of their bundled libraries.

### PeppersGhostEffect removal (r177)

The `PeppersGhostEffect` addon was removed. Replace imports of the addon when upgrading to r177.

### RGBMLoader removal (r180)

The `RGBMLoader` addon was removed. Assets that relied on it need a separate RGBM decoding path or conversion to a supported format.

### SVG shape conversion (r185)

Replace `SVGLoader.createShapes(path)` with `path.toShapes()` on each `ShapePath` loaded from the SVG. [#33503](https://github.com/mrdoob/three.js/pull/33503)

### Texture source class (r186)

Replace imports and instantiations of `Source` with `TextureSource`. [#34202](https://github.com/mrdoob/three.js/pull/34202)

### USDZ loader migration (r179)

Migrate `.usdz` loads from the deprecated `USDZLoader` to `USDLoader`.

### VTKLoader deprecation (r184)

The `VTKLoader` addon is deprecated.

## Object, geometry, animation, and input migrations

### AnimationClip parsing deprecation (r175)

`AnimationClip.parseAnimation()` is deprecated. Avoid it when adding code to import animation clips.

### Asynchronous mesh simplification (r186)

Use `const simplified = await modifier.modify(geometry, count)` with `SimplifyModifier`. Compare output if exact simplified geometry matters, since the meshoptimizer implementation can produce a different mesh for the same input. [#34021](https://github.com/mrdoob/three.js/pull/34021)

### CapsuleGeometry height and subdivisions (r176)

`CapsuleGeometry` replaces its `length` parameter with `height`. Use the new `heightSegments` parameter to subdivide the straight section between the caps.

### Controls connection target (r175)

`Controls.connect()` now requires the DOM element that receives input.

```js
controls.connect(renderer.domElement);
```

### Custom Object3D disposal (r186)

`Object3D` defines `dispose()`. Call `super.dispose()` inside disposal overrides in custom `Object3D` subclasses. [#34141](https://github.com/mrdoob/three.js/pull/34141)

### Degenerate triangle queries (r160)

Check for a `null` result from `Triangle.getBarycoord()` or `Triangle.getInterpolation()` before using the target, since a degenerate triangle returns `null` and zeroes the target vector. [r160](https://github.com/mrdoob/three.js/wiki/Migration-Guide#r159--r160)

### Geometry compression helper inputs (r169)

`GeometryCompressionUtils` functions take a geometry directly. Pass `mesh.geometry` when migrating code that previously passed the mesh. [r169](https://github.com/mrdoob/three.js/wiki/Migration-Guide#168--169)

### In-place triangle conversion (r186)

`BufferGeometryUtils.toTrianglesDrawMode()` modifies the supplied geometry's index in place. Clone the input explicitly when the original index is still needed. [#33878](https://github.com/mrdoob/three.js/pull/33878)

```js
import { TriangleStripDrawMode } from 'three';
import { toTrianglesDrawMode } from 'three/addons/utils/BufferGeometryUtils.js';

const triangles = toTrianglesDrawMode(stripGeometry.clone(), TriangleStripDrawMode);
```

### InteractiveGroup event registration (r162)

Use `listenToPointerEvents()` and `listenToXRControllerEvents()` to register the pointer and XR controller listeners required by an `InteractiveGroup`. [r162](https://github.com/mrdoob/three.js/wiki/Migration-Guide#r161--r162)

### Matrix3 transform deprecations (r185)

`Matrix3.scale()`, `.rotate()`, and `.translate()` are deprecated. To compose a translation, for example, use `matrix.premultiply(new Matrix3().makeTranslation(x, y))`.

### Parametric geometry addon (r175)

`ParametricFunctions` replaces `ParametricGeometries` and exports the surface functions. Build the geometry by passing a function from that module to `new ParametricGeometry(surface, slices, stacks)`. [r175](https://github.com/mrdoob/three.js/wiki/Migration-Guide#174--175)

### Timer import, Clock replacement, and page visibility

**r179.** `Timer` moved into the core package. Import it from `three`.

```js
import { Timer } from 'three';
```

**r183.** `Clock` is deprecated. Use `Timer` and call `timer.update()` once per frame before reading `timer.getDelta()`.

**r174.** Call `timer.connect(document)` to use the Page Visibility API and avoid large deltas after an inactive tab becomes visible. [r174](https://github.com/mrdoob/three.js/wiki/Migration-Guide#173--174)

## Post-processing API migrations

### AnaglyphEffect stereo projection (r183)

Rename `effect.screenDistance` to `effect.planeDistance`. `AnaglyphEffect` now uses `frameCorners()` for stereo projection.

### Anamorphic bloom (r185)

Replace the removed `AnamorphicNode` with `BloomNode` using the setup in the migration example. [#33600](https://github.com/mrdoob/three.js/pull/33600)

### Clear color in SSAAPassNode (r185)

`SSAAPassNode` removed its `clearColor` and `clearAlpha` properties. Configure both through `renderer.setClearColor(color, alpha)`. [#33478](https://github.com/mrdoob/three.js/pull/33478)

### Depth-of-field setup (r180)

`DepthOfFieldNode` was replaced with a new implementation and API. Use the updated WebGPU depth-of-field example to migrate the node graph. [Depth-of-field example](https://threejs.org/examples/webgpu_postprocessing_dof)

### Pass and effect resolution scales (r180–r181)

In r180, replace the vector `resolution` on `ReflectorNode`, `AnamorphicNode`, and `GaussianBlurNode` with a scalar `resolutionScale`, such as `0.5`. In r181, use `WaterMesh.resolutionScale` and replace `PassNode`'s `setResolution()` and `getResolution()` with `setResolutionScale()` and `getResolutionScale()`. [r180](https://github.com/mrdoob/three.js/wiki/Migration-Guide#179--180) · [r181](https://github.com/mrdoob/three.js/wiki/Migration-Guide#180--181)

### RenderPipeline and earlier PostProcessing chains

**r173.** A single renderer can now use multiple `PostProcessing` instances so each effect chain can have its own `outputNode`.

**r183.** Use `RenderPipeline` from `three/webgpu` for a TSL post-processing chain that previously used `PostProcessing`.

```js
import { RenderPipeline } from 'three/webgpu';

const pipeline = new RenderPipeline(renderer);
```

**r184.** `RenderPipeline` follows changes to `renderer.outputColorSpace` and `renderer.toneMapping` after the pipeline has been created.

### SMAA and halftone pass constructors (r175)

Remove explicit width and height arguments from `SMAAPass` and `HalftonePass`. Construct them as `new SMAAPass()` and `new HalftonePass(params)`. [r175](https://github.com/mrdoob/three.js/wiki/Migration-Guide#174--175)

### SSAOPass ordering (r156)

Put a `RenderPass` before `SSAOPass` in the composer. [r156](https://github.com/mrdoob/three.js/wiki/Migration-Guide#155--156)

### TRAAPassNode migration (r179)

Replace `TRAAPassNode` with `TRAANode` and follow the updated temporal antialiasing example for its node setup. [TRAA example](https://threejs.org/examples/webgpu_postprocessing_traa)
