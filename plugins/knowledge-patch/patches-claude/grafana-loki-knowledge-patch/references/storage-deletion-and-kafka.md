# Storage, deletion, and Kafka

## Object-storage clients and backends

### Thanos object-storage client (3.4.0)

Loki supports configuring Thanos-based object-storage clients, including Swift. [Storage configuration examples](https://grafana.com/docs/loki/3.4.x/configure/examples/thanos-storage-configs/)

### Thanos named stores (3.4.0-update-2)

The Thanos object-storage client supports named stores, so a Loki configuration can distinguish multiple store configurations by name.

### Thanos OSS and BOS backends (3.4.0-update-2)

The Thanos object-storage client supports the OSS and BOS backends.

### Thanos retries with congestion control (3.4.0-update-2)

Enabling congestion control disables retries in the Thanos object-storage client.

### Hyphens in Thanos storage prefixes (3.6.0)

Thanos object storage accepts hyphens in `storage_prefix`. [Storage prefix validation](https://github.com/grafana/loki/issues/16934)

### OSS request timeout (3.4.0)

The Alibaba Cloud OSS client has a configurable request timeout.

### S3 chunk key delimiter (3.5.0)

Configure the S3 chunk key delimiter when using MinIO on Windows so that Loki can write chunk keys compatible with the storage backend. [S3 delimiter configuration](https://github.com/grafana/loki/issues/16319)

### Index filenames with a custom S3 chunk delimiter (3.7.4)

The legacy S3 client handles index filenames correctly when `chunk_delimiter` is set. [Index filename fix](https://github.com/grafana/loki/issues/23165)

### S3 region precedence (3.7.0)

Loki preserves the S3 region selected by the configuration chain when initializing the client. [S3 region handling](https://github.com/grafana/loki/issues/20127)

### Custom GCS endpoints (3.5.0)

Configure a custom endpoint for the Google Cloud Storage client when the deployment needs to use a different service URL. [GCS endpoint configuration](https://github.com/grafana/loki/issues/16419)

## Chunk cache writeback

### Chunk cache writeback cutoff (3.4.0)

Configure a duration cutoff to skip cache writeback for older chunks fetched by queriers.

## Deletion, retention, and compactor workers

### Horizontally scalable deletion (3.6.0)

Use the experimental compactor workers to process large delete requests or clear a backlog. The main compactor delegates deletion jobs to the workers and performs index compaction and retention itself. [Compactor deployment](https://grafana.com/docs/loki/3.6.x/operations/storage/compactor-horizontal-scaling/) · [Experimental status](https://github.com/grafana/loki/issues/18539)

### SQLite delete-request storage (3.5.0)

The compactor can use SQLite as the database for log deletion requests. [SQLite support](https://github.com/grafana/loki/issues/16437)

### Object-backed deletion markers (3.7.0)

The compactor can store chunk deletion markers in object storage so that pending chunk deletions can survive loss of the compactor's local disk. [Compactor marker storage](https://github.com/grafana/loki/issues/19689)

### Compactor deletion with the Thanos filesystem backend (3.7.4)

The compactor can process log deletion requests when the Thanos object-storage client uses the filesystem backend. [Delete request fix](https://github.com/grafana/loki/issues/22811)

### Structured metadata in delete requests (3.4.0-update-2)

Log deletion now has access to structured metadata when processing filter expressions in a delete request.

### Delete request IDs (3.6.0)

Read the deletion request ID from the submission response header. The Helm chart's native ingress includes the log deletion endpoint. [Response header](https://github.com/grafana/loki/issues/19444) · [Native ingress](https://github.com/grafana/loki/issues/14390)

### Retention matching on discovered service names (3.4.0-update-2)

Loki applies retention matching and usage tracking to push requests with the discovered `service_name` label in place. Per-stream retention selectors can match that label even when the client omits it.

## Kafka ingestion and ingest-limits operation

### Tenant-specific Kafka topics (3.5.0)

Loki's Kafka ingestion path supports separate topics per tenant. [Tenant topic support](https://github.com/grafana/loki/issues/15977)

### Kafka startup without a committed offset (3.4.0-update-2)

Loki starts reading from the beginning of a Kafka partition when there is no committed offset.

### Removed distributor Kafka write paths (3.6.0)

The distributor stops writing to the Kafka metadata topic and removes the tenant-topic tee. Review any consumers that relied on those distributor writes. [Metadata topic](https://github.com/grafana/loki/issues/17525) · [Tenant-topic tee](https://github.com/grafana/loki/pull/19082)

### Ingest-limits Kafka settings (3.6.0)

The ingest-limits service reads its Kafka topic and consumer group from its own configuration and exposes a configurable eviction interval. [Kafka configuration](https://github.com/grafana/loki/issues/17831) · [Eviction interval](https://github.com/grafana/loki/issues/17808)

### Synchronous stream limits per partition (3.6.0-update-2)

The ingest-limits service enforces the maximum stream count for each partition synchronously. A partition can reject new streams as soon as its limit is reached. [Partition stream limits](https://github.com/grafana/loki/issues/17527)

### Partition-consumer cache (3.6.0-update-2)

The ingest-limits configuration can disable the cache used for partition consumers. [Cache setting](https://github.com/grafana/loki/issues/17318)

### Ingest-limits readiness and failover (3.6.0-update-2)

Ingest-limits reports readiness once all its partitions are ready. The limits frontend can fail over to another zone. [Partition readiness](https://github.com/grafana/loki/issues/18092) · [Cross-zone failover](https://github.com/grafana/loki/pull/17408)

### Kafka latency histograms (3.6.0-update-2)

Kafka read and write latency histograms can be enabled for deployments that need latency distributions. [Histogram setting](https://github.com/grafana/loki/issues/17089)
