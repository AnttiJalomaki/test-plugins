# Routing, Processing, and Storage

## Input routes and route scope

### Direct routing[^batch-1]

YAML configurations can route inputs directly to selected outputs. Log routes can evaluate conditions using context variables, and route matching can use labels and plugin names from chunk metadata. Direct routes survive chunk restores and configuration reloads.

### Input-scoped routes[^batch-2]

A route applies to the specific input section that defines it. This prevents cross-routing when several inputs use the same plugin name or omit aliases.

### Input routes in single-input, single-output pipelines in 5.1.5[^batch-3]

Configured input routes are applied even when the pipeline contains only one input and one output.

## Dead letter queue storage

### Dead letter queue[^batch-1]

The dead letter queue preserves invalid chunks, including filesystem-backed chunks, for later inspection and troubleshooting.

### Dead letter queue persistence across restarts[^batch-4]

Dead letter queue data in the storage backlog survives restarts and remains available for inspection.

## Emitter backpressure and retagging

### Filesystem emitter backpressure[^batch-5]

For filesystem-backed emitters such as those used by `rewrite_tag`, `storage.pause_on_chunks_overlimit` now defaults to on, pausing the emitter at `storage.max_chunks_up`. To preserve the previous behavior, explicitly set `storage.pause_on_chunks_overlimit off` on the relevant input.

### Emitter buffering under backpressure[^batch-6]

The emitter counts pending queued bytes toward `mem_buf_limit` and retains buffered records while paused.

### Record retention on failed retagging[^batch-6]

The `rewrite_tag` filter keeps the original record when emitter backpressure or an enqueue error prevents retagging.

### Record metadata on retagging in 5.1.4[^batch-3]

The `rewrite_tag` filter preserves record metadata when it re-emits a record with a new tag.

### Input processor batching for retagged records in 5.2.0[^batch-7]

The `rewrite_tag` filter supports opt-in input processor batching when it re-emits records.

## Conditional log and label processing

### Conditional log processing[^batch-8]

A log processor can use `condition` to decide which records it acts on. Combine rules with `AND` or `OR` and use field operators such as `eq`, `in`, `gt`, `lt`, and `regex`. This block attaches to a YAML input and adds `priority: high` to error records.

```yaml
processors:
  logs:
    - name: content_modifier
      condition:
        operator: AND
        rules:
          - field: '$log["level"]'
            operator: eq
            value: error
      action: insert
      context: log_body
      key: priority
      value: high
```

### Record accessors in the Labels processor[^batch-8]

The `labels` processor accepts record accessor patterns so label processing can reference fields by path.

## Trace sampling and reconciliation

### Trace sampling processor[^batch-8]

Under an input's `processors.traces`, configure `sampling` with `type: head` for probabilistic sampling by percentage or `type: tail` to evaluate collected spans. Tail sampling supports conditions on status code, latency, string, numeric, and boolean attributes, span count, and trace state.

```yaml
pipeline:
  inputs:
    - name: opentelemetry
      port: 4318
      processors:
        traces:
          - name: sampling
            type: tail
            sampling_settings:
              decision_wait: 2s
            conditions:
              - type: boolean_attribute
                key: user.logged
                value: false
```

### Tail sampling reconciliation[^batch-5]

The `sampling` processor's `legacy_reconcile` option lets tail-sampling users compare the previous reconciliation behavior with the optimized reconciler during upgrades.

## Metric conversion and analysis

### Cumulative-to-delta metrics processor[^batch-5]

Use the cumulative-to-delta processor to convert cumulative monotonic metrics into delta values before sending them to a backend that expects deltas.

### OpenTelemetry profiles and exponential histograms[^batch-4]

OpenTelemetry profile compatibility expands, and metrics support includes exponential histograms. The cumulative-to-delta processor also supports exponential histograms.

### Topological data analysis processor[^batch-5]

A topological data analysis processor is available for topology-based analysis of metrics.

## Typed policies and journald conversion

### Fluent Typed Scripting processor in 5.2.0[^batch-7]

The `fts` processor supports reusable typed policy packs, decoding JSON fields, and unpacking log bodies. LuaLS definitions and a JSON API export are available for policy authoring and tooling.

### Journald to OpenTelemetry logs in 5.2.0[^batch-7]

Use the `journald_otel` processor to turn journald entries into OpenTelemetry log records.

## SQL filtering and logical expressions

### SQL log filtering in 5.2.0[^batch-7]

The `sql` processor preserves resource and scope groups when it filters logs.

### Stream processor logical precedence in 5.1.4[^batch-3]

The stream processor corrects logical operator precedence in SQL expressions. Review queries that combine `AND` and `OR` and use parentheses to make the intended grouping explicit.

## Filter batches, rule validation, and callback errors

### Empty batches in the Record Modifier filter in 5.2.0[^batch-7]

The `record_modifier` filter drops a batch when its rules remove all fields.

### Modify rule argument validation in 5.2.0[^batch-7]

The `modify` filter rejects rules that supply more arguments than the operation accepts.

### Protected Lua callback errors in 5.2.0[^batch-7]

With protected callbacks enabled, the `lua` filter isolates a callback error to the record that triggered it and continues processing the rest of the batch.

## Kubernetes and entity enrichment

### Tail tag expansion and Kubernetes metadata in 1.1[^batch-9]

Fluent Bit 1.1 restores absolute-path expansion of `*` in Tail tags after 1.0.x used the basename. For Kubernetes metadata lookup, set `Kube_Tag_Prefix` to the literal part of the Tail tag before `*` followed by the monitored directory with slashes converted to dots, as shown below.

```ini
[INPUT]
    Name tail
    Path /var/log/containers/*.log
    Tag  kube.*

[FILTER]
    Name            kubernetes
    Match           kube.*
    Kube_Tag_Prefix kube.var.log.containers.
```

### Kubernetes owner references[^batch-8]

The `kubernetes` filter can include a pod's owner references in the enriched record so downstream processing can use pod ownership metadata.

### EKS environment detection[^batch-1]

The `kubernetes` filter uses the service account issuer to help detect EKS environments.

### Local Kubernetes metadata for internal logs[^batch-6]

The `kubernetes` filter can enrich Fluent Bit's internal log records from local Kubernetes metadata. Set `kube_namespace_file` when the namespace file is mounted at a custom path.

```ini
[FILTER]
    Name                kubernetes
    Match               internal.*
    kube_namespace_file /etc/fluent-bit/pod-namespace
```

### Kubernetes namespace exclusion in 5.1.2[^batch-10]

The `kubernetes` filter supports namespace-based exclusion.

### Trailing line breaks in Kubernetes bearer tokens in 5.2.1[^batch-7]

The `kubernetes` filter trims trailing line breaks from bearer tokens before using them.

### Telemetry entity attributes[^batch-11]

The `aws` filter sends entity attributes that let downstream systems associate telemetry with the originating entity.

[^batch-1]: 4.2.0.
[^batch-2]: 5.0.4.
[^batch-3]: 2026-10-fluent-fluent-bit-release-notes.
[^batch-4]: 5.0.0.
[^batch-5]: 5.0-guide.
[^batch-6]: 5.0.9.
[^batch-7]: 2026-11-fluent-fluent-bit-release-notes.
[^batch-8]: 4.0.0.
[^batch-9]: upgrade-notes.
[^batch-10]: 2026-09-fluent-fluent-bit-release-notes.
[^batch-11]: 4.0.6.
