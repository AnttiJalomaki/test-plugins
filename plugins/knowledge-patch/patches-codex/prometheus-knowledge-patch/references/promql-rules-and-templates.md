# PromQL, Rules, and Templates

## Range boundaries, durations, and time modifiers

### Left-open ranges and lookback

PromQL excludes samples exactly at the start of a range or lookback window. An aligned `rate(requests_total[1m:1m])` can return no data because the subquery supplies only one sample, so widen the window to `rate(requests_total[2m:1m])` to include two one-minute steps. (3.0-migration)

### Duration expressions and function names

A PromQL range selector can calculate its duration from an arithmetic expression. (3.4.0)

```promql
rate(http_requests_total[5m * 2])
```

Enable `--enable-feature=promql-duration-expr` to use `step()`, `min()`, and `max()` in duration expressions. This range query uses a lookback window of at least five minutes and widens it when the query step is larger. (3.6.0)

```promql
rate(http_requests_total[max(5m, step())])
```

Rename `min()` and `max()` in experimental duration expressions to `min_of()` and `max_of()`. These are also available as experimental scalar functions, each taking two scalar arguments. (3.13.0)

```promql
rate(http_requests_total[max_of(5m, step())])
```

Duration expressions are enabled by default, and `promql-duration-expr` is now a no-op. The web query editor highlights, autocompletes, and lints duration expressions in range selectors and subqueries. (3.13.2-3.14.0)

### Millisecond range precision

A range selector such as `[1001ms]` now retains its full millisecond duration during evaluation. (3.5.0)

### Invalid duration expressions

PromQL rejects duration expressions that evaluate to `NaN`, infinity, or a value outside the supported duration range. (3.12.0)

### Time modifiers follow range selectors

Place duration-expression offsets and `@ start()` or `@ end()` after the range selector, as in `rate(http_requests_total[5m] @ end())`. Prometheus 3.15.0 rejects those modifiers before the range. (2026-09-prometheus-prometheus-release-notes)

### Fixed timestamps on empty ranges

PromQL can now evaluate an empty range with the `@` modifier without panicking. (3.10.0-update-2)

### Fixed-time subqueries in step-dependent calls

A subquery pinned with `@` can supply the range vector to a function such as `quantile_over_time()` whose other argument varies by step. This combination could previously return an empty result. (2026-09-prometheus-prometheus-release-notes)

### Range sample values and timestamps

The timestamp functions for minimum, maximum, and last float samples were introduced in 3.5.0 and return Unix timestamps in seconds. Current guidance uses `--enable-feature=promql-experimental-functions`; the 3.5.0 and 3.7.0 release notes use a different spelling, so check the documentation for the deployed version. (3.5.0; 2026-11-prometheus-prometheus-release-notes)

```promql
ts_of_min_over_time(queue_depth[1h])
ts_of_max_over_time(queue_depth[1h])
ts_of_last_over_time(queue_depth[1h])
```

The experimental-function flag spelling here follows `2026-11-prometheus-prometheus-release-notes`.

`first_over_time()` returns the earliest sample's value and `ts_of_first_over_time()` returns its timestamp. These were introduced as experimental functions. (3.7.0)

```promql
first_over_time(queue_depth[1h])
ts_of_first_over_time(queue_depth[1h])
```

For the experimental timestamp function, use `--enable-feature=promql-experimental-functions`; the flag spelling follows `2026-11-prometheus-prometheus-release-notes`.

`first_over_time()` is stable and available by default. (3.13.2-3.14.0)

### Experimental query timing functions

With experimental PromQL functions enabled, `start()` and `end()` return the query bounds as Unix timestamps in seconds. `range()` and `step()` return the query span and evaluation step in seconds, and `range()` also works in duration expressions. (3.12.0)

```promql
rate(http_requests_total[5m + range()])
```

## Extended range selectors and start timestamps

### Anchored and smoothed selector availability

Enable `--enable-feature=promql-extended-range-selectors` to use the experimental `anchored` and `smoothed` range modifiers with `rate()`. Starting in 3.7.2, `anchored` and `smoothed` can also be used as metric and label names without a parse error. (3.7.0)

```promql
rate(http_requests_total[5m] anchored)
rate(http_requests_total[5m] smoothed)
```

Prometheus 3.16 enables `anchored` and `smoothed` selectors by default. Queries using them no longer require `--enable-feature=promql-extended-range-selectors`. (2026-11-prometheus-prometheus-release-notes)

### Anchored range boundaries

An `anchored` range uses the latest sample at or before the start within the lookback delta, falling back to the first sample in the range, and ends at the last sample in the range. Use it for changes between observed values without extrapolation or interpolation. (feature-flags)

```promql
increase(http_requests_total[5m] anchored)
```

### Smoothed selectors in rules

