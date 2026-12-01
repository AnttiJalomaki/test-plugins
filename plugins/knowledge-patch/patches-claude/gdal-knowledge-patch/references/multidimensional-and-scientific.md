# Multidimensional and scientific data

## Contents

- [Multidimensional arrays, views, and APIs](#multidimensional-arrays-views-and-apis)
- [netCDF](#netcdf)
- [HDF4 and HDF5](#hdf4-and-hdf5)
- [Zarr and Kerchunk](#zarr-and-kerchunk)
- [GRIB and atmospheric data](#grib-and-atmospheric-data)
- [S-100, BAG, and hydrographic products](#s-100-bag-and-hydrographic-products)
- [Planetary, satellite, and scientific formats](#planetary-satellite-and-scientific-formats)
- [TileDB arrays](#tiledb-arrays)

## Multidimensional arrays, views, and APIs

### Array options in multidimensional copies

GDAL 3.3 uses the `ARRAY:` prefix for array-level options passed at dataset copy time. Supply `ARRAY:AUTOSCALE=YES` with `ARRAY:AUTOSCALE_DATA_TYPE=Int16` to choose Int16 storage with automatic scale and offset.

### Attributes on multidimensional views

In GDAL 3.2, sliced and transposed multidimensional views expose the attributes of their source array. Read metadata from the view through `GetAttributes()`.

### Classic and multidimensional raster conversion (3.12.0)

Use `GDALDataset::AsMDArray()` to access a classic raster as a multidimensional array. In the other direction, `GDALMDArray::AsClassicDataset()` accepts an `attribute` key in `BAND_METADATA` and `BAND_IMAGERY_METADATA`, including fully qualified attribute paths.

### Coordinate variables in multidimensional slices (3.11.5)

`CreateSlicedArray()` slices the indexing variables of the affected dimensions along with the array data, keeping the coordinate values aligned with the slice.

### Deleting multidimensional objects

From GDAL 3.8, the multidimensional API supports `DeleteGroup()`, `DeleteMDArray()`, and `DeleteAttribute()` in MEM and Zarr. In netCDF, these deletion methods are implemented for attributes.

### Gridding multidimensional arrays

GDAL 3.7 adds `GDALMDArray::GetGridded()` and the C API `GDALMDArrayGetGridded()` for accessing observations on a regular grid when their source coordinates are irregular.

### Masked reads of multidimensional arrays

In GDAL 3.2, a Python multidimensional array exposes its dimensions as `array.shape` and can return a masked NumPy array with `array.ReadAsMaskedArray()`.

### Multidimensional array cache files

Use `GDALMDArray::Cache()` to materialize an array or view in a `.gmac` sidecar. GDAL 3.4 adds `IsCacheable()` so drivers can mark arrays for which cache lookup should be skipped.

### Multidimensional array overviews (3.13.0)

Use `GDALMDArray::GetOverviewCount()` and `GetOverview(idx)` or their C and Python equivalents to access array overviews. Zarr v3 supports `GDALMDArray::BuildOverviews()` for arrays with more than two dimensions and exposes overviews through the classic dataset bridge.

### Multidimensional array statistics

GDAL 3.2 adds `GDALMDArrayGetStatistics()` and `GDALMDArrayComputeStatistics()` for multidimensional arrays. Use `GDALDatasetClearStatistics()` to clear statistics at the dataset level.

### Multidimensional arrays and groups by full name

GDAL 3.2 adds full-name lookup for groups and arrays in C and the bindings. For example, call `ds.GetRootGroup().OpenMDArrayFromFullname("/weather/temperature")` to open a nested array directly.

### Multidimensional arrays as VRT raster sources

In GDAL 3.8, a VRT band can use `<ArraySource>` to read a two-dimensional array. For higher-dimensional data, use a `<DerivedArray>` inside the source to produce a two-dimensional view, for example by slicing a time axis.

### Multidimensional arrays in the VRT schema (3.10.1)

The VRT XML schema accepts an `<Array>` element inside `<ArraySource>`, allowing VRTs with that nesting to pass schema validation.

### Multidimensional coordinate grids

GDAL 3.10 adds `GDALMDArray::GetMeshGrid()` to generate coordinate grids from one-dimensional coordinate arrays. Use the resulting arrays when a multidimensional calculation needs a coordinate value at each grid position.

### Multidimensional driver access

GDAL 3.1 adds multidimensional access with read and write support in MEM and netCDF, and read support in VRT, HDF4, HDF5, and GRIB. Use `gdalmdiminfo input.nc` to inspect arrays and dimensions.

### Negative steps in multidimensional VRT reads (3.11.5)

Multidimensional VRT array sources support reads with a negative step, such as a slice that traverses the source in reverse.

### Raw multidimensional blocks (3.12.0)

`GDALMDArray::GetRawBlockInfo()` and `GDALMDArrayGetRawBlockInfo()` expose raw block information in HDF5, netCDF, Zarr, and VRT.

### Renaming multidimensional objects

GDAL 3.8 adds multidimensional `Rename()` methods and exposes them in the bindings. The MEM, netCDF, and Zarr drivers implement renaming.

### Resampled multidimensional views

GDAL 3.4 adds `GDALMDArray::GetResampled()` for accessing an array on a different grid, including a different CRS. The result is a view that can be read through the multidimensional API.

### Resampling a multidimensional array during translation

GDAL 3.8 accepts `resample=yes` in a `gdalmdimtranslate` array specification. For example, run `gdalmdimtranslate -array 'name=temperature,resample=yes' input.nc output.nc` to request resampling of the selected array.

### Resizing multidimensional arrays

GDAL 3.7 adds `GDALMDArray::Resize()` and `GDALMDArrayResize()` to change array dimension sizes. The MEM, netCDF, and Zarr drivers implement resizing.

### Reversing a singleton dimension (3.11.5)

A `::-1` slice in a multidimensional `GetView()` works on an axis of length one and retains its single element.

### Storage types for multidimensional scale and offset

GDAL 3.3 lets callers read and set the scale and offset storage types along with their values. In C, use `GDALMDArrayGetScaleEx()` and `GDALMDArraySetScaleEx()`, or the corresponding `GetOffsetEx` and `SetOffsetEx` functions.

### Writing through a multidimensional unscaled view

From GDAL 3.3, a write through `GDALMDArray::GetUnscaled()` converts physical values back to the array's stored values using its scale and offset.

## netCDF

### Array listing in netCDF and Zarr (3.11.0)

`LIST_ALL_ARRAYS` defaults to `NO` in both drivers. Open with `-oo LIST_ALL_ARRAYS=YES` to request the full array list, for example `gdalinfo -oo LIST_ALL_ARRAYS=YES input.nc`.

### Assuming a geographic CRS for netCDF

The GDAL 3.7 netCDF driver accepts `ASSUME_LONGLAT=YES` for longitude and latitude grids without an explicit CRS. For example, open such a file with `gdalinfo -oo ASSUME_LONGLAT=YES grid.nc`.

### CF-1.8 vector geometries in netCDF

The netCDF vector driver in GDAL 3.1 reads and writes geometries encoded under CF-1.8, so a netCDF dataset can exchange vector features.

### Complex samples in netCDF

The GDAL 3.0 netCDF driver supports complex sample types, so applications can read complex values through the raster interface.

### CRS precedence in netCDF

GDAL 3.5 recognizes the netCDF `crs_wkt` attribute and uses WKT when available. If WKT and the CF projection parameters disagree, GDAL reads the CRS from WKT.

### Default netCDF fill values in multidimensional reads

The multidimensional netCDF driver in GDAL 3.6 recognizes a `fill_value` attribute as an alternate nodata declaration. Pass `USE_DEFAULT_FILL_AS_NODATA=YES` when opening an array to treat the netCDF default fill value as nodata.

### Discovering netCDF geolocation arrays

In GDAL 3.11, the netCDF driver can identify a geolocation array for a variable even when that variable has no `coordinates` attribute.

### EMIT geolocation in netCDF

The GDAL 3.8 netCDF driver supports EMIT band ordering and uses the `glt_x` and `glt_y` geolocation arrays in its multidimensional interface.

### Extra dimensions in ungeoreferenced netCDF copies

In GDAL 3.10, the netCDF driver's `CreateCopy()` honors `NETCDF_DIM_EXTRA` metadata on a source dataset without georeferencing.

### Extra-dimension values in netCDF metadata (3.10.1)

`GDAL_NETCDF_REPORT_EXTRA_DIM_VALUES` controls whether the netCDF driver reports coordinate values for extra dimensions in raster metadata. To suppress them, run `gdalinfo --config GDAL_NETCDF_REPORT_EXTRA_DIM_VALUES NO input.nc`.

### GDAL version and history in netCDF output

GDAL 3.5 adds netCDF creation options to suppress the GDAL version and processing history metadata. Use `gdal_translate -of netCDF -co WRITE_GDAL_VERSION=NO -co WRITE_GDAL_HISTORY=NO input.tif output.nc`.

### Geographic CRS of netCDF geolocation arrays

In GDAL 3.9, the netCDF driver's `GEOLOCATION` metadata domain reports the geographic part of the file's CRS in its `SRS` item when available. Read that item before interpreting the geolocation coordinates.

### Grouping netCDF arrays by dimensions

GDAL 3.3 adds `GROUP_BY=SAME_DIMENSION` to the multidimensional netCDF driver's `GetGroupNames()`. Pass it in the options list to discover groups of variables that share dimensions.

### In-memory netCDF without Linux userfaultfd

The GDAL 3.3 netCDF driver can open files in `/vsimem/` without Linux userfaultfd. Set `CPL_ENABLE_USERFAULTFD=NO` to disable GDAL's use of the mechanism at runtime.

### Irregular netCDF coordinate spacing

The GDAL 3.6.3 netCDF driver reports `GEOLOCATION` metadata for longitude- and latitude-indexed variables when either coordinate axis has irregular spacing. Use the geolocation metadata to locate pixels on these grids.

### Multiple colons in netCDF subdataset paths (3.13.3)

The netCDF driver can parse subdataset names whose source path contains multiple colons.

### Naming netCDF bands on creation

GDAL 3.9 adds the netCDF creation option `BAND_NAMES`. For an input with two bands, run `gdal_translate -of netCDF -co BAND_NAMES=east,north wind.tif wind.nc` to name the output variables.

### netCDF array listings without two-dimensional arrays (3.11.4)

`LIST_ALL_ARRAYS=YES` also works on netCDF datasets that contain no two-dimensional array.

### netCDF axis detection (3.11.2)

The netCDF driver recognizes the axes of the `rhos` variable in PACE OCI products. It also uses geolocation arrays to improve X and Y axis detection in three-dimensional variables.

### netCDF coordinate ranges from GMT products

The GDAL 3.12.0 netCDF driver uses `valid_range` on X and Y indexing variables only when the file contains the GMT `node_offset` attribute.

### netCDF geotransform consistency (3.12.3)

The netCDF driver uses a stored `GeoTransform` attribute only if it agrees with the dimension variables.

### netCDF geotransforms on nearly regular grids

GDAL 3.3 checks X/Y spacing with a relative tolerance of 0.2% for float coordinate variables and 0.05% for double variables. Set `GDAL_NETCDF_IGNORE_EQUALLY_SPACED_XY_CHECK=YES` to bypass that spacing check.

### netCDF multidimensional array filters

GDAL 3.2 adds `CHECKSUM` and `FILTER` as netCDF multidimensional array creation options. Pass them in the option list of the group’s `CreateMDArray()` call to configure checksumming and filtering for that variable.

### netCDF variables opened as bands

With GDAL 3.5, use `gdalinfo -oo VARIABLES_AS_BANDS=YES input.nc` to expose compatible variables as bands of one raster. The driver also accepts `IGNORE_XY_AXIS_NAME_CHECKS=YES` when axis names prevent recognition.

### Nodata in classic netCDF raster bands

In GDAL 3.1, signed and unsigned byte variables expose a nodata value only when `_FillValue` or `missing_value` is explicit. For other types the driver can use the library's default fill value, and it omits nodata when `NOFILL` is set.

### Opening netCDF over DAP

GDAL 3.2 accepts a DAP URL prefixed with `NETCDF:`. For example, use `gdalinfo NETCDF:https://example.org/data.nc` with a DAP endpoint and a DAP-enabled netCDF build.

### Port numbers in netCDF subdataset names (3.12.3)

`GDALGetSubdatasetInfo()` handles netCDF subdataset names whose dataset URL contains a port number.

### Preserving netCDF coordinate units

The netCDF driver in GDAL 3.8 can normalize a projected CRS and its geotransform to metres. Use `gdalinfo -oo PRESERVE_AXIS_UNIT_IN_CRS=YES input.nc` to retain the source axis units.

### Rotated netCDF grids and row order (3.13.2)

The netCDF driver reads variables with a rotated-pole spatial reference and `rlon` and `rlat` coordinates. It also determines row order correctly when a dataset uses both `attribGT` and CF conventions.

### Rotated netCDF grids without an ellipsoid (3.11.1)

The netCDF driver can read the spatial reference and geotransform from a Rotated Latitude Longitude grid mapping that omits an ellipsoid definition.

### Rotated or skewed netCDF output

The netCDF driver in GDAL 3.13.0 can write datasets whose affine geotransform has rotation or skew terms.

### Rotated pole CRS in netCDF output

The GDAL 3.4 netCDF driver can write a rotated-pole CRS using the netCDF CF convention. This lets a rotated grid retain its CRS in a netCDF export.

### Signed 8-bit multidimensional netCDF writes

From GDAL 3.7.3, the netCDF driver can write `Int8` data through the multidimensional API.

### Streaming a named netCDF variable over HTTP

GDAL 3.6 accepts a `/vsicurl_streaming/` filename in a named netCDF subdataset. For example, run `gdalinfo 'NETCDF:"/vsicurl_streaming/https://example.org/data.nc":temperature'`.

### Updating netCDF raster metadata

The GDAL 3.5 netCDF raster driver supports opening an existing raster with `gdal.Open("data.nc", gdal.GA_Update)`. Use the dataset's `SetMetadataItem()` or `SetMetadata()` to edit metadata in update mode.

## HDF4 and HDF5

### Complex numbers in HDF5 compound types

In GDAL 3.1, the HDF5 driver recognizes a compound type as complex only if its real and imaginary component names begin with `r` or `R` and `i` or `I`, respectively.

### HDF-EOS5 grids and swaths

The GDAL 3.7 HDF5 driver recognizes HDF-EOS5 grid and swath structures.

### HDF4 ground control points at nodata coordinates (3.11.5)

The HDF4 driver skips nodata latitude and longitude samples when generating ground control points.

### HDF4 scientific data subdataset listing

From GDAL 3.2, HDF4 files with EOS swaths or grids omit raw scientific data sets from the default subdataset listing. Use `gdalinfo -oo LIST_SDS=YES input.hdf` to include them.

### HDF5 array block sizes

In GDAL 3.9, HDF5 multidimensional arrays implement `GetBlockSize()` and `GetStructuralInfo()`. Inspect the array's block shape before choosing windows for block-aligned reads.

### HDF5 datasets split across files

GDAL 3.1 can open a dataset distributed across several files through the HDF5 family driver.

### HDF5 geolocation sidecars

The HDF5 driver in 3.11.4 resolves paths in `GEOLOCATION` metadata loaded from a PAM `.aux.xml` sidecar.

### HDF5 nodata from a fill-value attribute

GDAL 3.0 recognizes the netCDF-style `_FillValue` attribute as nodata when reading through the HDF5 raster driver.

### HDF5 swath geolocation (3.12.1)

The HDF5 driver exposes swath geolocation through the `GEOLOCATION` metadata domain. Read that domain for the location arrays previously represented by ground control points.

### NISAR Level 2 georeferencing

The HDF5 driver in GDAL 3.13.0 supports reading georeferencing from NISAR Level 2 products.

### Strided HDF5 array reads (3.11.4)

The HDF5 multidimensional API supports reading arrays with a non-default stride.

### VIIRS snow cover in HDF5

The GDAL 3.12.0 HDF5 driver reads the HDF-EOS layout used by VIIRS `VNP10A1` snow cover products.

## Zarr and Kerchunk

### 64-bit Zarr attributes

The GDAL 3.10.0 Zarr driver supports signed 64-bit integers in metadata attributes.

### Additional Zarr v2 filter support

GDAL 3.13.0 can read Zarr v2 arrays using `fixedscaleoffset` with `astype=f4`. It also accepts the `bitround` filter on reads without applying any decoding transform.

### CRS metadata in EOPF Sentinel Zarr samples

The GDAL 3.12.0 Zarr driver obtains the CRS of EOPF Sentinel Zarr Samples Service datasets from their STAC `proj:epsg` or `proj:wkt2` attributes.

### Direct Zarr metadata entry points (3.12.0)

The Zarr driver can open `.zarray`, `.zgroup`, `.zmetadata`, and `zarr.json` files directly. Check the return value of `Close()` for write failures.

### Fortran-order Zarr v3 chunks

When creating Zarr v3 with `CHUNK_MEMORY_LAYOUT=F`, GDAL 3.12.0 encodes the layout as a permutation array in the metadata.

### Spatial axes in classic Zarr raster access

GDAL 3.8 adds `DIM_X` and `DIM_Y` to choose spatial dimensions and `MULTIBAND` to control how extra dimensions are exposed. For a cube with longitude and latitude dimensions, use `gdalinfo -oo DIM_X=longitude -oo DIM_Y=latitude -oo MULTIBAND=YES cube.zarr`.

### Unavailable files in Kerchunk JSON stores (3.11.5)

A read through a Kerchunk JSON reference store reports an error if GDAL cannot open a referenced file needed for the read.

### Updating classic Zarr rasters

GDAL 3.8 supports update access through the classic raster API. Open an existing writable dataset with `gdal.Open("raster.zarr", gdal.GA_Update)`.

### Zarr BitRound filter ID casing (3.13.3)

The Zarr driver avoids a crash when it encounters a `bitround` filter ID containing uppercase letters.

### Zarr codecs and filter metadata (3.11.0)

Zarr v3 support includes the `zstd` codec, while v2 supports the `shuffle`, `quantize`, and `fixedscaleoffset` filters and `imagecodecs_tiff` decompression. Query structural metadata for `COMPRESSOR` and `FILTERS`.

### Zarr georeferencing conventions (3.13.0)

Zarr v3 maps the `multiscales` convention to GDAL overviews and reads the `spatial` and `proj` conventions. To write the latter two conventions, set the creation option `GEOREFERENCING_CONVENTION=SPATIAL_PROJ`.

### Zarr raster layout and version compatibility

GDAL 3.8 creates multiband rasters as single 3D Zarr arrays. Pass `-co SINGLE_ARRAY=NO` to keep the 3.7 layout of separate 2D arrays. Its Zarr v3 implementation also changes on-disk compatibility with the earlier v3 implementation.

### Zarr reference stores (3.11.0)

The Zarr driver can open Kerchunk reference stores in either JSON or Parquet form.

### Zarr root version selection

When opening a store directory in GDAL 3.13.0, the Zarr driver probes the v3 `zarr.json` before probing v2 metadata files.

### Zarr v3 storage (3.13.0)

The driver can read, update, and create v3 consolidated metadata. It reads and writes the `sharding_indexed` and `crc32c` codecs and `vlen-utf8` strings. It recognizes the NumPy `datetime64` and `timedelta64` extension types.

## GRIB and atmospheric data

### CAMS atmospheric forecasts in GRIB

GDAL 3.12.0 adds ECMWF GRIB1 parameter tables 210, 215, 217, and 218. The GRIB driver can use these tables to decode CAMS global atmospheric composition forecasts.

### CCSDS-compressed GRIB data

GDAL 3.8 can decompress CCSDS Adaptive Entropy Coding in GRIB files when built with `libaec`.

### Longitude normalization in GRIB

GDAL 3.4 translates GRIB longitudes between the file's 0–360 degree range and GDAL's −180–180 degree range on reads and writes. Use the geotransform returned by GDAL to locate pixels in a grid that crosses the range boundary.

### Rotated latitude-longitude grids in GRIB2 output

The GRIB driver in GDAL 3.8 can write the CRS of a rotated latitude-longitude grid in GRIB2 output.

### Temperature differences in GRIB

GDAL 3.1 exempts derived quantities such as forecast spread and dew-point depression from the driver's Kelvin-to-Celsius conversion. Consumers can use those values directly as temperature differences.

### Transverse Mercator in GRIB2 (3.10.3)

The GRIB2 driver handles Transverse Mercator grids with negative easting values or a scale factor other than `0.9996`.

## S-100, BAG, and hydrographic products

### BAG resampling by sample count

GDAL 3.2 adds `COUNT` as a BAG `VALUE_POPULATION` strategy and removes the interpolated resampled raster. To inspect sample counts per output cell, run `gdalinfo -oo MODE=RESAMPLED_GRID -oo VALUE_POPULATION=COUNT survey.bag`.

### BAG tracking lists as vector data

Starting in GDAL 3.2, the BAG driver exposes a product's tracking list through OGR. Run `ogrinfo survey.bag` to inspect it.

### Depth-only S-102 products (3.11.1)

The S-102 driver opens products without an uncertainty component and returns the nodata value for depth-only products.

### Interpolating BAG refinement grids

Open a variable-resolution BAG with `gdalinfo -oo MODE=INTERPOLATED survey.bag` to get an interpolated raster based on the refinement grid nodes. The driver uses chiefly bilinear interpolation in this mode.

### Product-defined coordinate systems in S-100

The S-10x drivers in GDAL 3.12.0 can decode custom coordinate reference systems stored in the product.

### S-100 data coding format names (3.13.3)

The S-102, S-104, and S-111 drivers use corrected `dataCodingFormat` enumeration names when writing and validating products.

### S-100 product editions (3.12.0)

S-102 edition 3.0 and editions 2.0 of S-104 and S-111 support reading multiple feature instance groups. S-104 and S-111 expose `verticalCS` in metadata.

### S-100 product output (3.13.0)

Use `CreateCopy()` to write S-102 3.0, S-104 2.0, or S-111 2.0 products. S-104 can expose an uncertainty band, and S-111 exposes speed and direction uncertainty bands when present.

### S-102 feature attribute types

In GDAL 3.12.0, the S-102 reader maps boolean and date fields in `featureAttributeTable` to the corresponding GDAL types.

### Spatial metadata for S-102 survey quality

The GDAL 3.9.0 S-102 driver reads spatial metadata from the `QualityOfSurvey` group, so callers can inspect the quality coverage alongside the bathymetry.

### Water levels and surface currents

GDAL 3.9 adds read-only raster drivers `S104` for water level products and `S111` for surface current products. Both require libhdf5.

### Water-level and surface-current metadata

In GDAL 3.13.0, the S-104 reader exposes `timePoint`, `waterLevelTrendThreshold`, and `trendInterval` from the values group, plus uncertainty metadata such as `horizontalPositionUncertainty` and `verticalUncertainty`. The S-111 reader exposes `timePoint` and `dataDynamicity`.

## Planetary, satellite, and scientific formats

### Auxiliary rasters in Sentinel-2 SAFE_COMPACT products

GDAL 3.1 can expose the Level-2A AOT, WVP, SCL, CLD, and SNW rasters from Sentinel-2 SAFE_COMPACT products. Inspect the product's subdatasets to access these bands.

### Calibration metadata on compressed PDS3 images

For compressed imagery, the GDAL 3.13 PDS3 driver reads scale, offset, and nodata from the label's uncompressed image section. Read those values from the raster band when converting the product.

### DIMAP2 cloud and snow coverage (3.13.2)

The DIMAP2 driver exposes `CLOUD_COVERAGE` and `SNOW_COVERAGE` as dataset metadata items.

### FITS binary tables as vector layers

GDAL 3.2 reads FITS binary tables as OGR layers, and GDAL 3.3 adds table creation and updates. Inspect tables with `ogrinfo observations.fits` or write a table with `ogr2ogr -f FITS output.fits catalog.csv`.

### FITS image row order

The GDAL 3.3 FITS driver flips image rows vertically during both reads and writes. Account for this reversal when comparing GDAL row indices with the stored FITS image.

### FITS scale, offset, and spatial reference

The GDAL 3.0 FITS raster driver reads and writes band scale and offset and uses the FITS World Coordinate System to read and write the spatial reference.

### GeoTIFF georeferencing in VICAR

The GDAL 3.4 VICAR driver reads and writes the GeoTIFF encoding of a CRS and geotransform in a VICAR product.

### Individual ISIS3 metadata keys in GeoTIFF (3.12.2)

Query the `json:ISIS3` domain with a top-level key to retrieve just that part of the JSON. For example, from a GeoTIFF dataset `ds` with that key, use `ds.GetMetadataItem("IsisCube", "json:ISIS3")` in Python.

### ISIS3 label conversion (3.12.2)

ISIS3 conversion between PVL and JSON handles repeated keywords and array elements with units.

### Line endings in PDS4 tables

GDAL 3.4 lets the PDS4 writer choose `CRLF` or `LF` for delimited and character tables. For a table using the default table type, run `ogr2ogr -f PDS4 -lco LINE_ENDING=LF product.xml input.csv`.

### Missing granules in Sentinel-2 geolocation (3.12.2)

The SENTINEL2 driver can handle expected missing granules when opening geolocation-enabled subdatasets.

### Named objects in ISIS3 JSON labels

In GDAL 3.12.0, a PVL `Object` or `Group` with a `Name` attribute appears in `json:ISIS3` under a key of the form `<object-or-group-id>_<Name>`. Update code that uses the object or group identifier as its lookup key.

### NOAA geodetic correction grids

GDAL 3.7 adds the read-only `NOAA_B` raster driver for NOAA GEOCON and NADCON5 `.b` grids. Inspect a grid with `gdalinfo -if NOAA_B grid.b`.

### NSIDC sea ice concentrations

GDAL 3.7 adds the read-only `NSIDCbin` raster driver for sea ice concentration products in the NSIDC binary format.

### Opening a PDS3 product through VICAR

Set `GDAL_TRY_PDS3_WITH_VICAR=YES` to let the VICAR driver open a PDS3 product containing a VICAR label. The PDS3 driver itself exposes the PDS label in the `json:PDS` metadata domain.

### Output paths for PDS4 vector tables

The GDAL 3.12.0 PDS4 writer puts a product's vector table files alongside the `.xml` label and prefixes their names with the label's base name.

### PALSAR-2 and PALSAR-3 raster input

The GDAL 3.13 SAR_CEOS driver can open JAXA PALSAR-2 ALOS-2 and PALSAR-3 ALOS-4 Level 1.x products. It also supports 64-bit file offsets.

### PDS3 images with DCT-decompressed storage

GDAL 3.0 can read PDS3 products whose label declares `ENCODING_TYPE=DCT_DECOMPRESSED`. Open the labeled product directly with the PDS3 driver.

### PDS4 horizontal display direction

The PDS4 driver in GDAL 3.10 flips imagery horizontally when the label sets `horizontal_display_direction` to `Right to Left`. Use the raster returned by the driver when interpreting pixel positions in these products.

### PDS4 label-only creation

The PDS4 driver in GDAL 3.1 accepts the creation option `CREATE_LABEL_ONLY=YES` for workflows that need a label for existing imagery. The generated label includes a `<Header>` element.

### PDS4 numeric types and nodata (3.12.0)

The PDS4 driver supports `Int64` and `UInt64` rasters and reads hexadecimal `missing_constant` values. If `missing_constant` is absent, it uses `invalid_constant` as nodata.

### PDS4 subdatasets and vector tables

GDAL 3.0 adds PDS4 raster subdataset creation and band-unit access. It also reads and writes PDS4 tables as vector layers.

### RADARSAT Constellation Mission rasters

GDAL 3.11 adds the read-only `RCM` driver for RADARSAT Constellation Mission products. Open the product with `gdalinfo -if RCM product.xml`.

### Raster extensions in FITS files

GDAL 3.2 exposes image extensions of a multi-extension FITS file as raster subdatasets. Run `gdalinfo observations.fits` and use the reported subdataset name to open the desired extension.

### Sentinel-1 SAFE footprints

In GDAL 3.10, the SAFE driver exposes the Sentinel-1 product footprint as dataset metadata. Read it with `ds.GetMetadataItem("FOOTPRINT")` in Python.

### Sentinel-2 L1B geolocation

The GDAL 3.12.0 Sentinel-2 driver reads L1B products that carry geolocation arrays in the MPC Sen2VM format.

### VICAR labels and binary prefixes

GDAL 3.1 adds VICAR output and exposes the label in the `json:VICAR` metadata domain. Read image binary prefixes through the OGR layer.

### West-positive longitude in PDS4

When writing a PDS4 projection, GDAL 3.4 negates the longitude parameters for west-positive labels. Select this convention with `gdal_translate -of PDS4 -co 'LONGITUDE_DIRECTION=Positive West' input.tif product.xml`.

## TileDB arrays

### Multidimensional TileDB access

The TileDB driver in GDAL 3.8 supports multidimensional reads and writes with TileDB 2.15 or newer.

### Reading dense TileDB arrays as rasters

GDAL 3.8 can read two- and three-dimensional dense TileDB arrays created outside GDAL when the array uses unsigned 64-bit dimensions.

### TileDB identification on S3 (3.13.1)

Under `/vsis3/`, TileDB auto-identification is limited to paths ending in `.tdb` and paths with no extension.

### TileDB raster group creation

TileDB raster creation defaults to `CREATE_GROUP=YES` in 3.10, and group-backed datasets support building overviews. Pass `-co CREATE_GROUP=NO` to retain the earlier array-only layout.

### TileDB vertical tile extent

GDAL 3.7.1 adds the TileDB vector layer creation option `TILE_Z_EXTENT`. Pass `-lco TILE_Z_EXTENT=100` to `ogr2ogr` when creating a 3D TileDB layer with a Z tile extent of 100 coordinate units.
