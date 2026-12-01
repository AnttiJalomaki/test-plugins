# Coordinate-Operation Selection

## Compound CRSs and height transformations

### Height transformations from a compound CRS

Since PROJ 9.1.0, transforming from a compound CRS to a 2D CRS skips the vertical transformation. Use `cs2cs --3d` to promote the 2D CRS when you need the height transformation, for example `cs2cs --3d EPSG:4326+5773 EPSG:4326`.

### Helmert transformations with compound CRSs (9.6.0)

`createOperations()` uses a 2D Helmert transformation when either the source or target CRS is compound.

### Compound-to-geographic operation selection (9.6.1)

PROJ filters out unsuitable candidate transformations when looking up operations from a compound CRS to a geographic CRS.

### Compound-to-geographic operation selection (9.8.0)

PROJ can apply the vertical transformation from `PNG94 / PNGMG94 zone 54 + Kumul 34 height` to `WGS 84 (G2139)`. During operation selection, it excludes 2D-only transformations between the interpolation 3D CRS and the target 3D CRS.

### Compound CRS operation selection across vertical units (9.7.0)

`createOperations()` handles the case of two compound CRSs with different vertical units where one CRS uses `TOWGS84`.

### Equivalent vertical CRSs in compound operations (9.7.1)

`createOperations()` can find operations between compound CRSs whose equivalent vertical CRS definitions differ in representation.

### Horizontal CRS handling in compound operations (proj-9.7.1-tagged-news)

