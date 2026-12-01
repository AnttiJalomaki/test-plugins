# Polygon Conversion and Containment

## Experimental coverage modes

`polygonToCellsExperimental` covers a polygon by cell centers, fully contained
cells, cells that overlap it at any point, or cells whose bounding boxes overlap
it (4.2.0). The C flags are:

| Coverage | Flag | Value |
| --- | --- | --- |
| Cell center | `CONTAINMENT_CENTER` | 0 |
| Fully contained cell | `CONTAINMENT_FULL` | 1 |
| Any overlap | `CONTAINMENT_OVERLAPPING` | 2 |
| Bounding-box overlap | `CONTAINMENT_OVERLAPPING_BBOX` | 3 |

Include `<h3api.h>` to use the public C `ContainmentMode` enum for
`polygonToCellsExperimental` (4.2.1).

### Size and allocate a C result

Call `maxPolygonToCellsSizeExperimental` with the same polygon, resolution, and
flag to obtain an upper bound. Allocate a zeroed `H3Index` buffer, and pass its
capacity in elements to `polygonToCellsExperimental`. Both calls return
`E_SUCCESS` on success. The caller frees the returned buffer in this example
(4.2.0).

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

### Binding forms

The documented bindings take the mode in different forms (4.2.0):

- Python accepts a `LatLngPoly` or `LatLngMultiPoly` in
  `h3.h3shape_to_cells_experimental(shape, res, contain="overlap")`. Valid modes
  are `center` (default), `full`, `overlap`, and `bbox_overlap`.
- JavaScript uses
  `h3.polygonToCellsExperimental(polygon, res, h3.POLYGON_TO_CELLS_FLAGS.containmentOverlapping)`
  for overlap. The optional fourth argument is `isGeoJson`.
- Java takes `(points, holes, flags, res)` in `polygonToCellsExperimental` for
  numeric indexes and `polygonToCellExperimentalAddresses` for strings. For
  overlap, pass `PolygonToCellsFlags.containment_overlapping`.
- Go takes `(polygon, res, containmentMode, maxNumCellsReturn)` in
  `h3.PolygonToCellsExperimental`. Modes are `h3.ContainmentCenter`,
  `h3.ContainmentFull`, `h3.ContainmentOverlapping`, and
  `h3.ContainmentOverlappingBbox`.
- DuckDB accepts the same four mode strings as Python as the third argument to
  `h3_polygon_wkt_to_cells_experimental` and
  `h3_polygon_wkb_to_cells_experimental`. Append `_string` to either function name
  for string indexes.

The sizing helper is exposed in C. For shell scripts, the available fill command
is the center-based `h3 polygonToCells`; see
[CLI automation and native packaging](cli-and-packaging.md).

## Polygon sizing fixes

`maxPolygonToCellsSizeExperimental` can return a size estimate for very thin or
degenerate polygons without the previously unbounded runtime. This includes
polygons whose vertices all lie on the same latitude
(`2026-11-uber-h3-release-notes`).

The unreleased fix for `maxPolygonToCellsSize` avoids signed integer overflow
when summing the input polygon's vertex counts (`changelog`).

## Compact resolution-1 cells

`compactCells` handles large sets of resolution-1 cells, including the complete
resolution-1 grid (4.2.0).

## Convert cells to polygon outlines in C

In H3 4.5.0, `cellsToMultiPolygon` is internal to the C library. C callers use the
public `cellsToLinkedMultiPolygon` function to convert cells to polygon outlines
(`changelog`).

`cellsToLinkedMultiPolygon` returns explicit errors for these inputs (4.5.0):

| Input | Error |
| --- | --- |
| Invalid cells | `E_CELL_INVALID` |
| Mixed resolutions | `E_RES_MISMATCH` |
| Duplicate cells | `E_DOMAIN` |

Check the return code before using the output polygon.

`destroyLinkedMultiPolygon` is safe to call twice on the same linked multipolygon
(4.5.0).

## Python polygon result type

`h3.cells_to_h3shape(cells)` returns a `LatLngPoly` when the outline is a single
polygon and a `LatLngMultiPoly` otherwise. Pass `tight=False` to always get a
`LatLngMultiPoly` (`regions-api`).

```python
import h3

outline = h3.cells_to_h3shape(["872830828ffffff", "87283082effffff"], tight=False)
```

For CLI JSON or WKT outlines and file input, see
[CLI automation and native packaging](cli-and-packaging.md).
