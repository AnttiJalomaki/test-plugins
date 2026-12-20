# Extensions, Modules, and Foreign Data Wrappers

See [PostgreSQL 19 Beta 3 release availability](migration-and-compatibility.md#august-2026-release-availability) for prerelease information.

## Extension interfaces

### Binary receive functions in C extensions
Version boundary: Changed in 17.0

PostgreSQL no longer supplies a trailing NUL byte to a user-defined data type's binary receive function. Parse the data using the buffer length.

Source: postgres-17.0.md

### Index access method handlers
Version boundary: Changed in 19.0

Index access method handlers now use a static `IndexAmRoutines` structure in place of a dynamically allocated one.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Relation planner hooks
Version boundary: Changed in 19.0

PostgreSQL removes `get_relation_info_hook` and adds `build_simple_rel_hook`.

Source: <https://www.postgresql.org/docs/19/release-19.html>

## postgres_fdw

### Transaction modes in postgres_fdw
Version boundary: Changed in 19.0

Transactions pass their `READ ONLY` and `DEFERRABLE` status to remote `postgres_fdw` sessions. A `READ ONLY` transaction can therefore no longer modify rows through those sessions.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### SCRAM passthrough for postgres_fdw
Version boundary: Added in 18.0

Enable the `use_scram_passthrough` connection option to pass the client's SCRAM authentication through to a remote server and avoid storing connection passwords in the database.

```sql
ALTER SERVER reporting OPTIONS (ADD use_scram_passthrough 'true');
```

Source: <https://www.postgresql.org/docs/18/release-18.html>
