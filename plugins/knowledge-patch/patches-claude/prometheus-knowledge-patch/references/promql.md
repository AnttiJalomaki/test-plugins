# PromQL

## Ranges, duration expressions, and evaluation time

### Left-open ranges and lookback

(3.0-migration)

PromQL excludes samples exactly at the start of a range or lookback window. An aligned `rate(requests_total[1m:1m])` can return no data because the subquery supplies only one sample, so widen the window to `rate(requests_total[2m:1m])` to include two one-minute steps.

### Duration expressions and renamed bounds functions

(3.4.0; 3.6.0; 3.13.0; 3.13.2-3.14.0)

A PromQL range selector can calculate its duration from an arithmetic expression (3.4.0):

```promql
rate(http_requests_total[5m * 2])
```

In 3.6.0, `--enable-feature=promql-duration-expr` enables `step()`, `min()`, and `max()` in duration expressions. The following range query uses a lookback window of at least five minutes and widens it when the query step is larger:

```promql
rate(http_requests_total[max(5m, step())])
```

Rename `min()` and `max()` in experimental duration expressions to `min_of()` and `max_of()` (3.13.0). These are also available as experimental scalar functions, each taking two scalar arguments:

```promql
rate(http_requests_total[max_of(5m, step())])
```

Duration expressions are enabled by default, and `promql-duration-expr` is a no-op (3.13.2-3.14.0). The web query editor highlights, autocompletes, and lints duration expressions in range selectors and subqueries.

### Millisecond range precision

(3.5.0)

A range selector such as `[1001ms]` now retains its full millisecond duration during evaluation.

### Invalid duration expressions

(3.12.0)

PromQL rejects duration expressions that evaluate to `NaN`, infinity, or a value outside the supported duration range.

### Experimental query timing functions

(3.12.0)

With experimental PromQL functions enabled, `start()` and `end()` return the query bounds as Unix timestamps in seconds. `range()` and `step()` return the query span and evaluation step in seconds, and `range()` also works in duration expressions.

```promql
rate(http_requests_total[5m + range()])
```

### Time modifiers follow range selectors

(2026-09-prometheus-prometheus-release-notes)

Place duration-expression offsets and `@ start()` or `@ end()` after the range selector, as in `rate(http_requests_total[5m] @ end())`. Prometheus 3.15.0 rejects those modifiers before the range.

### Fixed timestamps on empty ranges

(3.10.0-update-2)

PromQL can now evaluate an empty range with the `@` modifier without panicking.

### Fixed-time subqueries in step-dependent calls

(2026-09-prometheus-prometheus-release-notes)

A subquery pinned with `@` can supply the range vector to a function such as `quantile_over_time()` whose other argument varies by step. This combination could previously return an empty result.

## Extended range selectors

### Anchored and smoothed selector availability

(3.7.0; 2026-11-prometheus-prometheus-release-notes)

In 3.7.0, enable `--enable-feature=promql-extended-range-selectors` to use the experimental `anchored` and `smoothed` range modifiers with `rate()`. Starting in 3.7.2, `anchored` and `smoothed` can also be used as metric and label names without a parse error.

```promql
rate(http_requests_total[5m] anchored)
rate(http_requests_total[5m] smoothed)
```

Prometheus 3.16 enables `anchored` and `smoothed` selectors by default. Queries using them no longer require `--enable-feature=promql-extended-range-selectors` (2026-11-prometheus-prometheus-release-notes).

### Anchored range boundaries

(feature-flags)

An `anchored` range uses the latest sample at or before the start within the lookback delta, falling back to the first sample in the range, and ends at the last sample in the range. Use it for changes between observed values without extrapolation or interpolation.

```promql
increase(http_requests_total[5m] anchored)
```

### Smoothed selectors in rules

(feature-flags)

Use a rule group `query_offset` of at least one scrape interval with `smoothed` so samples after the evaluation window are available for interpolation. `smoothed` also interpolates instant selectors at the evaluation timestamp, and extended range selectors are unavailable on subqueries.

### Additional functions for extended range selectors

(feature-flags-update-2)

For float range vectors, `delta()` accepts either `anchored` or `smoothed`, and `increase()` also accepts `smoothed`.

```promql
delta(queue_depth[5m] smoothed)
```

### Empty ranges with anchored selectors

(3.9.0)

With an `anchored` selector, `resets()` and `changes()` return no result when all samples lie outside the requested range.

### Smoothed counter-reset interpolation

