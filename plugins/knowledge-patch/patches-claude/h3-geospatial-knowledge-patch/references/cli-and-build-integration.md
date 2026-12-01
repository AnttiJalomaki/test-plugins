# CLI and native build integration

## Polygon filling and outlines

The center-based `h3 polygonToCells` accepts a target resolution from 0 to 15
and `[lat, lng]` pairs through these input forms (4.2.0):

| Input | Argument |
| --- | --- |
| Inline polygon, up to 1,500 characters | `--polygon` |
| Polygon from a file | `--file` |
| Polygon from stdin | `--file --` |

It emits JSON by default or one cell per line with `--format newline`.
Use `h3 maxPolygonToCellsSize` with the same polygon and resolution inputs
to obtain an upper bound. Use `h3 cellsToMultiPolygon` to convert a set of
cells to JSON or WKT outlines (4.2.0).

```sh
h3 polygonToCells -r 7 -f newline   -p '[[37.813319,-122.408987],[37.719806,-122.354474],[37.815157,-122.479877]]'
h3 cellsToMultiPolygon -c 872830828ffffff,87283082effffff -f wkt
```

`h3 cellsToMultiPolygon` accepts up to 100 hexadecimal cells inline with
`--cells`. Use `--file <filename>` for larger sets or `--file --` to read
cells from stdin (regions-api).

```sh
h3 cellsToMultiPolygon --file cells.txt
```

## Directed-edge arguments and output

### Flags and predicates

Use these argument flags (4.5.0):

| Commands | Input flags |
| --- | --- |
| `areNeighborCells`, `cellsToDirectedEdge` | `-o` and `-d` |
| `isValidDirectedEdge`, `getDirectedEdgeOrigin`, `getDirectedEdgeDestination`, `directedEdgeToCells` | `-c` for the edge index |

The two predicates, `areNeighborCells` and `isValidDirectedEdge`, default to
JSON booleans and return `1` or `0` with `-f numeric`.

```sh
h3 isValidDirectedEdge -c 115283473fffffff -f numeric  # 1
```

### Unquoted indexes in pipelines

`h3 originToDirectedEdges -c <cell>` lists outgoing edges as a JSON array by
default. Use `-f newline` for one unquoted index per line. The same format
works with `cellsToDirectedEdge`, `getDirectedEdgeOrigin`,
`getDirectedEdgeDestination`, and `directedEdgeToCells` (directed-edge-api).

```sh
h3 originToDirectedEdges -c 85283473fffffff -f newline
h3 directedEdgeToCells -c 115283473fffffff -f newline
```

### Boundary formats

`h3 directedEdgeToBoundary` takes the edge index with `-c`. It defaults to a
JSON array of `[lat, lng]` pairs. `-f newline` puts each latitude and longitude
on its own line. The command help lists `-f wkt` for WKT `POLYGON` output
(4.5.0).

```sh
h3 directedEdgeToBoundary -c 115283473fffffff -f newline
```

## Constructing cell indexes

The CLI infers resolution from the digit count. If `-r` is supplied, it must
equal that count (4.4.0).

```sh
h3 constructCell -b 73 -d 1,2,3  # "839253fffffffff"
```

Pass `--format newline` to emit a bare cell index for shell pipelines
(inspection-api).

```sh
h3 constructCell -b 0 -d 0 --format newline
```

See [Traversal and indexes](traversal-and-indexes.md) for digit inspection,
validation, reversing edges, grid rings, and disk distance-group separators.

## Numeric output and argument errors

These executable behaviors are documented in
2026-11-uber-h3-release-notes:

- `h3 stringToInt` preserves all 16 hexadecimal digits of an index, including
  directed-edge and vertex indexes.
- `h3 gridDistance` prints the number of grid steps in decimal. Parse its
  output in base 10.
- The `h3` executable exits with a nonzero status for unknown arguments,
  missing required arguments, and missing or unparseable argument values.

## Native library integration

### Library installation directory

The CMake install uses `CMAKE_INSTALL_LIBDIR` to choose where to install H3
library files (since 4.2.0).

```sh
cmake -S . -B build -DCMAKE_INSTALL_LIBDIR=lib64
```

### Compiler and linker flags

H3 provides `h3.pc`. Use the `h3` pkg-config module to obtain compiler and
linker flags for the installed C library (since 4.5.0).

```sh
pkg-config --cflags --libs h3
```

### Custom memory-management functions

The `H3_MEMORY_PREFIX` CMake option, introduced in 3.6.4, configures H3 to use
replacement memory-management functions with the specified prefix
(changelog).

```sh
cmake -S . -B build -DH3_MEMORY_PREFIX=my_
```
