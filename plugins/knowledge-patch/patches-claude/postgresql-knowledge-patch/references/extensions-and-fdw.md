# Extensions, Modules, and Foreign Data Wrappers

## C extension compatibility

### Binary receive functions in C extensions

*Source batch: `17.0`.*

User-defined data type receive functions now get a length-delimited input buffer that may lack a terminating NUL. Read using the buffer length or make a terminated copy before calling a C string API.

### Index access method handlers

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

Use static storage for the routine structure returned by an index access method handler. Update extensions whose handlers allocate the structure dynamically.

### Planner hooks

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

Extensions using the removed `get_relation_info_hook` need to port their logic to `build_simple_rel_hook`, which runs at a different point in planning.

## Foreign-server authentication and transaction modes

### SCRAM passthrough for foreign servers

*Source batch: `18.0`.*

`postgres_fdw` can use the incoming client's SCRAM authentication for the remote connection with the foreign server option `use_scram_passthrough`, avoiding a stored password in the user mapping. Enable it on an existing foreign server with `ALTER SERVER accounting OPTIONS (ADD use_scram_passthrough 'true');`.

### Transaction modes in postgres_fdw

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

`postgres_fdw` passes the transaction's `READ ONLY` and `DEFERRABLE` status to remote sessions. A local `READ ONLY` transaction therefore cannot modify remote rows through the foreign server.
