# Upgrading and Compatibility

## Runtime and database requirements

### Supported Python and database versions (6.1)

Django 6.1 supports Python 3.12, 3.13, and 3.14. The minimum database versions are PostgreSQL 15, MySQL 8.4, MariaDB 10.11, and SQLite 3.37.

### Python 3.15 support (2026-11-django-release-notes)

Django 6.1.3 adds compatibility with Python 3.15.

### Runtime and GIS requirements (5.1)

Django requires `asgiref` 3.8.1 or later. GeoDjango drops support for PostGIS 2.5, GDAL 2.4, and PROJ versions below 6.

### ASGI dependency (6.0)

Django 6.0 requires `asgiref` 3.9.1 or later.

### Oracle driver compatibility (2026-11-django-release-notes)

Django 6.1.3 supports `oracledb` 26.0.0 and later.

### SQL parser compatibility (6.0.8)

Django 6.0.8 supports `sqlparse` 0.5.5.

## REST framework integration

### REST framework 3.16 version requirements (5.2-guide)

Django REST framework 3.16 requires Django 4.2 or newer and Python 3.9 or newer. It adds full support for Django 5.1 and 5.2 and Python 3.13.

### REST framework uniqueness validation (5.2-guide)

Django REST framework 3.16 improves generated serializer validators for `UniqueConstraint` declarations involving nullable fields or a `condition`.

## Release catalog snapshot and development preview

### Django 6.1 maintenance releases (release-and-upgrade-catalog)

Django 6.1.2 is the newest final release listed in the catalog snapshot. The 6.1 series also lists 6.1.1. [6.1.1 release notes](https://docs.djangoproject.com/en/dev/releases/6.1.1/) · [6.1.2 release notes](https://docs.djangoproject.com/en/dev/releases/6.1.2/)

### Django 6.2 development status (release-and-upgrade-catalog)

The catalog marks Django 6.2 as under development. Use its release notes to preview changes when planning a future upgrade. [Django 6.2 release notes](https://docs.djangoproject.com/en/dev/releases/6.2/)
