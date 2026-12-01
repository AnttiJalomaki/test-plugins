# Storage, security, and remote files

## Database files and attachments

### 2.0 database file compatibility

_2026-10-duckdb-release-notes_

Database files created by 2.0 require a 2.0 or later reader. DuckDB 2.0 can read and write existing database files while preserving their readability by older versions.

### Explicit storage versions

_1.2-1.4_

`ATTACH ... (STORAGE_VERSION ...)` sets the minimum DuckDB version that can open the written file. Inspect the `storage_version` entry in `duckdb_databases().tags` and copy into a new file to target an older format.

```sql
ATTACH 'newer.db' AS newer;
SELECT database_name, tags FROM duckdb_databases();
ATTACH 'compat.db' AS compat (STORAGE_VERSION 'v1.0.0');
COPY FROM DATABASE newer TO compat;
```

### Replacing an attached database

_1.2-1.4_

`ATTACH OR REPLACE` switches the file behind an existing alias, including the alias selected by `USE`.

```sql
ATTACH 'taxi_v1.duckdb' AS taxi;
USE taxi;
ATTACH OR REPLACE 'taxi_v2.duckdb' AS taxi;
```

### Reading database files with `read_duckdb`

_1.5.0_

Query DuckDB files directly with the `read_duckdb` table function. For example, `FROM read_duckdb('numbers*.db');` scans matching files without attaching each database.

### Encrypted database files

_1.2-1.4_

Open or create an encrypted database with `ATTACH 'encrypted.db' AS enc (ENCRYPTION_KEY 'example-key');`. The default AES-256-GCM encryption covers the database, its write-ahead log, and temporary files.

## Compression and space reclamation

### Zstd compression for string columns

_1.2-1.4_

With a storage version that supports Zstd, set `zstd_min_string_length` to change the default 4096-character threshold for automatic selection, or request Zstd explicitly for a column.

```sql
CREATE TABLE messages (body VARCHAR USING COMPRESSION 'zstd');
```

### Checkpointing in-memory tables

_1.2-1.4_

Checkpoint an in-memory database to reclaim space from deleted rows. To opt in to compression for in-memory tables, use `ATTACH ':memory:' AS mem (COMPRESS);` and create tables in `mem`.

## CSV, Parquet, and remote file I/O

### CSV parser compatibility

_1.2-1.4_

The CSV reader defaults to `strict_mode = true` in 1.2, so mixed newline styles can fail dialect detection. The reader also supports Latin-1 and UTF-16, accepts delimiters up to four bytes, and lifts the previous 8 MB row-size ceiling.

```sql
FROM read_csv('mixed-newlines.csv', strict_mode = false);
FROM read_csv('latin1.csv', encoding = 'latin-1', sep = '||');
```

### Parquet statistics and `NaN`

_2026-11-duckdb-release-notes_

Run `SET parquet_can_have_nan = true;` when reading Parquet files whose statistics omit `NaN` values.

### Column types in `COPY ... TO` results

_2026-11-duckdb-release-notes_

Use `RETURN_COLUMN_TYPES` to request column types in the export result. [COPY options](https://duckdb.org/docs/2.0/sql/statements/copy.html#copy--to)

```sql
COPY (SELECT 42 AS id) TO 'example.parquet' (RETURN_COLUMN_TYPES true);
```

### Writing to Azure storage

_1.5.0_

Use `COPY` with `az://` for Azure Blob Storage or `abfss://` for Azure Data Lake Storage Gen2.

```sql
COPY my_table TO 'az://my_container/path/output.parquet';
COPY my_table TO 'abfss://my_container/path/output.csv';
```

### External file cache

_1.2-1.4_

1.3 enables an external file cache subject to the DuckDB memory limit. Inspect cached ranges with `FROM duckdb_external_file_cache();` or turn caching off with `SET enable_external_file_cache = false;`.

## Secrets

### Host and bucket scopes for secrets

_2026-11-duckdb-release-notes_

A URL matches a host or bucket `SECRET` scope only if it equals the scope or continues with `/`. Use the complete host or bucket name and include any explicit port. For example, `s3://bucket-1` matches `s3://bucket-1/data.parquet`.

### Expressions in secret definitions

_1.2-1.4_

`CREATE SECRET` accepts scalar expressions in option values. In the CLI, read an environment variable with `CREATE SECRET http (TYPE http, BEARER_TOKEN getenv('MY_TOKEN'));`.

## Extension downloads and trust

### HTTPS extension downloads

_1.5.0_

The `httpfs` extension now defaults to curl. Once loaded with that backend, subsequent extension installs use HTTPS, with `https://extensions.duckdb.org` as the default core repository.

### Trusted extension repositories

_2026-10-duckdb-release-notes_

Register a trusted repository to install and load organization-signed extensions. `CREATE EXTENSION REPOSITORY` pins the RSA public keys fetched from the repository prefix and prints their SHA-256 fingerprints for out-of-band verification. The repository syntax may change in a later release.

```sql
SET allow_extension_repositories = 'allowed';
CREATE EXTENSION REPOSITORY my_repo WITH PREFIX 'https://extensions.example.org';
INSTALL AND LOAD my_ext FROM my_repo;
```

### Extension repositories by hostname

_2026-11-duckdb-release-notes_

Register a repository by its publisher's hostname. DuckDB reads `/.well-known/duckdb-extension-repo.json` on that host over verified HTTPS and follows its pointer to the repository that publishes the signing keys. [Publishing an extension repository](https://duckdb.org/docs/2.0/extensions/publishing_extension_repositories.html)

```sql
CREATE EXTENSION REPOSITORY duckdb.org;
INSTALL AND LOAD spatial FROM duckdb.org;
```

The new `allow_extension_repositories` default, `hosts`, permits registration by hostname. `allowed` also permits registration by prefix, `hosts_only` permits registration and trust only for host-resolved repositories, and `forbidden` disables custom repositories. Replace the removed `undecided` value in existing configurations.

## Quack servers and remote catalogs

### Quack servers and remote `CONNECT`

_2026-10-duckdb-release-notes_

Start a Quack server with `quack_serve` and use `CONNECT` to switch to an attached remote catalog, including Quack, PostgreSQL, and MySQL. The Quack server listens on localhost by default. For access from other machines, put it behind a TLS-terminating reverse proxy.

```sql
-- Server session
CALL quack_serve(token = 'my_token');
CREATE TABLE events AS SELECT 42 AS id;
-- Client session
ATTACH 'quack:localhost' AS qk (TOKEN 'my_token');
CONNECT qk;
SELECT * FROM events;
```
