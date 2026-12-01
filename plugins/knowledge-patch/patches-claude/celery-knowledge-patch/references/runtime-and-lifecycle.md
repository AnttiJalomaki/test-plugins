# Runtime and Worker Lifecycle

Parenthesized batch IDs attribute guidance to its source context.

## Python runtime and support lifetime

### Runtime and dependency support (5.5-guide)

Celery 5.5 supports CPython 3.8 through 3.13 and PyPy 3.10+. The minimum versions are redis-py 4.5.2, Billiard 4.2.1, and Django 2.2.28, and the SQLAlchemy result backend supports both SQLAlchemy 1.4.x and 2.0.x.

### Python 3.9 minimum (5.6.0b2)

> **Prerelease (`5.6.0b2`):** This guidance may change before stable release.

Celery 5.6.0b2 requires Python 3.9 or later. Its PyPy Docker build moves from PyPy 3.10 to 3.11.

### Python runtime support (5.6-guide)

Celery 5.6 is the last series to support Python 3.9. The supported PyPy versions start at 3.11.

### Python 3.10 minimum (2026-11-celery-release-notes)

Celery 5.7 requires Python 3.10 or later. Upgrade Python 3.9 environments before installing this release.

### Celery 5.x support lifetime (5.6-guide)

Celery 5.x receives support until Celery 6.x is released.

### Python limits for optional dependencies (changelog)

Celery 5.3.1 limits its `librabbitmq` dependency (`>=2.0.0`) to Python versions earlier than 3.11 and limits its `pyro4` dependency to Python 3.10 or earlier.

## Dependency constraints and release selection

### Redis client dependency (5.5-4)

Celery 5.5.3 takes its redis-py dependency constraints from Kombu. The release caps redis-py at `5.2.1`.

### Billiard minimum version (5.6-guide)

Celery 5.6 raises the minimum Billiard version to 4.2.4.

### tblib dependency (5.6-3)

> **Prerelease (`5.6-3`):** This guidance may change before stable release.

This release candidate updates `tblib` to `3.2.0`.

### Yanked releases (changelog)

Celery 5.3.2 and 5.3.3 were yanked for breaking changes to SQL result children and eager-task name metadata. Celery 5.3.4 reverted both changes. Celery 5.2.5 was also yanked after a regression in the switch to `importlib`.

## Shutdown and task termination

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

### Task timeouts during cold shutdown (5.6-4)

> **Prerelease (`5.6-4`):** This guidance may change before stable release.

During a worker's cold shutdown, Celery skips marking a task as `FAILURE` when the task times out.

### Broker heartbeats during warm shutdown (5.6-5)

Workers keep sending configured broker heartbeats during warm shutdown while active tasks finish.

### Task termination in gevent workers (5.5.0)

A gevent worker can terminate a running task when the caller uses `result.revoke(terminate=True)`.

## Worker capacity and process setup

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

### Cgroup-aware worker concurrency (2026-11-celery-release-notes)

Pass `--concurrency=auto` to size the worker pool automatically using cgroup limits.

```sh
celery -A proj worker --concurrency=auto
```

### Spawn start method for prefork (2026-11-celery-release-notes)

The asynchronous prefork pool supports the `spawn` process start method.

### Worker hostname in process initialization signals (2026-11-celery-release-notes)

Handlers for `worker_process_init` receive the worker hostname as `sender`.

## Django integration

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

## CLI and deployment

### Daemonization settings (changelog)

Starting in Celery 5.4, daemonization options can be read from the Celery application’s configuration. Deployments can put these options in shared application settings.

### Custom remote control commands in the CLI (changelog)

Celery 5.4 exposes registered custom remote commands through `celery inspect` or `celery control`, according to how the command was registered.

### Preload options for shell and purge (changelog)

Celery 5.3.4 adds support for application-defined CLI preload options on the `shell` and `purge` subcommands.

### JSON output from inspect (changelog)

Celery 5.2 makes `celery inspect --json` emit valid JSON without requiring `--quiet`.

```sh
celery -A proj inspect --json ping
```

### Celery instances at the Click entry point (5.5.0)

Programmatic callers of the Click CLI can pass a constructed `Celery` instance as the application.

## Test worker identity

### Custom test worker hostnames (5.5.0)

Pass a `hostname` to `celery.contrib.testing.worker.start_worker()` or supply it through the `celery_worker_parameters` fixture for `celery.contrib.pytest`.

```python
import pytest

@pytest.fixture
def celery_worker_parameters():
    return {"hostname": "test-worker@localhost"}
```
