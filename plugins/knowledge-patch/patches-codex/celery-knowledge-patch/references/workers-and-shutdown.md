# Workers and Shutdown

## Concurrency and worker processes

### Cgroup-aware worker concurrency (2026-11-celery-release-notes)

Pass `--concurrency=auto` to size the worker pool automatically using cgroup limits.

```sh
celery -A proj worker --concurrency=auto
```

### Spawn start method for prefork (2026-11-celery-release-notes)

The asynchronous prefork pool supports the `spawn` process start method.

### Worker hostname in process initialization signals (2026-11-celery-release-notes)

Handlers for `worker_process_init` receive the worker hostname as `sender`.

### Daemonization settings (changelog)

Starting in Celery 5.4, daemonization options can be read from the Celery application’s configuration. Deployments can put these options in shared application settings.

## Acknowledgements, requeueing, and task termination

### Rejection after a hard task timeout (5.5.0)

With late acknowledgments enabled, exceeding the hard time limit now rejects the task when `task_acks_on_failure_or_timeout = False`.

### Separate failure and timeout acknowledgements (2026-11-celery-release-notes)

Configure `acks_on_failure` and `acks_on_timeout` independently for tasks with late acknowledgements.

```python
@app.task(acks_late=True, acks_on_failure=True, acks_on_timeout=False)
def divide(a, b):
    return a / b
```

### Requeue control after worker process loss (2026-11-celery-release-notes)

Set `task_retry_on_worker_lost` to control whether a task is requeued when the worker process executing it is lost.

```python
app.conf.task_retry_on_worker_lost = True
```

### Task termination in gevent workers (5.5.0)

A gevent worker can terminate a running task when the caller uses `result.revoke(terminate=True)`.

## Shutdown behavior

### Time-limited soft shutdown (5.5-guide)

Before a cold shutdown cancels running tasks, a positive `worker_soft_shutdown_timeout` gives them that many seconds to finish (default `0.0`, disabled). Set `worker_enable_soft_shutdown_on_idle = True` to apply the grace period even when no tasks are executing (default `False`).

```python
worker_soft_shutdown_timeout = 10.0
worker_enable_soft_shutdown_on_idle = True
```

### SIGTERM remapping (5.5-guide)

Set `REMAP_SIGTERM=SIGQUIT` in the worker environment to make TERM request cold shutdown, preceded by soft shutdown if enabled.

```sh
export REMAP_SIGTERM=SIGQUIT
```

### Broker heartbeats during warm shutdown (5.6-5)

Workers keep sending configured broker heartbeats during warm shutdown while active tasks finish.

### Task timeouts during cold shutdown (5.6-4)

> **Prerelease (`5.6-4`):** This guidance may change before stable release.

During a worker's cold shutdown, Celery skips marking a task as `FAILURE` when the task times out.

## ETA task memory and prefetch

### ETA task memory limit (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

`worker_eta_task_limit` caps the number of ETA or countdown tasks a worker holds in memory. Set it to bound the number of scheduled tasks the worker can accumulate before they are due.

```python
app.conf.worker_eta_task_limit = 1000
```

### ETA task limit default (5.6-guide)

`worker_eta_task_limit` defaults to `None`, so the number of ETA and countdown tasks a worker can hold is unlimited unless you set a cap.

### Disabling worker prefetch (5.6.0b2)

> **Prerelease (`5.6.0b2`):** This guidance may change before stable release.

The worker option `--disable-prefetch` is supported only with a Redis broker.

```sh
celery -A proj worker --disable-prefetch
```

## Django startup and database connections

### Skipping Django system checks (5.5-guide)

Pass the global `--skip-checks` option before the subcommand to bypass Django's system checks at worker startup.

```sh
celery -A proj --skip-checks worker
```

### Django connection age (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

This beta reverts the change that used Django's `CONN_MAX_AGE` to manage worker database connections.

### Django database connection pools (5.6-3)

> **Prerelease (`5.6-3`):** This guidance may change before stable release.

Celery workers running Django can use Django-managed database connection pools.

### Django pools in prefork workers (5.6-guide)

Celery closes Django's psycopg3 connection pools before forking to avoid `psycopg_pool.PoolTimeout` from inherited pools.

### Django database cleanup (5.6-5)

Celery closes Django database pools only in prefork mode. Worker cleanup skips unopened database connections.
