# CLI Automation and Native Packaging

## Argument errors and numeric output

The `h3` executable exits with a nonzero status for unknown arguments, missing
required arguments, and missing or unparseable argument values
(`2026-11-uber-h3-release-notes`).

`h3 stringToInt` preserves all 16 hexadecimal digits of an index, including
directed-edge and vertex indexes (`2026-11-uber-h3-release-notes`).

`h3 gridDistance` prints the number of grid steps in decimal. Parse its output in
base 10 (`2026-11-uber-h3-release-notes`).

For `h3 isValidIndex`, `h3 getIndexDigit`, and `h3 constructCell`, see
[Index APIs](index-apis.md).

## Fill polygons and convert cell sets

### Center-based polygon fill

`h3 polygonToCells` takes a target resolution from 0 to 15 and accepts `[lat, lng]`
pairs. It is the available center-based polygon fill command for shell scripts
(4.2.0).

| Input source | Option |
| --- | --- |
| Inline polygon, up to 1,500 characters | `--polygon` |
| File | `--file` |
| Standard input | `--file --` |

Output is JSON by default; `--format newline` emits one cell per line.

```sh
h3 polygonToCells -r 7 -f newline   -p '[[37.813319,-122.408987],[37.719806,-122.354474],[37.815157,-122.479877]]'
```

Use `h3 maxPolygonToCellsSize` with the same polygon and resolution inputs to get
an upper bound (4.2.0).

### Cell outlines

`h3 cellsToMultiPolygon` converts a set of cells to JSON or WKT outlines (4.2.0).

```sh
h3 cellsToMultiPolygon -c 872830828ffffff,87283082effffff -f wkt
```

The command accepts up to 100 hexadecimal cells inline with `--cells`. Use
`--file <filename>` for larger sets or `--file --` to read cells from stdin
(`regions-api`).

```sh
h3 cellsToMultiPolygon --file cells.txt
```

## Directed-edge arguments and output

### Command flags

Use these flags for directed-edge commands (4.5.0):

| Commands | Index arguments |
| --- | --- |
| `areNeighborCells`, `cellsToDirectedEdge` | `-o` and `-d` |
| `isValidDirectedEdge`, `getDirectedEdgeOrigin`, `getDirectedEdgeDestination`, `directedEdgeToCells` | `-c` |
| `directedEdgeToBoundary` | `-c` |
| `reverseDirectedEdge` | `-e` |

`areNeighborCells` and `isValidDirectedEdge` default to JSON booleans and return
`1` or `0` with `-f numeric`.

```sh
h3 isValidDirectedEdge -c 115283473fffffff -f numeric  # 1
```

### Unquoted edge and cell indexes

`h3 originToDirectedEdges -c <cell>` lists outgoing edges as a JSON array by
default. Use `-f newline` for one unquoted index per line. The same format works
with `cellsToDirectedEdge`, `getDirectedEdgeOrigin`, `getDirectedEdgeDestination`,
and `directedEdgeToCells` (`directed-edge-api`).

```sh
h3 originToDirectedEdges -c 85283473fffffff -f newline
h3 directedEdgeToCells -c 115283473fffffff -f newline
```

### Boundary output

`h3 directedEdgeToBoundary` takes the edge index with `-c`. It defaults to a JSON
array of `[lat, lng]` pairs. With `-f newline`, each latitude and longitude goes on
its own line. The command help lists `-f wkt` for WKT `POLYGON` output (4.5.0).

```sh
h3 directedEdgeToBoundary -c 115283473fffffff -f newline
```

## Preserve CLI disk-distance groups

`h3 gridDiskDistances` defaults to a JSON array of rings whose outer indexes are
the corresponding grid distances. With `-f newline`, it prints one cell per line
and an extra blank line between rings. Preserve the blank lines when parsing the
distance groups (`traversal-api`).

```sh
h3 gridDiskDistances -c 85283473fffffff -k 2 -f newline
```

For the `h3 gridRing` command and traversal bindings, see
[Grid traversal and directed edges](grid-traversal.md).

## Configure and discover the native library

### Installation directory

The CMake install uses `CMAKE_INSTALL_LIBDIR` to choose where to install H3 library
files (4.2.0):

```sh
cmake -S . -B build -DCMAKE_INSTALL_LIBDIR=lib64
```

### Replacement allocators

The `H3_MEMORY_PREFIX` CMake option, introduced in 3.6.4, configures H3 to use
replacement memory-management functions with the specified prefix (`changelog`):

```sh
cmake -S . -B build -DH3_MEMORY_PREFIX=my_
```

### pkg-config discovery

H3 provides `h3.pc`. Use the `h3` module to obtain compiler and linker flags for
the installed C library (4.5.0):

```sh
pkg-config --cflags --libs h3
```
