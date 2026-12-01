# Maps and sets

The guidance in this reference is attributed to 0.9.0.

## Update map and set imports

Import `FnvIndexMap`, `Bucket`, `Entry`, `OccupiedEntry`, `VacantEntry`, and
`Pos` from `heapless::index_map`. Its iterator types are now `Iter`, `IterMut`,
`Keys`, `Values`, and `ValuesMut`.

Import `FnvIndexSet` from `heapless::index_set`, which also provides the
renamed `Iter` type.

## Access entries by position and truncate a map

`IndexMap::get_index` and `get_index_mut` access entries by position.
Use `truncate` to keep only the first entries up to the requested length.

## Compare maps with different value types

`IndexMap` and `LinearMap` can compare maps with different value types when
the left-hand value type implements `PartialEq` for the right-hand value type.

## Iterate a linear map

`LinearMap` implements `IntoIterator` for use in `for` loops.
