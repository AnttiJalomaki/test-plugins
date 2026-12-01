# Storage, Deletion, and Compaction

## Thanos clients and storage prefixes

### Thanos clients, named stores, and backends

(3.4.0) Loki supports configuring Thanos-based object-storage clients, including Swift. [Storage configuration examples](https://grafana.com/docs/loki/3.4.x/configure/examples/thanos-storage-configs/)

(3.4.0-update-2) The Thanos object-storage client supports named stores, so a Loki configuration can distinguish multiple store configurations by name.

(3.4.0-update-2) The Thanos object-storage client supports the OSS and BOS backends.

### Thanos retries with congestion control (3.4.0-update-2)

Enabling congestion control disables retries in the Thanos object-storage client.

### Hyphens in Thanos storage prefixes (3.6.0)

Thanos object storage accepts hyphens in `storage_prefix`. [Storage prefix validation](https://github.com/grafana/loki/issues/16934)

## Provider configuration

### S3 chunk delimiters and index filenames

(3.5.0) Configure the S3 chunk key delimiter when using MinIO on Windows so that Loki can write chunk keys compatible with the storage backend. [S3 delimiter configuration](https://github.com/grafana/loki/issues/16319)

(3.7.4) The legacy S3 client handles index filenames correctly when `chunk_delimiter` is set. [Index filename fix](https://github.com/grafana/loki/issues/23165)

### S3 region precedence (3.7.0)

Loki preserves the S3 region selected by the configuration chain when initializing the client. [S3 region handling](https://github.com/grafana/loki/issues/20127)

### Custom GCS endpoints (3.5.0)

Configure a custom endpoint for the Google Cloud Storage client when the deployment needs to use a different service URL. [GCS endpoint configuration](https://github.com/grafana/loki/issues/16419)

### OSS request timeout (3.4.0)

The Alibaba Cloud OSS client has a configurable request timeout.

## Deletion requests and compactor workers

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

### Deletion request IDs, ingress, and Logcli

(3.6.0) Read the deletion request ID from the submission response header. The Helm chart's native ingress includes the log deletion endpoint. [Response header](https://github.com/grafana/loki/issues/19444) · [Native ingress](https://github.com/grafana/loki/issues/14390)

(3.6.0) Use Logcli's delete commands to manage log deletion requests from the command line. [Logcli deletion support](https://github.com/grafana/loki/issues/18375)

## Chunk caches and index-gateway routing

### Chunk cache writeback cutoff (3.4.0)

Configure a duration cutoff to skip cache writeback for older chunks fetched by queriers.

### Index-gateway client shuffle sharding (3.7.0)

Index-gateway clients can route each tenant's requests to a shuffle-sharded subset of gateways. [Client shuffle sharding](https://github.com/grafana/loki/issues/20124)
