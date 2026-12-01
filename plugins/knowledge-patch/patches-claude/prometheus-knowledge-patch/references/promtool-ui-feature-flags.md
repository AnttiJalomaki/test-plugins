# Promtool, UI, and Feature Flags

## Configuration checks and rule tests

### Scrape interval lint

(3.2.0)

Use `too-long-scrape-interval` to have `promtool` flag overly long scrape intervals when checking a configuration.

```sh
promtool check config --lint=too-long-scrape-interval prometheus.yml
```

### Unknown fields in rule files

(3.2.0)

Use `--ignore-unknown-fields` when checking rule files that contain extra fields.

```sh
promtool check rules --ignore-unknown-fields rules.yml
```

### Configuration checks with lint disabled

(3.7.0)

Upgrade to 3.7.3 if `promtool check config --lint=none prometheus.yml` fails because linting is disabled.

### Rule unit test debug output

(3.0.0)

Promtool can emit debug output when running `promtool test rules`, helping diagnose failing rule expectations.

### PromQL features in rule checks and tests

(3.4.0; 3.10.0; 3.13.2-3.14.0; 2026-11-prometheus-prometheus-release-notes)

Enable the relevant PromQL features in `promtool` when testing rules that use gated syntax (3.4.0).

Promtool supports `promql-duration-expr` and `promql-extended-range-selectors`. Enable the corresponding feature in promtool when checking rules that use calculated durations or `anchored` and `smoothed` selectors (3.10.0).

Pass `--enable-feature=promql-binop-fill-modifiers` to `promtool check rules` to validate rules using `fill()`, `fill_left()`, or `fill_right()` (3.13.2-3.14.0).

`promtool test rules` now honors `--enable-feature` during rule evaluation (2026-11-prometheus-prometheus-release-notes).

### Fuzzy rule-test comparisons

(3.5.0)

Set `fuzzy_compare: true` at the top level of a `promtool test rules` YAML file to tolerate differences in the last bit of the floating-point mantissa.

### Rule test start timestamps

(3.9.0)

Set `start_timestamp` in a `promtool test rules` test to control when it starts. This lets you test rules that depend on the date or time of day.

### Per-sample start timestamps in PromQL tests

(3.12.0)

Use `@st` in `promqltest` `load` blocks to attach start timestamps to individual samples.

### Promtool debug output

(3.11.0)

Promtool sends debug output to stderr. Scripts can parse command output from stdout and capture diagnostics separately.

### Relative paths in promtool HTTP configuration

(3.13.0)

Promtool resolves relative paths inside the file passed to `--http.config.file` from that file’s directory. With `--http.config.file=config/http.yml`, a CA path of `ca.pem` resolves to `config/ca.pem`.

## Data tools and installation

### Piped OpenMetrics block creation

(3.3.0)

`promtool tsdb create-blocks-from openmetrics` can read from a pipe, allowing a producer to stream input directly into block creation.

```sh
cat metrics.openmetrics | promtool tsdb create-blocks-from openmetrics /dev/stdin ./data
```

### Remote Write 2.0 in promtool

(3.8.0)

Select the Remote Write 2.0 protobuf message when pushing metrics with `promtool`.

```sh
promtool push metrics --protobuf_message=io.prometheus.write.v2.Request http://localhost:9090/api/v1/write metrics.prom
```

### Custom remote-write paths in promtool

(3.13.2-3.14.0)

Set `--remote-write.path` on `promtool push metrics` when the receiver uses a custom endpoint path.

```sh
promtool push metrics --remote-write.path=/custom/write http://localhost:9090 metrics.prom
```

### Series labels in promtool dumps

(3.9.0)

Use the `seriesjson` format to export series label sets as JSON without sample values.

```sh
promtool tsdb dump --format=seriesjson ./data
```

### Native histograms in TSDB dumps

(2026-09-prometheus-prometheus-release-notes)

`promtool tsdb dump` now includes native histogram samples.

