# Expressions and APIs

## Geometry engines and dimensional operations

### Direct GEOS access from PyQGIS (3.42)

Use `from qgis.core import QgsGeos` to access GEOS-specific functionality beyond the base `QgsGeometryEngine` interface.

### Dimensional NumPy geometry coordinates (3.42)

`QgsGeometry.as_numpy()` can return XYZ, XYM, or XYZM coordinates according to the input geometry. Code that unpacks or reshapes the coordinates must account for the extra ordinates.

### Three-dimensional geometry area (4.0)

`QgsGeometry.area3D()` subtracts polygon holes from the exterior surface area and sums areas for collections, polyhedral surfaces, and TIN patches. Points and line strings return zero.

```python
from qgis.core import QgsGeometry

surface = QgsGeometry.fromWkt("POLYGON Z ((0 0 0, 3 0 4, 3 5 4, 0 5 0, 0 0 0))")
area = surface.area3D()  # 25.0
```

### Three-dimensional collinearity (4.0)

`QgsGeometryUtilsBase::pointsAreCollinear()` supports 2D and 3D points. Use `QgsGeometryUtilsBase::points3DAreCollinear()` for an explicitly 3D test.

### Native SFCGAL geometry API (4.0)

`QgsSfcgalEngine` exposes SFCGAL geometry operations in QGIS and handles memory and errors. `QgsSfcgalGeometry` holds the SFCGAL representation for reuse across operations.

### NURBS curves in geometry collections (4.2)

Keep NURBS curves outside `MultiCurve` geometries, which now reject them.

## Geometry and dataframe interoperability

### Shapely geometry conversion (3.44)

Use `QgsGeometry.from_shapely()` to convert a Shapely geometry into a `QgsGeometry`.

```python
from qgis.core import QgsGeometry
from shapely.geometry import Point

geometry = QgsGeometry.from_shapely(Point(12, 34))
```

### Vector layers as GeoPandas dataframes (4.0)

Use `layer.as_geopandas()` on a `QgsVectorLayer` to convert geometries and attributes to a GeoDataFrame. GeoPandas must be installed in QGIS's Python environment.

## Spatial, CRS, and layer expressions

### Spatial equality in expressions (4.0)

Use `equals(geometry1, geometry2)` to compare two geometries directly using the same spatial equality test as `overlay_equals`.

```qgis
equals(geom_from_wkt('LINESTRING (0 0, 1 1)'), geom_from_wkt('LINESTRING (1 1, 0 0)'))
```

### CRS expression functions (3.44)

`crs_from_text()` accepts an authority identifier, WKT, or a PROJ string and returns a CRS. `crs_to_authid()` returns the authority identifier for a CRS.

```qgis
crs_to_authid(crs_from_text('EPSG:4326'))
```

### Locale-independent layer type expressions (4.2)

`layer_property(layer, 'type')` returns a language-independent type value, so type comparisons can use the same expression across UI languages.

## Magnetic fields and angular components

### Magnetic field expressions (4.0)

`magnetic_declination` reports degrees east of north, and `magnetic_inclination` reports degrees down from horizontal. `magnetic_declination_rate_of_change` and `magnetic_inclination_rate_of_change` report degrees per year.

### Decimal degree components (4.0)

`extract_degrees()` truncates toward zero, `extract_minutes()` returns unsigned whole minutes, and `extract_seconds()` returns unsigned, potentially fractional seconds. For example, `array(extract_degrees(-73.375), extract_minutes(-73.375), extract_seconds(-73.375))` returns the components `[-73, 22, 30]`.

## Time zones

### Time zone objects in expressions (4.0)

Create an IANA time zone with `timezone_from_id()`, retrieve a datetime's zone with `get_timezone()`, and get its IANA ID with `timezone_id()`. `convert_timezone()` preserves the instant when changing zones, while `set_timezone()` preserves the displayed date and time components.

```qgis
convert_timezone(now(), timezone_from_id('Europe/Paris'))
```

## Interpolation, strings, and template escaping

### Cubic Bézier expression scaling (4.2)

Use `scale_cubic_bezier()` for cubic Bézier interpolation. QGIS also uses it when converting Mapbox styles with `cubic-bezier` interpolation.

### Separator-aware concatenation (4.2)

`concat_ws()` uses its first argument as the separator and skips NULL values, so `concat_ws(' / ', 'A', NULL, 'B')` returns `'A / B'`. The existing `concat(NULL, NULL)` now returns an empty string.

### HTML escaping in inja templates (4.2)

Wrap text in `escape()` to HTML-escape it when rendering an inja template, for example `{{ escape(name) }}`.

## Application interfaces and developer tools

### Open a named Message Log tab (3.44)

Use `iface.openMessageLog("My Plugin")` to open the Message Log on a plugin or provider tab. An unknown tab name opens the panel on its current tab.

### Python console API help (3.42)

Press **F1** to open API help in the **Debugging and Development** panel. It looks up selected text first, then the word under the pointer if enabled in settings, then the word at the text cursor.

### GPS tracking in PyQGIS (3.44)

`iface.gpsTools()` exposes `QgsAppGpsTools`, which can create a vector feature from the current GPS track. Setting the GPS track line symbol updates the application setting and the current track's appearance.

```python
from qgis.core import QgsLineSymbol

gps_tools = iface.gpsTools()
gps_tools.setGpsTrackLineSymbol(QgsLineSymbol.createSimple({"line_color": "255,0,0,255"}))
gps_tools.createFeatureFromGpsTrack()
```

### Custom layer tree nodes (4.0)

Use `QgsLayerTreeCustomNode` to represent application objects such as elevation profile sources in a layer tree that also contains layers and groups.

### Raster calculator CRS keyword (3.42)

The PyQGIS `QgsRasterCalculator` constructor accepts the `outputCrs` keyword argument.
