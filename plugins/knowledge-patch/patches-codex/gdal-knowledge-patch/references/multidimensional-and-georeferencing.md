# Multidimensional Data and Georeferencing

Source annotations identify the supplied guidance; product versions stated in the text retain their original scope.

- [netCDF arrays, metadata and georeferencing](#netcdf-arrays-metadata-and-georeferencing)
- [Zarr stores, codecs and metadata](#zarr-stores-codecs-and-metadata)
- [HDF and TileDB arrays](#hdf-and-tiledb-arrays)
- [Multidimensional array API and views](#multidimensional-array-api-and-views)
- [Coordinate systems and transformations](#coordinate-systems-and-transformations)

## netCDF arrays, metadata and georeferencing

### Array listing in netCDF and Zarr

*Source: `3.11.0`.*

`LIST_ALL_ARRAYS` defaults to `NO` in both drivers. Open with `-oo LIST_ALL_ARRAYS=YES` to request the full array list, for example `gdalinfo -oo LIST_ALL_ARRAYS=YES input.nc`.

### Assuming a geographic CRS for netCDF

*Source: `gdal-3.12.0-past-releases-part-002`.*

The GDAL 3.7 netCDF driver accepts `ASSUME_LONGLAT=YES` for longitude and latitude grids without an explicit CRS. For example, open such a file with `gdalinfo -oo ASSUME_LONGLAT=YES grid.nc`.

### CF-1.8 vector geometries in netCDF

*Source: `gdal-3.10.2-past-releases-part-003`.*

The netCDF vector driver in GDAL 3.1 reads and writes geometries encoded under CF-1.8, so a netCDF dataset can exchange vector features.

### Complex samples in netCDF

*Source: `gdal-3.12.0-past-releases-part-003`.*

The GDAL 3.0 netCDF driver supports complex sample types, so applications can read complex values through the raster interface.

### CRS precedence in netCDF

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.5 recognizes the netCDF `crs_wkt` attribute and uses WKT when available. If WKT and the CF projection parameters disagree, GDAL reads the CRS from WKT.

### Default netCDF fill values in multidimensional reads

*Source: `gdal-3.10.2-past-releases-part-002`.*

The multidimensional netCDF driver in GDAL 3.6 recognizes a `fill_value` attribute as an alternate nodata declaration. Pass `USE_DEFAULT_FILL_AS_NODATA=YES` when opening an array to treat the netCDF default fill value as nodata.

### Discovering netCDF geolocation arrays

*Source: `gdal-3.11.4-past-releases-part-001`.*

In GDAL 3.11, the netCDF driver can identify a geolocation array for a variable even when that variable has no `coordinates` attribute.

### EMIT geolocation in netCDF

*Source: `gdal-3.12.1-past-releases-part-002`.*

The GDAL 3.8 netCDF driver supports EMIT band ordering and uses the `glt_x` and `glt_y` geolocation arrays in its multidimensional interface.

### Extra dimensions in ungeoreferenced netCDF copies

*Source: `gdal-3.13.3-download-part-001`.*

In GDAL 3.10, the netCDF driver's `CreateCopy()` honors `NETCDF_DIM_EXTRA` metadata on a source dataset without georeferencing.

### Extra-dimension values in netCDF metadata

*Source: `3.10.1`.*

`GDAL_NETCDF_REPORT_EXTRA_DIM_VALUES` controls whether the netCDF driver reports coordinate values for extra dimensions in raster metadata. To suppress them, run `gdalinfo --config GDAL_NETCDF_REPORT_EXTRA_DIM_VALUES NO input.nc`.

### GDAL version and history in netCDF output

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.5 adds netCDF creation options to suppress the GDAL version and processing history metadata. Use `gdal_translate -of netCDF -co WRITE_GDAL_VERSION=NO -co WRITE_GDAL_HISTORY=NO input.tif output.nc`.

### Geographic CRS of netCDF geolocation arrays

*Source: `gdal-3.13.0-past-releases-part-002`.*

In GDAL 3.9, the netCDF driver's `GEOLOCATION` metadata domain reports the geographic part of the file's CRS in its `SRS` item when available. Read that item before interpreting the geolocation coordinates.

### Grouping netCDF arrays by dimensions

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.3 adds `GROUP_BY=SAME_DIMENSION` to the multidimensional netCDF driver's `GetGroupNames()`. Pass it in the options list to discover groups of variables that share dimensions.

### In-memory netCDF without Linux userfaultfd

*Source: `gdal-3.12.0-past-releases-part-003`.*

The GDAL 3.3 netCDF driver can open files in `/vsimem/` without Linux userfaultfd. Set `CPL_ENABLE_USERFAULTFD=NO` to disable GDAL's use of the mechanism at runtime.

### Irregular netCDF coordinate spacing

*Source: `gdal-3.13.0-past-releases-part-002`.*

The GDAL 3.6.3 netCDF driver reports `GEOLOCATION` metadata for longitude- and latitude-indexed variables when either coordinate axis has irregular spacing. Use the geolocation metadata to locate pixels on these grids.

### Multiple colons in netCDF subdataset paths

*Source: `3.13.3`.*

The netCDF driver can parse subdataset names whose source path contains multiple colons.

### Naming netCDF bands on creation

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.9 adds the netCDF creation option `BAND_NAMES`. For an input with two bands, run `gdal_translate -of netCDF -co BAND_NAMES=east,north wind.tif wind.nc` to name the output variables.

### netCDF array listings without two-dimensional arrays

*Source: `3.11.4`.*

`LIST_ALL_ARRAYS=YES` also works on netCDF datasets that contain no two-dimensional array.

### netCDF axis detection

*Source: `3.11.2`.*

The netCDF driver recognizes the axes of the `rhos` variable in PACE OCI products. It also uses geolocation arrays to improve X and Y axis detection in three-dimensional variables.

### netCDF coordinate ranges from GMT products

*Source: `gdal-3.12.0-past-releases-part-001`.*

The GDAL 3.12.0 netCDF driver uses `valid_range` on X and Y indexing variables only when the file contains the GMT `node_offset` attribute.

### netCDF geotransform consistency

*Source: `3.12.3`.*

The netCDF driver uses a stored `GeoTransform` attribute only if it agrees with the dimension variables.

### netCDF geotransforms on nearly regular grids

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.3 checks X/Y spacing with a relative tolerance of 0.2% for float coordinate variables and 0.05% for double variables. Set `GDAL_NETCDF_IGNORE_EQUALLY_SPACED_XY_CHECK=YES` to bypass that spacing check.

### netCDF multidimensional array filters

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 adds `CHECKSUM` and `FILTER` as netCDF multidimensional array creation options. Pass them in the option list of the group’s `CreateMDArray()` call to configure checksumming and filtering for that variable.

### netCDF variables opened as bands

*Source: `gdal-3.10.2-past-releases-part-002`.*

With GDAL 3.5, use `gdalinfo -oo VARIABLES_AS_BANDS=YES input.nc` to expose compatible variables as bands of one raster. The driver also accepts `IGNORE_XY_AXIS_NAME_CHECKS=YES` when axis names prevent recognition.

### Nodata in classic netCDF raster bands

*Source: `gdal-3.10.2-past-releases-part-003`.*

In GDAL 3.1, signed and unsigned byte variables expose a nodata value only when `_FillValue` or `missing_value` is explicit. For other types the driver can use the library's default fill value, and it omits nodata when `NOFILL` is set.

### Opening netCDF over DAP

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.2 accepts a DAP URL prefixed with `NETCDF:`. For example, use `gdalinfo NETCDF:https://example.org/data.nc` with a DAP endpoint and a DAP-enabled netCDF build.

### Port numbers in netCDF subdataset names

*Source: `3.12.3`.*

`GDALGetSubdatasetInfo()` handles netCDF subdataset names whose dataset URL contains a port number.

### Preserving netCDF coordinate units

*Source: `gdal-3.11.1-past-releases-part-001`.*

The netCDF driver in GDAL 3.8 can normalize a projected CRS and its geotransform to metres. Use `gdalinfo -oo PRESERVE_AXIS_UNIT_IN_CRS=YES input.nc` to retain the source axis units.

### Rotated netCDF grids and row order

*Source: `3.13.2`.*

The netCDF driver reads variables with a rotated-pole spatial reference and `rlon` and `rlat` coordinates. It also determines row order correctly when a dataset uses both `attribGT` and CF conventions.

### Rotated netCDF grids without an ellipsoid

*Source: `3.11.1`.*

The netCDF driver can read the spatial reference and geotransform from a Rotated Latitude Longitude grid mapping that omits an ellipsoid definition.

### Rotated or skewed netCDF output

*Source: `gdal-3.13.0-past-releases-part-001`.*

The netCDF driver in GDAL 3.13.0 can write datasets whose affine geotransform has rotation or skew terms.

### Rotated pole CRS in netCDF output

*Source: `gdal-3.12.1-past-releases-part-003`.*

The GDAL 3.4 netCDF driver can write a rotated-pole CRS using the netCDF CF convention. This lets a rotated grid retain its CRS in a netCDF export.

### Signed 8-bit multidimensional netCDF writes

*Source: `gdal-3.12.0-past-releases-part-002`.*

From GDAL 3.7.3, the netCDF driver can write `Int8` data through the multidimensional API.

### Updating netCDF raster metadata

*Source: `gdal-3.11.2-past-releases-part-002`.*

The GDAL 3.5 netCDF raster driver supports opening an existing raster with `gdal.Open("data.nc", gdal.GA_Update)`. Use the dataset's `SetMetadataItem()` or `SetMetadata()` to edit metadata in update mode.

## Zarr stores, codecs and metadata

### 64-bit Zarr attributes

*Source: `gdal-3.12.2-past-releases-part-001`.*

The GDAL 3.10.0 Zarr driver supports signed 64-bit integers in metadata attributes.

### Additional Zarr v2 filter support

*Source: `gdal-3.13.0-past-releases-part-001`.*

GDAL 3.13.0 can read Zarr v2 arrays using `fixedscaleoffset` with `astype=f4`. It also accepts the `bitround` filter on reads without applying any decoding transform.

### CRS metadata in EOPF Sentinel Zarr samples

*Source: `gdal-3.12.0-past-releases-part-001`.*

The GDAL 3.12.0 Zarr driver obtains the CRS of EOPF Sentinel Zarr Samples Service datasets from their STAC `proj:epsg` or `proj:wkt2` attributes.

### Direct Zarr metadata entry points

*Source: `3.12.0`.*

The Zarr driver can open `.zarray`, `.zgroup`, `.zmetadata`, and `zarr.json` files directly. Check the return value of `Close()` for write failures.

### Fortran-order Zarr v3 chunks

*Source: `gdal-3.12.0-past-releases-part-001`.*

When creating Zarr v3 with `CHUNK_MEMORY_LAYOUT=F`, GDAL 3.12.0 encodes the layout as a permutation array in the metadata.

### Spatial axes in classic Zarr raster access

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.8 adds `DIM_X` and `DIM_Y` to choose spatial dimensions and `MULTIBAND` to control how extra dimensions are exposed. For a cube with longitude and latitude dimensions, use `gdalinfo -oo DIM_X=longitude -oo DIM_Y=latitude -oo MULTIBAND=YES cube.zarr`.

### Unavailable files in Kerchunk JSON stores

*Source: `3.11.5`.*

A read through a Kerchunk JSON reference store reports an error if GDAL cannot open a referenced file needed for the read.

### Updating classic Zarr rasters

*Source: `gdal-3.11.4-past-releases-part-001`.*

GDAL 3.8 supports update access through the classic raster API. Open an existing writable dataset with `gdal.Open("raster.zarr", gdal.GA_Update)`.

### Zarr BitRound filter ID casing

*Source: `3.13.3`.*

The Zarr driver avoids a crash when it encounters a `bitround` filter ID containing uppercase letters.

### Zarr codecs and filter metadata

*Source: `3.11.0`.*

Zarr v3 support includes the `zstd` codec, while v2 supports the `shuffle`, `quantize`, and `fixedscaleoffset` filters and `imagecodecs_tiff` decompression. Query structural metadata for `COMPRESSOR` and `FILTERS`.

### Zarr georeferencing conventions

*Source: `3.13.0`.*

Zarr v3 maps the `multiscales` convention to GDAL overviews and reads the `spatial` and `proj` conventions. To write the latter two conventions, set the creation option `GEOREFERENCING_CONVENTION=SPATIAL_PROJ`.

### Zarr raster layout and version compatibility

*Source: `gdal-3.10.2-past-releases-part-001`.*

GDAL 3.8 creates multiband rasters as single 3D Zarr arrays. Pass `-co SINGLE_ARRAY=NO` to keep the 3.7 layout of separate 2D arrays. Its Zarr v3 implementation also changes on-disk compatibility with the earlier v3 implementation.

### Zarr reference stores

*Source: `3.11.0`.*

The Zarr driver can open Kerchunk reference stores in either JSON or Parquet form.

### Zarr root version selection

*Source: `gdal-3.13.0-past-releases-part-001`.*

When opening a store directory in GDAL 3.13.0, the Zarr driver probes the v3 `zarr.json` before probing v2 metadata files.

### Zarr v3 storage

*Source: `3.13.0`.*

The driver can read, update, and create v3 consolidated metadata. It reads and writes the `sharding_indexed` and `crc32c` codecs and `vlen-utf8` strings. It recognizes the NumPy `datetime64` and `timedelta64` extension types.

## HDF and TileDB arrays

### Complex numbers in HDF5 compound types

*Source: `gdal-3.12.1-past-releases-part-003`.*

In GDAL 3.1, the HDF5 driver recognizes a compound type as complex only if its real and imaginary component names begin with `r` or `R` and `i` or `I`, respectively.

### HDF-EOS5 grids and swaths

*Source: `gdal-3.12.0-past-releases-part-002`.*

The GDAL 3.7 HDF5 driver recognizes HDF-EOS5 grid and swath structures.

### HDF4 ground control points at nodata coordinates

*Source: `3.11.5`.*

The HDF4 driver skips nodata latitude and longitude samples when generating ground control points.

### HDF4 scientific data subdataset listing

*Source: `gdal-3.10.2-past-releases-part-002`.*

From GDAL 3.2, HDF4 files with EOS swaths or grids omit raw scientific data sets from the default subdataset listing. Use `gdalinfo -oo LIST_SDS=YES input.hdf` to include them.

### HDF5 array block sizes

*Source: `gdal-3.13.0-past-releases-part-002`.*

In GDAL 3.9, HDF5 multidimensional arrays implement `GetBlockSize()` and `GetStructuralInfo()`. Inspect the array's block shape before choosing windows for block-aligned reads.

### HDF5 datasets split across files

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 can open a dataset distributed across several files through the HDF5 family driver.

### HDF5 geolocation sidecars

*Source: `gdal-3.11.4-past-releases-part-001`.*

The HDF5 driver in 3.11.4 resolves paths in `GEOLOCATION` metadata loaded from a PAM `.aux.xml` sidecar.

### HDF5 nodata from a fill-value attribute

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.0 recognizes the netCDF-style `_FillValue` attribute as nodata when reading through the HDF5 raster driver.

### HDF5 swath geolocation

*Source: `3.12.1`.*

The HDF5 driver exposes swath geolocation through the `GEOLOCATION` metadata domain. Read that domain for the location arrays previously represented by ground control points.

### Multidimensional TileDB access

*Source: `gdal-3.11.3-past-releases-part-001`.*

The TileDB driver in GDAL 3.8 supports multidimensional reads and writes with TileDB 2.15 or newer.

### NISAR Level 2 georeferencing

*Source: `gdal-3.13.0-past-releases-part-001`.*

The HDF5 driver in GDAL 3.13.0 supports reading georeferencing from NISAR Level 2 products.

### Strided HDF5 array reads

*Source: `3.11.4`.*

The HDF5 multidimensional API supports reading arrays with a non-default stride.

### VIIRS snow cover in HDF5

*Source: `gdal-3.12.4-past-releases-part-001`.*

The GDAL 3.12.0 HDF5 driver reads the HDF-EOS layout used by VIIRS `VNP10A1` snow cover products.

## Multidimensional array API and views

### Array options in multidimensional copies

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.3 uses the `ARRAY:` prefix for array-level options passed at dataset copy time. Supply `ARRAY:AUTOSCALE=YES` with `ARRAY:AUTOSCALE_DATA_TYPE=Int16` to choose Int16 storage with automatic scale and offset.

### Attributes on multidimensional views

*Source: `gdal-3.12.0-past-releases-part-003`.*

In GDAL 3.2, sliced and transposed multidimensional views expose the attributes of their source array. Read metadata from the view through `GetAttributes()`.

### Classic and multidimensional raster conversion

*Source: `3.12.0`.*

Use `GDALDataset::AsMDArray()` to access a classic raster as a multidimensional array. In the other direction, `GDALMDArray::AsClassicDataset()` accepts an `attribute` key in `BAND_METADATA` and `BAND_IMAGERY_METADATA`, including fully qualified attribute paths.

### Coordinate variables in multidimensional slices

*Source: `3.11.5`.*

`CreateSlicedArray()` slices the indexing variables of the affected dimensions along with the array data, keeping the coordinate values aligned with the slice.

### Deleting multidimensional objects

*Source: `gdal-3.10.3-past-releases-part-001`.*

From GDAL 3.8, the multidimensional API supports `DeleteGroup()`, `DeleteMDArray()`, and `DeleteAttribute()` in MEM and Zarr. In netCDF, these deletion methods are implemented for attributes.

### Destination geolocation arrays in image transformers

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.5 can use the destination dataset's geolocation arrays to map coordinates to its pixel grid. With a destination dataset that exposes geolocation metadata, create the transformer with `gdal.Transformer(src, dst, ["DST_METHOD=GEOLOC_ARRAY"])`.

### Geolocation arrays supplied to a warp

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.6 accepts raster filenames in `SRC_GEOLOC_ARRAY` and `DST_GEOLOC_ARRAY` transformer options. For example, use `gdalwarp -to SRC_GEOLOC_ARRAY=coordinates.tif -t_srs EPSG:4326 input.tif output.tif` to supply the source coordinate arrays separately.

### Gridding multidimensional arrays

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.7 adds `GDALMDArray::GetGridded()` and the C API `GDALMDArrayGetGridded()` for accessing observations on a regular grid when their source coordinates are irregular.

### Longitude normalization with geolocation arrays

*Source: `3.12.0`.*

Set the transformer option `GEOLOC_NORMALIZE_LONGITUDE_MINUS_180_PLUS_180=YES` to force normalization to the −180° to +180° longitude range.

### Masked reads of multidimensional arrays

*Source: `gdal-3.11.2-past-releases-part-003`.*

In GDAL 3.2, a Python multidimensional array exposes its dimensions as `array.shape` and can return a masked NumPy array with `array.ReadAsMaskedArray()`.

### Multidimensional array cache files

*Source: `gdal-3.10.2-past-releases-part-002`.*

Use `GDALMDArray::Cache()` to materialize an array or view in a `.gmac` sidecar. GDAL 3.4 adds `IsCacheable()` so drivers can mark arrays for which cache lookup should be skipped.

### Multidimensional array overviews

*Source: `3.13.0`.*

Use `GDALMDArray::GetOverviewCount()` and `GetOverview(idx)` or their C and Python equivalents to access array overviews. Zarr v3 supports `GDALMDArray::BuildOverviews()` for arrays with more than two dimensions and exposes overviews through the classic dataset bridge.

### Multidimensional array statistics

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 adds `GDALMDArrayGetStatistics()` and `GDALMDArrayComputeStatistics()` for multidimensional arrays. Use `GDALDatasetClearStatistics()` to clear statistics at the dataset level.

### Multidimensional arrays and groups by full name

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 adds full-name lookup for groups and arrays in C and the bindings. For example, call `ds.GetRootGroup().OpenMDArrayFromFullname("/weather/temperature")` to open a nested array directly.

### Multidimensional arrays as VRT raster sources

*Source: `gdal-3.11.0-past-releases-part-001`.*

In GDAL 3.8, a VRT band can use `<ArraySource>` to read a two-dimensional array. For higher-dimensional data, use a `<DerivedArray>` inside the source to produce a two-dimensional view, for example by slicing a time axis.

### Multidimensional arrays in the VRT schema

*Source: `3.10.1`.*

The VRT XML schema accepts an `<Array>` element inside `<ArraySource>`, allowing VRTs with that nesting to pass schema validation.

### Multidimensional coordinate grids

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.10 adds `GDALMDArray::GetMeshGrid()` to generate coordinate grids from one-dimensional coordinate arrays. Use the resulting arrays when a multidimensional calculation needs a coordinate value at each grid position.

### Multidimensional driver access

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 adds multidimensional access with read and write support in MEM and netCDF, and read support in VRT, HDF4, HDF5, and GRIB. Use `gdalmdiminfo input.nc` to inspect arrays and dimensions.

### Multidimensional mosaics and multiband input

*Source: `3.12.0`.*

`gdal mdim mosaic` mosaics multidimensional datasets. With a classic multiband input and `-array <array_name>`, `gdalmdimtranslate` can write the bands as one three-dimensional array in netCDF, VRT, or Zarr.

### Negative steps in multidimensional VRT reads

*Source: `3.11.5`.*

Multidimensional VRT array sources support reads with a negative step, such as a slice that traverses the source in reverse.

### Raw multidimensional blocks

*Source: `3.12.0`.*

`GDALMDArray::GetRawBlockInfo()` and `GDALMDArrayGetRawBlockInfo()` expose raw block information in HDF5, netCDF, Zarr, and VRT.

### Renaming multidimensional objects

*Source: `gdal-3.13.0-past-releases-part-002`.*

GDAL 3.8 adds multidimensional `Rename()` methods and exposes them in the bindings. The MEM, netCDF, and Zarr drivers implement renaming.

### Resampled multidimensional views

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.4 adds `GDALMDArray::GetResampled()` for accessing an array on a different grid, including a different CRS. The result is a view that can be read through the multidimensional API.

### Resampling a multidimensional array during translation

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.8 accepts `resample=yes` in a `gdalmdimtranslate` array specification. For example, run `gdalmdimtranslate -array 'name=temperature,resample=yes' input.nc output.nc` to request resampling of the selected array.

### Resizing multidimensional arrays

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.7 adds `GDALMDArray::Resize()` and `GDALMDArrayResize()` to change array dimension sizes. The MEM, netCDF, and Zarr drivers implement resizing.

### Reversing a singleton dimension

*Source: `3.11.5`.*

A `::-1` slice in a multidimensional `GetView()` works on an axis of length one and retains its single element.

### Storage types for multidimensional scale and offset

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.3 lets callers read and set the scale and offset storage types along with their values. In C, use `GDALMDArrayGetScaleEx()` and `GDALMDArraySetScaleEx()`, or the corresponding `GetOffsetEx` and `SetOffsetEx` functions.

### Virtual raster attribute tables from multidimensional arrays

*Source: `gdal-3.11.3-past-releases-part-001`.*

GDAL 3.9 adds `GDALCreateRasterAttributeTableFromMDArrays()` to expose several multidimensional arrays together as a virtual raster attribute table.

### Writing through a multidimensional unscaled view

*Source: `gdal-3.12.0-past-releases-part-003`.*

From GDAL 3.3, a write through `GDALMDArray::GetUnscaled()` converts physical values back to the array's stored values using its scale and offset.

## Coordinate systems and transformations

### Assigning a rotated raster geotransform

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 adds `gdal_edit.py -a_ulurll` to assign georeferencing from the upper-left, upper-right, and lower-left corners. For example, run `gdal_edit.py -a_ulurll 0 100 100 120 20 0 image.tif`.

### Assigning an affine geotransform at translation time

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.8 adds `gdal_translate -a_gt` to assign all six geotransform coefficients, including rotation. For example, run `gdal_translate -a_gt 500000 10 2 4600000 1 -10 input.tif output.tif`.

### Auxiliary PROJ databases

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.3 allows applications to register auxiliary PROJ databases. Pass a null-terminated list of database filenames to `OSRSetPROJAuxDbPaths()` when using CRS definitions stored in a separate database.

### Axis mapping in raster transformers

*Source: `gdal-3.11.3-past-releases-part-001`.*

GDAL 3.11 lets `GDALCreateGenImgProjTransformer2()` set data-axis order independently for the source and destination. For example, `gdalwarp -t_srs EPSG:4326 -to DST_SRS_DATA_AXIS_TO_SRS_AXIS_MAPPING=2,1 input.tif output.tif` maps longitude to the first destination data axis.

### Axis order for VRT ground control points

*Source: `gdal-3.12.1-past-releases-part-003`.*

GDAL 3.1 accepts `dataAxisToSRSAxisMapping` on a VRT's `<GCPList>`. Set `dataAxisToSRSAxisMapping="2,1"` when GCP coordinates are stored as longitude, latitude and the list's CRS uses latitude, longitude axis order.

### Axis-order checks for non-EPSG CRSs

*Source: `gdal-3.11.5-past-releases-part-001`.*

In GDAL 3.10, `EPSGTreatsAsLatLong()` and `EPSGTreatsAsNorthingEasting()` also recognize the corresponding axis order for CRSs outside the EPSG authority. Use a separate authority check if the caller needs to distinguish EPSG definitions.

### Celestial bodies in CRS lookup

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.12.0 exposes the celestial body of a CRS through `OSRGetCelestialBodyName()` and `OGRSpatialReference::GetCelestialBodyName()`. `OSRGetCRSInfoListFromDatabase()` also reports the body name for each returned CRS.

### Climate and Forecast CRS metadata

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.9 adds `OGRSpatialReference::importFromCF1()` and `exportToCF1()` to convert between spatial references and Climate and Forecast grid-mapping metadata. Python exposes these as `ImportFromCF1()` and `ExportToCF1()`, with `ExportToCF1Units()` for the units.

### Configuring the PROJ search path in process

*Source: `gdal-3.10.3-past-releases-part-001`.*

Starting in GDAL 3.7, setting `PROJ_DATA` through GDAL also updates PROJ's search paths. For example, call `gdal.SetConfigOption("PROJ_DATA", "/opt/proj/share/proj")` before constructing spatial references.

### Content negotiation for CRS URLs

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.8.2 removes the `Accept: application/x-ogcwkt` request header from `OGRSpatialReference::importFromUrl()`. Serve the CRS in the endpoint’s default response when using this API.

### Coordinate epoch storage in GeoTIFF and PAM

*Source: `gdal-3.12.1-past-releases-part-003`.*

GDAL 3.4 stores coordinate epochs in GeoTIFF with `CoordinateEpochGeoKey` (5120) and in PAM sidecars with the `coordinateEpoch` attribute on `<SRS>`. Inspect the driver metadata item `DCAP_COORDINATE_EPOCH` to see whether a format advertises epoch storage.

### Coordinate epochs in CRS strings

*Source: `gdal-3.10.3-past-releases-part-001`.*

With PROJ 9.4 or newer, `SetFromUserInput()` accepts a CRS with an epoch suffix, for example `srs.SetFromUserInput("EPSG:7912@2010.0")`. GDAL 3.8 can detect point-motion operations with `OSRHasPointMotionOperation()` and use them in coordinate transformations.

### Coordinate epochs in transformations

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.4 uses the CRS coordinate epoch when no time value is supplied in the coordinate tuple. Set the epoch with `SetCoordinateEpoch()` or specify it with options such as `gdalwarp -s_srs EPSG:7912 -s_coord_epoch 2010.0 -t_srs EPSG:4326 input.tif output.tif`.

### Coordinate epochs in WKT input

*Source: `gdal-3.12.0-past-releases-part-002`.*

With PROJ 9.2 or newer, `OGRSpatialReference::importFromWkt()` in GDAL 3.7 understands the `COORDINATEMETADATA[...]` wrapper around a CRS and its coordinate epoch.

### Coordinate operation selection

*Source: `3.11.0`.*

For `gdalwarp`, pass `-to ALLOW_BALLPARK=NO` to disallow PROJ ballpark operations and use `-to ONLY_BEST=YES` to require the best operation. `ogr2ogr` accepts these settings through `-ct_opt` and supports `-ct_opt WARN_ABOUT_DIFFERENT_COORD_OP=NO` to suppress its warning when it uses different operations within a dataset.

### Coordinate transformations with mislabeled ESRI codes

*Source: `3.11.2`.*

Coordinate transformations can use a CRS whose ESRI code is recorded under the EPSG authority.

### Coordinate-operation selection policy

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 accepts `OGR_CT_OP_SELECTION=PROJ`, `BEST_ACCURACY`, or `FIRST_MATCHING` to select the coordinate-operation policy. The default is `PROJ` when built with PROJ 6.3 or later.

### CRS codes passed to `importFromEPSG()`

*Source: `3.10.1`.*

`OGRSpatialReference::importFromEPSG()` also tries the `ESRI` authority when the number looks like one of its codes and emits a warning if the fallback succeeds.

### Datum shifts on HFA input

*Source: `gdal-3.12.0-past-releases-part-003`.*

The GDAL 3.2 HFA driver strips `TOWGS84` when reading a CRS with a WGS84, NAD27, or NAD83 datum. To retain those parameters, use `gdalinfo --config OSR_STRIP_TOWGS84 NO image.img`.

### Default axis mapping at object creation

*Source: `gdal-3.10.2-past-releases-part-002`.*

Set `OSR_DEFAULT_AXIS_MAPPING_STRATEGY=TRADITIONAL_GIS_ORDER` before constructing spatial references to default to traditional GIS coordinate order. GDAL 3.6 evaluates the option for each new spatial reference object.

### Default RPC height from the source

*Source: `3.11.0`.*

If neither `RPC_HEIGHT` nor `RPC_DEM` is supplied, `GDALCreateGenImgProjTransformer2()` uses `HEIGHT_DEFAULT` from the source RPC metadata as the default height. The DIMAP driver sets it from the Pleiades scene center height when available.

### Editing a raster's coordinate epoch

*Source: `gdal-3.12.4-past-releases-part-001`.*

In GDAL 3.9.0, run `gdal_edit.py -a_coord_epoch 2020.0 survey.tif` to set the coordinate epoch on the raster's existing CRS.

### Ellipsoidal height in WKT1

*Source: `gdal-3.10.2-past-releases-part-002`.*

For applications requiring WKT1, such as LAS workflows, export a 3D geographic or projected CRS with `FORMAT=WKT1_GDAL` and `ALLOW_ELLIPSOIDAL_HEIGHT_AS_VERTICAL_CRS=YES`. GDAL 3.3 can encode the ellipsoidal height as the vertical part of a compound CRS with this option.

### EPSG-derived datum shifts

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 adds `OSR_ADD_TOWGS84_ON_IMPORT_FROM_EPSG`, `OSR_ADD_TOWGS84_ON_EXPORT_TO_PROJ4`, and `OSR_ADD_TOWGS84_ON_EXPORT_TO_WKT1` to control when GDAL adds datum shifts. GeoTIFF omits EPSG-derived `TOWGS84` values by default. Set `GTIFF_WRITE_TOWGS84=YES` to allow those values on output.

### Esri geotransforms in PAM sidecars

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.8 can read a geotransform from Esri `GeodataXform.CoeffX` and `GeodataXform.CoeffY` elements in an `.aux.xml` sidecar. A raster accompanied by that sidecar can expose the transform through `GetGeoTransform()`.

### File and network access during CRS parsing

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.4 adds an options overload to `OGRSpatialReference::SetFromUserInput()` that can disable file and network lookups. For example, pass `ALLOW_FILE_ACCESS=NO` in the option list when the input string should never be interpreted as a file path.

### Georeferencing a buffer-backed MEM raster

*Source: `gdal-3.12.1-past-releases-part-003`.*

GDAL 3.4 accepts a geotransform in a `MEM:::` dataset name. Add `,GEOTRANSFORM=100/10/0/200/0/-10` to the buffer description to specify the six coefficients in `GetGeoTransform()` order.

### GeoTIFF CRS conflicts

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.4.3 warns if GeoTIFF keys disagree with their referenced EPSG definition. Use `gdalinfo --config GTIFF_SRS_SOURCE GEOKEYS input.tif` to use the file's keys, or set the value to `EPSG` to use the registry definition.

### GeoTIFF CRS writing for unrecognized projection methods

*Source: `gdal-3.11.5-past-releases-part-001`.*

GDAL 3.7.3 can write a GeoTIFF CRS with a known code even when the projection method is unrecognized. For a CRS without a known code that can be represented as Esri WKT, use `gdal_translate -co GEOTIFF_KEYS_FLAVOR=ESRI_PE source.tif output.tif`.

### GeoTIFF georeferencing in VICAR

*Source: `gdal-3.12.1-past-releases-part-003`.*

The GDAL 3.4 VICAR driver reads and writes the GeoTIFF encoding of a CRS and geotransform in a VICAR product.

### GeoTIFF ground control point limit

*Source: `gdal-3.13.0-past-releases-part-002`.*

GDAL 3.9.1 caps the number of ground control points written to the GeoTIFF tag at 10,922. Keep the full set separately when exporting a dataset with more points.

### GeoTIFF scale and offset from vertical CRS tags

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.0 derives band scale and offset from `ModelTiepointTag` and `ModelPixelScaleTag` only when the reported CRS has a vertical component. Set `GTIFF_REPORT_COMPD_CS=YES` when the GeoTIFF's compound CRS must be reported for this purpose.

### Ground control point transformer options

*Source: `3.12.2`.*

`METHOD=GCP_TPS` ignores `MAX_GCP_ORDER`. With `METHOD=GCP_POLYNOMIAL`, the transformer sanitizes negative `MAX_GCP_ORDER` values.

### Ground control points from a raster template

*Source: `gdal-3.12.4-past-releases-part-001`.*

In GDAL 3.9.0, `gdal_create -if reference.tif new.tif` copies ground control points from the template into the new raster.

### Homography from ground control points

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.11 can fit a projective transform to ground control points. Run `gdalwarp -to SRC_METHOD=GCP_HOMOGRAPHY image-with-gcps.tif rectified.tif` to select it.

### Invalid geotransforms from GCPs

*Source: `3.10.2`.*

`GDALGCPsToGeoTransform()` returns `FALSE` when the computed geotransform is invalid. Check the return value before using the output coefficients.

### Keeping a deprecated EPSG CRS

*Source: `gdal-3.11.1-past-releases-part-002`.*

`gdalsrsinfo` in GDAL 3.4.2 and 3.5 reports when it substitutes a nondeprecated CRS. Pass `--config OSR_USE_NON_DEPRECATED NO` to work with the requested CRS code.

### Overriding the RPC elevation model CRS

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.2 adds the `RPC_DEM_SRS` transformer option for a DEM with a missing or incorrect CRS. For example, run `gdalwarp -rpc -to RPC_DEM=dem.tif -to RPC_DEM_SRS=EPSG:4326 input.tif ortho.tif` when the DEM is known to use that CRS.

### Pix4Dmapper CRS metadata in JPEG

*Source: `gdal-3.13.2-past-releases-part-001`.*

The GDAL 3.10 JPEG driver recognizes Pix4Dmapper CRS metadata in XMP. Use `gdalinfo image.jpg` to check the CRS reported for a tagged JPEG.

### Preference for official CRS definitions in transformations

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.4.1 adds `OGR_CT_PREFER_OFFICIAL_SRS_DEF` to control whether coordinate transformations prefer an official CRS definition. Call `gdal.SetConfigOption("OGR_CT_PREFER_OFFICIAL_SRS_DEF", "NO")` before constructing the transformation when it must use the supplied definition.

### Projected CRS with ellipsoidal height

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.6 accepts a definition such as `EPSG:3157+4617` with suitable PROJ support. The geographic CRS after the plus sign supplies the ellipsoidal height for the projected CRS.

### Raster lookup by geolocation

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.11.0 adds `GDALDataset::GeolocationToPixelLine()` to resolve georeferenced coordinates to raster positions. Use `GDALRasterBand::InterpolateAtGeolocation()` when the desired result is the interpolated band value at the location.

### RPC coordinates in reduced-resolution rasters

*Source: `gdal-3.11.4-past-releases-part-001`.*

GDAL 3.9.3 corrects a half-pixel shift when rescaling RPC metadata in `gdal_translate` and overview datasets.

### RPC validity footprint

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.0 accepts a longitude and latitude polygon in the `RPC_FOOTPRINT` transformer option to limit the valid region of an RPC model. For example, pass `-to 'RPC_FOOTPRINT=POLYGON ((10 40, 11 40, 11 41, 10 41, 10 40))'` with `gdalwarp -rpc`.

### Setting raster ground control points

*Source: `gdal-3.13.3-download-part-001`.*

GDAL 3.12 adds `--gcp` to `gdal raster edit`. For example, run `gdal raster edit --gcp=0,0,500000,4500000 image.tif` to assign a control point to an existing raster.

### Switching the active CRS on an open vector layer

*Source: `gdal-3.11.2-past-releases-part-002`.*

In GDAL 3.7, the OAPIF and WFS drivers implement `GetSupportedSRSList()` and `SetActiveSRS()`. Query the supported choices for a geometry field and pass one back, for example `layer->SetActiveSRS(0, &srs)` for the first geometry field.

### Tile matrix set CRS encodings

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.7.2 adds support for OGC Tile Matrix Set v2. GDAL 3.10 also accepts CRS objects with `crs.uri` or `crs.wkt` in tile matrix set JSON.

### Two ground control points for a first-order transform

*Source: `gdal-3.11.5-past-releases-part-001`.*

From GDAL 3.9.1, the first-order GCP transformer accepts a fit based on two ground control points. This applies when requesting order 1 explicitly.

### Vertical grids in PROJ string exports

*Source: `gdal-3.12.0-past-releases-part-003`.*

With PROJ 7.2 or newer, GDAL 3.2's `OGRSpatialReference::exportToProj4()` can include `+geoidgrids=` when the vertical grid dependency can be represented in the exported string.

### WKT2 fallback for serialized reprojection

*Source: `gdal-3.12.0-past-releases-part-002`.*

From GDAL 3.7.3, `GDALSerializeReprojectionTransformer()` writes `SourceCRS` or `TargetCRS` in WKT2 when the corresponding CRS cannot be represented in WKT1.
