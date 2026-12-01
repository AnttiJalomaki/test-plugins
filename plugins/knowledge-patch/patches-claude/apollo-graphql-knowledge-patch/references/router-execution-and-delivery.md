# Apollo Router Execution, Demand Control, and Delivery

## Query planning and resource limits

### Cooperative query-planning cancellation — 2.4.0

Use `mode: measure` to observe planning time before switching to `mode: enforce`, which cancels planning that exceeds `timeout`. The `apollo.router.query_planning.plan.duration` metric and the `query_planning` span expose an `outcome` attribute.

```yaml
supergraph:
  query_planning:
    experimental_cooperative_cancellation:
      enabled: true
      mode: measure
      timeout: 1s
```

### Query-planning memory limit — 2.11.0

Set `memory_limit` under `supergraph.query_planning.experimental_cooperative_cancellation` to bound allocations during planning on Unix builds with `global-allocator` enabled and `dhat-heap` disabled. The first limit reached triggers cancellation and a client error in `enforce` mode or records a cancellation outcome while planning continues in `measure` mode.

```yaml
supergraph:
  query_planning:
    experimental_cooperative_cancellation:
      enabled: true
      mode: enforce
      memory_limit: 50mb
      timeout: 5s
```

### Progressive overrides through local interface implementations — 2.5.0

The native query planner now supports queries through interface implementations in the same subgraph when the implementing fields use labeled `@override` directives.

### Query planning for interface object selections — 2.7.0

The Router can now plan queries whose `__typename` selections previously triggered the "Cannot add selection of field ... to selection set of parent type ... that is potentially an interface object type at runtime" error.

### Operation limits on cached query plans — 2.12.0

Operation-limit warnings now include query text on cache hits. Cached plans also respect enforcement after hot-reloading `warn_only` from `true` to `false`.

### Expanded selection limit — 2.16.0

Set `limits.router.max_recursive_selections` to cap the total selection count after expanding fragment spreads. It defaults to 10,000,000, and `limits.router.warn_only: true` now logs an over-limit operation and allows it to proceed.

```yaml
limits:
  router:
    max_recursive_selections: 10000000
```

## Demand control and list sizing

### Repeatable `@listSize` — 2.12.0

The Router evaluates every `@listSize` on a field and uses the largest `assumedSize` when several are specified. This requires Federation composition support for repeatable `@listSize` in the supergraph schema.

### Nested and list-based `@listSize` sizing — 2.12.0

Demand control can use list arguments and nested input paths as sizing inputs. `@listSize(sizedFields: ...)` can also target nested field paths.

### Per-subgraph demand control — 2.12.0

In `enforce` mode the Router sums estimated cost across all planned fetches for each subgraph. If the operation passes the global limit but a subgraph exceeds its own limit, the Router skips that subgraph and composes the response as though it returned null while continuing the rest of the operation.

```yaml
demand_control:
  enabled: true
  mode: enforce
  strategy:
    static_estimated:
      max: 20
      list_size: 10
      subgraphs:
        all:
          max: 8
          list_size: 10
        subgraphs:
          products:
            max: 6
```

Each named subgraph inherits omitted settings individually from `all`. In this example `products` inherits `list_size: 10`.

### Actual demand cost across subgraph fetches — 2.12.0

The default `demand_control.strategy.static_estimated.actual_cost_mode: by_subgraph` sums actual costs across all subgraph responses, including intermediate fetches. Set it to `response_shape` to calculate actual cost from the final response shape.

### Non-negative demand-control list sizes (2.16.1) — 2.16.0

Static cost estimation treats negative slicing arguments such as `first` as zero and saturates oversized configured `list_size` defaults.

## Error responses and result coercion

### Unknown operation name errors — 2.2.0

An invalid operation name now returns `GRAPHQL_UNKNOWN_OPERATION_NAME` in `extensions.code`.

### Indexed error paths for malformed subgraph responses — 2.5.0

When a malformed subgraph response affects a list, the Router expands the `@` path segment into a separate error for each affected index, for example `["topProducts", 0]` and `["topProducts", 1]`. These indexed paths also appear when `include_subgraph_errors` is `false`.

### Paths for subgraph errors without an entity — 2.13.0

If the Router cannot map a subgraph error to an entity, it attaches the error to the entity's immediate parent. For entities in a list, the error path points to the list itself.

### Experimental orphan error hoisting — 2.13.0

Enable `experimental_hoist_orphan_errors` to move orphan errors to the nearest non-array ancestor and reduce duplication. Per-subgraph settings override `all`, and hoisted paths may diverge from GraphQL's error-path rules.

```yaml
experimental_hoist_orphan_errors:
  all:
    enabled: true
  subgraphs:
    products:
      enabled: false
```

### Result coercion and missing-field errors — 2.8.0, 2.16.0

(2.8.0) Enable `supergraph.enable_result_coercion_errors` to report subgraph values that the Router nullifies because they fail result validation. The GraphQL `errors` array includes `RESPONSE_VALIDATION_FAILED` entries with the affected paths and reasons.

```yaml
supergraph:
  enable_result_coercion_errors: true
```

(2.16.0) With `supergraph.enable_result_coercion_errors: true`, a requested field missing from the merged subgraph response generates a `RESPONSE_VALIDATION_FAILED` GraphQL error. A coercion failure that bubbles through multiple non-null wrappers now produces one error and one `extensions.valueCompletion` entry at the source.

### Subgraph error redaction — 2.2.0

`include_subgraph_errors` supports message redaction and extension-key filtering globally and per subgraph. Unlisted subgraphs inherit `all`. A subgraph can extend the global allow list, remove entries with `exclude_global_keys`, replace it with a deny list that forwards unlisted keys, or redact everything with `false`.

```yaml
include_subgraph_errors:
  all:
    redact_message: true
    allow_extensions_keys: [code]
  subgraphs:
    product:
      redact_message: false
      allow_extensions_keys: [reason]
      exclude_global_keys: [code]
    account:
      deny_extensions_keys: [classification]
    review: false
```

## Deferred responses and HTTP delivery

### Deferred fetches with renamed query roots — 2.4.0

Subgraph fetches for `@defer` now work when the subgraph uses a custom name for its root query type.

### Content length on GraphQL responses — 2.9.0

GraphQL responses with a known body size now include `Content-Length`.
