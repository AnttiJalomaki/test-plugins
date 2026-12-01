# Processing and Routing

## Direct and input-scoped routing

### Direct routing (4.2.0)

YAML configurations can route inputs directly to selected outputs. Log routes can evaluate conditions using context variables, and route matching can use labels and plugin names from chunk metadata. Direct routes survive chunk restores and configuration reloads.

### Input-scoped routes (5.0.4)

A route applies to the specific input section that defines it. This prevents cross-routing when several inputs use the same plugin name or omit aliases.

### Input routes in single-input, single-output pipelines in 5.1.5 [^october-notes]

Configured input routes are applied even when the pipeline contains only one input and one output.

## Conditional log and label processing

### Conditional log processing (4.0.0)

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

### Record accessors in the Labels processor (4.0.0)

The `labels` processor accepts record accessor patterns so label processing can reference fields by path.

## Trace sampling

### Trace sampling processor (4.0.0)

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

### Tail sampling reconciliation (5.0-guide)

The `sampling` processor's `legacy_reconcile` option lets tail-sampling users compare the previous reconciliation behavior with the optimized reconciler during upgrades.

## Metric transformations and analysis

### Cumulative-to-delta metrics processor (5.0-guide)

Use the cumulative-to-delta processor to convert cumulative monotonic metrics into delta values before sending them to a backend that expects deltas.

### OpenTelemetry profiles and exponential histograms (5.0.0)

OpenTelemetry profile compatibility expands, and metrics support includes exponential histograms. The cumulative-to-delta processor also supports exponential histograms.

### Topological data analysis processor (5.0-guide)

A topological data analysis processor is available for topology-based analysis of metrics.

## SQL, typed policies, and journald conversion

### Stream processor logical precedence in 5.1.4 [^october-notes]

The stream processor corrects logical operator precedence in SQL expressions. Review queries that combine `AND` and `OR` and use parentheses to make the intended grouping explicit.

### SQL log filtering in 5.2.0 [^november-notes]

The `sql` processor preserves resource and scope groups when it filters logs.

### Fluent Typed Scripting processor in 5.2.0 [^november-notes]

The `fts` processor supports reusable typed policy packs, decoding JSON fields, and unpacking log bodies. LuaLS definitions and a JSON API export are available for policy authoring and tooling.

### Journald to OpenTelemetry logs in 5.2.0 [^november-notes]

Use the `journald_otel` processor to turn journald entries into OpenTelemetry log records.

## Retagging and record retention

### Record retention on failed retagging (5.0.9)

The `rewrite_tag` filter keeps the original record when emitter backpressure or an enqueue error prevents retagging.

### Record metadata on retagging in 5.1.4 [^october-notes]

The `rewrite_tag` filter preserves record metadata when it re-emits a record with a new tag.

### Input processor batching for retagged records in 5.2.0 [^november-notes]

The `rewrite_tag` filter supports opt-in input processor batching when it re-emits records.

## Filter validation and error handling

### Empty batches in the Record Modifier filter in 5.2.0 [^november-notes]

The `record_modifier` filter drops a batch when its rules remove all fields.

### Modify rule argument validation in 5.2.0 [^november-notes]

The `modify` filter rejects rules that supply more arguments than the operation accepts.

### Protected Lua callback errors in 5.2.0 [^november-notes]

With protected callbacks enabled, the `lua` filter isolates a callback error to the record that triggered it and continues processing the rest of the batch.

## Experimental browser processing

### Experimental browser SDK in 5.2.0 and 5.2.1 [^november-notes]

The experimental WebAssembly SDK runs Fluent Bit pipelines in the browser, supports Fluent Typed Scripting, and can drain the local pipeline. In 5.2.1, the SDK can also accept OTLP metrics and traces and report routing decisions.

[^october-notes]: Source batch: `2026-10-fluent-fluent-bit-release-notes`.
[^november-notes]: Source batch: `2026-11-fluent-fluent-bit-release-notes`.
