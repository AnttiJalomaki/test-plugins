# Cartography, Labeling, Layouts, and Profiles

## Symbols, styles, and annotations

### Symbol rendering extent buffer (3.42)

Set a symbol's extent buffer to include features outside the canvas whose rendered symbols extend into view. For example, a point outside the canvas can still render the visible portion of a geometry generator's `buffer(@geometry, 7)` polygon.

### Blank segments in line symbols (4.0)

Use the blank-segment map tool to suppress markers or hashes along selected stretches of individual features. The segments are stored in a data-defined field or auxiliary field, and can be created with two clicks, resized by dragging an endpoint, or removed with **Delete**.

### Marker and hash line placement (4.2)

Marker and hash line symbol layers accept separate start and end trim distances. Add, move, rotate, or delete individual extra markers or hashes, which inherit the symbol layer's style, selection state, and visibility.

### Transferring all layer styles (4.0)

Use **Copy All Styles** in a layer's context menu and **Paste All Styles** on another layer to transfer every named style definition in one operation.

### Shared selective masking presets (4.0)

Under **Mask Sources**, create a named preset and select it on each layer that should share those sources. Editing its checked sources updates every linked layer, while **Custom** stores sources on the individual layer.

### Editing selected annotations (4.0)

Hold **Shift** in the annotation selection tool to toggle items in the selection. Move selected items by mouse or keyboard, delete them, or use the handles to resize or rotate them.

### Resizing rotated annotations (2026-11-qgis-release-notes)

Drag a rotated corner handle to resize an annotation while keeping the opposite corner fixed on screen. The edit operation that sets the resulting bounds is `QgsAnnotationItemEditOperationSetItemBounds`.

## Label formatting and placement

### Raster pixel labels (3.42)

Label pixels from a selected raster band using the normal labeling engine, including overlap handling, priority, z-index, text effects, and number formatting through `QgsNumericFormat`. Labels can be restricted by map scale or on-screen pixel size and can show values resampled over neighboring pixels.

### Custom label tab stops (3.42)

Set a list of tab-stop distances in the label's text format to space successive tab stops unevenly.

### Backgrounds in HTML labels (3.42)

Use `background-color` or `background-image` on block or inline elements in straight labels, for example `<span style="background-color: #fff">Station</span>`. Image backgrounds use `url(...)` with a local path, HTTP URL, or embedded base64 data, and HTML backgrounds render above the label's background shape and below buffers and shadows.

### Margins in HTML labels (3.42)

Block elements such as `div` and `p` accept margins in points, with negative values allowed only for the bottom margin. For example, `<div style="margin: 5pt 0pt -2pt 0pt">Station</div>` sets a positive top margin and a negative bottom margin.

### Line height in HTML labels (3.42)

Use points or percentages for `line-height` in HTML labels, for example `<div style="line-height: 120%">Station<br>Entrance</div>`.

### Label margins and duplicate suppression (3.44)

A vector layer's label margin keeps labels from other layers as well as its own labels at least that distance away. **Prevent duplicate labels** suppresses matching text within the configured distance across all layers, using case-sensitive comparisons.

### Whitespace in curved-label collisions (4.0)

Enable **Ignore label whitespace when detecting collisions** to let other labels or obstacles overlap spaces and tabs in curved labels. By default whitespace participates in collision detection, and the option supports a data-defined override.

### Splitting labels across multipart features (4.0)

Select **Split label text lines over parts** to assign one line of text per geometry part after applying **Wrap on character**, with excess lines dropped. The other modes label only the largest part or repeat the same text on every part.

### Curved label placement modes (4.0)

For curved labels on line layers, use a data-defined placement mode to stretch character spacing, stretch word spacing, or place characters at successive vertices. Vertex placement follows the local line angle and the label's offset, and drops characters when it runs out of vertices.

### Selected-feature label buffers (2026-11-qgis-release-notes)

Labels rendered for selected features use a buffer in the layer's selection color, including on label-only layers using the null symbol renderer.

### Live labels during geometry edits (2026-11-qgis-release-notes)

Moving, offsetting, rotating, scaling, or simplifying a feature shows a live label preview alongside the original placement. Final placement also accounts for obstacles and other labels, so it can differ from the preview.

## Temporal rasters and map scale

### Fixed raster date and time (3.44)

In a raster layer's temporal properties, choose the fixed date/time mode to use one timestamp as both ends of the layer's temporal range.

### Accumulating temporal raster pixels (4.0)

In a raster layer's temporal properties, enable **Accumulate pixels** in **Represent temporal values** mode to keep earlier pixels visible as the temporal controller advances.

### Project scale calculation method (3.44)

Choose the top, middle, bottom, or horizontal average of the map extent, or **Scale at equator** for a degree-based CRS. The project method supplies the default for new layout scale bars and affects `@map_scale`, scale-dependent visibility, and map rendering in Processing and QGIS Server. The equatorial method always uses the equator's latitude.

