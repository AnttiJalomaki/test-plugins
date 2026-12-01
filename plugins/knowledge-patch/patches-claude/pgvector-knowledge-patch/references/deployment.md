# Compatibility and Deployment

## PostgreSQL server compatibility

pgvector 0.8.0 drops PostgreSQL 12 support. Upgrade the PostgreSQL server
before installing this extension release on a PostgreSQL 12 deployment
(batch `0.8-guide`).

pgvector added support for PostgreSQL 18 RC1 in 0.8.1
(batch `0.8.0-update-2`).

## Aurora PostgreSQL engine requirements

The minimum Aurora PostgreSQL engine versions for pgvector 0.8.0 are 13.20,
14.17, 15.12, 16.8, and 17.4 in their respective major series
(batch `0.8-guide`).

## Hosted extension version selection

The hosted service offers the latest supported pgvector release and the
immediately preceding published release. Check the
[supported version](https://neon.com/docs/extensions/pg-extensions) and pin
the predecessor explicitly, for example `0.7.4` when the latest supported
release is `0.8.0` (batch `hosted-deployment`).

```sql
CREATE EXTENSION vector VERSION '0.7.4';
```

## Container image tags

The pgvector 0.8.6 images come in Bookworm and Trixie variants for PostgreSQL
13 through 18. Tags without a distribution suffix, such as `0.8.6-pg18`,
select Bookworm (batch `current-reference`).

```sh
docker pull pgvector/pgvector:0.8.6-pg18-trixie
```

## Homebrew PostgreSQL targets

`brew install pgvector` installs the extension for the `postgresql@17` and
`postgresql@18` formulas only (batch `current-reference`).

## FreeBSD package for PostgreSQL 18

Install the matching extension with `pkg install postgresql18-pgvector`
(batch `current-reference`).

## Portable source builds

Some builds use `-march=native` by default. Compile with `make OPTFLAGS=""`
when deploying the resulting extension to a machine with a different CPU to
avoid illegal-instruction errors (batch `current-reference`).

## Windows linker failure with PostgreSQL 17

If building on Windows with PostgreSQL 17.0 through 17.2 fails to resolve
`float_to_shortest_decimal_bufn`, upgrade PostgreSQL to 17.3 or later before
rebuilding (batch `current-reference`).
