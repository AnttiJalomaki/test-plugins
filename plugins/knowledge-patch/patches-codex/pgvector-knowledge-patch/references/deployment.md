# Compatibility and Deployment

## PostgreSQL and Aurora compatibility

Source batch: `0.8-guide`.

pgvector 0.8.0 drops PostgreSQL 12 support. Upgrade the PostgreSQL server before
installing this extension release on a PostgreSQL 12 deployment.

The minimum Aurora PostgreSQL engine versions for pgvector 0.8.0 are:

| PostgreSQL major series | Minimum Aurora PostgreSQL engine version |
| --- | --- |
| 13 | 13.20 |
| 14 | 14.17 |
| 15 | 15.12 |
| 16 | 16.8 |
| 17 | 17.4 |

pgvector added support for PostgreSQL 18 RC1 in 0.8.1
(source batch: `0.8.0-update-2`).

## Container images

Source batch: `current-reference`.

The pgvector 0.8.6 images come in Bookworm and Trixie variants for PostgreSQL
13 through 18. Tags without a distribution suffix, such as `0.8.6-pg18`,
select Bookworm.

```sh
docker pull pgvector/pgvector:0.8.6-pg18-trixie
```

### Shared memory for parallel HNSW builds

When raising `maintenance_work_mem` for a parallel HNSW build in a container,
set Docker's `--shm-size` to at least that value to avoid a build failure.

## Package targets

Source batch: `current-reference`.

`brew install pgvector` installs the extension for the `postgresql@17` and
`postgresql@18` formulas only.

For FreeBSD and PostgreSQL 18, install the matching extension with
`pkg install postgresql18-pgvector`.

## Portable source builds

Source batch: `current-reference`.

Some builds use `-march=native` by default. Compile with `make OPTFLAGS=""`
when deploying the resulting extension to a machine with a different CPU to
avoid illegal-instruction errors.

## Windows linker error with PostgreSQL 17

Source batch: `current-reference`.

If building on Windows with PostgreSQL 17.0 through 17.2 fails to resolve
`float_to_shortest_decimal_bufn`, upgrade PostgreSQL to 17.3 or later before
rebuilding.

## Hosted extension version selection

Source batch: `hosted-deployment`.

The hosted service offers the latest supported pgvector release and the
immediately preceding published release. Check the supported version and pin
the predecessor explicitly, for example `0.7.4` when the latest supported
release is `0.8.0`.

[Supported extensions](https://neon.com/docs/extensions/pg-extensions)

```sql
CREATE EXTENSION vector VERSION '0.7.4';
```

## Hosted index-build resources

Source batch: `hosted-deployment`.

The default `maintenance_work_mem` depends on compute size. Before an HNSW or
IVFFlat build, set it for the session to roughly the index build's working-set
size, capped at 50–60% of available RAM, and raise
`max_parallel_maintenance_workers` from its default of 2 toward the available
CPU count as needed, subject to `max_parallel_workers` (8) and
`max_worker_processes` (10).

[Compute-dependent settings](https://neon.com/docs/reference/compatibility#parameter-settings-that-differ-by-compute-size)

For example, on a 7 CU compute with 28 GB of RAM:

```sql
SET maintenance_work_mem = '10 GB';
SET max_parallel_maintenance_workers = 7;
```