(3.10.0)

Queries using `smoothed` interpolate correctly across counter resets. Results can change when a reset falls near a range boundary.

### Smoothed range boundaries and fixed timestamps

(3.12.0)

`rate()` and `increase()` with `smoothed` return an empty result when all samples lie strictly after the range. Binary expressions now evaluate `smoothed` selectors correctly with the `@` modifier.

### Extended range selectors for native histograms

(3.13.0)

`rate()` now accepts native histograms with `anchored` or `smoothed` selectors. With `anchored`, `resets()` and `changes()` also count native histogram resets and changes correctly.

## Start timestamp processing

### Counter calculations with start timestamps

(3.12.0; 3.13.2-3.14.0; 2026-09-prometheus-prometheus-release-notes; 2026-11-prometheus-prometheus-release-notes)

With `--enable-feature=use-start-timestamps`, `rate()`, `irate()`, and `increase()` use sample start timestamps, and `resets()` considers changes in those timestamps when detecting resets (3.12.0). In that release, this mode is incompatible with the `anchored` and `smoothed` range selectors.

With the same flag, `rate()` and `increase()` can use sample start timestamps in place of rate extrapolation (3.13.2-3.14.0).

Consecutive samples with the same start timestamp no longer register a start-timestamp-based reset (2026-09-prometheus-prometheus-release-notes).

With `--enable-feature=use-start-timestamps`, PromQL uses start timestamps to detect resets in float counters queried with `anchored` or `smoothed` (2026-11-prometheus-prometheus-release-notes).

### Sample start timestamps in PromQL

(3.13.2-3.14.0)

Enable `--enable-feature=use-start-timestamps` to query each sample's start timestamp with `start_timestamp(instant-vector)`.

```promql
start_timestamp(http_requests_total)
```

### Per-query start timestamp processing

(2026-11-prometheus-prometheus-release-notes)

Send the `X-Prometheus-Use-Start-Timestamps` HTTP header to override PromQL start timestamp processing for an individual API query.

## Range functions and sample types

### Timestamps of range samples

(3.5.0)

Query the timestamps of the minimum, maximum, and last float samples in a range with experimental PromQL functions enabled. These functions return Unix timestamps in seconds. Current guidance uses `--enable-feature=promql-experimental-functions` (2026-11-prometheus-prometheus-release-notes); the 3.5.0 and 3.7.0 release notes use a different spelling, so check the documentation for the deployed version.

```promql
ts_of_min_over_time(queue_depth[1h])
ts_of_max_over_time(queue_depth[1h])
ts_of_last_over_time(queue_depth[1h])
```

### First sample and its timestamp

(3.7.0; 3.13.2-3.14.0)

`first_over_time()` returns the earliest sample's value, and `ts_of_first_over_time()` returns its timestamp. Both were introduced as experimental functions (3.7.0). Enable experimental functions with `--enable-feature=promql-experimental-functions` (2026-11-prometheus-prometheus-release-notes).

```promql
first_over_time(queue_depth[1h])
ts_of_first_over_time(queue_depth[1h])
```

`first_over_time()` is stable and available by default (3.13.2-3.14.0).

### Native histograms in calendar and clamp functions

(3.1.0)

Calendar functions such as `day_of_week()` and `hour()` skip native histogram samples. `clamp()`, `clamp_min()`, and `clamp_max()` also skip them.

### `changes()` on mixed sample types

(3.1.0)

Prometheus 3.1 corrects `changes()` for ranges that contain both float and native histogram samples, such as when a series switches sample types within the query window.

### Native histograms in `scalar()` and sorting

(3.3.0)

`scalar()`, `sort()`, and `sort_desc()` skip native histogram samples. `scalar()` returns the float value when its input contains exactly one float alongside native histograms.

### Sorting warnings in range queries

(3.12.0)

Range queries warn when they use `sort()`, `sort_by_label()`, or `sort_by_label_desc()`. These functions only reorder instant-query results.

### NaN in median absolute deviation

(3.13.2-3.14.0)

`mad_over_time()` returns `NaN` for a range containing a `NaN` sample. Previously the same range could return zero.

### Metric-name removal in range functions

(3.12.0)

`last_over_time()` and `first_over_time()` preserve metric-name removal when a subquery contains a function such as `abs()` that drops `__name__`.

### Single native histograms in `avg_over_time()`

(3.10.0)

`avg_over_time()` handles ranges that contain just one native histogram sample.

