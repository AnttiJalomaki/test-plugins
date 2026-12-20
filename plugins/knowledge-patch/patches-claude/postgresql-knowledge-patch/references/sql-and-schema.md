# SQL, Types, and Schema Design

See also [Constraint repairs and partition detach](migration-and-compatibility.md#constraint-repairs-and-partition-detach).

## Constraints and triggers

### Role for deferred triggers
Version boundary: Changed in 18.0

An `AFTER` trigger runs as the role active when its event was queued. A later role change before commit therefore leaves the execution role of an already queued trigger the same.

Source: <https://www.postgresql.org/docs/18/release-18.html>

### Inheritance of not-null constraints
Version boundary: Added in 18.0

`NOT NULL` constraints have names in `pg_constraint`. On a local table, change a named constraint's inheritance with `ALTER CONSTRAINT ... INHERIT` or `ALTER CONSTRAINT ... NO INHERIT`.

```sql
ALTER TABLE invoices ALTER CONSTRAINT invoices_amount_not_null NO INHERIT;
```

Source: <https://www.postgresql.org/docs/18/release-18.html>

## Dates, times, and UUIDs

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

## Queries and writes

### Null treatment in window functions
Version boundary: unversioned, documented as of 2026-12-21

Use `IGNORE NULLS` to skip null values or `RESPECT NULLS` to consider them in supported window functions.

```sql
SELECT last_value(reading) IGNORE NULLS OVER (ORDER BY sample)
FROM (VALUES (1, 42), (2, NULL)) AS samples(sample, reading);
```

Source: <https://www.postgresql.org/about/featurematrix/>

### Returning a conflicting row on insert
Version boundary: unversioned, documented as of 2026-12-21

`INSERT ... ON CONFLICT DO SELECT` can return the existing row when an insert conflicts.

```sql
CREATE TEMP TABLE item (id integer PRIMARY KEY);
INSERT INTO item VALUES (1);
INSERT INTO item VALUES (1) ON CONFLICT (id) DO SELECT RETURNING id;
```

Source: <https://www.postgresql.org/about/featurematrix/>

## Notifications

### Notification processing errors
Version boundary: Changed in 17.8

An error while a backend processes a `NOTIFY` message is now fatal and closes the listening connection. The disconnect signals that the listener may have missed notifications.

Source: <https://www.postgresql.org/docs/17/release-17-8.html>
