# Migrations and Core API

Source annotations identify the supplied guidance; product versions stated in the text retain their original scope.

- [Driver removal, deprecation and registration](#driver-removal-deprecation-and-registration)
- [C and C++ driver interfaces](#c-and-c-driver-interfaces)
- [Algorithm API](#algorithm-api)
- [Geometry, fields and schema ownership](#geometry-fields-and-schema-ownership)
- [Dataset capabilities, I/O and configuration](#dataset-capabilities-io-and-configuration)

## Driver removal, deprecation and registration

### Deprecation of global GDAL cleanup functions

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.10.0 deprecates `GDALDestroyDriverManager()` and `OGRCleanupAll()`. Update applications that call these entry points at shutdown.

### Drivers removed from the core distribution

*Source: `migration-guide`.*

GDAL 3.3 moves BNA, AeronavFAA, HTF, OpenAir, SEGUKOOA, SEGY, SUA, XPlane, BPG, E00GRID, EPSILON, IGNFHeightASCIIGrid, and NTV1 to the unsupported `gdal-extra-drivers` repository.

### Enabling deprecated drivers during migration

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.3 disables a set of deprecated drivers by default, including ARCGEN. Set the driver-specific option before registration, as in `GDAL_ENABLE_DEPRECATED_DRIVER_ARCGEN=YES ogrinfo data.gen`. This lets users convert existing files before upgrading to GDAL 3.5, which removes ARCGEN.

### Other deprecated drivers disabled by default

*Source: `migration-guide`.*

GDAL 3.3 also disables DODS, JPEG2000 (JasPer), JPEGLS, MG4LIDAR, FUJIBAS, IDA, INGR, and ZMAP raster drivers by default, along with ArcObjects, CLOUDANT, COUCHDB, DB2, DODS, FME, GEOMEDIA, GTM, INGRES, MONGODB, REC, and WALK vector drivers.

### Out-of-tree Rasdaman driver

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7 removes the in-tree Rasdaman driver. Build it from the `gdal-extra-drivers` repository if the deployment uses Rasdaman.

### Removed CPL source ID macro

*Source: `gdal-3.12.4-past-releases-part-001`.*

GDAL 3.12.0 removes `CPL_CVSID()` from `cpl_port.h`. Remove calls to the macro when updating code that includes this header.

### Removed CRS C interfaces

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.0 replaces `SRS_WKT_WGS84` with `SRS_WKT_WGS84_LAT_LONG`. When porting C or C++ callers, remove use of the retired `OSRFixupOrdering()`, `OSRFixup()`, `OSRStripCTParms()`, `OCTProj4Normalize()`, and `OCTCleanupProjMutex()` calls.

### Removed format support

*Source: `3.11.0`.*

The removed raster drivers are BLX, BT, CTable2, ELAS, FIT, GSAG, GSBG, JP2Lura, OZI OZF2/OZFX3, Rasterlite v1, R object data store (`.rda`), RDB, SDTS, SGI, XPM, and DIPex. The removed vector drivers are Geoconcept Export, OGDI, SDTS, SVG, TIGER, and UK NTF.

### Removed format writers

*Source: `3.11.0`.*

Interlis 1, Interlis 2, ADRG, PAux, MFF, MFF2/HKV, LAN, NTv2, BYN, USGSDEM, and ISIS2 lose write support.

### Removed projection override hooks

*Source: `migration-guide`.*

GDAL 3.6 removes the transitional `GDALDataset` hooks `_GetProjectionRef()`, `_GetGCPProjectionRef()`, `_SetProjection()`, and `_SetGCPs()` introduced for GDAL 3.0 compatibility.

## C and C++ driver interfaces

### C++ cache flush overrides

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.4 adds a `bool bAtClosing` parameter to both `GDALDataset::FlushCache()` and `GDALRasterBand::FlushCache()`. Custom subclasses can use it to identify flushes during closure.

### Cache flush return type for C++ drivers

*Source: `gdal-3.12.0-past-releases-part-002`.*

From GDAL 3.7, `GDALDataset::FlushCache()` returns `CPLErr`. Update dataset subclass overrides to return the flush status.

### Closing C raster datasets

*Source: `gdal-3.10.3-past-releases-part-001`.*

GDAL 3.7 changes `GDALClose()` and `GDALFlushCache()` from void functions to functions returning `CPLErr`. Check the status of `GDALClose(output)` because a write can fail while the driver finishes the file.

### Configuration overrides

*Source: `3.13.0`.*

Pass the literal string `"CPL_NULL_VALUE"` to `CPLSetConfigOption()` to mask an environment variable and make GDAL treat the option as unset. `CPL_VSIL_CURL_AUTHORIZATION_HEADER_ALLOWED_IF_REDIRECT` can be set per VSI path.

### Consistent output after a cache flush

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.8 adds the `DCAP_FLUSHCACHE_CONSISTENT_STATE` driver capability for datasets that reach a consistent on-disk state after a successful `FlushCache()`. Check `ds.GetDriver().GetMetadataItem("DCAP_FLUSHCACHE_CONSISTENT_STATE") == "YES"` when another reader needs to open the output before the writer closes it.

### Const band maps for raster I/O

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.10 lets `GDALDataset::RasterIO()`, `GDALDatasetRasterIO()`, and `GDALDatasetRasterIOEx()` take a `const int *` band map. Callers can pass a fixed band list such as `const int bands[] = {3, 2, 1}` directly.

### Const metadata lists

*Source: `3.13-migration`.*

`GDALMajorObject::GetMetadata()` and `GDALGetMetadata()` now return `CSLConstList`, so use it in place of `char **` for variables that store their results, including in builds against earlier GDAL releases. `GDALMajorObject::SetMetadata()` now takes `CSLConstList` and still accepts mutable lists.

```cpp
CSLConstList metadata = dataset->GetMetadata();
```

### Const option lists in driver signatures

*Source: `3.13-migration`.*

Use `CSLConstList papszOptions` in place of `char **` in the signatures for `GDALDataset::AddBand`, `GDALDataset::AdviseRead`, `GDALDataset::BeginAsyncReader`, `GDALDataset::CopyLayer`, `GDALDriver::pfnCreate`, `GDALDriver::pfnCreateCopy`, `GDALRasterBand::AdviseRead`, and `GDALRasterBand::GetVirtualMemAuto`.

### Const overrides in out-of-tree vector drivers

*Source: `3.12-migration`.*

Make the `GDALDataset` overrides of `GetLayer()`, `GetLayerCount()`, and `TestCapability()` const, with `GetLayer()` returning `const OGRLayer *`. Make the `OGRLayer` overrides of `GetName()`, `GetGeomType()`, `GetLayerDefn()`, `GetFIDColumn()`, `GetGeometryColumn()`, `GetSpatialRef()`, and `TestCapability()` const, with `GetLayerDefn()` returning `const OGRFeatureDefn *` and `GetSpatialRef()` returning `const OGRSpatialReference *`.

### Const overrides in proxy raster bands

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.5 makes `GDALProxyRasterBand::RefUnderlyingRasterBand()` and `UnrefUnderlyingRasterBand()` const member functions. Add the trailing `const` to both override declarations and definitions in out-of-tree drivers.

### Const overview lists in driver overrides

*Source: `migration-guide`.*

In GDAL 3.6, use `const int *` for `panOverviewList` in `GDALDataset::IBuildOverviews()` and `GDALRasterBand::BuildOverviews()`. The `panBandList` parameter of `IBuildOverviews()` also becomes `const int *`.

### Const spatial reference pointers in C++

*Source: `gdal-3.12.0-past-releases-part-002`.*

In GDAL 3.7, `OGRGeometry::getSpatialReference()`, `OGRGeomFieldDefn::GetSpatialRef()`, and `OGRCoordinateTransformation::GetSourceCS()` and `GetTargetCS()` return `const OGRSpatialReference *`. Update declarations that store these results.

### Const spatial references and feature definitions in C++

*Source: `3.12-migration`.*

Store the results of `OGRLayer::GetSpatialRef()` and `OGRFeature::GetDefnRef()` as `const OGRSpatialReference *` and `const OGRFeatureDefn *`, respectively. Those declarations also work with older GDAL releases. Use `const_cast` if you need to adjust the returned object's reference count.

### Constrained Delaunay triangulation

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.12.0 adds `OGRGeometry::ConstrainedDelaunayTriangulation()` for triangulating polygonal geometry while preserving its boundary segments as constraints.

### CPL portability macros

*Source: `3.13-migration`.*

Replace `MIN`, `MAX`, and `ABS` from `cpl_port.h` with `CPL_MIN`, `CPL_MAX`, and `CPL_ABS`, respectively.

### Dataset close overrides

*Source: `3.13-migration`.*

Update out-of-tree `GDALDataset::Close()` overrides to take `GDALProgressFunc pfnProgress` and `void *pProgressData`. Both parameters accept `nullptr`, as in `dataset->Close(nullptr, nullptr)`.

### Dataset finalization in write drivers

*Source: `migration-guide`.*

GDAL 3.7 adds the virtual `GDALDataset::Close()` hook. Implement it in out-of-tree write drivers to propagate errors that occur while finalizing output.

### Explicit include for `M_PI`

*Source: `3.13-migration`.*

GDAL headers no longer supply `M_PI`. Define `_USE_MATH_DEFINES` before including `<math.h>` in code that uses it.

```c
#define _USE_MATH_DEFINES
#include <math.h>

const double half_turn_radians = M_PI;
```

### Extra overview options in driver overrides

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.6 adds a `CSLConstList papszOptions` argument to the C++ `BuildOverviews()` and `IBuildOverviews()` signatures. Update custom overrides and use the `options` argument to pass driver options from the bindings.

### Field and layer creation overrides

*Source: `gdal-3.10.3-past-releases-part-001`, `migration-guide`.*

Custom C++ layer overrides must accept const field-definition pointers in `CreateField()` and `CreateGeomField()` as of GDAL 3.9.

GDAL 3.9 passes geometry type, spatial reference, and coordinate precision through an optional `OGRGeomFieldDefn` in `GDALDataset::ICreateLayer()`, with `wkbNone` and a null spatial reference when the definition is absent. In GDAL 3.8 the override receives the spatial reference separately as a `const OGRSpatialReference *`, which the driver should clone if it needs to keep it.

```cpp
OGRLayer *ICreateLayer(const char *name, const OGRGeomFieldDefn *geom_field,
                       CSLConstList options) override;
```

[GDAL 3.9.0 class declaration](https://github.com/OSGeo/gdal/blob/v3.9.0/gcore/gdal_priv.h)

### Forward declarations for public opaque types

*Source: `3.11-migration`.*

Use the canonical declarations in `gcore/gdal_fwd.h` in place of downstream redeclarations of GDAL opaque types. GDAL builds in `DEBUG` mode use stricter type aliases, so a redeclaration that compiled against a release build can conflict.

### Geotransform overrides in out-of-tree raster drivers

*Source: `3.12-migration`, `migration-guide`.*

Use these declarations in a `GDALDataset` subclass. `GDALGeoTransform` wraps a `std::array<double, 6>` and replaces the six-double pointer parameter in both virtual methods.

```cpp
CPLErr GetGeoTransform(GDALGeoTransform &gt) const override;
CPLErr SetGeoTransform(const GDALGeoTransform &gt) override;
```

[GDAL 3.12.0 class declarations](https://github.com/OSGeo/gdal/blob/v3.12.0/gcore/gdal_dataset.h)

### Ignored-field overrides in C++ drivers

*Source: `gdal-3.11.4-past-releases-part-001`.*

From GDAL 3.9, update `OGRLayer::SetIgnoredFields()` overrides to take `CSLConstList` in place of `const char**`.

### Object storage error constants

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.12.0 renames the `VSIE_AWS*` and `CPLE_AWS*` object storage error constants to `VSIE_*` and `CPLE_*`. Update code that compares those error codes.

### OGR SQL parser header

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 installs the SQL parser declarations under `#include <ogr_swq.h>` in place of `swq.h`. The parser API carries the `CPL_UNSTABLE_API` annotation.

### Opaque CPL threading types

*Source: `gdal-3.12.4-past-releases-part-001`.*

Starting in GDAL 3.9.0, `CPLMutex`, `CPLCond`, and `CPLJoinableThread` have distinct types in non-debug builds. Use the named pointer types in declarations and rebuild consumers against the new ABI.

### Point mutation errors in the OGR C API

*Source: `3.13-migration`.*

`OGR_G_SetPointCount`, `OGR_G_SetPoint`, `OGR_G_SetPoint_2D`, `OGR_G_SetPointM`, `OGR_G_SetPointZM`, `OGR_G_AddPoint`, `OGR_G_AddPoint_2D`, `OGR_G_AddPointM`, `OGR_G_AddPointZM`, `OGR_G_SetPoints`, and `OGR_G_SetPointsZM` now return `OGRErr` where they previously returned `void`. Check the status when mutating points and update any function pointer declarations for these APIs.

```c
OGRErr err = OGR_G_SetPoint_2D(geometry, index, x, y);
```

### Spatial-filter errors and driver overrides

*Source: `3.11-migration`.*

`OGRLayer::SetSpatialFilter()` and `SetSpatialFilterRect()` are nonvirtual public methods that return `OGRErr` and validate any supplied geometry-field index. Pass a `const OGRGeometry *` for geometry filters, check the return value, and move driver overrides to the protected `ISetSpatialFilter(int, const OGRGeometry *)` hook.

## Algorithm API

### Algorithm argument introspection

*Source: `3.12.0`.*

The C and SWIG APIs expose typed argument defaults through `GDALAlgorithmArgGetDefaultAs*` accessors, including list defaults. Use `IsHiddenForAPI()` in place of `IsOnlyForCLI()` in C++ and pass `suggestionAllowed=true` to `GDALAlgorithm::GetArg()` when suggestions are wanted.

### Algorithm argument validation

*Source: `3.11.1`.*

GDAL algorithms reject malformed list arguments and reject NaN for arguments with a specified valid range.

### Algorithm cancellation errors

*Source: `3.11.1`.*

An interrupted progress callback during `GDALAlgorithm::Run()` emits `CE_Failure`. Error handlers can detect cancellation through the usual GDAL failure reporting.

### Algorithm lifecycle and argument metadata

*Source: `3.13.0`.*

Call `GDALAlgorithm::Run()` at most once per instance. C API consumers can query pipeline availability with `GDALAlgorithmArgIsAvailableInPipelineStep()` and dependencies with `GDALAlgorithmGetArgDependencies()`, `GDALAlgorithmArgGetDirectDependencies()`, and `GDALAlgorithmArgGetMutualDependencyGroup()`.

### Grid algorithm option structures

*Source: `gdal-3.10.2-past-releases-part-002`.*

In GDAL 3.6, the C grid algorithm option structures gain a leading `nSizeOfStructure` member. Before passing a structure to `GDALGridCreate()`, set this member to its size in bytes, for example `options.nSizeOfStructure = sizeof(options)`.

### Nodata argument registration in C++

*Source: `gdal-3.12.4-past-releases-part-001`.*

In GDAL 3.12.0, the `GDALAlgorithm` helper `AddNodataDataTypeArg()` is renamed to `AddNodataArg()`. Update calls when building custom algorithms.

### Serialization of unpacked list arguments

*Source: `3.11.2`.*

`GDALAlgorithmArg::Serialize()` serializes list arguments correctly when they are configured with `SetPackedValuesAllowed(false)`.

## Geometry, fields and schema ownership

### Boolean strings in OGR fields

*Source: `gdal-3.12.0-past-releases-part-002`.*

When setting a Boolean field through the string overload of `OGRFeature::SetField()` in GDAL 3.7, `0`, `false`, `off`, and `no` map to false, while `1`, `true`, `on`, and `yes` map to true.

### Concave hull API and GEOS version

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.6 exposes `OGR_G_ConcaveHull()` in C and maps it to the SWIG bindings. The operation requires GEOS 3.11 or later.

### Dataset spatial metadata

*Source: `3.12.0`.*

`GDALDataset::GetExtent()` and `GetExtentWGS84LongLat()` expose dataset bounds in C++, with corresponding C and SWIG bindings. `GDALDataset::GetSpatialRef()` also works on vector datasets.

### Driver-owned schema definitions

*Source: `migration-guide`.*

In GDAL 3.9, GeoPackage, PostgreSQL, Shapefile, OpenFileGDB, MITAB, Memory, GeoJSON, JSONFG, TopoJSON, ESRIJSON, ODS, and XLSX seal their layer definitions. Use layer schema operations to change the layer, or make a separate definition if you need to call definition setters.

### Geodesic length of open linestrings

*Source: `3.10.2`.*

`GeodesicLength()` works on open linestrings again after a 3.10.0 regression that limited it to closed linestrings.

### Geometry field ownership

*Source: `migration-guide`.*

In GDAL 3.4, transfer ownership to `OGRFeatureDefn::AddGeomFieldDefn()` by passing a `std::unique_ptr<OGRGeomFieldDefn>`.

```cpp
defn->AddGeomFieldDefn(std::make_unique<OGRGeomFieldDefn>("geom", wkbPoint));
```

### Growing geometries with `OGR_G_SetPoint()`

*Source: `3.13.2`.*

`OGR_G_SetPoint()` can grow a geometry when the index is at or beyond its current point count. Passing the current count appends a point.

### New raster attribute table field types in C

*Source: `3.12-migration`.*

`GDALRATGetTypeOfCol()` can now return `GFT_Boolean`, `GFT_DateTime`, or `GFT_WKBGeometry`. Update any dispatch on `GDALRATFieldType` to handle those values.

### Sealing vector schema definitions

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.9 adds `Seal()` and `Unseal()` to `OGRFeatureDefn`, `OGRFieldDefn`, and `OGRGeomFieldDefn`. Seal a definition after constructing it to guard it against further mutation.

### Transforming coordinates in a WKB buffer

*Source: `gdal-3.13.2-past-releases-part-001`.*

GDAL 3.10 adds `OGRWKBTransform()` to transform geometry coordinates in place in an existing WKB buffer. Use it when the input and output both need to stay serialized.

### WKB larger than 2 GB in the C API

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.3 adds `OGR_G_WkbSizeEx()` and `OGR_G_CreateFromWkbEx()` for working with WKB larger than 2 GB. Keep the byte count in a `size_t` from buffer sizing through import to avoid truncating it to an `int`.

## Dataset capabilities, I/O and configuration

### Boolean values for CPL debug logging

*Source: `3.10.1`.*

`CPL_DEBUG` accepts `YES`, `TRUE`, and `1` to enable debug logging. For example, run `gdalinfo --config CPL_DEBUG YES input.tif`.

### C++ coordinate transformation point counts

*Source: `gdal-3.11.1-past-releases-part-001`.*

In GDAL 3.9, the point count parameter of `OGRCoordinateTransformation::Transform()` changes to `size_t` in C++. Update subclass overrides to match the new signature.

### Configuration file precedence

*Source: `gdal-3.10.2-past-releases-part-002`.*

In GDAL 3.6, put `ignore-env-vars=yes` in a leading `[general]` section of `gdalrc` to prevent environment variables from overriding its configuration settings.

### Dataset close progress

*Source: `3.13.0`.*

Use `GDALCloseEx()` in C or the progress callback on `GDALDataset::Close()` in C++ to receive progress during dataset closure. Query `GDALDataset::GetCloseReportsProgress()` to see whether a dataset reports it.

### Discovering driver string length limits

*Source: `gdal-3.13.2-past-releases-part-001`.*

GDAL 3.12 adds the driver metadata key `GDAL_DMD_MAX_STRING_LENGTH`. Query `driver->GetMetadataItem(GDAL_DMD_MAX_STRING_LENGTH)` when checking string field widths against the destination driver's advertised limit.

### Driver capabilities for append and upsert

*Source: `gdal-3.12.4-past-releases-part-001`.*

GDAL 3.12.0 adds the driver metadata items `DCAP_APPEND` and `DCAP_UPSERT`. For example, in Python, test `driver.GetMetadataItem("DCAP_UPSERT") == "YES"` before offering an upsert operation.

### Driver capabilities for output visibility

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.0 adds `DCAP_CREATE_ONLY_VISIBLE_AT_CLOSE_TIME` and `DCAP_REOPEN_AFTER_WRITE_REQUIRED` driver metadata. Check these items to determine when to close a writer before exposing its output and when to reopen the dataset before reading back writes.

### Driver exclusion at open

*Source: `3.13.0`.*

Prefix a name with `-` in the allowed-driver list of `GDALOpenEx()` to exclude that driver.

```c
const char *drivers[] = {"-GTiff", NULL};
GDALDatasetH ds = GDALOpenEx("image.tif", GDAL_OF_RASTER, drivers, NULL, NULL);
```

### Driver hooks for 2D and 3D extents

*Source: `3.11-migration`.*

`OGRLayer::GetExtent()` and `GetExtent3D()` are nonvirtual public methods that take a `bool bForce` and validate any supplied geometry-field index. Move driver overrides to the protected `IGetExtent(int, OGREnvelope *, bool)` and `IGetExtent3D(int, OGREnvelope3D *, bool)` hooks.

### Explicit memory units for cache settings

*Source: `3.11.0`.*

`GDAL_CACHEMAX`, `CPL_VSIL_CURL_CACHE_SIZE`, and `CPL_VSIL_CURL_CHUNK_SIZE` accept sizes with units. For example, run `gdalinfo --config GDAL_CACHEMAX 512MB input.tif`.

### Full list values from OGR string access

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.2 removes the 80-character limit from `OGRFeature::GetFieldAsString()` when formatting string, integer, or real lists. Callers can use the full formatted value when serializing these fields.

### Half-precision raster band types

*Source: `3.11-migration`.*

GDAL drivers can expose bands with type `GDT_Float16` or `GDT_CFloat16`, so account for both when dispatching on a band's data type. If the caller cannot handle native scalar half precision, request a `GDT_Float32` buffer from `RasterIO()`.

### Observing GDAL configuration changes

*Source: `gdal-3.12.0-past-releases-part-002`.*

Use `CPLSubscribeToSetConfigOption()` in GDAL 3.7 to register a callback for configuration option changes.

### Open options and shared dataset handles

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.8 matches open options when looking up an `OF_SHARED` dataset. Opening the same path with different option lists can yield separate dataset instances.

### Partial coordinate-transformation failures

*Source: `3.11-migration`.*

The time-aware overload of `OGRCoordinateTransformation::Transform()` and `TransformWithErrorCodes()` return `FALSE` if any point fails, so check `pabSuccess[]` or `panErrorCodes[]` to identify individual outcomes. `GDALTransformerFunc` callbacks such as `GenImgProjTransformer` and `RPCTransformer` also return `FALSE` on partial failure.

### Preserving leading zeroes in value type detection

*Source: `gdal-3.12.0-past-releases-part-001`.*

In GDAL 3.9.3, `CPLGetValueType()` classifies values such as `01` as strings, preserving their leading zeroes when callers use the detected type to parse the value.

### Raster attribute table setters return errors

*Source: `3.12-migration`.*

`GDALRasterAttributeTable::SetValue()` overloads now return `CPLErr`. Update overrides in out-of-tree drivers to return a status and check the result at call sites that need to detect failed writes.

### Raster driver identification with a single allowed format

*Source: `gdal-3.11.3-past-releases-part-001`.*

GDAL 3.10 relaxes identification checks in drivers including netCDF, HDF5, BAG, and STACIT when the allowed driver list contains only that driver. For a valid netCDF dataset with an unusual extension, try `gdalinfo -if netCDF input.dat`.

### Raster min/max error reporting

*Source: `gdal-3.10.2-past-releases-part-002`.*

Starting in GDAL 3.6, check the `CPLErr` returned by `GDALComputeRasterMinMax()`. In Python, call `band.ComputeRasterMinMax(can_return_none=True)` to receive `None` on failure in place of the default `(nan, nan)` result when exceptions are disabled.

### RasterIO and VRT resampling in the buffer type

*Source: `3.13-migration`.*

Resampling now operates in the output buffer type by default, so a non-nearest `RasterIO()` read of a Byte band into a Float32 buffer can return fractional values. To disable buffer-type resampling, pass an initialized `GDALRasterIOExtraArg` with `bOperateInBufType` set to `false`.

```cpp
GDALRasterIOExtraArg args;
INIT_RASTERIO_EXTRA_ARG(args);
args.bOperateInBufType = false;
```

### Restricted raw file access in VRTs

*Source: `3.12-migration`.*

GDAL restricts raw file access by `VRTRawRasterBand` by default. If an existing VRT can no longer open its raw source, check the access rules in the `vrtrawrasterband_restricted_access` documentation.

### Scoped CPL JSON enums

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 makes `Type` and `PrettyFormat` scoped enums in `cpl_json.h`. Qualify members in C++ code, for example `obj.GetType() == CPLJSONObject::Type::Double`.

### Scoped error accumulation

*Source: `gdal-3.13.0-past-releases-part-001`.*

In GDAL 3.13.0, `CPLErrorAccumulator::InstallForCurrentScope()` leaves debug messages out of the accumulator. Read the accumulator for diagnostics at warning and error levels.

### Suppressing deferred driver loading

*Source: `gdal-3.11.5-past-releases-part-001`.*

In GDAL 3.11, `GDAL_NO_AUTOLOAD` also prevents deferred drivers from loading their plugins when first used. Set `GDAL_NO_AUTOLOAD=YES` before registering drivers in a process that controls plugin loading itself.

### Update capability on deferred drivers

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.1 caches `DCAP_UPDATE` on deferred driver proxies. A driver metadata query can check update support while leaving the plugin unloaded.

### Upsert support by destination driver

*Source: `gdal-3.10.2-past-releases-part-002`.*

For GDAL 3.6, `ogr2ogr -upsert` requires a destination with layer upsert support. GeoPackage, the Memory driver, Elasticsearch, and MongoDBv3 implement it in this release.
