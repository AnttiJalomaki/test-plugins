# User Interface

## Building, configuring, and proxying the UI

### UI source package manager

(2.0.0; 2.20.0)

Use pnpm when building the UI from source, including the UI embedded in Jaeger (2.20.0). Earlier, the build switched from Yarn v1 to npm (2.0.0).

### UI package rename

(2.16.0)

The main UI package is now named `@jaegertracing/jaeger-ui`. Update build or workspace scripts that refer to the old package name.

### UI development configuration

(1.76.0; 2.17.0-update-2)

The UI development server accepts custom UI configuration for local testing (1.76.0). It reverted to local configuration after dynamic fetching from the backend was removed (2.17.0-update-2).

### UI configuration file and access logging

(2-configuration)

Set `jaeger_query.ui.config_file` to the deployed UI's JSON configuration file and enable `jaeger_query.ui.log_access` for UI access logging.

```yaml
extensions:
  jaeger_query:
    ui:
      config_file: /etc/jaeger/ui-config.json
      log_access: true
```

### Experimental UI client for query API v3

(2.15.0)

The experimental UI client uses query API v3 for service and operation lookups and validates the response schemas at runtime. Proxies serving this client need to route those v3 requests to the query service.

### Base-path support in the UI's v3 API client

(2.16.0)

The UI's API v3 client now includes the configured base-path prefix in its requests when Jaeger is served under a URL prefix.

### Automatic UI base-path detection

(2.18.0)

The UI detects its base path from the browser URL at page load, so it can use the public URL prefix when served through a reverse proxy.

### UI search now requires the trace-summaries endpoint

(2.19.0)

The search page now calls `/api/v3/trace-summaries`. If a reverse proxy routes individual API paths, route this endpoint to the query service when upgrading.

### Native OTLP traces in the UI

(2026-11-jaegertracing-jaeger-release-notes)

The trace view loads native OTLP traces, and its JSON views use the v3 trace API. Proxies serving the UI need to forward those v3 trace requests.

### Legacy browser support removed

(2.18.0)

The UI drops support for legacy browsers.

### Plexus development demo

(2.17.0)

Open `/plexus-demo` on the UI development server to view the Plexus demo.

## Searching, comparing, and navigating traces

### Trace search duration validation

(2.3.0)

The trace search form disables submission when either the minimum or the maximum duration is invalid.

### Incomplete traces and search time offset

(2.14.0)

The search UI can flag incomplete traces and lets you adjust the search time offset.

### Trace search results table

(2.19.0; 2.20.0)

Search results can be displayed as a table or a list. The table hides summary columns unsupported by the configured storage backend (2.19.0). Table view is the default in 2.20.0; the start time column supports ascending sort and can display absolute or relative times.

### Search side panel

(2.19.0)

The trace search side panel can be resized or collapsed to make more room for results.

### Trace comparison across searches

(2.19.0)

Trace selections for comparison persist across searches, so you can compare traces found by separate queries.

### Search lookback configuration and links

(2.19.0)

The UI's default search lookback is configurable. The UI can reconstruct the lookback from URL timestamps and still accepts older URLs that contain only a lookback.

### Search form reset

(2.19.0-update-2)

Use **Reset** on the trace search page to clear the search form.

### Trace search timing

(2.20.0-update-2)

The search page displays how long a trace search took.

### Returning to search

(2.18.0-update-2; 2.20.0-update-2)

Use **Back to Search** in the trace view to return to the search page. The link was restored in 2.18.0 (2.18.0-update-2), and remains available when a trace is opened through **Find** or by clicking a trace ID (2.20.0-update-2).

### Trace ID lookup field reset

(2.20.0-update-2)

The trace ID input clears when you navigate or reload the page.

## Trace IDs, links, and attribute presentation

### Full trace IDs in the UI

(2.4.0)

A UI configuration option enables display of full trace IDs.

### Copying trace IDs in the UI

(2.10.0)

Use the UI's click-to-copy action to copy a trace ID to the clipboard.

### Trace IDs in URLs

(2.17.0)

In 2.17.0 the UI normalizes uppercase trace IDs in URLs to lowercase. In 2.20.0 the UI treats trace IDs as opaque strings; preserve their original case when passing them to a query.

### UI link parameter formatting

(2.1.0)

Link parameter values can use the `add` and `pad_start` formatting functions and can be formatted as ISO dates.

### Synthetic OpenTelemetry attributes

(2.14.0)

The trace UI visually marks synthetic OpenTelemetry attributes, so they can be distinguished from attributes supplied with the trace.

### OpenTelemetry terminology and older UI labels

(2.14.0; 2-docs; 2026-09-jaegertracing-jaeger-release-notes)