### Experimental integral over time

(2026-11-prometheus-prometheus-release-notes)

Enable `--enable-feature=promql-experimental-functions` to compute the integral of a range vector with `integral(room_temperature_celsius[1h])`.

## Aggregation and vector matching

### Computed aggregation parameters

(3.5.0)

PromQL aggregations such as `topk` and `quantile` accept scalar expressions as parameters. This query uses a gauge to set the number of series returned at each evaluation step.

```promql
topk(scalar(max(query_series_limit)), rate(http_requests_total[5m]))
```

### NaN aggregation parameters

(3.6.0)

A `NaN` scalar parameter now causes a query error in `topk`, `bottomk`, `limitk`, and `limit_ratio`. Check computed parameters for `NaN` before passing them to these aggregations.

### Many-to-one matches in filtering comparisons

(3.9.0)

PromQL enforces many-to-one matching rules more consistently for filtering binary operators. Use `group_left` or `group_right` for comparisons that intentionally match multiple series on one side to a single series on the other.

### Defaults for unmatched PromQL series

(3.10.0)

Use `fill(value)` on a binary vector operation to substitute a numeric default when a matching series is missing on either side. Use `fill_left(value)` or `fill_right(value)` to supply a default only on the specified side.

```promql
rate(http_request_errors_total[5m]) / fill_left(0) rate(http_requests_total[5m])
```

### Server flag for binary operator fill modifiers

(feature-flags-update-2)

Start Prometheus with `--enable-feature=promql-binop-fill-modifiers` to run queries that use the fill modifiers.

### Fill modifiers with grouped matching

(3.13.0)

In range queries using `group_left` or `group_right`, `fill_left()` and `fill_right()` now produce samples that were previously missing.

## Labels, metric names, and metadata enrichment

### UTF-8 labels in `label_replace()`

(3.3.0)

`label_replace()` can write to a destination label with a UTF-8 name.

```promql
label_replace(http_requests_total, "région", "$1", "region", "(.+)")
```

### Duplicate label sets in `label_join()`

(3.3.0-update-2)

`label_join()` prevents duplicate output series when writing the destination label would otherwise give multiple input series identical label sets.

### Label collisions between non-overlapping series

(3.9.0-update-2)

Unary negation, `label_join()`, and `label_replace()` handle matching output label sets when the input series have samples at different evaluation steps.

### Delayed metric name removal

(3.9.0-update-2)

With experimental delayed metric name removal enabled, Prometheus 3.9.0 fixes cases where evaluation still raised `vector cannot contain metrics with the same labelset`. It also corrects inconsistent results from queries using the `or` set operator with that feature enabled.

### Keeping metric names in derived query results

(feature-flags)

With `--enable-feature=promql-delayed-name-removal`, you can copy the original name into a regular label after a name-dropping expression. Evaluating the inner expression by itself can still cause a duplicate-label-set error.

```promql
label_replace(rate({__name__=~"app_(requests|errors)_total"}[5m]), "source_metric", "$1", "__name__", "(.+)")
```

### Grouping by metric name with delayed removal

(feature-flags-update-2)

With `promql-delayed-name-removal`, `sum by (__name__) (rate({job="api"}[5m]))` can group by the original metric names. Use `sum(rate({job="api"}[5m]))` to keep one aggregate across metric names.

### Experimental type and unit labels

(3.5.0)

Start Prometheus with `--enable-feature=type-and-unit-labels` to expose metric type and unit metadata as labels in PromQL.

### Type and unit label precedence

(feature-flags)

With `type-and-unit-labels`, metadata-derived `__type__` and `__unit__` overwrite incoming labels with those names and follow the same removal rules as `__name__` in PromQL. When those labels disagree with WAL metadata, Remote Write 2.0 uses the label values.

### `info()` on churning series

(3.7.0-update-2)

Prometheus 3.7.0 corrects `info()` results for metadata-enrichment queries over series that come and go.

### `info()` result coverage

(3.10.0)

Filtering in `info()` works when the filter label exists on both the input metric and `target_info`. The function also returns qualifying input series that lack identifying labels.

### Negated metric-name filters in `info()`

(3.12.0)

`info()` now applies negated `__name__` matchers when selecting metadata series.

### Time references in `info()`

(2026-09-prometheus-prometheus-release-notes)

`info()` applies the input selector's `@` or `offset` when evaluating metadata, so `info(http_requests_total @ 1780000000)` enriches as of that timestamp. It also corrects enrichment for composite inputs with mixed time references or selector-free vector branches and for input series with different subsets of identifying labels.

