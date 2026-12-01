# Addons, Controls, Post-Processing, and Editor

## Post-processing chains and pass setup

### AnaglyphEffect stereo projection

(r183) Rename `effect.screenDistance` to `effect.planeDistance`. `AnaglyphEffect` now uses `frameCorners()` for stereo projection.

### Clear color in SSAAPassNode

(r185) `SSAAPassNode` removed its `clearColor` and `clearAlpha` properties. Configure both through `renderer.setClearColor(color, alpha)`. [#33478](https://github.com/mrdoob/three.js/pull/33478)

### Custom tone mapping in OutputPass

(r173) `OutputPass` now supports custom tone mapping when `renderer.toneMapping` is set to `THREE.CustomToneMapping`.

### Pass and effect resolution scales

(r180–r181) In r180, replace the vector `resolution` on `ReflectorNode`, `AnamorphicNode`, and `GaussianBlurNode` with a scalar `resolutionScale`, such as `0.5`. In r181, use `WaterMesh.resolutionScale` and replace `PassNode`'s `setResolution()` and `getResolution()` with `setResolutionScale()` and `getResolutionScale()`. [r180](https://github.com/mrdoob/three.js/wiki/Migration-Guide#179--180) · [r181](https://github.com/mrdoob/three.js/wiki/Migration-Guide#180--181)

### PassNode compilation and render regions

(r179) Use `PassNode.compileAsync()` to compile a scene pass ahead of rendering. Pass nodes also expose viewport and scissor controls for restricting rendering to a region of the pass target.

### PeppersGhostEffect removal

(r177) The `PeppersGhostEffect` addon was removed. Replace imports of the addon when upgrading to r177.

### Post-processing chains and RenderPipeline

(r173) A single renderer can now use multiple `PostProcessing` instances so each effect chain can have its own `outputNode`.

(r183) Use `RenderPipeline` from `three/webgpu` for a TSL post-processing chain that previously used `PostProcessing`.

```js
import { RenderPipeline } from 'three/webgpu';

const pipeline = new RenderPipeline(renderer);
```

(r184) `RenderPipeline` follows changes to `renderer.outputColorSpace` and `renderer.toneMapping` after the pipeline has been created.

### Scene passes without depth textures

(r185) Set `depthBuffer: false` on a `PassNode` to run a color-only pass without an implicit depth texture. [#33410](https://github.com/mrdoob/three.js/pull/33410)

```js
import { pass } from 'three/tsl';

const colorPass = pass(scene, camera, { depthBuffer: false });
```

### SMAA and halftone pass constructors

(r175) Remove explicit width and height arguments from `SMAAPass` and `HalftonePass`. Construct them as `new SMAAPass()` and `new HalftonePass(params)`. [r175](https://github.com/mrdoob/three.js/wiki/Migration-Guide#174--175)

### SSAOPass ordering

(r156) Put a `RenderPass` before `SSAOPass` in the composer. [r156](https://github.com/mrdoob/three.js/wiki/Migration-Guide#155--156)

### SVG depth sorting and clipping

(r182) `SVGRenderer` depth-sorts sprites and `SVGObject` instances and clips against the camera's near and far planes.

### Water2Mesh transparency

(r176) `Water2Mesh` now enables `material.transparent` on its material.

### Wide lines in ambient occlusion and outlines

(r179) `GTAOPass` excludes `Line2` objects from ambient occlusion calculations. `OutlinePass` excludes them from outline calculations.

## Reflections, blur, and image effects

### Afterimage nodes and damping

(r176) A TSL post-processing graph can now use multiple `AfterImageNode` instances for separate afterimage effects. [#30834](https://github.com/mrdoob/three.js/pull/30834)

(r181) `afterImage()` accepts a float node as the damping input. Pass `afterImage(input, uniform(0.9))` to update damping through a uniform. [r181](https://github.com/mrdoob/three.js/wiki/Migration-Guide#180--181)

### Anamorphic bloom

(r185) Replace the removed `AnamorphicNode` with `BloomNode` using the setup in the migration example. [#33600](https://github.com/mrdoob/three.js/pull/33600)

### Depth-of-field setup

(r180) `DepthOfFieldNode` was replaced with a new implementation and API. Use the updated WebGPU depth-of-field example to migrate the node graph. [Depth-of-field example](https://threejs.org/examples/webgpu_postprocessing_dof)

### Dot screen and RGB shift parameters

(r186) `DotScreenNode` accepts numbers or nodes for `angle` and `scale`, and `RGBShiftNode` accepts either form for `amount` and `angle`. The constructors convert numeric inputs into constant nodes. [#34417](https://github.com/mrdoob/three.js/pull/34417)

### Gaussian blur migration and blur filters

(r180) TSL adds `boxBlur()` for uniform-weight blur and deprecates `premultipliedGaussianBlur()`.

(r179) Double custom `GaussianBlurNode` `sigma` values to match the strength of the older blur. [r179](https://github.com/mrdoob/three.js/wiki/Migration-Guide#178--179)

### Reflector updates and camera support

(r174) Set `reflector.forceUpdate = true` to render the reflection even when the usual camera-facing check would skip the update.

(r184) The `Reflector` addon supports orthographic cameras.

### SSRNode quality, composition, and stochastic reflections

(r180) `SSRNode` exposes a quality setting and uses blurred mipmaps to vary reflection sharpness with surface roughness.

(r183 and r185) Add the `SSRNode` reflections to the scene pass using additive blending starting in r183, replacing the former `blendColor()` composition. The r185 node has an updated setup and optional denoiser. [r183](https://github.com/mrdoob/three.js/wiki/Migration-Guide#182--183) · [#33843](https://github.com/mrdoob/three.js/pull/33843)

(2026-10-three-release-notes) `SSRNode` defaults to sampling the full GGX lobe. Stochastic reflections support material `F0` and `F90` reflectance terms.

### SSRPass resolution scale

(r180) Set `SSRPass.resolutionScale` to control the resolution of the reflection pass.

```js
ssrPass.resolutionScale = 0.5;
```

### TSL chromatic aberration

(r178) TSL adds a chromatic aberration post-processing effect that offsets color-channel samples separately.

### TSL hash blur options

(r177) `hashBlur()` accepts the options `repeats`, `mask`, and `premultipliedAlpha` to configure the blur.

### TSL reflector antialiasing and bounces

(r180) The reflector node accepts an antialiasing sample count for its reflection target.

(r177) Disabling bounces on a `reflector()` node skips the nested reflection update. Use this when surfaces should avoid reflecting one another recursively. [#31110](https://github.com/mrdoob/three.js/pull/31110)

### TSL retro and god-ray effects

(r183) Use `retroPass` for a retro rendering pass and `GodraysNode` for a god-ray effect in a TSL post-processing chain.

## Ambient occlusion, indirect lighting, and shadows

### GTAO filtering, composition, distance, and external inputs

(r181) `GTAONode` can filter ambient occlusion across frames to stabilize the result.

(r185–r186) If the r185 GTAO result is darker or extends farther than intended, lower `GTAONode.radius` and `GTAONode.scale`. In r186, remove `distanceExponent` and `distanceFallOff` settings since they no longer affect the result. [#33654](https://github.com/mrdoob/three.js/pull/33654) · [#33895](https://github.com/mrdoob/three.js/pull/33895)

(r181) Sample GTAO from `.r` and preserve the scene alpha when compositing. [r181](https://github.com/mrdoob/three.js/wiki/Migration-Guide#180--181)

```js
import { vec4 } from 'three/tsl';

const colorWithAO = vec4(scenePassColor.rgb.mul(aoPass.r), scenePassColor.a);
```

(2026-10-three-release-notes) When supplying external buffers to `GTAOPass`, pass separate depth and normal textures. Packed depth and normals in a shared texture are unsupported.

### Screen-space global illumination

(r181) Use `SSGINode` in a TSL post-processing chain to add indirect lighting computed from the visible scene.

(r185) `SSGINode` uses an `RG11B10` render target. Update existing node graphs using the revised example in the format change. [#33822](https://github.com/mrdoob/three.js/pull/33822)

(2026-10-three-release-notes) `SSGINode` supports resolution scaling for rendering indirect lighting below full resolution.

### Screen-space shadows

(r181) Use `SSSNode` in a TSL post-processing chain to add shadows computed from the current view.

## Antialiasing, denoising, and upscaling

### FSR 1 spatial upscaling

(r184) Use `FSR1Node` to spatially upscale the rendered image in a `WebGPURenderer` post-processing chain.

### Recurrent denoising

(docs) For denoising in a TSL effect chain, the recurrent denoiser is exposed as `RecurrentDenoiseNode` and indexed under the TSL function `recurrentDenoise`. [RecurrentDenoiseNode](https://threejs.org/docs/pages/RecurrentDenoiseNode.html) · [recurrentDenoise](https://threejs.org/docs/pages/TSL.html#recurrentDenoise)

### Sprite outlines

(r184) `OutlineNode` can draw outlines around sprites.

### Temporal antialiasing with upsampling

(r184) Use `TAAUNode` to combine temporal antialiasing and upsampling when rendering the scene below the output resolution.

### Temporal reprojection

(docs) `TemporalReprojectNode` is available as a TSL addon for reprojecting previous-frame data. [TemporalReprojectNode](https://threejs.org/docs/pages/TemporalReprojectNode.html)

### TRAA migration, velocity, and camera support

(r184) `TRAANode` accepts a velocity node as its motion-vector source. It supports orthographic cameras and both reversed and logarithmic depth buffers.

(r179) Replace `TRAAPassNode` with `TRAANode` and follow the updated temporal antialiasing example for its node setup. [TRAA example](https://threejs.org/examples/webgpu_postprocessing_traa)

## Controls, interaction, and helpers

### BatchedMesh box selection

(r181) `SelectionBox` now supports selecting objects in a `BatchedMesh`.

### CCDIKSolver pose blending

(r174) Use `blendFactor` to blend solved bone rotations with the original pose, for example to fade IK in during an animation.

### Controls connection target

(r175) `Controls.connect()` now requires the DOM element that receives input.

```js
controls.connect(renderer.domElement);
```

### CSS2D object sorting

(r181) Set `cssRenderer.sortObjects = false` to disable the renderer's automatic stacking order for CSS2D objects.

### FirstPersonControls movement

(r185) `FirstPersonControls` supports movement damping and tracks movement inputs separately. The E and Q keys provide vertical movement controls.

### HTMLMesh input fields

(r177) `HTMLMesh` supports HTML inputs of type `text` and `number` in VR.

(r179) `HTMLMesh` now supports HTML inputs of type `email` and `password`.

### InteractiveGroup event registration

(r162) Use `listenToPointerEvents()` and `listenToXRControllerEvents()` to register the pointer and XR controller listeners required by an `InteractiveGroup`. [r162](https://github.com/mrdoob/three.js/wiki/Migration-Guide#r161--r162)

### MD2 movement deceleration

(r176) Use `frontDeceleration` for the `MD2CharacterComplex` setting that controls how quickly forward movement slows.

### Programmatic OrbitControls

(r183) `OrbitControls` exposes pan, rotate, and dolly operations for moving the camera from application code. Use `controls.cursorStyle` to configure the control's cursor styling.

### Raw movement in PointerLockControls

(r175) Call `controls.lock(true)` to request unadjusted movement from the browser, bypassing operating-system mouse acceleration.

### TransformControls gizmos and viewports

(r178) `TransformControls` supports custom gizmo colors.

(r184) `TransformControls` exposes visibility control for its plane gizmos, so a tool can hide planar drag handles.

(r185) Set `TransformControls.viewport` when the controlled camera is displayed in a subregion of the canvas so pointer coordinates map to that view. Rotation gizmos can be hidden independently.

### ViewHelper canvas support and placement

(r181) `ViewHelper` supports `OffscreenCanvas`, so offscreen renders can include the orientation widget.

(r183) Use `ViewHelper.location` to position the orientation widget.

## Physics, generators, and baking utilities

### BitonicSort addon

(r181) Use `BitonicSort` to sort buffer data on the GPU for use by a later compute or rendering pass.

### Octree box queries

(r182) The `Octree` addon supports intersection queries with a `Box3` axis-aligned bounding box.

### Perspective volume rendering

(r185) `VolumeShader` supports perspective cameras.

### Physics addon changes

(r182) `AmmoPhysics` supports restitution for controlling how much bodies bounce. Physics addons report an error when `getShape()` receives an unsupported geometry type.

### Procedural scene generators

(docs) The generator addons provide `CityGenerator`, `SidewalkGenerator`, and `SkyscraperGenerator` for urban geometry. Use `TerrainGenerator`, `ForestGenerator`, and `TreeGenerator` to build terrain and vegetation. [CityGenerator](https://threejs.org/docs/pages/CityGenerator.html) · [SidewalkGenerator](https://threejs.org/docs/pages/SidewalkGenerator.html) · [SkyscraperGenerator](https://threejs.org/docs/pages/SkyscraperGenerator.html) · [TerrainGenerator](https://threejs.org/docs/pages/TerrainGenerator.html) · [ForestGenerator](https://threejs.org/docs/pages/ForestGenerator.html) · [TreeGenerator](https://threejs.org/docs/pages/TreeGenerator.html)

### ProgressiveLightMap requires normals

(r181) Meshes passed to `ProgressiveLightMap` must have a geometry `normal` attribute. For geometry that needs vertex normals, call `geometry.computeVertexNormals()` before adding the mesh.

### Rapier colliders, removal, and runtime

(r176) `RapierPhysics` can create heightfield colliders for terrain defined by a grid of elevation samples.

(r179) `RapierPhysics` supports `RoundedBoxGeometry` when creating colliders.

(r178) Call `physics.removeMesh(mesh)` to unregister a mesh from the simulation when removing it from the scene. [#31296](https://github.com/mrdoob/three.js/pull/31296) · [#31298](https://github.com/mrdoob/three.js/pull/31298)

(2026-10-three-release-notes) The `RapierPhysics` addon uses Rapier 0.21.0 and loads it from `cdn.jsdelivr.net`.

## Editor

### Editor background texture color space

(r175) The editor lets you select the color space of a background texture so the renderer interprets its colors correctly.

### Editor rendering options

(r183) The editor supports `WebGPURenderer`. Find render options in the menubar. Neutral tone mapping is the default, and logarithmic depth is enabled.

### EXR files in the editor

(r179) The editor can open EXR images.
