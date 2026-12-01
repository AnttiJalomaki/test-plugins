# Scene, animation, materials, and geometry

## Scene transforms, cameras, and bounds

### Affine matrix determinants (r185)

Use `matrix.determinantAffine()` to compute the determinant of an affine `Matrix4` from its upper-left 3×3 block. Use `matrix.determinant()` for a general 4×4 matrix, including a perspective projection matrix. [#33823](https://github.com/mrdoob/three.js/pull/33823)

### Box3 and Sphere JSON round trips (r177)

Both bounds types support `toJSON()` and `fromJSON()`, so you can persist and restore bounds without defining your own JSON layout.

```js
import { Box3, Vector3 } from 'three';

const box = new Box3(new Vector3(0, 0, 0), new Vector3(1, 1, 1));
const restored = new Box3();
restored.fromJSON(box.toJSON());
```

### Camera scale and the view matrix (r183)

The camera view matrix excludes scale. If a scene used camera scale to change framing, use the camera's zoom or projection settings.

### Copying and serializing static objects (r183)

`Object3D.copy()` and JSON serialization preserve the `static` flag.

### Distance between line segments (r179)

`Line3` can compute the squared distance between two finite segments, including when the closest point lies at an endpoint.

### Manually invalidated world matrices (r185)

`Object3D.updateWorldMatrix()` honors `matrixWorldNeedsUpdate`. Set `object.matrixWorldNeedsUpdate = true` after directly editing its local matrix when automatic local matrix composition is disabled.

### Object3D pivot (r183)

Set `object.pivot` to a `Vector3` to rotate and scale around that point, as in `mesh.pivot = new Vector3(1, 0, 0)`. glTF import and export support the pivot.

### Plane intersections beyond a segment (r184)

Pass `false` for `clampToLine` in `plane.intersectLine(segment, target, false)` to allow a hit on the infinite line through the segment. The default still restricts hits to the segment.

### Quaternion extrapolation (r183)

Quaternion slerp methods support factors outside `[0, 1]`, so a factor greater than `1` continues the rotation beyond the target and a negative factor extrapolates before the start.

### Skinning positions and directions (r184)

`SkinnedMesh.applyBoneTransform(index, vector)` accepts a `Vector4`. Set `w = 0` for a direction so bone translations are excluded, or `w = 1` for a position.

### Sprite frustum tests (r178)

`Frustum.intersectsSprite()` accounts for the sprite’s offset when testing visibility.

## Animation and instances

### AnimationAction interpolation and reversal (r184)

Action creation preserves the interpolant settings. Reversing playback by changing the sign of `timeScale` preserves playback continuity.

### AnimationClipCreator default clip name (r175)

Clips made by `AnimationClipCreator` default to an empty name. Set the clip's `name` before looking it up by a specific name.

### BatchedMesh opacity and wireframes (r183)

`BatchedMesh` supports opacity per instance, so instances can share a material while using different alpha values. Batches can also use wireframe materials.

### Bézier animation interpolation (r183)

Use `BezierInterpolant` to evaluate animation samples along Bézier curves.

### CCDIKSolver pose blending (r174)

Use `blendFactor` to blend solved bone rotations with the original pose, for example to fade IK in during an animation.

### MD2 movement deceleration (r176)

Use `frontDeceleration` for the `MD2CharacterComplex` setting that controls how quickly forward movement slows.

### Motion vectors for instances (r183)

The node renderer supports per-instance velocity. Animated instances can contribute their own motion vectors to effects that consume a velocity buffer.

### Reading unset instance colors (r184)

`InstancedMesh.getColorAt()` and `BatchedMesh.getColorAt()` can be called before any instance colors have been set. Code that detects unset colors by catching an exception needs to check explicitly. [#33079](https://github.com/mrdoob/three.js/pull/33079)

## Materials and surface appearance

### Bump maps and UV scale (r158)

`bumpScale` is independent of texture-coordinate scale in world space. Retune it where an older scene depended on UV scale for its apparent bump strength. [#26899](https://github.com/mrdoob/three.js/pull/26899)

### Clearcoat under rectangular area lights (r183)

`MeshPhysicalMaterial` now includes the clearcoat response to `RectAreaLight`.

### Environment lighting for Lambert and Phong materials (r183)

`MeshLambertMaterial` and `MeshPhongMaterial` now respond to image-based lighting from `scene.environment`. An existing scene environment can change the appearance of these materials.

### Flat shading when normals are absent (r183)

WebGL rendering and TSL normal nodes fall back to flat shading for geometry without a `normal` attribute. Supply vertex normals when the surface should look smooth.

### Material override control and copying

**r175.** Set `material.allowOverride = false` on an object's material to keep that material active when `scene.overrideMaterial` is set.

**r182.** `Material.copy()` preserves `allowOverride`. Copies of materials with `allowOverride = false` retain their protection from `scene.overrideMaterial`.

### MeshNormalNodeMaterial color space (r174)

`MeshNormalNodeMaterial` converts packed normals into the working color space. Include this conversion when comparing its output with values packed in a custom shader.

### NodeMaterial premultiplied alpha (r178)

`NodeMaterial` now applies `material.premultipliedAlpha` to its shader output.

### Packed normal maps in WebGL (r184)

`WebGLRenderer` supports packed normal maps, extending support beyond the TSL normal-map path.

### PBR appearance changes (r182)

Shading changes for intermediate metalness in `MeshStandardMaterial` and for sheen and blended iridescence in `MeshPhysicalMaterial`. Existing assets can render differently with the same material settings.

### PBR lighting changes (r181)

Both renderers now apply multi-scattering energy compensation to direct lighting and change how they mix rough reflections from environment maps. Existing PBR materials can render differently with the same material and lighting settings.

### Sprite size attenuation (r180)

`SpriteNodeMaterial` now applies `sizeAttenuation` only with perspective cameras.

### SpriteNodeMaterial transparency default (r174)

`SpriteNodeMaterial.transparent` defaults to `true`. Set `transparent: false` when a sprite should use opaque rendering.

### Wireframe matcap materials (r181)

Create a matcap material with `new MeshMatcapMaterial({ wireframe: true })` to draw it as a wireframe.

## Geometry construction, attributes, and serialization

### ExtrudeGeometry shape cleanup and closed paths

**r175.** `ExtrudeGeometry` now cleans the input shape data as part of building the extrusion. Existing callers get the cleanup without passing an option.

**r182.** `ExtrudeGeometry` now honors `CatmullRomCurve3.closed` when the curve is passed as `extrudePath`. Set the curve to closed to connect the ends of the extrusion.

### LoftGeometry (r185)

Use the `LoftGeometry` addon to create a mesh surface through a series of cross-sections.

### Merging interleaved geometry attributes (2026-10-three-release-notes)

`BufferGeometryUtils.mergeVertices()` accepts interleaved attributes. `mergeGeometries()` validates morph attributes and preserves the inputs' `morphTargetsRelative` setting.

### MikkTSpace runtime (2026-10-three-release-notes)

The MikkTSpace tangent generator runs in JavaScript, removing its WebAssembly requirement.

### NURBS volumes (docs)

The NURBS addons include `NURBSVolume` for evaluating a three-parameter NURBS volume. [NURBSVolume](https://threejs.org/docs/pages/NURBSVolume.html)

### Procedural scene generators (docs)

The generator addons provide `CityGenerator`, `SidewalkGenerator`, and `SkyscraperGenerator` for urban geometry. Use `TerrainGenerator`, `ForestGenerator`, and `TreeGenerator` to build terrain and vegetation. [CityGenerator](https://threejs.org/docs/pages/CityGenerator.html) · [SidewalkGenerator](https://threejs.org/docs/pages/SidewalkGenerator.html) · [SkyscraperGenerator](https://threejs.org/docs/pages/SkyscraperGenerator.html) · [TerrainGenerator](https://threejs.org/docs/pages/TerrainGenerator.html) · [ForestGenerator](https://threejs.org/docs/pages/ForestGenerator.html) · [TreeGenerator](https://threejs.org/docs/pages/TreeGenerator.html)

### RoundedBoxGeometry serialization (r179)

`RoundedBoxGeometry` exposes `type` and `parameters` and supports serialization with `toJSON()`.

### Torus cross-section angles (r183)

Use `TorusGeometry`'s `thetaStart` and `thetaLength` parameters to select the starting angle and angular span of the tube cross-section. The `arc` parameter controls the sweep around the main ring.

### Transformed geometry in JSON (r185)

Geometry JSON now preserves transforms applied to procedural geometry, such as a translation baked into a `BoxGeometry` before serialization.

### UV atlas generation (2026-10-three-release-notes)

Use the `unwrapUVs` addon to generate UV atlases for lightmap and normal-map baking.

## Lighting, environments, and baking

### Background and environment rotations (r184)

Background and environment-map rotations follow the same convention as object rotations. Recheck rotation values and any compensating transforms in existing scenes. [#33077](https://github.com/mrdoob/three.js/pull/33077) · [#33232](https://github.com/mrdoob/three.js/pull/33232)

### Clustered lighting and backend support

**r185.** The `ClusteredLighting` addon provides Forward+ clustered lighting for `WebGPURenderer`. Update code using the removed `TiledLighting` addon. Point lights that cast shadows continue through the material lighting path.

**2026-10-three-release-notes.** `ClusteredLighting` supports spot lights and can run on the WebGL2 fallback backend.

### Custom spot-light attenuation (r177)

Set `spotLight.attenuationNode` to control how a spot light's intensity falls off with distance in the node renderer.

### Diffuse light baking (2026-10-three-release-notes)

The `LightMapper` addon bakes diffuse lighting using light probes or VXGI.

### Dynamic lighting addon (docs)

The lighting addons expose `DynamicLighting`, with `DynamicLightsNode` and `dynamicLights` available for TSL graphs. [DynamicLighting](https://threejs.org/docs/pages/DynamicLighting.html) · [DynamicLightsNode](https://threejs.org/docs/pages/DynamicLightsNode.html) · [dynamicLights](https://threejs.org/docs/pages/TSL.html#dynamicLights)

### Environment map rotation in WebGPURenderer (r174)

`WebGPURenderer` honors `scene.environmentRotation`, so rotating the environment can change image-based lighting without moving scene objects.

### Float cube targets for light probes (r179)

`LightProbeGenerator.fromCubeRenderTarget()` accepts cube render targets with `FloatType` textures.

### Hemisphere lighting in world space (r177)

`HemisphereLightNode` evaluates the surface normal in world space. Rotating the camera leaves the hemisphere's sky-to-ground lighting aligned with the scene. [#31074](https://github.com/mrdoob/three.js/pull/31074)

### IES profiles and light intensity (2026-10-three-release-notes)

`IESLoader` and `IESSpotLight` support 2D and symmetric profiles. Photometric factors now scale candela values linearly, so recheck intensities tuned against earlier releases.

### Importance-sampled environment lighting (docs)

The TSL addons include `ImportanceSampledEnvironment` for importance sampling from an environment map and `EnvMapCDFGenerator` for generating the map's sampling distribution. [ImportanceSampledEnvironment](https://threejs.org/docs/pages/ImportanceSampledEnvironment.html) · [EnvMapCDFGenerator](https://threejs.org/docs/pages/EnvMapCDFGenerator.html)

### Light probe grids: lighting, baking, placement, and WebGL names

**r184.** Use `LightProbeGrid` for diffuse indirect lighting that varies with position. Objects in different parts of the grid can receive different indirect light.

**r185.** `LightProbeGrid.bake()` accepts an indirect-bounces option to include additional diffuse light bounces in the probe bake.

**r186.** In WebGL applications, update imports and references from `LightProbeGrid` to `LightProbeGridWebGL` and from `LightProbeGridHelper` to `LightProbeGridHelperWebGL`. [#33911](https://github.com/mrdoob/three.js/pull/33911)

**2026-10-three-release-notes.** `LightProbeGrid` places probes at cell centers. Where multiple grids contain a fragment, the renderer samples the last matching grid.

### PMREM scene capture size and position (r174)

Pass `size` and `position` in the fifth argument to `PMREMGenerator.fromScene()` to control the cubemap face size and the point from which the scene is captured.

```js
import { Vector3 } from 'three';

const envMap = pmremGenerator.fromScene(scene, 0, 0.1, 100, {
  size: 512,
  position: new Vector3(0, 2, 0),
});
```

### ProgressiveLightMap requires normals (r181)

Meshes passed to `ProgressiveLightMap` must have a geometry `normal` attribute. For geometry that needs vertex normals, call `geometry.computeVertexNormals()` before adding the mesh.

### Projector lights in WebGPURenderer (r177)

Use `ProjectorLight` to project a texture onto surfaces when rendering with `WebGPURenderer`.

### RoomEnvironment lighting (r183)

The updated scene position of `RoomEnvironment` changes the lighting from PMREM maps generated from it. Check existing scenes after regenerating their environment maps.

### Sky clouds, orientation, and color

**r183.** `Sky` and `SkyMesh` support procedural clouds.

**r183 and r186.** `Sky` and `SkyMesh` assume +Y up in r186, so remove writes to their former `up` uniform. The r183 removal of the legacy gamma correction curve also changes their color, and matching the earlier look requires color correction outside the sky effect. [#32677](https://github.com/mrdoob/three.js/pull/32677) · [r186](https://github.com/mrdoob/three.js/wiki/Migration-Guide#185--186)

### SkyMesh type flag (r182)

Use `object.isSkyMesh` to identify a `SkyMesh`. The `isSky` flag is deprecated.

### Spot-light shadow aspect ratio (r177)

Set `spotLight.shadow.aspect` to adjust the aspect ratio of the light's shadow projection.

### Swapping IES light profiles (r185)

Replace `light.iesMap` on an existing `IESSpotLight` to change the light's photometric profile at runtime. [#33502](https://github.com/mrdoob/three.js/pull/33502)

### Tiled shadow nodes, depth, and layers

**docs.** The TSL addons provide `TileShadowNode` and `TileShadowNodeHelper` for tiled shadows. [TileShadowNode](https://threejs.org/docs/pages/TileShadowNode.html) · [TileShadowNodeHelper](https://threejs.org/docs/pages/TileShadowNodeHelper.html)

**2026-10-three-release-notes.** `TileShadowNode` accepts a `depthType` option for its depth-only target, supports reversed depth, and honors shadow camera layers.

### Volumetric lighting in WebGPURenderer (r174)

`WebGPURenderer` supports volumetric lighting for illuminated volumes.

### WebGPU lighting switch (r185)

Set `renderer.lighting.enabled = false` to disable lighting in `WebGPURenderer`.

### WebGPU PMREM initialization (r185)

Await `renderer.init()` before using the WebGPU `PMREMGenerator` to generate an environment map.

### WebGPU PMREM layout (2026-10-three-release-notes)

The WebGPU `PMREMGenerator` stores its result in cube render targets. Update custom environment sampling code that expects the packed CubeUV atlas.

## HTML and video texture sources

### HTMLTexture and HTML-in-Canvas compatibility

**r184.** Use `HTMLTexture` to use an HTML element as a texture source in a 3D scene.

**r185.** `HTMLTexture` handles the newer WICG HTML-in-Canvas API signatures.

### WebCodecs video textures (r173)

Use `VideoFrameTexture` to render WebCodecs `VideoFrame` objects. `isVideoFrameTexture` identifies this texture type.
