# Indexing, Storage, and Quantization

## Quantization and vector storage

### 1.5-bit and 2-bit binary quantization

(1.15.0) Binary quantization supports 1.5-bit and 2-bit encodings per vector dimension. The 2-bit encoding represents values near zero explicitly, improving precision for lower-dimensional vectors, while 1.5-bit encoding offers a middle ground between 1-bit and 2-bit storage.

### Asymmetric quantization

(1.15.0) Nearest-vector search can use binary encoding for stored vectors and 8-bit scalar encoding for queries. This can improve scoring precision while retaining the storage footprint of binary quantization.

### TurboQuant

(1.18.0) TurboQuant is available in 1-bit, 1.5-bit, 2-bit, and 4-bit configurations. It supports cosine, dot-product, and L2 distance metrics.

### 4-bit TurboQuant primary storage

(1.19.0-update-2) Use 4-bit TurboQuant as a vector field's primary storage datatype to store only the quantized representation and save the disk space used by original vectors. [Turbo4 vector storage](https://qdrant.tech/documentation/manage-data/vectors/#turbo4)

### Higher-precision TurboQuant vector storage

(2026-10-qdrant-qdrant-release-notes) Version 1.20.0 adds `turbo8` and `turbo16` as vector datatypes. Set `datatype` on the vector definition when creating the collection. [TurboQuant datatypes](https://qdrant.tech/documentation/manage-data/vectors/#turboquant-datatypes)

```json
{"vectors": {"size": 768, "distance": "Cosine", "datatype": "turbo8"}}
```

### Immutable segment mmap storage

(1.19.0-update-2) Immutable segments use single-file memory-mapped vector storage by default.

## HNSW construction and payload indexes

### Default HNSW graph construction

(2026-11-qdrant-qdrant-release-notes) Version 1.20.2 restores classic HNSW construction as the default, so `ef_construct` again tunes graph quality on large segments. [HNSW construction default](https://github.com/qdrant/qdrant/pull/11553)

### Inline HNSW vector storage

(1.16.0) Enable quantization and set `inline_storage` to `true` in the collection's HNSW configuration. Inline storage reduces random reads during disk-based search and increases index storage requirements.

(2026-10-qdrant-qdrant-release-notes) In 1.20.0, with `hnsw_config.inline_storage` enabled, the graph file holds the sole stored copy of the vectors. [Inline storage](https://github.com/qdrant/qdrant/milestone/58?closed=1)

### Payload index participation in HNSW

(1.17.0) Choose whether each payload field index adds extra HNSW edges. Disable these edges for fields used only in standalone payload filters.

(2026-10-qdrant-qdrant-release-notes) Changing `enable_hnsw` updates the payload index in place and leaves its existing data intact. [In-place payload index update](https://github.com/qdrant/qdrant/pull/10790)

### Per-element indexes for arrays of objects

(2026-10-qdrant-qdrant-release-notes) Set the new `nested` parameter when creating a payload index on an array of objects to index individual elements for nested conditions. [Per-element payload indexes](https://qdrant.tech/documentation/manage-data/indexing/#per-element-index-for-arrays-of-objects)

### Changing payload index storage

(1.18.2) Changing a payload index's `on_disk` flag no longer triggers an index rebuild.

## GPU indexing

### Vulkan GPU indexing

(1.13.0) Self-hosted deployments can build HNSW indexes on Vulkan-capable GPUs, including compatible integrated GPUs. For Docker deployments, use a preconfigured GPU image and check the service logs to confirm that the GPU was detected and used.

### GPU indexing without an HNSW main graph

(1.18.0-update-2) GPU indexing now works for HNSW configurations that omit the main graph.

### GPU Docker base image

(2026-11-qdrant-qdrant-release-notes) GPU Docker images use Debian 13 starting in 1.20.1. [GPU Docker image](https://github.com/qdrant/qdrant/pull/11471)

## Memory placement

### Per-component memory settings

(1.19.0-update-2) Set each collection component's `memory` to `"cold"`, `"cached"`, or `"pinned"` to control its memory use independently. For example, set `{"memory": "pinned"}` on a component that should stay resident. [Memory tiers](https://qdrant.tech/documentation/ops-configuration/memory-tiers/)

### ID tracker memory placement

(2026-10-qdrant-qdrant-release-notes) The ID tracker has its own configurable memory placement in 1.20.0. [ID tracker memory tiers](https://qdrant.tech/documentation/ops-configuration/memory-tiers/#id-tracker)

## Optimizer controls and recovery

### Rerunning collection optimizers

(2026-11-qdrant-qdrant-release-notes) In 1.20.1, reapplying a collection's existing optimizer configuration triggers the optimizers. [Optimizer configuration updates](https://github.com/qdrant/qdrant/pull/11453)

### Optimizer thread overrides

(2026-11-qdrant-qdrant-release-notes) In 1.20.1, `optimizers_overwrite.max_optimization_threads` takes effect even when the collection sets `max_optimization_threads` to `0`. [Optimizer thread configuration](https://github.com/qdrant/qdrant/pull/10014)

### Optimizer error recovery

(1.18.0-update-2) A collection update that recreates the optimizers clears their recorded errors, allowing optimization to recover without a server restart.

### Optimizer restart on vector schema conflicts

(1.18.1) The optimizer now restarts automatically when it encounters a conflicting vector schema.

### Multivector optimization with `prevent_unoptimized`

(1.18.2) The optimizer can now process multivectors with `prevent_unoptimized` enabled without getting stuck in the previous loop.

### Cancelled segment optimizations

(1.18.2) Cancelling a segment optimization cleans up its unfinished output. On restart, the server skips unfinished optimization output.

## Gridstore and flush durability

### Gridstore default for new deployments

(1.15.0) New deployments use Gridstore as the default embedded key-value store.

### Gridstore flush durability

(1.16.3) Gridstore flushes preserve data during rapid alternating inserts and deletes, and when storage is cleared concurrently with a flush.

### Gridstore recovery after an unsafe shutdown

(1.19.1) Gridstore now recovers from the new-page failure that can follow an unsafe shutdown, including failures that occurred before upgrading.

### Flushes on transient disk I/O errors

(1.16.3) Flushes now preserve changes when a transient disk I/O error occurs. Previously, a flush could lose changes and corrupt data.
