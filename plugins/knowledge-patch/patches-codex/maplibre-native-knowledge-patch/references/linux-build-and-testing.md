# Linux Build and Rendering Tests

## Rendering targets

### Desktop rendering targets

The Linux target provides C++ libraries and command-line tools for static raster rendering. The GLFW app runs on macOS, Linux, and Windows for local testing and development with the core C++ API. [Platform documentation](https://maplibre.org/maplibre-native/docs/book/platforms/)

## Building with OpenGL

### Linux OpenGL build

On Ubuntu 22.04 or later, the `linux-opengl` preset defaults to Wayland and requires `libegl1-mesa-dev` for that configuration. The build uses vendored SQLite when `libsqlite3-dev` is absent. [Linux build guide](https://maplibre.org/maplibre-native/docs/book/platforms/linux/#build-with-cmake)

```sh
sudo apt install build-essential clang cmake ccache ninja-build pkg-config
sudo apt install libcurl4-openssl-dev libglfw3-dev libuv1-dev libpng-dev \
    libicu-dev libjpeg-turbo8-dev libwebp-dev libegl1-mesa-dev
cmake --preset linux-opengl
cmake --build build-linux-opengl --target mbgl-render
```

## Rendering local archives and headless maps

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

## Running render fixtures

### Linux render fixtures

Run `mbgl-render-test-runner` with `--manifestPath` from the checkout root. Add `--filter` to select one fixture, or omit it to run the full manifest. [Linux render tests](https://maplibre.org/maplibre-native/docs/book/platforms/linux/#running-the-render-tests)

```sh
./build-linux-opengl/mbgl-render-test-runner \
    --manifestPath metrics/linux-clang8-release-style.json \
    --filter render-tests/fill-visibility/visible
```

Each fixture contains `style.json` and `expected.png` under `metrics/integration/render-tests/<feature>/<value>/`. The runner writes `actual.png` and `diff.png` alongside them and puts the HTML summary next to the manifest at `metrics/linux-clang8-release-style.html`. [Linux render tests](https://maplibre.org/maplibre-native/docs/book/platforms/linux/#running-the-render-tests)
