# Raster Processing

Source annotations identify the supplied guidance; product versions stated in the text retain their original scope.

- [Warping, bounds and destination initialization](#warping-bounds-and-destination-initialization)
- [VRT mosaics and pixel functions](#vrt-mosaics-and-pixel-functions)
- [Resampling, overviews, nodata and masks](#resampling-overviews-nodata-and-masks)
- [Terrain, contouring, rasterization and gridding](#terrain-contouring-rasterization-and-gridding)
- [Raster I/O, statistics, tiling and metadata](#raster-io-statistics-tiling-and-metadata)

## Warping, bounds and destination initialization

### Automatic warp working types

*Source: `3.12.3`.*

When the working type is unspecified, `GDALWarpResolveWorkingDataType()` considers the raster bands' data types before defaulting to `Byte`.

### Band scale and offset in warps

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.3 carries source band scale and offset metadata into `gdalwarp` output, preserving the calibration associated with the raster samples.

### Band units in vertical shifts

*Source: `3.13.1`.*

When warping between two 3D CRSs with a vertical shift, `gdalwarp` skips copying the source raster band's unit type to the output band.

### Blank borders in warps with geolocation arrays

*Source: `3.13.1`.*

`gdalwarp` restores correct blank-border detection, including for rasters warped using geolocation arrays.

### Blank borders on explicitly bounded aligned warps

*Source: `gdal-3.11.3-past-releases-part-001`.*

Starting in GDAL 3.8.4, `gdalwarp` skips blank-edge detection when `-tap` and `-te` are both given. This keeps blank edge rows and columns within the requested, aligned extent.

### Cancelling multithreaded warps

*Source: `3.12.4`.*

Multithreaded warps respond more reliably when the progress callback requests cancellation.

### Cutline grid alignment

*Source: `gdal-3.10.2-past-releases-part-003`.*

In GDAL 3.0, `gdalwarp -crop_to_cutline` with `-tr` stops rounding the cutline extent to the source grid. Combining these options with `-wo CUTLINE_ALL_TOUCHED=TRUE` implies `-tap`, aligning the result to the target grid even for cutlines smaller than one pixel.

### Default threading for raster reprojection

*Source: `3.12.0`.*

`gdal raster reproject` defaults to `ALL_CPUS` for `--num-threads`. Use `-j 1` to request a single thread.

### Direct reprojection to COG

*Source: `3.11.2`.*

`gdalwarp -of COG` can reproject directly to a Cloud Optimized GeoTIFF again after a regression in 3.11.0.

```sh
gdalwarp -t_srs EPSG:3857 -of COG input.tif output.tif
```

### Exclusions during average warping

*Source: `gdal-3.10.3-past-releases-part-001`.*

Use `EXCLUDED_VALUES` to omit a pixel value or multiband tuple from the average and `NODATA_VALUES_PCT_THRESHOLD` to control when nodata or transparent source pixels yield a nodata result. For example, run `gdalwarp -r average -tr 30 30 -wo 'EXCLUDED_VALUES=(0,0,0)' -wo NODATA_VALUES_PCT_THRESHOLD=50 rgb.tif coarse.tif` on a three-band source.

### Geographic warps with a shifted world extent

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7.2 preserves world-spanning bounds outside the −180° to 180° longitude range during geographic-to-geographic warps. A global raster using 0° to 360° longitudes can retain that extent.

### Global raster reprojection

*Source: `3.11.4`.*

Warping handles large sources such as global WMTS rasters. When reprojecting a source that spans at least 360° of longitude to Web Mercator, GDAL skips automatic `CENTER_LONG` insertion.

### Integer values in mode-resampled warps

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.0 preserves original values when `gdalwarp -r mode` resamples signed or unsigned 32-bit and 64-bit integers. Mode resampling also accounts for NaN input values.

### Lanczos warping with sparse valid pixels

*Source: `3.13.1`.*

Lanczos warping applies the same resampling rule when fewer than half of the source pixels in its window are valid. This can change pixel values near nodata regions.

### Matching a reference raster during reprojection

*Source: `gdal-3.13.2-past-releases-part-001`.*

GDAL 3.13 adds `--like` to `gdal raster reproject` so a reference raster can define the target grid. Run `gdal raster reproject --like reference.tif input.tif aligned.tif`.

### Multiband warp nodata and alpha

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.4 defaults to `UNIFIED_SRC_NODATA=PARTIAL` when nodata comes from the source bands. Each band is masked independently and an all-nodata pixel also becomes transparent in a destination alpha band. Set `-wo UNIFIED_SRC_NODATA=NO` to reproduce the earlier per-band behavior.

### OpenCL warping at runtime

*Source: `gdal-3.10.3-past-releases-part-001`.*

From GDAL 3.7, an OpenCL-enabled build leaves OpenCL warping disabled by default at runtime. Opt in with `gdalwarp -wo USE_OPENCL=YES -r bilinear input.tif output.tif` or set the `GDAL_USE_OPENCL` configuration option.

### Preserving premultiplied alpha

*Source: `gdal-3.11.3-past-releases-part-001`.*

GDAL 3.11 preserves the premultiplied alpha designation of a source TIFF when warping it or writing it as a GeoTIFF or COG.

### Removed warper backend and utilities

*Source: `3.11.0`.*

The OpenCL warper and the unofficial `gdalwarpsimple` and `ogrdissolve` utilities were removed.

### Source masks and nodata in warping

*Source: `3.12.0`.*

When a warp source has nodata and a per-dataset mask, the warper uses the nodata value, ignores the mask, and emits a warning.

### Target bounds in a different CRS

*Source: `3.11.1`.*

When `gdalwarp` receives both `-te` and `-te_srs`, it uses `OGRCoordinateTransformation::TransformBounds()` to compute the bounds in the target CRS. This accounts for transformed edges when reprojection curves them.

### Temporary files for cloud warp output

*Source: `gdal-3.12.3-past-releases-part-001`.*

When `gdalwarp` writes through a driver's `CreateCopy()` method, GDAL 3.11.1 uses a temporary path for the intermediate dataset. With the default temporary directory, the intermediate stays local even when the output is on `/vsis3/`.

### Thin-plate spline warp padding

*Source: `3.11.4`.*

`gdalwarp -tps` defaults to `-wo SOURCE_EXTRA=5`, adding five pixels of padding around the source window.

### Transformer options for automatically warped VRTs

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 adds `GDALAutoCreateWarpedVRTEx()`, which takes a transformer option list after the warp options argument. For example, pass `GDALAutoCreateWarpedVRTEx(src, nullptr, dstWkt, GRA_Bilinear, 0.0, nullptr, transformerOptions)` to configure the coordinate transformer when creating the VRT.

### Warnings for unknown warp options

*Source: `gdal-3.11.5-past-releases-part-001`.*

GDAL 3.11 warns about unknown warp and transformer option names. In `gdalwarp` this applies to settings passed through `-wo` and `-to`.

### Warp destination initialization

*Source: `3.13.0`.*

`gdalwarp` now fails for `INIT_DEST=NO_DATA` when no destination nodata value is set. The warp option `RESET_DEST_PIXELS=YES` clears the entire existing output to destination nodata or zero and is supported by `gdalwarp` and `gdal raster reproject`.

```sh
gdalwarp -wo RESET_DEST_PIXELS=YES input.tif existing.tif
```

### Warp initialization without nodata

*Source: `3.11.5`.*

With `INIT_DEST=NO_DATA` and no destination nodata value, the warper emits a warning and initializes the destination buffer to zero. This condition no longer returns `CE_Failure`.

### Warp memory units

*Source: `gdal-3.10.2-past-releases-part-001`.*

In 3.10, `gdalwarp -wm` accepts memory units. For example, run `gdalwarp -wm 1G -t_srs EPSG:3857 input.tif output.tif`.

### Warp resolution with explicit target bounds

*Source: `gdal-3.13.0-past-releases-part-002`.*

When `gdalwarp -te` sets the output extent, GDAL 3.9 determines the target resolution independently of the source extent. Specify `-tr` as well when the output pixel size must be exact.

### Warp resolution without reprojection

*Source: `gdal-3.12.0-past-releases-part-002`.*

From GDAL 3.7, `gdalwarp` preserves input resolution by default when no reprojection is involved. To retain the earlier square-pixel behavior, run `gdalwarp -tr square input.tif output.tif`.

### Warping empty source windows

*Source: `3.10.3`.*

Warping with the MEM driver handles empty source windows when the nodata value is nonzero.

### Warping into a selected destination band

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7 adds `-srcband` (also `-b`) and `-dstband` to `gdalwarp`. For example, `gdalwarp -srcband 1 -dstband 3 red.tif rgb.tif` writes the warped source band into band 3 of an existing destination.

## VRT mosaics and pixel functions

### Absolute paths in legacy VRT mosaics

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.12.0 adds `-write_absolute_path` to `gdalbuildvrt`. For example, run `gdalbuildvrt -write_absolute_path mosaic.vrt a.tif b.tif` to store absolute source paths.

### All source bands in separate-band VRT builds

*Source: `gdal-3.11.4-past-releases-part-001`.*

`gdalbuildvrt -separate` in GDAL 3.8 adds every band of every input by default. Use `gdalbuildvrt -separate -b 1 stack.vrt first.tif second.tif` to keep one band per input.

### Alpha from a source mask in a VRT

*Source: `3.12.0`.*

When a source has a per-dataset mask, `gdalbuildvrt -addalpha` uses that mask as its alpha content, preserving the mask's transparency inside the source footprint.

### Band metadata in VRT mosaics

*Source: `gdal-3.13.0-past-releases-part-001`.*

In GDAL 3.13.0, `gdalbuildvrt` preserves band descriptions and band metadata in the resulting VRT.

### Building overviews on a new VRT

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 allows `BuildOverviews()` on the dataset returned by `GDALBuildVRT()`. In Python, call `gdal.BuildVRT("mosaic.vrt", ["west.tif", "east.tif"]).BuildOverviews("AVERAGE", [2, 4])`.

### Choosing a subdataset through a VRT URL

*Source: `gdal-3.12.2-past-releases-part-001`.*

GDAL 3.9.0 accepts `sd` to select a subdataset by number and `sd_name` to select one by name. For example, `gdalinfo 'vrt://climate.nc?sd=2'` inspects the second subdataset.

### Commas and required inputs in raster calculations

*Source: `3.11.1`.*

`gdal raster calc` requires input datasets and accepts commas inside a single formula argument, such as `'--calc=sum(A,B)'`.

```sh
gdal raster calc -i A=a.tif -i B=b.tif '--calc=sum(A,B)' -o sum.tif
```

### Compositing overlapping VRT sources with masks

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.3 allows an overlapping source's mask to control which pixels it contributes to a VRT mosaic. Add `<UseMaskBand>true</UseMaskBand>` inside the source's `<ComplexSource>` so masked pixels leave earlier sources visible.

### Cropping through a VRT URL

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.8 lets `vrt://` URLs specify source and projected windows, resampling, and output resolution. Use `gdalinfo 'vrt://scene.tif?srcwin=0,0,512,512'` to open a 512 by 512 window on a sufficiently large raster.

### Deferred VRT source opening without SourceProperties

*Source: `gdal-3.11.2-past-releases-part-002`.*

In GDAL 3.4, a VRT can defer opening a source even if the source element omits `<SourceProperties>`. Hand-written VRTs can leave out this description of the source dimensions, data type, and block size.

### Derived VRT band functions

*Source: `3.12.0`.*

VRT pixel functions handle nodata and include `mean`, `median`, `geometric_mean`, `harmonic_mean`, `mode`, `argmin`, and `argmax`. The `min` and `max` functions accept an optional constant argument `k`, and derived-band expressions can use `_CENTER_X_` and `_CENTER_Y_`.

### Floating-point remainder in VRT expressions

*Source: `gdal-3.12.4-past-releases-part-001`.*

GDAL 3.12.0 adds `fmod` to the muparser dialect for VRT expressions. For a source named `angle`, use `fmod(angle, 360)` to compute the floating-point remainder.

### Formula validation for deferred raster calculations

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.0 validates `gdal raster calc` formulas when producing VRT, GDALG, or streamed output. Invalid formulas can be detected when building the calculation, before a consumer reads its pixels.

### Implicit overviews for derived VRT bands

*Source: `3.12.4`.*

`VRTDerivedRasterBand` can create implicit overviews for derived bands.

### In-memory sources for VRT mosaics

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 lets `GDALBuildVRT()` take open MEM datasets and VRTs that have yet to be written to disk. In Python, pass open handles directly with `gdal.BuildVRT("", [west, east])`.

### Inline raster VRT sources

*Source: `3.11.0`.*

Place a nested `<VRTDataset>` directly inside a `<SimpleSource>` or `<ComplexSource>` in place of its `<SourceFilename>`.

### Materializing virtual VRT overviews

*Source: `gdal-3.10.2-past-releases-part-002`.*

Use `gdaladdo --config VRT_VIRTUAL_OVERVIEW YES mosaic.vrt 2 4` to declare explicit virtual overviews in a VRT. GDAL 3.2 adds this mode.

### Missing inputs in strict VRT builds

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.4.2 and 3.5 treat missing source datasets as errors when building a VRT in strict mode. Use `gdalbuildvrt -strict mosaic.vrt tile-a.tif tile-b.tif` to require both source files.

### Named arguments for native VRT pixel functions

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.4 lets native C++ derived-band pixel functions receive named arguments from the VRT. For a registered function that accepts a gain argument, add `<PixelFunctionArguments gain="2"/>` to its derived raster band.

### Named sources in the VRT schema

*Source: `3.12.1`.*

The VRT XML schema accepts the `name` attribute on source elements, allowing schema validation of VRTs with named sources.

### Native VRT pixel functions

*Source: `3.11.0`.*

VRTs can evaluate expressions in a native pixel function and remap values with the `reclassify` pixel function. Build with `muparser` for expression support and add the optional header-only `exprtk` dependency for advanced expressions.

### Nested inputs for raster calculations

*Source: `3.12.1`.*

`gdal raster calc` accepts a nested pipeline as a raster input, so it can calculate directly on the result of earlier processing steps.

### Nodata on pansharpened VRT overviews

*Source: `3.11.5`.*

A pansharpened VRT's overview bands inherit nodata from the corresponding full-resolution bands.

### Normalized differences in raster VRTs

*Source: `gdal-3.12.1-past-releases-part-002`.*

In GDAL 3.8, set `<PixelFunctionType>norm_diff</PixelFunctionType>` on a derived VRT band with two sources to compute `(first - second) / (first + second)`.

### Out-of-range nodata in separate-band VRT builds

*Source: `3.13.1`.*

`gdalbuildvrt -separate` warns when a nodata value falls outside the range of its band's data type.

### Pansharpened VRTs on disk

*Source: `3.12.2`.*

Pansharpened VRTs can be saved to disk when the panchromatic and multispectral inputs have different extents. Pansharpening also checks the inputs' vertical orientation correctly.

### Pixel functions for raster mosaics

*Source: `3.12.0`.*

Pass `--pixel-function` to combine overlapping source pixels and `--pixel-function-arg` to supply function arguments. Use `--absolute-path` with `gdal raster mosaic` or `gdal raster stack` to write absolute source paths.

```sh
gdal raster mosaic --pixel-function=mean a.tif b.tif mean.vrt
```

### Processed VRT output bands

*Source: `3.11.0`.*

A `VRTProcessedDataset` can declare an `<OutputBands>` element to set the number and data type of its output bands.

### Processing steps in a VRT

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.9 adds `VRTProcessedDataset` for chaining processing steps across raster bands. Supported steps include `BandAffineCombination` for band arithmetic, `LUT` for lookup tables, `LocalScaleOffset`, and `Trimming`.

### Raster band algebra

*Source: `3.12.0`.*

The C, C++, and Python APIs support arithmetic and comparisons on raster bands. The C++ API provides `AsType()` for type conversion and functions such as `gdal::sqrt()`, `gdal::mean()`, and `gdal::IfThenElse()` for expressions.

### Raster calculation dialects

*Source: `3.12.0`.*

`gdal raster calc` handles nodata and adds `--flatten`. Use `--dialect=builtin` to compute one band from all bands of a single input, or select `--dialect=muparser` for muparser expressions.

### Raster calculation input names

*Source: `gdal-3.12.3-past-releases-part-001`.*

GDAL 3.12.0 requires each named input to `gdal raster calc` to have a distinct, valid identifier for use in formulas.

```sh
gdal raster calc -i nir=nir.tif -i red=red.tif '--calc=nir-red' -o difference.tif
```

### Raster calculations without geotransforms

*Source: `3.12.3`.*

`gdal raster calc` accepts source rasters that have no geotransform.

### Raster editing after an anonymous VRT

*Source: `3.12.4`.*

`gdal raster edit` can follow a pipeline step that returns an anonymous VRT, so that intermediate dataset can be edited in the pipeline.

### Raw VRT band enablement

*Source: `3.12.0`.*

Set the CMake option `-DGDAL_VRT_ENABLE_RAWRASTERBAND=OFF` to build without raw VRT bands. In a build that includes them, set the runtime option `GDAL_VRT_ENABLE_RAWRASTERBAND=NO` to disable them.

### Relative source paths in calculated VRTs

*Source: `gdal-3.13.0-past-releases-part-001`.*

In GDAL 3.13.0, `gdal raster calc` can store source references relative to the output VRT. Keep the sources in the same relative locations when moving the VRT.

### Scale and offset in processed VRTs

*Source: `3.10.1`.*

A processed VRT reads scale and offset from its source dataset, so source calibration is available to processing steps.

### Scaling and typing rasters through VRT URLs

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.7 adds translation options to the `vrt://` query string, including `ot`, `scale`, `exponent`, `a_scale`, and `a_offset`. For example, `gdalinfo 'vrt://image.tif?ot=Float32&a_scale=0.1'` exposes a Float32 raster with band scale metadata of 0.1.

### Selecting bands with a VRT URL

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 introduces the `vrt://` band selector. Run `gdalinfo 'vrt://scene.tif?bands=3,2,1'` to open an on-the-fly VRT with the bands in that order.

### Skipping unused inputs to a derived VRT band

*Source: `gdal-3.11.2-past-releases-part-002`.*

In GDAL 3.7, add `<SkipNonContributingSources>true</SkipNonContributingSources>` inside a derived VRT raster band to omit sources that do not contribute to the requested window. Enable it when the pixel function can accept a varying number of inputs.

### Source overviews in VRTs

*Source: `3.11.2`.*

A single-source VRT exposes all of its source dataset's overviews regardless of their dimensions.

### Strided reads from derived VRT bands

*Source: `gdal-3.12.3-past-releases-part-001`.*

In GDAL 3.12.3, derived VRT bands honor the output line stride when initializing samples to zero. This applies when `nLineSpace` differs from `nBufXSize * nPixelSpace`, as with padding between rows.

### Transposing rasters through a VRT URL

*Source: `gdal-3.12.2-past-releases-part-001`.*

GDAL 3.12.0 adds the `transpose` query option to `vrt://` URLs. Use `gdal_translate 'vrt://image.tif?transpose=true' transposed.tif` to swap rows and columns.

### Validating deferred raster reclassification

*Source: `gdal-3.12.2-past-releases-part-001`.*

In GDAL 3.12.0, `gdal raster reclassify` validates the mapping when creating VRT or GDALG output. Invalid mappings fail during output creation.

### Virtual overviews in pansharpened VRTs

*Source: `3.11.2`.*

Pansharpened VRTs can generate virtual overviews when their source bands have different numbers of overviews.

### VRT block sizes in mosaics

*Source: `gdal-3.11.1-past-releases-part-001`.*

The VRT driver accepts `BLOCKXSIZE` and `BLOCKYSIZE` at creation from GDAL 3.7, and `gdalbuildvrt` accepts `-co` from 3.10. Set the mosaic's block size with `gdalbuildvrt -co BLOCKXSIZE=256 -co BLOCKYSIZE=256 mosaic.vrt tile.tif`.

### VRT mosaic resolution checks

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.11 adds `gdalbuildvrt -resolution same` to check that all inputs have identical pixel sizes. Use `gdalbuildvrt -resolution compatible mosaic.vrt a.tif b.tif` to choose a common divisor of the source pixel sizes, such as 0.2 for inputs at 0.4 and 0.6.

### VRT nodata from a source mask

*Source: `gdal-3.10.2-past-releases-part-001`.*

`gdalbuildvrt` can use the source mask to set pixel values to nodata through a `NoDataFromMaskSource` element. For example, `gdalbuildvrt -vrtnodata 0 -nodata_max_mask_threshold 0 mosaic.vrt tile.tif` maps pixels whose source mask is zero to nodata.

### VRT pixel functions and block option

*Source: `3.13.0`.*

VRT derived bands support the `area`, `quantile`, and `round` pixel functions. The `vrt://` connection protocol accepts a `block` option.

### VRT reads at fractional source boundaries

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.1 disables multithreaded VRT reads when neighboring sources meet off the integer output grid. This keeps boundary pixels consistent across repeated reads.

## Resampling, overviews, nodata and masks

### Attaching existing overviews

*Source: `3.12.0`.*

`GDALDataset::AddOverviews()` adds existing overview datasets. In the CLI, `gdal raster overview add --overview-src=coarse.tif image.tif` supplies an overview source, and `--co` passes overview creation options.

### Chunk boundaries in sum resampling

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.1 corrects chunk-boundary artifacts in `gdalwarp -r sum`. Recompute affected outputs when using sum resampling to aggregate quantities across pixels.

### Contouring an all-nodata raster

*Source: `3.12.2`.*

Contour generation succeeds and returns an empty layer for an input raster made entirely of nodata.

### Destination nodata with unified source nodata

*Source: `3.12.2`.*

With `UNIFIED_SRC_NODATA=YES`, warping preserves valid results that were previously adjusted away from the destination nodata value. A nodata match in one source band alone does not invalidate a multiband source pixel in this mode.

### Exact nearest-neighbor overview samples

*Source: `gdal-3.12.3-past-releases-part-001`.*

When building nearest-neighbor overviews, GDAL 3.9.3 preserves the source sample values exactly. This includes `Int64` and `UInt64` values outside the exact integer range of `Float64`.

### Exact nodata matching for integer statistics

*Source: `3.13.2`.*

On integer rasters, `ComputeRasterMinMax()` and `GetHistogram()` require an exact match to the band’s nodata value when deciding whether to exclude a sample as nodata.

### Excluded values and nodata thresholds in raster tiles

*Source: `3.11.1`.*

`gdal raster tile` accepts `--excluded-values`, `--excluded-values-pct-threshold`, and `--nodata-values-pct-threshold` from `gdal2tiles`. With average resampling, the percentage settings control when excluded values or nodata determine the output pixel.

```sh
gdal raster tile --resampling average --excluded-values=0,0,0   --excluded-values-pct-threshold=50 --nodata-values-pct-threshold=75 rgb.tif tiles/
```

### Homography GCP transforms on overviews

*Source: `3.12.3`.*

The homography GCP transformer scales coordinates correctly when warping from an overview, fixing a regression introduced in 3.11.0.

### LERC error bounds on overviews

*Source: `gdal-3.10.3-past-releases-part-001`.*

Set `MAX_Z_ERROR_OVERVIEW` to give overview pixels a separate LERC error bound. For example, use `gdal_translate -of COG -co COMPRESS=LERC -co MAX_Z_ERROR=0.1 -co MAX_Z_ERROR_OVERVIEW=1 dem.tif dem-cog.tif`.

### Mode resampling ties and pixel coverage

*Source: `3.11.0`.*

Warp mode resampling counts source pixel coverage and accepts `-1` as a mode value. Use the `MODE_TIES` warp option to control how equally frequent values are resolved.

### Multiband nodata after band selection

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.12.0 drops the dataset-level `NODATA_VALUES` metadata item when `gdal_translate` selects a subset of bands or changes their order. Code that relies on tuple-based nodata should check the output metadata after a band selection.

### NaN in half-precision mode resampling

*Source: `3.11.4`.*

Mode resampling in `RasterIO()` and overview generation accounts for NaN values in `Float16` and `CFloat16` data.

### Nearest-neighbor nodata filling

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.9 adds nearest-neighbor interpolation to `GDALFillNodata()`. For example, use `gdal.FillNodata(band, None, 10, 0, options=["INTERPOLATION=NEAREST"])` to fill gaps in a categorical band without creating intermediate class values.

### Nodata in point queries

*Source: `3.11.2`.*

`gdallocationinfo` handles band nodata values again after a regression in 3.10.0.

### Nodata when translating to a different type

*Source: `3.11.0`.*

`gdal_translate` copies source nodata only if the output data type can represent that value exactly. Check the output metadata when converting to a narrower type.

### Overview creation with no resampling

*Source: `3.11.1`.*

The unified CLI accepts `none` as a resampling setting for overview creation. For example, run `gdal raster overview add -r none image.tif`.

### Overview selection during resampling

*Source: `gdal-3.10.3-past-releases-part-001`.*

GDAL 3.9 changes how raster reads select an overview when resampling with a method other than nearest neighbour. Use `GDAL_OVERVIEW_OVERSAMPLING_THRESHOLD` to control how coarse an overview GDAL can select relative to the requested resolution.

### Padded buffers for byte nodata masks

*Source: `3.11.4`.*

Reads from a Byte band's nodata mask support buffers whose line spacing exceeds the requested buffer width. This restores behavior that regressed in 3.10.0.

### Raster statistics honor mask bands

*Source: `gdal-3.11.1-past-releases-part-001`.*

Starting in GDAL 3.7, `ComputeRasterMinMax()`, `ComputeStatistics()`, and `GetHistogram()` account for the raster mask band. Masked samples can change those results even for a band with no nodata value.

### Rebuilding an existing set of overviews

*Source: `gdal-3.11.1-past-releases-part-001`.*

Starting in GDAL 3.9, `gdaladdo image.tif` can rebuild the existing overview levels without listing their factors. It can reuse the resampling method saved in GeoTIFF `RESAMPLING` metadata when `-r` is omitted.

### Refreshing overviews by area

*Source: `gdal-3.10.2-past-releases-part-001`.*

Use `--partial-refresh-from-projwin` to refresh existing overviews within a window in georeferenced coordinates, as in `gdaladdo --partial-refresh-from-projwin 0 1000 1000 0 mosaic.vrt`. Use `--partial-refresh-from-source-extent` with a comma-separated filename list to use the extents of specific sources.

### Removed fill-nodata mask switch

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.4 removes `gdal_fillnodata.py -nomask`. Omit the old switch to use the default mask behavior.

### Resampling bands with NaN nodata

*Source: `3.12.4`.*

Bilinear, cubic, cubic spline, and Lanczos resampling handle NaN pixels as nodata when the source band declares NaN as its nodata value.

### RMS overview values

*Source: `gdal-3.12.3-past-releases-part-001`.*

GDAL 3.12.3 corrects the normalization used for root-mean-square overview resampling. Rebuild stored RMS overviews with 3.12.3 to apply the corrected calculation.

### Source overviews in raster tiling

*Source: `3.13.1`.*

`gdal raster tile` automatically selects a suitable source overview when available.

### Viewshed masks

*Source: `3.12.0`.*

`gdal raster viewshed` supports masking by horizontal angle, pitch, and minimum distance.

## Terrain, contouring, rasterization and gridding

### Additive rasterization of overlapping parts

*Source: `gdal-3.11.3-past-releases-part-001`.*

From GDAL 3.7.3, the `MERGE_ALG=ADD` rasterization mode burns a pixel only once for a given geometry, even when multiple parts of that geometry cover it. With `gdal_rasterize -add`, separate features can still contribute to the same pixel.

### Automatic terrain scaling

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.11 derives the scale for `gdaldem hillshade` and `gdaldem slope` from the CRS and elevation units when scale is unspecified. Pass separate horizontal and vertical pixel-axis scales with `gdaldem hillshade dem.tif shade.tif -xscale 85000 -yscale 111120` when you need explicit ratios.

### Contour transaction intervals

*Source: `gdal-3.10.2-past-releases-part-001`.*

`gdal_contour` flushes transactions every 100,000 features by default. Change the interval with `-gt`, as in `gdal_contour -i 10 -gt 10000 dem.tif contours.gpkg`.

### Contouring a constant raster

*Source: `3.10.1`.*

`GDALContourGenerateEx()` returns `CE_None` for constant-valued rasters, restoring the success result for this input after the 3.10.0 regression.

### Cumulative viewsheds

*Source: `gdal-3.10.2-past-releases-part-001`.*

`gdal_viewshed` can accumulate visibility across a grid of observer positions. Run `gdal_viewshed -om CUMUL -os 50 dem.tif visibility.tif` to use an observer spacing of 50 raster cells.

### Default output type for rasterizing 64-bit attributes

*Source: `gdal-3.11.3-past-releases-part-001`.*

From GDAL 3.9.2, `gdal_rasterize -a` defaults to an `Int64` raster only when the burn field is `Int64` and the output driver supports that type.

### Fixed and generated contour levels

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.10 lets `gdal_contour` combine `-fl` with interval or exponential levels. For example, `gdal_contour -fl 125 -i 10 dem.tif contours.gpkg` requests the 125-unit contour alongside the regular 10-unit contours.

### Float64 polygonization

*Source: `3.12.1`.*

`GDALFPolygonize()` compares `Float64` pixels at their native precision. Adjacent values that differ only beyond `Float32` precision can form separate polygons.

### Line of sight across an elevation raster

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.9 adds `gdal.IsLineOfSightVisible()` to test visibility between endpoints over a raster band. It operates on endpoints given in raster pixel coordinates with elevations.

### Line of sight at the terrain surface

*Source: `gdal-3.13.0-past-releases-part-001`.*

GDAL 3.13.0 treats a point exactly on the terrain surface as visible in `GDALIsLineOfSightVisible()`.

### Lossless rasterization of Int64 fields

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.5 can burn an Int64 attribute into an Int64 raster without losing precision for values above the exact integer range of Float64. Request that type explicitly with `gdal_rasterize -l parcels -a parcel_id -ot Int64 -tr 10 10 parcels.gpkg ids.tif`.

### Per-quadrant controls with inverse-distance gridding

*Source: `gdal-3.12.0-past-releases-part-001`.*

In GDAL 3.11.0, `gdal_grid` passes `min_points_per_quadrant` and `max_points_per_quadrant` through when an `invdist` request uses the nearest-neighbor inverse-distance implementation. For example, use `gdal_grid -a invdist:radius=500:max_points_per_quadrant=4 points.gpkg grid.tif`.

### Potentially visible viewshed cells

*Source: `gdal-3.13.0-past-releases-part-001`.*

GDAL 3.13.0 adds support for identifying potentially visible cells in viewshed analysis.

### Raster zonal statistics

*Source: `3.12.0`.*

Use `gdal raster zonal-stats` to summarize raster cell values by zone. Use `gdal raster as-features` when you need raster pixels as vector features for subsequent vector processing.

### Rasterization dimensions

*Source: `3.13.0`.*

Set either output dimension to zero to have rasterization derive that dimension from the other dimension and the input extent. In `gdal vector rasterize`, `--tap` requires `--resolution`.

### Rasterizing into typed and strided buffers

*Source: `gdal-3.12.1-past-releases-part-003`.*

GDAL 3.0 lets `GDALRasterizeLayersBuf()` burn into buffers of any GDAL raster data type with explicit pixel and line spacing. For a padded UInt16 buffer, pass `GDT_UInt16`, a two-byte pixel stride, and the actual row stride in bytes.

### Terrain analysis on south-up and rotated rasters

*Source: `3.11.5`.*

`gdaldem` computes aspect, TPI, and TRI correctly for rasters with non-north-up geotransforms. The correction also covers hillshade, slope, and roughness for rotated rasters.

### Viewshed curvature defaults

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.4 changes the Earth default for `gdal_viewshed -cc` to `0.85714` to account for atmospheric refraction. GDAL 3.6 uses `1.0` by default for a non-Earth CRS.

### Viewshed minimum elevations

*Source: `3.11.4`.*

In `DEM` output mode, `gdal_viewshed` uses the input terrain elevation as the lower bound for each output cell.

### Viewshed observers beyond the source extent

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.10.0 allows `gdal_viewshed` to place the observer outside the input raster on any side.

### Viewshed values outside the analysis range

*Source: `3.12.3`.*

In `DEM` and `GROUND` output modes, the value written to pixels outside the analysis range can be outside the Byte range of 0–255.

### Zero and negative hillshade azimuths

*Source: `3.10.3`.*

`gdaldem` accepts zero and negative values for `-az`. For example, run `gdaldem hillshade dem.tif shade.tif -az -45`.

### Zones outside the raster

*Source: `3.12.1`.*

`gdal raster zonal-stats` can process a zone layer containing polygons entirely outside the raster extent without an extent error for those polygons.

## Raster I/O, statistics, tiling and metadata

### Adding an existing buffer to a MEM raster

*Source: `migration-guide`.*

The GDAL 3.10 migration path for caller-owned buffers is to create a zero-band MEM dataset and call `AddBand()` with the buffer address and the pixel and line strides in bytes. Keep the buffer alive until the dataset is closed.

```python
import ctypes
from osgeo import gdal

gdal.UseExceptions()
pixels = (ctypes.c_ubyte * 4)(1, 2, 3, 4)
ds = gdal.GetDriverByName("MEM").Create("", 2, 2, 0)
ds.AddBand(gdal.GDT_Byte, options=[
    f"DATAPOINTER=0x{ctypes.addressof(pixels):x}",
    "PIXELOFFSET=1",
    "LINEOFFSET=2",
])
```

### Appending raster subdatasets

*Source: `3.11.0`.*

A driver that supports the `APPEND_SUBDATASET=YES` creation option advertises `GDAL_DCAP_CREATE_SUBDATASETS`. `gdal_translate` checks for append support before trying to add a subdataset.

### Clipping beyond the source raster

*Source: `gdal-3.12.2-past-releases-part-001`.*

In GDAL 3.12.0, `gdal raster clip --allow-bbox-outside-source --bbox=2,49,3,50 input.tif clipped.tif` allows the requested bounding box to extend outside the source without an outside-window warning.

### Clipping by pixel window

*Source: `3.12.0`.*

`gdal raster clip --window` accepts the starting column and row followed by width and height in pixels.

```sh
gdal raster clip --window=10,20,256,256 input.tif chip.tif
```

### Default output range for raster scaling

*Source: `gdal-3.11.1-past-releases-part-001`.*

In GDAL 3.8, `gdal_translate -scale` changes the default destination maximum from `255.999` to `255`. Pass explicit destination bounds when reproducing an older scaling result, for example `gdal_translate -scale 0 1000 0 255.999 input.tif output.tif`.

### Edge windows in pansharpened rasters

*Source: `3.13.2`.*

`RasterIO()` can read small windows at the edge of a pansharpened raster.

### Exit status for off-raster point queries

*Source: `gdal-3.11.2-past-releases-part-002`.*

From GDAL 3.7.1, `gdallocationinfo` returns exit status 1 if any requested coordinate is outside the raster. Check the command status when supplying multiple points on standard input.

### Explicit source metadata domains

*Source: `gdal-3.10.2-past-releases-part-001`.*

GTiff, COG, VRT, PNG, and JPEG support `COPY_SRC_MDD=AUTO/YES/NO` and `SRC_MDD` when translating rasters. For example, `gdal_translate -co SRC_MDD=IMAGERY input.tif output.tif` selects the source's `IMAGERY` metadata domain.

### Floating-point raster statistics

*Source: `3.12.1`.*

`ComputeStatistics()` uses double precision for the mean and standard deviation of `Float32` bands. It also corrects the standard deviation of `Float64` bands on the SSE2 and AVX2 paths.

### Flood filling irregular raster borders

*Source: `gdal-3.10.2-past-releases-part-001`.*

Use `nearblack -alg floodfill -o cleaned.tif input.tif` when black borders extend into concave parts of the image.

### Footprint simplification errors

*Source: `3.11.4`.*

`gdal_footprint` fails if simplification errors out when there is a single input feature.

### Georeferencing required for pansharpening

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7 requires geotransforms on the panchromatic and multispectral inputs. Correct the input georeferencing before pansharpening, since the `MSShiftX` and `MSShiftY` options were removed.

### GMT color tables

*Source: `3.13.1`.*

`gdal raster color-map` accepts current GMT `.cpt` color table files.

### Histograms for constant non-Byte bands

*Source: `3.11.4`.*

`GetDefaultHistogram()` handles non-Byte bands whose minimum and maximum are equal.

### NaN conversion in `GDALCopyWords()`

*Source: `3.13.1`.*

The SSE2 path converts floating-point NaN to zero when the destination type is Int8, Int16, or Int32, matching scalar conversion.

### Open options for pansharpening inputs

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.8.5 accepts an `<OpenOptions>` element inside each `<PanchroBand>` or `<SpectralBand>` in a pansharpened VRT. For example, put `<OpenOptions><OOI key="OVERVIEW_LEVEL">NONE</OOI></OpenOptions>` inside the input whose overviews should be ignored.

### Opening memory addresses as rasters

*Source: `gdal-3.10.2-past-releases-part-001`.*

From 3.10 onward, opening a `MEM:::` dataset name with an in-process buffer address requires an opt-in. Set `GDAL_MEM_ENABLE_OPEN=YES` at build time or as a GDAL configuration option when the application supplies the buffer.

### Output type for expanded color tables

*Source: `gdal-3.11.5-past-releases-part-001`.*

Starting in GDAL 3.9, `gdal_translate -expand rgb` and `-expand rgba` default to `Byte` when the color table fits and no output type is given. Use `-ot` to specify another type.

### Pansharpening nearly aligned inputs

*Source: `3.10.3`.*

Pansharpening handles panchromatic and multispectral bands whose extents differ by less than one multispectral pixel.

### Projected crop windows

*Source: `gdal-3.11.0-past-releases-part-001`.*

Starting in GDAL 3.11, `gdal_translate -projwin` transforms the entire requested extent when it converts the window into the source CRS. With nearest-neighbor resampling it expands the window to include partially intersected source pixels, so an existing crop can produce more rows or columns after an upgrade.

### Raster band metadata and palettes

*Source: `3.13.0`.*

`gdal raster edit` accepts `--color-interpretation`, `--scale`, and `--offset`. Use `--color-map` to set a band color table or `--unset-color-table` to remove it. `gdal raster rgb-to-palette` accepts `--output-nodata`, `--no-dither`, and `--bit-depth`.

### Raster blending operators

*Source: `3.13.0`.*

`gdal raster blend` supports `multiply`, `screen`, `overlay`, `hard-light`, `darken`, `lighten`, `color-dodge`, and `color-burn`.

### Raster enhancement output

*Source: `gdal-3.13.3-download-part-001`.*

GDAL 3.11 installs `gdalenhance` as a documented utility. In GDAL 3.12, it rejects VRT output and omits the input statistics from the result.

### Raster extrema locations

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.11 adds `GDALRasterComputeMinMaxLocation()` and `GDALRasterBand::ComputeMinMaxLocation()`. In Python, call `band.ComputeMinMaxLocation()` when you need the pixel locations of the extrema along with their values.

### Raster metadata in a named domain

*Source: `gdal-3.13.0-past-releases-part-002`.*

GDAL 3.9 adds `-dmo` to set metadata in a named domain during translation. For example, run `gdal_translate -dmo IMAGERY:SENSOR=example input.tif output.tif` to set `SENSOR` in the `IMAGERY` domain.

### Raster tile output and worker processes

*Source: `3.12.0`.*

`gdal raster tile` writes `stacta.json` for its tiled output. It accepts `--parallel-method=spawn` and, on non-Windows systems, `--parallel-method=fork`.

### Raster types and inter-band covariance

*Source: `3.13.0`.*

`GDT_UInt8` names the existing unsigned eight-bit type and aliases `GDT_Byte`. To retrieve or calculate covariance across raster bands, use `GDALDataset::GetInterBandCovarianceMatrix()` or `ComputeInterBandCovarianceMatrix()`, also exposed through C and Python.

### Reading compressed raster data directly

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.7 provides `GetCompressionFormats()` to discover available compressed representations and `ReadCompressedData()` to retrieve an encoded raster region. Initial implementations include GeoTIFF, JPEG XL, VRT, and WebP.

### Reading spectral band metadata

*Source: `gdal-3.10.2-past-releases-part-001`.*

GDAL 3.10 standardizes `CENTRAL_WAVELENGTH_UM` and `FWHM_UM` in the band-level `IMAGERY` metadata domain. For example, use `band.GetMetadataItem("CENTRAL_WAVELENGTH_UM", "IMAGERY")` in Python to read the central wavelength in micrometers.

### Removing a raster metadata domain

*Source: `gdal-3.12.1-past-releases-part-001`.*

In GDAL 3.12.0, run `gdal raster edit --unset-metadata-domain=IMD scene.tif` to remove the entire `IMD` metadata domain from a writable raster.

### Resizing with a target pixel size

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.0 adds `--resolution` to `gdal raster resize`. For a raster in a metre-based CRS, `gdal raster resize --resolution=10,10 scene.tif resized.tif` requests ten-metre pixels.

### Resuming raster retiling

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.1 adds `gdal_retile.py -resume` to continue an interrupted run using the tiles already written. For example, rerun `gdal_retile.py -resume -targetDir tiles input.tif` with the original inputs and tiling options.

### Selecting raster bands by role

*Source: `3.13.0`.*

`gdal raster select --band` accepts color interpretations such as `red`, `alpha`, and `nir`. Add `--exclude` to keep the bands outside that selection.

```sh
gdal raster select --band=alpha --exclude rgba.tif rgb.tif
```

### Skipping empty blocks in the default raster copy

*Source: `gdal-3.11.3-past-releases-part-001`.*

In GDAL 3.10, `GDALDriver::DefaultCreateCopy()` forwards `SKIP_HOLES=YES` to `GDALDatasetCopyWholeRaster()`. The copy can skip empty blocks in interleaved datasets as well.

### Skipping failed raster index inputs

*Source: `gdal-3.12.2-past-releases-part-001`.*

In GDAL 3.12.0, run `gdal raster index --skip-errors a.tif b.tif index.gpkg` to continue indexing after an input error. By default, a missing input raises an error when `--dst-crs` is set.

### STAC GeoParquet raster indexes

*Source: `3.13.0`.*

Use `gdal raster index` with `--profile=STAC-GeoParquet` to generate a STAC GeoParquet index. Select `--id-method=filename`, `--id-method=md5`, or `--id-method=metadata-item` with `--id-metadata-item=<name>` for metadata-derived IDs. Use `--base-url=<url>` to set the base URL.

### Standalone raster edit open options

*Source: `3.12.3`.*

In standalone mode, `gdal raster edit` accepts `--oo` for its input dataset, as in `gdal raster edit --oo=NUM_THREADS=2 --crs=EPSG:4326 input.tif`.

### Target CRS from a COG tiling scheme

*Source: `gdal-3.12.1-past-releases-part-002`.*

In GDAL 3.8.1, `gdalwarp -of COG` can take the target CRS from `TILING_SCHEME`. For example, `gdalwarp -of COG -co TILING_SCHEME=GoogleMapsCompatible input.tif tiles.tif` uses the scheme’s Web Mercator CRS.

### Tile extents for non-square pixels

*Source: `3.12.3`.*

`gdal2tiles` computes the output extent correctly for input rasters whose pixels have different widths and heights.

### UTF-16 color maps

*Source: `gdal-3.13.0-past-releases-part-001`.*

In GDAL 3.13.0, `gdal raster color-map` detects UTF-16 text color maps, so those files can be passed directly to the command.

### Weighted average at raster pixel edges

*Source: `gdal-3.10.2-past-releases-part-003`.*

In GDAL 3.1, average resampling weights partially covered source pixels by their contribution to the destination pixel. This affects warps, overview generation, and translation.

### XMP metadata on translated rasters

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.2 copies XMP through `gdal_translate` by default. Use `gdal_translate -noxmp input.tif output.tif` to omit it, or use `gdal.Translate("output.tif", "input.tif", xmp=False)` in GDAL 3.5 and later.
