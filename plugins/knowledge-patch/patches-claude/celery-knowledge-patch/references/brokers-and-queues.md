# Brokers, Queues, and Publishing

Parenthesized batch IDs attribute guidance to its source context.

## Kombu dependency constraints

### Kombu 5.5 requirement (5.5-2)

> **Prerelease (`5.5-2`):** This guidance may change before stable release.

Celery 5.5.0rc5 raises the minimum Kombu version to the 5.5 series and uses Kombu 5.5.0rc3 for this release candidate.

### Stable Kombu dependency (5.5.0)

Celery 5.5.0 moves to Kombu `5.5.2` and constrains Kombu to the `5.5.x` series. Update any separate Kombu prerelease pin when upgrading.

### Kombu prerelease dependency (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

Celery `5.6.0b1` uses Kombu `5.6.0b2`. Update any separate Kombu pin when installing this beta.

### Kombu prerelease dependency (5.6.0b2)

> **Prerelease (`5.6.0b2`):** This guidance may change before stable release.

This beta moves to Kombu `5.6.0rc1`. Update any separate Kombu pin when installing it.

### Kombu dependency range (5.6-3)

> **Prerelease (`5.6-3`):** This guidance may change before stable release.

Celery 5.6.0rc1 moves to Kombu `5.6.0` and removes the `<5.7` upper bound.

## Google Cloud Pub/Sub

### Google Cloud Pub/Sub broker (5.5-2)

> **Prerelease (`5.5-2`):** This guidance may change before stable release.

Install the `gcpubsub` extra and set `broker_url` to your Google Cloud project.

```sh
pip install "celery[gcpubsub]==5.5.0rc5"
```

```python
broker_url = "gcpubsub://projects/project-id"
```

## SQS transport dependencies

### Kombu minimum for SQS in Celery 5.3.6 (changelog)

Celery 5.3.6 requires Kombu 5.3.4 or newer for compatibility with the JSON request format used by the SQS client. Update any separate Kombu pin when upgrading to this release.

### SQS uses `urllib3` (5.5-2)

> **Prerelease (`5.5-2`):** This guidance may change before stable release.

The SQS broker transport uses `urllib3` through Kombu. SQS deployments can remove `pycurl` from their Celery dependencies.

### SQS requires pycurl again (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

Kombu's SQS transport returns to `pycurl`. Reinstall `pycurl` if you removed it when upgrading to Celery 5.5.

## RabbitMQ queues and native delayed delivery

### RabbitMQ quorum queues (5.5-guide)

Set `task_default_queue_type = "quorum"` to use a quorum queue for the default task queue, which otherwise uses `"classic"`. With `worker_detect_quorum_queues` enabled by default, detected quorum queues trigger native delayed delivery for ETA tasks, and `broker_native_delayed_delivery_queue_type` defaults to `"quorum"` for the delayed-delivery queues.

### Failover brokers with RabbitMQ quorum queues (5.5-3)

With RabbitMQ quorum queues, Celery 5.5.1 accepts a list of failover URLs in `broker_url`. This configuration could previously raise `AttributeError: 'list' object has no attribute 'strip'`.

### Publishing to RabbitMQ quorum queues (5.5-4)

`task.apply_async()` can publish to a RabbitMQ quorum queue selected by the configured routing without an explicit `queue=` argument.

### Queue and exchange types for auto-created queues (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

`task_create_missing_queue_type` selects `"classic"` or `"quorum"` for RabbitMQ queues Celery creates on demand. Set `task_create_missing_queue_exchange_type` to choose their exchange type.

```python
app.conf.task_create_missing_queue_type = "quorum"
app.conf.task_create_missing_queue_exchange_type = "topic"
```

### RabbitMQ delayed-delivery queue bindings (5.6-3)

> **Prerelease (`5.6-3`):** This guidance may change before stable release.

When a native delayed-delivery binding fails, the worker still attempts to bind the remaining queues.

### Broker credentials in native delayed-delivery logs (5.6-4)

> **Prerelease (`5.6-4`):** This guidance may change before stable release.

Celery sanitizes broker URLs in native delayed-delivery logs to keep broker credentials out of plaintext log output.

## Publishing and worker transport options

### Task publishing timeouts (5.5.0)

`Task.apply_async()` forwards `timeout` and `confirm_timeout` to Kombu's producer. The latter bounds the confirmation wait when publisher confirms are enabled.

```python
task.apply_async(timeout=10, confirm_timeout=5)
```

### Worker broker transport options (5.5-4)

Worker broker connections can use transport options that differ from the options used for publishing tasks.

## Redis Sentinel authentication

### Redis Sentinel ACL authentication (5.6-5)

Celery 5.6.1 supports authenticating with a named Redis ACL user and password in Redis Sentinel deployments.
