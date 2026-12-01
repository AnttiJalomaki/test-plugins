# Maps, sets, and history buffers

## Update map and set imports

Import `FnvIndexMap`, `Bucket`, `Entry`, `OccupiedEntry`, `VacantEntry`, and
`Pos` from `heapless::index_map` (since 0.9.0). Its iterator types are now
`Iter`, `IterMut`, `Keys`, `Values`, and `ValuesMut`.

Import `FnvIndexSet` from `heapless::index_set`, which also provides the
renamed `Iter` type.

## Access index map entries by position

`IndexMap::get_index` and `get_index_mut` access entries by position
(since 0.9.0). Use `truncate` to keep only the first entries up to the
requested length.

## Compare maps with different value types

`IndexMap` and `LinearMap` can compare maps with different value types when
the left-hand value type implements `PartialEq` for the right-hand value
type (since 0.9.0).

## Iterate a linear map

`LinearMap` implements `IntoIterator` for use in `for` loops (since 0.9.0).

## Update history buffer imports and storage names

Import `HistoryBuf` and `HistoryBufView` from the renamed `history_buf`
module (since 0.9.0). The storage types are now `OwnedHistoryBufStorage`
and `ViewHistoryBufStorage`.

## Access and serialize retained history

Use `oldest`, `oldest_index`, and `recent_index` to locate the ends of the
retained history (since 0.9.0).

`OldestOrdered` supports reverse iteration, and `HistoryBuf` supports
Serde serialization and deserialization.
