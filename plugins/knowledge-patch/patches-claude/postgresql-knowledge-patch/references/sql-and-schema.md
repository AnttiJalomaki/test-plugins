# SQL, Types, and Schema Design

## Constraint enforcement and validation

### Unenforced constraints

*Source batch: `18.0`.*

`CHECK` and foreign key constraints can be declared `NOT ENFORCED`, for example `ALTER TABLE orders ADD CONSTRAINT positive_total CHECK (total > 0) NOT ENFORCED;`. PostgreSQL records the constraint without checking writes against it. Inspect `pg_constraint.conenforced` to distinguish it from an enforced constraint.

### Named and staged `NOT NULL` constraints

*Source batch: `18.0`.*

`NOT NULL` constraints can be named and appear in `pg_constraint`. Add one with `NOT VALID` to check new writes immediately and validate existing rows separately.

```sql
ALTER TABLE accounts ADD CONSTRAINT accounts_email_nn NOT NULL email NOT VALID;
ALTER TABLE accounts VALIDATE CONSTRAINT accounts_email_nn;
```

### Exclusion constraints on partitioned tables

*Source batch: `17.0`.*

Include all partition-key columns in the exclusion constraint and compare them for equality so conflicts land in the same partition. For a table partitioned by `room_id`, a constraint can use `EXCLUDE USING gist (room_id WITH =, occupied WITH &&)` with `btree_gist` installed for an integer `room_id`.

## Partition access methods

### Partitioned-table access methods

*Source batch: `17.0`.*

A partitioned table can set the default access method for new partitions that omit an explicit method. Use `ALTER TABLE app.events SET ACCESS METHOD DEFAULT;` to reset the parent's override.

## Triggers and PL/pgSQL declarations

### Role for deferred `AFTER` triggers

*Source batch: `18.0`.*

An `AFTER` trigger runs under the role active when its event was queued. If a transaction changes roles before `COMMIT`, deferred triggers still run under the role that queued each event.

### Login event triggers

*Source batch: `17.0`.*

`CREATE EVENT TRIGGER ... ON login` runs an event-trigger function when a client connects to that database. Set `event_triggers = off` to disable event triggers temporarily while debugging.

```sql
CREATE FUNCTION log_login() RETURNS event_trigger LANGUAGE plpgsql AS $$
BEGIN
  RAISE LOG 'login by %', session_user;
END;
$$;
CREATE EVENT TRIGGER log_login ON login EXECUTE FUNCTION log_login();
```

### PL/pgSQL type references

*Source batch: `17.0`.*

Append `[]` to a non-array `%TYPE` or `%ROWTYPE` reference in a declaration, for example `ids orders.id%TYPE[];` or `rows orders%ROWTYPE[];`. A `%TYPE` reference can also name a field of a composite type.

## Time zones and timestamp input

### Time zone abbreviation precedence

*Source batch: `18.0`.*

An ambiguous abbreviation now resolves against the session's `TimeZone` first. The server consults `timezone_abbreviations` when the session zone does not define the abbreviation.

### Time zone input for `to_timestamp`

*Source batch: `17.0`.*

In a `to_timestamp` format template, `TZ` accepts time zone abbreviations and numeric offsets, while `OF` accepts numeric offsets.

```sql
SELECT to_timestamp('2024-09-26 12:00 +02:00', 'YYYY-MM-DD HH24:MI OF');
```

### Time zone changes in tzdata 2026c

*Source batch: `14.24`.*

`America/Edmonton` moves to year-round UTC−06 in November 2026, with `CST` as the abbreviation in this data release. `Africa/Casablanca` moves to year-round UTC+00 on September 20, 2026.

## UUID generation and inspection

### Shifting the timestamp in a UUIDv7

*Source batch: `18-uuid-guide`.*

Pass an optional `interval` to `uuidv7()` to offset the timestamp embedded in the generated UUID.

```sql
SELECT uuidv7(interval '-1 hour');
```

### Extracting a UUID timestamp

*Source batch: `18-uuid-guide`.*

`uuid_extract_timestamp(uuid)` returns `timestamp with time zone` for UUID versions 1 and 7 and `NULL` for other versions. How closely the extracted timestamp matches the actual generation time depends on the UUID generator.

```sql
SELECT uuid_extract_timestamp('019535d9-3df7-79fb-b466-fa907fa17f9e'::uuid);
```

### Extracting a UUID version

*Source batch: `18-uuid-guide`.*

`uuid_extract_version(uuid)` returns the version as `smallint` for UUIDs with a supported RFC 9562 variant and `NULL` for other variants.

```sql
SELECT uuid_extract_version('41db1265-8bc1-4ab3-992f-885799a4af1d'::uuid); -- 4
```

## Pattern matching with collations

### `LIKE` with nondeterministic collations

*Source batch: `release-catalog`.*

PostgreSQL 18 supports `LIKE` under a nondeterministic collation, so a case-insensitive ICU collation can apply to wildcard patterns. [Collation support](https://www.postgresql.org/docs/18/collation.html#COLLATION-NONDETERMINISTIC)

```sql
CREATE COLLATION app_ci (provider = icu, locale = 'und-u-ks-level2', deterministic = false);
SELECT 'PostgreSQL' LIKE 'postgre%' COLLATE app_ci; -- true
```
