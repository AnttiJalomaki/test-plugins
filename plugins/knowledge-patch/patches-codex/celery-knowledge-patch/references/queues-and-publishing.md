# Queues and Publishing

## RabbitMQ queue declarations and routing

### RabbitMQ quorum queues (5.5-guide)

Set `task_default_queue_type = "quorum"` to use a quorum queue for the default task queue, which otherwise uses `"classic"`. With `worker_detect_quorum_queues` enabled by default, detected quorum queues trigger native delayed delivery for ETA tasks, and `broker_native_delayed_delivery_queue_type` defaults to `"quorum"` for the delayed-delivery queues.

### Queue and exchange types for auto-created queues (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

`task_create_missing_queue_type` selects `"classic"` or `"quorum"` for RabbitMQ queues Celery creates on demand. Set `task_create_missing_queue_exchange_type` to choose their exchange type.

```python
app.conf.task_create_missing_queue_type = "quorum"
app.conf.task_create_missing_queue_exchange_type = "topic"
```

### Failover brokers with RabbitMQ quorum queues (5.5-3)

With RabbitMQ quorum queues, Celery 5.5.1 accepts a list of failover URLs in `broker_url`. This configuration could previously raise `AttributeError: 'list' object has no attribute 'strip'`.

### Publishing to RabbitMQ quorum queues (5.5-4)

`task.apply_async()` can publish to a RabbitMQ quorum queue selected by the configured routing without an explicit `queue=` argument.

## Native delayed delivery

### RabbitMQ delayed-delivery queue bindings (5.6-3)

> **Prerelease (`5.6-3`):** This guidance may change before stable release.

When a native delayed-delivery binding fails, the worker still attempts to bind the remaining queues.

### Broker credentials in native delayed-delivery logs (5.6-4)

> **Prerelease (`5.6-4`):** This guidance may change before stable release.

Celery sanitizes broker URLs in native delayed-delivery logs to keep broker credentials out of plaintext log output.

## Publishing controls and signing

### Task publishing timeouts (5.5.0)

`Task.apply_async()` forwards `timeout` and `confirm_timeout` to Kombu's producer. The latter bounds the confirmation wait when publisher confirms are enabled.

```python
task.apply_async(timeout=10, confirm_timeout=5)
```

### Passphrase for a task-signing key (changelog)

Celery 5.3 adds the `security_key_password` setting for loading an encrypted private key used by the signing serializer.
