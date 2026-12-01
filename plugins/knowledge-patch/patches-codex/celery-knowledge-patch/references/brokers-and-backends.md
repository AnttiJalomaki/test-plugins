# Brokers and Result Backends

## Broker connections

### Google Cloud Pub/Sub broker (5.5-2)

> **Prerelease (`5.5-2`):** This guidance may change before stable release.

Install the `gcpubsub` extra and set `broker_url` to your Google Cloud project.

```sh
pip install "celery[gcpubsub]==5.5.0rc5"
```

```python
broker_url = "gcpubsub://projects/project-id"
```

### Worker broker transport options (5.5-4)

Worker broker connections can use transport options that differ from the options used for publishing tasks.

### Redis Sentinel ACL authentication (5.6-5)

Celery 5.6.1 supports authenticating with a named Redis ACL user and password in Redis Sentinel deployments.

## Result keys, metadata, and state

### Result key prefix separators (5.5.0)

When `global_keyprefix` already ends in a separator, Celery uses it as supplied. A prefix such as `myapp:` now produces task result keys beginning with `myapp:celery-task-meta-`, which changes the keys used to look up results written with the extra separator.

### Periodic task names in result metadata (5.6-5)

`result_extended` enables extended result fields such as task arguments. For backends that record periodic task names, supply the schedule entry name in the `periodic_task_name` message header.

```python
task.apply_async(headers={"periodic_task_name": "nightly-report"})
```

### Immediate result state for revoked tasks (5.6-6)

When a worker processes a task revocation, Celery immediately records `REVOKED` in the configured result backend. Callers can observe the new state through `AsyncResult.state`.

### Request-level `ignore_result` precedence (5.6-7)

When deciding whether to store a result, Celery gives the task request’s `ignore_result` value precedence over the task definition’s setting.

### Result suppression across retries (2026-11-celery-release-notes)

Task retries preserve the request's `ignore_result` override.

### First successful result preservation (2026-11-celery-release-notes)

The database, MongoDB, and Cassandra result backends support retaining the first `SUCCESS` result for a task ID when later attempts write to the same ID.

## Redis authentication and connection names

### Redis result backend credential providers (5.6.0b2)

> **Prerelease (`5.6.0b2`):** This guidance may change before stable release.

The Redis result backend accepts a `credential_provider` for connections that obtain authentication credentials through a provider.

### Redis result backend credential setting (5.6-guide)

Set `redis_backend_credential_provider` to configure the Redis result backend's credential provider for authentication such as AWS ElastiCache IAM.

### Redis client names (5.6.0b2)

> **Prerelease (`5.6.0b2`):** This guidance may change before stable release.

Celery can assign a client name to a Redis connection so you can identify it in Redis's client list.

### Redis result backend client name setting (5.6-guide)

Set `redis_client_name` to label Redis result backend connections in Redis's client list.

```python
app.conf.redis_client_name = "orders-results"
```

## Redis retries, expiration, and chord accounting

### Redis result backend retries (5.5-guide)

The Redis result backend now treats transient Redis connection errors as eligible for retry when backend retries are enabled.

### Additional Redis connection errors (2026-11-celery-release-notes)

The Redis result backend can be configured to treat additional exception types as connection errors.

### Redis chord and failure expiration (2026-11-celery-release-notes)

Set `result_chord_expires` to control the lifetime of Redis keys used to track chords, and `result_failure_expires` to set the lifetime of stored failure results.

```python
app.conf.result_chord_expires = 3600
app.conf.result_failure_expires = 86400
```

### Redis chord completion counts (2026-11-celery-release-notes)

The Redis result backend counts each header task once toward chord completion, even if it reports more than once.

## SQL backend initialization and operations

### SQL result backend table creation (5.5-guide)

`database_create_tables_at_setup` defaults to `True`, so the SQLAlchemy result backend creates its tables during initialization. Set `database_create_tables_at_setup = False` to defer creation until the tables are needed.

### SQL engine options with `NullPool` (5.6-7)

When the SQLAlchemy result backend uses `NullPool`, Celery filters incompatible pooling options out of `database_engine_options` before creating the engine.

### Database result backend retries (2026-11-celery-release-notes)

The SQL result backend accepts retry configuration for database operations.

### Database result serializer (2026-11-celery-release-notes)

The SQL result backend honors `result_serializer` when serializing task results.

### Database engine callback (2026-11-celery-release-notes)

The SQL result backend's `SessionManager` supports an `engine_callback` hook for engine setup.

## Storage backend integrations

### GCS result backend (changelog)

Celery 5.4 adds GCS as a storage backend for task results.

### Managed credentials for the Blob Storage result backend (5.5.0)

The `azureblockblob` result backend can authenticate with managed credentials, allowing workers to access the storage account through their managed identity.

### Azure Blob Storage result backend timeouts (changelog)

Celery 5.2 lets deployments configure connection and read timeouts separately for the Azure Blob Storage result backend.

### DynamoDB Local on a remote host (5.5.0)

The DynamoDB result backend accepts a DynamoDB Local endpoint on a separate host, so workers can use a local emulator running in another container.

### Cassandra backend port (5.5.0)

The Cassandra result backend honors `cassandra_port` when connecting to servers on a custom port.

### MongoDB result metadata (changelog)

Celery 5.3.4 honors `result_extended` when reading MongoDB task metadata and stores `date_done` as a datetime value. Queries against the collection can use datetime comparisons on that field.

### Filesystem result expiration (5.5-4)

The filesystem result backend honors `result_expires` for results stored on disk.

### Forgetting CouchDB results (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

With the CouchDB result backend, `AsyncResult.forget()` can delete a stored result without raising the previous bytes-versus-string `TypeError`.

### ArangoDB HTTPS verification (changelog)

Celery 5.2 adds HTTPS certificate verification support to the ArangoDB result backend.

### pymemcache result backend support (2026-11-celery-release-notes)

Celery can use the `pymemcache` client for a Memcached result backend.