## Layout labels, legends, and scale bars

### Fitting a layout label to its text (3.42)

Double-click a layout label's resize handle to fit the item to its text while keeping the opposite side fixed. Double-clicking the bottom-right handle, for example, keeps the top-left corner anchored.

### Layout legend wrapping (3.44)

Set **Auto-wrap after** on a layout legend to wrap legend text at a fixed width in millimeters.

### Layout legend synchronization (4.0)

The layout legend's synchronization modes are **Synchronize to All Project Layers**, **Synchronize to Visible Layers**, and **Manual Layer Selection**, and **Reset** rebuilds the legend in the selected mode. Visible-layer mode uses layer visibility from the linked map or project tree regardless of map extent, and is the default for new legends unless changed in **Options → Layout**.

### Automatic layout legend inclusion (4.0)

Clear **Include automatically in print layout legend items** in a layer's **Legend** properties to omit a vector, raster, mesh, or point cloud layer from automatic legends. The setting is on by default.

### Layout scale bar unit placement (2026-11-qgis-release-notes)

Place the unit label relative to the bar or the first or last distance label, or prefix or suffix every distance label with the unit.

## Layout maps, charts, pictures, and PDF export

### Data-defined layout grid annotation visibility (4.0)

A grid annotation visibility expression can use `@grid_axis`, `@grid_number`, and the per-axis `@grid_count` and one-based `@grid_index`. This expression hides the first and last annotations on each axis.

```qgis
@grid_index > 1 AND @grid_index < @grid_count
```

### Atlas map frames and coverage rendering (4.0)

Use atlas frame clipping to reshape a layout map item's frame to the current polygon atlas feature. A separate atlas option limits coverage layer rendering to the current feature.

### Data-driven layout charts (4.0)

Add a chart item to a print or atlas layout, choose a source layer, and choose a chart type such as pie, bar, or line. Define each series with X and Y expressions and an optional filter, and set source feature order to control the order in bar and line charts.

### Layout charts from layer symbology (4.2)

A layout chart can derive X categories from the source vector renderer and optionally use its symbol colors. Leave the series blank to count matching features, or set a Y expression to sum its values within each category.

### Shape clipping for layout pictures (4.2)

In the picture item's properties, enable clipping and select a shape item to mask the picture. The picture source can be static or driven by an atlas feature.

### Layer-tree export in Geospatial PDFs (4.2)

In a print layout with unlocked map layers, export a Geospatial PDF using the project layer tree to preserve nested groups, layer names, order, and visibility, including initially hidden layers. Group layers become single PDF layers, and one export option controls feature attributes for the entire tree.

### Localized project and layer metadata (4.0)

The project translation system can translate supported project and layer metadata values used in layout labels and map decorations.

## Elevation profiles and controller

### Project-stored elevation profiles (4.0)

Elevation profiles are saved in the project and can be reopened after loading it. Use the **Elevation Profile Manager** to view, rename, or remove saved profiles.

### Elevation profile layer synchronization (4.0)

Enable **Synchronize Layers to Project** in a profile's settings to follow the main project layer tree, including groups and order, as it changes. Synchronization is off by default.

### Per-layer elevation profile tolerance (3.42)

Set a vector layer's `custom tolerance` elevation property to override the global tolerance from the elevation profile widget for that layer.

### Elevation profile subsection indicators (3.44)

Mark subsection boundaries with vertical lines in the Elevation Profile view or in profile items in print layouts. The indicators can use custom symbology.

### Elevation profile scale ratio (4.0)

Set the distance-to-elevation scale ratio in profile settings and enable the plot's lock to use that ratio while zooming. The default locked ratio is 1:1.

### Fixed scales for layout elevation profiles (2026-11-qgis-release-notes)

Choose **Fixed Scales** to set distance and elevation axis scales independently, with an optional minimum elevation that anchors the vertical axis. Use **Manual Ranges** to enter the distance and elevation bounds directly.

### Continuous point cloud elevation profiles (4.0)

Render a point cloud profile as a continuous elevation line and increase the tolerance if the profile samples too few points.

### Elevation profiles in 3D (4.2)

Enable **Show Profile in 3D Views** in the profile plot settings to display the profile using the data's minimum and maximum Z values along the profile curve. Moving the cursor over the plot highlights its corresponding position in 3D.

### Elevation controller limits and defaults (2026-11-qgis-release-notes)

Set elevation limits from the current layer or all project layers in the controller settings. Without a project-defined range, the controller starts with rounded limits from canvas layers, using elevation band statistics for rasters. The slider snaps to round steps and nearby significant layer elevations.

### Elevation controller API (2026-11-qgis-release-notes)

Use `QgsElevationControllerWidget::setMapCanvas()` to supply the current layer and the canvas layers used to initialize the limits. Use `QgsElevationUtils::calculateZRangeForLayers()` to calculate the elevation range for a list of layers.
