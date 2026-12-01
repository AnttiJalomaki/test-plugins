# Compatibility and Upgrade Decisions

## Python and support lifetime

### Python 3.10 minimum (2026-11-celery-release-notes)

Celery 5.7 requires Python 3.10 or later. Upgrade Python 3.9 environments before installing this release.

### Python runtime support (5.6-guide)

Celery 5.6 is the last series to support Python 3.9. The supported PyPy versions start at 3.11.

### Python 3.9 minimum (5.6.0b2)

> **Prerelease (`5.6.0b2`):** This guidance may change before stable release.

Celery 5.6.0b2 requires Python 3.9 or later. Its PyPy Docker build moves from PyPy 3.10 to 3.11.

### Runtime and dependency support (5.5-guide)

Celery 5.5 supports CPython 3.8 through 3.13 and PyPy 3.10+. The minimum versions are redis-py 4.5.2, Billiard 4.2.1, and Django 2.2.28, and the SQLAlchemy result backend supports both SQLAlchemy 1.4.x and 2.0.x.

### Celery 5.x support lifetime (5.6-guide)

Celery 5.x receives support until Celery 6.x is released.

### Python limits for optional dependencies (changelog)

Celery 5.3.1 limits its `librabbitmq` dependency (`>=2.0.0`) to Python versions earlier than 3.11 and limits its `pyro4` dependency to Python 3.10 or earlier.

## Kombu and transport dependency changes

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

### Kombu minimum for SQS in Celery 5.3.6 (changelog)

Celery 5.3.6 requires Kombu 5.3.4 or newer for compatibility with the JSON request format used by the SQS client. Update any separate Kombu pin when upgrading to this release.

### SQS uses `urllib3` (5.5-2)

> **Prerelease (`5.5-2`):** This guidance may change before stable release.

The SQS broker transport uses `urllib3` through Kombu. SQS deployments can remove `pycurl` from their Celery dependencies.

### SQS requires pycurl again (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

Kombu's SQS transport returns to `pycurl`. Reinstall `pycurl` if you removed it when upgrading to Celery 5.5.

## Other dependency constraints

### Redis client dependency (5.5-4)

Celery 5.5.3 takes its redis-py dependency constraints from Kombu. The release caps redis-py at `5.2.1`.

### Billiard minimum version (5.6-guide)

Celery 5.6 raises the minimum Billiard version to 4.2.4.

### PyMongo 4.12 support (5.6-3)

> **Prerelease (`5.6-3`):** This guidance may change before stable release.

The MongoDB result backend supports PyMongo `4.12`.

### tblib dependency (5.6-3)

> **Prerelease (`5.6-3`):** This guidance may change before stable release.

This release candidate updates `tblib` to `3.2.0`.

### Elastic client 8.x support (changelog)

Celery 5.3.5 adds basic Elasticsearch result backend support with the 8.x client. Celery 5.4.0 caps both `elasticsearch` and `elastic-transport` at 8.13.0.

## Yanked releases

### Yanked releases (changelog)

Celery 5.3.2 and 5.3.3 were yanked for breaking changes to SQL result children and eager-task name metadata. Celery 5.3.4 reverted both changes. Celery 5.2.5 was also yanked after a regression in the switch to `importlib`.