When finding coordinate operations between two compound CRSs, `createOperations()` now handles an additional case involving the horizontal CRS (#4582).

### Belgian to Dutch compound CRS transformation (2026-09-osgeo-proj-release-notes)

`createOperations()` can again select the optimal transformation from BD72 + Ostend height to Amersfoort + NAP height.

## Datums, realizations, and operation accuracy

### Transformations between NAD83(CSRS) realizations (9.6.1)

For transformations between NAD83(CSRS) realizations, `createOperations()` avoids routing through plain NAD83.

### Transformations between ETRF and WGS 84 realizations (proj-9.6.0-tagged-news)

PROJ 9.6.0 improves transformations between different realizations of ETRF and between different realizations of WGS 84. The coordinate operation selected for an existing CRS pair in either family may change after upgrading.

### Transformations between ETRS89 national datums (9.8.0)

PROJ extends the handling previously specific to `ETRS89-NOR [EUREF89]` to other ETRS89 national datums. `createCoordinateOperation()` can report different accuracy estimates for concatenated operations within ETRS89.

### Geodetic operation selection across datum definitions (2026-09-osgeo-proj-release-notes)

`createOperations()` may select different operations between a geodetic CRS based on a datum ensemble and a geodetic CRS based on another datum.

### Equal-accuracy operation selection

Starting in PROJ 8.1.0, when two candidate operations have equal accuracy and one area of use contains the other, `proj_trans()` and `cs2cs` prefer the operation with the smaller area.

## Geoid models and vertical transformation paths

### Geoid model operation selection (9.6.0)

For a `PROJ {grid_name}` geoid model, `createOperations()` uses the vertical datum to select a matching operation.

### Geoid models across vertical CRS units (9.6.1)

`getGeoidModels()` can match vertical CRSs that share a datum even when they use different units.

### Vertical transformations through a shared datum (9.8.1)

PROJ can chain vertical transformations through an intermediate vertical CRS that shares a datum with an endpoint. For example, it can use Caspian height when finding a transformation from Baltic 1977 height (`EPSG:5705`) to Caspian depth (`EPSG:5706`).

### Vertical CRS accuracy

PROJ 7.2.0 adds an `ACCURACY` option to `proj_create_vertical_crs_ex()`. You can supply an explicit accuracy or let PROJ derive it from a recognized grid name. [C API reference](https://proj.org/en/stable/development/reference/functions.html#c.proj_create_vertical_crs_ex)

## Extent selection and visualization

### CRS extents for concatenated operations (9.8.0)

`CRS_EXTENT_USE=NONE` now disables use of CRS extents for concatenated operations as well.

### Visualization normalization of axis swaps (9.8.0)

`normalizeForVisualization()` skips extent checks for axis-swap operations.

## Coordinate epochs and time-dependent operations

### Observation time in Helmert and deformation operations

PROJ 6.0.0 removes `+t_obs` from Helmert and deformation definitions. Supply the observation time with the coordinate, or use `+dt` for a fixed time interval in a deformation definition.

### Missing time in array transformations

Starting in PROJ 6.2.1, `proj_trans_generic()` sets the coordinate time to `HUGE_VAL` when the caller supplies no time values.

### Required time on input coordinates

PROJ 9.5.0 adds `proj_coordoperation_requires_per_coordinate_input_time()` to check whether a coordinate operation needs a time value on each input coordinate. The release also adds `PROJ_ERR_COORD_TRANSFM_MISSING_TIME` for missing coordinate time.

### Changing the coordinate epoch in NAD83(CSRS)

PROJ 9.4.0 supports point motion operations that transform coordinates between observation epochs in NAD83(CSRS).

### Epochs in time-dependent transformations (9.8.1)

PROJ sets the epoch in additional time-dependent transformation scenarios that previously left it unset.

### Dynamic CRS detection and epoch warnings (2026-09-osgeo-proj-release-notes)

Use `proj_crs_is_dynamic()` to test whether a CRS is dynamic. `cs2cs` now warns when a dynamic source or target CRS is used without its coordinate epoch.

## Grid and TIN transformation methods

### Grid shifts in a projected CRS

Starting in PROJ 9.4.0, `+proj=gridshift` accepts grids referenced in a projected CRS and supports `easting_offset` and `northing_offset` corrections. PROJ 9.5.0 enables use of those projected grids with `PROJ_NETWORK=ON`.

### Hydroid height grid bands

PROJ 9.2.1 accepts the band description `hydroid_height` in grids used by `vgridshift` and `gridshift`.

### EPSG vertical grid interpolation (9.6.0)

The EPSG method “Vertical Offset by Grid Interpolation (asc)” now maps to `+proj=vgridshift`.

### Cartesian Grid Offsets

PROJ 9.5.0 supports the EPSG Cartesian Grid Offsets operation method (EPSG:9656) and imports the corresponding operation records.

### EPSG TIN interpolation methods (9.6.0)

PROJ now supports the EPSG methods “Cartesian Grid Offsets by TIN Interpolation (JSON)” and “Vertical Offset by TIN Interpolation (JSON)”.

### TIN coverage and JSON size

Starting in PROJ 8.2.0, `tinshift` offers a fallback that uses the closest triangle for points outside all triangles. In 9.2.1 the maximum size for a TIN JSON file increases to 100 MB. [TIN shift reference](https://proj.org/en/stable/operations/transformations/tinshift.html#tinshift)

### GeoPackage input for TIN shifts (2026-09-osgeo-proj-release-notes)

In PROJ 9.9.0, `tinshift` accepts triangulated irregular networks (TINs) stored in GeoPackage files.

## Helmert, affine, and seismic transformations

### Convention for 2D Helmert operations

Starting in PROJ 7.1.1, 2D Helmert operations can omit `+convention`.

### Full-matrix coordinate frame rotations (9.6.0)

PROJ now supports the EPSG methods “Coordinate Frame rotation full matrix (geocen)” and “Coordinate Frame rotation full matrix (geog2D)”.

### Seismic bin grid operations (2026-09-osgeo-proj-release-notes)

PROJ supports the seismic bin grid operation methods `EPSG:9666` and `EPSG:1049`.

### Linear 3D affine conversions in the C API (2026-09-osgeo-proj-release-notes)

Use `proj_create_linear_3D_affine_parametric_conversion()` to construct a linear 3D affine parametric conversion.

## ITRF transformation resources

### ITRF97 transformation parameters (9.6.0)

The `ITRF2014` file corrects an ITRF97 parameter, which can change results for transformations using that entry.

### ITRF2020 transformation parameters

PROJ 9.5.0 supplies the `ITRF2020` resource file with transformation parameters from ITRF2020 to other ITRF realizations and with ITRF2020 plate motion models.
