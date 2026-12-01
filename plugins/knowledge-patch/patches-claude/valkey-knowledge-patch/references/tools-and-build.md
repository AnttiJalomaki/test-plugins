# CLI, benchmarks, and build requirements

Batch attributions: `8.1.0`, `7.2.9`, `8.0.3`, `9.1.0`, `2026-11-valkey-io-valkey-release-notes`.

## CLI endpoints and cluster operations

### CLI connection defaults in 9.2

`valkey-cli` reads `VALKEYCLI_HOST` and `VALKEYCLI_PORT` for the default endpoint and `VALKEYCLI_USER` as an alternative to `--user`.

### Cluster CLI addresses and failures

Version 9.2 accepts bracketed IPv6 endpoints, as in `valkey-cli --cluster check '[::1]:7000'`. Starting with 9.1.4 and 9.2.0, `--cluster reshard` and `--cluster rebalance` return a failure exit status when slot migration fails.

### Removing unreachable cluster nodes in 8.1.8

`valkey-cli --cluster del-node` can remove an unreachable node starting with 8.1.8.

### Assignment of uncovered slots in 7.2.14

`valkey-cli --cluster fix` assigns uncovered slots randomly across primaries.

### Atomic slot migration in the CLI (9.1.0)

Add `--cluster-use-atomic-slot-migration` to `valkey-cli --cluster reshard` or `--cluster rebalance` to use atomic slot migration.

```sh
valkey-cli --cluster reshard 127.0.0.1:6379 --cluster-use-atomic-slot-migration
```

## Benchmark runs and datasets

### Benchmark run controls (9.1.0)

`valkey-benchmark` accepts `--warmup` and `--duration` to control a run and reports the distribution of requests per second.

```sh
valkey-benchmark --warmup 5 --duration 30
```

### Benchmark datasets in 9.2

`valkey-benchmark` can load CSV and TSV datasets and substitute named columns into commands. With a dataset containing a `key` column, use `GET __field:key__` as the command template.

## Build requirements and process titles

### CMake minimum in 9.2

Building with CMake requires version 3.24 or later.

### Active defragmentation build requirement in 8.1.1

Active defragmentation requires a build with vendored jemalloc starting with 8.1.1.

### Process title length in 8.0.10

The process title limit increases from 255 to 1024 characters, reducing truncation when the title includes long paths.
