# Observability, Security, and Operations

## JDK, logging, image, and TLS security

### JDK mitigation for CVE-2026-114938

On x86-64 CPUs with AVX-512 VBMI, upgrade Java 17.0.6–17.0.21 to 17.0.21.1 or later and Java 21–21.0.13 to 21.0.13.1 or later. For deployments already running Java 25 or 27 outside Flink’s support matrix, the first patched builds are 25.0.5.1 and 27.0.1.1. Move deployments using Java 18–20, 22–24, or 26 to a maintained JDK supported by their Flink release. [Affected JDK versions](https://flink.apache.org/2026/11/18/mitigating-cve-2026-114938-java4shell-in-apache-flink-deployments/#who-is-affected)

Until you can upgrade, add `-XX:-UseBASE64Intrinsics` to `env.java.opts.all` to disable the affected Base64 intrinsic in every Flink process. The flag requires Java 11 or later. Preserve any existing JVM options and append the flag to them. Docker accepts the same setting through `FLINK_PROPERTIES`. With the Kubernetes Operator, put it under `spec.flinkConfiguration` in the `FlinkDeployment`. [JVM workaround](https://flink.apache.org/2026/11/18/mitigating-cve-2026-114938-java4shell-in-apache-flink-deployments/#until-you-can-upgrade)

```yaml
env.java.opts.all: -XX:-UseBASE64Intrinsics
```

Re-pull the existing `flink` and `apache/flink` tags for Flink 2.3.0, 2.2.1, 2.1.3, and 1.20.5, or the `apache/flink-kubernetes-operator` tags for Operator 1.16.1 and 1.15.0. Kubernetes can reuse an older cached image with `imagePullPolicy: IfNotPresent`. For an older operator image, set the flag through the Helm values `jvmArgs.operator` and `jvmArgs.webhook`. [Rebuilt images](https://flink.apache.org/2026/11/18/mitigating-cve-2026-114938-java4shell-in-apache-flink-deployments/#docker-images)

### PyFlink logging security fix (1.20.3)

Upgrade PyFlink to 1.20.3 or later for the logging vulnerability fix in `PythonEnvUtils`. [FLINK-38035](https://issues.apache.org/jira/browse/FLINK-38035)

### Log4j is upgraded to 2.24.3 (2.0.1)

Flink upgrades Log4j to 2.24.3 to address critical vulnerabilities. [FLINK-37810](https://issues.apache.org/jira/browse/FLINK-37810)

### Commons Lang is upgraded to 3.18.0 (2.1.1)

The bundled `org.apache.commons:commons-lang3` dependency moves from `3.12.0` to `3.18.0` to mitigate CVE-2025-48924. [FLINK-38193](https://issues.apache.org/jira/browse/FLINK-38193)

### Security cookies excluded from debug logs (1.20.4)

Flink excludes sensitive security cookie information from JobManager and TaskManager debug logs. [FLINK-38815](https://issues.apache.org/jira/browse/FLINK-38815)

### Docker images set the runtime user with `USER` (1.20.4)

Flink's Docker images set the runtime user through the Dockerfile `USER` instruction, replacing the use of `gosu` at startup. [FLINK-37881](https://issues.apache.org/jira/browse/FLINK-37881)

### Default TLS cipher suites change (1.20.4)

Flink updates its default TLS cipher-suite list. Deployments that inherit the default pick up the new list on upgrade. [FLINK-39022](https://issues.apache.org/jira/browse/FLINK-39022)

## REST response compatibility

### REST responses drop job and TaskManager fields (2.0-migration)

`/taskmanagers/:taskmanagerid` drops `metrics.memorySegmentsAvailable` and `metrics.memorySegmentsTotal`, and `/jobs/:jobid/config` drops `execution-mode`. Job vertex, subtask, and TaskManager responses also drop `host`, `subtasks.host`, or `taskmanagers.host` where those fields were exposed.

### HTTP 304 responses close affected proxy connections (2.1.3)

Flink includes `Connection: close` on affected `304 Not Modified` responses so proxies can retire those connections from their pools. [FLINK-39761](https://issues.apache.org/jira/browse/FLINK-39761)

## Metric reporters and labels

### Per-split watermark and activity metrics (2.1-migration)

For each source split, `currentWatermark` reports its last received watermark. The gauges `activeTimeMsPerSecond`, `pausedTimeMsPerSecond`, and `idleTimeMsPerSecond` report milliseconds per second spent active, paused by watermark alignment, or marked idle, and `accumulatedActiveTimeMs`, `accumulatedPausedTimeMs`, and `accumulatedIdleTimeMs` report the corresponding totals since split registration. [FLINK-37410](https://issues.apache.org/jira/browse/FLINK-37410)

### Per-operator metric labels (2.2-migration)

Assign custom metric variables to an operator or transformation so metric reporters can turn them into tags or labels on its metrics. [FLINK-38158](https://issues.apache.org/jira/browse/FLINK-38158)

### `MetricConfig` accepts native values (2.1.2)

Metric reporter options in `MetricConfig` can use native types, such as integers and booleans. [FLINK-39130](https://issues.apache.org/jira/browse/FLINK-39130)

### Prometheus reporter uses its configured port (2.1.2)

The Prometheus reporter now starts with its configured settings, including the port. [FLINK-38704](https://issues.apache.org/jira/browse/FLINK-38704)

### OpenTelemetry reporter packages its required classes (2.0.1)

The OpenTelemetry reporter artifact includes its previously missing classes. [FLINK-37556](https://issues.apache.org/jira/browse/FLINK-37556)

### OpenTelemetry gRPC metric compression and batching (2.3-migration)

Set `metrics.reporter.otel.exporter.compression` to `gzip` to compress exports, or leave the default `none`. Set `metrics.reporter.otel.batch.size` to split an export across gRPC calls, with the default `0` leaving batching disabled. [FLINK-38603](https://issues.apache.org/jira/browse/FLINK-38603)

## Checkpoint tracing and system events

### Checkpoint trace detail and child spans (2.2-migration)

Set `traces.checkpoint.span-detail-level` to control checkpoint trace detail, with task and subtask span trees at the highest levels. Reported custom spans can also contain child spans. [Checkpoint span detail](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/deployment/config/#traces-checkpoint-span-detail-level) [Traces](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/ops/traces/)

### Built-in events in event reporters (2.2-migration)

Configured event reporters can now receive built-in Flink system events alongside custom events. [FLINK-37426](https://issues.apache.org/jira/browse/FLINK-37426)

## Web UI and rescale inspection

### Adaptive Scheduler rescale history (2.3-migration)

Set `web.adaptive-scheduler.rescale-history.size` to a positive per-job retention count to record rescale events and populate the **Rescales** tab for Adaptive Scheduler streaming jobs. The default is `0`, which disables history, and `/jobs/overview` now returns `schedulerType` and `jobType`. [FLINK-38333](https://issues.apache.org/jira/browse/FLINK-38333) [FLINK-22258](https://issues.apache.org/jira/browse/FLINK-22258)

- `/jobs/:jobid/rescales/overview`
- `/jobs/:jobid/rescales/history`
- `/jobs/:jobid/rescales/details/:rescaleuuid`
- `/jobs/:jobid/rescales/summary`

### Job graph selection in Chrome (1.20.4)

Clicking a job graph node in the Flink Web UI works in Chrome 144 and later. [FLINK-39017](https://issues.apache.org/jira/browse/FLINK-39017)

### Job overview metrics after nodes finish (1.20.4)

The Web UI can show busyness, backpressure, and data skew when some nodes have already finished. [FLINK-39394](https://issues.apache.org/jira/browse/FLINK-39394)

## HistoryServer retention

### HistoryServer archive age and count limits (2.2-migration)

Set `historyserver.archive.retained-ttl` to expire job archives by age. Combine it with `historyserver.archive.retained-jobs` to also cap the number of retained jobs. [FLINK-38229](https://issues.apache.org/jira/browse/FLINK-38229)

```yaml
historyserver.archive.retained-ttl: 7 d
historyserver.archive.retained-jobs: 100
```

### HistoryServer cleans up local files (2.1.1)

Flink fixes a case where the HistoryServer could retain local files indefinitely. [FLINK-38344](https://issues.apache.org/jira/browse/FLINK-38344)

## Kubernetes Operator logging and metrics

### Helm can select Logback for the operator (Kubernetes Operator 1.15.0)

Set `logging.framework=logback` at installation to use Logback. Log4j2 remains the default. The chart bundles customizable `logback-operator.xml` and `logback-console.xml` files.

```sh
helm install flink-operator helm/flink-kubernetes-operator --set logging.framework=logback
```

### Operator metric reporter packaging and configuration (Kubernetes Operator 1.15.0)

The Helm chart includes `flink-metrics-dropwizard`. Use the `kubernetes.operator.metrics.*` prefix for reporter settings that apply to the operator itself.

## Flink Agents event logs and metrics

### Event logging controls (Flink Agents 0.3.0)

The Flink Web UI displays EventLog by default. Log levels can be set per event type.

### Model and action metrics (Flink Agents 0.3.0)

Flink Agents exposes key-value metric groups for model and action dimensions and reports chat model retries.

## Source build verification

### Maven wrapper checksum validation on macOS (1.20.3)

When building Flink from source on macOS, `mvnw` can validate the Maven wrapper's SHA-256 checksum. [FLINK-37181](https://issues.apache.org/jira/browse/FLINK-37181)
