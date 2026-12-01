# Observability

## Signal selection and trace detail

### Entry point and router observability

*Attribution: 3.3.0.*

Set `accessLogs`, `metrics`, or `tracing` under `entryPoints.<name>.observability` to set entry point defaults for globally enabled signals. Override those defaults for a router under `http.routers.<name>.observability`, for example with `observability: {accessLogs: false}`.

### IngressRoute child router observability

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.15, the Kubernetes CRD provider accepts observability metadata on child routers in a multi-layer routing configuration. [Child router metadata](https://github.com/traefik/traefik/pull/14018)

### Trace verbosity

*Attribution: 3.5.0.*

Tracing emits fewer spans by default. Increase trace verbosity when you need more detail about middleware execution. [Trace verbosity](https://github.com/traefik/traefik/pull/11870)

## OTLP logs and access log correlation

### Experimental OTLP logs

*Attribution: 3.3.0.*

Set `experimental.otlpLogs: true` in static configuration to enable OTLP log export. Configure exporters under `log.otlp` and `accessLog.otlp` for application logs and access logs, respectively.

```yaml
experimental:
  otlpLogs: true
accessLog:
  otlp:
    http:
      endpoint: http://collector:4318/v1/logs
```

### Access logs with OTLP

*Attribution: 3.7.0.*

Access logs can go to stdio while also exporting to OTLP. Ingress access logs gain Kubernetes Ingress fields, and access-log trace context attributes follow OpenTelemetry conventions. [Stdio and OTLP](https://github.com/traefik/traefik/pull/12307) · [Ingress fields](https://github.com/traefik/traefik/pull/12913) · [Trace attributes](https://github.com/traefik/traefik/pull/12801)

### Trace context in access logs

*Attribution: 3.2.0.*

Access logs include the trace ID and the entry point span ID when trace context is available. Use those IDs to correlate the request with its trace.

### Access log field names

*Attribution: 2026-11-traefik-traefik-release-notes.*

Use `entryPointName` for the entry point and `trace_id` and `span_id` for trace correlation when parsing JSON access logs. [JSON access log fields](https://github.com/traefik/traefik/pull/14302)

### ForwardAuth user in access logs

*Attribution: 3.2.0.*

Set `forwardAuth.logUserHeader: X-Auth-User` when the authentication service returns the username in its `X-Auth-User` response header. The value becomes the access log's client username.

### OTLP access log fields

*Attribution: 3.7.13.*

OTLP access-log body formatting now uses the entry's assigned level and timestamp. [OTLP formatting](https://github.com/traefik/traefik/pull/13767)

### IngressRoute metadata in access logs

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.14, access logs can include metadata from the Kubernetes `IngressRoute` that handled a request. [IngressRoute metadata](https://github.com/traefik/traefik/pull/12985)

### Access log query parameters

*Attribution: 2026-11-traefik-traefik-release-notes.*

Version 3.8.0 includes an option to omit query parameters from the access log's `RequestPath` field. [Query parameter omission](https://github.com/traefik/traefik/pull/13091)

### Access log rotation

*Attribution: 2026-10-traefik-traefik-release-notes.*

The 3.7.14 documentation clarifies that `USR1` reopens only the access log file during log rotation. [Access log signal](https://github.com/traefik/traefik/pull/13955)

## Metrics and resource attributes

### OTLP metrics service name

*Attribution: 3.2.0.*

Set `metrics.otlp.serviceName` to control the `service.name` resource attribute on exported metrics.

### OTLP metrics resource attributes

*Attribution: 3.5.0.*

Set `metrics.otlp.resourceAttributes` to add resource attributes to exported metrics. [Metrics resource attributes](https://github.com/traefik/traefik/pull/11908)

```yaml
metrics:
  otlp:
    http:
      endpoint: http://collector:4318/v1/metrics
    resourceAttributes:
      deployment.environment.name: production
```

### Kubernetes resource attributes in telemetry

*Attribution: 3.5.0.*

In Kubernetes, OpenTelemetry logs and traces automatically carry Kubernetes resource attributes. [Automatic resource attributes](https://github.com/traefik/traefik/pull/11906)

### InfluxDB 2 token files

*Attribution: 3.7.0.*

`metrics.influxdb2.token` accepts a file path for loading the metrics token from a mounted secret. [Token files](https://github.com/traefik/traefik/pull/12458)

### QUERY metrics label

*Attribution: 2026-11-traefik-traefik-release-notes.*

HTTP metrics recognize `QUERY` as a method label in 3.8.0. [QUERY metrics labeling](https://github.com/traefik/traefik/pull/13667)

## Configuration redaction

### Static provider redaction

*Attribution: 2026-11-traefik-traefik-release-notes.*

Versions 2.11.64, 3.7.20, and 3.8.0 redact static plugin provider configuration in logs. The two v3 releases also redact static provider fields for Docker, Swarm, HTTP, and Knative. [Plugin provider redaction](https://github.com/traefik/traefik/pull/14304) · [Provider field redaction](https://github.com/traefik/traefik/pull/14305)
