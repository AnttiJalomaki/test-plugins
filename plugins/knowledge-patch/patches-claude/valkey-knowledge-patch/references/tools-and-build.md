# CLI, benchmarks, and build requirements

## CLI connection and cluster management

### CLI connection defaults
Version boundary: Added in 9.2.0

`valkey-cli` reads default connection settings from `VALKEYCLI_HOST` and `VALKEYCLI_PORT`, and accepts `VALKEYCLI_USER` as an alternative to `--user`.

```sh
VALKEYCLI_HOST=127.0.0.1 VALKEYCLI_PORT=6379 valkey-cli PING
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Cluster CLI IPv6 addresses
Version boundary: Added in 9.2.0

`valkey-cli --cluster` accepts bracketed IPv6 endpoints.

```sh
valkey-cli --cluster check '[::1]:7000'
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Removing unreachable cluster nodes
Version boundary: Changed in 8.1.8

`valkey-cli --cluster del-node` can remove an unreachable node.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Uncovered slot assignment during cluster repair
Version boundary: Changed in 7.2.14

`valkey-cli --cluster fix` uses random primary selection when assigning uncovered slots.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

## Benchmarks

### Benchmark run controls
Version boundary: Added in 9.1.0

`valkey-benchmark` accepts `--warmup` and `--duration` to control the run and reports the requests-per-second distribution.

Source: <https://valkey.io/blog/valkey-9-1-delivers-improvements-in-security-performance-and-more/>

### Benchmark command data from files
Version boundary: Added in 9.2.0

`valkey-benchmark` can load CSV and TSV datasets and substitute fields into commands using `__field:name__` placeholders, where `name` is the field name.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Build and platform requirements

### Active defragmentation build requirement
Version boundary: Changed in 8.1.1

Active defragmentation is available only in builds that use Valkey’s vendored jemalloc.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### 32-bit ARM builds
Version boundary: Changed in 9.0.1

Valkey limits NEON use to AArch64, restoring builds on affected 32-bit ARM systems.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Startup on 32-bit systems with 64-bit time_t
Version boundary: Changed in 9.0.5

This release fixes startup on affected 32-bit systems with a 64-bit `time_t`, including Alpine 3.23.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Lua modules on Alpine and musl
Version boundary: Changed in 9.1.3

Alpine/musl builds with Lua as a module include a fix for a crash caused by a clock symbol conflict.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### CMake minimum version
Version boundary: Changed in 9.2.0

Building with CMake requires CMake 3.24 or newer.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>
