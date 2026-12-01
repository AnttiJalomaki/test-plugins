# Iterative Scans and Filtered Search

## Iterative scan limits

Source batch: `0.8.0`.

When filters leave too few matches in the initial index scan,
`hnsw.iterative_scan` and `ivfflat.iterative_scan` let their respective indexes
search for more candidates. The search can still return fewer rows than the
query's `LIMIT` if it reaches `hnsw.max_scan_tuples` for HNSW or
`ivfflat.max_probes` for IVFFlat.

```sql
SET ivfflat.iterative_scan = relaxed_order;
SET ivfflat.max_probes = 20;
```

The HNSW tuple budget is approximate and applies only after the initial scan.
For IVFFlat, `ivfflat.probes` is the minimum effective value of
`ivfflat.max_probes` (source batch: `current-reference`).

## Filtered queries can switch to an exact plan

Source batch: `0.8-guide`.

The revised index costing in 0.8.0 can change which plan serves a filtered
nearest-neighbor query even when `hnsw.iterative_scan` is `off`. If a query
returns more rows after upgrading, use `EXPLAIN` to check whether the planner
switched from an HNSW index scan to an exact scan followed by a sort.

## Sorting the results of a relaxed scan

Source batch: `0.8-guide`.

Keep the nearest-neighbor `ORDER BY` and `LIMIT` inside a subquery, then order
by `distance * 1` outside it to force a final sort of the returned candidates.

```sql
SET hnsw.iterative_scan = relaxed_order;

SELECT id, distance
FROM (
    SELECT id, embedding <=> '[1,2,3]'::vector AS distance
    FROM filtest
    WHERE category = 1
    ORDER BY distance
    LIMIT 3
) AS candidates
ORDER BY candidates.distance * 1;
```

## Distance cutoffs on nearest-neighbor results

Source batch: `current-reference`.

To bound the nearest-neighbor result before applying a distance cutoff, place
the cutoff outside a materialized CTE. Keep ordinary filters, the distance
ordering, and the limit inside the CTE.

```sql
WITH nearest AS MATERIALIZED (
    SELECT id, embedding <-> '[1,2,3]' AS distance
    FROM items
    WHERE category_id = 123
    ORDER BY distance
    LIMIT 5
)
SELECT id, distance FROM nearest WHERE distance < 5;
```