Use a rule group `query_offset` of at least one scrape interval with `smoothed` so samples after the evaluation window are available for interpolation. `smoothed` also interpolates instant selectors at the evaluation timestamp, and extended range selectors are unavailable on subqueries. (feature-flags)

### Additional functions for extended range selectors

For float range vectors, `delta()` accepts either `anchored` or `smoothed`, and `increase()` also accepts `smoothed`. (feature-flags-update-2)

```promql
delta(queue_depth[5m] smoothed)
```

### Empty ranges with anchored selectors

With an `anchored` selector, `resets()` and `changes()` return no result when all samples lie outside the requested range. (3.9.0)

### Smoothed counter-reset interpolation

Queries using `smoothed` interpolate correctly across counter resets. Results can change when a reset falls near a range boundary. (3.10.0)

### Smoothed range boundaries and fixed timestamps

`rate()` and `increase()` with `smoothed` return an empty result when all samples lie strictly after the range. Binary expressions now evaluate `smoothed` selectors correctly with the `@` modifier. (3.12.0)

### Extended range selectors for native histograms

`rate()` now accepts native histograms with `anchored` or `smoothed` selectors. With `anchored`, `resets()` and `changes()` also count native histogram resets and changes correctly. (3.13.0)

### Start timestamp processing in counter functions

In 3.12.0, with `--enable-feature=use-start-timestamps`, `rate()`, `irate()`, and `increase()` use sample start timestamps, and `resets()` considers changes in those timestamps when detecting resets. This mode is incompatible with the `anchored` and `smoothed` range selectors. (3.12.0)

With `--enable-feature=use-start-timestamps`, `rate()` and `increase()` can use sample start timestamps in place of rate extrapolation. (3.13.2-3.14.0)

Consecutive samples with the same start timestamp no longer register a start-timestamp-based reset. (2026-09-prometheus-prometheus-release-notes)

In Prometheus 3.16, with `--enable-feature=use-start-timestamps`, PromQL uses start timestamps to detect resets in float counters queried with `anchored` or `smoothed`. (2026-11-prometheus-prometheus-release-notes)

### Sample start timestamps in PromQL

Enable `--enable-feature=use-start-timestamps` to query each sample's start timestamp with `start_timestamp(instant-vector)`. (3.13.2-3.14.0)

```promql
start_timestamp(http_requests_total)
```

## Vector matching, labels, and metric names

### Defaults for unmatched PromQL series

Use `fill(value)` on a binary vector operation to substitute a numeric default when a matching series is missing on either side. Use `fill_left(value)` or `fill_right(value)` to supply a default only on the specified side. (3.10.0)

```promql
rate(http_request_errors_total[5m]) / fill_left(0) rate(http_requests_total[5m])
```

### Server flag for binary operator fill modifiers

Start Prometheus with `--enable-feature=promql-binop-fill-modifiers` to run queries that use the fill modifiers. (feature-flags-update-2)

### Many-to-one matches in filtering comparisons

PromQL enforces many-to-one matching rules more consistently for filtering binary operators. Use `group_left` or `group_right` for comparisons that intentionally match multiple series on one side to a single series on the other. (3.9.0)

### Fill modifiers with grouped matching

In range queries using `group_left` or `group_right`, `fill_left()` and `fill_right()` now produce samples that were previously missing. (3.13.0)

### Query text with empty `ignoring()`

PromQL renders binary expressions that combine an empty `ignoring()` with a nonempty grouping list, such as `ignoring() group_left(job)`, without corrupting the query text. (3.9.0-update-2)

### UTF-8 labels in `label_replace()`

`label_replace()` can write to a destination label with a UTF-8 name. (3.3.0)

```promql
label_replace(http_requests_total, "région", "$1", "region", "(.+)")
```

### Duplicate label sets in `label_join()`

`label_join()` prevents duplicate output series when writing the destination label would otherwise give multiple input series identical label sets. (3.3.0-update-2)

### Label collisions between non-overlapping series

Unary negation, `label_join()`, and `label_replace()` handle matching output label sets when the input series have samples at different evaluation steps. (3.9.0-update-2)

### PromQL regex matcher corrections

Prometheus 3.13.3 fixes case-insensitive label matchers that silently skipped matching values. Prometheus 3.15.0 fixes false matches when a capture group sits next to a literal, as in `.*\|(foo)\|.*`. (2026-09-prometheus-prometheus-release-notes)

### Delayed metric-name removal

With experimental delayed metric name removal enabled, Prometheus 3.9.0 fixes cases where evaluation still raised `vector cannot contain metrics with the same labelset`. It also corrects inconsistent results from queries using the `or` set operator with that feature enabled. (3.9.0-update-2)

With `--enable-feature=promql-delayed-name-removal`, you can copy the original name into a regular label after a name-dropping expression. Evaluating the inner expression by itself can still cause a duplicate-label-set error. (feature-flags)

