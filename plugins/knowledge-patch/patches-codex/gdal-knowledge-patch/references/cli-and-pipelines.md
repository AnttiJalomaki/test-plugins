# CLI and Pipelines

Source annotations identify the supplied guidance; product versions stated in the text retain their original scope.

- [Command conventions and pipelines](#command-conventions-and-pipelines)
- [Inspection, diagnostics and validation](#inspection-diagnostics-and-validation)
- [Vector conversion and editing](#vector-conversion-and-editing)
- [Raster commands and utility scripts](#raster-commands-and-utility-scripts)

## Command conventions and pipelines

### Added raster pipeline steps

*Source: `3.12.0`.*

A raster pipeline can start with `mosaic` or `stack` and use `fill-nodata`, `proximity`, `sieve`, `viewshed`, or `overview add` as steps. `tile` can end a raster pipeline, and `info` can end a raster or vector pipeline.

### Append to a new dataset

*Source: `3.13.0`.*

The unified CLI's `--append` creates the destination dataset if it is missing, so the same command can handle the first and subsequent inputs.

### Aspatial layers in geometry pipelines

*Source: `gdal-3.13.0-past-releases-part-001`.*

In GDAL 3.13.0, `gdal vector clip` preserves aspatial layers and their features in passthrough mode. The `reproject`, `clean-coverage`, and `simplify-coverage` steps also pass through aspatial layers.

### Bash completion for suffixless scripts

*Source: `3.12.2`.*

The GDAL Bash completion script also handles Python utilities installed under command names without the `.py` suffix.

### Clipping across raster and vector pipeline steps

*Source: `3.13.1`.*

Use `--like _PIPE_` to take the clipping template from the previous step and `--input` to name the dataset to clip. This works with a vector template for a raster input and with a raster template for a vector input.

```sh
gdal pipeline read boundary.gpkg '!' clip --input image.tif --like _PIPE_ '!' write clipped.tif
```

### Dataset argument order in gdalmanage

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.11.1 corrects the order in which `gdalmanage copy` and `gdalmanage rename` interpret their dataset arguments. Pass the existing dataset first, as in `gdalmanage copy source.tif copy.tif`.

### Explicit GDALG reads and update mode

*Source: `3.11.1`.*

GDAL algorithms can open a `.gdalg.json` input with `GDALG` explicitly selected as its input format. The GDALG driver opens datasets read-only and rejects update mode.

### External pipeline steps

*Source: `3.13.0`.*

Use an `external` step in `gdal pipeline` to run a command outside GDAL.

### Filtering OSM data in pipelines

*Source: `3.13.2`.*

A pipeline can read an OSM or PBF source, run an intermediate operation, then filter the result before writing.

### GDALG vector pipelines

*Source: `3.11.0`.*

The GDALG (GDAL Streamed Algorithm Format) driver opens a virtual vector dataset by replaying a compatible `gdal` command line and streams the resulting features to the reader.

### Help for a pipeline step

*Source: `3.11.1`.*

In raster and vector pipelines, `--help` shows help for the last step. For example, `gdal raster pipeline read input.tif ! reproject --help` shows the reproject step's options.

### Help in mixed pipelines

*Source: `3.12.4`.*

In a `gdal pipeline` that combines raster and vector steps, step help follows the command family of the step being queried.

### Mixed and nested pipelines

*Source: `3.12.0`.*

`gdal pipeline` can combine raster and vector steps, nest pipelines, and use `tee` to run a branch while the main pipeline continues. An existing pipeline can be run with added or overridden parameters.

### Multidimensional CLI inspection and mosaics

*Source: `3.13.0`.*

Use `gdal mdim info --summary` for a summary. `gdal mdim mosaic` accepts dimensions without indexing variables.

### Multiple multidimensional conversion arguments

*Source: `3.12.1`.*

`gdal mdim convert` accepts multiple values for each of `--group`, `--subset`, and `--scale-axes` in a single conversion.

### Named materialization in pipelines

*Source: `3.13.1`.*

When you give `materialize` a named output, the step infers its format from the filename. A downstream step such as `tile` can consume that result directly.

```sh
gdal pipeline read source.tif '!' materialize --output intermediate.tif '!' tile tiles
```

### Negative nodata arguments

*Source: `gdal-3.13.3-download-part-001`.*

GDAL 3.9.2 restores negative first values for `gdalwarp -srcnodata/-dstnodata` and `gdalbuildvrt -srcnodata/-vrtnodata`. It also restores `-inf` as an explicit nodata value in commands such as `gdal_translate -ot Float32 -a_nodata -inf input.tif output.tif`.

### Nested pipelines in raster-or-vector steps

*Source: `3.13.1`.*

A step with both raster and vector variants, such as `clip`, can accept a nested pipeline as input.

### Nested pipelines with multiple inputs

*Source: `3.12.4`.*

Nested pipelines work with steps that can take multiple input datasets, such as `gdal vector concat`.

### Option aliases in pipeline replay

*Source: `3.13.1`.*

A replay substitution keyed by the long option name also matches a pipeline argument supplied in its short form.

### Output layer names in pipelines

*Source: `3.12.3`.*

The raster `contour` and `polygonize` steps and the vector `select` step accept `--output-layer` in a pipeline.

```sh
gdal pipeline read labels.tif '!' polygonize --output-layer=regions '!' write regions.gpkg
```

### Pipeline input position

*Source: `3.13.0`.*

Place `_` in a step's input list to use the previous step's dataset in that position. This lets a step consume the previous result as its second or later input.

### Progress on standard output

*Source: `3.12-migration`.*

The `gdal` CLI writes progress bars to standard output by default. Pass `--quiet` or `-q` when a script needs output without the progress bar.

### Raster creation and update in pipelines

*Source: `3.13.0`.*

`gdal raster create` and `gdal raster update` can run in pipelines. Pass the template as the named `--like` option to `raster create`, which copies its tiling when possible. For `raster update`, use `--input` in place of the removed `--dataset` alias.

### Raster pipeline inputs supplied separately

*Source: `3.12.1`.*

The `gdal raster compare`, `info`, and `tile` pipeline steps work when a caller supplies the input dataset separately from the pipeline string.

### Shell completion

*Source: `3.11.1`.*

`gdal-bash-completion` supports Zsh, and Bash completion takes GDAL configuration options into account.

### SQL after selecting a pipeline input layer

*Source: `3.12.4`.*

`gdal vector pipeline read --layer` forwards a subsequent SQL step to the source dataset's `ExecuteSQL()` implementation.

```sh
gdal vector pipeline read input.shp --layer input ! sql --sql 'SELECT * FROM input' ! write output.gpkg
```

### SQL and other arguments read from files

*Source: `3.11.2`.*

`ogrinfo`, `ogr2ogr`, and `gdal vector sql` accept up to 10 MB in an argument supplied via `@filename`. For example, run `ogrinfo input.gpkg -sql @query.sql` to read a SQL statement from a file.

### Standard output and option values in the CLI

*Source: `3.12.0`.*

The CLI automatically enables quiet mode when writing to `/vsistdout/`. For options that expose their possible values, query with `?`, as in `gdal raster reproject '--resampling=?'` or `gdal vector info data.gpkg '--layer=?'`.

### Standard output from a pipeline tile step

*Source: `3.13.1`.*

A `tile` step in `gdal raster pipeline` suppresses the output filename on standard output.

### Unified CLI input and output argument names

*Source: `3.13-migration`.*

Several unified `gdal` arguments changed from the `--src`/`--dst` naming pattern to `--input`/`--output`. The command-line tools and the C, C++, and Python APIs still accept the old names.

### VRT inputs from nested read pipelines

*Source: `3.13.2`.*

When a nested pipeline used as input to a `read` step produces a VRT, GDAL uses that dataset directly. The bracketed pipeline expression no longer causes a file to be created under that name.

## Inspection, diagnostics and validation

### Band and extent fields in gdalinfo JSON

*Source: `3.11.1`.*

In `gdalinfo -json`, an integer nodata value on an integer band is emitted as a JSON integer, and a band's raster attribute table is under `bands[].rat`. Images without georeferencing omit extent fields such as `wgs84Extent`.

### Dataset checks and validation

*Source: `3.13.0`.*

The unified CLI adds `gdal dataset check`, `gdal driver cog validate`, and `gdal driver gpkg validate`. Use `gdal dataset identify --detailed` for detailed identification results, which can also be written to a writable vector format.

### Dataset reports without a driver

*Source: `3.11.5`.*

`GDALInfo()` can report on a dataset that has no associated driver.

### Default output format for inspections

*Source: `3.12-migration`.*

`gdal raster info`, `gdal vector info`, and `gdal vsi list` default to text when called from the CLI and to JSON when called through the API. Scripts that parse JSON should request it explicitly.

```sh
gdal raster info --format=json input.tif
```

### Extra input fields in coordinate queries

*Source: `gdal-3.10.2-past-releases-part-001`.*

`gdallocationinfo` and `gdaltransform` preserve trailing text from input lines and accept `-E` to echo the input coordinates and `-field_sep` to set the output separator. For example, `printf '10 20 station-a\n' | gdallocationinfo -valonly -E -field_sep , raster.tif` keeps the label with the query result.

### Fetching one feature as JSON with ogrinfo

*Source: `gdal-3.13.2-past-releases-part-001`.*

In GDAL 3.13, `ogrinfo` supports `-fid` in JSON feature output. Use `ogrinfo -json -features -fid 42 parcels.gpkg parcels` to inspect one feature by ID.

### Hiding nodata and mask information in raster reports

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.10 adds `gdalinfo -nonodata -nomask input.tif` to omit nodata and mask details from the report without editing the dataset.

### Inspecting archive contents with gdalinfo

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.12.0 can show archive contents when a `/vsirar/` or `/vsi7z/` path names just the archive. For example, run `gdalinfo /vsi7z/images.7z`.

### Interpolated point queries

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.10 adds a resampling switch to `gdallocationinfo`. For example, run `gdallocationinfo -r bilinear -valonly dem.tif 120.5 75.5` to interpolate at a fractional pixel and line.

### JSON driver listings

*Source: `gdal-3.11.2-past-releases-part-001`.*

In GDAL 3.10, `gdalinfo --formats -json` and `ogrinfo --formats -json` produce machine-readable driver lists without opening a dataset.

### JSON schemas for `gdalinfo` and `ogrinfo`

*Source: `3.12.4`.*

The bundled JSON schemas for `gdalinfo` and `ogrinfo` can be used to validate their JSON output without the schema validation errors in earlier releases.

### Multidimensional info exit status

*Source: `3.11.4`.*

`gdal mdim info` exits with status `0` on success, so scripts can use its exit status to detect failures.

### Nonfinite numbers in gdalinfo JSON

*Source: `gdal-3.12.0-past-releases-part-003`.*

Starting with GDAL 3.2, `gdalinfo -json` emits NaN and infinity as JSON strings. Consumers of numeric metadata need to handle these string values.

### Replacement for testepsg

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.5 removes `testepsg`. Use `gdalsrsinfo EPSG:4326` to inspect a spatial reference in scripts that called the old utility.

### SQL failures in ogrinfo

*Source: `gdal-3.11.4-past-releases-part-001`.*

From GDAL 3.7.2, `ogrinfo` exits with a nonzero status when its `-sql` statement fails.

### SQL query logging callbacks

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.7 adds a callback for observing SQL queries issued by a dataset. The callback contract is defined in [RFC 89](https://gdal.org/development/rfc/rfc89_sql_logging_callback.html).

### STAC metadata in `gdalinfo -json`

*Source: `3.12.1`.*

The transform in the `stac` object follows STAC coefficient order. For floating-point rasters with nodata, the first band's value is reported at `stac["raster:bands"][0]["nodata"]`.

### Streaming `gdalinfo` output

*Source: `3.10.1`.*

`gdalinfo` again streams its report to standard output, so a pipeline can consume the report while the command is running.

### Timestamps for single-file VSI listings

*Source: `3.13.1`.*

`gdal vsi list` shows the last modification timestamp when listing a single file.

### Vector geometry support in format reports

*Source: `gdal-3.13.0-past-releases-part-001`.*

In GDAL 3.13.0, use `gdal --format GPKG` to see which curve, Z, and measured (M) geometries the format driver advertises.

### Vector inspection

*Source: `3.13.0`.*

Use `gdal vector info --fid=<id>` to select a feature by ID. For text output, `gdal raster info` and `gdal vector info` support `--crs-format=AUTO|WKT2|PROJJSON`, with `AUTO` emitting a short CRS form when possible.

### Vector inspection and in-place SQL

*Source: `3.12.0`.*

In text mode, `gdal vector info` needs `--features` to list features and accepts `--limit` to cap the count. Use `gdal vector sql --update` for in-place modifications, replacing the deprecated `gdal vector info --update`.

```sh
gdal vector sql --update parcels.gpkg --sql "UPDATE parcels SET status = 'active' WHERE status IS NULL"
```

## Vector conversion and editing

### Clipping to nonrectangular geometries in `ogr2ogr`

*Source: `3.10.2`.*

`-clipsrc` and `-clipdst` discard input geometries that fall within a nonrectangular clip geometry's bounding box but lie entirely outside the actual clip geometry.

### Default transaction size in ogr2ogr

*Source: `gdal-3.12.1-past-releases-part-003`.*

GDAL 3.2 raises the default `ogr2ogr` transaction batch size to 100,000 features. Set an explicit size, such as `ogr2ogr -gt 10000 output.gpkg input.gpkg`, when the commit interval matters.

### Disabling ogr2ogr transactions

*Source: `gdal-3.11.3-past-releases-part-001`.*

Starting in GDAL 3.7.3, use `ogr2ogr -gt 0 output.gpkg input.gpkg` to disable transactions.

### Exit status for VRT errors in `ogr2ogr`

*Source: `3.13.2`.*

`ogr2ogr` returns a nonzero exit status when it encounters an error in a VRT, so scripts can detect the failure.

### Geometry commands move under `gdal vector`

*Source: `3.12-migration`.*

Call `buffer`, `explode-collections`, `make-valid`, `segmentize`, `simplify`, and `swap-xy` directly under `gdal vector`. Their old `gdal vector geom` paths still work in 3.12 and are removed in 3.13. Replace `gdal vector geom set-type` with `gdal vector set-geom-type`.

### GeoPackage input for `ogr2ogr -upsert`

*Source: `3.10.3`.*

`ogr2ogr -upsert` works with GeoPackage as the source dataset.

### Leading spaces in ogrmerge.py filenames

*Source: `3.12.3`.*

`ogrmerge.py` accepts input paths whose first character is a space.

### New vector commands

*Source: `3.13.0`.*

The unified CLI adds `gdal vector combine`, `concave-hull`, `convex-hull`, `create`, `dissolve`, `export-schema`, `rename-layer`, `sort`, and `update`. The removed Python samples `ogr_dispatch.py` and `ogrupdate.py` are superseded by `gdal vector partition` and `gdal vector update`, respectively.

### Nodata filtering in `gdal raster as-features`

*Source: `3.12.4`.*

`gdal raster as-features --skip-nodata` preserves features for valid pixels that the option could previously omit.

### Quoting field names in ogr2ogr selection lists

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.9 treats commas as separators in `ogr2ogr -select` and honors double quotes around field names. Convert existing space-separated lists to comma-separated lists, as in `ogr2ogr -select '"parcel id",area' output.gpkg input.gpkg`.

### Single-part multilinestrings in `ogrlineref`

*Source: `3.13.2`.*

`ogrlineref` accepts a `MultiLineString` containing a single linestring.

### SQL files in gdal_rasterize

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.7 lets `gdal_rasterize` read a query from a file. For example, run `gdal_rasterize -sql @query.sql -burn 1 -tr 10 10 parcels.gpkg mask.tif` to rasterize the features returned by that query.

## Raster commands and utility scripts

### Antialias resampling in gdal2tiles

*Source: `gdal-3.11.3-past-releases-part-001`.*

Starting in GDAL 3.11, `gdal2tiles.py -r antialias` uses GDAL's Lanczos resampler.

### Copying and renaming datasets

*Source: `3.12.3`.*

`gdal dataset copy` and `gdal dataset rename` support vector datasets and directory-based datasets.

### Creation options for rgb2pct output

*Source: `gdal-3.13.2-past-releases-part-001`.*

In GDAL 3.11, `rgb2pct.py` accepts output format creation options. For example, run `rgb2pct.py --creation-option COMPRESS=LZW input.tif indexed.tif` to write a compressed paletted GeoTIFF.

### Dataset and layer creation option warnings

*Source: `3.13.1`.*

Dataset and layer creation warn when an option is unknown at the supplied scope but is recognized at the other scope. The warning identifies when an option belongs in `-dsco` or `-lco`.

### Decimal dimensions in `gdal_rasterize -ts`

*Source: `3.10.2`.*

`gdal_rasterize -ts` accepts width and height arguments written as doubles.

```sh
gdal_rasterize -l parcels -burn 1 -ts 512.0 256.0 parcels.gpkg output.tif
```

### Driver commands and the algorithm API

*Source: `3.11.0`.*

Use `gdal driver <driver_name>` to access driver-specific commands. The command framework is also available through C, C++, and Python APIs, and GDAL installs `gdalalgorithm.h` and `gdal_algorithm.schema.json`.

### ISO 8211 command-line tools

*Source: `gdal-3.13.3-download-part-001`.*

GDAL 3.13 builds `8211view`, `8211dump`, and `8211createfromxml` by default. Run them from the build tree.

### MapML viewers for tile pyramids

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 adds MapML output and custom tiling profiles to `gdal2tiles.py`. Run `gdal2tiles.py --xyz -w mapml input.tif tiles` to generate tiles with a MapML viewer.

### Missing database and output plugins

*Source: `3.11.1`.*

Opening a `PG:` dataset with `GDALOpenEx()` reports when the PostgreSQL driver plugin is missing. Output driver selection raises an error when it identifies an unavailable plugin, and `GDALVectorTranslate()` handles that error.

### Nested inputs for raster stack and mosaic

*Source: `3.13.2`.*

`gdal raster stack` and `gdal raster mosaic` accept nested pipeline results as input datasets.

### Output nodata in gdal_calc.py

*Source: `gdal-3.10.3-past-releases-part-001`.*

GDAL 3.7.1 accepts numeric values or `none` for `--NoDataValue`. With `--hideNoData`, an unspecified output nodata value defaults to `none`.

### Replacement for `gdal2ogr`

*Source: `gdal-3.13.0-past-releases-part-001`.*

GDAL 3.13.0 removes the optional `gdal2ogr` executable. Use `gdal raster as-features` to turn raster cells into vector features.

### Reprojected tile index extents

*Source: `3.12.3`.*

`gdaltindex` uses `GDALWarp` to compute tile extents when reprojecting them into the index CRS.

### Resolution for target-aligned mosaics

*Source: `3.12.2`.*

`gdal raster mosaic --target-aligned-pixels` requires an explicit `--resolution`.

```sh
gdal raster mosaic --target-aligned-pixels --resolution=10,10 a.tif b.tif mosaic.vrt
```

### Restored Esri WKT output

*Source: `3.12.3`.*

`gdalinfo -wkt_format WKT1_ESRI input.tif` works again for reporting a raster's CRS in Esri WKT.

### Resuming tile generation over VSI

*Source: `gdal-3.12.3-past-releases-part-001`.*

GDAL 3.11.1 fixes missing-tile detection on virtual filesystems in `gdal2tiles.py --resume`. This lets a resumed run fill in missing tiles in destinations such as `/vsis3/`.

### Search neighborhoods in gdal_grid

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.6 lets inverse-distance, nearest-neighbor, moving-average, and data-metric algorithms set both search radii with a single `radius` parameter, as in `gdal_grid -a average:radius=500 points.gpkg grid.tif`. The `invdistnn`, moving-average, and data-metric algorithms also support per-quadrant search constraints.

### Setting the data type in `gdaltindex`

*Source: `3.10.1`.*

`gdaltindex` again accepts `-ot` to record the mosaic's data type in the tile index. For example, run `gdaltindex -ot UInt16 mosaic.gpkg tile.tif`.

### Streaming XYZ output

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.11 lets `gdal2xyz` write to VSI paths, including standard output. Pipe the XYZ records to another program with `python -m osgeo_utils.gdal2xyz dem.tif /vsistdout/`.

### Tiling after COG materialization

*Source: `3.13.2`.*

A `tile` step can consume the result of `materialize --format COG` without an intermediate output filename.

```sh
gdal raster pipeline read input.tif '!' materialize --format COG '!' tile tiles
```

### WebP output from gdal2tiles

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.6 can write WebP tiles. Select the tile driver explicitly with `gdal2tiles.py --tiledriver=WEBP input.tif tiles/`.

### Wildcard inputs to gdal_calc.py

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.5 expands filename wildcards into a three-dimensional NumPy array for an input letter. Quote the pattern so the program receives it, for example `gdal_calc.py -A 'scene-*.tif' --calc='numpy.mean(A,axis=0)' --outfile=mean.tif` to average aligned rasters across files.

### Zonal statistics output

*Source: `3.13.0`.*

`gdal raster zonal-stats` accepts `--output-layer` and `--include-geom`. Set `--include-field=ALL` or `--include-field=NONE` to control which zone attributes are carried into the result.
