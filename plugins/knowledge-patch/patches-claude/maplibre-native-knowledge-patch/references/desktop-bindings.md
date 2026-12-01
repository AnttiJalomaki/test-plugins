# Desktop bindings

## Node runtime compatibility and installation

Batch attribution: `node-6.1.0`.

### Stable Node runtime versions

The stable `@maplibre/maplibre-gl-native` 6.4.1 package supports Node.js 20, 22, and 24, the release lines established in 6.3.0. [Node changelog](https://github.com/maplibre/maplibre-native/blob/main/platform/node/CHANGELOG.md)

### Node.js 18 minimum

Node 6.1.0 switches to `@mapbox/node-pre-gyp`, which requires Node.js 18 or later. Node.js 16 support ends with this release. [Install dependency change](https://github.com/maplibre/maplibre-native/pull/3381)

### Node.js 26 support in 6.5.0-pre.1

The 6.5.0-pre.1 prerelease adds Node.js 26 support, drops Node.js 20, and uses NAN 2.27.0 to build the native addon. [Runtime support change](https://github.com/maplibre/maplibre-native/pull/4322)

### Prebuilt binaries in 6.3.0

Version 6.3.0 adds Windows ARM64 release binaries and moves the Linux and macOS binary builds to Ubuntu 24.04 and macOS 15, respectively. [Linux and Windows builds](https://github.com/maplibre/maplibre-native/pull/3760) · [macOS build](https://github.com/maplibre/maplibre-native/pull/3863)

### Native addon installer in 6.3.0

Version 6.3.0 switches back to `@acalcutt/node-pre-gyp` for Node.js 24 support. Use that fork if you are reproducing the 6.3.0 package build. [Installer change](https://github.com/maplibre/maplibre-native/pull/3760)

### Source compilation fallback

Version 5.0.0 removes the installer's fallback to compiling from source. Package installs on that release require a compatible prebuilt binary. [Install change](https://github.com/mapbox/mapbox-gl-native/pull/15748)

## Node backends and render lifecycle

Batch attribution: `node-6.1.0`.

### Graphics backends in 6.0.0

The 6.0.0 Node release switches macOS rendering to Metal and Windows and Linux rendering to OpenGL ES 3.0. [Node 6.0.0 changelog](https://github.com/maplibre/maplibre-native/blob/main/platform/node/CHANGELOG.md#600)

### Drawable renderer on Linux and Windows

In Node 6.1.0, Linux and Windows builds switch to the drawable renderer. This release removes the legacy renderer. [Renderer change](https://github.com/maplibre/maplibre-native/pull/3384)

### Repeated renders on macOS Metal

Version 6.2.0 fixes a freeze that could occur after about 32 renders on macOS with Metal. [Render freeze fix](https://github.com/maplibre/maplibre-native/pull/3673)

### Node render options and pixel buffer

`map.render` delivers raw four-channel pixels, with a default size of 512 × 512 at pixel ratio 1. The optional `center` is `[longitude, latitude]`, `bearing` is in degrees counterclockwise from north, and `classes` takes an array of style class names. [Node render API](https://github.com/maplibre/maplibre-native/blob/main/platform/node/README.md#rendering-a-map-tile)

```js
const mbgl = require("@maplibre/maplibre-gl-native");
const sharp = require("sharp");
const map = new mbgl.Map({ ratio: 1 });
map.load(require("./style.json"));
map.render({ bearing: 45, classes: ["night"] }, (error, pixels) => {
  if (error) throw error;
  map.release();
  sharp(pixels, { raw: { width: 512, height: 512, channels: 4 } }).toFile("map.png");
});
```

`map.release()` ends the map's rendering lifetime, and the callback can still use its pixel buffer after the call. [Node render API](https://github.com/maplibre/maplibre-native/blob/main/platform/node/README.md#rendering-a-map-tile)

### Render without an options object

Starting in 5.2.0, use `map.setSize` to set output dimensions separately and call `map.render(callback)` without a render-options object. [Render overload](https://github.com/maplibre/maplibre-native/pull/891)

### Tile rendering mode

Set `new mbgl.Map({ mode: "tile" })` when rendering individual tiles so symbols match across tile boundaries. The default mode is `"static"`. [Node 4.0.0 changelog](https://github.com/maplibre/maplibre-native/blob/main/platform/node/CHANGELOG.md#400)

### Symbol collisions across sources

Set `new mbgl.Map({ crossSourceCollisions: false })` to run symbol collision detection independently for each source. The option defaults to `true`. [Map option](https://github.com/mapbox/mapbox-gl-native/issues/12820)

## Node resource callbacks, logs, and PMTiles

Batch attribution: `node-6.1.0`.

### Optional custom resource callback and response contract

Starting in 5.3.0, the Node `Map` constructor's `request` option is optional. [Constructor change](https://github.com/maplibre/maplibre-native/pull/904)

A constructor `request(req, callback)` handles every map resource and must support the URL schemes the style uses. Return uncompressed bytes with `callback(null, { data })`, optionally adding `modified` and `expires` as `Date` objects and `etag` as a string, or use `callback()` for an empty response and `callback(error)` for a failure. [Node file source API](https://github.com/maplibre/maplibre-native/blob/main/platform/node/README.md#implementing-a-file-source)

```js
const mbgl = require("@maplibre/maplibre-gl-native");
const map = new mbgl.Map({
  request({ url }, callback) {
    fetch(url)
      .then(async (response) => {
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return Buffer.from(await response.arrayBuffer());
      })
      .then((data) => {
        if (data.length === 0) return callback();
        callback(null, { data });
      }, callback);
  }
});
```

### Node resource kinds

Use `req.kind` as a hint for resource handling such as cache selection. The values are `Unknown` (0), `Style` (1), `Source` (2), `Tile` (3), `Glyphs` (4), `SpriteImage` (5), and `SpriteJSON` (6). [Resource kinds](https://github.com/maplibre/maplibre-native/blob/main/include/mbgl/storage/resource.hpp)

### Node log messages

Subscribe to `message` on the imported module to receive log events. Messages can include `class`, `severity`, `code`, and `text`. [Node logging API](https://github.com/maplibre/maplibre-native/blob/main/platform/node/README.md#listening-for-log-events)

```js
const mbgl = require("@maplibre/maplibre-gl-native");
mbgl.on("message", (msg) => {
  if (msg.severity === "ERROR") console.error(msg.class, msg.code, msg.text);
});
```

### PMTiles support in Node (node-6.1.0)

The Node bindings can render styles that use PMTiles archives as tile sources. [PMTiles support](https://github.com/maplibre/maplibre-native/pull/2882)

### PMTiles tile compression

If compressed tiles from a PMTiles archive fail to load on an earlier Node release, try 6.4.1, which updates how PMTiles tile compression is handled. [Compression fix](https://github.com/maplibre/maplibre-native/pull/4159)

## Node image and expression support

### Image options in TypeScript

Starting in 6.3.0, the TypeScript declarations accept the existing `options` argument to `map.addImage`. [Image declaration change](https://github.com/maplibre/maplibre-native/pull/3868)

### Multiple sprite sources

The Node binding supports styles with multiple named sprite sources starting in 5.4.0. [Multiple sprite sources](https://maplibre.org/maplibre-style-spec/sprite/#multiple-sprite-sources)

### WebP decoding on Linux and Windows

Linux and Windows Node builds can decode WebP images starting in 5.3.1. [WebP support](https://github.com/maplibre/maplibre-native/pull/2044)

### Slice and index-of expressions

Use Node binding 5.3.1 or later for styles that rely on the `slice` or `index-of` expression operators. [Expression support](https://github.com/maplibre/maplibre-native/pull/2023)

## Qt compatibility, packages, and source builds

### Qt binding releases

Use the `maplibre/maplibre-native-qt` repository for Qt releases. Stable Qt 3 provides Core, Location, Widgets, and QML integration. [Platform documentation](https://maplibre.org/maplibre-native/docs/book/platforms/)

### Qt 4.0 compatibility

MapLibre Native Qt 4.0 requires Qt 6.5 or newer and drops Qt 5 support. Rendering backend changes break compatibility with 3.x, and the development branch API may change before stable 4.0. [Repository README](https://github.com/maplibre/maplibre-native-qt#qt-support)

### Qt 3 build options

Qt 3.0 was built with Qt 6.5, 6.6, and 6.7 across supported platforms, plus Qt 5.15.2 on macOS, Linux, and Windows. The bindings support static library builds and use as a CMake subproject. [Qt 3.0 release](https://github.com/maplibre/maplibre-native-qt/releases/tag/v3.0.0)

### Recursive submodules for source builds

Initialize submodules recursively before building the bindings from source. [Build instructions](https://github.com/maplibre/maplibre-native-qt#get-and-build)

```sh
git clone https://github.com/maplibre/maplibre-native-qt.git
cd maplibre-native-qt
git submodule update --init --recursive
```

### Qt 3 namespace and CMake package

C++ code uses the `QMapLibre` namespace, and the CMake package exposes `QMapLibre::Core`, `QMapLibre::Location`, and `QMapLibre::Widgets`, corresponding to the `QMapLibre`, `QMapLibreLocation`, and `QMapLibreWidgets` libraries. Point `CMAKE_PREFIX_PATH` at the installation prefix or `QMapLibre_DIR` at its `lib/cmake/QMapLibre` directory. [Qt usage](https://maplibre.org/maplibre-native-qt/docs/md_docs_2Usage.html)

```cmake
find_package(QMapLibre REQUIRED COMPONENTS Widgets)
target_link_libraries(MyApplication PRIVATE QMapLibre::Widgets)
```

### CMake workflow for the bundled examples

After installing `QMapLibre` and configuring CMake to find it, build a bundled Qt 6 example with the `default` workflow preset. [Example build instructions](https://github.com/maplibre/maplibre-native-qt#how-to-use)

```sh
cmake --workflow --preset default
```

### Qt Android multi-ABI builds

Select the installed package for the current `ANDROID_ABI` before calling `find_package`. This example uses `QMapLibre_Android_DIR` as the root of the ABI-specific installations. [Qt usage](https://maplibre.org/maplibre-native-qt/docs/md_docs_2Usage.html)

```cmake
if(ANDROID AND DEFINED ENV{QMapLibre_Android_DIR})
    set(QMapLibre_DIR "$ENV{QMapLibre_Android_DIR}/${ANDROID_ABI}/lib/cmake/QMapLibre")
endif()
```

## Qt QML deployment and map interaction

### Qt 3 QML styles

Use `import MapLibre 3.0` for QML types such as `MapView`. Set styles with the `maplibre.map.styles` plugin parameter, which is also available to C++ callers. [Qt 3.0 release](https://github.com/maplibre/maplibre-native-qt/releases/tag/v3.0.0) · [Qt usage](https://maplibre.org/maplibre-native-qt/docs/md_docs_2Usage.html)

### Qt 3 renderer and development paths

Stable Qt 3.0 requires OpenGL. For local QML runs, set `QSG_RHI_BACKEND=opengl` and, when needed, set `QML_IMPORT_PATH` to the installation's `qml` directory and `QT_PLUGIN_PATH` to its `plugins` directory. [Qt usage](https://maplibre.org/maplibre-native-qt/docs/md_docs_2Usage.html)

### Qt 3 QML deployment

Ship `QMapLibre` and `QMapLibreLocation` with the geoservices plugin under `plugins/geoservices` and the QML module under `qml/MapLibre`. The CMake helper deploys both plugins for the application target. [Qt usage](https://maplibre.org/maplibre-native-qt/docs/md_docs_2Usage.html)

```cmake
find_package(QMapLibre REQUIRED COMPONENTS Location)
target_link_libraries(MyApplication PRIVATE QMapLibre::Location)
qmaplibre_location_setup_plugins(MyApplication)
```

### Qt image source coordinates

Qt 3.0 lets callers change the coordinates of an existing image source. [Qt 3.0 release](https://github.com/maplibre/maplibre-native-qt/releases/tag/v3.0.0)

### Qt widget mouse coordinates

`QMapLibre::GLWidget` adds mouse events that carry map coordinates. [Qt 3.0 release](https://github.com/maplibre/maplibre-native-qt/releases/tag/v3.0.0)

### Qt style with an empty URL

Qt 3.0 allows creation of a `Style` with an empty URL. [Qt 3.0 release](https://github.com/maplibre/maplibre-native-qt/releases/tag/v3.0.0)

## Linux and GLFW rendering tools

### Desktop rendering targets

The Linux target provides C++ libraries and command-line tools for static raster rendering. The GLFW app runs on macOS, Linux, and Windows for local testing and development with the core C++ API. [Platform documentation](https://maplibre.org/maplibre-native/docs/book/platforms/)

### Linux OpenGL build

On Ubuntu 22.04 or later, the `linux-opengl` preset defaults to Wayland and requires `libegl1-mesa-dev` for that configuration. The build uses vendored SQLite when `libsqlite3-dev` is absent. [Linux build guide](https://maplibre.org/maplibre-native/docs/book/platforms/linux/#build-with-cmake)

```sh
sudo apt install build-essential clang cmake ccache ninja-build pkg-config
sudo apt install libcurl4-openssl-dev libglfw3-dev libuv1-dev libpng-dev \
    libicu-dev libjpeg-turbo8-dev libwebp-dev libegl1-mesa-dev
cmake --preset linux-opengl
cmake --build build-linux-opengl --target mbgl-render
```

### Render a local MBTiles archive

To render an MBTiles archive directly, set the source's `url` in `style.json` to an absolute archive URL such as `mbtiles:///data/zurich_switzerland.mbtiles`. Pass the local style to `mbgl-render` to write the PNG. [Local tiles example](https://maplibre.org/maplibre-native/docs/book/platforms/linux/#using-your-own-styletiles)

```sh
./build-linux-opengl/bin/mbgl-render --style style.json --output out.png
```

### Headless Linux rendering

If `mbgl-render` reports `Failed to open X display.` on a headless host, install `xvfb` and `xauth` and launch it with `xvfb-run -a`. [Headless rendering](https://maplibre.org/maplibre-native/docs/book/platforms/linux/#headless-rendering)

```sh
xvfb-run -a ./build-linux-opengl/bin/mbgl-render \
    --style https://raw.githubusercontent.com/maplibre/demotiles/gh-pages/style.json \
    --output out.png
```

### Linux render fixtures

Run `mbgl-render-test-runner` with `--manifestPath` from the checkout root. Add `--filter` to select one fixture, or omit it to run the full manifest. [Linux render tests](https://maplibre.org/maplibre-native/docs/book/platforms/linux/#running-the-render-tests)

```sh
./build-linux-opengl/mbgl-render-test-runner \
    --manifestPath metrics/linux-clang8-release-style.json \
    --filter render-tests/fill-visibility/visible
```

Each fixture contains `style.json` and `expected.png` under `metrics/integration/render-tests/<feature>/<value>/`. The runner writes `actual.png` and `diff.png` alongside them and puts the HTML summary next to the manifest at `metrics/linux-clang8-release-style.html`. [Linux render tests](https://maplibre.org/maplibre-native/docs/book/platforms/linux/#running-the-render-tests)
