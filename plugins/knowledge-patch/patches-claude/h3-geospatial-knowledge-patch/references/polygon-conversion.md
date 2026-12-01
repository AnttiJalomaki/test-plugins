# Polygon conversion and linked polygon output

## Experimental containment modes

Since 4.2.0, use `polygonToCellsExperimental` to cover a polygon by cell
centers, fully contained cells, cells overlapping it at any point, or cells
whose bounding boxes overlap it.

| Coverage | C flag | Value |
| --- | --- | --- |
| Cell centers | `CONTAINMENT_CENTER` | 0 |
| Fully contained cells | `CONTAINMENT_FULL` | 1 |
| Cells overlapping at any point | `CONTAINMENT_OVERLAPPING` | 2 |
| Cells whose bounding boxes overlap | `CONTAINMENT_OVERLAPPING_BBOX` | 3 |

The public `ContainmentMode` enum is available from `<h3api.h>` for this C
operation (since 4.2.1).

### C sizing and allocation

Call `maxPolygonToCellsSizeExperimental` with the same polygon, resolution,
and flag to obtain an upper bound. Allocate a zeroed `H3Index` buffer and
pass its capacity in elements to `polygonToCellsExperimental`. Both calls
return `E_SUCCESS` on success. The caller frees the returned buffer in this
example (4.2.0):

```c
#include <stdlib.h>
#include <h3api.h>

H3Index *cover(const GeoPolygon *polygon, int res, int64_t *capacity) {
    const uint32_t mode = CONTAINMENT_OVERLAPPING;
    if (maxPolygonToCellsSizeExperimental(polygon, res, mode, capacity) != E_SUCCESS)
        return NULL;

    H3Index *cells = calloc(*capacity, sizeof(*cells));
    if (cells == NULL)
        return NULL;

    if (polygonToCellsExperimental(polygon, res, mode, *capacity, cells) == E_SUCCESS)
        return cells;

    free(cells);
    return NULL;
}
```

The sizing helper is exposed in C. The shell fill command is the center-based
`h3 polygonToCells` (4.2.0).

### Binding argument and mode mapping

The documented bindings take the mode in different forms (4.2.0):

- **Python:** `h3.h3shape_to_cells_experimental(shape, res, contain="overlap")`
  accepts a `LatLngPoly` or `LatLngMultiPoly`. Valid modes are `center`
  (default), `full`, `overlap`, and `bbox_overlap`.
- **JavaScript:**
  `h3.polygonToCellsExperimental(polygon, res, h3.POLYGON_TO_CELLS_FLAGS.containmentOverlapping)`
  selects overlap. The optional fourth argument is `isGeoJson`.
- **Java:** both `polygonToCellsExperimental` for numeric indexes and
  `polygonToCellExperimentalAddresses` for strings take
  `(points, holes, flags, res)`. Use
  `PolygonToCellsFlags.containment_overlapping` for overlap.
- **Go:** `h3.PolygonToCellsExperimental` takes
  `(polygon, res, containmentMode, maxNumCellsReturn)`. Modes are
  `h3.ContainmentCenter`, `h3.ContainmentFull`, `h3.ContainmentOverlapping`, and
  `h3.ContainmentOverlappingBbox`.
- **DuckDB:** `h3_polygon_wkt_to_cells_experimental` and
  `h3_polygon_wkb_to_cells_experimental` accept `center`, `full`, `overlap`, or
  `bbox_overlap` as their third argument. Append `_string` to either function
  name for string indexes.

### Thin, degenerate, and very large polygons

`maxPolygonToCellsSizeExperimental` can return a size estimate for very thin
or degenerate polygons without the previously unbounded runtime. This
includes polygons whose vertices all lie on the same latitude
(2026-11-uber-h3-release-notes).

The unreleased fix for `maxPolygonToCellsSize` avoids signed integer overflow
when summing the input polygon's vertex counts (changelog).

## C polygon outlines and ownership

In H3 4.5.0, `cellsToMultiPolygon` is internal to the C library. C callers use
the public `cellsToLinkedMultiPolygon` to convert cells to polygon outlines
(changelog). The shell command `h3 cellsToMultiPolygon` converts cells to
JSON or WKT outlines (4.2.0); see
[CLI and build integration](cli-and-build-integration.md) for its input forms.

### Conversion errors

`cellsToLinkedMultiPolygon` returns explicit errors for these inputs
(since 4.5.0):

| Input | Error |
| --- | --- |
| Invalid cells | `E_CELL_INVALID` |
| Mixed resolutions | `E_RES_MISMATCH` |
| Duplicate cells | `E_DOMAIN` |

Check the return code before using the output polygon.

### Repeated cleanup

`destroyLinkedMultiPolygon` is safe to call twice on the same linked
multipolygon (since 4.5.0).

## Python outline result type

`h3.cells_to_h3shape(cells)` returns a `LatLngPoly` when the outline is a single
polygon and a `LatLngMultiPoly` otherwise. Pass `tight=False` to always get a
`LatLngMultiPoly` (regions-api).

```python
import h3

outline = h3.cells_to_h3shape(["872830828ffffff", "87283082effffff"], tight=False)
```

## Area and latitude precision

`cellAreaRads2`, `cellAreaKm2`, and `cellAreaM2` correct an underestimate for
cells that cross the antimeridian. At resolutions 12 and finer, affected
areas could previously be several percent too small
(2026-11-uber-h3-release-notes).

`cellToLatLng` and `cellToBoundary` return latitudes accurate to within a few
units in the last place, including near the poles
(2026-11-uber-h3-release-notes).
