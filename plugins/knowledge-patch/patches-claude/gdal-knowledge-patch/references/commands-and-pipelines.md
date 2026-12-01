# Commands, algorithms, and pipelines

## Contents

- [Command migration and output conventions](#command-migration-and-output-conventions)
- [Pipelines and algorithm APIs](#pipelines-and-algorithm-apis)
- [Inspection and validation](#inspection-and-validation)
- [Raster calculations and editing](#raster-calculations-and-editing)
- [Raster conversion and reprojection](#raster-conversion-and-reprojection)
- [Raster mosaics, indexes, and overviews](#raster-mosaics-indexes-and-overviews)
- [Tiling and terrain analysis](#tiling-and-terrain-analysis)
- [Vector conversion and processing](#vector-conversion-and-processing)
- [Multidimensional commands](#multidimensional-commands)

## Command migration and output conventions

### Append to a new dataset (3.13.0)

The unified CLI's `--append` creates the destination dataset if it is missing, so the same command can handle the first and subsequent inputs.

### Bash completion for suffixless scripts (3.12.2)

The GDAL Bash completion script also handles Python utilities installed under command names without the `.py` suffix.

### Dataset and layer creation option warnings (3.13.1)

Dataset and layer creation warn when an option is unknown at the supplied scope but is recognized at the other scope. The warning identifies when an option belongs in `-dsco` or `-lco`.

### Dataset argument order in gdalmanage

GDAL 3.11.1 corrects the order in which `gdalmanage copy` and `gdalmanage rename` interpret their dataset arguments. Pass the existing dataset first, as in `gdalmanage copy source.tif copy.tif`.

### Default output format for inspections (3.12-migration)

`gdal raster info`, `gdal vector info`, and `gdal vsi list` default to text when called from the CLI and to JSON when called through the API. Scripts that parse JSON should request it explicitly.

```sh
gdal raster info --format=json input.tif
```

### Geometry commands move under `gdal vector` (3.12-migration)

Call `buffer`, `explode-collections`, `make-valid`, `segmentize`, `simplify`, and `swap-xy` directly under `gdal vector`. Their old `gdal vector geom` paths still work in 3.12 and are removed in 3.13. Replace `gdal vector geom set-type` with `gdal vector set-geom-type`.

### Progress on standard output (3.12-migration)

The `gdal` CLI writes progress bars to standard output by default. Pass `--quiet` or `-q` when a script needs output without the progress bar.

### Shell completion (3.11.1)

`gdal-bash-completion` supports Zsh, and Bash completion takes GDAL configuration options into account.

### Standard output and option values in the CLI (3.12.0)

The CLI automatically enables quiet mode when writing to `/vsistdout/`. For options that expose their possible values, query with `?`, as in `gdal raster reproject '--resampling=?'` or `gdal vector info data.gpkg '--layer=?'`.

### Unified CLI input and output argument names (3.13-migration)

Several unified `gdal` arguments changed from the `--src`/`--dst` naming pattern to `--input`/`--output`. The command-line tools and the C, C++, and Python APIs still accept the old names.

## Pipelines and algorithm APIs

### Added raster pipeline steps (3.12.0)

A raster pipeline can start with `mosaic` or `stack` and use `fill-nodata`, `proximity`, `sieve`, `viewshed`, or `overview add` as steps. `tile` can end a raster pipeline, and `info` can end a raster or vector pipeline.

### Algorithm argument introspection (3.12.0)

The C and SWIG APIs expose typed argument defaults through `GDALAlgorithmArgGetDefaultAs*` accessors, including list defaults. Use `IsHiddenForAPI()` in place of `IsOnlyForCLI()` in C++ and pass `suggestionAllowed=true` to `GDALAlgorithm::GetArg()` when suggestions are wanted.

### Algorithm argument validation (3.11.1)

GDAL algorithms reject malformed list arguments and reject NaN for arguments with a specified valid range.

### Algorithm cancellation errors (3.11.1)

An interrupted progress callback during `GDALAlgorithm::Run()` emits `CE_Failure`. Error handlers can detect cancellation through the usual GDAL failure reporting.

### Algorithm lifecycle and argument metadata (3.13.0)

Call `GDALAlgorithm::Run()` at most once per instance. C API consumers can query pipeline availability with `GDALAlgorithmArgIsAvailableInPipelineStep()` and dependencies with `GDALAlgorithmGetArgDependencies()`, `GDALAlgorithmArgGetDirectDependencies()`, and `GDALAlgorithmArgGetMutualDependencyGroup()`.

### Clipping across raster and vector pipeline steps (3.13.1)

Use `--like _PIPE_` to take the clipping template from the previous step and `--input` to name the dataset to clip. This works with a vector template for a raster input and with a raster template for a vector input.

```sh
gdal pipeline read boundary.gpkg '!' clip --input image.tif --like _PIPE_ '!' write clipped.tif
```

### Driver commands and the algorithm API (3.11.0)

Use `gdal driver <driver_name>` to access driver-specific commands. The command framework is also available through C, C++, and Python APIs, and GDAL installs `gdalalgorithm.h` and `gdal_algorithm.schema.json`.

### Explicit GDALG reads and update mode (3.11.1)

GDAL algorithms can open a `.gdalg.json` input with `GDALG` explicitly selected as its input format. The GDALG driver opens datasets read-only and rejects update mode.

### External pipeline steps (3.13.0)

Use an `external` step in `gdal pipeline` to run a command outside GDAL.

### Filtering OSM data in pipelines (3.13.2)

A pipeline can read an OSM or PBF source, run an intermediate operation, then filter the result before writing.

### GDALG vector pipelines (3.11.0)

The GDALG (GDAL Streamed Algorithm Format) driver opens a virtual vector dataset by replaying a compatible `gdal` command line and streams the resulting features to the reader.

### Help for a pipeline step (3.11.1)

In raster and vector pipelines, `--help` shows help for the last step. For example, `gdal raster pipeline read input.tif ! reproject --help` shows the reproject step's options.

### Help in mixed pipelines (3.12.4)

In a `gdal pipeline` that combines raster and vector steps, step help follows the command family of the step being queried.

### Mixed and nested pipelines (3.12.0)

`gdal pipeline` can combine raster and vector steps, nest pipelines, and use `tee` to run a branch while the main pipeline continues. An existing pipeline can be run with added or overridden parameters.

### Named materialization in pipelines (3.13.1)

When you give `materialize` a named output, the step infers its format from the filename. A downstream step such as `tile` can consume that result directly.

```sh
gdal pipeline read source.tif '!' materialize --output intermediate.tif '!' tile tiles
```

### Nested inputs for raster calculations (3.12.1)

`gdal raster calc` accepts a nested pipeline as a raster input, so it can calculate directly on the result of earlier processing steps.

### Nested inputs for raster stack and mosaic (3.13.2)

`gdal raster stack` and `gdal raster mosaic` accept nested pipeline results as input datasets.

### Nested pipelines in raster-or-vector steps (3.13.1)

A step with both raster and vector variants, such as `clip`, can accept a nested pipeline as input.

### Nested pipelines with multiple inputs (3.12.4)

Nested pipelines work with steps that can take multiple input datasets, such as `gdal vector concat`.

### Option aliases in pipeline replay (3.13.1)

A replay substitution keyed by the long option name also matches a pipeline argument supplied in its short form.

### Output layer names in pipelines (3.12.3)

The raster `contour` and `polygonize` steps and the vector `select` step accept `--output-layer` in a pipeline.

```sh
gdal pipeline read labels.tif '!' polygonize --output-layer=regions '!' write regions.gpkg
```

### Pipeline input position (3.13.0)

Place `_` in a step's input list to use the previous step's dataset in that position. This lets a step consume the previous result as its second or later input.

### Progress callbacks for Python algorithm functions (3.12.1)

Pass a callback with `progress=` to a generated `gdal.alg` function.

```python
from osgeo import gdal

gdal.alg.raster.convert(
    input="in.tif", output="out.tif", progress=gdal.TermProgress_nocb
)
```

### Python algorithm functions (3.12.0)

The Python bindings generate the `gdal.alg` module from the algorithm registry. Call commands by their group and name using keyword arguments.

```python
from osgeo import gdal

gdal.alg.raster.convert(input="in.tif", output="out.tif")
```

### Raster creation and update in pipelines (3.13.0)

`gdal raster create` and `gdal raster update` can run in pipelines. Pass the template as the named `--like` option to `raster create`, which copies its tiling when possible. For `raster update`, use `--input` in place of the removed `--dataset` alias.

### Raster editing after an anonymous VRT (3.12.4)

`gdal raster edit` can follow a pipeline step that returns an anonymous VRT, so that intermediate dataset can be edited in the pipeline.

### Raster pipeline inputs supplied separately (3.12.1)

The `gdal raster compare`, `info`, and `tile` pipeline steps work when a caller supplies the input dataset separately from the pipeline string.

### Serialization of unpacked list arguments (3.11.2)

`GDALAlgorithmArg::Serialize()` serializes list arguments correctly when they are configured with `SetPackedValuesAllowed(false)`.

### SQL after selecting a pipeline input layer (3.12.4)

`gdal vector pipeline read --layer` forwards a subsequent SQL step to the source dataset's `ExecuteSQL()` implementation.

```sh
gdal vector pipeline read input.shp --layer input ! sql --sql 'SELECT * FROM input' ! write output.gpkg
```

### Standard output from a pipeline tile step (3.13.1)

A `tile` step in `gdal raster pipeline` suppresses the output filename on standard output.

### Tiling after COG materialization (3.13.2)

A `tile` step can consume the result of `materialize --format COG` without an intermediate output filename.

```sh
gdal raster pipeline read input.tif '!' materialize --format COG '!' tile tiles
```

### Vector algorithm output (3.13.0)

Vector algorithms propagate dataset-level field domains, relationships, and metadata. In pipelines, `vector edit` accepts `--output-layer`, `raster as-features` accepts `--layer-name`, and `vector select --output-layer` requires a single matched layer. Use `gdal vector pipeline --no-create-empty-layers` to omit empty output layers.

### VRT inputs from nested read pipelines (3.13.2)

When a nested pipeline used as input to a `read` step produces a VRT, GDAL uses that dataset directly. The bracketed pipeline expression no longer causes a file to be created under that name.

## Inspection and validation

### Band and extent fields in gdalinfo JSON (3.11.1)

In `gdalinfo -json`, an integer nodata value on an integer band is emitted as a JSON integer, and a band's raster attribute table is under `bands[].rat`. Images without georeferencing omit extent fields such as `wgs84Extent`.

### Dataset checks and validation (3.13.0)

The unified CLI adds `gdal dataset check`, `gdal driver cog validate`, and `gdal driver gpkg validate`. Use `gdal dataset identify --detailed` for detailed identification results, which can also be written to a writable vector format.

### Fetching one feature as JSON with ogrinfo

In GDAL 3.13, `ogrinfo` supports `-fid` in JSON feature output. Use `ogrinfo -json -features -fid 42 parcels.gpkg parcels` to inspect one feature by ID.

### Hiding nodata and mask information in raster reports

GDAL 3.10 adds `gdalinfo -nonodata -nomask input.tif` to omit nodata and mask details from the report without editing the dataset.

### Inspecting archive contents with gdalinfo

GDAL 3.12.0 can show archive contents when a `/vsirar/` or `/vsi7z/` path names just the archive. For example, run `gdalinfo /vsi7z/images.7z`.

### Inspecting private vector layers

GDAL 3.4 adds `GDALDataset::IsLayerPrivate()` to identify private layers by index. Use `ogrinfo -oo LIST_ALL_TABLES=YES data.gdb` to include internal tables in OpenFileGDB. The ODBC and PGeo drivers also accept `LIST_ALL_TABLES`.

### JSON driver listings

In GDAL 3.10, `gdalinfo --formats -json` and `ogrinfo --formats -json` produce machine-readable driver lists without opening a dataset.

### JSON schemas for `gdalinfo` and `ogrinfo` (3.12.4)

The bundled JSON schemas for `gdalinfo` and `ogrinfo` can be used to validate their JSON output without the schema validation errors in earlier releases.

### Multidimensional info exit status (3.11.4)

`gdal mdim info` exits with status `0` on success, so scripts can use its exit status to detect failures.

### Nonfinite numbers in gdalinfo JSON

Starting with GDAL 3.2, `gdalinfo -json` emits NaN and infinity as JSON strings. Consumers of numeric metadata need to handle these string values.

### Selecting what to inspect in JPEG 2000 files

In GDAL 3.6, `GDALGetJPEG2000Structure()` accepts `JP2_BOXES`, `CODESTREAM_MARKERS`, `STOP_AT_SOD`, and `ALLOW_GET_FILE_SIZE`. Pass `STOP_AT_SOD=YES` in the option list to stop parsing the codestream at the start-of-data marker.

### SQL and other arguments read from files (3.11.2)

`ogrinfo`, `ogr2ogr`, and `gdal vector sql` accept up to 10 MB in an argument supplied via `@filename`. For example, run `ogrinfo input.gpkg -sql @query.sql` to read a SQL statement from a file.

### SQL failures in ogrinfo

From GDAL 3.7.2, `ogrinfo` exits with a nonzero status when its `-sql` statement fails.

### STAC metadata in `gdalinfo -json` (3.12.1)

The transform in the `stac` object follows STAC coefficient order. For floating-point rasters with nodata, the first band's value is reported at `stac["raster:bands"][0]["nodata"]`.

### Streaming `gdalinfo` output (3.10.1)

`gdalinfo` again streams its report to standard output, so a pipeline can consume the report while the command is running.

### Vector geometry support in format reports

In GDAL 3.13.0, use `gdal --format GPKG` to see which curve, Z, and measured (M) geometries the format driver advertises.

### Vector inspection (3.13.0)

Use `gdal vector info --fid=<id>` to select a feature by ID. For text output, `gdal raster info` and `gdal vector info` support `--crs-format=AUTO|WKT2|PROJJSON`, with `AUTO` emitting a short CRS form when possible.

## Raster calculations and editing

### Assigning a rotated raster geotransform

GDAL 3.1 adds `gdal_edit.py -a_ulurll` to assign georeferencing from the upper-left, upper-right, and lower-left corners. For example, run `gdal_edit.py -a_ulurll 0 100 100 120 20 0 image.tif`.

### Assigning an affine geotransform at translation time

GDAL 3.8 adds `gdal_translate -a_gt` to assign all six geotransform coefficients, including rotation. For example, run `gdal_translate -a_gt 500000 10 2 4600000 1 -10 input.tif output.tif`.

### Choosing a subdataset through a VRT URL

GDAL 3.9.0 accepts `sd` to select a subdataset by number and `sd_name` to select one by name. For example, `gdalinfo 'vrt://climate.nc?sd=2'` inspects the second subdataset.

### Choosing color-relief lookup in Python

GDAL 3.2 adds `colorSelection` to `gdal.DEMProcessing()`. For nearest-entry matching, call `gdal.DEMProcessing("color.tif", "dem.tif", "color-relief", colorFilename="colors.txt", colorSelection="nearest_color_entry")`. Use `"exact_color_entry"` to match only exact values.

### Clipping by pixel window (3.12.0)

`gdal raster clip --window` accepts the starting column and row followed by width and height in pixels.

```sh
gdal raster clip --window=10,20,256,256 input.tif chip.tif
```

### Commas and required inputs in raster calculations (3.11.1)

`gdal raster calc` requires input datasets and accepts commas inside a single formula argument, such as `'--calc=sum(A,B)'`.

```sh
gdal raster calc -i A=a.tif -i B=b.tif '--calc=sum(A,B)' -o sum.tif
```

### Copying one raster band through Python

In GDAL 3.12.0, Python's `Driver.CreateCopy()` accepts a band as its source. For an open dataset `ds` with at least two bands, use `gdal.GetDriverByName("GTiff").CreateCopy("band2.tif", ds.GetRasterBand(2))` to copy its second band.

### Creation options for rgb2pct output

In GDAL 3.11, `rgb2pct.py` accepts output format creation options. For example, run `rgb2pct.py --creation-option COMPRESS=LZW input.tif indexed.tif` to write a compressed paletted GeoTIFF.

### Cropping through a VRT URL

GDAL 3.8 lets `vrt://` URLs specify source and projected windows, resampling, and output resolution. Use `gdalinfo 'vrt://scene.tif?srcwin=0,0,512,512'` to open a 512 by 512 window on a sufficiently large raster.

### Default output range for raster scaling

In GDAL 3.8, `gdal_translate -scale` changes the default destination maximum from `255.999` to `255`. Pass explicit destination bounds when reproducing an older scaling result, for example `gdal_translate -scale 0 1000 0 255.999 input.tif output.tif`.

### Editing a raster's coordinate epoch

In GDAL 3.9.0, run `gdal_edit.py -a_coord_epoch 2020.0 survey.tif` to set the coordinate epoch on the raster's existing CRS.

### Extra input fields in coordinate queries

`gdallocationinfo` and `gdaltransform` preserve trailing text from input lines and accept `-E` to echo the input coordinates and `-field_sep` to set the output separator. For example, `printf '10 20 station-a\n' | gdallocationinfo -valonly -E -field_sep , raster.tif` keeps the label with the query result.

### Formula validation for deferred raster calculations

GDAL 3.12.0 validates `gdal raster calc` formulas when producing VRT, GDALG, or streamed output. Invalid formulas can be detected when building the calculation, before a consumer reads its pixels.

### Fractional windows in Python raster reads

From GDAL 3.2, `Dataset.ReadRaster()` and `Dataset.ReadAsArray()` accept floating-point window coordinates. Use `ds.ReadAsArray(xoff=0.5, yoff=0.25, xsize=64, ysize=64)` for a subpixel-shifted read.

### GMT color tables (3.13.1)

`gdal raster color-map` accepts current GMT `.cpt` color table files.

### Ground control points from a raster template

In GDAL 3.9.0, `gdal_create -if reference.tif new.tif` copies ground control points from the template into the new raster.

### Interpolated point queries

GDAL 3.10 adds a resampling switch to `gdallocationinfo`. For example, run `gdallocationinfo -r bilinear -valonly dem.tif 120.5 75.5` to interpolate at a fractional pixel and line.

### Multiple multidimensional conversion arguments (3.12.1)

`gdal mdim convert` accepts multiple values for each of `--group`, `--subset`, and `--scale-axes` in a single conversion.

### Nearest-neighbor nodata filling

GDAL 3.9 adds nearest-neighbor interpolation to `GDALFillNodata()`. For example, use `gdal.FillNodata(band, None, 10, 0, options=["INTERPOLATION=NEAREST"])` to fill gaps in a categorical band without creating intermediate class values.

### Nodata filtering in `gdal raster as-features` (3.12.4)

`gdal raster as-features --skip-nodata` preserves features for valid pixels that the option could previously omit.

### Nodata in point queries (3.11.2)

`gdallocationinfo` handles band nodata values again after a regression in 3.10.0.

### Normalized differences in raster VRTs

In GDAL 3.8, set `<PixelFunctionType>norm_diff</PixelFunctionType>` on a derived VRT band with two sources to compute `(first - second) / (first + second)`.

### Output nodata in gdal_calc.py

GDAL 3.7.1 accepts numeric values or `none` for `--NoDataValue`. With `--hideNoData`, an unspecified output nodata value defaults to `none`.

### Output type for expanded color tables

Starting in GDAL 3.9, `gdal_translate -expand rgb` and `-expand rgba` default to `Byte` when the color table fits and no output type is given. Use `-ot` to specify another type.

### Pixel functions for raster mosaics (3.12.0)

Pass `--pixel-function` to combine overlapping source pixels and `--pixel-function-arg` to supply function arguments. Use `--absolute-path` with `gdal raster mosaic` or `gdal raster stack` to write absolute source paths.

```sh
gdal raster mosaic --pixel-function=mean a.tif b.tif mean.vrt
```

### Projected crop windows

Starting in GDAL 3.11, `gdal_translate -projwin` transforms the entire requested extent when it converts the window into the source CRS. With nearest-neighbor resampling it expands the window to include partially intersected source pixels, so an existing crop can produce more rows or columns after an upgrade.

### Python raster block iteration (3.12.0)

Use `Band.BlockWindows()` to iterate a band's block windows. The corresponding C++ iterator is `GDALRasterBand::IterateWindows()`.

### Raster band metadata and palettes (3.13.0)

`gdal raster edit` accepts `--color-interpretation`, `--scale`, and `--offset`. Use `--color-map` to set a band color table or `--unset-color-table` to remove it. `gdal raster rgb-to-palette` accepts `--output-nodata`, `--no-dither`, and `--bit-depth`.

### Raster blending operators (3.13.0)

`gdal raster blend` supports `multiply`, `screen`, `overlay`, `hard-light`, `darken`, `lighten`, `color-dodge`, and `color-burn`.

### Raster calculation dialects (3.12.0)

`gdal raster calc` handles nodata and adds `--flatten`. Use `--dialect=builtin` to compute one band from all bands of a single input, or select `--dialect=muparser` for muparser expressions.

### Raster calculation input names

GDAL 3.12.0 requires each named input to `gdal raster calc` to have a distinct, valid identifier for use in formulas.

```sh
gdal raster calc -i nir=nir.tif -i red=red.tif '--calc=nir-red' -o difference.tif
```

### Raster calculations without geotransforms (3.12.3)

`gdal raster calc` accepts source rasters that have no geotransform.

### Raster enhancement output

GDAL 3.11 installs `gdalenhance` as a documented utility. In GDAL 3.12, it rejects VRT output and omits the input statistics from the result.

### Raster lookup by geolocation

GDAL 3.11.0 adds `GDALDataset::GeolocationToPixelLine()` to resolve georeferenced coordinates to raster positions. Use `GDALRasterBand::InterpolateAtGeolocation()` when the desired result is the interpolated band value at the location.

### Raster metadata in a named domain

GDAL 3.9 adds `-dmo` to set metadata in a named domain during translation. For example, run `gdal_translate -dmo IMAGERY:SENSOR=example input.tif output.tif` to set `SENSOR` in the `IMAGERY` domain.

### Raster zonal statistics (3.12.0)

Use `gdal raster zonal-stats` to summarize raster cell values by zone. Use `gdal raster as-features` when you need raster pixels as vector features for subsequent vector processing.

### Removing a raster metadata domain

In GDAL 3.12.0, run `gdal raster edit --unset-metadata-domain=IMD scene.tif` to remove the entire `IMD` metadata domain from a writable raster.

### Resizing with a target pixel size

GDAL 3.12.0 adds `--resolution` to `gdal raster resize`. For a raster in a metre-based CRS, `gdal raster resize --resolution=10,10 scene.tif resized.tif` requests ten-metre pixels.

### Resolution for target-aligned mosaics (3.12.2)

`gdal raster mosaic --target-aligned-pixels` requires an explicit `--resolution`.

```sh
gdal raster mosaic --target-aligned-pixels --resolution=10,10 a.tif b.tif mosaic.vrt
```

### Sampling rasters at vector positions (3.13.0)

`gdal raster pixel-info` accepts `--position-dataset`, `--layer`, `--include-field`, and `--output` to sample at vector positions and carry selected attributes into the output. Use `--promote-pixel-value-to-z` to put the sampled value in the output geometry's Z coordinate. This command can also run in a pipeline.

### Scaling and typing rasters through VRT URLs

GDAL 3.7 adds translation options to the `vrt://` query string, including `ot`, `scale`, `exponent`, `a_scale`, and `a_offset`. For example, `gdalinfo 'vrt://image.tif?ot=Float32&a_scale=0.1'` exposes a Float32 raster with band scale metadata of 0.1.

### Selecting bands with a VRT URL

GDAL 3.1 introduces the `vrt://` band selector. Run `gdalinfo 'vrt://scene.tif?bands=3,2,1'` to open an on-the-fly VRT with the bands in that order.

### Selecting raster bands by role (3.13.0)

`gdal raster select --band` accepts color interpretations such as `red`, `alpha`, and `nir`. Add `--exclude` to keep the bands outside that selection.

```sh
gdal raster select --band=alpha --exclude rgba.tif rgb.tif
```

### Setting raster ground control points

GDAL 3.12 adds `--gcp` to `gdal raster edit`. For example, run `gdal raster edit --gcp=0,0,500000,4500000 image.tif` to assign a control point to an existing raster.

### Standalone raster edit open options (3.12.3)

In standalone mode, `gdal raster edit` accepts `--oo` for its input dataset, as in `gdal raster edit --oo=NUM_THREADS=2 --crs=EPSG:4326 input.tif`.

### Transposing rasters through a VRT URL

GDAL 3.12.0 adds the `transpose` query option to `vrt://` URLs. Use `gdal_translate 'vrt://image.tif?transpose=true' transposed.tif` to swap rows and columns.

### UTF-16 color maps

In GDAL 3.13.0, `gdal raster color-map` detects UTF-16 text color maps, so those files can be passed directly to the command.

### Validating deferred raster reclassification

In GDAL 3.12.0, `gdal raster reclassify` validates the mapping when creating VRT or GDALG output. Invalid mappings fail during output creation.

### Wildcard inputs to gdal_calc.py

GDAL 3.5 expands filename wildcards into a three-dimensional NumPy array for an input letter. Quote the pattern so the program receives it, for example `gdal_calc.py -A 'scene-*.tif' --calc='numpy.mean(A,axis=0)' --outfile=mean.tif` to average aligned rasters across files.

### Zonal statistics output (3.13.0)

`gdal raster zonal-stats` accepts `--output-layer` and `--include-geom`. Set `--include-field=ALL` or `--include-field=NONE` to control which zone attributes are carried into the result.

### Zones outside the raster (3.12.1)

`gdal raster zonal-stats` can process a zone layer containing polygons entirely outside the raster extent without an extent error for those polygons.

## Raster conversion and reprojection

### Additive rasterization of overlapping parts

From GDAL 3.7.3, the `MERGE_ALG=ADD` rasterization mode burns a pixel only once for a given geometry, even when multiple parts of that geometry cover it. With `gdal_rasterize -add`, separate features can still contribute to the same pixel.

### Band scale and offset in warps

GDAL 3.3 carries source band scale and offset metadata into `gdalwarp` output, preserving the calibration associated with the raster samples.

### Band units in vertical shifts (3.13.1)

When warping between two 3D CRSs with a vertical shift, `gdalwarp` skips copying the source raster band's unit type to the output band.

### Blank borders on explicitly bounded aligned warps

Starting in GDAL 3.8.4, `gdalwarp` skips blank-edge detection when `-tap` and `-te` are both given. This keeps blank edge rows and columns within the requested, aligned extent.

### Chunk boundaries in sum resampling

GDAL 3.12.1 corrects chunk-boundary artifacts in `gdalwarp -r sum`. Recompute affected outputs when using sum resampling to aggregate quantities across pixels.

### Clipping beyond the source raster

In GDAL 3.12.0, `gdal raster clip --allow-bbox-outside-source --bbox=2,49,3,50 input.tif clipped.tif` allows the requested bounding box to extend outside the source without an outside-window warning.

### Converting vector timestamps to a target timezone

GDAL 3.7 adds `ogr2ogr -dateTimeTo` to convert date-time attributes during translation. For example, use `ogr2ogr -dateTimeTo UTC utc.gpkg observations.gpkg` to normalize timestamps.

### Coordinate operation selection (3.11.0)

For `gdalwarp`, pass `-to ALLOW_BALLPARK=NO` to disallow PROJ ballpark operations and use `-to ONLY_BEST=YES` to require the best operation. `ogr2ogr` accepts these settings through `-ct_opt` and supports `-ct_opt WARN_ABOUT_DIFFERENT_COORD_OP=NO` to suppress its warning when it uses different operations within a dataset.

### Cutline grid alignment

In GDAL 3.0, `gdalwarp -crop_to_cutline` with `-tr` stops rounding the cutline extent to the source grid. Combining these options with `-wo CUTLINE_ALL_TOUCHED=TRUE` implies `-tap`, aligning the result to the target grid even for cutlines smaller than one pixel.

### Decimal dimensions in `gdal_rasterize -ts` (3.10.2)

`gdal_rasterize -ts` accepts width and height arguments written as doubles.

```sh
gdal_rasterize -l parcels -burn 1 -ts 512.0 256.0 parcels.gpkg output.tif
```

### Default output type for rasterizing 64-bit attributes

From GDAL 3.9.2, `gdal_rasterize -a` defaults to an `Int64` raster only when the burn field is `Int64` and the output driver supports that type.

### Dictionary transformer options in Python warps

GDAL 3.9.3 fixes dictionary handling for `gdal.Warp()`'s `transformerOptions` argument. For example, use `gdal.Warp("out.tif", "in.tif", dstSRS="EPSG:3857", transformerOptions={"SRC_METHOD": "GEOTRANSFORM"})`.

### Direct reprojection to COG (3.11.2)

`gdalwarp -of COG` can reproject directly to a Cloud Optimized GeoTIFF again after a regression in 3.11.0.

```sh
gdalwarp -t_srs EPSG:3857 -of COG input.tif output.tif
```

### Exclusions during average warping

Use `EXCLUDED_VALUES` to omit a pixel value or multiband tuple from the average and `NODATA_VALUES_PCT_THRESHOLD` to control when nodata or transparent source pixels yield a nodata result. For example, run `gdalwarp -r average -tr 30 30 -wo 'EXCLUDED_VALUES=(0,0,0)' -wo NODATA_VALUES_PCT_THRESHOLD=50 rgb.tif coarse.tif` on a three-band source.

### Explicit source metadata domains

GTiff, COG, VRT, PNG, and JPEG support `COPY_SRC_MDD=AUTO/YES/NO` and `SRC_MDD` when translating rasters. For example, `gdal_translate -co SRC_MDD=IMAGERY input.tif output.tif` selects the source's `IMAGERY` metadata domain.

### Geographic warps with a shifted world extent

GDAL 3.7.2 preserves world-spanning bounds outside the −180° to 180° longitude range during geographic-to-geographic warps. A global raster using 0° to 360° longitudes can retain that extent.

### Geolocation arrays supplied to a warp

GDAL 3.6 accepts raster filenames in `SRC_GEOLOC_ARRAY` and `DST_GEOLOC_ARRAY` transformer options. For example, use `gdalwarp -to SRC_GEOLOC_ARRAY=coordinates.tif -t_srs EPSG:4326 input.tif output.tif` to supply the source coordinate arrays separately.

### Integer values in mode-resampled warps

GDAL 3.12.0 preserves original values when `gdalwarp -r mode` resamples signed or unsigned 32-bit and 64-bit integers. Mode resampling also accounts for NaN input values.

### Lossless rasterization of Int64 fields

GDAL 3.5 can burn an Int64 attribute into an Int64 raster without losing precision for values above the exact integer range of Float64. Request that type explicitly with `gdal_rasterize -l parcels -a parcel_id -ot Int64 -tr 10 10 parcels.gpkg ids.tif`.

### Matching a reference raster during reprojection

GDAL 3.13 adds `--like` to `gdal raster reproject` so a reference raster can define the target grid. Run `gdal raster reproject --like reference.tif input.tif aligned.tif`.

### Multiband nodata after band selection

GDAL 3.12.0 drops the dataset-level `NODATA_VALUES` metadata item when `gdal_translate` selects a subset of bands or changes their order. Code that relies on tuple-based nodata should check the output metadata after a band selection.

### Multiband warp nodata and alpha

GDAL 3.4 defaults to `UNIFIED_SRC_NODATA=PARTIAL` when nodata comes from the source bands. Each band is masked independently and an all-nodata pixel also becomes transparent in a destination alpha band. Set `-wo UNIFIED_SRC_NODATA=NO` to reproduce the earlier per-band behavior.

### Negative nodata arguments

GDAL 3.9.2 restores negative first values for `gdalwarp -srcnodata/-dstnodata` and `gdalbuildvrt -srcnodata/-vrtnodata`. It also restores `-inf` as an explicit nodata value in commands such as `gdal_translate -ot Float32 -a_nodata -inf input.tif output.tif`.

### Nodata when translating to a different type (3.11.0)

`gdal_translate` copies source nodata only if the output data type can represent that value exactly. Check the output metadata when converting to a narrower type.

### Overview selection during resampling

GDAL 3.9 changes how raster reads select an overview when resampling with a method other than nearest neighbour. Use `GDAL_OVERVIEW_OVERSAMPLING_THRESHOLD` to control how coarse an overview GDAL can select relative to the requested resolution.

### Rasterization dimensions (3.13.0)

Set either output dimension to zero to have rasterization derive that dimension from the other dimension and the input extent. In `gdal vector rasterize`, `--tap` requires `--resolution`.

### Reprojected tile index extents (3.12.3)

`gdaltindex` uses `GDALWarp` to compute tile extents when reprojecting them into the index CRS.

### Restored Esri WKT output (3.12.3)

`gdalinfo -wkt_format WKT1_ESRI input.tif` works again for reporting a raster's CRS in Esri WKT.

### SQL files in gdal_rasterize

GDAL 3.7 lets `gdal_rasterize` read a query from a file. For example, run `gdal_rasterize -sql @query.sql -burn 1 -tr 10 10 parcels.gpkg mask.tif` to rasterize the features returned by that query.

### Target bounds in a different CRS (3.11.1)

When `gdalwarp` receives both `-te` and `-te_srs`, it uses `OGRCoordinateTransformation::TransformBounds()` to compute the bounds in the target CRS. This accounts for transformed edges when reprojection curves them.

### Target CRS from a COG tiling scheme

In GDAL 3.8.1, `gdalwarp -of COG` can take the target CRS from `TILING_SCHEME`. For example, `gdalwarp -of COG -co TILING_SCHEME=GoogleMapsCompatible input.tif tiles.tif` uses the scheme’s Web Mercator CRS.

### Temporary files for cloud warp output

When `gdalwarp` writes through a driver's `CreateCopy()` method, GDAL 3.11.1 uses a temporary path for the intermediate dataset. With the default temporary directory, the intermediate stays local even when the output is on `/vsis3/`.

### Warnings for unknown warp options

GDAL 3.11 warns about unknown warp and transformer option names. In `gdalwarp` this applies to settings passed through `-wo` and `-to`.

### Warp destination initialization (3.13.0)

`gdalwarp` now fails for `INIT_DEST=NO_DATA` when no destination nodata value is set. The warp option `RESET_DEST_PIXELS=YES` clears the entire existing output to destination nodata or zero and is supported by `gdalwarp` and `gdal raster reproject`.

```sh
gdalwarp -wo RESET_DEST_PIXELS=YES input.tif existing.tif
```

### Warp memory units

In 3.10, `gdalwarp -wm` accepts memory units. For example, run `gdalwarp -wm 1G -t_srs EPSG:3857 input.tif output.tif`.

### Warp resolution with explicit target bounds

When `gdalwarp -te` sets the output extent, GDAL 3.9 determines the target resolution independently of the source extent. Specify `-tr` as well when the output pixel size must be exact.

### Warp resolution without reprojection

From GDAL 3.7, `gdalwarp` preserves input resolution by default when no reprojection is involved. To retain the earlier square-pixel behavior, run `gdalwarp -tr square input.tif output.tif`.

### Warping directly to BAG

The GDAL 3.2 BAG driver supports direct raster creation, which enables output such as `gdalwarp -of BAG -ot Float32 depth.tif warped.bag` from a georeferenced depth raster.

### Warping into a selected destination band

GDAL 3.7 adds `-srcband` (also `-b`) and `-dstband` to `gdalwarp`. For example, `gdalwarp -srcband 1 -dstband 3 red.tif rgb.tif` writes the warped source band into band 3 of an existing destination.

## Raster mosaics, indexes, and overviews

### Absolute paths in legacy VRT mosaics

GDAL 3.12.0 adds `-write_absolute_path` to `gdalbuildvrt`. For example, run `gdalbuildvrt -write_absolute_path mosaic.vrt a.tif b.tif` to store absolute source paths.

### All source bands in separate-band VRT builds

`gdalbuildvrt -separate` in GDAL 3.8 adds every band of every input by default. Use `gdalbuildvrt -separate -b 1 stack.vrt first.tif second.tif` to keep one band per input.

### Attaching existing overviews (3.12.0)

`GDALDataset::AddOverviews()` adds existing overview datasets. In the CLI, `gdal raster overview add --overview-src=coarse.tif image.tif` supplies an overview source, and `--co` passes overview creation options.

### Band metadata in VRT mosaics

In GDAL 3.13.0, `gdalbuildvrt` preserves band descriptions and band metadata in the resulting VRT.

### Building overviews on a new VRT

GDAL 3.1 allows `BuildOverviews()` on the dataset returned by `GDALBuildVRT()`. In Python, call `gdal.BuildVRT("mosaic.vrt", ["west.tif", "east.tif"]).BuildOverviews("AVERAGE", [2, 4])`.

### Contour transaction intervals

`gdal_contour` flushes transactions every 100,000 features by default. Change the interval with `-gt`, as in `gdal_contour -i 10 -gt 10000 dem.tif contours.gpkg`.

### Exact nearest-neighbor overview samples

When building nearest-neighbor overviews, GDAL 3.9.3 preserves the source sample values exactly. This includes `Int64` and `UInt64` values outside the exact integer range of `Float64`.

### Footprint simplification errors (3.11.4)

`gdal_footprint` fails if simplification errors out when there is a single input feature.

### Generating a GTI descriptor

`gdaltindex -vrtti_filename mosaic.gti -tr 10 10 tiles.gpkg tile1.tif tile2.tif` writes a GTI XML descriptor alongside the vector tile index. The utility is also callable from C as `GDALTileIndex()`.

### In-memory sources for VRT mosaics

GDAL 3.2 lets `GDALBuildVRT()` take open MEM datasets and VRTs that have yet to be written to disk. In Python, pass open handles directly with `gdal.BuildVRT("", [west, east])`.

### Materializing virtual VRT overviews

Use `gdaladdo --config VRT_VIRTUAL_OVERVIEW YES mosaic.vrt 2 4` to declare explicit virtual overviews in a VRT. GDAL 3.2 adds this mode.

### Missing inputs in strict VRT builds

GDAL 3.4.2 and 3.5 treat missing source datasets as errors when building a VRT in strict mode. Use `gdalbuildvrt -strict mosaic.vrt tile-a.tif tile-b.tif` to require both source files.

### Numbering GTI overviews

In GTI index metadata, number `OVERVIEW_<idx>_*` entries from zero. GDAL 3.9.2 also exposes overviews of those overview datasets unless opened with `-oo OVERVIEW_LEVEL=NONE`.

### Open options for pansharpening inputs

GDAL 3.8.5 accepts an `<OpenOptions>` element inside each `<PanchroBand>` or `<SpectralBand>` in a pansharpened VRT. For example, put `<OpenOptions><OOI key="OVERVIEW_LEVEL">NONE</OOI></OpenOptions>` inside the input whose overviews should be ignored.

### Overview controls for COGs (3.11.1)

Overview commands surface the COG driver's `IGNORE_COG_LAYOUT_BREAK` diagnostic. `gdaladdo -clean` and `gdal raster overview delete` handle the option automatically when removing overviews, which preserves the COG layout.

### Overview creation with no resampling (3.11.1)

The unified CLI accepts `none` as a resampling setting for overview creation. For example, run `gdal raster overview add -r none image.tif`.

### Overviews of GTI overviews

GDAL 3.9.2 automatically includes overviews of a GTI dataset's overviews. Pass `-oo OVERVIEW_LEVEL=NONE` when opening a GTI dataset to disable this behavior.

### Rebuilding an existing set of overviews

Starting in GDAL 3.9, `gdaladdo image.tif` can rebuild the existing overview levels without listing their factors. It can reuse the resampling method saved in GeoTIFF `RESAMPLING` metadata when `-r` is omitted.

### Refreshing overviews by area

Use `--partial-refresh-from-projwin` to refresh existing overviews within a window in georeferenced coordinates, as in `gdaladdo --partial-refresh-from-projwin 0 1000 1000 0 mosaic.vrt`. Use `--partial-refresh-from-source-extent` with a comma-separated filename list to use the extents of specific sources.

### Relative source paths in calculated VRTs

In GDAL 3.13.0, `gdal raster calc` can store source references relative to the output VRT. Keep the sources in the same relative locations when moving the VRT.

### RMS overview values

GDAL 3.12.3 corrects the normalization used for root-mean-square overview resampling. Rebuild stored RMS overviews with 3.12.3 to apply the corrected calculation.

### Setting the data type in `gdaltindex` (3.10.1)

`gdaltindex` again accepts `-ot` to record the mosaic's data type in the tile index. For example, run `gdaltindex -ot UInt16 mosaic.gpkg tile.tif`.

### Skipping failed raster index inputs

In GDAL 3.12.0, run `gdal raster index --skip-errors a.tif b.tif index.gpkg` to continue indexing after an input error. By default, a missing input raises an error when `--dst-crs` is set.

### Source overviews in VRTs (3.11.2)

A single-source VRT exposes all of its source dataset's overviews regardless of their dimensions.

### STAC GeoParquet raster indexes (3.13.0)

Use `gdal raster index` with `--profile=STAC-GeoParquet` to generate a STAC GeoParquet index. Select `--id-method=filename`, `--id-method=md5`, or `--id-method=metadata-item` with `--id-metadata-item=<name>` for metadata-derived IDs. Use `--base-url=<url>` to set the base URL.

### Timestamp-based GTI overview refresh (3.11.1)

`gdaladdo --partial-refresh-from-source-timestamp` supports GTI mosaics as well as VRT datasets. For an existing GTI mosaic with overviews, run `gdaladdo --partial-refresh-from-source-timestamp mosaic.gti`.

### Virtual overviews in pansharpened VRTs (3.11.2)

Pansharpened VRTs can generate virtual overviews when their source bands have different numbers of overviews.

### VRT block sizes in mosaics

The VRT driver accepts `BLOCKXSIZE` and `BLOCKYSIZE` at creation from GDAL 3.7, and `gdalbuildvrt` accepts `-co` from 3.10. Set the mosaic's block size with `gdalbuildvrt -co BLOCKXSIZE=256 -co BLOCKYSIZE=256 mosaic.vrt tile.tif`.

### VRT mosaic resolution checks

GDAL 3.11 adds `gdalbuildvrt -resolution same` to check that all inputs have identical pixel sizes. Use `gdalbuildvrt -resolution compatible mosaic.vrt a.tif b.tif` to choose a common divisor of the source pixel sizes, such as 0.2 for inputs at 0.4 and 0.6.

## Tiling and terrain analysis

### Antialias resampling in gdal2tiles

Starting in GDAL 3.11, `gdal2tiles.py -r antialias` uses GDAL's Lanczos resampler.

### Automatic terrain scaling

GDAL 3.11 derives the scale for `gdaldem hillshade` and `gdaldem slope` from the CRS and elevation units when scale is unspecified. Pass separate horizontal and vertical pixel-axis scales with `gdaldem hillshade dem.tif shade.tif -xscale 85000 -yscale 111120` when you need explicit ratios.

### Cumulative viewsheds

`gdal_viewshed` can accumulate visibility across a grid of observer positions. Run `gdal_viewshed -om CUMUL -os 50 dem.tif visibility.tif` to use an observer spacing of 50 raster cells.

### Default threading for raster reprojection (3.12.0)

`gdal raster reproject` defaults to `ALL_CPUS` for `--num-threads`. Use `-j 1` to request a single thread.

### Excluded values and nodata thresholds in raster tiles (3.11.1)

`gdal raster tile` accepts `--excluded-values`, `--excluded-values-pct-threshold`, and `--nodata-values-pct-threshold` from `gdal2tiles`. With average resampling, the percentage settings control when excluded values or nodata determine the output pixel.

```sh
gdal raster tile --resampling average --excluded-values=0,0,0   --excluded-values-pct-threshold=50 --nodata-values-pct-threshold=75 rgb.tif tiles/
```

### Fixed and generated contour levels

GDAL 3.10 lets `gdal_contour` combine `-fl` with interval or exponential levels. For example, `gdal_contour -fl 125 -i 10 dem.tif contours.gpkg` requests the 125-unit contour alongside the regular 10-unit contours.

### Line of sight across an elevation raster

GDAL 3.9 adds `gdal.IsLineOfSightVisible()` to test visibility between endpoints over a raster band. It operates on endpoints given in raster pixel coordinates with elevations.

### Line of sight at the terrain surface

GDAL 3.13.0 treats a point exactly on the terrain surface as visible in `GDALIsLineOfSightVisible()`.

### MapML viewers for tile pyramids

GDAL 3.2 adds MapML output and custom tiling profiles to `gdal2tiles.py`. Run `gdal2tiles.py --xyz -w mapml input.tif tiles` to generate tiles with a MapML viewer.

### Per-quadrant controls with inverse-distance gridding

In GDAL 3.11.0, `gdal_grid` passes `min_points_per_quadrant` and `max_points_per_quadrant` through when an `invdist` request uses the nearest-neighbor inverse-distance implementation. For example, use `gdal_grid -a invdist:radius=500:max_points_per_quadrant=4 points.gpkg grid.tif`.

### Potentially visible viewshed cells

GDAL 3.13.0 adds support for identifying potentially visible cells in viewshed analysis.

### Raster tile output and worker processes (3.12.0)

`gdal raster tile` writes `stacta.json` for its tiled output. It accepts `--parallel-method=spawn` and, on non-Windows systems, `--parallel-method=fork`.

### Resuming raster retiling

GDAL 3.1 adds `gdal_retile.py -resume` to continue an interrupted run using the tiles already written. For example, rerun `gdal_retile.py -resume -targetDir tiles input.tif` with the original inputs and tiling options.

### Resuming tile generation over VSI

GDAL 3.11.1 fixes missing-tile detection on virtual filesystems in `gdal2tiles.py --resume`. This lets a resumed run fill in missing tiles in destinations such as `/vsis3/`.

### Search neighborhoods in gdal_grid

GDAL 3.6 lets inverse-distance, nearest-neighbor, moving-average, and data-metric algorithms set both search radii with a single `radius` parameter, as in `gdal_grid -a average:radius=500 points.gpkg grid.tif`. The `invdistnn`, moving-average, and data-metric algorithms also support per-quadrant search constraints.

### Source overviews in raster tiling (3.13.1)

`gdal raster tile` automatically selects a suitable source overview when available.

### Terrain analysis on south-up and rotated rasters (3.11.5)

`gdaldem` computes aspect, TPI, and TRI correctly for rasters with non-north-up geotransforms. The correction also covers hillshade, slope, and roughness for rotated rasters.

### Tile extents for non-square pixels (3.12.3)

`gdal2tiles` computes the output extent correctly for input rasters whose pixels have different widths and heights.

### Viewshed curvature defaults

GDAL 3.4 changes the Earth default for `gdal_viewshed -cc` to `0.85714` to account for atmospheric refraction. GDAL 3.6 uses `1.0` by default for a non-Earth CRS.

### Viewshed masks (3.12.0)

`gdal raster viewshed` supports masking by horizontal angle, pitch, and minimum distance.

### Viewshed minimum elevations (3.11.4)

In `DEM` output mode, `gdal_viewshed` uses the input terrain elevation as the lower bound for each output cell.

### Viewshed observers beyond the source extent

GDAL 3.10.0 allows `gdal_viewshed` to place the observer outside the input raster on any side.

### Viewshed values outside the analysis range (3.12.3)

In `DEM` and `GROUND` output modes, the value written to pixels outside the analysis range can be outside the Byte range of 0–255.

### WebP output from gdal2tiles

GDAL 3.6 can write WebP tiles. Select the tile driver explicitly with `gdal2tiles.py --tiledriver=WEBP input.tif tiles/`.

### Zero and negative hillshade azimuths (3.10.3)

`gdaldem` accepts zero and negative values for `-az`. For example, run `gdaldem hillshade dem.tif shade.tif -az -45`.

## Vector conversion and processing

### Aspatial layers in geometry pipelines

In GDAL 3.13.0, `gdal vector clip` preserves aspatial layers and their features in passthrough mode. The `reproject`, `clean-coverage`, and `simplify-coverage` steps also pass through aspatial layers.

### Attributes in geometry check output (3.12.1)

Use `gdal vector check-geometry --include-field` to carry an input attribute into the diagnostic output.

```sh
gdal vector check-geometry --include-field=parcel_id parcels.gpkg errors.gpkg
```

### Clearing feature IDs before a vector write

GDAL 3.12.0 adds `gdal vector edit --unset-fid`. Use it before a write step when the destination should assign its own feature IDs.

```sh
gdal vector pipeline read input.gpkg '!' edit --unset-fid '!' write output.gpkg
```

### Clipping curve layers (3.13.2)

`gdal vector clip` accepts input layers with curve geometry types.

### Clipping to a PostgreSQL reference dataset

GDAL 3.12.0 accepts a PostgreSQL vector dataset as the `--like` reference for both `gdal raster clip` and `gdal vector clip`. For example, with a single-layer PostgreSQL reference, run `gdal raster clip --like='PG:dbname=regions' scene.tif clipped.tif`.

### Clipping to nonrectangular geometries in `ogr2ogr` (3.10.2)

`-clipsrc` and `-clipdst` discard input geometries that fall within a nonrectangular clip geometry's bounding box but lie entirely outside the actual clip geometry.

### Concatenating more than 1,000 vector files (3.11.4)

`gdal vector concat` accepts more than 1,000 input files in one invocation.

### Copying vector relationships

In GDAL 3.11, `ogr2ogr` transfers dataset relationships to the destination when possible. For example, a conversion that copies related tables between compatible datasets can carry their relationship definitions along with the layers.

### Declared geometry types in vector output

In GDAL 3.13.0, `gdal vector buffer` declares a `MultiPolygon` geometry field and `gdal vector check-geometry` declares a `MultiPoint` output layer.

### Default transaction size in ogr2ogr

GDAL 3.2 raises the default `ogr2ogr` transaction batch size to 100,000 features. Set an explicit size, such as `ogr2ogr -gt 10000 output.gpkg input.gpkg`, when the commit interval matters.

### Disabling ogr2ogr transactions

Starting in GDAL 3.7.3, use `ogr2ogr -gt 0 output.gpkg input.gpkg` to disable transactions.

### Ellipsoidal measurements in vector SQL

For data in a geographic CRS, use `ST_Area(geom, 1)` in the SQLite dialect for ellipsoidal area. The SQLite and GeoPackage SQL paths also accept `ST_Length(geom, 1)` for ellipsoidal length in 3.10.

### Exit status for off-raster point queries

From GDAL 3.7.1, `gdallocationinfo` returns exit status 1 if any requested coordinate is outside the raster. Check the command status when supplying multiple points on standard input.

### Exit status for VRT errors in `ogr2ogr` (3.13.2)

`ogr2ogr` returns a nonzero exit status when it encounters an error in a VRT, so scripts can detect the failure.

### Field selection on the Arrow translation path (3.12.1)

`ogr2ogr -select` and Python's `VectorTranslate` with `selectFields` apply the field selection when translation uses the Arrow path.

### Filtering out invalid input geometries

Use `ogr2ogr -skipinvalid clean.gpkg input.gpkg` in GDAL 3.10 to omit features with invalid Simple Features geometries. An invalid WKT geometry supplied to `-clipsrc` or `-clipdst` is an error.

### Filters in vector limit (3.13.2)

`gdal vector limit` honors feature filters when selecting the limited result set.

### GeoPackage input for `ogr2ogr -upsert` (3.10.3)

`ogr2ogr -upsert` works with GeoPackage as the source dataset.

### Hidden feature styles in OGRSQL

Use `OGR_STYLE HIDDEN` to assign a feature style while omitting its text from the output fields. For example, `SELECT id, 'PEN(c:#ff0000)' AS OGR_STYLE HIDDEN FROM roads` styles each result feature.

### Identifier laundering on vector export

GDAL 3.9 adds `LAUNDER=YES` for opting into GeoPackage layer and field name normalization, as in `ogr2ogr -lco LAUNDER=YES output.gpkg input.shp`. PostgreSQL and PGDump add `LAUNDER_ASCII=YES` for ASCII name laundering.

### Inspecting three-dimensional vector bounds

GDAL 3.9 exposes 3D layer bounds through `OGRLayer::GetExtent3D()`. Run `ogrinfo -al -so -extent3D buildings.gpkg` to inspect the Z range along with the horizontal bounds.

### Invalid clipping geometry after reprojection

In GDAL 3.13.0, `gdal vector clip` fails if the clipping geometry becomes invalid during reprojection.

### Keeping geometry while dropping all attributes

From GDAL 3.7.3, pass `-select ''` to `ogr2ogr` or `selectFields=[]` to `gdal.VectorTranslate()` to copy features with no source attribute fields. For example, run `ogr2ogr -select '' geometry.gpkg source.gpkg`.

### Leading spaces in ogrmerge.py filenames (3.12.3)

`ogrmerge.py` accepts input paths whose first character is a space.

### Linearizing and promoting vector geometries

GDAL 3.1 lets one `ogr2ogr` run linearize curves and promote single geometries to multi-geometries. Use `ogr2ogr linear.gpkg source.gpkg -nlt CONVERT_TO_LINEAR -nlt PROMOTE_TO_MULTI`.

### Lower-dimensional results of vector clipping

In GDAL 3.6.1, `ogr2ogr -clipsrc` and `-clipdst` discard intersections whose dimension is lower than the target layer's geometry type. A polygon that only touches the clip polygon along an edge is dropped when writing to a polygon layer.

### Multipart features after vector clipping

In GDAL 3.12.0, `gdal vector clip` keeps the clipped parts together when the input feature is multipart.

### New vector commands (3.13.0)

The unified CLI adds `gdal vector combine`, `concave-hull`, `convex-hull`, `create`, `dissolve`, `export-schema`, `rename-layer`, `sort`, and `update`. The removed Python samples `ogr_dispatch.py` and `ogrupdate.py` are superseded by `gdal vector partition` and `gdal vector update`, respectively.

### OGRSQL wildcard exclusions

Use `SELECT * EXCLUDE (internal_id, source_path) FROM parcels` to keep all other fields without enumerating the schema.

### Quoting field names in ogr2ogr selection lists

GDAL 3.9 treats commas as separators in `ogr2ogr -select` and honors double quotes around field names. Convert existing space-separated lists to comma-separated lists, as in `ogr2ogr -select '"parcel id",area' output.gpkg input.gpkg`.

### Recalculating bounds after vector filtering

GDAL 3.13 adds `--update-extent` to `gdal vector filter`. Use `gdal vector filter --where "status = 'active'" --update-extent parcels.gpkg active.gpkg` to calculate the extent from the retained features.

### Repairing 3D geometries (3.12.1)

`gdal vector make-valid` applies repairs to geometries with Z coordinates.

### Replacing a vector SQL result layer

GDAL 3.12.1 fixes `gdal vector sql --overwrite-layer` for writing query results over an existing layer. For example, run `gdal vector sql --overwrite-layer --output-layer=selection --sql="SELECT * FROM parcels" source.gpkg target.gpkg` to replace `selection` in the target GeoPackage.

### Resolving coded field domains during export

GDAL 3.3 can propagate field domains during `ogr2ogr` translation. Inspect a domain with `ogrinfo input.gpkg -fielddomain status_codes`, or use `ogr2ogr -resolveDomains out.gpkg input.gpkg` to include readable descriptions alongside coded values.

### Shapefile output format inference

GDAL 3.12.0's `gdal vector convert` no longer falls back to Shapefile for a filename without a `.shp` extension. Use a `.shp` filename or specify the Shapefile driver explicitly.

### Single and multipart geometry handling on write

GDAL 3.6 exposes `DMD_GEOMETRY_FLAGS` in vector driver metadata. Check its space-separated flags for `EquatesMultiAndSingleLineStringDuringWrite` or `EquatesMultiAndSinglePolygonDuringWrite` before relying on a driver to distinguish the corresponding single and multipart types on output.

### Single-part multilinestrings in `ogrlineref` (3.13.2)

`ogrlineref` accepts a `MultiLineString` containing a single linestring.

### Statistical aggregates in vector SQL

OGRSQL and the SQLite dialect support `STDDEV_POP()` and `STDDEV_SAMP()`. The SQLite dialect also supports `MEDIAN`, `PERCENTILE`, `PERCENTILE_CONT`, and `MODE`, for example `SELECT MEDIAN(elevation) FROM samples`.

### Updating vector output (3.12.0)

`gdal vector convert` can open existing output for update with output open options. Both `gdal vector convert` and the pipeline `write` step accept `--upsert` and `--skip-errors`.

### Vector conversion failures (3.13.0)

`ogr2ogr` fails if it cannot create an output field unless error skipping is enabled. Both `ogr2ogr` and `gdal vector convert` warn when the output driver lacks support for curve, Z, or M geometries, unless quiet mode is enabled.

### Vector inspection and in-place SQL (3.12.0)

In text mode, `gdal vector info` needs `--features` to list features and accepts `--limit` to cap the count. Use `gdal vector sql --update` for in-place modifications, replacing the deprecated `gdal vector info --update`.

```sh
gdal vector sql --update parcels.gpkg --sql "UPDATE parcels SET status = 'active' WHERE status IS NULL"
```

### Vector partitioning and Parquet indexes (3.13.0)

`gdal vector partition` can partition by geometry type using a geometry field, and `--field` is optional. Parquet partitioning writes the `_metadata` index automatically. Use `gdal driver parquet create-metadata-file` to generate that index for an existing partitioned dataset.

## Multidimensional commands

### Multidimensional CLI inspection and mosaics (3.13.0)

Use `gdal mdim info --summary` for a summary. `gdal mdim mosaic` accepts dimensions without indexing variables.

### Multidimensional mosaics and multiband input (3.12.0)

`gdal mdim mosaic` mosaics multidimensional datasets. With a classic multiband input and `-array <array_name>`, `gdalmdimtranslate` can write the bands as one three-dimensional array in netCDF, VRT, or Zarr.
