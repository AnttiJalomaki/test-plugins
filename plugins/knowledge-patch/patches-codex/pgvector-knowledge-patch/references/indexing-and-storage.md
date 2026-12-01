# Indexing and Storage

## Recreate IVFFlat indexes after older upgrades

Source batch: `0.8.0-update-2`.

When upgrading from 0.2.7 or 0.3.0 to 0.3.1 or later, recreate every existing
IVFFlat index after the upgrade to ensure all rows are indexed.

## IVFFlat index creation on 32-bit systems

Source batch: `0.8.6`.

Upgrade to pgvector 0.8.6 or later before building IVFFlat indexes on 32-bit
systems. This release fixes a buffer overflow during index creation.

## Tenant-local approximate indexes

Source batch: `current-reference`.

With a shared approximate index, other tenants' vectors can reduce recall for
a tenant-filtered search. List-partition by tenant so each partition has its
own vector index, and constrain the query by tenant to prune the other
partitions.

```sql
CREATE TABLE items (customer_id int, embedding vector(3))
    PARTITION BY LIST (customer_id);
CREATE TABLE items_42 PARTITION OF items FOR VALUES IN (42);
CREATE INDEX ON items USING hnsw (embedding vector_l2_ops);
SELECT * FROM items WHERE customer_id = 42
ORDER BY embedding <-> '[1,2,3]' LIMIT 5;
```

## Numeric array casts to sparse vectors

pgvector 0.8.0 can cast a numeric array directly to `sparsevec`. The array
length determines the vector dimension, and zero entries are omitted from
storage (source batch: `0.8-guide`).

```sql
SELECT ARRAY[0, 1, 0, 2]::sparsevec;
```

Starting in 0.8.6, casting an array to `sparsevec` rejects inputs that exceed
the type's limit on nonzero elements. An array that cast successfully on an
older release can now raise an error (source batch: `0.8.0-update-2`).

## Comparisons across vector dimensions

Source batch: `0.8.0-update-2`.

Starting in 0.7.0, comparison operators accept `vector` values with different
dimensions.

```sql
SELECT '[1,2]'::vector = '[1,2,3]'::vector;
```

## Default storage for vector columns

Source batch: `0.8.0-update-2`.

pgvector 0.6.0 changed the default storage strategy for `vector` from
`EXTENDED` to `EXTERNAL`. PostgreSQL can store large values out of line
without compressing them.

## Euclidean norm function names

Source batch: `current-reference`.

Use `vector_norm()` for `vector` and `l2_norm()` for `halfvec` and `sparsevec`.
Both functions return `double precision`.

```sql
SELECT vector_norm('[3,4]'::vector),
       l2_norm('[3,4]'::halfvec),
       l2_norm('{1:3,2:4}/2'::sparsevec);
```

## Vector averages with no matching rows

Source batch: `2026-10-pgvector-release-notes`.

Starting in pgvector 0.8.7, an ungrouped `avg(embedding)` query returns SQL
`NULL` when its filter matches no rows.
