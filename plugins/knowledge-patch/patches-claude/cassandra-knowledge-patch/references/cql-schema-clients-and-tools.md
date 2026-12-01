# CQL, Schema, Clients, and Tools

## Schema, types, and mutation semantics

### Descending UDT and vector clustering keys (5.0.3)

User-defined types and vectors can be clustering columns with `DESC` ordering. In an existing keyspace, for example:

```sql
CREATE TYPE location (latitude double, longitude double);

CREATE TABLE observations (
    device_id int,
    position frozen<location>,
    embedding vector<float, 3>,
    PRIMARY KEY (device_id, position, embedding)
) WITH CLUSTERING ORDER BY (position DESC, embedding DESC);
```

### Materialized views in table descriptions (5.0.4)

`DESCRIBE TABLE` includes the definitions of materialized views based on the table.

### Aggregates on descending clustering columns (5.0.4)

The `min` and `max` aggregates return the correct extrema for clustering columns declared with `DESC` ordering.

### Scalar-only `BytesType` compatibility (5.0.7)

`BytesType` (CQL `blob`) is considered compatible only with scalar types.

### Table-name length validation (5.0.6)

Cassandra rejects table names that are too long to fit in the corresponding filenames.

### Collection deletions in multi-collection mutations (5.0.4)

Mutation serialization preserves complex collection deletions when a mutation affects multiple collections in the same row.

### TTL updates with the same expiration time (5.0.5)

Updating a column with a different TTL that yields the same expiration time now resolves deterministically, avoiding repair mismatches.

## Native protocol requests and responses

### CQL message size limits for multiframe requests (5.0.3)

The CQL message size limit applies to the complete message when a client sends it across multiple frames.

### Native protocol value lengths (4.0.21)

The native protocol decoder rejects a value whose declared length exceeds the bytes available to read.

### Stream IDs on overload responses (4.1.12)

When the coordinator sheds load, it returns `OverloadedException` with the original request's stream ID so native protocol clients can identify the rejected request.

## Shell, stress, and administrative tools

### `nodetool import` copy option (4.0.21)

The short form of `--copy-data` changed from `-p` to `-cd`. Update import commands that use the old short form.

```sh
nodetool import -cd mykeyspace mytable /path/to/sstables
```

### Selective tool environment loading (5.0.5)

`nodetool` and other Cassandra tools source `cassandra-env.sh` only when needed. Settings exported by that script apply to invocations that source it.

### Direct I/O checks during tool startup (5.0.4)

Cassandra tools skip the Direct I/O check during initialization.

### Optional `cqlsh` history (5.0.7)

You can run `cqlsh` with command history disabled.

### Python 3.12 and 3.13 for `cqlsh` (5.0.9)

You can run `cqlsh` with Python 3.12 or 3.13.

### TLS 1.3 in cassandra-stress (5.0.8)

For TLS connections, `cassandra-stress` negotiates the protocol version by default and can use TLS 1.3 when the server supports it.

## Java and Go clients

### Java driver Maven coordinates (5.0.5)

The Java driver dependency moves from `com.datastax.cassandra:cassandra-driver-core:3.11.5` to `org.apache.cassandra:cassandra-driver-core:3.12.1`.

### Cassandra Java driver 4.x

The 4.19.3 Java driver is available as `org.apache.cassandra:java-driver-core:4.19.3`. [Maven Central](https://central.sonatype.com/artifact/org.apache.cassandra/java-driver-core)

### Apache GoCQL 2.x distribution

Apache releases GoCQL 2.x from the `apache/cassandra-gocql-driver` repository and publishes a signed source tarball. [2.1.2 source tarball](https://www.apache.org/dyn/closer.lua/cassandra/cassandra-gocql-driver/2.1.2/apache-cassandra-gocql-driver-2.1.2.tar.gz) · [Repository](https://github.com/apache/cassandra-gocql-driver)

## Package repositories and release distribution

### Cassandra release maintenance windows

Cassandra 5.0 is maintained until 8.0 ships, 4.1 until 7.0 ships, and 4.0 until 6.0 ships. Security fixes for unmaintained releases are considered case by case. [Archive of unmaintained releases](https://archive.apache.org/dist/cassandra/)

### Debian package repository

Update existing APT entries to `https://debian.cassandra.apache.org`. For Cassandra 5.0, fetch the signing keys and set the `50x` entry in `/etc/apt/sources.list.d/cassandra.sources.list`.

```sh
sudo install -d /etc/apt/keyrings
sudo curl -fsSL -o /etc/apt/keyrings/apache-cassandra.asc https://downloads.apache.org/cassandra/KEYS
```

```text
deb [signed-by=/etc/apt/keyrings/apache-cassandra.asc] https://debian.cassandra.apache.org 50x main
```

The Debian package normally starts Cassandra automatically on installation.

### RPM package repository

Update `/etc/yum.repos.d/cassandra.repo` to use `https://redhat.cassandra.apache.org`. On CentOS 7 and other systems with RPM earlier than 4.14, use `https://redhat.cassandra.apache.org/50x/noboolean/` as the 5.0 base URL.

```ini
[cassandra]
name=Apache Cassandra
baseurl=https://redhat.cassandra.apache.org/50x/
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://downloads.apache.org/cassandra/KEYS
```

Start Cassandra manually after RPM installation with `sudo service cassandra start`.

### Cassandra 5.0.9 binary tarball (5.0.9-update-2)

Apache lists its CDN as the primary download for `apache-cassandra-5.0.9-bin.tar.gz` and its main distribution site as the fallback. [Primary download](https://dlcdn.apache.org/cassandra/5.0.9/apache-cassandra-5.0.9-bin.tar.gz) · [Backup download](https://downloads.apache.org/cassandra/5.0.9/apache-cassandra-5.0.9-bin.tar.gz)

### Cassandra Sidecar distribution

Cassandra Sidecar 0.3.0 has a standalone release tarball, and Sidecar artifacts are available under `org.apache.cassandra` on Maven Central. [Release tarball](https://downloads.apache.org/cassandra/cassandra-sidecar/0.3.0/apache-cassandra-sidecar-0.3.0.tar.gz)

### Cassandra Analytics distribution

Cassandra Analytics 0.3.0 has a separate release tarball, and Analytics artifacts are available under `org.apache.cassandra` on Maven Central. [Release tarball](https://downloads.apache.org/cassandra/cassandra-analytics/0.3.0/apache-cassandra-analytics-0.3.0.tar.gz)

## Runtime dependencies and source builds

### Java 17 support (5.0.5)

Cassandra 5.0.5 fully supports running on Java 17.

### Logging dependencies (5.0.7)

Cassandra uses Logback 1.5.18 and SLF4J 2.0.17.

### LZ4 dependency (5.0.7)

Cassandra now uses `lz4-java` from the `at.yawk.lz4` Maven group.

### Building artifacts from the source distribution (5.0.5)

Run `ant artifacts` from the unpacked source distribution. It now ships `doc/scripts/process-native-protocol-specs-in-docker.sh` with execute permission.

### Documentation generation with Python (5.0.9)

The `gen-doc` documentation generator now uses Python. Go is no longer a build dependency for documentation generation.