### HTTP headers for promtool instant queries

(3.12.0)

Use `--header` with `promtool query instant` to send custom HTTP headers, using the same flag as `promtool query range`.

### Promtool block durations

(2026-11-prometheus-prometheus-release-notes)

Pass `--allow-incompatible-block-duration` with `--max-block-duration` to generate blocks using a duration outside Prometheus's default set.

### Versioned promtool installation

(2026-11-prometheus-prometheus-release-notes)

`promtool` can now be installed with a version-suffixed `go install` command.

## Query editor, results, and diagnostics

### Legacy UI for exemplars and heatmaps

(3.0.0)

The default UI adds a query tree and an Explain tab. In 3.0.0, use `--enable-feature=old-ui` to view exemplars or heatmaps in the legacy UI.

### Range modifiers in the query UI

(3.8.0-update-2)

The PromQL editor supports `anchored` and `smoothed`. The Explain tab shows these modifiers when you inspect a query that uses them.

### Duplicate a query panel

(3.9.0-update-2)

Use the query panel’s dropdown menu to duplicate the panel. Edit the copy to compare a variation of the query alongside the original.

### Start the graph’s Y axis at zero

(3.9.0-update-2)

Enable the graph option that starts the Y axis at zero to display values against a zero baseline.

### Query statistics in the Table tab

(3.5.0-update-2)

Hover over the Table tab to see query statistics.

### Query annotations in the Graph view

(3.5.0-update-2)

The Graph view displays query warnings and informational messages alongside the results.

### Query diagnostic display

(3.6.0)

Use **Query page settings** to hide informational messages and warnings for queries in the UI.

### Metric family metadata in the UI

(3.6.0-update-2)

The UI accounts for the `_count`, `_sum`, and `_bucket` suffixes when looking up metric metadata for histogram and summary series.

### OpenMetrics counter metadata in autocomplete

(3.9.0-update-2)

PromQL autocomplete shows the metric type and `HELP` text for OpenMetrics counter samples whose names end in `_total`.

### Autocomplete for first-sample functions

(3.11.0-update-2)

The Prometheus query editor now suggests the experimental `first_over_time()` and `ts_of_first_over_time()` functions.

### Escaped label values in autocomplete

(3.12.0-update-2)

The PromQL editor escapes label values inserted by autocomplete, so values containing quotes or backslashes can be used in label matchers.

## Rules, targets, discovery, and administration

### Rules page pagination

(3.1.0)

The Rules page paginates rule groups. Scroll within a group to load more rules from that group.

### Persistent empty-rule filtering

(3.2.0-update-2)

The Prometheus UI keeps the **Hide empty rules** setting across page reloads.

### Rules page filtering

(3.5.0-update-2)

Use the filter on `/rules` to narrow the list of displayed rules.

### Collapsed alert annotations

(3.10.0)

The `/alerts` page starts with alert annotations collapsed. Expand them to view the annotation text.

### Alertmanager discovery navigation

(3.0.0)

Find the Alertmanager discovery page under **Server status** in the new UI.

### Scrape timing on the Targets page

(3.7.0)

The Targets page shows the scrape interval and scrape timeout for each target.

### Target relabeling details

(3.8.0)

Inspect the relabeling steps for an individual target in the service discovery UI to see where its labels changed or why the target was dropped.

### Effective scrape-pool configuration

(2026-09-prometheus-prometheus-release-notes)

The Targets and Service Discovery pages show the effective configuration for each scrape pool.

### Time-series maintenance in the web UI

(3.12.0)

Open the **Status** menu to access the interface for deleting time series and cleaning tombstones.

### Delete-series form in the web UI

(3.13.2-3.14.0)

With `--web.enable-admin-api` enabled, the delete-series form appears on the **TSDB Status** page.

### Built-in console examples removed

(3.0.0)

Prometheus no longer ships example consoles. Supply your own JavaScript and templates to continue using the console feature.
