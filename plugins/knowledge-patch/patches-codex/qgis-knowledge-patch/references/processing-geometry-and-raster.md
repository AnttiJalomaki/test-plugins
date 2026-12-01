# Processing, Geometry, and Raster Workflows

## Algorithm migrations and geometry validation

### Unified Hub distance algorithm (4.0)

Use **Hub distance** for either or both optional point and line outputs. The separate **Distance to nearest hub (points)** and **Distance to nearest hub (line to hub)** algorithms are deprecated.

### Oriented Minimum Bounding Box inputs (3.44)

**Oriented Minimum Bounding Box** now rejects point layers as input.

### Geometry checks and fixes in Processing (3.42)

**Check Geometry** algorithms output a layer of the erroneous features and a point layer with error locations and identifiers such as feature, part, and vertex. **Fix Geometry** algorithms output a corrected layer of the input geometry type and a point layer with the fix status and message at each error location.

### Check Holes area threshold (4.2)

Set the area threshold in **Check Holes** to report holes whose area is at or below the threshold.

### Polygon coverage cleaning (2026-11-qgis-release-notes)

Use **Clean coverage** to remove polygon overlaps and close small gaps in an imperfect coverage. The operation is also exposed through `QgsGeometry` and requires a QGIS build with GEOS 3.14.0 or later.

### NURBS curves in geometry collections (4.2)

Keep NURBS curves outside `MultiCurve` geometries, which now reject them.

## Geometry transformation, filtering, and packaging

### Polygon orientation in Processing (4.0)

`native:forcecw` makes exterior rings clockwise and holes counterclockwise, matching **Force right-hand-rule**. `native:forceccw` assigns the opposite orientations.

### Reprojection of Z coordinates (4.0)

Enable the optional Z transformation in **Reproject layer** to transform feature elevations along with the horizontal coordinates.

### Saving duplicate geometries (4.0)

Set the optional duplicate output in **Delete duplicate geometries** to save the removed features to a separate layer.

### Filtering geometry parts by size (4.0)

**Remove parts by length** and **Remove parts by area** apply the threshold to individual parts. A feature is omitted if none of its parts qualifies, including single-part geometries below the threshold.

### Reprojection and extent filtering in Package Layers (4.0)

Set a destination CRS to reproject the packaged layers, or set **Extent** to include only features intersecting it. A selected layer with zero intersections is still created as an empty GeoPackage layer.

### Optional merge provenance fields (3.42)

**Merge Vector Layers** has a checkbox controlling whether the output receives the `layer` and `path` fields from the input layers. It is enabled by default.

### Concave hulls of polygons (4.2)

**Concave Hull by Feature** accepts polygon and line inputs, and the GEOS concave hull of polygons operation is exposed to PyQGIS. Use **Fill gaps between polygons** to bridge gaps while following the input polygons' outer boundaries and preserving their interiors.

### SFCGAL approximate medial axis (4.0)

Use **Approximate Medial Axis** to produce a line skeleton from a shape. For 3D input it computes the skeleton from the 2D projection.

### Medial axis extension to the boundary (4.2)

With SFCGAL 2.3, enable `extendToEdges` in **Approximate Medial Axis** to extend the endpoints to the input polygon boundary.

### Mesh surface export (3.42)

Use **Mesh: Surface to Polygon** to export a mesh surface as a MultiPolygon.

## Network validation and endpoints

### Network validation outputs (4.0)

**Validate network** checks non-NULL direction values against the configured forward, backward, and both values, and has optional node-to-node and unconnected node-to-segment distance checks. Its first output copies features with invalid directions, and its line output uses an `error` field and joins each problematic node to the closest violation for the corresponding check.

### Network endpoint definitions (4.0)

**Extract network endpoints** can select directed sources and sinks with exclusively outgoing or incoming edges, or select topological dead ends with one distinct neighbor regardless of flow direction.

## Models, batch outputs, and metadata

### Graphical Modeler toolbox and connections (3.44)

Find inputs and algorithms together in the searchable **Toolbox**. Drag one node's output socket onto another node's input socket to wire the model.

### Compatible connections in Model Designer (2026-11-qgis-release-notes)

Drag from a socket and release on the canvas to open a list of compatible algorithms or parameters. Selecting one connects it to the first suitable socket, and dragging from an input socket can suggest upstream parameters.

### Model component configuration (4.0)

Edit model components in the inline configuration panel, or double-click a component to open its configuration dialog.

### Feature counts in the Model Designer (4.0)

Run the model at least once to see counts along vector-layer connections. **View → Show Feature Count** controls their display.

### Live Processing model outputs (4.2)

Connections in the Model Designer show intermediate feature counts as supported steps run, and can display scalar outputs such as numbers or truncated strings. Steps without live reporting show their exact feature counts when the model finishes.

### Temporary batch Processing outputs (3.44)

Batch Processing accepts temporary layer destinations for outputs.

### Naming temporary Processing outputs (4.0)

Assign a layer name to a temporary output in the Processing dialog. The resulting layer keeps the temporary-layer indicator in the layer tree.

### Layer metadata in Processing (3.42)

Use **Copy layer metadata** to copy metadata to a target layer, **Apply layer metadata** and **Export layer metadata** to read and write `.qmd` files, and **Add history metadata** to append a history entry. **Update layer metadata** copies only populated fields to the target, and **Set metadata fields** sets the identifier, parent identifier, title, type, encoding, language, CRS, abstract, or fees.

## Plots and profile images

