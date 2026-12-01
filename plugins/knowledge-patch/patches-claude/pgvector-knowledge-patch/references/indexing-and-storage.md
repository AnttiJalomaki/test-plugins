# Indexing and Storage

## Recreate IVFFlat indexes after affected upgrades

When upgrading from 0.2.7 or 0.3.0 to 0.3.1 or later, recreate every existing
IVFFlat index after the upgrade to ensure all rows are indexed
(batch `0.8.0-update-2`).

## IVFFlat builds on 32-bit systems

Upgrade to pgvector 0.8.6 or later before building IVFFlat indexes on 32-bit
systems. This release fixes a buffer overflow during index creation
(batch `0.8.6`).

## Shared memory for parallel HNSW builds

When raising `maintenance_work_mem` for a parallel HNSW build in a container,
set Docker's `--shm-size` to at least that value to avoid a build failure
(batch `current-reference`).

## Hosted index-build resource settings

The default `maintenance_work_mem` depends on compute size. Before an HNSW or
IVFFlat build, set it for the session to roughly the index build's working-set
size, capped at 50–60% of available RAM. Raise
`max_parallel_maintenance_workers` from its default of 2 toward the available
CPU count as needed, subject to `max_parallel_workers` (8) and
`max_worker_processes` (10). See the hosted service's
[compute-dependent settings](https://neon.com/docs/reference/compatibility#parameter-settings-that-differ-by-compute-size)
(batch `hosted-deployment`).

For example, on a 7 CU compute with 28 GB of RAM:

```sql
SET maintenance_work_mem = '10 GB';
SET max_parallel_maintenance_workers = 7;
```

## Default storage for vector columns

pgvector 0.6.0 changed the default storage strategy for `vector` from
`EXTENDED` to `EXTERNAL`. PostgreSQL can store large values out of line
without compressing them (batch `0.8.0-update-2`).

## Direct array casts to sparsevec

pgvector 0.8.0 can cast a numeric array directly to `sparsevec`. The array
length determines the vector dimension, and zero entries are omitted from
storage (batch `0.8-guide`).

```sql
SELECT ARRAY[0, 1, 0, 2]::sparsevec;
```

Starting in 0.8.6, casting an array to `sparsevec` rejects inputs that exceed
the type's limit on nonzero elements. An array that cast successfully on an
older release can now raise an error (batch `0.8.0-update-2`).

## Comparisons across vector dimensions

Starting in 0.7.0, comparison operators accept `vector` values with different
dimensions (batch `0.8.0-update-2`).

```sql
SELECT '[1,2]'::vector = '[1,2,3]'::vector;
```

## Euclidean norm function names

Use `vector_norm()` for `vector` and `l2_norm()` for `halfvec` and `sparsevec`.
Both functions return `double precision` (batch `current-reference`).

```sql
SELECT vector_norm('[3,4]'::vector),
       l2_norm('[3,4]'::halfvec),
       l2_norm('{1:3,2:4}/2'::sparsevec);
```

## Vector averages with no matching rows

Starting in pgvector 0.8.7, an ungrouped `avg(embedding)` query returns SQL
`NULL` when its filter matches no rows (batch `2026-10-pgvector-release-notes`).
