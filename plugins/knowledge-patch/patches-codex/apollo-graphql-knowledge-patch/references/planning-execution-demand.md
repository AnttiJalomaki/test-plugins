# Planning, Execution, Validation, and Demand Control

## Operation validation and introspection

### Introspection list-nesting depth limit

*Apollo Router; source batches: router-v2-migration, router-v2-migration-update-2.*

With schema introspection enabled, the Router rejects introspection queries that nest list fields beyond its depth limit. The override `limits.introspection_max_depth: false` disables the limit.

To predict which introspection queries the Router rejects for list nesting, use the same criteria as GraphQL.js’s `MaxIntrospectionDepthRule`.

### Query resource exhaustion

*Apollo Router; source batch: 2.1.0.*

Upgrade to 2.1.1 or later for the query resource-exhaustion fixes. On affected releases, the documented mitigation is to set `persisted_queries.enabled`, `persisted_queries.safelist.enabled`, and `persisted_queries.safelist.require_id` all to `true`.

### Unknown operation name errors

*Apollo Router; source batch: 2.2.0.*

An invalid operation name now returns `GRAPHQL_UNKNOWN_OPERATION_NAME` in `extensions.code`.

### Subscription root directives

*Apollo Router; source batch: 2.2.0.*

Starting in 2.2.1, the Router rejects `@skip` and `@include` on subscription root fields during validation.

### Required supergraph link specifications

*Apollo Router; source batch: 2.4.0.*

The native query planner now rejects supergraph schemas with an unknown `@link` specification when its `for` argument is `EXECUTION` or `SECURITY`.

### Query validation error redaction

*Apollo Router; source batch: 2.12.0.*

Enable `supergraph.redact_query_validation_errors` to replace all query validation errors in the client response with a single `invalid query` error whose `extensions.code` is `UNKNOWN_ERROR`.

```yaml
supergraph:
  redact_query_validation_errors: true
```

### Variables in introspection queries

*Apollo Router; source batch: 2.12.0.*

The Router now passes variables to introspection queries, so variable-driven `@include` and `@skip` work during introspection.

### Strict input-object variable validation

*Apollo Router; source batch: 2.12.0.*

The Router validates fields inside input-object variables against their declared types by default, rejecting undeclared fields. Set `supergraph.strict_variable_validation` to `measure` to disable enforcement.

```yaml
supergraph:
  strict_variable_validation: measure
```

### API-schema variable coercion (2.16.1)

*Apollo Router; source batch: 2.16.0.*

Input-object and enum variables are validated against the client-facing API schema, so they reject `@inaccessible` fields and enum values. For an unknown input field, `VALIDATION_INVALID_TYPE_VARIABLE` now reports the type name alone.

### Schema and operation defaults (2.16.1)

*Apollo Router; source batch: 2.16.0.*

Defaults now reject null for non-null types, unknown input-object fields, and invalid enum values, and the Router no longer auto-expands default values. Only operations get non-list-to-list coercion for defaults, and schema validation rejects `@deprecated` on required arguments and required input fields.

### Unique defer labels (2.16.1)

*Apollo Router; source batch: 2.16.0.*

The Router rejects operations that reuse an explicit `@defer` label within the same operation.

## Query planning and federation

### Cooperative query-planning cancellation

*Apollo Router; source batch: 2.4.0.*

Use `mode: measure` to observe planning time before switching to `mode: enforce`, which cancels planning that exceeds `timeout`. The `apollo.router.query_planning.plan.duration` metric and the `query_planning` span expose an `outcome` attribute.

```yaml
supergraph:
  query_planning:
    experimental_cooperative_cancellation:
      enabled: true
      mode: measure
      timeout: 1s
```

### Query-planning memory limit

*Apollo Router; source batch: 2.11.0.*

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

### Progressive overrides through local interface implementations

*Apollo Router; source batch: 2.5.0.*

The native query planner now supports queries through interface implementations in the same subgraph when the implementing fields use labeled `@override` directives.

### Query planning for interface object selections