### Expression-based scatterplot hover text (3.42)

The **Vector layer scatterplot** algorithm accepts a QGIS expression that supplies the text displayed when hovering over a point.

### Processing plot titles and logarithmic axes (3.42)

Scatterplot, Barplot, and Boxplot accept a plot title and axis titles. An empty axis title uses the field name, a single space suppresses the title, and Scatterplot can use a logarithmic scale on either axis.

### Elevation profile images in Processing (3.42)

Generate elevation profile images with the Processing algorithm when building a model that exports plots for multiple profile curves.

## Raster calculation, ranking, and rendering

### Raster Calculator creation options (3.44)

Set output raster creation options in either the standalone **Raster Calculator** dialog or the Processing algorithm dialog.

### Raster rank and NoData handling (3.44)

**Raster rank** selects a value at each cell across input rasters, counting from the lowest value with positive ranks and from the highest with negative ranks. For values `10, 20, 30, 40`, rank `2` gives `20` and rank `-2` gives `30`. By default the algorithm skips NoData and outputs NoData if too few valid values remain, with an alternate mode that propagates NoData from any input.

### Raster grid cell index (2026-11-qgis-release-notes)

**Raster grid cell index** writes each valid cell's zero-based rank by value within a raster. `QgsSortedRasterBlockIndex` exposes the flat, value-sorted index for a `QgsRasterBlock`.

### Zonal raster extrema (3.42)

The raster zonal min/max algorithm outputs one point for the minimum pixel value and one for the maximum pixel value in each input polygon zone.

### Raster band extrema and ties (3.42)

The raster min/max extraction algorithm can output the selected extrema of a band as points at pixel centers. Tied pixels yield only one point per extremum.

### Empty raster attribute table dates (4.2)

QGIS converts empty GDAL DateTime strings in raster attribute tables to NULL. Use a NULL check when filtering for missing timestamps.

### Raster vector field renderer (2026-11-qgis-release-notes)

`QgsRasterVectorFieldRenderer` draws arrows, streamlines, traces, and wind barbs from separate X and Y bands or from one band containing integer-encoded cardinal directions. The single-band mode ignores values outside its encoding scheme.

## Georeferencing, raster exports, and formats

### Georeferencer snapping (3.42)

Use the Georeferencer's snapping options and Advanced Digitizing panel when placing reference points.

### BigTIFF in the Georeferencer (3.42)

Use the Georeferencer's `BIGTIFF` writing option for outputs that need BigTIFF.

### Explicit COG raster export (4.0)

Select the Cloud Optimized GeoTIFF optimization and pyramid options in the raster export or save dialog with GDAL 3.13 or later. In Processing outputs that accept GDAL format flags, use `-of COG` to select the COG driver for a `.tif` or `.tiff` destination.

### Bulk COG conversion (4.0)

Use **Create Cloud Optimized GeoTIFF** with a directory of source rasters to convert the files in bulk.

### GDAL dataset identification (4.0)

Use **Dataset Identification** in the GDAL Processing provider to automate dataset identification and metadata extraction. It requires GDAL 3.13 or later.

### Scale-aware WMS raster extraction (4.0)

When a WMS source is used in **Clip raster by extent** or **Clip raster by mask layer**, set **Reference scale** to preserve scale-dependent styling and labeling and **Service resolution** to match the server DPI, which defaults to 96. The related API adds `QgsProcessingRasterLayerDefinition` and `QgsWmsUtils`.

### XYZ tiles in GeoPackage (2026-11-qgis-release-notes)

Processing can write XYZ raster tiles as a GeoPackage raster tile dataset. GeoPackage and directory tile outputs both support custom tile matrices for non-Web Mercator tilesets.

### Interpolation raster output formats (3.42)

**TIN interpolation** and **IDW interpolation** honor the raster output file extension when selecting a format. For example, use a `.tif` output for GeoTIFF.

## Terrain, hydrology, and interpolation

### Native Wang & Liu sink filling (3.44)

The Wang & Liu sink-filling algorithm is available in the native Processing provider and runs with QGIS out of the box.

### Feature-preserving DEM smoothing (4.0)

Use the feature-preserving raster smoothing algorithm on elevation models to reduce surface roughness while retaining sharp terrain features such as stream banks and breaks in slope.

### Terrain analysis outputs (4.0)

The native slope, aspect, hillshade, and ruggedness index algorithms accept output NoData values and raster creation options.

### Channel networks and drainage basins (2026-11-qgis-release-notes)

Use **Channel network and drainage basins from DEM** to start with just a DEM. Use **Channel network and drainage basins from multiple inputs** when flow direction and Strahler order rasters are already available.

### D8 flow and Strahler order in Processing (2026-11-qgis-release-notes)

The native provider includes standalone **Flow direction** and **Flow connectivity** algorithms. **Strahler order from DEM** computes its own flow directions, while **Strahler order from DEM and flow direction** accepts a precomputed flow-direction raster.

### Upslope contributing areas (2026-11-qgis-release-notes)

Use **Upslope area (from point)** for one target or **Upslope area (from layer)** for the combined contributing area of all targets in a point layer. The **Multiple Maximum Downslope Gradient Based Flow Direction** method in the native port can produce intermediate cell values between 1 and 100.

### Thin plate spline interpolation (2026-11-qgis-release-notes)

**Thin Plate Spline interpolation (global)** fits a single surface through all input points. **Thin Plate Spline interpolation (local)** fits each output cell using nearby points within a maximum search distance.
