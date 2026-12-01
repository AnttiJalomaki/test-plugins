# Core, Animation, and Geometry

## Animation and time

### Animation clip metadata in glTF

(r180) Store application metadata in `AnimationClip.userData` to preserve it when exporting a clip with `GLTFExporter` and loading it with `GLTFLoader`.

### AnimationAction interpolation and reversal

(r184) Action creation preserves the interpolant settings. Reversing playback by changing the sign of `timeScale` preserves playback continuity.

### AnimationClip parsing deprecation

(r175) `AnimationClip.parseAnimation()` is deprecated. Avoid it when adding code to import animation clips.

### AnimationClipCreator default clip name

(r175) Clips made by `AnimationClipCreator` default to an empty name. Set the clip's `name` before looking it up by a specific name.

### Bézier animation interpolation

(r183) Use `BezierInterpolant` to evaluate animation samples along Bézier curves.

### Timer import, frame updates, and page visibility

(r179) `Timer` moved into the core package. Import it from `three`.

```js
import { Timer } from 'three';
```

(r183) `Clock` is deprecated. Use `Timer` and call `timer.update()` once per frame before reading `timer.getDelta()`.

(r174) Call `timer.connect(document)` to use the Page Visibility API and avoid large deltas after an inactive tab becomes visible. [r174](https://github.com/mrdoob/three.js/wiki/Migration-Guide#173--174)

## Geometry construction and utilities

### Asynchronous mesh simplification

(r186) Use `const simplified = await modifier.modify(geometry, count)` with `SimplifyModifier`. Compare output if exact simplified geometry matters, since the meshoptimizer implementation can produce a different mesh for the same input. [#34021](https://github.com/mrdoob/three.js/pull/34021)

### CapsuleGeometry height and subdivisions

(r176) `CapsuleGeometry` replaces its `length` parameter with `height`. Use the new `heightSegments` parameter to subdivide the straight section between the caps.

### ExtrudeGeometry shape cleanup and closed paths

(r175) `ExtrudeGeometry` now cleans the input shape data as part of building the extrusion. Existing callers get the cleanup without passing an option.

(r182) `ExtrudeGeometry` now honors `CatmullRomCurve3.closed` when the curve is passed as `extrudePath`. Set the curve to closed to connect the ends of the extrusion.

### Geometry compression helper inputs

(r169) `GeometryCompressionUtils` functions take a geometry directly. Pass `mesh.geometry` when migrating code that previously passed the mesh. [r169](https://github.com/mrdoob/three.js/wiki/Migration-Guide#168--169)

### In-place triangle conversion

(r186) `BufferGeometryUtils.toTrianglesDrawMode()` modifies the supplied geometry's index in place. Clone the input explicitly when the original index is still needed. [#33878](https://github.com/mrdoob/three.js/pull/33878)

```js
import { TriangleStripDrawMode } from 'three';
import { toTrianglesDrawMode } from 'three/addons/utils/BufferGeometryUtils.js';

const triangles = toTrianglesDrawMode(stripGeometry.clone(), TriangleStripDrawMode);
```

### LoftGeometry

(r185) Use the `LoftGeometry` addon to create a mesh surface through a series of cross-sections.

### Merging interleaved geometry attributes

(2026-10-three-release-notes) `BufferGeometryUtils.mergeVertices()` accepts interleaved attributes. `mergeGeometries()` validates morph attributes and preserves the inputs' `morphTargetsRelative` setting.

### MikkTSpace runtime

(2026-10-three-release-notes) The MikkTSpace tangent generator runs in JavaScript, removing its WebAssembly requirement.

### NURBS volumes

(docs) The NURBS addons include `NURBSVolume` for evaluating a three-parameter NURBS volume. [NURBSVolume](https://threejs.org/docs/pages/NURBSVolume.html)

### Parametric geometry addon

(r175) `ParametricFunctions` replaces `ParametricGeometries` and exports the surface functions. Build the geometry by passing a function from that module to `new ParametricGeometry(surface, slices, stacks)`. [r175](https://github.com/mrdoob/three.js/wiki/Migration-Guide#174--175)

### RoundedBoxGeometry serialization

(r179) `RoundedBoxGeometry` exposes `type` and `parameters` and supports serialization with `toJSON()`.

### Torus cross-section angles

(r183) Use `TorusGeometry`'s `thetaStart` and `thetaLength` parameters to select the starting angle and angular span of the tube cross-section. The `arc` parameter controls the sweep around the main ring.

### UV atlas generation

(2026-10-three-release-notes) Use the `unwrapUVs` addon to generate UV atlases for lightmap and normal-map baking.

## Objects, transforms, and serialization

### Affine matrix determinants

(r185) Use `matrix.determinantAffine()` to compute the determinant of an affine `Matrix4` from its upper-left 3×3 block. Use `matrix.determinant()` for a general 4×4 matrix, including a perspective projection matrix. [#33823](https://github.com/mrdoob/three.js/pull/33823)

### BatchedMesh JSON round trips

(r176) `ObjectLoader` can reconstruct a `BatchedMesh` from the JSON produced by its `toJSON()` method.

### Box3 and Sphere JSON round trips

(r177) Both bounds types support `toJSON()` and `fromJSON()`, so you can persist and restore bounds without defining your own JSON layout.

```js
import { Box3, Vector3 } from 'three';

const box = new Box3(new Vector3(0, 0, 0), new Vector3(1, 1, 1));
const restored = new Box3();
restored.fromJSON(box.toJSON());
```

### Camera scale and the view matrix

(r183) The camera view matrix excludes scale. If a scene used camera scale to change framing, use the camera's zoom or projection settings.

### Copying and serializing static objects

(r183) `Object3D.copy()` and JSON serialization preserve the `static` flag.

### Custom Object3D disposal

(r186) `Object3D` defines `dispose()`. Call `super.dispose()` inside disposal overrides in custom `Object3D` subclasses. [#34141](https://github.com/mrdoob/three.js/pull/34141)

### LightProbe deserialization

(r182) `LightProbe.fromJSON()` was removed. Use `ObjectLoader.parse()` to restore a serialized light probe.

### Manually invalidated world matrices

(r185) `Object3D.updateWorldMatrix()` honors `matrixWorldNeedsUpdate`. Set `object.matrixWorldNeedsUpdate = true` after directly editing its local matrix when automatic local matrix composition is disabled.

### Matrix3 transform deprecations

(r185) `Matrix3.scale()`, `.rotate()`, and `.translate()` are deprecated. To compose a translation, for example, use `matrix.premultiply(new Matrix3().makeTranslation(x, y))`.

### Object and scene JSON format

(r177) Serialized objects and scenes carry format version `4.7`, previously `4.6`. Update import or asset-validation code that checks the serialized version against a fixed value. Fixed-version checks should accept `4.7` for r177 output.

### Object3D pivot

(r183) Set `object.pivot` to a `Vector3` to rotate and scale around that point, as in `mesh.pivot = new Vector3(1, 0, 0)`. glTF import and export support the pivot.

### Quaternion extrapolation

(r183) Quaternion slerp methods support factors outside `[0, 1]`, so a factor greater than `1` continues the rotation beyond the target and a negative factor extrapolates before the start.

### Skinning positions and directions

(r184) `SkinnedMesh.applyBoneTransform(index, vector)` accepts a `Vector4`. Set `w = 0` for a direction so bone translations are excluded, or `w = 1` for a position.

### Transformed geometry in JSON

(r185) Geometry JSON now preserves transforms applied to procedural geometry, such as a translation baked into a `BoxGeometry` before serialization.

## Bounds and intersection queries

### Degenerate triangle queries

(r160) Check for a `null` result from `Triangle.getBarycoord()` or `Triangle.getInterpolation()` before using the target, since a degenerate triangle returns `null` and zeroes the target vector. [r160](https://github.com/mrdoob/three.js/wiki/Migration-Guide#r159--r160)

### Distance between line segments

(r179) `Line3` can compute the squared distance between two finite segments, including when the closest point lies at an endpoint.

### Plane intersections beyond a segment

(r184) Pass `false` for `clampToLine` in `plane.intersectLine(segment, target, false)` to allow a hit on the infinite line through the segment. The default still restricts hits to the segment.

### Sprite frustum tests

(r178) `Frustum.intersectsSprite()` accounts for the sprite’s offset when testing visibility.

## Instances, attributes, and indirect drawing

### BatchedMesh opacity and wireframes

(r183) `BatchedMesh` supports opacity per instance, so instances can share a material while using different alpha values. Batches can also use wireframe materials.

### GLBufferAttribute normalization

(r178) Set `attribute.normalized = true` on an integer `GLBufferAttribute` to normalize its values when the shader reads them as floats.

### Indirect draw offsets

(r182) Use `geometry.setIndirect(indirectAttribute, byteOffset)` to select a draw command at a byte offset within an indirect buffer.

### Instance counts on Mesh and Sprite

(r177) With `WebGPURenderer`, set `count` on a `Mesh` or `Sprite` to control how many instances it draws.

### Motion vectors for instances

(r183) The node renderer supports per-instance velocity. Animated instances can contribute their own motion vectors to effects that consume a velocity buffer.

### Partial instance attribute uploads

(r181) `InstanceNode` now honors `updateRanges` on instance attributes. Mark the changed component ranges with `addUpdateRange()` when updating part of an attribute.

### Reading unset instance colors

(r184) `InstancedMesh.getColorAt()` and `BatchedMesh.getColorAt()` can be called before any instance colors have been set. Code that detects unset colors by catching an exception needs to check explicitly. [#33079](https://github.com/mrdoob/three.js/pull/33079)

### Storage-backed instances

(r182) `InstanceNode` supports `StorageInstancedBufferAttribute`, so instance data can come from a storage buffer populated by a compute pass.

### Zero-count WebGPU draws

(r176) Set `object.count = 0` to suppress drawing a count-based object such as an `InstancedMesh` while keeping it in the scene.
