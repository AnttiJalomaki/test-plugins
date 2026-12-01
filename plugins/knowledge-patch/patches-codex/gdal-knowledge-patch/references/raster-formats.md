# Raster Formats

Source annotations identify the supplied guidance; product versions stated in the text retain their original scope.

- [GeoTIFF, COG and LIBERTIFF](#geotiff-cog-and-libertiff)
- [GTI and STAC catalogs](#gti-and-stac-catalogs)
- [JPEG, JPEG XL, JPEG 2000, HEIF and image formats](#jpeg-jpeg-xl-jpeg-2000-heif-and-image-formats)
- [NITF, CADRG and RPFTOC](#nitf-cadrg-and-rpftoc)
- [Hydrographic, elevation and scientific formats](#hydrographic-elevation-and-scientific-formats)
- [Planetary and remote sensing products](#planetary-and-remote-sensing-products)
- [Raster services, tiles and documents](#raster-services-tiles-and-documents)
- [Other raster formats and storage options](#other-raster-formats-and-storage-options)

## GeoTIFF, COG and LIBERTIFF

### 12-bit JPEG compression in GeoTIFF

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.4 enables 12-bit JPEG-in-TIFF with its bundled libtiff, independently of the libjpeg used for 8-bit data. For input with 12-bit samples, use `gdal_translate -ot UInt16 -co NBITS=12 -co COMPRESS=JPEG input.tif output.tif`.

### ArcGIS raster attribute tables in GeoTIFF

*Source: `3.11.0`.*

The GeoTIFF driver reads raster attribute tables from ArcGIS-style `.tif.vat.dbf` sidecar files.

### Choosing a COG tiling-scheme zoom

*Source: `gdal-3.11.2-past-releases-part-003`.*

With a tiling scheme, the GDAL 3.2 COG driver accepts `ZOOM_LEVEL_STRATEGY` to control how it selects a level from the input resolution. For example, use `gdal_translate -of COG -co TILING_SCHEME=GoogleMapsCompatible -co ZOOM_LEVEL_STRATEGY=UPPER input.tif output.tif` to round toward the finer level.

### COG and MiraMon raster creation

*Source: `3.13.0`.*

Use `GDALDriver::Create()` on the COG driver for random-write creation. The MiraMon raster driver gains creation support and exposes automatic palettes for categorical rasters.

### COG interleaving for multiband rasters

*Source: `3.11.0`.*

The COG driver accepts `INTERLEAVE=BAND` and `INTERLEAVE=TILE` at creation. For example, run `gdal_translate -of COG -co INTERLEAVE=TILE input.tif output.tif`.

### COG overview count

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.6 adds the `OVERVIEW_COUNT` creation option to control how many levels the driver generates. For example, run `gdal_translate -of COG -co OVERVIEW_COUNT=2 input.tif out.tif`.

### COG tile matrix and zoom selection

*Source: `gdal-3.11.1-past-releases-part-002`.*

The COG driver accepts an OGC Tile Matrix Set JSON file as `TILING_SCHEME` in GDAL 3.2. GDAL 3.5 adds an explicit zoom level, for example `gdal_translate -of COG -co TILING_SCHEME=grid.json -co ZOOM_LEVEL=12 input.tif out.tif`.

### Complex-valued COG output

*Source: `3.11.4`.*

The COG driver can create rasters with complex-valued bands.

### Compression and interleaving for internal GeoTIFF overviews

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.6 honors `COMPRESS_OVERVIEW` and `INTERLEAVE_OVERVIEW` when building internal GeoTIFF overviews. On a writable GeoTIFF, use `gdaladdo --config COMPRESS_OVERVIEW DEFLATE --config INTERLEAVE_OVERVIEW PIXEL image.tif 2 4`.

### Compression levels for LERC GeoTIFF overviews

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.4.1 accepts `LERC_DEFLATE` and `LERC_ZSTD` in `COMPRESS_OVERVIEW` for external overviews. Use `ZLEVEL_OVERVIEW` or `ZSTD_LEVEL_OVERVIEW` to tune the matching codec on internal or external overviews, for example `gdaladdo -ro --config COMPRESS_OVERVIEW LERC_ZSTD --config ZSTD_LEVEL_OVERVIEW 9 dem.tif 2 4`.

### Detecting the COG layout in GeoTIFF

*Source: `gdal-3.10.2-past-releases-part-003`.*

The GDAL 3.1 GeoTIFF reader exposes `LAYOUT=COG` in the `IMAGE_STRUCTURE` domain when it finds the layout declarations used by COGs. In Python, query `ds.GetMetadataItem("LAYOUT", "IMAGE_STRUCTURE")`.

### Directory listings during GeoTIFF creation

*Source: `3.12.3`.*

GeoTIFF creation honors `GDAL_DISABLE_READDIR_ON_OPEN=TRUE` for the output directory again, restoring the behavior from before 3.12.0.

### Editing metadata on read-only GeoTIFF handles

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.4.1 and 3.5 let setters for GCPs, geotransforms, spatial references, nodata and metadata persist changes from a read-only GeoTIFF handle to its PAM `.aux.xml` sidecar. For example, call `ds.SetGeoTransform(transform)` on a read-only `gdal.Open()` dataset to save the transform in the sidecar.

### Floating-point predictor for Float16 GeoTIFFs

*Source: `3.12.3`.*

The GeoTIFF driver accepts the floating-point predictor (`PREDICTOR=3`) for `Float16` output.

```sh
gdal_translate -ot Float16 -co COMPRESS=DEFLATE -co PREDICTOR=3 input.tif output.tif
```

### GeoTIFF attribute table sidecars in file lists

*Source: `3.11.1`.*

GeoTIFF's `GetFileList()` includes the raster attribute table sidecar `.vat.dbf` when present. File copies based on that list can carry the sidecar with the image.

### GeoTIFF half-precision storage

*Source: `3.11.0`.*

The GeoTIFF driver can create `Float16` bands and now exposes half-precision TIFF samples as `Float16` on read. When writing with `COMPRESS=JXL`, it emits the DNG 1.7 compression tag `52546`.

### GeoTIFF internal handles

*Source: `3.12.0`.*

Request the native TIFF handle with `GetInternalHandle("TIFF_HANDLE")`. The driver requires this handle name.

### GeoTIFF overviews and masks in SubIFDs

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 reads TIFF overviews and masks referenced through `TIFFTAG_SUBIFD`. The GTiff driver can expose these reduced-resolution images and masks when opening the parent image.

### Grid names in geodetic TIFF subdatasets

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.2 includes the `grid_name` metadata item in the subdataset description for Geodetic TIFF grids. Use the descriptions from `gdalinfo grids.tif` to identify a grid before opening its subdataset.

### Individual ISIS3 metadata keys in GeoTIFF

*Source: `3.12.2`.*

Query the `json:ISIS3` domain with a top-level key to retrieve just that part of the JSON. For example, from a GeoTIFF dataset `ds` with that key, use `ds.GetMetadataItem("IsisCube", "json:ISIS3")` in Python.

### Inspecting the tile matrix of a COG

*Source: `gdal-3.13.0-past-releases-part-003`.*

The GDAL 3.2 COG driver writes information about the chosen tile matrix in the `TILING_SCHEME` metadata domain. Inspect it with `gdalinfo -mdd TILING_SCHEME output.tif`.

### Interleaved RGB reads into RGBA buffers

*Source: `3.11.5`.*

LIBERTIFF can read a pixel-interleaved RGB TIFF into a pixel-interleaved RGBA buffer.

### Internal GeoTIFF masks

*Source: `gdal-3.10.3-past-releases-part-001`.*

GDAL 3.9 changes the default of `GDAL_TIFF_INTERNAL_MASK` to `YES`. When creating a mask on a writable GeoTIFF, set `GDAL_TIFF_INTERNAL_MASK=NO` to write the mask to an external `.msk` file.

### JPEG XL distance options for GTiff and COG

*Source: `3.11.4`.*

The `GTiff` and `COG` drivers warn when `JXL_DISTANCE` or `JXL_ALPHA_DISTANCE` is set without `JXL_LOSSLESS=NO`.

```sh
gdal_translate -of GTiff -co COMPRESS=JXL -co JXL_LOSSLESS=NO -co JXL_DISTANCE=1 input.tif output.tif
```

### JPEG XL in GeoTIFF and DNG

*Source: `3.10.1`.*

The GeoTIFF driver handles JPEG XL with Float16 samples and recognizes TIFF compression tag value `52546`, the JPEG XL identifier from DNG 1.7.

### JPEG XL settings for GeoTIFF overviews

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.9 adds `JXL_LOSSLESS_OVERVIEW`, `JXL_EFFORT_OVERVIEW`, `JXL_DISTANCE_OVERVIEW`, and `JXL_ALPHA_DISTANCE_OVERVIEW` for JPEG XL overview encoding. For lossy overviews, run `gdaladdo -ro --config COMPRESS_OVERVIEW JXL --config JXL_LOSSLESS_OVERVIEW NO --config JXL_DISTANCE_OVERVIEW 1 image.tif 2 4`.

### JPEG-compressed COGs from grayscale and alpha

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.8.1 converts a single image band plus alpha into a JPEG-compressed image band and a 1-bit mask when writing a COG with `COMPRESS=JPEG`. Account for the 1-bit mask when the source alpha contains intermediate transparency values.

### Large GeoTIFF metadata tags

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.4.2 removes the 32,000-byte limit on writing the `GDAL_METADATA` TIFF tag. Larger GDAL metadata payloads can be stored in the tag.

### Multithreaded COG overviews

*Source: `3.13.3`.*

The COG driver can build overviews with `BuildOverviews()` on multiband rasters with multiple threads enabled.

### NAVD88 in GeoTIFF

*Source: `gdal-3.11.4-past-releases-part-001`.*

GDAL 3.11.4 reads NAVD88 GeoTIFFs correctly with the PROJ 9.7 development database, which could previously cause the driver to report Derived California Orthometric Heights of 1988 epoch 2025.

### Overview controls for COGs

*Source: `3.11.1`.*

Overview commands surface the COG driver's `IGNORE_COG_LAYOUT_BREAK` diagnostic. `gdaladdo -clean` and `gdal raster overview delete` handle the option automatically when removing overviews, which preserves the COG layout.

### Planetary metadata inside GeoTIFF

*Source: `gdal-3.12.0-past-releases-part-001`.*

The GDAL 3.12.0 GeoTIFF driver's `CreateCopy()` stores `json:ISIS3` and `json:VICAR` metadata in the TIFF `GDAL_METADATA` tag. Query those domains on the output dataset to retrieve the embedded labels.

### Reading a COG's overview resampling method

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.12.0 records the COG overview resampling method in `IMAGE_STRUCTURE` metadata. In Python, read it with `ds.GetMetadataItem("OVERVIEW_RESAMPLING", "IMAGE_STRUCTURE")` when the item is present.

### Reading newly created multithreaded GeoTIFFs

*Source: `3.10.3`.*

A compressed GeoTIFF created in multithreaded mode can be read immediately after creation, restoring behavior that regressed in 3.10.1.

### Recomputing COG statistics

*Source: `gdal-3.12.0-past-releases-part-001`.*

In GDAL 3.12.0, the COG creation option `STATISTICS=YES` recomputes statistics even when the source has them.

### Reduced bit depth in COG output

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7 adds `NBITS` to COG creation. For Byte classes in the range 0–15, use `gdal_translate -of COG -co NBITS=4 classes.tif packed.tif`.

### RGB and near-infrared GeoTIFF output

*Source: `3.11.4`.*

The `GTiff` driver can create a red, green, blue, and near-infrared raster with `PHOTOMETRIC` left unset.

### Separate resampling for COG warps and overviews

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.2 lets `WARP_RESAMPLING` and `OVERVIEW_RESAMPLING` override `RESAMPLING` for their respective operations. For example, run `gdal_translate -of COG -co TILING_SCHEME=GoogleMapsCompatible -co WARP_RESAMPLING=BILINEAR -co OVERVIEW_RESAMPLING=AVERAGE input.tif out.tif` to apply both settings when the COG driver handles reprojection.

### Short NoData values in BigTIFF

*Source: `3.13.1`.*

LIBERTIFF correctly reads BigTIFF NoData values whose stored string representations are between four and eight bytes long.

### Source masks as COG alpha bands

*Source: `3.11.5`.*

`gdal_translate` can select an RGB source's mask as the fourth output band when creating a COG, including when the source has overviews. The output band is tagged as alpha.

```sh
gdal_translate -of COG -b 1 -b 2 -b 3 -b mask rgb-with-mask.tif output.tif
```

### Sparse and lossless WebP TIFF overviews

*Source: `gdal-3.10.2-past-releases-part-002`.*

Use `SPARSE_OK_OVERVIEW=YES` to allow sparse TIFF overview tiles. GDAL 3.6 also accepts `WEBP_LOSSLESS_OVERVIEW=YES` when creating WebP-compressed overviews.

### Sparse COG creation

*Source: `gdal-3.11.2-past-releases-part-003`.*

From GDAL 3.2, `gdal_translate -of COG -co SPARSE_OK=YES input.tif output.tif` lets the COG driver omit empty blocks.

### Statistics in cloud-optimized GeoTIFF output

*Source: `gdal-3.11.1-past-releases-part-001`.*

The COG driver accepts `STATISTICS=AUTO`, `YES`, or `NO` from GDAL 3.8. To write statistics with a new COG, run `gdal_translate -of COG -co STATISTICS=YES input.tif output.tif`.

### Thread-safe GeoTIFF reads with LIBERTIFF

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.11 adds `LIBERTIFF`, a native, thread-safe, read-only GeoTIFF driver. Select it explicitly with `gdalinfo -if LIBERTIFF scene.tif`.

### TIFF and ENVI band metadata

*Source: `3.13.0`.*

ENVI recognizes the `bbl` bad-band list, and GeoTIFF can read band wavelength, full width at half maximum, and bad-band information from an ENVI `.hdr` sidecar. GeoTIFF may report `LAYOUT=COG` in the `IMAGE_STRUCTURE` domain for qualifying files without GDAL's ghost area.

### TIFF overview block sizes

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.1 uses the full-resolution image's block size by default for overviews of a suitably tiled TIFF. For example, overviews of a TIFF tiled in 256-by-256 blocks can inherit those dimensions.

### TIFF palette scale factors

*Source: `gdal-3.10.2-past-releases-part-001`.*

For a TIFF whose palette uses a multiplier of 256 to store 8-bit components as TIFF color-map values, open it with `gdalinfo -oo COLOR_TABLE_MULTIPLIER=256 palette.tif`.

### Unrecognized GeoTIFF color interpretations

*Source: `gdal-3.11.2-past-releases-part-001`.*

If GDAL 3.10 encounters an unrecognized color interpretation in a TIFF's `GDAL_METADATA`, it exposes the original value as band metadata. Read it with `band.GetMetadataItem("COLOR_INTERPRETATION")`.

### Updating cloud-optimized GeoTIFFs

*Source: `gdal-3.11.0-past-releases-part-001`.*

Starting in GDAL 3.8, opening a cloud-optimized GeoTIFF for update requires `IGNORE_COG_LAYOUT_BREAK=YES`, because edits can break its optimized layout. In Python, an explicit update open is `gdal.OpenEx("scene.tif", gdal.OF_UPDATE, open_options=["IGNORE_COG_LAYOUT_BREAK=YES"])`.

### Very wide TIFF blocks in LIBERTIFF

*Source: `3.12.2`.*

LIBERTIFF handles blocks whose width times the sample size in bytes exceeds `INT_MAX`. It also reads 1-bit strips with widths from 2,147,483,641 through 2,147,483,647 pixels.

### WebP quality for TIFF overviews

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 reads the `WEBP_LEVEL_OVERVIEW` setting when creating WebP-compressed TIFF overviews. For example, use `gdaladdo -ro --config COMPRESS_OVERVIEW WEBP --config WEBP_LEVEL_OVERVIEW 85 image.tif 2 4`.

### WEBP-compressed RGBA in LIBERTIFF

*Source: `3.11.2`.*

LIBERTIFF can read WEBP-compressed RGBA images whose fully opaque tiles or strips omit the alpha component.

## GTI and STAC catalogs

### Alpha during GTI reprojection

*Source: `3.12.3`.*

When GTI reprojects source tiles on the fly, it creates a destination alpha band only when needed.

### Band metadata in tiled STAC assets

*Source: `gdal-3.11.3-past-releases-part-001`.*

The STACTA driver in GDAL 3.8.2 can read band metadata from the unified `bands` representation in STAC 1.1. It can obtain band count, type, nodata, scale, offset, and units from the metadata without fetching a metatile.

### Cloud URLs in STACTA tile templates

*Source: `gdal-3.12.0-past-releases-part-001`.*

The GDAL 3.12.0 STACTA driver recognizes `gs://`, `az://`, and `azure://` in tile URL templates. It can also retry a failed `/vsicurl/` access through the corresponding S3, Google Cloud Storage, or Azure VSI handler.

### Color tables on single-band GTI mosaics

*Source: `3.10.1`.*

A single-band GTI mosaic exposes the color table from its sample tile, so a paletted mosaic can be rendered with the source palette.

### Downsampled reads from masked GTI datasets

*Source: `3.12.4`.*

Downsampled reads work on GTI datasets that have both a mask band and overviews.

### Generating a GTI descriptor

*Source: `gdal-3.10.2-past-releases-part-001`.*

`gdaltindex -vrtti_filename mosaic.gti -tr 10 10 tiles.gpkg tile1.tif tile2.tif` writes a GTI XML descriptor alongside the vector tile index. The utility is also callable from C as `GDALTileIndex()`.

### GTI metadata from STAC GeoParquet assets

*Source: `3.10.1`.*

GTI opens STAC GeoParquet indexes without `assets.image.href` and reads `assets.<name>.proj:epsg` and `assets.<name>.proj:transform` for named assets. It also recognizes `proj:code`, `proj:wkt2`, and `proj:projjson`, reads common band names, central wavelengths, and full widths at half maximum from `eo:bands` for any asset name, and obtains scale and offset from `raster:bands`.

### GTI overview numbering and nested overviews

*Source: `gdal-3.10.2-past-releases-part-001`, `gdal-3.11.0-past-releases-part-001`.*

In GTI index metadata, number `OVERVIEW_<idx>_*` entries from zero.

GDAL 3.9.2 automatically includes overviews of a GTI dataset's overviews. Pass `-oo OVERVIEW_LEVEL=NONE` when opening a GTI dataset to disable this behavior.

### GTI projection and interleaving

*Source: `3.13.0`.*

GTI supports `SRS_BEHAVIOR=OVERRIDE` and `SRS_BEHAVIOR=REPROJECT`. The `INTERLEAVE=BAND|PIXEL` metadata item controls interleaving, including band interleaving when warping tiles on the fly.

### GTI reads with unreadable source tiles

*Source: `3.11.5`.*

A GTI mosaic's `RasterIO()` call fails if a source tile required for the read is unreadable. Check the read result before using the buffer.

### GTI tile selection

*Source: `3.12.0`.*

A GTI tile index can use a SQL query to select tile features in place of naming a layer or table. GTI also converts `s3://` asset paths in STAC GeoParquet indexes to `/vsis3/`.

### GTI warping memory

*Source: `3.12.3`.*

Use the GTI open option `WARPING_MEMORY_SIZE` to control the memory available for warping source tiles, as in `gdalinfo -oo WARPING_MEMORY_SIZE=64 mosaic.gti`.

### POST pagination for STAC items

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.9.1 adds POST pagination to STACIT, allowing the driver to follow catalog pages that require a POST request.

### Relative filenames in GTI

*Source: `3.12.4`.*

For XML and `.gti.gpkg` datasets, GTI resolves relative filenames against the directory containing the main dataset file.

### Single-item STAC rasters

*Source: `gdal-3.11.2-past-releases-part-001`.*

From GDAL 3.10, STACIT accepts a STAC Item with a top-level `Feature` as well as a `FeatureCollection`. Driver checks on the resulting dataset report `STACIT`.

### South-up tiles in GTI

*Source: `3.12.1`.*

The GTI driver accepts south-up source tiles and warps them to north-up when building the mosaic.

### STAC 1.1 in STACIT

*Source: `3.10.2`.*

The STACIT raster driver supports STAC 1.1. For driver identification, any two of `proj:transform`, `proj:bbox`, and `proj:shape` suffice for the projection metadata check.

### STAC collection asset URLs in GTI

*Source: `3.12.1`.*

Automatic URL rewriting such as `gs://` to `/vsigs/` applies only to STAC collection catalogs.

### STAC GeoParquet detection and band metadata in GTI

*Source: `3.12.1`.*

GTI recognizes `stac_extensions` as a STAC GeoParquet marker alongside `stac_version`. It also understands the top-level `bands` object and version 2.0 of the STAC Electro-Optical extension.

### STAC projection metadata without an EPSG code

*Source: `gdal-3.12.0-past-releases-part-002`.*

When `gdalinfo -json` represents a CRS only with `proj:wkt2` or `proj:projjson`, GDAL 3.7.2 also writes `stac["proj:epsg"]` as `null`. STACIT can open items that supply either CRS representation without a `proj:epsg` member.

### STACIT overlap handling

*Source: `gdal-3.10.2-past-releases-part-001`.*

Use the `OVERLAP_STRATEGY` open option to control how STACIT handles fully overlapping sources, including their nodata values. Set `-oo MAX_ITEMS=0` to remove the item limit in 3.9.1 and later.

### STACIT pagination requests

*Source: `3.12.1`.*

STACIT omits the empty JSON object body from its initial pagination request.

### Timestamp-based GTI overview refresh

*Source: `3.11.1`.*

`gdaladdo --partial-refresh-from-source-timestamp` supports GTI mosaics as well as VRT datasets. For an existing GTI mosaic with overviews, run `gdaladdo --partial-refresh-from-source-timestamp mosaic.gti`.

### WebP and JPEG XL tiles in STACTA

*Source: `gdal-3.12.1-past-releases-part-001`.*

The GDAL 3.12.0 STACTA reader accepts WebP and JPEG XL tiles in a tiled-assets catalog.

## JPEG, JPEG XL, JPEG 2000, HEIF and image formats

### Applying JPEG orientation

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.7 adds `APPLY_ORIENTATION=YES` to the JPEG and JPEGXL drivers. For example, use `gdalinfo -oo APPLY_ORIENTATION=YES photo.jpg` to apply the EXIF orientation when reading pixels.

### Auxiliary metadata for thermal JPEGs

*Source: `gdal-3.12.4-past-releases-part-001`.*

GDAL 3.12.0 enables Persistent Auxiliary Metadata for FLIR and DJI thermal images. Their thermal subdatasets can use GDAL auxiliary metadata sidecars.

### AVIF inputs larger than 10 MB

*Source: `3.10.3`.*

The AVIF driver can read images larger than 10 MB.

### Converting JPEG XL to Byte

*Source: `3.11.4`.*

Use `gdal_translate -ot Byte non_byte.jxl byte.jxl` to convert a JPEG XL image with a non-Byte sample type to a Byte JPEG XL image.

### DJI thermal JPEGs

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.0 reads DJI thermal imagery stored in JPEG APP3 segments. Use the thermal subdataset reported by `gdalinfo`, which also exposes the metadata available to the JPEG driver.

### Embedded imagery in FLIR JPEGs

*Source: `gdal-3.13.0-past-releases-part-001`.*

The GDAL 3.13.0 JPEG driver can read the embedded image in a FLIR JPEG in addition to the thermal image data.

### FLIR thermal JPEGs

*Source: `3.11.1`.*

The JPEG driver reads FLIR thermal images stored as little-endian 16-bit PNG. It exposes `IRWindowTransmission` and `IRWindowTemperature` separately.

### Gray and alpha channel definitions in JP2

*Source: `3.12.4`.*

When writing a JP2 with three gray bands and an alpha band, JP2OpenJPEG writes unique type and association pairs in the `CDEF` channel definition box.

### Half-precision samples in standalone JPEG XL

*Source: `gdal-3.11.3-past-releases-part-001`.*

The `JPEGXL` driver in GDAL 3.11 can open images with half-precision samples. It exposes those bands as `Float32`.

### HEIF creation and geographic metadata

*Source: `3.11.0`.*

The HEIF driver supports `CreateCopy()`, and libheif 1.19 enables tile reads and read-only GeoHEIF support. The AVIF driver can also read GeoHEIF when built against the libavif development version required by this release.

### HTJ2K codestream extensions

*Source: `gdal-3.12.1-past-releases-part-003`.*

The GDAL 3.4 JP2KAK driver accepts HTJ2K codestreams named with the `.jhc` extension.

### JP2Grok raster read buffers

*Source: `3.13.2`.*

JP2Grok supports `Float32` and `Float64` output buffers and handles 16-bit buffers in block reads.

### JPEG 2000 color space in JP2KAK

*Source: `gdal-3.10.3-past-releases-part-001`.*

JP2KAK defaults to `Cycc=YES` in GDAL 3.10. Use `gdal_translate -of JP2KAK -co Cycc=NO rgb.tif rgb.jp2` to disable the conversion to YCbCr for an RGB source.

### JPEG 2000 packet-length markers

*Source: `gdal-3.11.2-past-releases-part-003`.*

With OpenJPEG newer than 2.3.1, the GDAL 3.2 JP2OpenJPEG driver can write packet-length marker segments. Run `gdal_translate -of JP2OpenJPEG -co PLT=YES input.tif output.jp2` to add them.

### JPEG 2000 tile-part length markers

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.4 can write tile-part length markers through JP2OpenJPEG when built with OpenJPEG 2.5 or later. Run `gdal_translate -of JP2OpenJPEG -co TLM=YES input.tif output.jp2`.

### JPEG XL distance range

*Source: `gdal-3.12.2-past-releases-part-001`.*

The standalone `JPEGXL` writer in GDAL 3.10.0 accepts lossy `DISTANCE` values from `0.01` through `25`.

### JPEG2000 text box payloads

*Source: `3.12.1`.*

The JPEG2000 writer omits the trailing NUL byte from label (`lbl `) and XML (`xml `) box payloads. Read these payloads using their box lengths.

### KTX2 and Basis Universal textures

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.6 adds read and write support for KTX2 and Basis Universal textures when built with the required basisu fork. Select the output with `gdal_translate -of KTX2 texture.tif texture.ktx2` or `gdal_translate -of BASISU texture.tif texture.basis`.

### Lenient JPEG 2000 decoding

*Source: `gdal-3.11.0-past-releases-part-002`.*

With OpenJPEG 2.5 or later, the GDAL 3.5 JP2OpenJPEG driver can attempt to decode some damaged files in lenient mode. Run `gdalinfo -if JP2OpenJPEG -oo STRICT=NO image.jp2`.

### Masked standalone Lerc2 files

*Source: `3.13.1`.*

The MRF driver can decode standalone Lerc2 files containing masks when GDAL is built with liblerc 3.0 or newer.

### Missing GeoHEIF geotransforms

*Source: `3.13.1`.*

A GeoHEIF dataset without an affine geotransform reports the transform as unavailable.

### Multiple JPEG 2000 quality values in NITF

*Source: `gdal-3.13.3-download-part-001`.*

GDAL 3.9.3 honors comma-separated `QUALITY` values when the NITF writer uses JP2OpenJPEG. For example, run `gdal_translate -of NITF -co IC=C8 -co JPEG2000_DRIVER=JP2OpenJPEG -co QUALITY=25,50,75 input.tif output.ntf`.

### New raster readers and JPEG 2000 support

*Source: `3.13.0`.*

The read-only `E57` driver opens 2D images from ASTM E2807 files, and `CPHD` opens SAR Compensated Phase History Data through the multidimensional API. The `JP2GROK` driver reads and writes JPEG 2000 using an AGPLv3 toolkit.

### NITF JPEG 2000 profiles

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.4 adds the `NPJE_VISUALLY_LOSSLESS` and `NPJE_NUMERICALLY_LOSSLESS` NITF creation profiles with JP2OpenJPEG for NCDRD output. For example, run `gdal_translate -of NITF -co IC=C8 -co JPEG2000_DRIVER=JP2OpenJPEG -co PROFILE=NPJE_NUMERICALLY_LOSSLESS input.tif output.ntf`.

### PNG background colors

*Source: `3.12.0`.*

The PNG driver reads and writes background color through the `BACKGROUND_COLOR` dataset metadata item. Use the creation option `ZLEVEL=0` for uncompressed image data.

### Preserving WebP color beneath transparency

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.4 adds a WebP creation option that preserves RGB values under fully transparent pixels. Use `gdal_translate -of WEBP -co EXACT=YES rgba.tif output.webp`.

### Reconstructing JPEG from JPEG XL

*Source: `gdal-3.11.1-past-releases-part-001`.*

The GDAL 3.7 JPEG driver can reconstruct a JPEG losslessly from a JPEG XL file that contains a JPEG reconstruction box. Request that path with `gdal_translate -of JPEG -co LOSSLESS_COPY=YES encoded.jxl reconstructed.jpg`.

### RLE4-compressed BMPs

*Source: `3.12.2`.*

The BMP driver decodes 4-bit run-length encoded pixel data correctly.

### Selecting what to inspect in JPEG 2000 files

*Source: `gdal-3.11.2-past-releases-part-002`.*

In GDAL 3.6, `GDALGetJPEG2000Structure()` accepts `JP2_BOXES`, `CODESTREAM_MARKERS`, `STOP_AT_SOD`, and `ALLOW_GET_FILE_SIZE`. Pass `STOP_AT_SOD=YES` in the option list to stop parsing the codestream at the start-of-data marker.

### Single-band HEIF output

*Source: `gdal-3.13.0-past-releases-part-001`.*

The HEIF driver in GDAL 3.13.0 can write a single-band image. For example, run `gdal_translate -of HEIF grayscale.tif grayscale.heif` with the HEIF driver enabled.

### Standalone JPEG XL georeferencing

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.6's `JPEGXL` driver reads and writes georeferencing in a GeoJP2 UUID box inside a JUMBF box. With libjxl available, write a standalone file using `gdal_translate -of JPEGXL input.tif output.jxl`. The driver writes via `CreateCopy()` and has no in-place update mode.

### Treating JPEG warnings as errors

*Source: `gdal-3.13.3-download-part-001`.*

GDAL 3.9.3 corrects inverted handling of `GDAL_ERROR_ON_LIBJPEG_WARNING`. Use `gdalinfo --config GDAL_ERROR_ON_LIBJPEG_WARNING YES -checksum image.jpg` to treat libjpeg warnings as errors when reading the image.

### Updating WEBP-compressed MBTiles

*Source: `3.10.3`.*

The MBTiles driver supports updating tiles in WEBP-compressed datasets.

### WebP world files

*Source: `gdal-3.12.0-past-releases-part-001`.*

The GDAL 3.12.0 WebP driver can read and create `.wld` sidecars, so an image can carry an affine geotransform through a companion world file.

## NITF, CADRG and RPFTOC

### C4 compression for NITF CADRG

*Source: `3.13.2`.*

When creating a CADRG product with the NITF driver, `-co PRODUCT_TYPE=CADRG -co IC=C4` is an accepted option combination.

### CADRG and NITF options

*Source: `3.13.0`.*

NITF can write CADRG, and `gdal driver rpftoc create` can produce a CADRG `A.TOC` index. The RPFTOC open option `FORCE_RGBA=YES` requests RGBA output. The NITF creation options `NITF_FDT` and `NITF_IDATIM` accept `NOW` for the current time.

### Complex SAR bands in NITF

*Source: `3.11.0`.*

The NITF driver exposes a SAR product's I and Q channels as one complex band. Adjust band selection and buffer types for code that previously read the channels separately.

### Inspecting NITF RPF attributes

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.0 lets the NITF driver report all RPF attributes it reads. Run `gdalinfo --config RPF_SHOW_ALL_ATTRIBUTES=YES -mdd all image.ntf` to inspect them.

### NITF bit depth on creation

*Source: `gdal-3.10.3-past-releases-part-001`.*

The NITF writer accepts `NBITS` as an alias for `ABPP` and passes the requested bit depth to the JPEG 2000 driver. For example, use `gdal_translate -of NITF -co IC=C8 -co NBITS=12 image.tif image.ntf` for 12-bit JPEG 2000 imagery from a compatible source.

### NITF data extension segment metadata

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.3 adds the `xml:DES` metadata domain and the `DES` creation option. Inspect the domain with `gdalinfo -mdd xml:DES scene.ntf`. Starting in GDAL 3.4, field names in this XML omit the `NITF_` prefix.

### NITF RPFIMG coverage coordinates

*Source: `3.12.2`.*

The NITF driver reports the latitude and longitude fields in their correct positions in the RPFIMG `CoverageSectionSubheader`.

### NITF sensor data extensions

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7 decodes the data in `CSATTB`, `CEEPHB`, and `CSSFAB` GLAS/GFM data extension segments as XML fields. GDAL 3.7.2 adds support for the `CSCSDB` Common Sensor Covariance Support Data segment.

### NITF tagged records in extended headers

*Source: `gdal-3.12.1-past-releases-part-001`.*

The GDAL 3.12.1 NITF reader exposes tagged record extensions stored in the extended header, so those records can be retrieved through the driver.

### NITF validation at open time

*Source: `gdal-3.10.3-past-releases-part-001`.*

Enable NITF validation and reject inputs that fail it with `gdalinfo -oo VALIDATE=YES -oo FAIL_IF_VALIDATION_ERROR=YES image.ntf`.

### Polar georeferencing in RPFTOC

*Source: `3.12.3`.*

The RPFTOC driver correctly georeferences imagery in polar zones.

### Transparency in paletted NITF rasters

*Source: `gdal-3.13.0-past-releases-part-001`.*

When a single-band paletted NITF has no other indication of transparency, GDAL 3.13.0 infers a transparent palette entry only when raster blocks are missing.

### Wavelength units in NITF

*Source: `3.13.1`.*

The NITF driver recognizes all `WAVE_LENGTH_UNIT` cases when reading a `BANDSB` tagged record extension.

### XML payloads in NITF data extensions

*Source: `gdal-3.12.4-past-releases-part-001`.*

In GDAL 3.9.0, the NITF driver's `xml:DES` domain exposes the `XML_DATA_CONTENT` payload as an `<xml_content>` child of the `DESDATA` field. Read that child directly as XML.

## Hydrographic, elevation and scientific formats

### BAG resampling by sample count

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 adds `COUNT` as a BAG `VALUE_POPULATION` strategy and removes the interpolated resampled raster. To inspect sample counts per output cell, run `gdalinfo -oo MODE=RESAMPLED_GRID -oo VALUE_POPULATION=COUNT survey.bag`.

### BSB chart boundaries

*Source: `gdal-3.10.2-past-releases-part-003`.*

The BSB driver in GDAL 3.1 exposes chart `PLY` coordinates as a WKT polygon in the `BSB_CUTLINE` metadata item. Retrieve it with `ds.GetMetadataItem("BSB_CUTLINE")`.

### CAMS atmospheric forecasts in GRIB

*Source: `gdal-3.12.4-past-releases-part-001`.*

GDAL 3.12.0 adds ECMWF GRIB1 parameter tables 210, 215, 217, and 218. The GRIB driver can use these tables to decode CAMS global atmospheric composition forecasts.

### CCSDS-compressed GRIB data

*Source: `gdal-3.11.3-past-releases-part-001`.*

GDAL 3.8 can decompress CCSDS Adaptive Entropy Coding in GRIB files when built with `libaec`.

### Depth-only S-102 products

*Source: `3.11.1`.*

The S-102 driver opens products without an uncertainty component and returns the nodata value for depth-only products.

### DIMAP2 cloud and snow coverage

*Source: `3.13.2`.*

The DIMAP2 driver exposes `CLOUD_COVERAGE` and `SNOW_COVERAGE` as dataset metadata items.

### DTED point registration

*Source: `gdal-3.10.2-past-releases-part-003`.*

Set `DTED_APPLY_PIXEL_IS_POINT=TRUE` to apply the DTED driver's pixel-is-point adjustment to the reported geotransform. For example, run `gdalinfo --config DTED_APPLY_PIXEL_IS_POINT TRUE tile.dt1`.

### DTED signed elevation values

*Source: `3.12.0`.*

Set `DTED_ASSUME_COMPLIANT=YES` to bypass the DTED driver's two's-complement correction for elevations below −16000.

### FITS image row order

*Source: `gdal-3.12.1-past-releases-part-003`.*

The GDAL 3.3 FITS driver flips image rows vertically during both reads and writes. Account for this reversal when comparing GDAL row indices with the stored FITS image.

### FITS scale, offset, and spatial reference

*Source: `gdal-3.12.1-past-releases-part-003`.*

The GDAL 3.0 FITS raster driver reads and writes band scale and offset and uses the FITS World Coordinate System to read and write the spatial reference.

### Half-degree SRTM tiles

*Source: `gdal-3.11.4-past-releases-part-001`.*

The SRTMHGT driver supports half-degree datasets from GDAL 3.9.2. GDAL 3.10 explicitly supports both reading and writing them.

### Interpolating BAG refinement grids

*Source: `gdal-3.10.3-past-releases-part-001`.*

Open a variable-resolution BAG with `gdalinfo -oo MODE=INTERPOLATED survey.bag` to get an interpolated raster based on the refinement grid nodes. The driver uses chiefly bilinear interpolation in this mode.

### Longitude normalization in GRIB

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.4 translates GRIB longitudes between the file's 0–360 degree range and GDAL's −180–180 degree range on reads and writes. Use the geotransform returned by GDAL to locate pixels in a grid that crosses the range boundary.

### NASADEM products in the SRTMHGT driver

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.4 reads `.hgts` files from NASADEM SHHP and the `.err`, `.img`, `.num`, `.img.num`, and `.swb` auxiliary files from other NASADEM products.

### Negative HF2 elevations

*Source: `3.12.2`.*

The HF2 driver correctly reads elevations below zero.

### NOAA geodetic correction grids

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.7 adds the read-only `NOAA_B` raster driver for NOAA GEOCON and NADCON5 `.b` grids. Inspect a grid with `gdalinfo -if NOAA_B grid.b`.

### NSIDC sea ice concentrations

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.7 adds the read-only `NSIDCbin` raster driver for sea ice concentration products in the NSIDC binary format.

### Product-defined coordinate systems in S-100

*Source: `gdal-3.12.4-past-releases-part-001`.*

The S-10x drivers in GDAL 3.12.0 can decode custom coordinate reference systems stored in the product.

### Raster extensions in FITS files

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 exposes image extensions of a multi-extension FITS file as raster subdatasets. Run `gdalinfo observations.fits` and use the reported subdataset name to open the desired extension.

### Rotated latitude-longitude grids in GRIB2 output

*Source: `gdal-3.11.5-past-releases-part-001`.*

The GRIB driver in GDAL 3.8 can write the CRS of a rotated latitude-longitude grid in GRIB2 output.

### S-100 data coding format names

*Source: `3.13.3`.*

The S-102, S-104, and S-111 drivers use corrected `dataCodingFormat` enumeration names when writing and validating products.

### S-100 product editions

*Source: `3.12.0`.*

S-102 edition 3.0 and editions 2.0 of S-104 and S-111 support reading multiple feature instance groups. S-104 and S-111 expose `verticalCS` in metadata.

### S-100 product output

*Source: `3.13.0`.*

Use `CreateCopy()` to write S-102 3.0, S-104 2.0, or S-111 2.0 products. S-104 can expose an uncertainty band, and S-111 exposes speed and direction uncertainty bands when present.

### S-102 feature attribute types

*Source: `gdal-3.12.2-past-releases-part-001`.*

In GDAL 3.12.0, the S-102 reader maps boolean and date fields in `featureAttributeTable` to the corresponding GDAL types.

### Spatial metadata for S-102 survey quality

*Source: `gdal-3.12.4-past-releases-part-001`.*

The GDAL 3.9.0 S-102 driver reads spatial metadata from the `QualityOfSurvey` group, so callers can inspect the quality coverage alongside the bathymetry.

### Surfer 6 binary grids

*Source: `3.11.1`.*

The `GSBG` driver for Surfer 6 binary grids is available again after its removal in 3.11.0.

### Surfer ASCII grids

*Source: `3.11.2`.*

The `GSAG` driver for Surfer ASCII grids is available again after its removal in 3.11.0.

### Surfer binary grid dimensions

*Source: `3.11.2`.*

The `GSBG` and `GS7BG` drivers check for dimensions that would cause division by zero in `Create()` and `CreateCopy()`. `GS7BG` also checks for dimensions that would cause integer overflow.

### Temperature differences in GRIB

*Source: `gdal-3.12.1-past-releases-part-003`.*

GDAL 3.1 exempts derived quantities such as forecast spread and dew-point depression from the driver's Kelvin-to-Celsius conversion. Consumers can use those values directly as temperature differences.

### Transverse Mercator in GRIB2

*Source: `3.10.3`.*

The GRIB2 driver handles Transverse Mercator grids with negative easting values or a scale factor other than `0.9996`.

### Warping directly to BAG

*Source: `gdal-3.12.1-past-releases-part-003`.*

The GDAL 3.2 BAG driver supports direct raster creation, which enables output such as `gdalwarp -of BAG -ot Float32 depth.tif warped.bag` from a georeferenced depth raster.

### Water levels and surface currents

*Source: `gdal-3.11.4-past-releases-part-001`.*

GDAL 3.9 adds read-only raster drivers `S104` for water level products and `S111` for surface current products. Both require libhdf5.

### Water-level and surface-current metadata

*Source: `gdal-3.13.0-past-releases-part-001`.*

In GDAL 3.13.0, the S-104 reader exposes `timePoint`, `waterLevelTrendThreshold`, and `trendInterval` from the values group, plus uncertainty metadata such as `horizontalPositionUncertainty` and `verticalUncertainty`. The S-111 reader exposes `timePoint` and `dataDynamicity`.

## Planetary and remote sensing products

### Auxiliary rasters in Sentinel-2 SAFE_COMPACT products

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.1 can expose the Level-2A AOT, WVP, SCL, CLD, and SNW rasters from Sentinel-2 SAFE_COMPACT products. Inspect the product's subdatasets to access these bands.

### Calibration metadata on compressed PDS3 images

*Source: `gdal-3.13.2-past-releases-part-001`.*

For compressed imagery, the GDAL 3.13 PDS3 driver reads scale, offset, and nodata from the label's uncompressed image section. Read those values from the raster band when converting the product.

### ISIS3 label conversion

*Source: `3.12.2`.*

ISIS3 conversion between PVL and JSON handles repeated keywords and array elements with units.

### Missing granules in Sentinel-2 geolocation

*Source: `3.12.2`.*

The SENTINEL2 driver can handle expected missing granules when opening geolocation-enabled subdatasets.

### Named objects in ISIS3 JSON labels

*Source: `gdal-3.12.0-past-releases-part-001`.*

In GDAL 3.12.0, a PVL `Object` or `Group` with a `Name` attribute appears in `json:ISIS3` under a key of the form `<object-or-group-id>_<Name>`. Update code that uses the object or group identifier as its lookup key.

### Opening a PDS3 product through VICAR

*Source: `gdal-3.10.2-past-releases-part-003`.*

Set `GDAL_TRY_PDS3_WITH_VICAR=YES` to let the VICAR driver open a PDS3 product containing a VICAR label. The PDS3 driver itself exposes the PDS label in the `json:PDS` metadata domain.

### PALSAR-2 and PALSAR-3 raster input

*Source: `gdal-3.13.2-past-releases-part-001`.*

The GDAL 3.13 SAR_CEOS driver can open JAXA PALSAR-2 ALOS-2 and PALSAR-3 ALOS-4 Level 1.x products. It also supports 64-bit file offsets.

### PDS3 images with DCT-decompressed storage

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.0 can read PDS3 products whose label declares `ENCODING_TYPE=DCT_DECOMPRESSED`. Open the labeled product directly with the PDS3 driver.

### PDS4 horizontal display direction

*Source: `gdal-3.11.2-past-releases-part-001`.*

The PDS4 driver in GDAL 3.10 flips imagery horizontally when the label sets `horizontal_display_direction` to `Right to Left`. Use the raster returned by the driver when interpreting pixel positions in these products.

### PDS4 label-only creation

*Source: `gdal-3.10.2-past-releases-part-003`.*

The PDS4 driver in GDAL 3.1 accepts the creation option `CREATE_LABEL_ONLY=YES` for workflows that need a label for existing imagery. The generated label includes a `<Header>` element.

### PDS4 numeric types and nodata

*Source: `3.12.0`.*

The PDS4 driver supports `Int64` and `UInt64` rasters and reads hexadecimal `missing_constant` values. If `missing_constant` is absent, it uses `invalid_constant` as nodata.

### RADARSAT Constellation Mission rasters

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.11 adds the read-only `RCM` driver for RADARSAT Constellation Mission products. Open the product with `gdalinfo -if RCM product.xml`.

### Sentinel-1 SAFE footprints

*Source: `gdal-3.13.2-past-releases-part-001`.*

In GDAL 3.10, the SAFE driver exposes the Sentinel-1 product footprint as dataset metadata. Read it with `ds.GetMetadataItem("FOOTPRINT")` in Python.

### Sentinel-2 L1B geolocation

*Source: `gdal-3.12.1-past-releases-part-001`.*

The GDAL 3.12.0 Sentinel-2 driver reads L1B products that carry geolocation arrays in the MPC Sen2VM format.

### SNAP and OpenDRIVE drivers

*Source: `gdal-3.10.3-past-releases-part-001`.*

GDAL 3.10 adds the read-only raster driver `SNAP_TIFF` for Sentinel Application Processing GeoTIFFs. The read-only vector driver `XODR` opens OpenDRIVE road networks and requires libOpenDRIVE at build time.

### VICAR labels and binary prefixes

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 adds VICAR output and exposes the label in the `json:VICAR` metadata domain. Read image binary prefixes through the OGR layer.

### West-positive longitude in PDS4

*Source: `gdal-3.12.1-past-releases-part-003`.*

When writing a PDS4 projection, GDAL 3.4 negates the longitude parameters for west-positive labels. Select this convention with `gdal_translate -of PDS4 -co 'LONGITUDE_DIRECTION=Positive West' input.tif product.xml`.

## Raster services, tiles and documents

### ArcGIS tile package extents

*Source: `gdal-3.11.1-past-releases-part-001`.*

The ESRIC driver in GDAL 3.9.1 adds the `EXTENT_SOURCE` open option and defaults it to `FULL_EXTENT`. Raster bounds can change after upgrading when the package's full extent differs from its other stored extent.

### Canadian MapML tile matrix compatibility

*Source: `gdal-3.12.1-past-releases-part-003`.*

GDAL 3.3 corrects the resolution and scale denominators in `tms_MapML_CBMTILE.json`. The corrected matrix works with the COG driver's `TILING_SCHEME` option, and `gdal2tiles` can no longer use it.

### Content negotiation for OGC API Maps

*Source: `gdal-3.12.4-past-releases-part-001`.*

The OGCAPI driver in GDAL 3.9.0 negotiates image formats with OGC API Maps services and supports formats beyond PNG and JPEG.

### Extended-length Windows paths for KMLSuperOverlay

*Source: `3.11.4`.*

The `KMLSuperOverlay` driver can create datasets at extended-length paths on Windows.

### GeoPDF output encoding

*Source: `3.11.0`.*

The PDF driver no longer supports writing `GEO_ENCODING=OGC_BP`. Remove that creation option from scripts that generate PDFs.

### IIIF Image API 3.0

*Source: `3.11.1`.*

The WMS driver includes a mini-driver for the International Image Interoperability Framework (IIIF) Image API 3.0.

### MapML custom elements

*Source: `gdal-3.13.3-download-part-001`.*

The GDAL 3.12 MapML driver uses the custom-element forms of MapML tags. Update consumers that select tags by their old element names.

### PDF composition files

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.0 adds the PDF creation option `COMPOSITION_FILE=layout.xml` for complex documents. Use the installed `pdfcomposition.xsd` schema to prepare the XML and the `gdal_create_pdf.py` sample to generate the document.

### Preserving PDF layer names

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.1 makes PDF layer name laundering configurable. Run `gdalinfo --config GDAL_PDF_LAUNDER_LAYER_NAMES NO map.pdf` to inspect the layer names with their original spelling.

### Rectangular overlays in KML

*Source: `gdal-3.12.2-past-releases-part-001`.*

The KMLSuperOverlay driver in GDAL 3.10.0 recognizes a `GroundOverlay` with a `gx:LatLonQuad` that forms a rectangle.

### Rotated source rasters in PDF compositions

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.11.0 allows rotated rasters in PDF compositions, so a source with a rotated geotransform can be used directly.

### WCS coverage descriptions

*Source: `gdal-3.11.4-past-releases-part-001`.*

Starting in GDAL 3.7.3, the WCS driver omits the nonstandard `FORMAT` parameter from `DescribeCoverage` requests.

### WMS cache location

*Source: `gdal-3.11.3-past-releases-part-001`.*

In GDAL 3.9, the WMS driver's cache directory selection honors `XDG_CACHE_HOME`. For example, run `XDG_CACHE_HOME=/var/cache/myapp gdalinfo wms.xml` to choose a cache base for the process.

### WMS connection limits

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 adds `GDAL_MAX_CONNECTIONS` to configure the WMS driver's concurrent request limit. For example, open a WMS dataset with `gdalinfo --config GDAL_MAX_CONNECTIONS 4 service.xml`.

### WMS disk cache cleanup

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.2 exposes the cache cleanup timeout in the WMS service description. Set it within the cache configuration, for example `<Cache><CleanTimeout>120</CleanTimeout></Cache>`.

### WMTS capabilities request headers

*Source: `3.11.1`.*

WMTS honors the service XML's `<Accept>` value on `GetCapabilities` requests and handles conflicts with Accept headers set through `GDAL_HTTP_HEADERS` or `GDAL_HTTP_HEADER_FILE`.

### WMTS capabilities URL selection

*Source: `gdal-3.12.2-past-releases-part-001`.*

When reading a capabilities document, the GDAL 3.10.0 WMTS driver gives priority to the URL advertised under DCP/HTTP for the `GetCapabilities` operation.

### WMTS corner coordinates in reversed axis order

*Source: `3.10.1`.*

For a geographic CRS with latitude-longitude axis order, WMTS accepts a bounding box and `TopLeftCorner` supplied in the opposite order and emits a warning.

### WMTS layer extents and tile limits

*Source: `gdal-3.11.0-past-releases-part-002`.*

Starting in GDAL 3.4.2, the WMTS driver uses the layer extent without clipping it to `TileMatrixSetLimits` by default. This can change the bounds reported for an existing service.

### WMTS raster sample types

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 accepts a `<DataType>` element in WMTS service-description XML. Set it to the raster sample type when opening a WMTS that serves data such as 16-bit samples.

### WMTS tile coverage bounds

*Source: `gdal-3.13.3-download-part-001`.*

GDAL 3.9.2 clips the reported WMTS layer extent to the combined extent of its tile matrices and confines tile requests to the bounds and limits of each matrix.

## Other raster formats and storage options

### 64-bit integer MRF rasters

*Source: `gdal-3.12.4-past-releases-part-001`.*

The MRF driver supports 64-bit integer raster data in GDAL 3.10.0.

### Column order for XYZ rasters

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.10 adds the `COLUMN_ORDER` open option for XYZ rasters. For data whose columns are latitude, longitude, and elevation, use `gdalinfo -oo COLUMN_ORDER=YXZ points.xyz`.

### DEFLATE expansion in MRF

*Source: `3.10.3`.*

The MRF driver accepts DEFLATE output that is larger than the uncompressed input, so it can write incompressible data with DEFLATE.

### ENVI band metadata mapping

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.6 uses the ENVI header's `default bands` for RGB or gray color interpretation and maps `data gain values` and `data offset values` to band scale and offset. Read the latter with `band.GetScale()` and `band.GetOffset()`.

### ENVI dimension validation

*Source: `3.11.4`.*

The ENVI driver reports a warning or error if the header's `samples`, `lines`, or `bands` value exceeds `INT_MAX`.

### ENVI header selection

*Source: `gdal-3.12.1-past-releases-part-003`.*

When both `scene.bin.hdr` and `scene.hdr` exist, the GDAL 3.4 ENVI driver prefers `scene.bin.hdr` for `scene.bin`. This determines which header supplies the raster layout and georeferencing.

### Large band offsets in ENVI BSQ rasters

*Source: `3.13.3`.*

The ENVI driver can create and open multiband band-sequential (BSQ) rasters with band offsets greater than `INT_MAX`, restoring behavior from before 3.12.2.

### MIRAMON raster support

*Source: `3.12.0`.*

GDAL can open MiraMon raster datasets through a read-only driver.

### MRF caching opt-in

*Source: `3.13.2`.*

Set `MRF_ENABLE_CACHING` to enable MRF caching. This environment variable replaces `MRF_BYPASSCACHING`.

```sh
export MRF_ENABLE_CACHING=YES
```

### Multiband MiraMon geotransforms

*Source: `3.12.2`.*

The MiraMon raster driver reports the correct dataset geotransform for multiband rasters.

### Opening MRF rasters from TAR

*Source: `gdal-3.12.2-past-releases-part-001`.*

The GDAL 3.10.0 MRF driver can open an MRF dataset packaged in a TAR archive.

### Precision controls for XYZ output

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.0 adds the XYZ creation options `DECIMAL_PRECISION` and `SIGNIFICANT_DIGITS`. For example, use `gdal_translate -of XYZ -co DECIMAL_PRECISION=3 input.tif output.xyz` to write three decimal places.

### Quotes in GeoRaster connection strings

*Source: `3.12.3`.*

The GeoRaster driver preserves double quotes in database connection strings.

### Raster format options

*Source: `3.13.0`.*

The AVIF driver can read and write 16-bit samples with libavif 1.4 or newer. The ESRIC driver skips levels with a dimension of at least 2³¹ pixels and exposes the `IGNORE_OVERSIZED_LODS` open option. PDF adds the `SAVE_DPI_TO_PAM` open option, and MBTiles adds the `ELEVATION_TYPE` creation option.

### Reading dense TileDB arrays as rasters

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.8 can read two- and three-dimensional dense TileDB arrays created outside GDAL when the array uses unsigned 64-bit dimensions.

### Removal of the ARG driver

*Source: `gdal-3.13.0-past-releases-part-002`.*

GDAL 3.9 removes the ARG raster driver. Convert existing ARG rasters with a GDAL version that still has the driver before upgrading a workflow that reads them.

### Restored BT raster support

*Source: `3.11.4`.*

The `BT` driver is available again after its removal in 3.11.0.

### Suppressing PE strings in Imagine output

*Source: `gdal-3.11.1-past-releases-part-001`.*

The HFA driver can omit the ArcGIS projection engine string when creating an Imagine raster in GDAL 3.7. Use `gdal_translate -of HFA -co DISABLEPESTRING=YES input.tif output.img`.

### TileDB datasets through Azure VSI

*Source: `gdal-3.12.4-past-releases-part-001`.*

GDAL 3.12.0 adds `/vsiaz/` support to the TileDB driver. For a dataset in a configured container, use a path such as `/vsiaz/container/dataset.tdb`.

### TileDB identification on S3

*Source: `3.13.1`.*

Under `/vsis3/`, TileDB auto-identification is limited to paths ending in `.tdb` and paths with no extension.

### TileDB raster group creation

*Source: `gdal-3.10.2-past-releases-part-001`.*

TileDB raster creation defaults to `CREATE_GROUP=YES` in 3.10, and group-backed datasets support building overviews. Pass `-co CREATE_GROUP=NO` to retain the earlier array-only layout.
