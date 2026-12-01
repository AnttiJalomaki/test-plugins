# Layouts, editing, and profiles

## Layout labels, legends, grids, and scale bars

### Fitting a layout label to its text (3.42)

Double-click a layout label's resize handle to fit the item to its text while keeping the opposite side fixed. Double-clicking the bottom-right handle, for example, keeps the top-left corner anchored.

### Layout legend wrapping (3.44)

Set **Auto-wrap after** on a layout legend to wrap legend text at a fixed width in millimeters.

### Layout legend synchronization (4.0)

The layout legend's synchronization modes are **Synchronize to All Project Layers**, **Synchronize to Visible Layers**, and **Manual Layer Selection**, and **Reset** rebuilds the legend in the selected mode. Visible-layer mode uses layer visibility from the linked map or project tree regardless of map extent, and is the default for new legends unless changed in **Options → Layout**.

### Automatic layout legend inclusion (4.0)

Clear **Include automatically in print layout legend items** in a layer's **Legend** properties to omit a vector, raster, mesh, or point cloud layer from automatic legends. The setting is on by default.

### Data-defined layout grid annotation visibility (4.0)

A grid annotation visibility expression can use `@grid_axis`, `@grid_number`, and the per-axis `@grid_count` and one-based `@grid_index`. This expression hides the first and last annotations on each axis.

```qgis
@grid_index > 1 AND @grid_index < @grid_count
```

### Layout scale bar unit placement (2026-11-qgis-release-notes)

Place the unit label relative to the bar or the first or last distance label, or prefix or suffix every distance label with the unit.

## Atlas clipping, pictures, and PDF exports

### Atlas map frames and coverage rendering (4.0)

Use atlas frame clipping to reshape a layout map item's frame to the current polygon atlas feature. A separate atlas option limits coverage layer rendering to the current feature.

### Shape clipping for layout pictures (4.2)

In the picture item's properties, enable clipping and select a shape item to mask the picture. The picture source can be static or driven by an atlas feature.

### Layer-tree export in Geospatial PDFs (4.2)

In a print layout with unlocked map layers, export a Geospatial PDF using the project layer tree to preserve nested groups, layer names, order, and visibility, including initially hidden layers. Group layers become single PDF layers, and one export option controls feature attributes for the entire tree.

## Layout charts

### Data-driven layout charts (4.0)

Add a chart item to a print or atlas layout, choose a source layer, and choose a chart type such as pie, bar, or line. Define each series with X and Y expressions and an optional filter, and set source feature order to control the order in bar and line charts.

### Layout charts from layer symbology (4.2)

A layout chart can derive X categories from the source vector renderer and optionally use its symbol colors. Leave the series blank to count matching features, or set a Y expression to sum its values within each category.

## Feature digitizing and annotations

### Feature arrays along a line (4.0)

The map tool for copying features in an array along a line supports point, line string, and polygon features.

### Bézier digitizing and export (4.0)

Use the poly-Bézier/freeform digitizing mode to create NURBS curves, dragging to add an anchor with handles and using **Alt+click** to reset its handles. When writing to OGR, `QgsVectorFileWriter` converts NURBS curves to line strings.

### Area and perimeter while digitizing (4.0)

The Advanced Digitizing floater can show area and total length or perimeter using Cartesian or ellipsoidal measurements. CAD construction uses Cartesian coordinates, so the ellipsoidal display can differ from the construction measurements.

### Editing selected annotations (4.0)

Hold **Shift** in the annotation selection tool to toggle items in the selection. Move selected items by mouse or keyboard, delete them, or use the handles to resize or rotate them.

### Resizing rotated annotations (2026-11-qgis-release-notes)

Drag a rotated corner handle to resize an annotation while keeping the opposite corner fixed on screen. The edit operation that sets the resulting bounds is `QgsAnnotationItemEditOperationSetItemBounds`.

## Attribute forms, merge policies, and clipboard values

### Value Relation sorting (3.42)

The Value Relation widget can sort choices by a specified field and reverse the sort order.