```promql
label_replace(rate({__name__=~"app_(requests|errors)_total"}[5m]), "source_metric", "$1", "__name__", "(.+)")
```

With `promql-delayed-name-removal`, `sum by (__name__) (rate({job="api"}[5m]))` can group by the original metric names. Use `sum(rate({job="api"}[5m]))` to keep one aggregate across metric names. (feature-flags-update-2)

### Metric-name removal in range functions

`last_over_time()` and `first_over_time()` preserve metric-name removal when a subquery contains a function such as `abs()` that drops `__name__`. (3.12.0)

### Experimental type and unit labels

Start Prometheus with `--enable-feature=type-and-unit-labels` to expose metric type and unit metadata as labels in PromQL. (3.5.0)

With `type-and-unit-labels`, metadata-derived `__type__` and `__unit__` overwrite incoming labels with those names and follow the same removal rules as `__name__` in PromQL. When those labels disagree with WAL metadata, Remote Write 2.0 uses the label values. (feature-flags)

## Metadata enrichment with info()

### Metadata matching and input coverage

Prometheus 3.7.0 corrects `info()` results for metadata-enrichment queries over series that come and go. (3.7.0-update-2)

Filtering in `info()` works when the filter label exists on both the input metric and `target_info`. The function also returns qualifying input series that lack identifying labels. (3.10.0)

`info()` now applies negated `__name__` matchers when selecting metadata series. (3.12.0)

### Time references in `info()`

`info()` applies the input selector's `@` or `offset` when evaluating metadata, so `info(http_requests_total @ 1780000000)` enriches as of that timestamp. It also corrects enrichment for composite inputs with mixed time references or selector-free vector branches and for input series with different subsets of identifying labels. (2026-09-prometheus-prometheus-release-notes)

### Metric-name removal through `info()`

With `promql-delayed-name-removal` enabled, `info()` preserves metric-name removal from its input expression. (2026-09-prometheus-prometheus-release-notes)

## Aggregation and sample-type handling

### Computed aggregation parameters

PromQL aggregations such as `topk` and `quantile` accept scalar expressions as parameters. This query uses a gauge to set the number of series returned at each evaluation step. (3.5.0)

```promql
topk(scalar(max(query_series_limit)), rate(http_requests_total[5m]))
```

### NaN aggregation parameters

A `NaN` scalar parameter now causes a query error in `topk`, `bottomk`, `limitk`, and `limit_ratio`. Check computed parameters for `NaN` before passing them to these aggregations. (3.6.0)

### Native histograms in calendar and clamp functions

Calendar functions such as `day_of_week()` and `hour()` skip native histogram samples. `clamp()`, `clamp_min()`, and `clamp_max()` also skip them. (3.1.0)

### Native histograms in `scalar()` and sorting

`scalar()`, `sort()`, and `sort_desc()` skip native histogram samples. `scalar()` returns the float value when its input contains exactly one float alongside native histograms. (3.3.0)

### `changes()` on mixed sample types

Prometheus 3.1 corrects `changes()` for ranges that contain both float and native histogram samples, such as when a series switches sample types within the query window. (3.1.0)

### NaN in median absolute deviation

`mad_over_time()` returns `NaN` for a range containing a `NaN` sample. Previously the same range could return zero. (3.13.2-3.14.0)

### Single native histograms in `avg_over_time()`

`avg_over_time()` handles ranges that contain just one native histogram sample. (3.10.0)

### Histogram samples in query limits

PromQL counts histogram samples when enforcing its sample limit, so histogram-heavy queries can reach the limit sooner. (3.8.0)

### Mixed histogram warnings in statistics queries

PromQL emits a warning when a statistics query mixes exponential and custom-bucket native histograms. (3.12.0)

## Histogram rates, interpolation, and arithmetic

### Instant rate and delta for native histograms

`irate()` computes a per-second rate for counter native histograms, and `idelta()` computes the difference for gauge native histograms. Both use the last two samples in the range. (3.3.0)

```promql
irate(http_request_duration_seconds[5m])
idelta(queue_depth_distribution[5m])
```

### Native histogram interpolation

PromQL uses exponential interpolation when estimating quantiles within exponential native histogram buckets, which can change results for existing queries. (3.0.0)

### Native counter histogram extrapolation

PromQL corrects extrapolation for native counter histograms. Queries that extrapolate to the edges of a range can return different values after upgrading. (3.6.0-update-2)

### Histogram variance and standard deviation

`histogram_stddev()` and `histogram_stdvar()` use an arithmetic mean, which can change their values for the same histogram after an upgrade. (3.4.0)

### Gauge results from native histogram arithmetic

