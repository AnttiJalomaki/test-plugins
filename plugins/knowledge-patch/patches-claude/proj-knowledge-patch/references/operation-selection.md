# Coordinate Operation Selection

## Compound and vertical CRSs

### Height transformation when the target is 2D

Since PROJ 9.1.0, transforming from a compound CRS to a 2D CRS skips the vertical transformation. Use `cs2cs --3d` to promote the 2D CRS when you need the height transformation, for example `cs2cs --3d EPSG:4326+5773 EPSG:4326`.

### Helmert transformations involving a compound CRS

(9.6.0) `createOperations()` uses a 2D Helmert transformation when either the source or target CRS is compound.

### Compound-to-geographic candidate selection

(9.6.1) PROJ filters out unsuitable candidate transformations when looking up operations from a compound CRS to a geographic CRS.

(9.8.0) PROJ can apply the vertical transformation from `PNG94 / PNGMG94 zone 54 + Kumul 34 height` to `WGS 84 (G2139)`. During operation selection, it excludes 2D-only transformations between the interpolation 3D CRS and the target 3D CRS.

### Vertical units and equivalent vertical definitions

(9.7.0) `createOperations()` handles the case of two compound CRSs with different vertical units where one CRS uses `TOWGS84`.

(9.7.1) `createOperations()` can find operations between compound CRSs whose equivalent vertical CRS definitions differ in representation.

### Horizontal CRS handling

(proj-9.7.1-tagged-news) When finding coordinate operations between two compound CRSs, `createOperations()` now handles an additional case involving the horizontal CRS (#4582).

### Geoid model lookup and operation selection

(9.6.0) For a `PROJ {grid_name}` geoid model, `createOperations()` uses the vertical datum to select a matching operation.

(9.6.1) `getGeoidModels()` can match vertical CRSs that share a datum even when they use different units.

### Vertical transformations through a shared datum

(9.8.1) PROJ can chain vertical transformations through an intermediate vertical CRS that shares a datum with an endpoint. For example, it can use Caspian height when finding a transformation from Baltic 1977 height (`EPSG:5705`) to Caspian depth (`EPSG:5706`).

### Belgian to Dutch compound transformations

(2026-09-osgeo-proj-release-notes) `createOperations()` can again select the optimal transformation from BD72 + Ostend height to Amersfoort + NAP height.

## Datums, realizations, and epochs

### ETRF and WGS 84 realizations

(proj-9.6.0-tagged-news) PROJ 9.6.0 improves transformations between different realizations of ETRF and between different realizations of WGS 84. The coordinate operation selected for an existing CRS pair in either family may change after upgrading.

### NAD83(CSRS) realization routing and epoch changes

(9.6.1) For transformations between NAD83(CSRS) realizations, `createOperations()` avoids routing through plain NAD83.

PROJ 9.4.0 supports point motion operations that transform coordinates between observation epochs in NAD83(CSRS).

### ETRS89 national datums and reported accuracy

(9.8.0) PROJ extends the handling previously specific to `ETRS89-NOR [EUREF89]` to other ETRS89 national datums. `createCoordinateOperation()` can report different accuracy estimates for concatenated operations within ETRS89.

### Geodetic datum and datum-ensemble operation selection

(2026-09-osgeo-proj-release-notes) `createOperations()` may select different operations between a geodetic CRS based on a datum ensemble and a geodetic CRS based on another datum.

### Setting epochs in time-dependent transformations

(9.8.1) PROJ sets the epoch in additional time-dependent transformation scenarios that previously left it unset.

### Observation time in Helmert and deformation definitions

PROJ 6.0.0 removes `+t_obs` from Helmert and deformation definitions. Supply the observation time with the coordinate, or use `+dt` for a fixed time interval in a deformation definition.

## Operation preferences, extent checks, and errors

### Equal-accuracy candidates

Starting in PROJ 8.1.0, when two candidate operations have equal accuracy and one area of use contains the other, `proj_trans()` and `cs2cs` prefer the operation with the smaller area.

### CRS extents for concatenated operations

(9.8.0) `CRS_EXTENT_USE=NONE` now disables use of CRS extents for concatenated operations as well.

### Required best transformation and unavailable grids

In PROJ 9.2.1, `proj_trans()` sets `PROJ_ERR_COORD_TRANSFM_NO_OPERATION` when `ONLY_BEST=YES` prevents it from falling back after a required grid is unavailable.

### Visualization normalization of axis swaps

(9.8.0) `normalizeForVisualization()` skips extent checks for axis-swap operations.
