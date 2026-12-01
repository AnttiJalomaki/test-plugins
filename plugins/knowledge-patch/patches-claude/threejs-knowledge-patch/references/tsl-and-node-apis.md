# TSL and Node APIs

## API migrations and naming

### Interleaved gradient noise import

(r181) Update imports of the TSL interleaved gradient noise helper to use `PostProcessingUtils`.

### NodeBuilder observer rename

(r173) Update custom node code that accesses `builder.monitor` to use `builder.observer`.

### Normal packing in TSL

(r185) Replace `directionToColor()` with `packNormalToRGB()` and `colorToDirection()` with `unpackRGBToNormal()`. [#33715](https://github.com/mrdoob/three.js/pull/33715)

### Pixel-buffer-backed TSL storage

(r171) Use `storage(attribute, type, count).setPBO(true)` in place of the deprecated `storageObject()` helper. [r171](https://github.com/mrdoob/three.js/wiki/Migration-Guide#170--171)

### Projection depth helper rename

(2026-10-three-release-notes) Replace TSL calls to `getProjectionDepth()` with `projectionDepth()`.

### Removed TSL exports and face-direction rename

(r175) The TSL `modInt()` helper is deprecated.

(r185) Remove uses of the TSL `string`, `arrayBuffer`, and `modInt` exports. Replace `directionToFaceDirection` with `negateOnBackSide`.

### TSL API migrations

(r182) Replace `DFGApprox` with `DFGLUT`. Use `Node` instances directly in TSL expressions and remove `nodeObject()` calls that wrap them.

### TSL fog factors

(r172) Replace `rangeFog(color, near, far)` with `fog(color, rangeFogFactor(near, far))` and `densityFog(color, density)` with `fog(color, densityFogFactor(density))`. [r172](https://github.com/mrdoob/three.js/wiki/Migration-Guide#171--172)

### TSL full-turn constant

(r181) Replace imports and uses of `PI2` with `TWO_PI`, as in `import { TWO_PI } from 'three/tsl';`.

### TSL node names

(r179) Replace affected TSL `node.label('name')` calls with `node.setName('name')`.

### TSL scene and scriptable nodes

(r183) Use TSL scene functions where custom code used `SceneNode` directly. The `scriptable` node and the `ScriptableNodeResources` export were removed.

### TSL texture coordinate migrations

(r178) Replace `TriplanarTexturesNode` with `triplanarTextures()` and `EquirectUVNode` with `equirectUV()`. Use the `matcapUV` constant in place of `MatcapUVNode`.

### TSL transformed names

(r178) The affected `transformed*` TSL identifiers drop the `transformed` prefix. Update imports and references to their unprefixed names.

### TSL varying and vertex-stage methods

(r173) Update chained calls from `node.varying()` to `node.toVarying()` and from `node.vertexStage()` to `node.toVertexStage()`.

## Types, values, and math

### TSL alpha conversion

(r177) Use `premult()` to multiply color channels by alpha and `unpremult()` to recover straight-alpha colors.

(r178) Replace `premult(color)` with `premultiplyAlpha(color)`.

### TSL arrays

(r173) Use `array()` to construct shader arrays from TSL nodes.

```js
import { array, float } from 'three/tsl';

const weights = array([float(0.25), float(0.75)]);
```

### TSL bit counts and float packing

(r182) TSL can count set bits and pack or unpack floating-point values for use in shader and compute code.

### TSL bitcasts

(r180) TSL supports reinterpreting a value as another type while preserving its bits. The TSL transpiler also supports bitcast operations.

### TSL boolean uniforms

(r179) Pass a JavaScript boolean to `uniform()` to create a shader flag, as in `uniform(true)`.

### TSL constant and variable nodes

(r173) Use `Const(node)` or `node.toConst()` for a read-only shader value. Use `Var(node)` for a mutable variable.

### TSL hyperbolic functions

(r184) Use `sinh()`, `cosh()`, and `tanh()` in TSL shader expressions.

### TSL matrix operations

(r173) TSL adds 2×2 matrices such as `mat2(1, 0, 0, 1)` and supports operations between matrices and scalar floats.

(r185) The native WebGPU backend supplies a WGSL polyfill for matrix `inverse()`, so TSL matrix inversions can run on that backend. [#33745](https://github.com/mrdoob/three.js/pull/33745)

### TSL numeric type promotion

(2026-10-three-release-notes) TSL operators and math functions can promote mixed numeric operand types. Mixed-type expressions can rely on promotion where supported by the operator.

### TSL step chaining

(r178) In chained form, the value is the receiver and the edge is the argument. Use `value.step(edge)` for the same comparison as `step(edge, value)`.

### TSL structs

(r173) Use `struct()` to define a shader struct with named, typed members.

```js
import { struct } from 'three/tsl';

const Surface = struct({ color: 'vec3', roughness: 'float' });
```

(r185) Vertex shader graphs can use structs with the WebGL backend of `WebGPURenderer`. [#33509](https://github.com/mrdoob/three.js/pull/33509)

### TSL variable scopes

(r184) TSL supports explicit `global` and `local` scopes. The WGSL node builder exposes `allowGlobalVariables` to control whether it permits shader globals.

### TSL vector logical negation

(r185) On a boolean vector, `.not()` negates each component and returns a vector of the same size.

### Variadic TSL minimum and maximum

(r175) Pass more than two operands directly to TSL `min()` and `max()`, as in `max(a, b, c)`.

## Functions, control flow, and debugging

### TSL assignment variables

(r179) `assign()` applies `toVar()` automatically when needed, so assignment targets can be promoted to shader variables implicitly.

### TSL conditional isolation

(r181) Use `isolate()` when a TSL expression needs to be built separately from cached nodes in a conditional branch.

### TSL context in compute shaders

(r184) Compute nodes can now access the global TSL context, so code shared between render and compute nodes can read that context in either path.

### TSL debug callbacks and stack inspection

(r176) Callbacks passed to `debug()` now receive `(builder, code)`. The generated shader code is the second argument.

(r183) `DebugNode` callbacks receive raw debug data. Update callbacks that expect the shader code as a plain string. [#32638](https://github.com/mrdoob/three.js/pull/32638)

(r179) Use `debug()` to inspect a TSL stack from outside the shader's control flow. [#31486](https://github.com/mrdoob/three.js/pull/31486)

### TSL events

(r179) TSL adds event callbacks. The `webgpu_materials` example uses `onLoad()`.

### TSL frame hooks

(r184) Use `OnFrameUpdate` and `OnBeforeFrameUpdate` for frame-level updates in a TSL node graph.

### TSL function layout parameter types

(r181) TSL functions with explicit layouts now support member types in their parameters.

### TSL function parameters

(r179) TSL `Fn()` accepts an object for sequential parameters, so parameters can be named while retaining their positional order.

### TSL functions as arguments

(r178) Pass a TSL `Fn` to another `Fn` to reuse a function body with different operations.

```js
import { Fn, float } from 'three/tsl';

const twice = Fn(([value]) => value.mul(2));
const apply = Fn(([operation, value]) => operation(value));
const result = apply(twice, float(3));
```

### TSL node overrides

(docs) TSL exposes `overrideNode` and `overrideNodes` for replacing nodes in a shader graph. [overrideNode](https://threejs.org/docs/pages/TSL.html#overrideNode) · [overrideNodes](https://threejs.org/docs/pages/TSL.html#overrideNodes)

(2026-10-three-release-notes) Pass the `shaderStage` parameter to `overrideNodes()` to restrict the replacements to a shader stage.

### TSL renderer context

(r182) TSL adds a renderer-wide context used by the pre-pass. `builtinShadowContext()` and `builtinAOContext()` provide context for built-in shadows and ambient occlusion.

### TSL statement stacks

(r176) Use `Stack()` to create a statement stack and `.toStack()` to add a node as a statement.

### TSL sub-builds

(r178) Use `subBuild()` to build a node in a separate context within the shader build.

### TSL switch statements and loop updates

(r176) TSL supports switch/case control flow. A `Loop()` configuration can take an expression in `update`, and `increment()` and `decrement()` provide explicit updates to mutable values.

### TSL uniform control flow

(r180) Use `uniformFlow()` for shader operations that require uniform control flow across invocations.

### TSL while loops

(r175) Pass a boolean node to `Loop()` to repeat the body while that condition is true.

```js
import { Fn, Loop, float } from 'three/tsl';

const result = Fn(() => {
  const count = float(0).toVar();
  Loop(count.lessThan(3), () => {
    count.addAssign(1);
  });
  return count;
})();
```

## Texture sampling and storage

### Analytic texture gradients in TSL

(2026-10-three-release-notes) Provide a `getTextureGradient()` hook in the TSL texture context when a sampling graph needs to supply analytic UV gradients.

### Bicubic sampling at a mip level

(r178) Use TSL `textureBicubicLevel()` to sample a texture bicubically at an explicit mip level.

### Equirectangular sampling directions in TSL

(r185) Use `equirectDirection` to turn equirectangular UV coordinates into a 3D sampling direction, for example when viewing a cube-map shadow texture. [#33752](https://github.com/mrdoob/three.js/pull/33752)

### Texture access in WGSL shaders

(2026-10-three-release-notes) The WGSL node builder supports `gather()` on multisampled textures and honors read-write storage texture access in fragment shaders.

### TSL comparison samplers

(r175) TSL provides `samplerComparison()` for sampling with a depth comparison, such as a shadow map lookup.

### TSL reads from 3D textures

(r182) Use `texture3DLoad()` for an unfiltered texel read at integer coordinates and `texture3DLevel()` for sampling at an explicit mip level.

```js
import { ivec3, texture3DLevel, texture3DLoad, vec3 } from 'three/tsl';

const texel = texture3DLoad(volumeTexture, ivec3(0, 0, 0));
const sample = texture3DLevel(volumeTexture, vec3(0.5), 1);
```

### TSL sample nodes

(r178) Use `sample()` to wrap a custom sampling operation as a TSL sample node.

### TSL storage reads and writes

(r183) `StorageTextureNode` supports both reading and writing in TSL. A `storage()` node can also switch to a different `StorageBufferAttribute` without rebuilding the TSL expression that uses it.

(r185) Use `storageTexture3D` for writable 3D textures and `StorageTextureNode.store()` to build a texture write. Storage texture coordinates bypass the texture's UV matrix, so supply the intended coordinates directly.

### TSL texel loads

(r179) Use `.load()` on a `texture()` node to read a texel using integer coordinates.

### TSL texture gathers

(r185) Use `textureGather` to read a component from each of four neighboring texels. `textureGatherCompare` returns the four depth comparison results for use in filters such as PCF.

### TSL texture sample offsets

(r180) TSL texture sampling supports texel offsets, so filters can sample neighboring texels from the same base coordinates.

### TSL texture uniforms

(r177) Use `uniformTexture()` for a texture uniform or `uniformCubeTexture()` for a cube texture uniform.

### Vertex-stage texture sampling in WGSL

(r177) The WGSL node builder now handles samplers in vertex-stage TSL graphs, including graphs that sample a texture to drive vertex displacement. [#31052](https://github.com/mrdoob/three.js/pull/31052)

### Viewport capture caching and mipmaps

(r179) `viewportTexture()` caches the framebuffer texture per render target, so passes with different targets can keep separate viewport captures.

(r183) `ViewportTextureNode` updates per render call, so multiple renders in one frame can each update the viewport capture.

(docs) TSL exposes `viewportMipTexture` for a mipmapped viewport capture and `viewportOpaqueMipTexture` for capturing the opaque scene with mip levels. [viewportMipTexture](https://threejs.org/docs/pages/TSL.html#viewportMipTexture) · [viewportOpaqueMipTexture](https://threejs.org/docs/pages/TSL.html#viewportOpaqueMipTexture)

## Shader coordinates, normals, and geometry

### Explicit tangent attributes

(r182) TSL no longer generates missing vertex tangents automatically. Supply the geometry's `tangent` attribute when a node requires it, or call `geometry.computeTangents()` on indexed geometry with positions, normals, and UVs.

### Original vertices in TSL position nodes

(r185) Use `positionGeometry` inside `material.positionNode` when calculations need the original geometry vertices before internal transforms such as skinning. [r185](https://github.com/mrdoob/three.js/wiki/Migration-Guide#184--185)

### Orthographic view directions in TSL

(r181) `positionViewDirection` now accounts for orthographic cameras, so view-dependent shading using it can work with both camera projections.

### TSL camera viewports

(r180) Use `cameraViewport` in TSL to read the viewport of the current view when rendering with an `ArrayCamera`.

### TSL clip space and height fog

(r183) Use `clipSpace` to access clip-space coordinates and `exponentialHeightFogFactor()` to compute fog that varies with height.

### TSL device pixel ratio

(r180) Import `screenDPR` from `three/tsl` to read the renderer's device pixel ratio in a shader.

### TSL matrix buffer attributes

(r182) `bufferAttribute()` accepts `mat3` and `mat4` element types, as in `bufferAttribute(matrixData, 'mat4')` for packed 4×4 matrices.

### TSL varying interpolation

(r176) Call `setInterpolation()` on a TSL varying to control how it is interpolated across primitives.

```js
const idVarying = varying(objectId);
idVarying.setInterpolation('flat');
```

### TSL view-space tangent frames

(r178) Use `tangentViewFrame` and `bitangentViewFrame` for tangent-frame directions in view space.

### TSL volume raymarching

(r174) Use `RaymarchingBox` to march rays through a box in TSL. The `raymarchingTexture3D` helper lives in the `webgpu_volume_perlin` example.

## Compute operations

### TSL atomic operations

(r173) Use `atomicLoad()` to read an atomic value in TSL compute code.

(r176) Read-modify-write atomic nodes such as `atomicAdd()` can now supply a value to another TSL expression. Use the returned pre-update value when an incrementing counter assigns each invocation a slot. [#30971](https://github.com/mrdoob/three.js/pull/30971)

### TSL compute kernels

(r179) Use `computeKernel()` to define a compute kernel separately from its dispatch size.

### TSL compute subgroups

(r180) `SubgroupFunctionNode` adds TSL operations for reducing values across invocations in a WebGPU compute subgroup.

### TSL quad operations

(docs) TSL exposes `quadBroadcast` for sharing a value from one lane of a quad and `quadSwapX`, `quadSwapY`, and `quadSwapDiagonal` for reading from the corresponding neighboring lane. [quadBroadcast](https://threejs.org/docs/pages/TSL.html#quadBroadcast) · [quadSwapX](https://threejs.org/docs/pages/TSL.html#quadSwapX) · [quadSwapY](https://threejs.org/docs/pages/TSL.html#quadSwapY) · [quadSwapDiagonal](https://threejs.org/docs/pages/TSL.html#quadSwapDiagonal)

## Transpiler support

### GLSL constructs in the TSL transpiler

(r174) The GLSL-to-TSL transpiler handles matrix types, boolean vectors, varying declarations, `discard`, and basic texture operations.

### GLSL structs in the TSL Transpiler

(r182) GLSL passed to the TSL Transpiler can contain struct definitions and declarations.

### Simplified TSL function layouts

(r178) The TSL Transpiler supports simplified `Fn()` layouts for generated functions.

### Switch statements in the TSL Transpiler

(r178) GLSL source passed to the TSL Transpiler can contain `switch` statements.

### WGSL Transpiler output

(r178) Use `WGSLEncoder` as the transpiler encoder to produce WGSL.
