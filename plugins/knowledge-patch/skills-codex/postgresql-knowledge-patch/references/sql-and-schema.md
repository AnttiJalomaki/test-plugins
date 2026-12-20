# SQL, Types, and Schema Design

## Constraints and triggers

### Role for deferred triggers
Version boundary: Changed in 18.0

An `AFTER` trigger runs as the role active when its event was queued. A later role change before commit therefore leaves the execution role of an already queued trigger the same.

Source: <https://www.postgresql.org/docs/18/release-18.html>

### Collations on foreign keys
Version boundary: Changed in 18.0

The referencing and referenced columns must use either deterministic collations or the same nondeterministic collation. If an existing foreign key violates that rule, change the schema before restoring a dump or running `pg_upgrade`.

Source: <https://www.postgresql.org/docs/18/release-18.html>

### Repairing foreign keys after partition detach
Version boundary: Changed in 17.1

A table detached on a pre-17.1 release could be missing enforcement triggers for foreign keys referencing a partitioned table. Drop and recreate each affected constraint on the detached table, and correct any violating rows before retrying a failed constraint creation.

Source: postgres-17.1.md

### Repairing self-referential foreign keys on partitioned tables
Version boundary: Changed in 17.5

Drop and recreate a partitioned table’s self-referential foreign key if partitions were created or attached on a pre-17.5 release after the key was defined. If existing rows violate the constraint, correct them before retrying.

Source: postgres-17.5.md

### Constraints after concurrent hash partition detach
Version boundary: Changed in 18.1

`ALTER TABLE ... DETACH PARTITION ... CONCURRENTLY` skips copying a hash partitioning constraint to the detached table. The copied hash expression could depend on the former parent's OID and cause problems on restore or after dropping the parent.

Source: postgres-18.1.md

### Restoring foreign-key deferrability
Version boundary: Changed in 18.4

A `DEFERRABLE INITIALLY DEFERRED` foreign key could lose its deferrability after being switched to `NOT ENFORCED` and back to `ENFORCED`. After updating, you can repair an affected constraint by repeating that transition.

Source: <https://www.postgresql.org/docs/release/18.4/>

### Inheritance of not-null constraints
Version boundary: Added in 18.0

`NOT NULL` constraints have names in `pg_constraint`. On a local table, change a named constraint's inheritance with `ALTER CONSTRAINT ... INHERIT` or `ALTER CONSTRAINT ... NO INHERIT`.

```sql
ALTER TABLE invoices ALTER CONSTRAINT invoices_amount_not_null NO INHERIT;
```

Source: <https://www.postgresql.org/docs/18/release-18.html>

## Inserts and window functions

### Returning a conflicting row on insert
Version boundary: unversioned, documented as of 2026-12-21

`INSERT ... ON CONFLICT DO SELECT` can return the existing row when an insert conflicts.

```sql
CREATE TEMP TABLE item (id integer PRIMARY KEY);
INSERT INTO item VALUES (1);
INSERT INTO item VALUES (1) ON CONFLICT (id) DO SELECT RETURNING id;
```

Source: <https://www.postgresql.org/about/featurematrix/>

### Null treatment in window functions
Version boundary: unversioned, documented as of 2026-12-21

Use `IGNORE NULLS` to skip null values or `RESPECT NULLS` to consider them in supported window functions.

```sql
SELECT last_value(reading) IGNORE NULLS OVER (ORDER BY sample)
FROM (VALUES (1, 42), (2, NULL)) AS samples(sample, reading);
```

Source: <https://www.postgresql.org/about/featurematrix/>

## Dates, times, and time zones

### Time zone abbreviation precedence
Version boundary: Changed in 18.0

A time zone abbreviation is resolved against the session's current time zone first, then against `timezone_abbreviations`. An abbreviation defined in both can therefore resolve differently after upgrading.

Source: <https://www.postgresql.org/docs/18/release-18.html>

### Time-zone changes in tzdata 2026c
Version boundary: Changed in 14.24

`America/Edmonton` switches to year-round UTC−06 beginning in November 2026, with `CST` as its assumed abbreviation, which could change. `Africa/Casablanca` switches to year-round UTC+00 without daylight-saving transitions on September 20, 2026.

Source: <https://www.postgresql.org/about/news/postgresql-186-1711-1615-1519-1424-and-19-beta-3-released-3365/>

### Time zone input for `to_timestamp`
Version boundary: Added in 17.0

`to_timestamp(text, text)` accepts abbreviations or numeric UTC offsets with `TZ`. Use `OF` when the field accepts numeric offsets only.

```sql
SELECT to_timestamp('2024-09-26 13:15 UTC', 'YYYY-MM-DD HH24:MI TZ');
```

Source: postgres-17.0.md

### Random dates and timestamps
Version boundary: unversioned, documented as of 2026-12-21

`random()` can generate dates and timestamps.

Source: <https://www.postgresql.org/about/featurematrix/>

## UUIDs

### Shifting the timestamp in `uuidv7()`
Version boundary: unversioned, documented as of 2025-09-25

`uuidv7()` accepts an optional `interval` that shifts the timestamp encoded in the generated UUID.

```sql
SELECT uuidv7(interval '1 day');
```

Source: <https://www.postgresql.org/docs/18/functions-uuid.html>

### Extracting a UUID timestamp
Version boundary: unversioned, documented as of 2025-09-25

`uuid_extract_timestamp(uuid)` returns a `timestamp with time zone` for version 1 and version 7 UUIDs, and `NULL` for other versions. The extracted value can differ from the actual generation time, depending on the implementation that generated the UUID.

Source: <https://www.postgresql.org/docs/18/functions-uuid.html>

### Extracting a UUID version
Version boundary: unversioned, documented as of 2025-09-25

`uuid_extract_version(uuid)` returns the version as a `smallint` for UUIDs of the variants described by RFC 9562 and returns `NULL` for other variants.

Source: <https://www.postgresql.org/docs/18/functions-uuid.html>
