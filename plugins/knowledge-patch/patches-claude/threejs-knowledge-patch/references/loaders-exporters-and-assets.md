# Loaders, Exporters, and Asset Pipelines

## Requests, caching, dependencies, and deprecated loaders

### Custom loading managers in ObjectLoader

(r185) Pass a custom manager to `new ObjectLoader(manager)` to apply its URL handling to images loaded during synchronous scene parsing. [#33669](https://github.com/mrdoob/three.js/pull/33669)

### File and image-bitmap load results

(r184) Read the result of `FileLoader.load()` or `ImageBitmapLoader.load()` through the `onLoad` callback. Both `load()` methods now return `undefined`. [#33380](https://github.com/mrdoob/three.js/pull/33380)

### Loader caches and blobs

(r178) Loader cache keys are scoped by loader type. Loading the same URL with different loader types can now cache each result separately.

(r183) `Cache` skips `Blob` values. If an application needs to reuse a loaded blob, retain it in application code.

### Loader cancellation

(r179) The `Loader` API exposes `abort()`. Whether a pending load can be canceled depends on the loader implementation.

### Loader request controls

(2026-10-three-release-notes) Loaders expose request priority and HTTP cache controls. `GLTFLoader` forwards credentials to buffer and bitmap-texture loads, and `3DMLoader` forwards authentication and custom headers to internal asset loaders.

### LottieLoader deprecation

(r176) The `LottieLoader` addon is deprecated. Use the Lottie library directly for new integrations.

### LWOLoader deprecation

(r185) `LWOLoader` is deprecated.

### Package dependencies and decoder URLs

(r185) The npm package omits `examples/fonts`. Serve any fonts your application uses as separate assets. `DRACOExporter`, `LottieLoader`, and `TTFLoader` use CDN dependencies in place of their bundled libraries.

(r185) `DRACOLoader` and `KTX2Loader` use relative file URLs by default for the decoder and transcoder assets. `DRACOLoader` exports URLs for the glTF decoder and deprecates `setDecoderConfig()`.

### RGBMLoader removal

(r180) The `RGBMLoader` addon was removed. Assets that relied on it need a separate RGBM decoding path or conversion to a supported format.

### VTKLoader deprecation

(r184) The `VTKLoader` addon is deprecated.

## glTF, Draco, and scene JSON

### Asynchronous Draco export

(r185) Replace `DRACOExporter.parse()` with `await exporter.parseAsync(object, options)`. [#33789](https://github.com/mrdoob/three.js/pull/33789)

### glTF associations on cloned nodes

(r177) `GLTFLoader` copies node associations when it clones nodes. Use `gltf.parser.associations` to look up the source glTF record for those loader-created clones. [#31051](https://github.com/mrdoob/three.js/pull/31051)

### glTF export node order

(r177) `GLTFExporter` writes parents before their children in the glTF node array. Resolve nodes through the file's references when consuming or comparing exports across versions. [#31125](https://github.com/mrdoob/three.js/pull/31125)

### glTF meshopt compression

(r183) `GLTFLoader` supports `KHR_meshopt_compression`. Register a meshopt decoder with `loader.setMeshoptDecoder(MeshoptDecoder)` before loading assets that require it.

### Multi-scene glTF animations

(r185) `GLTFExporter` improves handling of animation tracks that target objects across multiple exported scenes.

### WebGPU-aligned Draco attributes

(r181) `DRACOLoader` aligns the decoded attribute data for WebGPU, so geometry from the loader can be used without repacking its attributes for alignment.

### WebP and AVIF textures in glTF

(r176) `GLTFLoader` no longer checks whether the runtime can decode WebP or AVIF before loading textures in those formats.

### WebP in glTF exports

(r184) `GLTFExporter` can write WebP textures using `EXT_texture_webp`.

## Images, textures, and fonts

### EXR export compression and attachment selection

(2026-10-three-release-notes) `EXRExporter` supports RLE and PIZ compression. Set the `textureIndex` option, for example `{ textureIndex: 1 }`, to export a specific color attachment from a multiple-render-target pass.

### EXR texture inputs and output format

(r179) `EXRLoader` offers an API for selecting the decoded texture's output format. It marks decoded textures as Linear sRGB.

(r184) `EXRLoader` accepts YCbCr data, B44 and B44A compression, multipart files, and deep scanline data.

### FontLoader text direction

(r181) Fonts loaded with `FontLoader` support text direction when generating shapes, including for right-to-left text.

### HDR JPEG XL loading

(2026-10-three-release-notes) `JXLLoader` supports native HDR image loading.

### HDRLoader rename

(r180) Update imports and constructor calls from `RGBELoader` to `HDRLoader`.

```js
import { HDRLoader } from 'three/addons/loaders/HDRLoader.js';

const loader = new HDRLoader();
```

### ISO gain maps

(r183) `UltraHDRLoader` reads ISO 21496-1 gain-map metadata.

### KTX2 formats, requests, and feature detection

(r177) `KTX2Loader` supports sRGB variants of ETC2, BCn, and ASTC 4×4.

(r180) `KTX2Loader` adds `VK_FORMAT_ASTC_6x6_SFLOAT_BLOCK_EXT`, RGB9E5, R11G11B10, PVRTC1 RGBA, and BC4/BC5, with BC4/BC5 support also added to the WebGPU backend. The loader also supports `generateMipmaps = true`.

(r181) `KTX2Loader` now sends the headers configured with `setRequestHeader()` when fetching a KTX2 texture.

(r181) Replace `KTX2Loader.detectSupportAsync()` with `detectSupport()` after WebGPU initialization. For setup outside the animation loop, use `await renderer.init()` followed by `loader.detectSupport(renderer)`. [r181](https://github.com/mrdoob/three.js/wiki/Migration-Guide#180--181)

### LUT image flipping

(r175) `LUTImageLoader` takes only the loading manager in its constructor. Set `loader.flip = true` before loading a LUT that needs a vertical flip. [r175](https://github.com/mrdoob/three.js/wiki/Migration-Guide#174--175)

## USD and MaterialX

### MaterialX graph loading

(r179) The MaterialX node importer handles more of the graphs produced by Blender's MaterialX exporter. Retry Blender exports that failed to import on an earlier release. [#31439](https://github.com/mrdoob/three.js/pull/31439)

(2026-10-three-release-notes) `MaterialXLoader` waits for subresources before resolving and exposes `setNodeResolver()` for custom node resolution. It supports scalar and vector displacement, `surface_unlit`, node-graph implementations, and the `hsvadjust`, `facingratio`, `triplanarprojection`, `randomfloat`, and `randomcolor` nodes.

### USD animation and materials

(r185) `USDLoader` preserves USDA animation timing metadata. `USDZExporter` supports animation, meshes with multiple materials, and basic normal scaling. Set `texture.userData.mimeType = 'image/png'` to request PNG for an exported texture.

### USD loading and deprecated USDZLoader

(r183) `USDLoader` loads `.usd` and `.usdc` files and supports animation, OpenPBR Surface materials, polygon holes, and external textures.

(r184) `USDLoader` honors `metersPerUnit` and supports Cube, Sphere, Cylinder, Cone, and Capsule prims, plus MaterialX `UsdPreviewSurface` materials. USD composition also supports camera and light prims.

(r179) Migrate `.usdz` loads from the deprecated `USDZLoader` to `USDLoader`.

(r185) `USDZLoader.parse()` accepts `onLoad` and `onError` callbacks.

### USDZ hierarchy and names

(r179) `USDZExporter` preserves the scene hierarchy in the export and uses object names.

### USDZ visibility filter

(r179) Set `onlyVisible` to `false` when a USDZ export should include hidden objects.

```js
const usdz = await exporter.parseAsync(scene, { onlyVisible: false });
```

## Mesh, CAD, vector, and other asset formats

### Absolute and relative G-code extrusion

(r183) `GCodeLoader` recognizes `M82` for absolute extrusion and `M83` for relative extrusion. The selected mode controls how subsequent `E` values are interpreted.

### Collada polygons and joint instances

(r184) `ColladaLoader` reads `polygons` primitives and resolves `instance_joint` elements.

### FBX texture loading and Z-up conversion

(r177) `FBXLoader` looks up custom texture loaders through its `LoadingManager`. Register these loaders with `manager.addHandler()` for the file names they handle.

(r177) `FBXLoader` recognizes the WebP MIME type for embedded images.

(r184) `FBXLoader` applies a coordinate-system correction when importing Z-up assets. Existing application-level orientation corrections can change the result after upgrading.

### LDraw material reuse and conditional lines

(r177) `LDrawLoader` retains previously loaded materials when loading a model, so later loads can reuse them.

(r170) Remove `LDrawLoader.setConditionalLineMaterial()` setup calls before loading LDraw assets. [r170](https://github.com/mrdoob/three.js/wiki/Migration-Guide#169--170)

### MTL displacement textures

(r174) `MTLLoader` recognizes `disp` entries and uses the referenced texture as the material's displacement map.

### PCD binary field types

(r177) `PCDLoader` decodes binary point data according to the field types in the PCD header.

### PLY attributes and rendering

(r185) `PLYLoader` uses the file's declared types when constructing buffer attributes. `PLYExporter` honors buffer attribute types and can export custom attributes.

(r185) Convert PLY `float64` or `double` attributes to `Float32BufferAttribute` before rendering. For exports that need `uchar` vertex colors, store the color attribute in a `Uint8Array`. [#33622](https://github.com/mrdoob/three.js/pull/33622) · [#33625](https://github.com/mrdoob/three.js/pull/33625)

### SVG loading and shape conversion

(r185) `SVGLoader` adds material helpers and basic gradient support. Stroke widths now account for SVG scale transforms.

(r185) Replace `SVGLoader.createShapes(path)` with `path.toShapes()` on each `ShapePath` loaded from the SVG. [#33503](https://github.com/mrdoob/three.js/pull/33503)

(2026-10-three-release-notes) `SVGLoader` supports plain `href` on SVG reuse elements, as in `<use href="#symbol" />`.

### VOX scene graphs and callback results

(r182) `VOXLoader` accepts version 200 files and supports scene graphs. The `VOXMesh` and `VOXData3DTexture` classes were replaced by factory functions, so update code that constructs or subclasses those types.

(r182) `VOXLoader.load()` now passes a result object containing a scene of parsed meshes to its `onLoad` callback.

### VRML cameras

(r183) `VRMLLoader` supports importing cameras from VRML scenes.