### Copying form widget configurations (3.42)

Use the **Available Widgets** context menu in vector layer properties to copy a widget configuration and paste it onto another field. The source and destination can be in different layers or QGIS instances.

### Attribute form designer field names and aliases (3.44)

The **Available Widgets** and **Form Layout** panels can switch between field names and aliases. The drag-and-drop designer's search filters both panels by name or alias, and Form Layout highlights orphan fields.

### Per-field merge policies (3.44)

In **Layer Properties → Attributes Form → Policies**, set how **Merge Features** prepopulates each field. Numeric fields can use sum, geometry-weighted average, minimum, or maximum, and other policies can use the QGIS default, unset the field for a provider default, set NULL, or take the value from the largest geometry by line length, polygon area, or multipoint part count.

### Raw attribute values on the clipboard (4.0)

Use **Copy Raw Cell Content** in an attribute table or the Identify Results interface to copy the source value before locale formatting, display expressions, or foreign-key label substitution.

### Remembered attribute form values (4.0)

Use the pin on an attribute form field to toggle whether its last captured value is reused. Form configuration controls session-level reuse, the default pin state, and whether reuse is disabled for the whole layer.

### Editing attributes from QML forms (2026-11-qgis-release-notes)

The attribute form's QML widget can edit the current feature and react to changes in `currentFormFeature` and in the form's editable state.

## Georeferencing and layer naming

### Georeferencer snapping (3.42)

Use the Georeferencer's snapping options and Advanced Digitizing panel when placing reference points.

### BigTIFF in the Georeferencer (3.42)

Use the Georeferencer's `BIGTIFF` writing option for outputs that need BigTIFF.

### Renaming a saved scratch layer (4.0)

When saving a scratch layer to a GeoPackage under a different name, use the message bar prompt to rename the layer in the layer tree as well.

## Elevation profile management and rendering

### Project-stored elevation profiles (4.0)

Elevation profiles are saved in the project and can be reopened after loading it. Use the **Elevation Profile Manager** to view, rename, or remove saved profiles.

### Elevation profile layer synchronization (4.0)

Enable **Synchronize Layers to Project** in a profile's settings to follow the main project layer tree, including groups and order, as it changes. Synchronization is off by default.

### Per-layer elevation profile tolerance (3.42)

Set a vector layer's `custom tolerance` elevation property to override the global tolerance from the elevation profile widget for that layer.

### Continuous point cloud elevation profiles (4.0)

Render a point cloud profile as a continuous elevation line and increase the tolerance if the profile samples too few points.

### Elevation profile subsection indicators (3.44)

Mark subsection boundaries with vertical lines in the Elevation Profile view or in profile items in print layouts. The indicators can use custom symbology.

### Elevation profile scale ratio (4.0)

Set the distance-to-elevation scale ratio in profile settings and enable the plot's lock to use that ratio while zooming. The default locked ratio is 1:1.

### Fixed scales for layout elevation profiles (2026-11-qgis-release-notes)

Choose **Fixed Scales** to set distance and elevation axis scales independently, with an optional minimum elevation that anchors the vertical axis. Use **Manual Ranges** to enter the distance and elevation bounds directly.

### Elevation profiles in 3D (4.2)

Enable **Show Profile in 3D Views** in the profile plot settings to display the profile using the data's minimum and maximum Z values along the profile curve. Moving the cursor over the plot highlights its corresponding position in 3D.

## Elevation controller limits and API

### Elevation controller limits and defaults (2026-11-qgis-release-notes)

Set elevation limits from the current layer or all project layers in the controller settings. Without a project-defined range, the controller starts with rounded limits from canvas layers, using elevation band statistics for rasters. The slider snaps to round steps and nearby significant layer elevations.

### Elevation controller API (2026-11-qgis-release-notes)

Use `QgsElevationControllerWidget::setMapCanvas()` to supply the current layer and the canvas layers used to initialize the limits. Use `QgsElevationUtils::calculateZRangeForLayers()` to calculate the elevation range for a list of layers.