Subtracting native histograms produces a gauge histogram. Multiplying or dividing a native histogram by a negative scalar also yields a gauge histogram. (3.7.0)

### Arithmetic across custom bucket bounds

PromQL reconciles different custom bucket bounds when adding or subtracting native histograms with custom buckets. (3.8.0)

### Gauge histograms from range functions

For native histogram inputs, `rate()`, `increase()`, and `delta()` return gauge histograms. (3.9.0)

### Counter-reset warnings for native histograms

PromQL can return a warning when a native histogram operation encounters conflicting counter-reset hints. (3.7.0)

### Native histogram counter resets

Prometheus 3.15.0 detects a reset when a populated native histogram bucket after an empty bucket disappears, correcting undercounts in `rate()` and `increase()`. (2026-09-prometheus-prometheus-release-notes)

## Histogram fractions, quantiles, and trimming

### `histogram_fraction()` for classic histograms

`histogram_fraction()` accepts classic histogram `_bucket` series. Keep `le` when aggregating bucket rates to estimate the fraction of requests that took at most 300 ms. (3.4.0-update-2)

```promql
histogram_fraction(-Inf, 0.3, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

### Mixed classic and native histogram results

`histogram_quantile()` and `histogram_fraction()` omit the result for a histogram when both its classic and native representations are present at the same evaluation timestamp. (3.5.0)

### Histogram fractions in the first bucket

For classic histograms and native histograms with custom buckets, `histogram_fraction()` now handles lower bounds inside the first bucket correctly. (3.8.0)

### Histogram quantile diagnostics

The `histogram_quantile()` info annotation now gives more detail when PromQL adjusts classic histogram bucket counts to make them monotonic. (3.10.0-update-2)

### Multiple histogram quantiles

Use the experimental variadic `histogram_quantiles()` function to compute several quantiles in a single call, such as the median and the 95th percentile. (3.11.0)

### Trimming native histograms

Apply `</` to trim the upper tail of a native histogram or `>/` to trim the lower tail, using a scalar cutoff on the right. (3.11.0)

```promql
rate(http_request_duration_seconds[5m]) </ 1
```

Queries that use native histogram trimming now account for buckets that PromQL previously skipped. This can change the results of queries that use `</` or `>/`. (3.11.0-update-2)

## Rules, alerts, and templates

### UTF-8 rule names

Rule names can contain UTF-8 characters other than `{` and `}`. (3.2.0)

### Rule-file YAML anchors and aliases

Rule files support YAML anchors and aliases, so multiple rules can reuse the same label map. (3.3.0)

```yaml
groups:
  - name: availability
    rules:
      - alert: TargetDown
        expr: up == 0
        labels: &critical
          severity: critical
      - alert: SlowScrape
        expr: scrape_duration_seconds > 10
        labels: *critical
```

### Concurrent rule evaluation

Enable `--enable-feature=concurrent-rule-eval` to evaluate independent rules within the same group concurrently. Set `--rules.max-concurrent-evals` to tune the concurrency limit, which defaults to `4`. (feature-flags)

Concurrent rule evaluation uses sequential evaluation when rule dependencies cannot be determined. (3.1.0)

When concurrent rule evaluation is enabled, rules querying `ALERTS` or `ALERTS_FOR_STATE` can run concurrently. (3.7.0)

### Unevaluated alerting rules

An alerting rule can report `unknown` before its first evaluation. (3.8.0)

### Alert state across reloads and restarts

Prometheus preserves firing alert state when a configuration reload increases the rule's `for` duration. Alert state restoration also works for rules with Go template expressions in their labels. (3.11.0)

Prometheus now restores firing alerts whose `for` duration is shorter than `--rules.alert.for-grace-period` after a restart. (2026-11-prometheus-prometheus-release-notes)

### Time and duration in templates

Prometheus templates provide `toDuration` for duration conversion and `now` for the current time. Use `{{ now }}` to render the current time in a template. (3.6.0-update-2)

### URL query escaping in alert templates

Use `urlQueryEscape` when interpolating a label value into a URL query parameter. (3.8.0)

```gotemplate
https://status.example/targets?instance={{ $labels.instance | urlQueryEscape }}
```

## Other experimental query features

### Experimental integral over time

Enable `--enable-feature=promql-experimental-functions` to compute the integral of a range vector with `integral(room_temperature_celsius[1h])`. (2026-11-prometheus-prometheus-release-notes)

### Experimental query cost controls

Enable `--enable-feature=query-cost` for query cost estimates, actual cost reporting, and configurable execution limits. (2026-11-prometheus-prometheus-release-notes)

### Experimental unquoted PromQL identifiers

With the experimental identifier feature enabled, PromQL permits Unicode letters and dots in unquoted identifiers, as in the metric selector `métriques.requêtes`. (2026-11-prometheus-prometheus-release-notes)
