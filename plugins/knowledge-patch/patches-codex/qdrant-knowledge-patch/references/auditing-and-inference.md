# Auditing and Inference

## Authentication and inference credentials

### API key rotation

*Source: 1.17.0-update-2.*

Configure a secondary API key so the old and new keys can overlap while clients switch keys in a distributed deployment.

### Internal gRPC authentication

*Source: 1.18.0-update-2.*

When API key or JWT authentication is configured, internal gRPC endpoints also require valid credentials.

*Source: 2026-10-qdrant-qdrant-release-notes.*

In 1.19.2, authenticated internal gRPC calls require a read-write API key and support `alt_api_key` for rotation. In 1.20.0, `service.enforce_internal_auth` defaults to `true` when an API key is configured. A distributed deployment logs a startup warning if it has an API key and enforcement is disabled. [Key permissions](https://github.com/qdrant/qdrant/pull/10758) · [Key rotation](https://github.com/qdrant/qdrant/pull/10855) · [Default enforcement](https://github.com/qdrant/qdrant/pull/10854) · [Startup warning](https://github.com/qdrant/qdrant/pull/10718)

### CA certificates for internal requests

*Source: 1.17.0-update-2.*

Internal requests now use the configured CA certificates for TLS verification.

### REST authentication allowlist

*Source: 1.18.2.*

The server now resolves the REST route before applying the authentication allowlist.

### Inference credentials in request headers

*Source: 1.17.0.*

Pass external inference provider API keys in the request header when making inference requests.

### User-Agent on outbound HTTP requests

*Source: 1.16.2.*

The server now sends a `User-Agent` header on outbound HTTP requests.

## Audit events and queries

### Audit logging

*Source: 1.17.0.*

Use audit logging to track API operations that require authentication or authorization.

### Reading and filtering audit logs

*Source: 1.17.1.*

The 1.17.1 build includes a preview API for reading audit log entries.

*Source: 1.18.0.*

The audit log API aggregates entries from all nodes and supports filtering by time range or any field value. Entries include the timestamp, API method, authentication type, access result, and client details.

### Audit log output

*Source: 2026-10-qdrant-qdrant-release-notes.*

Set `audit.output` to `stdout` or `stderr` to send audit events to a process stream. The default is `file`. [Audit log output](https://qdrant.tech/documentation/security/#audit-log-output)

```yaml
audit:
  output: stdout
```

### Audit logs and telemetry

*Source: 1.18.0-update-2.*

Telemetry and metrics report the audit log configuration and data size. Calls to telemetry endpoints are excluded from the audit log.

## Tracing requests

### Request tracing IDs and headers

*Source: 1.17.1.*

Audit log entries include the request tracing ID, so operators can correlate entries with request traces.

*Source: 1.18.0.*

Supply the audit log's tracing ID on a request using the `x-request-id`, `x-tracing-id`, or `traceparent` header.

*Source: 1.19.1.*

Keep request tracing IDs at or below 256 bytes, counting every encoded byte of multibyte characters.

## Snapshot access controls

### Snapshot restores from URLs

*Source: 1.18.0-update-2.*

A server configuration option can disable snapshot restores from URLs.

### Snapshot upload authorization

*Source: 1.18.1.*

The server now authorizes snapshot upload requests before accepting the file.

### Snapshot telemetry with collection-scoped tokens

*Source: 2026-11-qdrant-qdrant-release-notes.*

Starting in 1.20.1, a collection-scoped JWT sees snapshot telemetry only for collections it can access. [Snapshot telemetry scope](https://github.com/qdrant/qdrant/pull/11477)
