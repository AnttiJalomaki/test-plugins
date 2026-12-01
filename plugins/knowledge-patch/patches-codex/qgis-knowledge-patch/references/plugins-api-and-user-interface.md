# Plugins, APIs, and User Interface

## Plugin compatibility and API removals

### QGIS 4 Ready version ranges (qgis4-plugin-migration)

The plugin repository lists a plugin as QGIS 4 Ready when either `qgisMinimumVersion` or `qgisMaximumVersion` is at least `4.0`. Omitting the maximum limits compatibility to the major version line of the minimum, so keep the existing minimum and set an explicit maximum to advertise both QGIS 3 and QGIS 4 support.

```ini
[general]
qgisMinimumVersion=3.22
qgisMaximumVersion=4.99
```

### Removal of `supportsQt6` (qgis4-plugin-migration)

QGIS core dropped support for the temporary `supportsQt6=True` field. Remove it from `metadata.txt` and declare compatibility through the version fields.

### Plugin upload compatibility report (qgis4-plugin-migration)

On upload, the plugin repository runs `pyqgis4-checker` and reports affected files and lines in the **Qt6 Check** tab. The report is advisory, and a plugin version with an eligible range appears in QGIS 4 Ready after approval.

### Removed Processing widget wrappers (2026-11-qgis-release-notes)

Plugins using the removed deprecated `WidgetWrapper` subclasses must migrate to the C++ Processing GUI API. [QEP 427](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-427-remove-deprecated-processing-gui-api.md)

### QGIS application lifecycle calls (3.42)

The running QGIS application blocks `initQgis()` and `exitQgis()` calls. Plugins and console scripts can use the application's existing QGIS session.

## Profiles, startup, and embedded code

### Settings and profile migration

(4.0) QGIS 4 uses a separate settings store and includes migration from QGIS 3 settings.

(4.2) On first startup, QGIS 4 copies the loaded QGIS 3 profile once, and later changes to each profile are independent. Point automated installers, profile-management scripts, and enterprise deployments at the QGIS 4 settings directory.

### Selecting a qgis_process profile (2026-11-qgis-release-notes)

Use `--profile NAME` to load an existing Desktop profile and `--profiles-path PATH` (or `-S PATH`) to set the parent of `profiles/`, overriding `QGIS_CUSTOM_CONFIG_PATH`. With only a profiles path, QGIS uses the default recorded in that root's `profiles.ini`, and an unknown explicit profile name exits with status 1.

```sh
qgis_process --profiles-path "/srv/qgis config" --profile batch --help
```

### Welcome page and startup projects (2026-11-qgis-release-notes)

The startup settings control welcome-page visibility independently of opening a project template or reloading the last project.

### Multiple project template directories (2026-11-qgis-release-notes)

Configure multiple project template directories to combine local and shared templates. The welcome page shows them as separate sections, and the template submenu appears once any configured directory contains a template.

### Project trust for embedded Python (4.0)

Use the project trust dialog to preview and control execution of embedded macros, expression functions, actions, and attribute form initialization code. Settings can allow or deny execution by project or path.

## Application extension and development tools

### Application themes from plugins (4.0)

Plugins can supply application themes and custom application styles through the plugin API.

### Custom layer tree nodes (4.0)

Use `QgsLayerTreeCustomNode` to represent application objects such as elevation profile sources in a layer tree that also contains layers and groups.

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

### Processing actions in custom menus and toolbars (4.2)

Add a Processing algorithm to a user-defined menu or toolbar to open its parameter and execution dialog directly.

### Nominatim country filter (3.44)

To restrict results in the Nominatim Geocoder Locator, set the country filter to comma-separated two-letter codes such as `de,fr`.

### Topocentric CRS origin (4.2)

Select a topocentric CRS in the CRS selector to enable the widget for setting the projection's origin.

## Forms, attributes, and editing

### Value Relation sorting (3.42)

The Value Relation widget can sort choices by a specified field and reverse the sort order.

### Copying form widget configurations (3.42)

Use the **Available Widgets** context menu in vector layer properties to copy a widget configuration and paste it onto another field. The source and destination can be in different layers or QGIS instances.

### Attribute form designer field names and aliases (3.44)

The **Available Widgets** and **Form Layout** panels can switch between field names and aliases. The drag-and-drop designer's search filters both panels by name or alias, and Form Layout highlights orphan fields.

### Per-field merge policies (3.44)

In **Layer Properties → Attributes Form → Policies**, set how **Merge Features** prepopulates each field. Numeric fields can use sum, geometry-weighted average, minimum, or maximum, and other policies can use the QGIS default, unset the field for a provider default, set NULL, or take the value from the largest geometry by line length, polygon area, or multipoint part count.

### Remembered attribute form values (4.0)

