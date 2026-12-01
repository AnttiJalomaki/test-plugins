# Raster processing and formats

## Contents

- [Raster processing, statistics, and masks](#raster-processing-statistics-and-masks)
- [Warping and georeferencing](#warping-and-georeferencing)
- [VRT sources, pixel functions, and overviews](#vrt-sources-pixel-functions-and-overviews)
- [GTI and STAC mosaics](#gti-and-stac-mosaics)
- [GeoTIFF, COG, and LIBERTIFF](#geotiff-cog-and-libertiff)
- [JPEG, JPEG 2000, JPEG XL, HEIF, and AVIF](#jpeg-jpeg-2000-jpeg-xl-heif-and-avif)
- [NITF, CADRG, and RPFTOC](#nitf-cadrg-and-rpftoc)
- [Raster databases and tile stores](#raster-databases-and-tile-stores)
- [WMS, WMTS, and map services](#wms-wmts-and-map-services)
- [Other raster formats and metadata](#other-raster-formats-and-metadata)

## Raster processing, statistics, and masks

### Contouring a constant raster (3.10.1)

`GDALContourGenerateEx()` returns `CE_None` for constant-valued rasters, restoring the success result for this input after the 3.10.0 regression.

### Contouring an all-nodata raster (3.12.2)

Contour generation succeeds and returns an empty layer for an input raster made entirely of nodata.

### Destination nodata with unified source nodata (3.12.2)

With `UNIFIED_SRC_NODATA=YES`, warping preserves valid results that were previously adjusted away from the destination nodata value. A nodata match in one source band alone does not invalidate a multiband source pixel in this mode.

### Flood filling irregular raster borders

Use `nearblack -alg floodfill -o cleaned.tif input.tif` when black borders extend into concave parts of the image.

### Interleaved RGB reads into RGBA buffers (3.11.5)

LIBERTIFF can read a pixel-interleaved RGB TIFF into a pixel-interleaved RGBA buffer.

### LERC error bounds on overviews

Set `MAX_Z_ERROR_OVERVIEW` to give overview pixels a separate LERC error bound. For example, use `gdal_translate -of COG -co COMPRESS=LERC -co MAX_Z_ERROR=0.1 -co MAX_Z_ERROR_OVERVIEW=1 dem.tif dem-cog.tif`.

### Masked standalone Lerc2 files (3.13.1)

The MRF driver can decode standalone Lerc2 files containing masks when GDAL is built with liblerc 3.0 or newer.

### Weighted average at raster pixel edges

In GDAL 3.1, average resampling weights partially covered source pixels by their contribution to the destination pixel. This affects warps, overview generation, and translation.

## Warping and georeferencing

### Automatic warp working types (3.12.3)

When the working type is unspecified, `GDALWarpResolveWorkingDataType()` considers the raster bands' data types before defaulting to `Byte`.

### Blank borders in warps with geolocation arrays (3.13.1)

`gdalwarp` restores correct blank-border detection, including for rasters warped using geolocation arrays.

### Cancelling multithreaded warps (3.12.4)

Multithreaded warps respond more reliably when the progress callback requests cancellation.

### Destination geolocation arrays in image transformers

GDAL 3.5 can use the destination dataset's geolocation arrays to map coordinates to its pixel grid. With a destination dataset that exposes geolocation metadata, create the transformer with `gdal.Transformer(src, dst, ["DST_METHOD=GEOLOC_ARRAY"])`.

### Edge windows in pansharpened rasters (3.13.2)

`RasterIO()` can read small windows at the edge of a pansharpened raster.

### Esri geotransforms in PAM sidecars

GDAL 3.8 can read a geotransform from Esri `GeodataXform.CoeffX` and `GeodataXform.CoeffY` elements in an `.aux.xml` sidecar. A raster accompanied by that sidecar can expose the transform through `GetGeoTransform()`.

### Georeferencing required for pansharpening

GDAL 3.7 requires geotransforms on the panchromatic and multispectral inputs. Correct the input georeferencing before pansharpening, since the `MSShiftX` and `MSShiftY` options were removed.

### Global raster reprojection (3.11.4)

Warping handles large sources such as global WMTS rasters. When reprojecting a source that spans at least 360° of longitude to Web Mercator, GDAL skips automatic `CENTER_LONG` insertion.

### Lanczos warping with sparse valid pixels (3.13.1)

Lanczos warping applies the same resampling rule when fewer than half of the source pixels in its window are valid. This can change pixel values near nodata regions.

### Mode resampling ties and pixel coverage (3.11.0)

Warp mode resampling counts source pixel coverage and accepts `-1` as a mode value. Use the `MODE_TIES` warp option to control how equally frequent values are resolved.

### NaN in half-precision mode resampling (3.11.4)

Mode resampling in `RasterIO()` and overview generation accounts for NaN values in `Float16` and `CFloat16` data.

### Pansharpening nearly aligned inputs (3.10.3)

Pansharpening handles panchromatic and multispectral bands whose extents differ by less than one multispectral pixel.

### Source masks and nodata in warping (3.12.0)

When a warp source has nodata and a per-dataset mask, the warper uses the nodata value, ignores the mask, and emits a warning.

### Thin-plate spline warp padding (3.11.4)

`gdalwarp -tps` defaults to `-wo SOURCE_EXTRA=5`, adding five pixels of padding around the source window.

### Warp initialization without nodata (3.11.5)

With `INIT_DEST=NO_DATA` and no destination nodata value, the warper emits a warning and initializes the destination buffer to zero. This condition no longer returns `CE_Failure`.

### Warping empty source windows (3.10.3)

Warping with the MEM driver handles empty source windows when the nodata value is nonzero.

## VRT sources, pixel functions, and overviews

### Alpha from a source mask in a VRT (3.12.0)

When a source has a per-dataset mask, `gdalbuildvrt -addalpha` uses that mask as its alpha content, preserving the mask's transparency inside the source footprint.

### Axis order for VRT ground control points

GDAL 3.1 accepts `dataAxisToSRSAxisMapping` on a VRT's `<GCPList>`. Set `dataAxisToSRSAxisMapping="2,1"` when GCP coordinates are stored as longitude, latitude and the list's CRS uses latitude, longitude axis order.

### Compositing overlapping VRT sources with masks

GDAL 3.3 allows an overlapping source's mask to control which pixels it contributes to a VRT mosaic. Add `<UseMaskBand>true</UseMaskBand>` inside the source's `<ComplexSource>` so masked pixels leave earlier sources visible.

### Deferred VRT source opening without SourceProperties

In GDAL 3.4, a VRT can defer opening a source even if the source element omits `<SourceProperties>`. Hand-written VRTs can leave out this description of the source dimensions, data type, and block size.

### Derived VRT band functions (3.12.0)

VRT pixel functions handle nodata and include `mean`, `median`, `geometric_mean`, `harmonic_mean`, `mode`, `argmin`, and `argmax`. The `min` and `max` functions accept an optional constant argument `k`, and derived-band expressions can use `_CENTER_X_` and `_CENTER_Y_`.

### Floating-point remainder in VRT expressions

GDAL 3.12.0 adds `fmod` to the muparser dialect for VRT expressions. For a source named `angle`, use `fmod(angle, 360)` to compute the floating-point remainder.

### Implicit overviews for derived VRT bands (3.12.4)

`VRTDerivedRasterBand` can create implicit overviews for derived bands.

### Inline raster VRT sources (3.11.0)

Place a nested `<VRTDataset>` directly inside a `<SimpleSource>` or `<ComplexSource>` in place of its `<SourceFilename>`.

### Named arguments for native VRT pixel functions

GDAL 3.4 lets native C++ derived-band pixel functions receive named arguments from the VRT. For a registered function that accepts a gain argument, add `<PixelFunctionArguments gain="2"/>` to its derived raster band.

### Named sources in the VRT schema (3.12.1)

The VRT XML schema accepts the `name` attribute on source elements, allowing schema validation of VRTs with named sources.

### Native VRT pixel functions (3.11.0)

VRTs can evaluate expressions in a native pixel function and remap values with the `reclassify` pixel function. Build with `muparser` for expression support and add the optional header-only `exprtk` dependency for advanced expressions.

### Nodata on pansharpened VRT overviews (3.11.5)

A pansharpened VRT's overview bands inherit nodata from the corresponding full-resolution bands.

### Out-of-range nodata in separate-band VRT builds (3.13.1)

`gdalbuildvrt -separate` warns when a nodata value falls outside the range of its band's data type.

### Pansharpened VRTs on disk (3.12.2)

Pansharpened VRTs can be saved to disk when the panchromatic and multispectral inputs have different extents. Pansharpening also checks the inputs' vertical orientation correctly.

### Processed VRT output bands (3.11.0)

A `VRTProcessedDataset` can declare an `<OutputBands>` element to set the number and data type of its output bands.

### Processing steps in a VRT

GDAL 3.9 adds `VRTProcessedDataset` for chaining processing steps across raster bands. Supported steps include `BandAffineCombination` for band arithmetic, `LUT` for lookup tables, `LocalScaleOffset`, and `Trimming`.

### Raw VRT band enablement (3.12.0)

Set the CMake option `-DGDAL_VRT_ENABLE_RAWRASTERBAND=OFF` to build without raw VRT bands. In a build that includes them, set the runtime option `GDAL_VRT_ENABLE_RAWRASTERBAND=NO` to disable them.

### Restricted raw file access in VRTs (3.12-migration)

GDAL restricts raw file access by `VRTRawRasterBand` by default. If an existing VRT can no longer open its raw source, check the access rules in the `vrtrawrasterband_restricted_access` documentation.

### Scale and offset in processed VRTs (3.10.1)

A processed VRT reads scale and offset from its source dataset, so source calibration is available to processing steps.

### Skipping unused inputs to a derived VRT band

In GDAL 3.7, add `<SkipNonContributingSources>true</SkipNonContributingSources>` inside a derived VRT raster band to omit sources that do not contribute to the requested window. Enable it when the pixel function can accept a varying number of inputs.

### Strided reads from derived VRT bands

In GDAL 3.12.3, derived VRT bands honor the output line stride when initializing samples to zero. This applies when `nLineSpace` differs from `nBufXSize * nPixelSpace`, as with padding between rows.

### Transformer options for automatically warped VRTs

GDAL 3.2 adds `GDALAutoCreateWarpedVRTEx()`, which takes a transformer option list after the warp options argument. For example, pass `GDALAutoCreateWarpedVRTEx(src, nullptr, dstWkt, GRA_Bilinear, 0.0, nullptr, transformerOptions)` to configure the coordinate transformer when creating the VRT.

### VRT nodata from a source mask

`gdalbuildvrt` can use the source mask to set pixel values to nodata through a `NoDataFromMaskSource` element. For example, `gdalbuildvrt -vrtnodata 0 -nodata_max_mask_threshold 0 mosaic.vrt tile.tif` maps pixels whose source mask is zero to nodata.

### VRT pixel functions and block option (3.13.0)

VRT derived bands support the `area`, `quantile`, and `round` pixel functions. The `vrt://` connection protocol accepts a `block` option.

### VRT reads at fractional source boundaries

GDAL 3.12.1 disables multithreaded VRT reads when neighboring sources meet off the integer output grid. This keeps boundary pixels consistent across repeated reads.

## GTI and STAC mosaics

### Alpha during GTI reprojection (3.12.3)

When GTI reprojects source tiles on the fly, it creates a destination alpha band only when needed.

### Band metadata in tiled STAC assets

The STACTA driver in GDAL 3.8.2 can read band metadata from the unified `bands` representation in STAC 1.1. It can obtain band count, type, nodata, scale, offset, and units from the metadata without fetching a metatile.

### Cloud URLs in STACTA tile templates

The GDAL 3.12.0 STACTA driver recognizes `gs://`, `az://`, and `azure://` in tile URL templates. It can also retry a failed `/vsicurl/` access through the corresponding S3, Google Cloud Storage, or Azure VSI handler.

### Color tables on single-band GTI mosaics (3.10.1)

A single-band GTI mosaic exposes the color table from its sample tile, so a paletted mosaic can be rendered with the source palette.

### Downsampled reads from masked GTI datasets (3.12.4)

Downsampled reads work on GTI datasets that have both a mask band and overviews.

### GTI metadata from STAC GeoParquet assets (3.10.1)

GTI opens STAC GeoParquet indexes without `assets.image.href` and reads `assets.<name>.proj:epsg` and `assets.<name>.proj:transform` for named assets. It also recognizes `proj:code`, `proj:wkt2`, and `proj:projjson`, reads common band names, central wavelengths, and full widths at half maximum from `eo:bands` for any asset name, and obtains scale and offset from `raster:bands`.

### GTI projection and interleaving (3.13.0)

GTI supports `SRS_BEHAVIOR=OVERRIDE` and `SRS_BEHAVIOR=REPROJECT`. The `INTERLEAVE=BAND|PIXEL` metadata item controls interleaving, including band interleaving when warping tiles on the fly.

### GTI reads with unreadable source tiles (3.11.5)

A GTI mosaic's `RasterIO()` call fails if a source tile required for the read is unreadable. Check the read result before using the buffer.

### GTI tile selection (3.12.0)

A GTI tile index can use a SQL query to select tile features in place of naming a layer or table. GTI also converts `s3://` asset paths in STAC GeoParquet indexes to `/vsis3/`.

### GTI warping memory (3.12.3)

Use the GTI open option `WARPING_MEMORY_SIZE` to control the memory available for warping source tiles, as in `gdalinfo -oo WARPING_MEMORY_SIZE=64 mosaic.gti`.

### POST pagination for STAC items

GDAL 3.9.1 adds POST pagination to STACIT, allowing the driver to follow catalog pages that require a POST request.

### Relative filenames in GTI (3.12.4)

For XML and `.gti.gpkg` datasets, GTI resolves relative filenames against the directory containing the main dataset file.

### Single-item STAC rasters

From GDAL 3.10, STACIT accepts a STAC Item with a top-level `Feature` as well as a `FeatureCollection`. Driver checks on the resulting dataset report `STACIT`.

### South-up tiles in GTI (3.12.1)

The GTI driver accepts south-up source tiles and warps them to north-up when building the mosaic.

### STAC 1.1 in STACIT (3.10.2)

The STACIT raster driver supports STAC 1.1. For driver identification, any two of `proj:transform`, `proj:bbox`, and `proj:shape` suffice for the projection metadata check.

### STAC collection asset URLs in GTI (3.12.1)

Automatic URL rewriting such as `gs://` to `/vsigs/` applies only to STAC collection catalogs.

### STAC GeoParquet detection and band metadata in GTI (3.12.1)

GTI recognizes `stac_extensions` as a STAC GeoParquet marker alongside `stac_version`. It also understands the top-level `bands` object and version 2.0 of the STAC Electro-Optical extension.

### STAC projection metadata without an EPSG code

When `gdalinfo -json` represents a CRS only with `proj:wkt2` or `proj:projjson`, GDAL 3.7.2 also writes `stac["proj:epsg"]` as `null`. STACIT can open items that supply either CRS representation without a `proj:epsg` member.

### STACIT overlap handling

Use the `OVERLAP_STRATEGY` open option to control how STACIT handles fully overlapping sources, including their nodata values. Set `-oo MAX_ITEMS=0` to remove the item limit in 3.9.1 and later.

### STACIT pagination requests (3.12.1)

STACIT omits the empty JSON object body from its initial pagination request.

### WebP and JPEG XL tiles in STACTA

The GDAL 3.12.0 STACTA reader accepts WebP and JPEG XL tiles in a tiled-assets catalog.

## GeoTIFF, COG, and LIBERTIFF

### 12-bit JPEG compression in GeoTIFF

GDAL 3.4 enables 12-bit JPEG-in-TIFF with its bundled libtiff, independently of the libjpeg used for 8-bit data. For input with 12-bit samples, use `gdal_translate -ot UInt16 -co NBITS=12 -co COMPRESS=JPEG input.tif output.tif`.

### ArcGIS raster attribute tables in GeoTIFF (3.11.0)

The GeoTIFF driver reads raster attribute tables from ArcGIS-style `.tif.vat.dbf` sidecar files.

### Choosing a COG tiling-scheme zoom

With a tiling scheme, the GDAL 3.2 COG driver accepts `ZOOM_LEVEL_STRATEGY` to control how it selects a level from the input resolution. For example, use `gdal_translate -of COG -co TILING_SCHEME=GoogleMapsCompatible -co ZOOM_LEVEL_STRATEGY=UPPER input.tif output.tif` to round toward the finer level.

### COG and MiraMon raster creation (3.13.0)

Use `GDALDriver::Create()` on the COG driver for random-write creation. The MiraMon raster driver gains creation support and exposes automatic palettes for categorical rasters.

### COG interleaving for multiband rasters (3.11.0)

The COG driver accepts `INTERLEAVE=BAND` and `INTERLEAVE=TILE` at creation. For example, run `gdal_translate -of COG -co INTERLEAVE=TILE input.tif output.tif`.

### COG overview count

GDAL 3.6 adds the `OVERVIEW_COUNT` creation option to control how many levels the driver generates. For example, run `gdal_translate -of COG -co OVERVIEW_COUNT=2 input.tif out.tif`.

### COG tile matrix and zoom selection

The COG driver accepts an OGC Tile Matrix Set JSON file as `TILING_SCHEME` in GDAL 3.2. GDAL 3.5 adds an explicit zoom level, for example `gdal_translate -of COG -co TILING_SCHEME=grid.json -co ZOOM_LEVEL=12 input.tif out.tif`.

### Complex-valued COG output (3.11.4)

The COG driver can create rasters with complex-valued bands.

### Compression and interleaving for internal GeoTIFF overviews

GDAL 3.6 honors `COMPRESS_OVERVIEW` and `INTERLEAVE_OVERVIEW` when building internal GeoTIFF overviews. On a writable GeoTIFF, use `gdaladdo --config COMPRESS_OVERVIEW DEFLATE --config INTERLEAVE_OVERVIEW PIXEL image.tif 2 4`.

### Compression levels for LERC GeoTIFF overviews

GDAL 3.4.1 accepts `LERC_DEFLATE` and `LERC_ZSTD` in `COMPRESS_OVERVIEW` for external overviews. Use `ZLEVEL_OVERVIEW` or `ZSTD_LEVEL_OVERVIEW` to tune the matching codec on internal or external overviews, for example `gdaladdo -ro --config COMPRESS_OVERVIEW LERC_ZSTD --config ZSTD_LEVEL_OVERVIEW 9 dem.tif 2 4`.

### Coordinate epoch storage in GeoTIFF and PAM

GDAL 3.4 stores coordinate epochs in GeoTIFF with `CoordinateEpochGeoKey` (5120) and in PAM sidecars with the `coordinateEpoch` attribute on `<SRS>`. Inspect the driver metadata item `DCAP_COORDINATE_EPOCH` to see whether a format advertises epoch storage.

### Detecting the COG layout in GeoTIFF

The GDAL 3.1 GeoTIFF reader exposes `LAYOUT=COG` in the `IMAGE_STRUCTURE` domain when it finds the layout declarations used by COGs. In Python, query `ds.GetMetadataItem("LAYOUT", "IMAGE_STRUCTURE")`.

### Directory listings during GeoTIFF creation (3.12.3)

GeoTIFF creation honors `GDAL_DISABLE_READDIR_ON_OPEN=TRUE` for the output directory again, restoring the behavior from before 3.12.0.

### Editing metadata on read-only GeoTIFF handles

GDAL 3.4.1 and 3.5 let setters for GCPs, geotransforms, spatial references, nodata and metadata persist changes from a read-only GeoTIFF handle to its PAM `.aux.xml` sidecar. For example, call `ds.SetGeoTransform(transform)` on a read-only `gdal.Open()` dataset to save the transform in the sidecar.

### Floating-point predictor for Float16 GeoTIFFs (3.12.3)

The GeoTIFF driver accepts the floating-point predictor (`PREDICTOR=3`) for `Float16` output.

```sh
gdal_translate -ot Float16 -co COMPRESS=DEFLATE -co PREDICTOR=3 input.tif output.tif
```

### GeoTIFF attribute table sidecars in file lists (3.11.1)

GeoTIFF's `GetFileList()` includes the raster attribute table sidecar `.vat.dbf` when present. File copies based on that list can carry the sidecar with the image.

### GeoTIFF CRS conflicts

GDAL 3.4.3 warns if GeoTIFF keys disagree with their referenced EPSG definition. Use `gdalinfo --config GTIFF_SRS_SOURCE GEOKEYS input.tif` to use the file's keys, or set the value to `EPSG` to use the registry definition.

### GeoTIFF CRS writing for unrecognized projection methods

GDAL 3.7.3 can write a GeoTIFF CRS with a known code even when the projection method is unrecognized. For a CRS without a known code that can be represented as Esri WKT, use `gdal_translate -co GEOTIFF_KEYS_FLAVOR=ESRI_PE source.tif output.tif`.

### GeoTIFF ground control point limit

GDAL 3.9.1 caps the number of ground control points written to the GeoTIFF tag at 10,922. Keep the full set separately when exporting a dataset with more points.

### GeoTIFF half-precision storage (3.11.0)

The GeoTIFF driver can create `Float16` bands and now exposes half-precision TIFF samples as `Float16` on read. When writing with `COMPRESS=JXL`, it emits the DNG 1.7 compression tag `52546`.

### GeoTIFF internal handles (3.12.0)

Request the native TIFF handle with `GetInternalHandle("TIFF_HANDLE")`. The driver requires this handle name.

### GeoTIFF overviews and masks in SubIFDs

GDAL 3.2 reads TIFF overviews and masks referenced through `TIFFTAG_SUBIFD`. The GTiff driver can expose these reduced-resolution images and masks when opening the parent image.

### GeoTIFF scale and offset from vertical CRS tags

GDAL 3.0 derives band scale and offset from `ModelTiepointTag` and `ModelPixelScaleTag` only when the reported CRS has a vertical component. Set `GTIFF_REPORT_COMPD_CS=YES` when the GeoTIFF's compound CRS must be reported for this purpose.

### Grid names in geodetic TIFF subdatasets

GDAL 3.2 includes the `grid_name` metadata item in the subdataset description for Geodetic TIFF grids. Use the descriptions from `gdalinfo grids.tif` to identify a grid before opening its subdataset.

### Inspecting the tile matrix of a COG

The GDAL 3.2 COG driver writes information about the chosen tile matrix in the `TILING_SCHEME` metadata domain. Inspect it with `gdalinfo -mdd TILING_SCHEME output.tif`.

### Internal GeoTIFF masks

GDAL 3.9 changes the default of `GDAL_TIFF_INTERNAL_MASK` to `YES`. When creating a mask on a writable GeoTIFF, set `GDAL_TIFF_INTERNAL_MASK=NO` to write the mask to an external `.msk` file.

### JPEG XL distance options for GTiff and COG (3.11.4)

The `GTiff` and `COG` drivers warn when `JXL_DISTANCE` or `JXL_ALPHA_DISTANCE` is set without `JXL_LOSSLESS=NO`.

```sh
gdal_translate -of GTiff -co COMPRESS=JXL -co JXL_LOSSLESS=NO -co JXL_DISTANCE=1 input.tif output.tif
```

### JPEG XL in GeoTIFF and DNG (3.10.1)

The GeoTIFF driver handles JPEG XL with Float16 samples and recognizes TIFF compression tag value `52546`, the JPEG XL identifier from DNG 1.7.

### JPEG XL settings for GeoTIFF overviews

GDAL 3.9 adds `JXL_LOSSLESS_OVERVIEW`, `JXL_EFFORT_OVERVIEW`, `JXL_DISTANCE_OVERVIEW`, and `JXL_ALPHA_DISTANCE_OVERVIEW` for JPEG XL overview encoding. For lossy overviews, run `gdaladdo -ro --config COMPRESS_OVERVIEW JXL --config JXL_LOSSLESS_OVERVIEW NO --config JXL_DISTANCE_OVERVIEW 1 image.tif 2 4`.

### JPEG-compressed COGs from grayscale and alpha

GDAL 3.8.1 converts a single image band plus alpha into a JPEG-compressed image band and a 1-bit mask when writing a COG with `COMPRESS=JPEG`. Account for the 1-bit mask when the source alpha contains intermediate transparency values.

### Large GeoTIFF metadata tags

GDAL 3.4.2 removes the 32,000-byte limit on writing the `GDAL_METADATA` TIFF tag. Larger GDAL metadata payloads can be stored in the tag.

### Multithreaded COG overviews (3.13.3)

The COG driver can build overviews with `BuildOverviews()` on multiband rasters with multiple threads enabled.

### NAVD88 in GeoTIFF

GDAL 3.11.4 reads NAVD88 GeoTIFFs correctly with the PROJ 9.7 development database, which could previously cause the driver to report Derived California Orthometric Heights of 1988 epoch 2025.

### Planetary metadata inside GeoTIFF

The GDAL 3.12.0 GeoTIFF driver's `CreateCopy()` stores `json:ISIS3` and `json:VICAR` metadata in the TIFF `GDAL_METADATA` tag. Query those domains on the output dataset to retrieve the embedded labels.

### Preserving premultiplied alpha

GDAL 3.11 preserves the premultiplied alpha designation of a source TIFF when warping it or writing it as a GeoTIFF or COG.

### Reading a COG's overview resampling method

GDAL 3.12.0 records the COG overview resampling method in `IMAGE_STRUCTURE` metadata. In Python, read it with `ds.GetMetadataItem("OVERVIEW_RESAMPLING", "IMAGE_STRUCTURE")` when the item is present.

### Reading newly created multithreaded GeoTIFFs (3.10.3)

A compressed GeoTIFF created in multithreaded mode can be read immediately after creation, restoring behavior that regressed in 3.10.1.

### Recomputing COG statistics

In GDAL 3.12.0, the COG creation option `STATISTICS=YES` recomputes statistics even when the source has them.

### Reduced bit depth in COG output

GDAL 3.7 adds `NBITS` to COG creation. For Byte classes in the range 0–15, use `gdal_translate -of COG -co NBITS=4 classes.tif packed.tif`.

### RGB and near-infrared GeoTIFF output (3.11.4)

The `GTiff` driver can create a red, green, blue, and near-infrared raster with `PHOTOMETRIC` left unset.

### Separate resampling for COG warps and overviews

GDAL 3.2 lets `WARP_RESAMPLING` and `OVERVIEW_RESAMPLING` override `RESAMPLING` for their respective operations. For example, run `gdal_translate -of COG -co TILING_SCHEME=GoogleMapsCompatible -co WARP_RESAMPLING=BILINEAR -co OVERVIEW_RESAMPLING=AVERAGE input.tif out.tif` to apply both settings when the COG driver handles reprojection.

### Short NoData values in BigTIFF (3.13.1)

LIBERTIFF correctly reads BigTIFF NoData values whose stored string representations are between four and eight bytes long.

### Source masks as COG alpha bands (3.11.5)

`gdal_translate` can select an RGB source's mask as the fourth output band when creating a COG, including when the source has overviews. The output band is tagged as alpha.

```sh
gdal_translate -of COG -b 1 -b 2 -b 3 -b mask rgb-with-mask.tif output.tif
```

### Sparse and lossless WebP TIFF overviews

Use `SPARSE_OK_OVERVIEW=YES` to allow sparse TIFF overview tiles. GDAL 3.6 also accepts `WEBP_LOSSLESS_OVERVIEW=YES` when creating WebP-compressed overviews.

### Sparse COG creation

From GDAL 3.2, `gdal_translate -of COG -co SPARSE_OK=YES input.tif output.tif` lets the COG driver omit empty blocks.

### Statistics in cloud-optimized GeoTIFF output

The COG driver accepts `STATISTICS=AUTO`, `YES`, or `NO` from GDAL 3.8. To write statistics with a new COG, run `gdal_translate -of COG -co STATISTICS=YES input.tif output.tif`.

### Thread-safe GeoTIFF reads with LIBERTIFF

GDAL 3.11 adds `LIBERTIFF`, a native, thread-safe, read-only GeoTIFF driver. Select it explicitly with `gdalinfo -if LIBERTIFF scene.tif`.

### TIFF and ENVI band metadata (3.13.0)

ENVI recognizes the `bbl` bad-band list, and GeoTIFF can read band wavelength, full width at half maximum, and bad-band information from an ENVI `.hdr` sidecar. GeoTIFF may report `LAYOUT=COG` in the `IMAGE_STRUCTURE` domain for qualifying files without GDAL's ghost area.

### TIFF overview block sizes

GDAL 3.1 uses the full-resolution image's block size by default for overviews of a suitably tiled TIFF. For example, overviews of a TIFF tiled in 256-by-256 blocks can inherit those dimensions.

### TIFF palette scale factors

For a TIFF whose palette uses a multiplier of 256 to store 8-bit components as TIFF color-map values, open it with `gdalinfo -oo COLOR_TABLE_MULTIPLIER=256 palette.tif`.

### Unrecognized GeoTIFF color interpretations

If GDAL 3.10 encounters an unrecognized color interpretation in a TIFF's `GDAL_METADATA`, it exposes the original value as band metadata. Read it with `band.GetMetadataItem("COLOR_INTERPRETATION")`.

### Updating cloud-optimized GeoTIFFs

Starting in GDAL 3.8, opening a cloud-optimized GeoTIFF for update requires `IGNORE_COG_LAYOUT_BREAK=YES`, because edits can break its optimized layout. In Python, an explicit update open is `gdal.OpenEx("scene.tif", gdal.OF_UPDATE, open_options=["IGNORE_COG_LAYOUT_BREAK=YES"])`.

### Very wide TIFF blocks in LIBERTIFF (3.12.2)

LIBERTIFF handles blocks whose width times the sample size in bytes exceeds `INT_MAX`. It also reads 1-bit strips with widths from 2,147,483,641 through 2,147,483,647 pixels.

### WebP quality for TIFF overviews

GDAL 3.2 reads the `WEBP_LEVEL_OVERVIEW` setting when creating WebP-compressed TIFF overviews. For example, use `gdaladdo -ro --config COMPRESS_OVERVIEW WEBP --config WEBP_LEVEL_OVERVIEW 85 image.tif 2 4`.

### WEBP-compressed RGBA in LIBERTIFF (3.11.2)

LIBERTIFF can read WEBP-compressed RGBA images whose fully opaque tiles or strips omit the alpha component.

## JPEG, JPEG 2000, JPEG XL, HEIF, and AVIF

### Applying JPEG orientation

GDAL 3.7 adds `APPLY_ORIENTATION=YES` to the JPEG and JPEGXL drivers. For example, use `gdalinfo -oo APPLY_ORIENTATION=YES photo.jpg` to apply the EXIF orientation when reading pixels.

### Auxiliary metadata for thermal JPEGs

GDAL 3.12.0 enables Persistent Auxiliary Metadata for FLIR and DJI thermal images. Their thermal subdatasets can use GDAL auxiliary metadata sidecars.

### AVIF inputs larger than 10 MB (3.10.3)

The AVIF driver can read images larger than 10 MB.

### Converting JPEG XL to Byte (3.11.4)

Use `gdal_translate -ot Byte non_byte.jxl byte.jxl` to convert a JPEG XL image with a non-Byte sample type to a Byte JPEG XL image.

### DJI thermal JPEGs

GDAL 3.12.0 reads DJI thermal imagery stored in JPEG APP3 segments. Use the thermal subdataset reported by `gdalinfo`, which also exposes the metadata available to the JPEG driver.

### Embedded imagery in FLIR JPEGs

The GDAL 3.13.0 JPEG driver can read the embedded image in a FLIR JPEG in addition to the thermal image data.

### FLIR thermal JPEGs (3.11.1)

The JPEG driver reads FLIR thermal images stored as little-endian 16-bit PNG. It exposes `IRWindowTransmission` and `IRWindowTemperature` separately.

### Gray and alpha channel definitions in JP2 (3.12.4)

When writing a JP2 with three gray bands and an alpha band, JP2OpenJPEG writes unique type and association pairs in the `CDEF` channel definition box.

### Half-precision samples in standalone JPEG XL

The `JPEGXL` driver in GDAL 3.11 can open images with half-precision samples. It exposes those bands as `Float32`.

### HEIF creation and geographic metadata (3.11.0)

The HEIF driver supports `CreateCopy()`, and libheif 1.19 enables tile reads and read-only GeoHEIF support. The AVIF driver can also read GeoHEIF when built against the libavif development version required by this release.

### HTJ2K codestream extensions

The GDAL 3.4 JP2KAK driver accepts HTJ2K codestreams named with the `.jhc` extension.

### JP2Grok raster read buffers (3.13.2)

JP2Grok supports `Float32` and `Float64` output buffers and handles 16-bit buffers in block reads.

### JPEG 2000 color space in JP2KAK

JP2KAK defaults to `Cycc=YES` in GDAL 3.10. Use `gdal_translate -of JP2KAK -co Cycc=NO rgb.tif rgb.jp2` to disable the conversion to YCbCr for an RGB source.

### JPEG 2000 packet-length markers

With OpenJPEG newer than 2.3.1, the GDAL 3.2 JP2OpenJPEG driver can write packet-length marker segments. Run `gdal_translate -of JP2OpenJPEG -co PLT=YES input.tif output.jp2` to add them.

### JPEG 2000 tile-part length markers

GDAL 3.4 can write tile-part length markers through JP2OpenJPEG when built with OpenJPEG 2.5 or later. Run `gdal_translate -of JP2OpenJPEG -co TLM=YES input.tif output.jp2`.

### JPEG XL distance range

The standalone `JPEGXL` writer in GDAL 3.10.0 accepts lossy `DISTANCE` values from `0.01` through `25`.

### Lenient JPEG 2000 decoding

With OpenJPEG 2.5 or later, the GDAL 3.5 JP2OpenJPEG driver can attempt to decode some damaged files in lenient mode. Run `gdalinfo -if JP2OpenJPEG -oo STRICT=NO image.jp2`.

### Missing GeoHEIF geotransforms (3.13.1)

A GeoHEIF dataset without an affine geotransform reports the transform as unavailable.

### Pix4Dmapper CRS metadata in JPEG

The GDAL 3.10 JPEG driver recognizes Pix4Dmapper CRS metadata in XMP. Use `gdalinfo image.jpg` to check the CRS reported for a tagged JPEG.

### Reconstructing JPEG from JPEG XL

The GDAL 3.7 JPEG driver can reconstruct a JPEG losslessly from a JPEG XL file that contains a JPEG reconstruction box. Request that path with `gdal_translate -of JPEG -co LOSSLESS_COPY=YES encoded.jxl reconstructed.jpg`.

### Single-band HEIF output

The HEIF driver in GDAL 3.13.0 can write a single-band image. For example, run `gdal_translate -of HEIF grayscale.tif grayscale.heif` with the HEIF driver enabled.

### Standalone JPEG XL georeferencing

GDAL 3.6's `JPEGXL` driver reads and writes georeferencing in a GeoJP2 UUID box inside a JUMBF box. With libjxl available, write a standalone file using `gdal_translate -of JPEGXL input.tif output.jxl`. The driver writes via `CreateCopy()` and has no in-place update mode.

### Treating JPEG warnings as errors

GDAL 3.9.3 corrects inverted handling of `GDAL_ERROR_ON_LIBJPEG_WARNING`. Use `gdalinfo --config GDAL_ERROR_ON_LIBJPEG_WARNING YES -checksum image.jpg` to treat libjpeg warnings as errors when reading the image.

## NITF, CADRG, and RPFTOC

### C4 compression for NITF CADRG (3.13.2)

When creating a CADRG product with the NITF driver, `-co PRODUCT_TYPE=CADRG -co IC=C4` is an accepted option combination.

### CADRG and NITF options (3.13.0)

NITF can write CADRG, and `gdal driver rpftoc create` can produce a CADRG `A.TOC` index. The RPFTOC open option `FORCE_RGBA=YES` requests RGBA output. The NITF creation options `NITF_FDT` and `NITF_IDATIM` accept `NOW` for the current time.

### Complex SAR bands in NITF (3.11.0)

The NITF driver exposes a SAR product's I and Q channels as one complex band. Adjust band selection and buffer types for code that previously read the channels separately.

### Inspecting NITF RPF attributes

GDAL 3.12.0 lets the NITF driver report all RPF attributes it reads. Run `gdalinfo --config RPF_SHOW_ALL_ATTRIBUTES=YES -mdd all image.ntf` to inspect them.

### Multiple JPEG 2000 quality values in NITF

GDAL 3.9.3 honors comma-separated `QUALITY` values when the NITF writer uses JP2OpenJPEG. For example, run `gdal_translate -of NITF -co IC=C8 -co JPEG2000_DRIVER=JP2OpenJPEG -co QUALITY=25,50,75 input.tif output.ntf`.

### NITF bit depth on creation

The NITF writer accepts `NBITS` as an alias for `ABPP` and passes the requested bit depth to the JPEG 2000 driver. For example, use `gdal_translate -of NITF -co IC=C8 -co NBITS=12 image.tif image.ntf` for 12-bit JPEG 2000 imagery from a compatible source.

### NITF data extension segment metadata

GDAL 3.3 adds the `xml:DES` metadata domain and the `DES` creation option. Inspect the domain with `gdalinfo -mdd xml:DES scene.ntf`. Starting in GDAL 3.4, field names in this XML omit the `NITF_` prefix.

### NITF JPEG 2000 profiles

GDAL 3.4 adds the `NPJE_VISUALLY_LOSSLESS` and `NPJE_NUMERICALLY_LOSSLESS` NITF creation profiles with JP2OpenJPEG for NCDRD output. For example, run `gdal_translate -of NITF -co IC=C8 -co JPEG2000_DRIVER=JP2OpenJPEG -co PROFILE=NPJE_NUMERICALLY_LOSSLESS input.tif output.ntf`.

### NITF RPFIMG coverage coordinates (3.12.2)

The NITF driver reports the latitude and longitude fields in their correct positions in the RPFIMG `CoverageSectionSubheader`.

### NITF sensor data extensions

GDAL 3.7 decodes the data in `CSATTB`, `CEEPHB`, and `CSSFAB` GLAS/GFM data extension segments as XML fields. GDAL 3.7.2 adds support for the `CSCSDB` Common Sensor Covariance Support Data segment.

### NITF tagged records in extended headers

The GDAL 3.12.1 NITF reader exposes tagged record extensions stored in the extended header, so those records can be retrieved through the driver.

### NITF validation at open time

Enable NITF validation and reject inputs that fail it with `gdalinfo -oo VALIDATE=YES -oo FAIL_IF_VALIDATION_ERROR=YES image.ntf`.

### Polar georeferencing in RPFTOC (3.12.3)

The RPFTOC driver correctly georeferences imagery in polar zones.

### Transparency in paletted NITF rasters

When a single-band paletted NITF has no other indication of transparency, GDAL 3.13.0 infers a transparent palette entry only when raster blocks are missing.

### Wavelength units in NITF (3.13.1)

The NITF driver recognizes all `WAVE_LENGTH_UNIT` cases when reading a `BANDSB` tagged record extension.

### XML payloads in NITF data extensions

In GDAL 3.9.0, the NITF driver's `xml:DES` domain exposes the `XML_DATA_CONTENT` payload as an `<xml_content>` child of the `DESDATA` field. Read that child directly as XML.

## Raster databases and tile stores

### 64-bit integer MRF rasters

The MRF driver supports 64-bit integer raster data in GDAL 3.10.0.

### Choosing a GeoPackage raster zoom level

GDAL 3.9 accepts `ZOOM_LEVEL` as a GeoPackage raster creation option. Set the output level explicitly with `gdal_translate -of GPKG -co TILING_SCHEME=GoogleMapsCompatible -co ZOOM_LEVEL=12 input.tif tiles.gpkg`.

### Custom raster tiling schemes in GeoPackage

GDAL 3.2 accepts an OGC Tile Matrix Set JSON file as a GeoPackage raster tiling scheme. Use `gdal_translate -of GPKG -co TILING_SCHEME=grid.json input.tif output.gpkg`.

### DEFLATE expansion in MRF (3.10.3)

The MRF driver accepts DEFLATE output that is larger than the uncompressed input, so it can write incompressible data with DEFLATE.

### GeoPackage raster table discovery limit

GDAL 3.2 raises the GeoPackage raster table limit to 10,000 and makes it configurable. Set `OGR_TABLE_LIMIT` higher when opening a GeoPackage with more tables.

### GeoPackage single-band raster storage

In GDAL 3.6, the GeoPackage raster driver defaults to PNG tiles for single-band datasets. Its `CreateCopy()` path for Byte data records the original band count so reopening can expose that count.

### MRF caching opt-in (3.13.2)

Set `MRF_ENABLE_CACHING` to enable MRF caching. This environment variable replaces `MRF_BYPASSCACHING`.

```sh
export MRF_ENABLE_CACHING=YES
```

### Opening MRF rasters from TAR

The GDAL 3.10.0 MRF driver can open an MRF dataset packaged in a TAR archive.

### Raster access to version 9 file geodatabases

GDAL 3.8 extends OpenFileGDB raster reads to version 9 file geodatabases. The driver reports the raster dataset’s name in the `RASTER_DATASET` metadata item.

### Raster datasets in file geodatabases

GDAL 3.7 adds read-only raster access to version 10 file geodatabases through OpenFileGDB. Use `gdalinfo project.gdb` to inspect the raster contents of a geodatabase.

### Remote GeoPackage raster subdatasets

GDAL 3.1 can open a raster subdataset in a GeoPackage accessed through `/vsicurl/`. Use the subdataset name reported by `gdalinfo` on the remote package to open a particular raster table.

### Renaming GeoPackage raster tables

Starting in GDAL 3.10, raster tables can be renamed in place. On an update-open GeoPackage dataset, call `ds.ExecuteSQL("ALTER TABLE old_tiles RENAME TO new_tiles")`.

### Updating WEBP-compressed MBTiles (3.10.3)

The MBTiles driver supports updating tiles in WEBP-compressed datasets.

## WMS, WMTS, and map services

### Content negotiation for OGC API Maps

The OGCAPI driver in GDAL 3.9.0 negotiates image formats with OGC API Maps services and supports formats beyond PNG and JPEG.

### IIIF Image API 3.0 (3.11.1)

The WMS driver includes a mini-driver for the International Image Interoperability Framework (IIIF) Image API 3.0.

### WCS coverage descriptions

Starting in GDAL 3.7.3, the WCS driver omits the nonstandard `FORMAT` parameter from `DescribeCoverage` requests.

### WMS cache location

In GDAL 3.9, the WMS driver's cache directory selection honors `XDG_CACHE_HOME`. For example, run `XDG_CACHE_HOME=/var/cache/myapp gdalinfo wms.xml` to choose a cache base for the process.

### WMS connection limits

GDAL 3.2 adds `GDAL_MAX_CONNECTIONS` to configure the WMS driver's concurrent request limit. For example, open a WMS dataset with `gdalinfo --config GDAL_MAX_CONNECTIONS 4 service.xml`.

### WMS disk cache cleanup

GDAL 3.2 exposes the cache cleanup timeout in the WMS service description. Set it within the cache configuration, for example `<Cache><CleanTimeout>120</CleanTimeout></Cache>`.

### WMTS capabilities request headers (3.11.1)

WMTS honors the service XML's `<Accept>` value on `GetCapabilities` requests and handles conflicts with Accept headers set through `GDAL_HTTP_HEADERS` or `GDAL_HTTP_HEADER_FILE`.

### WMTS capabilities URL selection

When reading a capabilities document, the GDAL 3.10.0 WMTS driver gives priority to the URL advertised under DCP/HTTP for the `GetCapabilities` operation.

### WMTS corner coordinates in reversed axis order (3.10.1)

For a geographic CRS with latitude-longitude axis order, WMTS accepts a bounding box and `TopLeftCorner` supplied in the opposite order and emits a warning.

### WMTS layer extents and tile limits

Starting in GDAL 3.4.2, the WMTS driver uses the layer extent without clipping it to `TileMatrixSetLimits` by default. This can change the bounds reported for an existing service.

### WMTS raster sample types

GDAL 3.2 accepts a `<DataType>` element in WMTS service-description XML. Set it to the raster sample type when opening a WMTS that serves data such as 16-bit samples.

### WMTS tile coverage bounds

GDAL 3.9.2 clips the reported WMTS layer extent to the combined extent of its tile matrices and confines tile requests to the bounds and limits of each matrix.

## Other raster formats and metadata

### ArcGIS tile package extents

The ESRIC driver in GDAL 3.9.1 adds the `EXTENT_SOURCE` open option and defaults it to `FULL_EXTENT`. Raster bounds can change after upgrading when the package's full extent differs from its other stored extent.

### BSB chart boundaries

The BSB driver in GDAL 3.1 exposes chart `PLY` coordinates as a WKT polygon in the `BSB_CUTLINE` metadata item. Retrieve it with `ds.GetMetadataItem("BSB_CUTLINE")`.

### Column order for XYZ rasters

GDAL 3.10 adds the `COLUMN_ORDER` open option for XYZ rasters. For data whose columns are latitude, longitude, and elevation, use `gdalinfo -oo COLUMN_ORDER=YXZ points.xyz`.

### Datum shifts on HFA input

The GDAL 3.2 HFA driver strips `TOWGS84` when reading a CRS with a WGS84, NAD27, or NAD83 datum. To retain those parameters, use `gdalinfo --config OSR_STRIP_TOWGS84 NO image.img`.

### DTED point registration

Set `DTED_APPLY_PIXEL_IS_POINT=TRUE` to apply the DTED driver's pixel-is-point adjustment to the reported geotransform. For example, run `gdalinfo --config DTED_APPLY_PIXEL_IS_POINT TRUE tile.dt1`.

### DTED signed elevation values (3.12.0)

Set `DTED_ASSUME_COMPLIANT=YES` to bypass the DTED driver's two's-complement correction for elevations below −16000.

### ENVI band metadata mapping

GDAL 3.6 uses the ENVI header's `default bands` for RGB or gray color interpretation and maps `data gain values` and `data offset values` to band scale and offset. Read the latter with `band.GetScale()` and `band.GetOffset()`.

### ENVI dimension validation (3.11.4)

The ENVI driver reports a warning or error if the header's `samples`, `lines`, or `bands` value exceeds `INT_MAX`.

### ENVI header selection

When both `scene.bin.hdr` and `scene.hdr` exist, the GDAL 3.4 ENVI driver prefers `scene.bin.hdr` for `scene.bin`. This determines which header supplies the raster layout and georeferencing.

### Half-degree SRTM tiles

The SRTMHGT driver supports half-degree datasets from GDAL 3.9.2. GDAL 3.10 explicitly supports both reading and writing them.

### KTX2 and Basis Universal textures

GDAL 3.6 adds read and write support for KTX2 and Basis Universal textures when built with the required basisu fork. Select the output with `gdal_translate -of KTX2 texture.tif texture.ktx2` or `gdal_translate -of BASISU texture.tif texture.basis`.

### Large band offsets in ENVI BSQ rasters (3.13.3)

The ENVI driver can create and open multiband band-sequential (BSQ) rasters with band offsets greater than `INT_MAX`, restoring behavior from before 3.12.2.

### MIRAMON raster support (3.12.0)

GDAL can open MiraMon raster datasets through a read-only driver.

### Multiband MiraMon geotransforms (3.12.2)

The MiraMon raster driver reports the correct dataset geotransform for multiband rasters.

### NASADEM products in the SRTMHGT driver

GDAL 3.4 reads `.hgts` files from NASADEM SHHP and the `.err`, `.img`, `.num`, `.img.num`, and `.swb` auxiliary files from other NASADEM products.

### Negative HF2 elevations (3.12.2)

The HF2 driver correctly reads elevations below zero.

### New raster readers and JPEG 2000 support (3.13.0)

The read-only `E57` driver opens 2D images from ASTM E2807 files, and `CPHD` opens SAR Compensated Phase History Data through the multidimensional API. The `JP2GROK` driver reads and writes JPEG 2000 using an AGPLv3 toolkit.

### PDF composition files

GDAL 3.0 adds the PDF creation option `COMPOSITION_FILE=layout.xml` for complex documents. Use the installed `pdfcomposition.xsd` schema to prepare the XML and the `gdal_create_pdf.py` sample to generate the document.

### PNG background colors (3.12.0)

The PNG driver reads and writes background color through the `BACKGROUND_COLOR` dataset metadata item. Use the creation option `ZLEVEL=0` for uncompressed image data.

### Precision controls for XYZ output

GDAL 3.0 adds the XYZ creation options `DECIMAL_PRECISION` and `SIGNIFICANT_DIGITS`. For example, use `gdal_translate -of XYZ -co DECIMAL_PRECISION=3 input.tif output.xyz` to write three decimal places.

### Preserving PDF layer names

GDAL 3.1 makes PDF layer name laundering configurable. Run `gdalinfo --config GDAL_PDF_LAUNDER_LAYER_NAMES NO map.pdf` to inspect the layer names with their original spelling.

### Preserving WebP color beneath transparency

GDAL 3.4 adds a WebP creation option that preserves RGB values under fully transparent pixels. Use `gdal_translate -of WEBP -co EXACT=YES rgba.tif output.webp`.

### Quotes in GeoRaster connection strings (3.12.3)

The GeoRaster driver preserves double quotes in database connection strings.

### Raster format options (3.13.0)

The AVIF driver can read and write 16-bit samples with libavif 1.4 or newer. The ESRIC driver skips levels with a dimension of at least 2³¹ pixels and exposes the `IGNORE_OVERSIZED_LODS` open option. PDF adds the `SAVE_DPI_TO_PAM` open option, and MBTiles adds the `ELEVATION_TYPE` creation option.

### Restored BT raster support (3.11.4)

The `BT` driver is available again after its removal in 3.11.0.

### RLE4-compressed BMPs (3.12.2)

The BMP driver decodes 4-bit run-length encoded pixel data correctly.

### Rotated source rasters in PDF compositions

GDAL 3.11.0 allows rotated rasters in PDF compositions, so a source with a rotated geotransform can be used directly.

### Streaming XYZ output

GDAL 3.11 lets `gdal2xyz` write to VSI paths, including standard output. Pipe the XYZ records to another program with `python -m osgeo_utils.gdal2xyz dem.tif /vsistdout/`.

### Suppressing PE strings in Imagine output

The HFA driver can omit the ArcGIS projection engine string when creating an Imagine raster in GDAL 3.7. Use `gdal_translate -of HFA -co DISABLEPESTRING=YES input.tif output.img`.

### Surfer 6 binary grids (3.11.1)

The `GSBG` driver for Surfer 6 binary grids is available again after its removal in 3.11.0.

### Surfer ASCII grids (3.11.2)

The `GSAG` driver for Surfer ASCII grids is available again after its removal in 3.11.0.

### Surfer binary grid dimensions (3.11.2)

The `GSBG` and `GS7BG` drivers check for dimensions that would cause division by zero in `Create()` and `CreateCopy()`. `GS7BG` also checks for dimensions that would cause integer overflow.

### WebP world files

The GDAL 3.12.0 WebP driver can read and create `.wld` sidecars, so an image can carry an affine geotransform through a companion world file.

### XMP metadata on translated rasters

GDAL 3.2 copies XMP through `gdal_translate` by default. Use `gdal_translate -noxmp input.tif output.tif` to omit it, or use `gdal.Translate("output.tif", "input.tif", xmp=False)` in GDAL 3.5 and later.
