# Bindings, Build, and Packaging

Source annotations identify the supplied guidance; product versions stated in the text retain their original scope.

- [Python bindings and utilities](#python-bindings-and-utilities)
- [C#, Java and Perl bindings](#c-java-and-perl-bindings)
- [Packaging and source distribution](#packaging-and-source-distribution)
- [Build configuration and dependencies](#build-configuration-and-dependencies)

## Python bindings and utilities

### Binary fields in Python

*Source: `gdal-3.12.1-past-releases-part-002`.*

In GDAL 3.8, pass bytes directly to `SetField()` for a binary field or call `SetFieldBinary()` explicitly, for example `feature.SetFieldBinary("payload", b"\x00\xff")`.

### Boolean NumPy raster inputs

*Source: `3.12.0`.*

GDAL recognizes NumPy boolean arrays when mapping NumPy types to GDAL types and writes them without promoting them to `Float64`.

### Building GDAL 3.9 Python bindings

*Source: `gdal-3.10.3-past-releases-part-001`.*

GDAL 3.9 declares NumPy as a Python build dependency in `pyproject.toml`, with `numpy>=2.0.0rc1` for Python 3.9 and newer, and requires setuptools 67.0 or newer. Include these dependencies when preparing an offline build environment.

### Building Python bindings without NumPy

*Source: `3.11.0`.*

Set `GDAL_PYTHON_BINDINGS_WITHOUT_NUMPY=YES` to build the Python bindings without NumPy support. The setting accepts `YES`, `1`, `ON`, or `TRUE` to enable it and `NO`, `0`, `OFF`, or `FALSE` to disable it.

### Choosing color-relief lookup in Python

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 adds `colorSelection` to `gdal.DEMProcessing()`. For nearest-entry matching, call `gdal.DEMProcessing("color.tif", "dem.tif", "color-relief", colorFilename="colors.txt", colorSelection="nearest_color_entry")`. Use `"exact_color_entry"` to match only exact values.

### CMake builds without Python bindings

*Source: `3.13.2`.*

Configuring with `-DBUILD_PYTHON_BINDINGS=OFF` skips CMake's Python package discovery.

### Copying one raster band through Python

*Source: `gdal-3.12.0-past-releases-part-001`.*

In GDAL 3.12.0, Python's `Driver.CreateCopy()` accepts a band as its source. For an open dataset `ds` with at least two bands, use `gdal.GetDriverByName("GTiff").CreateCopy("band2.tif", ds.GetRasterBand(2))` to copy its second band.

### Dataset lifetimes in Python

*Source: `gdal-3.11.1-past-releases-part-001`.*

In GDAL 3.8, `gdal.Dataset` and `ogr.DataSource` can be used as context managers, as in `with gdal.Open("image.tif") as ds:`. Use dataset-owned bands, layers, masks, and overviews within the block because their references are invalidated when the dataset closes.

### Dictionary transformer options in Python warps

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.9.3 fixes dictionary handling for `gdal.Warp()`'s `transformerOptions` argument. For example, use `gdal.Warp("out.tif", "in.tif", dstSRS="EPSG:3857", transformerOptions={"SRC_METHOD": "GEOTRANSFORM"})`.

### DLL discovery for Python on Windows

*Source: `gdal-3.11.2-past-releases-part-002`.*

On Windows with Python 3.8 or later, the GDAL 3.5 bindings register the first directory containing a matching `gdal*.dll` or `libgdal*.dll` through `os.add_dll_directory()`. Put the directory for the intended build first among GDAL DLL locations on `PATH`.

### Empty group and array listings in Python

*Source: `gdal-3.12.0-past-releases-part-001`.*

From GDAL 3.8.0, `gdal.Group.GetGroupNames()` and `GetMDArrayNames()` return an empty list when there are no matching groups or arrays, so the results can be iterated directly.

### Escaping byte strings in Python

*Source: `gdal-3.11.1-past-releases-part-002`.*

In GDAL 3.4, `gdal.EscapeString()` returns a `bytearray` for `bytes` input so escaping can preserve non-ASCII bytes. Use `bytes(gdal.EscapeString(data, scheme))` when the result must be immutable.

### Failed statistics calls in Python

*Source: `gdal-3.11.4-past-releases-part-001`.*

In GDAL 3.10, Python's `Band.GetStatistics()` and `Band.ComputeStatistics()` return `None` on error when exceptions are disabled. Check for `None` before unpacking the statistics.

### Feature definition lifetime in SWIG bindings

*Source: `3.12.1`.*

`Feature.GetDefnRef()` takes a counted reference to the returned definition, so the definition can stay alive after the feature is released.

### Fractional windows in Python raster reads

*Source: `gdal-3.11.2-past-releases-part-003`.*

From GDAL 3.2, `Dataset.ReadRaster()` and `Dataset.ReadAsArray()` accept floating-point window coordinates. Use `ds.ReadAsArray(xoff=0.5, yoff=0.25, xsize=64, ysize=64)` for a subpixel-shifted read.

### Free-threaded Python builds

*Source: `3.12.1`.*

The Python bindings support free-threaded builds of Python 3.13 and later.

### Generating Python wrappers without building GDAL

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.6.1 adds the CMake target `python_generated_files`. With the Python bindings configured, run `cmake --build build --target python_generated_files` to generate their wrapper sources without building the library.

### Input open options in Python translation

*Source: `3.13.1`.*

Pass source open options as `-oo` entries in the option list for `gdal.VectorTranslate()`.

```python
from osgeo import gdal

def translate(dst, src, open_option):
    return gdal.VectorTranslate(dst, src, options=["-oo", open_option])
```

### Installing Python bindings on Debian

*Source: `3.10.2`.*

The Python bindings' install target works on Debian with a Python version supplied outside the distribution.

### Integer types in Python VRT pixel functions

*Source: `gdal-3.11.5-past-releases-part-001`.*

From GDAL 3.8.5, a VRT derived band can use `Int8`, `Int64`, or `UInt64` with a Python pixel function.

### Invalid WKT in the Python SRS constructor

*Source: `gdal-3.10.2-past-releases-part-003`.*

The GDAL 3.1 Python `osr.SpatialReference(wkt)` constructor raises on invalid WKT even when GDAL exceptions are disabled. Handle a constructor exception when accepting WKT from callers.

### JSON multidimensional attributes in Python

*Source: `gdal-3.11.0-past-releases-part-002`.*

Starting in GDAL 3.4, `Read()` returns a Python dictionary for a JSON-typed attribute. On a writable JSON attribute, pass a dictionary directly, for example `attr.Write({"units": "m"})`.

### NumPy data types in raster creation

*Source: `gdal-3.12.0-past-releases-part-001`.*

In GDAL 3.11.0, Python's `Driver.Create()` accepts a NumPy type for the raster band data type. With `numpy` imported as `np`, use `gdal.GetDriverByName("MEM").Create("", 32, 32, 1, np.float32)`.

### Open-ended range domains in Python

*Source: `3.11.1`.*

`ogr.CreateRangeFieldDomain()` and `ogr.CreateRangeFieldDomainDateTime()` accept `None` for a missing bound. `AddFieldDomain()` reports errors through the bindings and can raise an exception when exceptions are enabled.

### Prepared geometry in C and Python

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.3 exposes prepared geometries in the C API and SWIG bindings. In Python, call `prepared = region.CreatePreparedGeometry()` once and reuse `prepared.Intersects(candidate)` for each geometry tested against the same region.

### Progress callbacks for Python algorithm functions

*Source: `3.12.1`.*

Pass a callback with `progress=` to a generated `gdal.alg` function.

```python
from osgeo import gdal

gdal.alg.raster.convert(
    input="in.tif", output="out.tif", progress=gdal.TermProgress_nocb
)
```

### Python access to VSI files

*Source: `3.11.0`.*

Use `osgeo.gdal.VSIFile` to access a GDAL virtual file from Python. Import `osgeo.gdal_fsspec` to register the VSI filesystem handlers with fsspec.

### Python algorithm functions

*Source: `3.12.0`.*

The Python bindings generate the `gdal.alg` module from the algorithm registry. Call commands by their group and name using keyword arguments.

```python
from osgeo import gdal

gdal.alg.raster.convert(input="in.tif", output="out.tif")
```

### Python bindings with SWIG 4.5.0dev

*Source: `3.13.2`.*

The Python bindings build with SWIG 4.5.0dev following the removal of its `PyInt_*` compatibility layer.

### Python cache-size configuration

*Source: `3.13.0`.*

`gdal.config_option()` and `gdal.config_options()` apply `GDAL_CACHEMAX` through `gdal.SetCacheMax()`. They reject that setting when `thread_local=True`.

### Python color interpretation in translation and tile indexes

*Source: `3.10.1`.*

`gdal.Translate()` accepts `colorInterpretation` to assign output band roles. Handling of the corresponding argument to `gdal.TileIndex()` is also corrected.

```python
gdal.Translate("output.tif", "rgb.tif", colorInterpretation=["red", "green", "blue"])
```

### Python extension install RPATH

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.6 honors `CMAKE_INSTALL_RPATH` for the Python bindings when the path is absolute. For example, configure with `-DCMAKE_INSTALL_RPATH=/opt/gdal/lib` when the extensions must find an installed GDAL library there.

### Python footprint options for multiband rasters

*Source: `gdal-3.11.2-past-releases-part-001`.*

`gdal.Footprint()` accepts `combineBands` from GDAL 3.8.1 and `minRingArea` from 3.8.2. For example, use `gdal.Footprint("footprint.gpkg", "image.tif", combineBands="intersection", minRingArea=10)` to keep the shared valid area and filter small rings.

### Python geometry string formatting

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.6.1 makes `str(geometry)` emit ISO WKT, including its dimension markers. Call `geometry.ExportToWkt()` explicitly if a caller expects the older WKT representation.

### Python layer iteration resets the cursor

*Source: `gdal-3.10.2-past-releases-part-003`.*

Starting a Python feature iterator in GDAL 3.1 calls `ResetReading()` on the layer. If a loop must continue from the current cursor position, use `GetNextFeature()` directly.

### Python packaging with setuptools 77 or later

*Source: `3.13.2`.*

When built with setuptools 77 or later, the Python package declares Python 3.9 as its minimum supported version.

### Python raster and feature arguments

*Source: `3.13.0`.*

`Dataset.AdviseRead()` and `Band.AdviseRead()` accept keyword arguments, and the dataset method queries all bands by default. `Feature.SetField()` accepts NumPy values, and `gdal.alg` functions accept aliases and hidden aliases for their arguments.

### Python raster and geometry buffers

*Source: `gdal-3.10.2-past-releases-part-002`.*

In GDAL 3.3, Python APIs including `ReadRaster()`, `VSIFReadL()`, and geometry WKB export return `bytearray`. Use `bytes(result)` if an immutable value is needed. Use `band.ReadRaster(buf_obj=buffer)` to read into an existing writable buffer.

### Python raster block iteration

*Source: `3.12.0`.*

Use `Band.BlockWindows()` to iterate a band's block windows. The corresponding C++ iterator is `GDALRasterBand::IterateWindows()`.

### Python raster mask resampling

*Source: `3.11.0`.*

`Dataset.ReadAsMaskedArray()` reads raster values with a mask, and `mask_resample_alg` lets Python callers select a separate resampler for the mask.

### Python vector class migration

*Source: `gdal-3.10.2-past-releases-part-001`.*

In 3.10, `ogr.DataSource` is a synonym for `gdal.Dataset`, and the separate `ogr.Driver` class is removed. Use `gdal.Driver` in driver type checks.

### Python warning filters on import

*Source: `gdal-3.13.0-past-releases-part-001`.*

Starting in GDAL 3.10.0, importing the Python bindings preserves the application's existing warning filters.

### Read-only NumPy arrays as datasets

*Source: `gdal-3.10.2-past-releases-part-003`.*

In GDAL 3.1, `gdal_array.OpenArray()` uses the NumPy array's writable flag to determine update access. Provide a writable array if GDAL needs to write pixels through the dataset.

### Removal of the ogr2ogr Python sample

*Source: `gdal-3.13.0-past-releases-part-002`.*

GDAL 3.9 removes the `ogr2ogr.py` Python sample. Use `gdal.VectorTranslate("output.gpkg", "input.shp")` from Python code that previously relied on the sample.

### Reusable Python utility samples

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.3 introduces the `gdal-utils` package and moves scripts such as `gcps2vec.py` and `gdalchksum.py` into `osgeo_utils.samples`. For example, invoke the relocated checksum sample with `python -m osgeo_utils.samples.gdalchksum input.tif`.

### Shared exception policy in Python

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.7 shares exception settings across `gdal`, `ogr`, and `osr` and issues a `FutureWarning` when the setting is left implicit. Call `gdal.UseExceptions()` or `gdal.DontUseExceptions()` to select the policy, or use `gdal.ExceptionMgr()` to enable exceptions for a scoped operation.

### SWIG for building Python bindings

*Source: `gdal-3.11.0-past-releases-part-001`.*

Starting in GDAL 3.7, the source distribution omits the generated Python binding files. Install SWIG before building the bindings from source.

### Writing Arrow data from Python

*Source: `gdal-3.10.2-past-releases-part-001`.*

An `ogr.Layer` implements `__arrow_c_stream__()` and can be consumed directly by Arrow-aware code. With a compatible destination schema, `destination_layer.WriteArrow(source_layer)` writes from a layer or another object that exposes `__arrow_c_stream__` or `__arrow_c_array__`.

### Writing broadcast NumPy arrays

*Source: `3.11.4`.*

Python's `Dataset.WriteArray()` and `Band.WriteArray()` support zero-stride NumPy arrays, such as a view produced by `np.broadcast_to()`.

### Writing scalar strings in Python

*Source: `gdal-3.12.2-past-releases-part-001`.*

In GDAL 3.9.2, pass a one-element list to write a scalar string into a writable, zero-dimensional `MDArray`, as in `array.Write(["station A"])`.

### Writing vector drivers in Python

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.1 adds support for implementing vector drivers in Python under RFC 76. A Python driver can expose a vector source to GDAL applications through the driver interface.

## C#, Java and Perl bindings

### C# build target

*Source: `gdal-3.13.0-past-releases-part-002`.*

The GDAL 3.6.1 C# bindings default to .NET 6.

### C# builds with CMake 3.31

*Source: `3.10.1`.*

The C# bindings can be configured and built with CMake 3.31.

### Closing a Java dataset obtained from a band

*Source: `3.11.4`.*

`Band.GetDataset().Close()` avoids the double free present in earlier releases.

### Java bindings on headless systems

*Source: `gdal-3.13.3-download-part-001`.*

GDAL 3.9.3 removes the Java bindings' dependency on AWT.

### Java native library installation directory

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.8 changes the default installation directory for the Java JNI shared library. To retain a package's expected location, pass `-DGDAL_JAVA_JNI_INSTALL_DIR=lib/jni` when configuring the build.

### Perl binding migration

*Source: `migration-guide`.*

GDAL 3.3 deprecates the bundled Perl bindings and recommends migrating to `Geo::GDAL::FFI`.

### Reading a memory file from Java

*Source: `3.10.1`.*

`org.gdal.gdal.GetMemFileBuffer(String filename)` returns a `byte[]` for a file in `/vsimem/`. For a file already written there, call `org.gdal.gdal.gdal.GetMemFileBuffer("/vsimem/output.tif")`.

### Removal of the Java MDB driver

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.5 removes the Java-based MDB driver for Microsoft Access databases. Use the ODBC driver for Access tables, with a current MDBTools library on non-Windows systems.

### UTF-8 strings in C# bindings

*Source: `gdal-3.12.4-past-releases-part-001`.*

GDAL 3.12.0 marshals native strings as UTF-8 in the C# bindings. The `FieldDefn` constructor and `GetName()` handle UTF-8 field names.

## Packaging and source distribution

### Conda-forge driver packages

*Source: `download`.*

`gdal` supplies the Python bindings and Python utilities and pulls in `libgdal-core`, which supplies the shared library, C++ utilities, and built-in drivers. The `libgdal` metapackage adds the optional driver packages except `libgdal-arrow-parquet`, which must be requested separately for GeoArrow IPC and GeoParquet support.

Plugins can also be installed individually. The core split and the FITS, GRIB, HDF4, HDF5, JP2OpenJPEG, KEA, netCDF, PDF, PostgreSQL, TileDB, and XLS packages are available from GDAL 3.9.1. AVIF and HEIF plugins are available from 3.10.0. Use `libgdal-pg` for PostgreSQL/PostGIS vector data and `libgdal-postgisraster` for PostGIS raster data.

```sh
conda install -c conda-forge gdal libgdal-arrow-parquet
```

### Detached signatures for past source releases

*Source: `past-releases`.*

The past-release index links matching `.tar.gz.sig` files for the listed 3.12 and 3.13 source tarballs, starting with 3.12.0. Use the signature for the exact tarball version when verifying a pinned source download. [Past releases](https://gdal.org/en/stable/download_past.html#past-releases)

### Driver registration order in plugin installations

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.5 installs `lib/gdalplugins/drivers.ini` to define driver registration order. Include it when packaging the plugins so registration order is deterministic.

### GRASS drivers in a separate package

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.5 moves the GDAL and OGR GRASS drivers out of the main source tree. Build or install them from the separate GRASS driver package when upgrading a deployment that opens GRASS data. [gdal-grass](https://github.com/OSGeo/gdal-grass)

### Legacy source tarball paths

*Source: `past-releases`.*

For source builds pinned to older GDAL releases, the index uses `download.osgeo.org/gdal/<version>/` for releases such as 3.0.0 and 2.4.4. It uses `download.osgeo.org/gdal/old_releases/` for the listed tarballs from 1.9.2 and earlier. [Past releases](https://gdal.org/en/stable/download_past.html#past-releases)

### MapML template source path

*Source: `3.10.2`.*

Packaging scripts that copy `template_tiles.mapml` from the source tree should use `gcore/data/template_tiles.mapml`. The template previously lived in `swig/python/data`.

### Nightly Conda builds

*Source: `download`.*

Install GDAL master from the `gdal-master` channel with dependencies from `conda-forge`. Request optional drivers as `gdal-master::libgdal-<driver>`. Consecutive nightlies can share a version such as `3.12.99`, so check installed builds with `conda list gdal` and reinstall the affected packages from `gdal-master` if needed to refresh them.

```sh
conda install -c gdal-master -c conda-forge gdal-master::gdal
```

### Plugin installation directory

*Source: `gdal-3.11.4-past-releases-part-001`.*

From GDAL 3.8, query the configured driver plugin directory with `gdal-config --plugindir`.

### Published container builds

*Source: `download`.*

The upstream `ghcr.io/osgeo/gdal` registry publishes both nightly master builds and tagged releases. The source tree's `docker/` directory documents the available image configurations. [Image configurations](https://github.com/OSGeo/gdal/tree/master/docker)

### Retracted source releases

*Source: `past-releases`.*

GDAL officially retracted 3.6.0 and named 3.6.1 as its replacement. The index also marks 1.7.0 as retracted and lists 1.7.1 as the first available 1.7.x source tarball. [Past releases](https://gdal.org/en/stable/download_past.html#past-releases)

### Source archive signing key

*Source: `download`.*

The GDAL 3.13.3 source archive has a detached signature, `gdal-3.13.3.tar.gz.sig`. Verify it with the published release key whose fingerprint is `7B13 0E95 5B44 D87C CE27 65F0 DBD8 1FF5 2EC2 A42A`. [Release archive and public key](https://gdal.org/en/stable/download.html#current-release)

### Spack netCDF support

*Source: `download`.*

The default Spack build has a reduced driver set. Enable the netCDF driver with the `+netcdf` variant.

```sh
spack install gdal +netcdf
```

### Upstream maintenance window

*Source: `download`.*

Upstream issues bugfix releases roughly every two months for the branch that shipped the latest release. While the next minor version is in development, its predecessor remains the maintained release branch until the new version ships.

### vcpkg features and Android builds

*Source: `download`.*

The GDAL port accepts `poppler` and `netcdf` as optional features. From a bootstrapped vcpkg checkout, use `./vcpkg search gdal --featurepackages` to list features. For Android ARM64, set `ANDROID_NDK_HOME` to the NDK directory and select the `arm64-android` triplet.

```sh
export ANDROID_NDK_HOME=/path/to/android-ndk
./vcpkg install 'gdal[poppler,netcdf]:arm64-android'
```

## Build configuration and dependencies

### Arrow and Parquet build dependencies

*Source: `gdal-3.11.1-past-releases-part-002`.*

In GDAL 3.5, the read/write Arrow IPC and Parquet vector drivers are available through CMake builds with the Arrow C++ libraries. GDAL 3.6 adds `libarrow_dataset` as an optional dependency for its Parquet driver.

### Automatic selection of language bindings at build time

*Source: `gdal-3.11.2-past-releases-part-002`.*

In GDAL 3.7, CMake defaults for `BUILD_JAVA_BINDINGS`, `BUILD_CSHARP_BINDINGS`, and `BUILD_PYTHON_BINDINGS` depend on available dependencies. Set an option explicitly, such as `-DBUILD_PYTHON_BINDINGS=ON`, to make missing requirements a configuration error.

### Build compatibility

*Source: `3.11.1`.*

The Python bindings build on Windows with setuptools 80.0, LIBERTIFF builds with GCC 12, and GDAL builds on OpenBSD with libc++ 19.1.7.

*Source: `3.12.2`.*

Arrow and Parquet build with libarrow 23.0 when using precompiled headers. The PDF driver builds with Poppler 26.01.0, and LIBKML builds with Boost 1.90 and Clang 21 in C++23 mode.

### Building GDAL documentation with CMake

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.10 adds the `html`, `man`, `latexpdf`, `doxygen`, `doxygen_check_warnings`, and `clean_doc` targets. Restore the `doc/` subdirectory if the source tree omits it, then run a target such as `cmake --build build --target man`.

### Building with Poppler 25.02.00

*Source: `3.10.2`.*

GDAL can build its PDF driver against Poppler 25.02.00.

### Building without the algorithm commands

*Source: `3.12.0`.*

Set `-DGDAL_ENABLE_ALGORITHMS=OFF` to disable the algorithms provided under the `gdal` command.

### Building without the Linux filesystem header

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7 can be configured on Linux without `linux/fs.h` by passing `-DACCEPT_MISSING_LINUX_FS_HEADER=ON` to CMake.

### Builds with algorithms disabled

*Source: `gdal-3.12.4-past-releases-part-001`.*

GDAL 3.12.4 fixes a build failure with `-DGDAL_ENABLE_ALGORITHMS=OFF`.

### Builds with HDF5 2.1 headers

*Source: `3.12.4`.*

The HDF5 driver builds with libhdf5 2.1 headers that redefine `_POSIX_C_SOURCE`.

### C++ module scanning in CMake builds

*Source: `3.10.2`.*

The GDAL CMake build sets `CMAKE_CXX_SCAN_FOR_MODULES=0` to disable automatic C++ module dependency scanning.

### CMake 4.4 builds

*Source: `3.13.2`.*

GDAL supports builds with CMake 4.4.

### CMake pinning to a minor release

*Source: `3.11-migration`.*

Use a version range in `find_package()` to limit builds to a specific GDAL minor release. This range accepts 3.11 patch releases.

```cmake
find_package(GDAL 3.11...<3.12 CONFIG REQUIRED)
```

### CMake settings for optional drivers

*Source: `gdal-3.12.0-past-releases-part-001`.*

In GDAL 3.12.0, enabling `GDAL_BUILD_OPTIONAL_DRIVERS` or `OGR_BUILD_OPTIONAL_DRIVERS` for the first time clears the corresponding per-driver `GDAL_ENABLE_DRIVER_*` or `OGR_ENABLE_DRIVER_*` settings.

### CMake support for additional Apple platforms

*Source: `gdal-3.12.4-past-releases-part-001`.*

GDAL 3.8.5 adds CMake build support for visionOS, tvOS, and watchOS.

### Deferred driver plugins

*Source: `gdal-3.10.2-past-releases-part-001`.*

GDAL 3.9 can register a driver for later plugin loading with CMake variables such as `OGR_REGISTER_DRIVER_PARQUET_FOR_LATER_PLUGIN`. Rebuild in-tree deferred plugins compiled against 3.9.0 before deploying them with 3.9.1, which changes their ABI.

### Embedded GDAL resources

*Source: `3.11.0`.*

Configure with `-DEMBED_RESOURCE_FILES=ON` to embed resource files in libgdal. Add `-DUSE_ONLY_EMBEDDED_RESOURCE_FILES=ON` to use the embedded copies exclusively.

### GDAL’s transition to CMake builds

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.5 introduces CMake and deprecates the autoconf and NMake build paths. GDAL 3.6 removes those build paths, making CMake the sole in-tree build system.

### Generating configure from a Git checkout

*Source: `gdal-3.12.1-past-releases-part-003`.*

For a Unix build from a GDAL 3.4 Git checkout, run `autogen.sh` before invoking `configure`. The checkout omits the generated script, and regeneration requires Autoconf 2.69 or newer.

### HDF5 builds without a thread-safe library

*Source: `gdal-3.10.2-past-releases-part-001`.*

Configure GDAL with `-DGDAL_ENABLE_HDF5_GLOBAL_LOCK=ON` to serialize HDF5 calls when the linked HDF5 library lacks thread safety.

### HFA, Derived, MapInfo, OGR VRT, and KML in minimal builds

*Source: `migration-guide`.*

In GDAL 3.10, builds with `GDAL_BUILD_OPTIONAL_DRIVERS=OFF` can retain HFA and Derived by passing `-DGDAL_ENABLE_DRIVER_HFA=ON` and `-DGDAL_ENABLE_DRIVER_DERIVED=ON` to CMake. Builds with `OGR_BUILD_OPTIONAL_DRIVERS=OFF` can retain MapInfo, OGR VRT, and KML with `-DOGR_ENABLE_DRIVER_TAB=ON`, `-DOGR_ENABLE_DRIVER_VRT=ON`, and `-DOGR_ENABLE_DRIVER_KML=ON`.

### Including half-precision utilities in C++

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.11.1 stops including `cpl_float.h` from `gdal_priv.h`. Add `#include <cpl_float.h>` in translation units that use the half-precision utilities from that header.

### JP2Grok build requirement

*Source: `3.13.1`.*

Building the JP2Grok driver requires Grok 20.3.2 or newer.

*Source: `3.13.2`.*

Building the JP2Grok driver now requires `libjp2grok` 20.3.5 or later.

### Library upgrade and headers

*Source: `3.13.0`.*

The GDAL shared library major version changes. Installed headers now include `gdal_mem.h` for the `MEMCreate()` C API, `gdal_thread_pool.h`, and `ogr_refcountedptr.h` for `OGRFeatureDefnRefCountedPtr` and `OGRSpatialReferenceRefCountedPtr`.

### MongoDB C++ driver compatibility

*Source: `3.11.4`.*

GDAL's MongoDB driver can build with `mongo-cpp-driver` 4 and later.

### Optional libavif version check

*Source: `3.11.4`.*

The GDAL build has an option to skip the libavif version check.

### Parallel HDF5 builds

*Source: `3.12.3`.*

GDAL can build against a parallel build of the HDF5 library.

### PDF backend build versions

*Source: `gdal-3.12.0-past-releases-part-001`.*

The GDAL 3.12.0 PDF driver builds with PoDoFo 1.0. Its PDFium backend targets revision 7391.

### PDF builds with PDFium

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.11 updates the PDFium backend to PDFium 7047 and requires the matching PDFium build for GDAL 3.11. [PDFium build for GDAL 3.11](https://github.com/rouault/pdfium_build_gdal_3_11)

### PDF builds with Poppler 26.02.0

*Source: `3.12.3`.*

The PDF driver builds against Poppler 26.02.0.

### PDF builds with Poppler 26.04.00

*Source: `3.12.4`.*

The PDF driver builds against Poppler 26.04.00.

### PDF builds with Poppler 26.06.00

*Source: `3.13.1`.*

The PDF driver builds against Poppler 26.06.00.

### PDF builds with Poppler 26.08dev

*Source: `3.13.2`.*

The PDF driver builds against Poppler 26.08dev.

### Poppler 25.10 builds

*Source: `3.11.5`.*

The PDF driver builds with Poppler 25.10 and continues to support earlier compatible versions.

### Precompiled headers in CMake builds

*Source: `gdal-3.11.4-past-releases-part-001`.*

GDAL 3.11 leaves precompiled headers disabled by default. Enable them with `cmake -S . -B build -DUSE_PRECOMPILED_HEADERS=ON`.

### PROJ database and GDAL data files

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.0 requires PROJ 6.0 or later and removes its older EPSG and ESRI CRS resources, including `gcs.csv`, `pcs.csv`, and `esri_extra.wkt`. Update deployments that depend on the old GDAL files to supply the PROJ database.

### Public C++ headers for dataset APIs

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.12.0 installs `gdal_raster_cpp.h`, `gdal_vector_cpp.h`, and `gdal_multidim_cpp.h` as public C++ headers for the corresponding APIs. The algorithm API also has separate `gdalalgorithm_c.h` and `gdalalgorithm_cpp.h` headers.

### Relative install RPATH

*Source: `3.13.0`.*

With `GDAL_SET_INSTALL_RELATIVE_RPATH` enabled, GDAL sets the `INSTALL_RPATH` property on its shared-library and executable targets. This option no longer sets the global CMake variable `CMAKE_INSTALL_RPATH`.

### Standalone driver builds

*Source: `gdal-3.10.2-past-releases-part-001`.*

GDAL 3.10 supports configuring the MrSID, JP2KAK, OCI, Arrow, Parquet, JP2OpenJPEG, TileDB, ECW, and GeoRaster drivers with `-DSTANDALONE=ON`.

### Static Expat and curl builds

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.7.1 adds CMake hints for locating static Expat and curl libraries. Configure with `cmake -S . -B build -DEXPAT_USE_STATIC_LIBS=ON -DCURL_USE_STATIC_LIBS=ON` to request both.

### Static zlib in CMake builds

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.6.3 adds the `ZLIB_IS_STATIC` build option. Configure with `cmake -S . -B build -DZLIB_IS_STATIC=ON` when building against static zlib.

### Top-level commands in static builds

*Source: `gdal-3.12.2-past-releases-part-001`.*

GDAL 3.12.2 fixes top-level `gdal` command registration in static builds.

### Windows builds with `WIN32_LEAN_AND_MEAN`

*Source: `3.10.3`.*

GDAL can be built with the `WIN32_LEAN_AND_MEAN` preprocessor macro defined.