### Metric-name removal through `info()`

(2026-09-prometheus-prometheus-release-notes)

With `promql-delayed-name-removal` enabled, `info()` preserves metric-name removal from its input expression.

### Query text with empty `ignoring()`

(3.9.0-update-2)

PromQL renders binary expressions that combine an empty `ignoring()` with a nonempty grouping list, such as `ignoring() group_left(job)`, without corrupting the query text.

### PromQL regex matcher corrections

(2026-09-prometheus-prometheus-release-notes)

Prometheus 3.13.3 fixes case-insensitive label matchers that silently skipped matching values. Prometheus 3.15.0 fixes false matches when a capture group sits next to a literal, as in `.*\|(foo)\|.*`.

### Experimental unquoted PromQL identifiers

(2026-11-prometheus-prometheus-release-notes)

With the experimental identifier feature enabled, PromQL permits Unicode letters and dots in unquoted identifiers, as in the metric selector `métriques.requêtes`.

## Histogram functions and arithmetic

### Native histogram interpolation

(3.0.0)

PromQL uses exponential interpolation when estimating quantiles within exponential native histogram buckets, which can change results for existing queries.

### Instant rate and delta for native histograms

(3.3.0)

`irate()` computes a per-second rate for counter native histograms, and `idelta()` computes the difference for gauge native histograms. Both use the last two samples in the range.

```promql
irate(http_request_duration_seconds[5m])
idelta(queue_depth_distribution[5m])
```

### Histogram variance and standard deviation

(3.4.0)

`histogram_stddev()` and `histogram_stdvar()` use an arithmetic mean, which can change their values for the same histogram after an upgrade.

### `histogram_fraction()` for classic histograms

(3.4.0-update-2)

`histogram_fraction()` accepts classic histogram `_bucket` series. Keep `le` when aggregating bucket rates to estimate the fraction of requests that took at most 300 ms.

```promql
histogram_fraction(-Inf, 0.3, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

### Mixed classic and native histogram results

(3.5.0)

`histogram_quantile()` and `histogram_fraction()` omit the result for a histogram when both its classic and native representations are present at the same evaluation timestamp.

### Native counter histogram extrapolation

(3.6.0-update-2)

PromQL corrects extrapolation for native counter histograms. Queries that extrapolate to the edges of a range can return different values after upgrading.

### Counter-reset warnings for native histograms

(3.7.0)

PromQL can return a warning when a native histogram operation encounters conflicting counter-reset hints.

### Gauge results from native histogram arithmetic

(3.7.0)

Subtracting native histograms produces a gauge histogram. Multiplying or dividing a native histogram by a negative scalar also yields a gauge histogram.

### Arithmetic across custom bucket bounds

(3.8.0)

PromQL reconciles different custom bucket bounds when adding or subtracting native histograms with custom buckets.

### Histogram fractions in the first bucket

(3.8.0)

For classic histograms and native histograms with custom buckets, `histogram_fraction()` now handles lower bounds inside the first bucket correctly.

### Gauge histograms from range functions

(3.9.0)

For native histogram inputs, `rate()`, `increase()`, and `delta()` return gauge histograms.

### Histogram quantile diagnostics

(3.10.0-update-2)

The `histogram_quantile()` info annotation now gives more detail when PromQL adjusts classic histogram bucket counts to make them monotonic.

### Trimming native histograms

(3.11.0)

Apply `</` to trim the upper tail of a native histogram or `>/` to trim the lower tail, using a scalar cutoff on the right.

```promql
rate(http_request_duration_seconds[5m]) </ 1
```

### Buckets in histogram trimming queries

(3.11.0-update-2)

Queries that use native histogram trimming now account for buckets that PromQL previously skipped. This can change the results of queries that use `</` or `>/`.

### Multiple histogram quantiles

(3.11.0)

Use the experimental variadic `histogram_quantiles()` function to compute several quantiles in a single call, such as the median and the 95th percentile.

### Mixed histogram warnings in statistics queries

(3.12.0)

PromQL emits a warning when a statistics query mixes exponential and custom-bucket native histograms.

### Native histogram counter resets

(2026-09-prometheus-prometheus-release-notes)

Prometheus 3.15.0 detects a reset when a populated native histogram bucket after an empty bucket disappears, correcting undercounts in `rate()` and `increase()`.
