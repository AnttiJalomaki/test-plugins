# Rendering and labeling

## Symbol extents, line placement, and shared styles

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

## Label placement, collisions, and selections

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

## Text formatting and HTML labels

### Custom label tab stops (3.42)

Set a list of tab-stop distances in the label's text format to space successive tab stops unevenly.

### Backgrounds in HTML labels (3.42)

Use `background-color` or `background-image` on block or inline elements in straight labels, for example `<span style="background-color: #fff">Station</span>`. Image backgrounds use `url(...)` with a local path, HTTP URL, or embedded base64 data, and HTML backgrounds render above the label's background shape and below buffers and shadows.

### Margins in HTML labels (3.42)

Block elements such as `div` and `p` accept margins in points, with negative values allowed only for the bottom margin. For example, `<div style="margin: 5pt 0pt -2pt 0pt">Station</div>` sets a positive top margin and a negative bottom margin.

### Line height in HTML labels (3.42)

Use points or percentages for `line-height` in HTML labels, for example `<div style="line-height: 120%">Station<br>Entrance</div>`.

## Raster labels, temporal rendering, and vector fields

### Raster pixel labels (3.42)

Label pixels from a selected raster band using the normal labeling engine, including overlap handling, priority, z-index, text effects, and number formatting through `QgsNumericFormat`. Labels can be restricted by map scale or on-screen pixel size and can show values resampled over neighboring pixels.

### Fixed raster date and time (3.44)

In a raster layer's temporal properties, choose the fixed date/time mode to use one timestamp as both ends of the layer's temporal range.

### Accumulating temporal raster pixels (4.0)

In a raster layer's temporal properties, enable **Accumulate pixels** in **Represent temporal values** mode to keep earlier pixels visible as the temporal controller advances.

### Raster vector field renderer (2026-11-qgis-release-notes)

`QgsRasterVectorFieldRenderer` draws arrows, streamlines, traces, and wind barbs from separate X and Y bands or from one band containing integer-encoded cardinal directions. The single-band mode ignores values outside its encoding scheme.
