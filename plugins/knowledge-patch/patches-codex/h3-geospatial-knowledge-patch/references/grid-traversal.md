# Grid Traversal and Directed Edges

## Pentagon-safe grid rings

`gridRing` returns the cells exactly `k` grid steps from the origin, even when
traversal encounters pentagon distortion. `gridRingUnsafe` can fail when it
encounters that distortion (4.3.0).

In C, use `maxGridRingSize(k, &capacity)` to size a zero-initialized `H3Index`
buffer. The maximum is one cell at `k == 0` and `6 * k` cells for positive `k`.
Skip zero entries after a successful call to `gridRing`.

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

The documented ring bindings are:

| Binding | Call or overload |
| --- | --- |
| Java | `gridRing` on `long` returns `List<Long>`; on `String` returns `List<String>` |
| JavaScript | `h3.gridRing(index, k)` |
| Go | `cell.GridRing(k)` |
| DuckDB | `h3_grid_ring(h, k)` |

In the shell:

```sh
h3 gridRing -k 1 -c 85283473fffffff
```

Passing a negative `k` to `gridRing` no longer causes an out-of-bounds write
(`2026-11-uber-h3-release-notes`).

## Unsafe disk traversal and result grouping

### Java distance groups

Java exposes `gridDiskDistancesUnsafe` through `gridDiskUnsafe`, which returns
lists of cells grouped by distance. The `Long` overload returns
`List<List<Long>>`; the `String` overload returns `List<List<String>>`. Both
declare `PentagonEncounteredException` (`traversal-api`).

```java
List<List<String>> rings = h3.gridDiskUnsafe("85283473fffffff", 2);
```

### C bulk disk output

`gridDisksUnsafe(origins, count, k, out)` writes a flat array grouped in input-cell
order, then by increasing grid distance within each group. The order of cells at
the same distance is unspecified. Check for `E_SUCCESS` before using output,
because traversal can fail when it encounters pentagon distortion
(`traversal-api`).

For CLI distance groups and blank-line separators, see
[CLI automation and native packaging](cli-and-packaging.md).

## Paths between cells

`gridPathCells` supports bidirectional path search between the supplied endpoints
(4.5.0).

In Go, call `start.GridPath(end)` on the starting cell to use the `gridPathCells`
operation (`traversal-api`).

## Reverse a directed edge

`H3Error reverseDirectedEdge(H3Index edge, H3Index *out)` writes the edge with its
origin and destination swapped. An invalid directed-edge index returns an error
(4.5.0).

| Binding | Call or overload |
| --- | --- |
| Java | `reverseDirectedEdge(edge)` for `long` and `String` |
| JavaScript | `h3.reverseDirectedEdge(edge)` |
| Python | `h3.reverse_directed_edge(edge)` |
| Go | `edge.Reverse()` |
| DuckDB | `h3_reverse_directed_edge(edge)` |

```sh
h3 reverseDirectedEdge -e 115283473fffffff  # "115283477fffffff"
```

## Directed-edge endpoint vertices

Use `edgeToVertexes` to obtain the two H3 vertex indexes at the ends of a directed
edge (`2026-11-uber-h3-release-notes`).

## JavaScript boundary coordinate order

Pass `true` as the second argument to `h3.directedEdgeToBoundary` for `[lng, lat]`
pairs. The default order is `[lat, lng]` (`directed-edge-api`).

```js
h3.directedEdgeToBoundary('115283473fffffff', true)
```

For CLI edge flags, predicate output, unquoted indexes, and boundary output, see
[CLI automation and native packaging](cli-and-packaging.md).