*Apollo Router; source batch: 2.7.0.*

The Router can now plan queries whose `__typename` selections previously triggered the "Cannot add selection of field ... to selection set of parent type ... that is potentially an interface object type at runtime" error.

## Demand control and list sizing

### Repeatable `@listSize`

*Apollo Router; source batch: 2.12.0.*

The Router evaluates every `@listSize` on a field and uses the largest `assumedSize` when several are specified. This requires Federation composition support for repeatable `@listSize` in the supergraph schema.

### Per-subgraph demand control

*Apollo Router; source batch: 2.12.0.*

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

### Nested and list-based `@listSize` sizing

*Apollo Router; source batch: 2.12.0.*

Demand control can use list arguments and nested input paths as sizing inputs. `@listSize(sizedFields: ...)` can also target nested field paths.

### Actual demand cost across subgraph fetches

*Apollo Router; source batch: 2.12.0.*

The default `demand_control.strategy.static_estimated.actual_cost_mode: by_subgraph` sums actual costs across all subgraph responses, including intermediate fetches. Set it to `response_shape` to calculate actual cost from the final response shape.

### Non-negative demand-control list sizes (2.16.1)

*Apollo Router; source batch: 2.16.0.*

Static cost estimation treats negative slicing arguments such as `first` as zero and saturates oversized configured `list_size` defaults.

## Result coercion and error paths

### Indexed error paths for malformed subgraph responses

*Apollo Router; source batch: 2.5.0.*

When a malformed subgraph response affects a list, the Router expands the `@` path segment into a separate error for each affected index, for example `["topProducts", 0]` and `["topProducts", 1]`. These indexed paths also appear when `include_subgraph_errors` is `false`.

### Result coercion errors

*Apollo Router; source batch: 2.8.0.*

Enable `supergraph.enable_result_coercion_errors` to report subgraph values that the Router nullifies because they fail result validation. The GraphQL `errors` array includes `RESPONSE_VALIDATION_FAILED` entries with the affected paths and reasons.

```yaml
supergraph:
  enable_result_coercion_errors: true
```

### Missing fields in result coercion

*Apollo Router; source batch: 2.16.0.*

With `supergraph.enable_result_coercion_errors: true`, a requested field missing from the merged subgraph response generates a `RESPONSE_VALIDATION_FAILED` GraphQL error. A coercion failure that bubbles through multiple non-null wrappers now produces one error and one `extensions.valueCompletion` entry at the source.

### Paths for subgraph errors without an entity

*Apollo Router; source batch: 2.13.0.*

If the Router cannot map a subgraph error to an entity, it attaches the error to the entity's immediate parent. For entities in a list, the error path points to the list itself.

### Experimental orphan error hoisting

*Apollo Router; source batch: 2.13.0.*

Enable `experimental_hoist_orphan_errors` to move orphan errors to the nearest non-array ancestor and reduce duplication. Per-subgraph settings override `all`, and hoisted paths may diverge from GraphQL's error-path rules.

```yaml
experimental_hoist_orphan_errors:
  all:
    enabled: true
  subgraphs:
    products:
      enabled: false
```

## Operation limits and enforcement

### Operation limits on cached query plans

*Apollo Router; source batch: 2.12.0.*

Operation-limit warnings now include query text on cache hits. Cached plans also respect enforcement after hot-reloading `warn_only` from `true` to `false`.

### Logging operations above a candidate limit

*Apollo Router; source batch: 2.15.0.*

Use a custom telemetry event with a `gt` condition on the `query` selector to log operations above a proposed alias count, depth, height, or root field count before configuring a limit. [Request limits](https://www.apollographql.com/docs/graphos/routing/security/request-limits)

### Expanded selection limit

*Apollo Router; source batch: 2.16.0.*

Set `limits.router.max_recursive_selections` to cap the total selection count after expanding fragment spreads. It defaults to 10,000,000, and `limits.router.warn_only: true` now logs an over-limit operation and allows it to proceed.

```yaml
limits:
  router:
    max_recursive_selections: 10000000
```
