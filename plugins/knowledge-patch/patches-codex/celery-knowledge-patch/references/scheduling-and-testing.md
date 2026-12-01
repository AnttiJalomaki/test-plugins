# Scheduling and Testing

## Beat schedules and timezone handling

### Crontab strings and month names (5.5.0)

`crontab.from_string()` accepts a five-field cron expression, and `month_of_year` accepts month names.

```python
from celery.schedules import crontab

daily_at_nine = crontab.from_string("0 9 * * *")
january_at_nine = crontab(minute=0, hour=9, month_of_year="jan")
```

### Astronomical dusk schedules (5.6-7)

Celery Beat now computes `dusk_astronomical` using a solar elevation of −18°, correcting when entries using this event become due.

### Local timezone resolution (5.6.0b2)

> **Prerelease (`5.6.0b2`):** This guidance may change before stable release.

When Celery needs the system's local timezone, it tries `tzlocal.get_localzone()` first and falls back to `LocalTimezone` if the lookup fails.

### Beat startup with a saved schedule (5.6-3)

> **Prerelease (`5.6-3`):** This guidance may change before stable release.

Celery Beat's persistent scheduler handles `UnpicklingError` from saved schedule data during initialization.

## Test worker setup

### Custom test worker hostnames (5.5.0)

Pass a `hostname` to `celery.contrib.testing.worker.start_worker()` or supply it through the `celery_worker_parameters` fixture for `celery.contrib.pytest`.

```python
import pytest

@pytest.fixture
def celery_worker_parameters():
    return {"hostname": "test-worker@localhost"}
```

## CLI integration and remote commands

### Celery instances at the Click entry point (5.5.0)

Programmatic callers of the Click CLI can pass a constructed `Celery` instance as the application.

### Custom remote control commands in the CLI (changelog)

Celery 5.4 exposes registered custom remote commands through `celery inspect` or `celery control`, according to how the command was registered.

### Preload options for shell and purge (changelog)

Celery 5.3.4 adds support for application-defined CLI preload options on the `shell` and `purge` subcommands.

### JSON output from inspect (changelog)

Celery 5.2 makes `celery inspect --json` emit valid JSON without requiring `--quiet`.

```sh
celery -A proj inspect --json ping
```