An experimental UI feature flag, listed as `useopentelemetryterms`, switches the interface to OpenTelemetry terminology (2.14.0). Jaeger 2.20 still uses OpenTracing labels: span tags mean OpenTelemetry attributes, and span references mean links between spans (2-docs). The UI defaults to OpenTelemetry terminology in 2026-09-jaegertracing-jaeger-release-notes.

## Trace files and incomplete traces

### OTLP JSON Lines uploads

(2.0.0)

The UI accepts `.jsonl` trace uploads containing one OTLP JSON record per line.

### In-browser OTLP file upload

(2026-11-jaegertracing-jaeger-release-notes)

The trace upload UI parses OTLP files in the browser and enforces a size limit.

### Reloading incomplete traces

(2026-11-jaegertracing-jaeger-release-notes)

The trace view provides an explicit reload action for incomplete traces, so you can fetch the trace again after more spans arrive.

## Themes and selectors

### Experimental dark theme selector

(1.76.0)

Use the Jaeger UI theme selector to switch to dark mode. The selected theme also applies to Ant Design components.

### Theme selector enabled by default

(2.14.0)

The UI now enables the theme selector by default. When theme switching is disabled in the UI configuration, the UI defaults to light mode.

### Dark theme in trace comparison

(2.15.0)

The trace comparison page now follows the selected dark theme.

### Fuzzy search in UI selectors

(1.76.0)

The Deep Dependencies and Quality Metrics selectors now support fuzzy matching when you type to find an option.

## DAG and trace timeline controls

### DAG search and layout controls

(2.5.0)

The DAG view adds graph search, depth and layout controls, and the `sfdp` layout option.

### DAG node context menu

(2.6.0)

Individual nodes in the trace DAG now have a context menu.

### Lower minimum zoom

(2.7.0)

The UI allows zooming out farther with the default settings.

### Experimental trace layout and span details

(2.16.0)

The experimental trace view adds a layout mode toggle and can display span details in a side panel.

### Experimental tree-only trace layout

(2.17.0)

Tree-only mode hides the timeline and keeps the span hierarchy visible.

### Experimental combined trace layout

(2.17.0-update-2)

The trace view can use tree-only mode and the span details side panel together.

### Trace timeline service filter

(2.18.0)

Use the service filter to prune the timeline to spans from selected services.

### Trace timeline keyboard controls

(2.18.0)

Span names and child expanders in the trace timeline are now keyboard accessible.

### Embedded trace timeline resizing

(2.18.0)

Trace timeline columns can be resized again in embedded mode (`uiembed=v0`).

### Structured attribute values in span filters

(2.20.0)

Filtering spans in a trace can match stringified object and array attribute values.

### Native flame graph

(2.20.0)

The trace view has a native flame graph with a resizable split between its chart and table.

### HTTP status summaries in traces

(2.20.0-update-2)

The trace view shows HTTP status summary chips for scanning the response codes captured in a trace.

## Logs and span events

### Log filtering by time range

(2.7.0)

The trace UI filters logs to the selected time range.

### Automatic expansion of span logs

(2.11.0)

The trace UI now expands span logs automatically.

### Trace-wide Logs view

(2.17.0)

Open the trace's Logs view to see span events from all spans in one place.

## Monitor page

### Metrics on initial Monitor load

(2.16.0-update-2)

The Monitor page now fetches Service Performance Monitoring (SPM) metrics on initial load.

### Monitor tab follows backend storage capabilities

(2.17.0)

The query backend advertises metrics storage through its storage capabilities. The UI uses that signal to decide whether to show the Monitor tab.

### Monitor filters in URLs

(2.20.0)

The Monitor page reads and updates its service, span kind, and timeframe filters in the URL, so opening a shared link restores those selections.

## GenAI traces and assistant chat

### Experimental GenAI trace view

(2.20.0)

Traces identified as GenAI automatically open in the GenAI timeline. In the GenAI span details tab, switch message content among the available plain text, Markdown, and JSON renderings.

### GenAI message rendering

(2026-10-jaegertracing-jaeger-release-notes)

Choose **JSON (deep)** to expand JSON embedded in string values. The GenAI view also recognizes bare `gen_ai.input` and `gen_ai.output` attributes.

### GenAI span types in the timeline

(2.20.0-update-2)

Timeline rows use distinct icons for LLM, tool, agent, and retrieval spans, so you can identify these operations while scanning a trace.

### GenAI trace execution summary

(2026-11-jaegertracing-jaeger-release-notes)

The GenAI trace view includes an execution summary.

### AI assistant chat

(2.20.0-update-2)

The assistant renders Markdown and shows tool calls in the chat thread. Resize the assistant panel to make more room for the conversation.
