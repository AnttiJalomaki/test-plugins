# Migration and API compatibility

## Contents

- [Driver overrides and type compatibility](#driver-overrides-and-type-compatibility)
- [Removed and deprecated interfaces and drivers](#removed-and-deprecated-interfaces-and-drivers)
- [Dataset lifecycle and capabilities](#dataset-lifecycle-and-capabilities)
- [Coordinate systems and transformations](#coordinate-systems-and-transformations)
- [Geometry and schema APIs](#geometry-and-schema-apis)
- [Raster data types and buffers](#raster-data-types-and-buffers)

## Driver overrides and type compatibility

### C++ coordinate transformation point counts

In GDAL 3.9, the point count parameter of `OGRCoordinateTransformation::Transform()` changes to `size_t` in C++. Update subclass overrides to match the new signature.

### Cache flush override parameters and return status

GDAL 3.4 adds a `bool bAtClosing` parameter to both `GDALDataset::FlushCache()` and `GDALRasterBand::FlushCache()`. Custom subclasses can use it to identify flushes during closure.

From GDAL 3.7, `GDALDataset::FlushCache()` returns `CPLErr`. Update dataset subclass overrides to return the flush status.

### Const band maps for raster I/O

GDAL 3.10 lets `GDALDataset::RasterIO()`, `GDALDatasetRasterIO()`, and `GDALDatasetRasterIOEx()` take a `const int *` band map. Callers can pass a fixed band list such as `const int bands[] = {3, 2, 1}` directly.

### Const metadata lists (3.13-migration)

`GDALMajorObject::GetMetadata()` and `GDALGetMetadata()` now return `CSLConstList`, so use it in place of `char **` for variables that store their results, including in builds against earlier GDAL releases. `GDALMajorObject::SetMetadata()` now takes `CSLConstList` and still accepts mutable lists.

```cpp
CSLConstList metadata = dataset->GetMetadata();
```

### Const option lists in driver signatures (3.13-migration)

Use `CSLConstList papszOptions` in place of `char **` in the signatures for `GDALDataset::AddBand`, `GDALDataset::AdviseRead`, `GDALDataset::BeginAsyncReader`, `GDALDataset::CopyLayer`, `GDALDriver::pfnCreate`, `GDALDriver::pfnCreateCopy`, `GDALRasterBand::AdviseRead`, and `GDALRasterBand::GetVirtualMemAuto`.

### Const overrides in out-of-tree vector drivers (3.12-migration)

Make the `GDALDataset` overrides of `GetLayer()`, `GetLayerCount()`, and `TestCapability()` const, with `GetLayer()` returning `const OGRLayer *`. Make the `OGRLayer` overrides of `GetName()`, `GetGeomType()`, `GetLayerDefn()`, `GetFIDColumn()`, `GetGeometryColumn()`, `GetSpatialRef()`, and `TestCapability()` const, with `GetLayerDefn()` returning `const OGRFeatureDefn *` and `GetSpatialRef()` returning `const OGRSpatialReference *`.

### Const overrides in proxy raster bands

GDAL 3.5 makes `GDALProxyRasterBand::RefUnderlyingRasterBand()` and `UnrefUnderlyingRasterBand()` const member functions. Add the trailing `const` to both override declarations and definitions in out-of-tree drivers.

### Const spatial reference pointers in C++

In GDAL 3.7, `OGRGeometry::getSpatialReference()`, `OGRGeomFieldDefn::GetSpatialRef()`, and `OGRCoordinateTransformation::GetSourceCS()` and `GetTargetCS()` return `const OGRSpatialReference *`. Update declarations that store these results.

### Const spatial references and feature definitions in C++ (3.12-migration)

Store the results of `OGRLayer::GetSpatialRef()` and `OGRFeature::GetDefnRef()` as `const OGRSpatialReference *` and `const OGRFeatureDefn *`, respectively. Those declarations also work with older GDAL releases. Use `const_cast` if you need to adjust the returned object's reference count.

### CPL portability macros (3.13-migration)

Replace `MIN`, `MAX`, and `ABS` from `cpl_port.h` with `CPL_MIN`, `CPL_MAX`, and `CPL_ABS`, respectively.

### Custom VSI handles (3.13.0)

The `VSIVirtualHandle::Read()` and `Write()` overrides take a single `size_t` byte count. `VSIFileManager::InstallHandler()` accepts a shared pointer, and `GDALOpenInfo` can take a `std::unique_ptr<VSIVirtualHandle>` for use with `GDALDataset::Open(GDALOpenInfo*)`.

### Dataset close overrides (3.13-migration)

Update out-of-tree `GDALDataset::Close()` overrides to take `GDALProgressFunc pfnProgress` and `void *pProgressData`. Both parameters accept `nullptr`, as in `dataset->Close(nullptr, nullptr)`.

### Driver hooks for 2D and 3D extents (3.11-migration)

`OGRLayer::GetExtent()` and `GetExtent3D()` are nonvirtual public methods that take a `bool bForce` and validate any supplied geometry-field index. Move driver overrides to the protected `IGetExtent(int, OGREnvelope *, bool)` and `IGetExtent3D(int, OGREnvelope3D *, bool)` hooks.

### Error hooks for custom VSI handles

From GDAL 3.10, `VSIVirtualHandle` subclasses must implement `int Error()` and `void ClearErr()` with `ferror()` and `clearerr()` semantics so a short read can report an I/O error separately from EOF. Plugins using `VSIFilesystemPluginCallbacksStruct` can supply the corresponding optional `error` and `clear_err` callbacks.

### Explicit include for `M_PI` (3.13-migration)

GDAL headers no longer supply `M_PI`. Define `_USE_MATH_DEFINES` before including `<math.h>` in code that uses it.

```c
#define _USE_MATH_DEFINES
#include <math.h>

const double half_turn_radians = M_PI;
```

### Field and layer creation overrides

Custom C++ layer overrides must accept const field-definition pointers in `CreateField()` and `CreateGeomField()` as of GDAL 3.9.

GDAL 3.9 passes geometry type, spatial reference, and coordinate precision through an optional `OGRGeomFieldDefn` in `GDALDataset::ICreateLayer()`, with `wkbNone` and a null spatial reference when the definition is absent. In GDAL 3.8 the override receives the spatial reference separately as a `const OGRSpatialReference *`, which the driver should clone if it needs to keep it.

```cpp
OGRLayer *ICreateLayer(const char *name, const OGRGeomFieldDefn *geom_field,
                       CSLConstList options) override;
```

[GDAL 3.9.0 class declaration](https://github.com/OSGeo/gdal/blob/v3.9.0/gcore/gdal_priv.h)

### Forward declarations for public opaque types (3.11-migration)

Use the canonical declarations in `gcore/gdal_fwd.h` in place of downstream redeclarations of GDAL opaque types. GDAL builds in `DEBUG` mode use stricter type aliases, so a redeclaration that compiled against a release build can conflict.

### Geometry field ownership

In GDAL 3.4, transfer ownership to `OGRFeatureDefn::AddGeomFieldDefn()` by passing a `std::unique_ptr<OGRGeomFieldDefn>`.

```cpp
defn->AddGeomFieldDefn(std::make_unique<OGRGeomFieldDefn>("geom", wkbPoint));
```

### Geotransform overrides in out-of-tree raster drivers (3.12-migration)

In GDAL 3.12, raster driver subclasses need a trailing `const` on the geotransform getter override.

Use these declarations in a `GDALDataset` subclass. `GDALGeoTransform` wraps a `std::array<double, 6>` and replaces the six-double pointer parameter in both virtual methods.

```cpp
CPLErr GetGeoTransform(GDALGeoTransform &gt) const override;
CPLErr SetGeoTransform(const GDALGeoTransform &gt) override;
```

[GDAL 3.12.0 class declarations](https://github.com/OSGeo/gdal/blob/v3.12.0/gcore/gdal_dataset.h)

### Grid algorithm option structures

In GDAL 3.6, the C grid algorithm option structures gain a leading `nSizeOfStructure` member. Before passing a structure to `GDALGridCreate()`, set this member to its size in bytes, for example `options.nSizeOfStructure = sizeof(options)`.

### Ignored-field overrides in C++ drivers

From GDAL 3.9, update `OGRLayer::SetIgnoredFields()` overrides to take `CSLConstList` in place of `const char**`.

### Including half-precision utilities in C++

GDAL 3.11.1 stops including `cpl_float.h` from `gdal_priv.h`. Add `#include <cpl_float.h>` in translation units that use the half-precision utilities from that header.

### Library upgrade and headers (3.13.0)

The GDAL shared library major version changes. Installed headers now include `gdal_mem.h` for the `MEMCreate()` C API, `gdal_thread_pool.h`, and `ogr_refcountedptr.h` for `OGRFeatureDefnRefCountedPtr` and `OGRSpatialReferenceRefCountedPtr`.

### Nodata argument registration in C++

In GDAL 3.12.0, the `GDALAlgorithm` helper `AddNodataDataTypeArg()` is renamed to `AddNodataArg()`. Update calls when building custom algorithms.

### OGR SQL parser header

GDAL 3.1 installs the SQL parser declarations under `#include <ogr_swq.h>` in place of `swq.h`. The parser API carries the `CPL_UNSTABLE_API` annotation.

### Opaque CPL threading types

Starting in GDAL 3.9.0, `CPLMutex`, `CPLCond`, and `CPLJoinableThread` have distinct types in non-debug builds. Use the named pointer types in declarations and rebuild consumers against the new ABI.

### Overview override options and const lists

GDAL 3.6 adds a `CSLConstList papszOptions` argument to the C++ `BuildOverviews()` and `IBuildOverviews()` signatures. Update custom overrides and use the `options` argument to pass driver options from the bindings.

In GDAL 3.6, use `const int *` for `panOverviewList` in `GDALDataset::IBuildOverviews()` and `GDALRasterBand::BuildOverviews()`. The `panBandList` parameter of `IBuildOverviews()` also becomes `const int *`.

### Point mutation errors in the OGR C API (3.13-migration)

`OGR_G_SetPointCount`, `OGR_G_SetPoint`, `OGR_G_SetPoint_2D`, `OGR_G_SetPointM`, `OGR_G_SetPointZM`, `OGR_G_AddPoint`, `OGR_G_AddPoint_2D`, `OGR_G_AddPointM`, `OGR_G_AddPointZM`, `OGR_G_SetPoints`, and `OGR_G_SetPointsZM` now return `OGRErr` where they previously returned `void`. Check the status when mutating points and update any function pointer declarations for these APIs.

```c
OGRErr err = OGR_G_SetPoint_2D(geometry, index, x, y);
```

### Public C++ headers for dataset APIs

GDAL 3.12.0 installs `gdal_raster_cpp.h`, `gdal_vector_cpp.h`, and `gdal_multidim_cpp.h` as public C++ headers for the corresponding APIs. The algorithm API also has separate `gdalalgorithm_c.h` and `gdalalgorithm_cpp.h` headers.

### Raster attribute table setters return errors (3.12-migration)

`GDALRasterAttributeTable::SetValue()` overloads now return `CPLErr`. Update overrides in out-of-tree drivers to return a status and check the result at call sites that need to detect failed writes.

### Removed CPL source ID macro

GDAL 3.12.0 removes `CPL_CVSID()` from `cpl_port.h`. Remove calls to the macro when updating code that includes this header.

### Scoped CPL JSON enums

GDAL 3.2 makes `Type` and `PrettyFormat` scoped enums in `cpl_json.h`. Qualify members in C++ code, for example `obj.GetType() == CPLJSONObject::Type::Double`.

### Spatial-filter errors and driver overrides (3.11-migration)

`OGRLayer::SetSpatialFilter()` and `SetSpatialFilterRect()` are nonvirtual public methods that return `OGRErr` and validate any supplied geometry-field index. Pass a `const OGRGeometry *` for geometry filters, check the return value, and move driver overrides to the protected `ISetSpatialFilter(int, const OGRGeometry *)` hook.

## Removed and deprecated interfaces and drivers

### Deprecated drivers disabled by default

GDAL 3.3 disables a set of deprecated drivers by default, including ARCGEN. Set the driver-specific option before registration, as in `GDAL_ENABLE_DEPRECATED_DRIVER_ARCGEN=YES ogrinfo data.gen`. This lets users convert existing files before upgrading to GDAL 3.5, which removes ARCGEN.

GDAL 3.3 also disables DODS, JPEG2000 (JasPer), JPEGLS, MG4LIDAR, FUJIBAS, IDA, INGR, and ZMAP raster drivers by default, along with ArcObjects, CLOUDANT, COUCHDB, DB2, DODS, FME, GEOMEDIA, GTM, INGRES, MONGODB, REC, and WALK vector drivers.

### Deprecation of global GDAL cleanup functions

GDAL 3.10.0 deprecates `GDALDestroyDriverManager()` and `OGRCleanupAll()`. Update applications that call these entry points at shutdown.

### Drivers removed from the core distribution

GDAL 3.3 moves BNA, AeronavFAA, HTF, OpenAir, SEGUKOOA, SEGY, SUA, XPlane, BPG, E00GRID, EPSILON, IGNFHeightASCIIGrid, and NTV1 to the unsupported `gdal-extra-drivers` repository.

### GeoPDF output encoding (3.11.0)

The PDF driver no longer supports writing `GEO_ENCODING=OGC_BP`. Remove that creation option from scripts that generate PDFs.

### In-memory vector datasets (3.11.0)

`Memory` is a deprecated alias for `MEM`, which now supports vector, raster, and multidimensional datasets. In Python, create an in-memory vector dataset with `gdal.GetDriverByName("MEM").CreateVector("")`.

### Perl binding migration

GDAL 3.3 deprecates the bundled Perl bindings and recommends migrating to `Geo::GDAL::FFI`.

### Python vector class migration

In 3.10, `ogr.DataSource` is a synonym for `gdal.Dataset`, and the separate `ogr.Driver` class is removed. Use `gdal.Driver` in driver type checks.

### Removal of the ARG driver

GDAL 3.9 removes the ARG raster driver. Convert existing ARG rasters with a GDAL version that still has the driver before upgrading a workflow that reads them.

### Removal of the Java MDB driver

GDAL 3.5 removes the Java-based MDB driver for Microsoft Access databases. Use the ODBC driver for Access tables, with a current MDBTools library on non-Windows systems.

### Removal of the ogr2ogr Python sample

GDAL 3.9 removes the `ogr2ogr.py` Python sample. Use `gdal.VectorTranslate("output.gpkg", "input.shp")` from Python code that previously relied on the sample.

### Removed CRS C interfaces

GDAL 3.0 replaces `SRS_WKT_WGS84` with `SRS_WKT_WGS84_LAT_LONG`. When porting C or C++ callers, remove use of the retired `OSRFixupOrdering()`, `OSRFixup()`, `OSRStripCTParms()`, `OCTProj4Normalize()`, and `OCTCleanupProjMutex()` calls.

### Removed fill-nodata mask switch

GDAL 3.4 removes `gdal_fillnodata.py -nomask`. Omit the old switch to use the default mask behavior.

### Removed format support (3.11.0)

The removed raster drivers are BLX, BT, CTable2, ELAS, FIT, GSAG, GSBG, JP2Lura, OZI OZF2/OZFX3, Rasterlite v1, R object data store (`.rda`), RDB, SDTS, SGI, XPM, and DIPex. The removed vector drivers are Geoconcept Export, OGDI, SDTS, SVG, TIGER, and UK NTF.

### Removed format writers (3.11.0)

Interlis 1, Interlis 2, ADRG, PAux, MFF, MFF2/HKV, LAN, NTv2, BYN, USGSDEM, and ISIS2 lose write support.

### Removed PostgreSQL text transfer setting

The PostgreSQL driver removes `PG_USE_TEXT` in GDAL 3.7.

### Removed projection override hooks

GDAL 3.6 removes the transitional `GDALDataset` hooks `_GetProjectionRef()`, `_GetGCPProjectionRef()`, `_SetProjection()`, and `_SetGCPs()` introduced for GDAL 3.0 compatibility.

### Removed warper backend and utilities (3.11.0)

The OpenCL warper and the unofficial `gdalwarpsimple` and `ogrdissolve` utilities were removed.

### Replacement for `gdal2ogr`

GDAL 3.13.0 removes the optional `gdal2ogr` executable. Use `gdal raster as-features` to turn raster cells into vector features.

### Replacement for testepsg

GDAL 3.5 removes `testepsg`. Use `gdalsrsinfo EPSG:4326` to inspect a spatial reference in scripts that called the old utility.

## Dataset lifecycle and capabilities

### Appending raster subdatasets (3.11.0)

A driver that supports the `APPEND_SUBDATASET=YES` creation option advertises `GDAL_DCAP_CREATE_SUBDATASETS`. `gdal_translate` checks for append support before trying to add a subdataset.

### Closing C raster datasets

GDAL 3.7 changes `GDALClose()` and `GDALFlushCache()` from void functions to functions returning `CPLErr`. Check the status of `GDALClose(output)` because a write can fail while the driver finishes the file.

### Consistent output after a cache flush

GDAL 3.8 adds the `DCAP_FLUSHCACHE_CONSISTENT_STATE` driver capability for datasets that reach a consistent on-disk state after a successful `FlushCache()`. Check `ds.GetDriver().GetMetadataItem("DCAP_FLUSHCACHE_CONSISTENT_STATE") == "YES"` when another reader needs to open the output before the writer closes it.

### Copying and renaming datasets (3.12.3)

`gdal dataset copy` and `gdal dataset rename` support vector datasets and directory-based datasets.

### Dataset close progress (3.13.0)

Use `GDALCloseEx()` in C or the progress callback on `GDALDataset::Close()` in C++ to receive progress during dataset closure. Query `GDALDataset::GetCloseReportsProgress()` to see whether a dataset reports it.

### Dataset finalization in write drivers

GDAL 3.7 adds the virtual `GDALDataset::Close()` hook. Implement it in out-of-tree write drivers to propagate errors that occur while finalizing output.

### Dataset reports without a driver (3.11.5)

`GDALInfo()` can report on a dataset that has no associated driver.

### Dataset spatial metadata (3.12.0)

`GDALDataset::GetExtent()` and `GetExtentWGS84LongLat()` expose dataset bounds in C++, with corresponding C and SWIG bindings. `GDALDataset::GetSpatialRef()` also works on vector datasets.

### Directory-backed vector layers (3.13.0)

Check `GDAL_DCAP_MULTIPLE_VECTOR_LAYERS_IN_DIRECTORY` to discover support for multiple vector layers in a directory dataset. Shapefile, MapInfo, CSV, FlatGeobuf, and MiraMon vector advertise the capability.

### Discovering and editing table relationships

GDAL 3.6 exposes table relationships through `Dataset.GetRelationshipNames()` and `Dataset.GetRelationship(name)` in drivers including OpenFileGDB, PGeo, and GeoPackage. OpenFileGDB also supports creating, updating, and deleting relationships through the dataset API.

### Discovering driver string length limits

GDAL 3.12 adds the driver metadata key `GDAL_DMD_MAX_STRING_LENGTH`. Query `driver->GetMetadataItem(GDAL_DMD_MAX_STRING_LENGTH)` when checking string field widths against the destination driver's advertised limit.

### Discovering field domains in datasets and drivers

GDAL 3.5 adds `ds.GetFieldDomainNames()` for enumerating the domains in OpenFileGDB, FileGDB, and GeoPackage datasets. Query the driver metadata items `DCAP_FIELD_DOMAINS` and `DMD_CREATION_FIELD_DOMAIN_TYPES` to discover field-domain support and the domain types the driver can create.

### Discovering supported vector SQL dialects

In GDAL 3.6, query a driver's `GDAL_DMD_SUPPORTED_SQL_DIALECTS` metadata item to discover its advertised dialects before choosing one for `ExecuteSQL()`.

### Driver capabilities for append and upsert

GDAL 3.12.0 adds the driver metadata items `DCAP_APPEND` and `DCAP_UPSERT`. For example, in Python, test `driver.GetMetadataItem("DCAP_UPSERT") == "YES"` before offering an upsert operation.

### Driver capabilities for output visibility

GDAL 3.12.0 adds `DCAP_CREATE_ONLY_VISIBLE_AT_CLOSE_TIME` and `DCAP_REOPEN_AFTER_WRITE_REQUIRED` driver metadata. Check these items to determine when to close a writer before exposing its output and when to reopen the dataset before reading back writes.

### Driver exclusion at open (3.13.0)

Prefix a name with `-` in the allowed-driver list of `GDALOpenEx()` to exclude that driver.

```c
const char *drivers[] = {"-GTiff", NULL};
GDALDatasetH ds = GDALOpenEx("image.tif", GDAL_OF_RASTER, drivers, NULL, NULL);
```

### Geometry field definition changes

In GDAL 3.6, use `OGRLayer::AlterGeomFieldDefn()` or `OGR_L_AlterGeomFieldDefn()` to change geometry field definitions. Check `GDAL_DMD_ALTER_GEOM_FIELD_DEFN_FLAGS` for the changes the driver advertises.

### Missing database and output plugins (3.11.1)

Opening a `PG:` dataset with `GDALOpenEx()` reports when the PostgreSQL driver plugin is missing. Output driver selection raises an error when it identifies an unavailable plugin, and `GDALVectorTranslate()` handles that error.

### Open options and shared dataset handles

GDAL 3.8 matches open options when looking up an `OF_SHARED` dataset. Opening the same path with different option lists can yield separate dataset instances.

### Raster driver identification with a single allowed format

GDAL 3.10 relaxes identification checks in drivers including netCDF, HDF5, BAG, and STACIT when the allowed driver list contains only that driver. For a valid netCDF dataset with an unusual extension, try `gdalinfo -if netCDF input.dat`.

### Reading compressed raster data directly

GDAL 3.7 provides `GetCompressionFormats()` to discover available compressed representations and `ReadCompressedData()` to retrieve an encoded raster region. Initial implementations include GeoTIFF, JPEG XL, VRT, and WebP.

### Renaming vector layers in place

GDAL 3.5 adds layer renaming to the GeoPackage, PostgreSQL, FileGDB, and Shapefile drivers. On a layer opened for update, call `layer.Rename("roads_2020")`.

### Rolling back vector schema changes

In GDAL 3.11, rolling back a transaction in the GeoPackage or SQLite driver restores the layer's in-memory field definitions along with the database schema. Inspect the layer definition after `ROLLBACK` to see the restored fields.

### Skipping empty blocks in the default raster copy

In GDAL 3.10, `GDALDriver::DefaultCreateCopy()` forwards `SKIP_HOLES=YES` to `GDALDatasetCopyWholeRaster()`. The copy can skip empty blocks in interleaved datasets as well.

### Unique vector fields

GDAL 3.2 adds uniqueness to OGR field definitions. Call `field.SetUnique(True)` before `layer.CreateField(field)` to request the constraint in a supporting driver such as GeoPackage or PostgreSQL.

### Updating selected feature fields

GDAL 3.7 adds `OGRLayer::UpdateFeature()` and `OGR_L_UpdateFeature()`, with initial support in Memory, GeoPackage, MongoDBv3, and PostgreSQL. Pass a feature with its existing FID and the indices to update, as in `layer->UpdateFeature(feature, 1, &fieldIndex, 0, nullptr, false)` for a single attribute.

### Upsert support by destination driver

For GDAL 3.6, `ogr2ogr -upsert` requires a destination with layer upsert support. GeoPackage, the Memory driver, Elasticsearch, and MongoDBv3 implement it in this release.

### Vector cursors stay at end of layer

From GDAL 3.2, sequential reads in GeoPackage, SQLite, PCIDSK, MSSQLSpatial, and MySQL stay at end of layer after `GetNextFeature()` returns null. Call `ResetReading()` explicitly to start another pass.

### Vector feature cursors after failed seeks (3.12.0)

After `OGRLayer::SetNextByIndex()` fails on an invalid index with `OGRERR_NON_EXISTING_FEATURE`, subsequent `GetNextFeature()` calls return null.

## Coordinate systems and transformations

### Auxiliary PROJ databases

GDAL 3.3 allows applications to register auxiliary PROJ databases. Pass a null-terminated list of database filenames to `OSRSetPROJAuxDbPaths()` when using CRS definitions stored in a separate database.

### Axis mapping in raster transformers

GDAL 3.11 lets `GDALCreateGenImgProjTransformer2()` set data-axis order independently for the source and destination. For example, `gdalwarp -t_srs EPSG:4326 -to DST_SRS_DATA_AXIS_TO_SRS_AXIS_MAPPING=2,1 input.tif output.tif` maps longitude to the first destination data axis.

### Axis-order checks for non-EPSG CRSs

In GDAL 3.10, `EPSGTreatsAsLatLong()` and `EPSGTreatsAsNorthingEasting()` also recognize the corresponding axis order for CRSs outside the EPSG authority. Use a separate authority check if the caller needs to distinguish EPSG definitions.

### Celestial bodies in CRS lookup

GDAL 3.12.0 exposes the celestial body of a CRS through `OSRGetCelestialBodyName()` and `OGRSpatialReference::GetCelestialBodyName()`. `OSRGetCRSInfoListFromDatabase()` also reports the body name for each returned CRS.

### Climate and Forecast CRS metadata

GDAL 3.9 adds `OGRSpatialReference::importFromCF1()` and `exportToCF1()` to convert between spatial references and Climate and Forecast grid-mapping metadata. Python exposes these as `ImportFromCF1()` and `ExportToCF1()`, with `ExportToCF1Units()` for the units.

### Closed polygon rings after polar reprojection (3.12.4)

`OGRGeometryFactory::transformWithOptions()` closes polygon rings created during polar reprojection, as required for compatibility with GEOS 3.15.

### Configuring the PROJ search path in process

Starting in GDAL 3.7, setting `PROJ_DATA` through GDAL also updates PROJ's search paths. For example, call `gdal.SetConfigOption("PROJ_DATA", "/opt/proj/share/proj")` before constructing spatial references.

### Content negotiation for CRS URLs

GDAL 3.8.2 removes the `Accept: application/x-ogcwkt` request header from `OGRSpatialReference::importFromUrl()`. Serve the CRS in the endpoint’s default response when using this API.

### Coordinate epochs in CRS strings

With PROJ 9.4 or newer, `SetFromUserInput()` accepts a CRS with an epoch suffix, for example `srs.SetFromUserInput("EPSG:7912@2010.0")`. GDAL 3.8 can detect point-motion operations with `OSRHasPointMotionOperation()` and use them in coordinate transformations.

### Coordinate epochs in transformations

GDAL 3.4 uses the CRS coordinate epoch when no time value is supplied in the coordinate tuple. Set the epoch with `SetCoordinateEpoch()` or specify it with options such as `gdalwarp -s_srs EPSG:7912 -s_coord_epoch 2010.0 -t_srs EPSG:4326 input.tif output.tif`.

### Coordinate epochs in WKT input

With PROJ 9.2 or newer, `OGRSpatialReference::importFromWkt()` in GDAL 3.7 understands the `COORDINATEMETADATA[...]` wrapper around a CRS and its coordinate epoch.

### Coordinate transformations with mislabeled ESRI codes (3.11.2)

Coordinate transformations can use a CRS whose ESRI code is recorded under the EPSG authority.

### Coordinate-operation selection policy

GDAL 3.1 accepts `OGR_CT_OP_SELECTION=PROJ`, `BEST_ACCURACY`, or `FIRST_MATCHING` to select the coordinate-operation policy. The default is `PROJ` when built with PROJ 6.3 or later.

### CRS codes passed to `importFromEPSG()` (3.10.1)

`OGRSpatialReference::importFromEPSG()` also tries the `ESRI` authority when the number looks like one of its codes and emits a warning if the fallback succeeds.

### Default axis mapping at object creation

Set `OSR_DEFAULT_AXIS_MAPPING_STRATEGY=TRADITIONAL_GIS_ORDER` before constructing spatial references to default to traditional GIS coordinate order. GDAL 3.6 evaluates the option for each new spatial reference object.

### Default RPC height from the source (3.11.0)

If neither `RPC_HEIGHT` nor `RPC_DEM` is supplied, `GDALCreateGenImgProjTransformer2()` uses `HEIGHT_DEFAULT` from the source RPC metadata as the default height. The DIMAP driver sets it from the Pleiades scene center height when available.

### Ellipsoidal height in WKT1

For applications requiring WKT1, such as LAS workflows, export a 3D geographic or projected CRS with `FORMAT=WKT1_GDAL` and `ALLOW_ELLIPSOIDAL_HEIGHT_AS_VERTICAL_CRS=YES`. GDAL 3.3 can encode the ellipsoidal height as the vertical part of a compound CRS with this option.

### EPSG-derived datum shifts

GDAL 3.1 adds `OSR_ADD_TOWGS84_ON_IMPORT_FROM_EPSG`, `OSR_ADD_TOWGS84_ON_EXPORT_TO_PROJ4`, and `OSR_ADD_TOWGS84_ON_EXPORT_TO_WKT1` to control when GDAL adds datum shifts. GeoTIFF omits EPSG-derived `TOWGS84` values by default. Set `GTIFF_WRITE_TOWGS84=YES` to allow those values on output.

### File and network access during CRS parsing

GDAL 3.4 adds an options overload to `OGRSpatialReference::SetFromUserInput()` that can disable file and network lookups. For example, pass `ALLOW_FILE_ACCESS=NO` in the option list when the input string should never be interpreted as a file path.

### Ground control point transformer options (3.12.2)

`METHOD=GCP_TPS` ignores `MAX_GCP_ORDER`. With `METHOD=GCP_POLYNOMIAL`, the transformer sanitizes negative `MAX_GCP_ORDER` values.

### Homography from ground control points

GDAL 3.11 can fit a projective transform to ground control points. Run `gdalwarp -to SRC_METHOD=GCP_HOMOGRAPHY image-with-gcps.tif rectified.tif` to select it.

### Homography GCP transforms on overviews (3.12.3)

The homography GCP transformer scales coordinates correctly when warping from an overview, fixing a regression introduced in 3.11.0.

### Invalid geotransforms from GCPs (3.10.2)

`GDALGCPsToGeoTransform()` returns `FALSE` when the computed geotransform is invalid. Check the return value before using the output coefficients.

### Invalid WKT in the Python SRS constructor

The GDAL 3.1 Python `osr.SpatialReference(wkt)` constructor raises on invalid WKT even when GDAL exceptions are disabled. Handle a constructor exception when accepting WKT from callers.

### Keeping a deprecated EPSG CRS

`gdalsrsinfo` in GDAL 3.4.2 and 3.5 reports when it substitutes a nondeprecated CRS. Pass `--config OSR_USE_NON_DEPRECATED NO` to work with the requested CRS code.

### Longitude normalization with geolocation arrays (3.12.0)

Set the transformer option `GEOLOC_NORMALIZE_LONGITUDE_MINUS_180_PLUS_180=YES` to force normalization to the −180° to +180° longitude range.

### Overriding the RPC elevation model CRS

GDAL 3.2 adds the `RPC_DEM_SRS` transformer option for a DEM with a missing or incorrect CRS. For example, run `gdalwarp -rpc -to RPC_DEM=dem.tif -to RPC_DEM_SRS=EPSG:4326 input.tif ortho.tif` when the DEM is known to use that CRS.

### Partial coordinate-transformation failures (3.11-migration)

The time-aware overload of `OGRCoordinateTransformation::Transform()` and `TransformWithErrorCodes()` return `FALSE` if any point fails, so check `pabSuccess[]` or `panErrorCodes[]` to identify individual outcomes. `GDALTransformerFunc` callbacks such as `GenImgProjTransformer` and `RPCTransformer` also return `FALSE` on partial failure.

### Preference for official CRS definitions in transformations

GDAL 3.4.1 adds `OGR_CT_PREFER_OFFICIAL_SRS_DEF` to control whether coordinate transformations prefer an official CRS definition. Call `gdal.SetConfigOption("OGR_CT_PREFER_OFFICIAL_SRS_DEF", "NO")` before constructing the transformation when it must use the supplied definition.

### PROJ database and GDAL data files

GDAL 3.0 requires PROJ 6.0 or later and removes its older EPSG and ESRI CRS resources, including `gcs.csv`, `pcs.csv`, and `esri_extra.wkt`. Update deployments that depend on the old GDAL files to supply the PROJ database.

### Projected CRS with ellipsoidal height

GDAL 3.6 accepts a definition such as `EPSG:3157+4617` with suitable PROJ support. The geographic CRS after the plus sign supplies the ellipsoidal height for the projected CRS.

### Reprojecting polar geometries to geographic coordinates (3.11.5)

Geometry reprojection from a polar CRS to a geographic CRS is corrected in the vector core and in `gdal vector reproject`.

### RPC validity footprint

GDAL 3.0 accepts a longitude and latitude polygon in the `RPC_FOOTPRINT` transformer option to limit the valid region of an RPC model. For example, pass `-to 'RPC_FOOTPRINT=POLYGON ((10 40, 11 40, 11 41, 10 41, 10 40))'` with `gdalwarp -rpc`.

### Switching the active CRS on an open vector layer

In GDAL 3.7, the OAPIF and WFS drivers implement `GetSupportedSRSList()` and `SetActiveSRS()`. Query the supported choices for a geometry field and pass one back, for example `layer->SetActiveSRS(0, &srs)` for the first geometry field.

### Tile matrix set CRS encodings

GDAL 3.7.2 adds support for OGC Tile Matrix Set v2. GDAL 3.10 also accepts CRS objects with `crs.uri` or `crs.wkt` in tile matrix set JSON.

### Two ground control points for a first-order transform

From GDAL 3.9.1, the first-order GCP transformer accepts a fit based on two ground control points. This applies when requesting order 1 explicitly.

### Vertical grids in PROJ string exports

With PROJ 7.2 or newer, GDAL 3.2's `OGRSpatialReference::exportToProj4()` can include `+geoidgrids=` when the vertical grid dependency can be represented in the exported string.

### WKT2 fallback for serialized reprojection

From GDAL 3.7.3, `GDALSerializeReprojectionTransformer()` writes `SourceCRS` or `TargetCRS` in WKT2 when the corresponding CRS cannot be represented in WKT1.

## Geometry and schema APIs

### Case-insensitive LIKE in legacy OGR SQL

Set `OGR_SQL_LIKE_AS_ILIKE=YES` in GDAL 3.1 to preserve case-insensitive matching in existing `LIKE` queries. Use `ILIKE` to request case-insensitive matching in an individual expression.

### Case-sensitive OGR SQL patterns

OGR SQL `LIKE` becomes case-sensitive in GDAL 3.1. A filter such as `name LIKE 'Main%'` selects `Main Street` and excludes `main street`.

### Compact Z and ZM WKT tokens

From GDAL 3.9.2, OGR accepts WKT point type tokens written as `PointZ` and `PointZM`, such as `ogr.CreateGeometryFromWkt("PointZM (1 2 3 4)")`.

### Concave hull API and GEOS version

GDAL 3.6 exposes `OGR_G_ConcaveHull()` in C and maps it to the SWIG bindings. The operation requires GEOS 3.11 or later.

### Constrained Delaunay triangulation

GDAL 3.12.0 adds `OGRGeometry::ConstrainedDelaunayTriangulation()` for triangulating polygonal geometry while preserving its boundary segments as constraints.

### Coordinate order in direct GeoJSON export

GDAL 3.3's `Geometry.ExportToJson()` uses the geometry's assigned CRS and axis mapping to order coordinates. A point stored in the authority axis order of EPSG:4326 can thus be emitted in longitude–latitude order.

### Enumerating geometry types in mixed layers

GDAL 3.6 adds `OGRLayer::GetGeometryTypes()` to inspect the geometry types present in a layer’s features. Use it when `GetGeomType()` reports `wkbUnknown` and the actual types matter to the caller.

### Fractional seconds in OGR date parsing (3.11.2)

`OGRParseDate()` parses a seconds value of `59.999999` as `59.999`, keeping it within the same minute.

### Geodesic length of open linestrings (3.10.2)

`GeodesicLength()` works on open linestrings again after a 3.10.0 regression that limited it to closed linestrings.

### Geometry validity and hulls (3.13.0)

Pass a `std::string*` to `OGRGeometry::IsValid()` to retrieve the invalidity reason, or use `OGR_G_GetInvalidityReason()` in C or its SWIG binding. `OGRGeometry::ConcaveHullByPolygons()` is also available in C and SWIG.

### Growing geometries with `OGR_G_SetPoint()` (3.13.2)

`OGR_G_SetPoint()` can grow a geometry when the index is at or beyond its current point count. Passing the current count appends a point.

### Leap seconds in date parsing (3.11.5)

`OGRParseDate()` accepts timestamps with a leap second, such as `2016-12-31T23:59:60Z`.

### Measured geometries exported to GEOS

From GDAL 3.8.0, `exportToGEOS()` preserves the M coordinate when built with GEOS 3.12 or later.

### Multipart output from structure-based geometry repair

Starting in GDAL 3.10, `geom.MakeValid(["METHOD=STRUCTURE"])` preserves the multipolygon type when the repair yields a single polygon from a multipolygon input.

### Multipart output when wrapping the dateline

In GDAL 3.10, `OGRGeometryFactory::transformWithOptions()` with `WRAPDATELINE=YES` returns a multipolygon for a multipolygon input, including when the result contains just one polygon.

### Multipolygons built from edges (3.11.5)

`OGRBuildPolygonFromEdges()` can return a `MULTIPOLYGON` when the edges form multiple polygons. Code consuming the result needs to handle both `POLYGON` and `MULTIPOLYGON`, including for geometries read from DXF `HATCH` entities.

### NULLs in OGR SQL filters

In GDAL 3.10, `NOT IN` and `NOT LIKE` propagate NULL, so a `WHERE` filter using either predicate excludes rows where the tested field is NULL. To preserve the previous selection, use `WHERE foo IS NULL OR foo NOT IN ('bar')` or `WHERE foo IS NULL OR foo NOT LIKE 'bar'`.

### Planar perimeter of polygons

In GDAL 3.10, `OGR_G_GetLength()` accepts surfaces. The returned perimeter includes both the exterior and interior rings.

### Prepared geometry in C and Python

GDAL 3.3 exposes prepared geometries in the C API and SWIG bindings. In Python, call `prepared = region.CreatePreparedGeometry()` once and reuse `prepared.Intersects(candidate)` for each geometry tested against the same region.

### Reversing points in OGR curves

GDAL 3.10.0 adds `OGRCurve::reversePoints()` and deprecates `OGRLinearRing::reverseWindingOrder()`. Call `reversePoints()` on the ring when migrating the older call.

### Sealed and driver-owned schema definitions

GDAL 3.9 adds `Seal()` and `Unseal()` to `OGRFeatureDefn`, `OGRFieldDefn`, and `OGRGeomFieldDefn`. Seal a definition after constructing it to guard it against further mutation.

In GDAL 3.9, GeoPackage, PostgreSQL, Shapefile, OpenFileGDB, MITAB, Memory, GeoJSON, JSONFG, TopoJSON, ESRIJSON, ODS, and XLSX seal their layer definitions. Use layer schema operations to change the layer, or make a separate definition if you need to call definition setters.

### SQL query logging callbacks

GDAL 3.7 adds a callback for observing SQL queries issued by a dataset. The callback contract is defined in [RFC 89](https://gdal.org/development/rfc/rfc89_sql_logging_callback.html).

### Strict and lax OGR time parsing

GDAL 3.8 restricts strict `OGRParseDate()` time parsing to `HH:MM:SS` with optional fractional seconds. GDAL 3.8.1 adds `OGRPARSEDATE_OPTION_LAX`, which the GeoPackage reader uses.

### Transforming coordinates in a WKB buffer

GDAL 3.10 adds `OGRWKBTransform()` to transform geometry coordinates in place in an existing WKB buffer. Use it when the input and output both need to stay serialized.

### UTF-8 matching in OGR SQL

GDAL 3.9 supports UTF-8 in OGR SQL `LIKE` and `ILIKE` on layers that advertise `OLCStringsAsUTF8`. For example, use `SELECT * FROM cities WHERE name ILIKE 'münch%'` on a layer with that capability.

### Vector coordinate precision in conversion

`ogr2ogr` propagates source coordinate precision by default and supports separate XY, Z, and M tolerances. For example, `ogr2ogr -xyRes 0.01 output.gpkg input.gpkg` sets XY resolution in the CRS units. Use `-unsetCoordPrecision` to suppress propagation.

### WKB larger than 2 GB in the C API

GDAL 3.3 adds `OGR_G_WkbSizeEx()` and `OGR_G_CreateFromWkbEx()` for working with WKB larger than 2 GB. Keep the byte count in a `size_t` from buffer sizing through import to avoid truncating it to an `int`.

## Raster data types and buffers

### Adding an existing buffer to a MEM raster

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

### Exact nodata matching for integer statistics (3.13.2)

On integer rasters, `ComputeRasterMinMax()` and `GetHistogram()` require an exact match to the band’s nodata value when deciding whether to exclude a sample as nodata.

### Float64 polygonization (3.12.1)

`GDALFPolygonize()` compares `Float64` pixels at their native precision. Adjacent values that differ only beyond `Float32` precision can form separate polygons.

### Floating-point raster statistics (3.12.1)

`ComputeStatistics()` uses double precision for the mean and standard deviation of `Float32` bands. It also corrects the standard deviation of `Float64` bands on the SSE2 and AVX2 paths.

### Georeferencing a buffer-backed MEM raster

GDAL 3.4 accepts a geotransform in a `MEM:::` dataset name. Add `,GEOTRANSFORM=100/10/0/200/0/-10` to the buffer description to specify the six coefficients in `GetGeoTransform()` order.

### Half-precision raster band types (3.11-migration)

GDAL drivers can expose bands with type `GDT_Float16` or `GDT_CFloat16`, so account for both when dispatching on a band's data type. If the caller cannot handle native scalar half precision, request a `GDT_Float32` buffer from `RasterIO()`.

### Histograms for constant non-Byte bands (3.11.4)

`GetDefaultHistogram()` handles non-Byte bands whose minimum and maximum are equal.

### JPEG2000 text box payloads (3.12.1)

The JPEG2000 writer omits the trailing NUL byte from label (`lbl `) and XML (`xml `) box payloads. Read these payloads using their box lengths.

### NaN conversion in `GDALCopyWords()` (3.13.1)

The SSE2 path converts floating-point NaN to zero when the destination type is Int8, Int16, or Int32, matching scalar conversion.

### New raster attribute table field types in C (3.12-migration)

`GDALRATGetTypeOfCol()` can now return `GFT_Boolean`, `GFT_DateTime`, or `GFT_WKBGeometry`. Update any dispatch on `GDALRATFieldType` to handle those values.

### Opening memory addresses as rasters

From 3.10 onward, opening a `MEM:::` dataset name with an in-process buffer address requires an opt-in. Set `GDAL_MEM_ENABLE_OPEN=YES` at build time or as a GDAL configuration option when the application supplies the buffer.

### Padded buffers for byte nodata masks (3.11.4)

Reads from a Byte band's nodata mask support buffers whose line spacing exceeds the requested buffer width. This restores behavior that regressed in 3.10.0.

### Python raster and geometry buffers

In GDAL 3.3, Python APIs including `ReadRaster()`, `VSIFReadL()`, and geometry WKB export return `bytearray`. Use `bytes(result)` if an immutable value is needed. Use `band.ReadRaster(buf_obj=buffer)` to read into an existing writable buffer.

### Raster band algebra (3.12.0)

The C, C++, and Python APIs support arithmetic and comparisons on raster bands. The C++ API provides `AsType()` for type conversion and functions such as `gdal::sqrt()`, `gdal::mean()`, and `gdal::IfThenElse()` for expressions.

### Raster extrema locations

GDAL 3.11 adds `GDALRasterComputeMinMaxLocation()` and `GDALRasterBand::ComputeMinMaxLocation()`. In Python, call `band.ComputeMinMaxLocation()` when you need the pixel locations of the extrema along with their values.

### Raster min/max error reporting

Starting in GDAL 3.6, check the `CPLErr` returned by `GDALComputeRasterMinMax()`. In Python, call `band.ComputeRasterMinMax(can_return_none=True)` to receive `None` on failure in place of the default `(nan, nan)` result when exceptions are disabled.

### Raster statistics honor mask bands

Starting in GDAL 3.7, `ComputeRasterMinMax()`, `ComputeStatistics()`, and `GetHistogram()` account for the raster mask band. Masked samples can change those results even for a band with no nodata value.

### Raster types and inter-band covariance (3.13.0)

`GDT_UInt8` names the existing unsigned eight-bit type and aliases `GDT_Byte`. To retrieve or calculate covariance across raster bands, use `GDALDataset::GetInterBandCovarianceMatrix()` or `ComputeInterBandCovarianceMatrix()`, also exposed through C and Python.

### RasterIO and VRT resampling in the buffer type (3.13-migration)

Resampling now operates in the output buffer type by default, so a non-nearest `RasterIO()` read of a Byte band into a Float32 buffer can return fractional values. To disable buffer-type resampling, pass an initialized `GDALRasterIOExtraArg` with `bOperateInBufType` set to `false`.

```cpp
GDALRasterIOExtraArg args;
INIT_RASTERIO_EXTRA_ARG(args);
args.bOperateInBufType = false;
```

### Rasterizing into typed and strided buffers

GDAL 3.0 lets `GDALRasterizeLayersBuf()` burn into buffers of any GDAL raster data type with explicit pixel and line spacing. For a padded UInt16 buffer, pass `GDT_UInt16`, a two-byte pixel stride, and the actual row stride in bytes.

### Reading spectral band metadata

GDAL 3.10 standardizes `CENTRAL_WAVELENGTH_UM` and `FWHM_UM` in the band-level `IMAGERY` metadata domain. For example, use `band.GetMetadataItem("CENTRAL_WAVELENGTH_UM", "IMAGERY")` in Python to read the central wavelength in micrometers.

### Resampling bands with NaN nodata (3.12.4)

Bilinear, cubic, cubic spline, and Lanczos resampling handle NaN pixels as nodata when the source band declares NaN as its nodata value.

### RPC coordinates in reduced-resolution rasters

GDAL 3.9.3 corrects a half-pixel shift when rescaling RPC metadata in `gdal_translate` and overview datasets.

### Virtual raster attribute tables from multidimensional arrays

GDAL 3.9 adds `GDALCreateRasterAttributeTableFromMDArrays()` to expose several multidimensional arrays together as a virtual raster attribute table.
