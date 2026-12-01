# Grid traversal and index operations

## Pentagon-safe grid rings

`gridRing` returns cells exactly `k` grid steps from the origin, even when
traversal encounters pentagon distortion. `gridRingUnsafe` can fail when it
encounters that distortion (since 4.3.0).

In C, call `maxGridRingSize(k, &capacity)` to size a zero-initialized
`H3Index` buffer. The maximum is one cell at `k == 0` and `6 * k` for positive
`k`. Skip zero entries after a successful call to `gridRing`.

```c
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>
#include <h3api.h>

int main(void) {
    const H3Index origin = UINT64_C(0x85283473fffffff);
    const int k = 1;
    int64_t capacity;
    if (maxGridRingSize(k, &capacity) != E_SUCCESS)
        return EXIT_FAILURE;

    H3Index *ring = calloc(capacity, sizeof(*ring));
    if (ring == NULL)
        return EXIT_FAILURE;

    if (gridRing(origin, k, ring) != E_SUCCESS) {
        free(ring);
        return EXIT_FAILURE;
    }
    for (int64_t i = 0; i < capacity; ++i) {
        if (ring[i] != 0)
            printf("%" PRIx64 "\n", ring[i]);
    }
    free(ring);
    return EXIT_SUCCESS;
}
```

Java overloads `gridRing` for `long` and `String` indexes, returning
`List<Long>` and `List<String>` respectively. Other documented calls are
JavaScript `h3.gridRing(index, k)`, Go `cell.GridRing(k)`, and DuckDB
`h3_grid_ring(h, k)` (4.3.0).

```sh
h3 gridRing -k 1 -c 85283473fffffff
```

Passing a negative `k` to `gridRing` no longer causes an out-of-bounds write
(2026-11-uber-h3-release-notes).

## Disk output layouts

### Java unsafe disks

Java exposes `gridDiskDistancesUnsafe` through `gridDiskUnsafe`, which returns
lists of cells grouped by distance. The `Long` overload returns
`List<List<Long>>`; the `String` overload returns `List<List<String>>`.
Both declare `PentagonEncounteredException` (traversal-api).

```java
List<List<String>> rings = h3.gridDiskUnsafe("85283473fffffff", 2);
```

### C bulk disks

`gridDisksUnsafe(origins, count, k, out)` writes a flat array grouped in
input-cell order, then by increasing grid distance within each group. The
order of cells at the same distance is unspecified. Check for `E_SUCCESS`
before using the output because traversal can fail when it encounters
pentagon distortion (traversal-api).

### CLI distance groups

`h3 gridDiskDistances` defaults to a JSON array of rings whose outer indexes
are the corresponding grid distances. With `-f newline`, it prints one cell
per line and an extra blank line between rings. Preserve the blank lines
when parsing distance groups (traversal-api).

```sh
h3 gridDiskDistances -c 85283473fffffff -k 2 -f newline
```

## Grid paths

`gridPathCells` supports bidirectional path search between the supplied
endpoints (since 4.5.0). In Go, call `start.GridPath(end)` on the starting
cell to use this operation (traversal-api).

## Compaction

`compactCells` handles large sets of resolution-1 cells, including the
complete resolution-1 grid (since 4.2.0).

## Inspect index digits

`getIndexDigit` reads a digit at position 1–15 from a cell, directed edge, or
vertex index. Position 1 is the resolution-1 digit, and a valid cell returns
`7` for unused positions beyond its resolution (since 4.4.0).

The C inspection reference documents `H3Error getIndexDigit(H3Index h, int res, int *out)`. Declare the output variable using the type in your installed `<h3api.h>`. [Inspection API](https://h3geo.org/docs/api/inspection/#getindexdigit)

Java accepts a `long` or `String` index in `getIndexDigit(h, res)`. The other
documented calls are JavaScript `h3.getIndexDigit(h, res)`, Python
`h3.get_index_digit(h, res)`, Go `cell.IndexDigit(res)`, and DuckDB
`h3_get_index_digit(h, res)` (4.4.0).

```sh
h3 getIndexDigit -c 85283473fffffff -r 6  # 7 for this resolution-5 cell
```

## Construct cells from digits

In C, `constructCell(res, baseCellNumber, digits, &cell)` takes a resolution
from 0 to 15, a base cell from 0 to 121, and an array of `res` integers from
0 to 6 in resolution order. The digit pointer may be `NULL` at resolution 0
(since 4.4.0).

```c
const int digits[] = {1, 2, 3};
H3Index cell;
H3Error err = constructCell(3, 73, digits, &cell);
```

On `E_SUCCESS`, `cell` holds the constructed index. Invalid resolution,
base-cell, and digit values return `E_RES_DOMAIN`, `E_BASE_CELL_DOMAIN`, and
`E_DIGIT_DOMAIN` respectively. A pentagon base cell returns `E_DELETED_DIGIT`
if its first nonzero digit is `1`.

Java exposes `constructCell(base, digits[, res])` for numeric indexes and
`constructCellAddress(base, digits[, res])` for strings, with digits supplied
as a `List<Integer>`. JavaScript exposes `h3.constructCell(base, digits[, res])`.
DuckDB exposes `h3_construct_cell(base, digits[, res])` and
`h3_construct_cell_string(base, digits[, res])` (4.4.0).

See [CLI and build integration](cli-and-build-integration.md) for inferred
resolution, explicit resolution checks, and unquoted CLI output.

## Validate supported index types

The C predicate `int isValidIndex(H3Index h)` returns `1` for a valid cell,
directed edge, or vertex and `0` otherwise. Java exposes
`boolean isValidIndex` for `long` and `String` indexes, and DuckDB exposes
`h3_is_valid_index(h)` (since 4.4.0).

The CLI exposes `h3 isValidIndex` for scripts accepting a mix of cell,
directed-edge, and vertex indexes (2026-11-uber-h3-release-notes).

### Additional C identifiers

The 4.4.0 release notes list `H3_INDEX_INVALID` and `H3_ERROR_END` among the
new C identifiers.

## Sparse face lists in C

Use `maxFaceCount(cell, &capacity)` to size the `int` buffer for
`getIcosahedronFaces(cell, faces)`. After a successful call, scan all
`capacity` entries and skip `-1` values to collect the intersected face
numbers (inspection-api).

## Directed-edge operations

### Reverse an edge

`H3Error reverseDirectedEdge(H3Index edge, H3Index *out)` writes the edge
with its origin and destination swapped. An invalid directed-edge index
returns an error (since 4.5.0).

The directed-edge reference documents Java `reverseDirectedEdge(edge)` for
`long` and `String`, JavaScript `h3.reverseDirectedEdge(edge)`, Python
`h3.reverse_directed_edge(edge)`, Go `edge.Reverse()`, and DuckDB
`h3_reverse_directed_edge(edge)` (4.5.0).

```sh
h3 reverseDirectedEdge -e 115283473fffffff  # "115283477fffffff"
```

### Endpoint vertices

Use `edgeToVertexes` to obtain the two H3 vertex indexes at the ends of a
directed edge (2026-11-uber-h3-release-notes).

### JavaScript boundary coordinate order

Pass `true` as the second argument to `h3.directedEdgeToBoundary` for GeoJSON
`[lng, lat]` pairs. The default order is `[lat, lng]` (directed-edge-api).

```js
h3.directedEdgeToBoundary('115283473fffffff', true)
```
