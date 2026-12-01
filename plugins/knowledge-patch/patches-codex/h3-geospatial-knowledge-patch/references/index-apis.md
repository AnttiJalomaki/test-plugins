# Index Inspection, Construction, and Validation

## Read index digits

`getIndexDigit` reads a digit at position 1–15 from a cell, directed edge, or vertex
index. Position 1 is the resolution-1 digit. A valid cell returns `7` for unused
positions beyond its resolution (4.4.0).

The C inspection reference documents `H3Error getIndexDigit(H3Index h, int res, int *out)`. Declare the output variable using the type in your installed `<h3api.h>`. [Inspection API](https://h3geo.org/docs/api/inspection/#getindexdigit)

| Binding | Call or overload |
| --- | --- |
| Java | `getIndexDigit(h, res)` for `long` or `String` |
| JavaScript | `h3.getIndexDigit(h, res)` |
| Python | `h3.get_index_digit(h, res)` |
| Go | `cell.IndexDigit(res)` |
| DuckDB | `h3_get_index_digit(h, res)` |

```sh
h3 getIndexDigit -c 85283473fffffff -r 6  # 7 for this resolution-5 cell
```

## Construct a cell from digits

In C, `constructCell(res, baseCellNumber, digits, &cell)` takes a resolution from
0 to 15, a base cell from 0 to 121, and an array of `res` integers from 0 to 6 in
resolution order. The digit pointer may be `NULL` at resolution 0 (4.4.0).

```c
const int digits[] = {1, 2, 3};
H3Index cell;
H3Error err = constructCell(3, 73, digits, &cell);
```

On `E_SUCCESS`, `cell` holds the constructed index.

| Invalid input | Error |
| --- | --- |
| Resolution | `E_RES_DOMAIN` |
| Base cell | `E_BASE_CELL_DOMAIN` |
| Digit value | `E_DIGIT_DOMAIN` |
| Pentagon base cell whose first nonzero digit is `1` | `E_DELETED_DIGIT` |

Java exposes `constructCell(base, digits[, res])` for numeric indexes and
`constructCellAddress(base, digits[, res])` for strings. Supply digits as a
`List<Integer>`.

JavaScript exposes `h3.constructCell(base, digits[, res])`. DuckDB exposes
`h3_construct_cell(base, digits[, res])` and
`h3_construct_cell_string(base, digits[, res])`.

```sh
h3 constructCell -b 73 -d 1,2,3  # "839253fffffffff"
```

The CLI infers resolution from the digit count. If `-r` is supplied, it must equal
that count (4.4.0).

Pass `--format newline` to emit a bare cell index for shell pipelines
(`inspection-api`):

```sh
h3 constructCell -b 0 -d 0 --format newline
```

## Validate supported index types

The C predicate `int isValidIndex(H3Index h)` returns `1` for a valid cell,
directed edge, or vertex and `0` otherwise. Java exposes `boolean isValidIndex`
for `long` and `String` indexes, and DuckDB exposes `h3_is_valid_index(h)` (4.4.0).

The CLI exposes `h3 isValidIndex` for scripts accepting a mix of cell,
directed-edge, and vertex indexes (`2026-11-uber-h3-release-notes`).

## Additional C identifiers

The release notes also list `H3_INDEX_INVALID` and `H3_ERROR_END` among the new C
identifiers (4.4.0).

## Collect sparse face lists in C

Use `maxFaceCount(cell, &capacity)` to size the `int` buffer for
`getIcosahedronFaces(cell, faces)`. After a successful call, scan all `capacity`
entries and skip `-1` values to collect the intersected face numbers
(`inspection-api`).

## Area and coordinate precision

`cellAreaRads2`, `cellAreaKm2`, and `cellAreaM2` correct an underestimate for cells
that cross the antimeridian. At resolutions 12 and finer, affected areas could
previously be several percent too small (`2026-11-uber-h3-release-notes`).

`cellToLatLng` and `cellToBoundary` return latitudes accurate to within a few units
in the last place, including near the poles
(`2026-11-uber-h3-release-notes`).