Use the pin on an attribute form field to toggle whether its last captured value is reused. Form configuration controls session-level reuse, the default pin state, and whether reuse is disabled for the whole layer.

### Editing attributes from QML forms (2026-11-qgis-release-notes)

The attribute form's QML widget can edit the current feature and react to changes in `currentFormFeature` and in the form's editable state.

### Raw attribute values on the clipboard (4.0)

Use **Copy Raw Cell Content** in an attribute table or the Identify Results interface to copy the source value before locale formatting, display expressions, or foreign-key label substitution.

### Renaming a saved scratch layer (4.0)

When saving a scratch layer to a GeoPackage under a different name, use the message bar prompt to rename the layer in the layer tree as well.

### Feature arrays along a line (4.0)

The map tool for copying features in an array along a line supports point, line string, and polygon features.

### Bézier digitizing and export (4.0)

Use the poly-Bézier/freeform digitizing mode to create NURBS curves, dragging to add an anchor with handles and using **Alt+click** to reset its handles. When writing to OGR, `QgsVectorFileWriter` converts NURBS curves to line strings.

### Area and perimeter while digitizing (4.0)

The Advanced Digitizing floater can show area and total length or perimeter using Cartesian or ellipsoidal measurements. CAD construction uses Cartesian coordinates, so the ellipsoidal display can differ from the construction measurements.

## PyQGIS geometry and data interchange

### Direct GEOS access from PyQGIS (3.42)

Use `from qgis.core import QgsGeos` to access GEOS-specific functionality beyond the base `QgsGeometryEngine` interface.

### Dimensional NumPy geometry coordinates (3.42)

`QgsGeometry.as_numpy()` can return XYZ, XYM, or XYZM coordinates according to the input geometry. Code that unpacks or reshapes the coordinates must account for the extra ordinates.

### Shapely geometry conversion (3.44)

Use `QgsGeometry.from_shapely()` to convert a Shapely geometry into a `QgsGeometry`.

```python
from qgis.core import QgsGeometry
from shapely.geometry import Point

geometry = QgsGeometry.from_shapely(Point(12, 34))
```

### Vector layers as GeoPandas dataframes (4.0)

Use `layer.as_geopandas()` on a `QgsVectorLayer` to convert geometries and attributes to a GeoDataFrame. GeoPandas must be installed in QGIS's Python environment.

### Raster calculator CRS keyword (3.42)

The PyQGIS `QgsRasterCalculator` constructor accepts the `outputCrs` keyword argument.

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

## Expressions and templates

### CRS expression functions (3.44)

`crs_from_text()` accepts an authority identifier, WKT, or a PROJ string and returns a CRS. `crs_to_authid()` returns the authority identifier for a CRS.

```qgis
crs_to_authid(crs_from_text('EPSG:4326'))
```

### Spatial equality in expressions (4.0)

Use `equals(geometry1, geometry2)` to compare two geometries directly using the same spatial equality test as `overlay_equals`.

```qgis
equals(geom_from_wkt('LINESTRING (0 0, 1 1)'), geom_from_wkt('LINESTRING (1 1, 0 0)'))
```

### Magnetic field expressions (4.0)

`magnetic_declination` reports degrees east of north, and `magnetic_inclination` reports degrees down from horizontal. `magnetic_declination_rate_of_change` and `magnetic_inclination_rate_of_change` report degrees per year.

### Decimal degree components (4.0)

`extract_degrees()` truncates toward zero, `extract_minutes()` returns unsigned whole minutes, and `extract_seconds()` returns unsigned, potentially fractional seconds. For example, `array(extract_degrees(-73.375), extract_minutes(-73.375), extract_seconds(-73.375))` returns the components `[-73, 22, 30]`.

### Time zone objects in expressions (4.0)

Create an IANA time zone with `timezone_from_id()`, retrieve a datetime's zone with `get_timezone()`, and get its IANA ID with `timezone_id()`. `convert_timezone()` preserves the instant when changing zones, while `set_timezone()` preserves the displayed date and time components.

```qgis
convert_timezone(now(), timezone_from_id('Europe/Paris'))
```

### Cubic Bézier expression scaling (4.2)

Use `scale_cubic_bezier()` for cubic Bézier interpolation. QGIS also uses it when converting Mapbox styles with `cubic-bezier` interpolation.

### Separator-aware concatenation (4.2)

`concat_ws()` uses its first argument as the separator and skips NULL values, so `concat_ws(' / ', 'A', NULL, 'B')` returns `'A / B'`. The existing `concat(NULL, NULL)` now returns an empty string.

### Locale-independent layer type expressions (4.2)

`layer_property(layer, 'type')` returns a language-independent type value, so type comparisons can use the same expression across UI languages.

### HTML escaping in inja templates (4.2)

Wrap text in `escape()` to HTML-escape it when rendering an inja template, for example `{{ escape(name) }}`.
