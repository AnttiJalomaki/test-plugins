# Operations and Observability

## Deployment settings, storage, and workers

### Storage environment variables (3.21.0)

Set `GS_MEDIA_PRIVATE_BUCKET_NAME` in place of `GS_MEDIA_BUCKET_NAME` for private storage such as webhook delivery payloads. `AWS_S3_URL_PROTOCOL` is now supported for S3 URLs.

### Self-hosted settings and worker dependencies (3.21.0)

Boolean environment variables accept numeric values and lowercase strings. SQS workers use the `celery[sqs]` extra in place of a direct `pycurl` dependency, and `ENABLE_DEBUG_TOOLBAR` and the debug toolbar have been removed.

### JWT expiration configuration (3.23.0)

Remove `JWT_EXPIRE` from self-hosted configuration. JWT expiration is now enforced without that setting.

### Superuser creation (3.23.0)

`./manage.py createsuperuser` drops support for custom `User` database models.

### Shop domain configuration

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Set the shop domain with the `PUBLIC_URL` environment variable. The `shopDomainUpdate` mutation is removed.

### SQS message groups on retries and checkout completion

Starting in 3.23.49, Celery task retries and automatic checkout completion preserve the SQS FIFO `MessageGroupId`. [Change details](https://github.com/saleor/saleor/pull/20010)

## Migrations and default data

### Default data population during migrations

From 3.23.38, migrations honor `POPULATE_DEFAULTS`, so self-hosted deployments can disable default data population during migration. [Change details](https://github.com/saleor/saleor/pull/19848)

### Category tree migration

3.22.68 fixes a migration that created a category with incorrect MPTT tree values.

## Tracing, metrics, and logs

### OpenTelemetry replaces OpenTracing (3.21.0)

Move self-hosted OpenTracing deployments to an OpenTelemetry-compatible collector for OTLP traces and metrics. The public telemetry stream omits low-level spans such as individual SQL queries, and W3C Trace Context propagates traces across the storefront, API, and synchronous apps.

### GraphQL field usage metric (3.23.0)

The OpenTelemetry metric `saleor.graphql.field.usage` counts resolver calls for deprecated fields and fields that opt in with `monitor_usage=True` on `BaseField`.

### OpenTelemetry auto-instrumentation

3.23.46 adds OpenTelemetry auto-instrumentation to the 3.23 series. [Change details](https://github.com/saleor/saleor/pull/19987)

### JSON log severity field

In 3.22.68, JSON logs expose severity as `level`. Update log parsers and filters that read `levelname`.

## Security dependencies and release maintenance

### Dependency security updates

3.21.70, 3.22.69, and 3.23.33 include security updates for PyJWT and `cryptography`. The 3.22 and 3.23 patches also update `sqlparse`. PyJWT 2.15.0 ships in 3.21.71, 3.22.71, and 3.23.36 to address GHSA-x33g-cr3x-6449 and GHSA-42vr-xj54-vc7v.

### Runtime and dependency security updates

3.22.72 and 3.23.38 ship Python 3.12.15 and security updates for urllib3 and OpenSSL via `cryptography`, and 3.22.73 and 3.23.40 include Django security patches. 3.22.74 and 3.23.43 ship Pillow 13.0.0, and 3.22.75 and 3.23.44 ship `certifi` 2026.10.19 to remove trust in a compromised certificate. [OpenSSL advisory](https://openssl-library.org/news/secadv/20260929.txt) · [Django security releases](https://www.djangoproject.com/weblog/2026/oct/06/security-releases/) · [Pillow security fixes](https://pillow.readthedocs.io/en/stable/releasenotes/13.0.0.html#security) · [Certificate advisory](https://github.com/certifi/python-certifi/security/advisories/GHSA-6q48-6c7w-9gw2)

### Django and OAuth security updates

3.22.77 and 3.23.47 ship Django 5.2.19 and OAuth library security updates. [3.22.77](https://github.com/saleor/saleor/pull/19990) · [3.23.47](https://github.com/saleor/saleor/pull/19991)

### Final 3.21 release

3.21.71 is the final 3.21 release. Upgrade to 3.23 to continue receiving security and bug fixes.

Source batches: `3.21.0`, `3.23.0`, `upcoming-3.24`, `2026-09-saleor-saleor-release-notes`, `2026-10-saleor-saleor-release-notes`, `2026-11-saleor-saleor-release-notes`.
