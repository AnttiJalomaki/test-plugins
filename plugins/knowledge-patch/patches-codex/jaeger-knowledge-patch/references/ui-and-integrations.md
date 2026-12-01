# UI and Contextual Integrations

## UI query routing and browser compatibility

### Experimental UI client for query API v3 (2.15.0)

The experimental UI client uses query API v3 for service and operation lookups and validates the response schemas at runtime. Proxies serving this client need to route those v3 requests to the query service.

### Base-path support in the UI's v3 API client (2.16.0)

The UI's API v3 client now includes the configured base-path prefix in its requests when Jaeger is served under a URL prefix.

### Automatic UI base-path detection (2.18.0)

The UI detects its base path from the browser URL at page load, so it can use the public URL prefix when served through a reverse proxy.

### UI search now requires the trace-summaries endpoint (2.19.0)

The search page now calls `/api/v3/trace-summaries`. If a reverse proxy routes individual API paths, route this endpoint to the query service when upgrading.

### Native OTLP traces in the UI (2026-11-jaegertracing-jaeger-release-notes)

The trace view loads native OTLP traces, and its JSON views use the v3 trace API. Proxies serving the UI need to forward those v3 trace requests.

### Legacy browser support removed (2.18.0)

The UI drops support for legacy browsers.

## Search forms, results, and navigation

### Trace search duration validation (2.3.0)

The trace search form disables submission when either the minimum or the maximum duration is invalid.

### Incomplete traces and search time offset (2.14.0)

The search UI can flag incomplete traces and lets you adjust the search time offset.

### Trace result table, defaults, and start-time display

Search results can be displayed as a table or a list. The table hides summary columns that the configured storage backend does not support (2.19.0). Results open in table view by default; the start time column supports ascending sort and absolute or relative times (2.20.0).

### Search side panel (2.19.0)

The trace search side panel can be resized or collapsed to make more room for results.

### Search lookback configuration and links (2.19.0)

The UI's default search lookback is configurable. The UI can reconstruct the lookback from URL timestamps and still accepts older URLs that contain only a lookback.

### Search form reset (2.19.0-update-2)

Use **Reset** on the trace search page to clear the search form.

### Trace search timing (2.20.0-update-2)

The search page displays how long a trace search took.

### Trace ID lookup field reset (2.20.0-update-2)

The trace ID input clears when you navigate or reload the page.

### Returning to search after viewing a trace

Use **Back to Search** in the trace view to return to the search page. The UI restores this link in 2.18.0 (2.18.0-update-2), and keeps it when opening a trace through **Find** or by clicking a trace ID (2.20.0-update-2).

## Trace IDs, upload, export, and links

### Full trace IDs in the UI (2.4.0)

A UI configuration option enables display of full trace IDs.

### Copying trace IDs in the UI (2.10.0)

Use the UI's click-to-copy action to copy a trace ID to the clipboard.

### Trace IDs in URLs (2.17.0)

The UI normalizes uppercase trace IDs in URLs to lowercase.

### OTLP JSON Lines uploads (2.0.0)

The UI accepts `.jsonl` trace uploads containing one OTLP JSON record per line.

### In-browser OTLP file upload (2026-11-jaegertracing-jaeger-release-notes)

The trace upload UI parses OTLP files in the browser and enforces a size limit.

### UI trace export (2.20.0)

The UI can export its own traces to Jaeger over OTLP.

### UI link parameter formatting (2.1.0)

Link parameter values can use the `add` and `pad_start` formatting functions and can be formatted as ISO dates.

### Trace comparison across searches (2.19.0)

Trace selections for comparison persist across searches, so you can compare traces found by separate queries.

## Timeline, logs, layouts, and span details

### Log filtering by time range (2.7.0)

The trace UI filters logs to the selected time range.

### Lower minimum zoom (2.7.0)

The UI allows zooming out farther with the default settings.

### Automatic expansion of span logs (2.11.0)

The trace UI now expands span logs automatically.

### Trace-wide Logs view (2.17.0)

Open the trace's Logs view to see span events from all spans in one place.

### Experimental trace layout and span-details panel

The experimental trace view has a layout mode toggle and can display span details in a side panel (2.16.0). Tree-only mode hides the timeline and keeps the span hierarchy visible (experimental, 2.17.0). Tree-only mode and the span details side panel can be used together (experimental, 2.17.0-update-2).

### Trace timeline service filter (2.18.0)

Use the service filter to prune the timeline to spans from selected services.

### Trace timeline keyboard controls (2.18.0)

Span names and child expanders in the trace timeline are now keyboard accessible.

### Embedded trace timeline resizing (2.18.0)

Trace timeline columns can be resized again in embedded mode (`uiembed=v0`).

### Native flame graph (2.20.0)

The trace view has a native flame graph with a resizable split between its chart and table.

### Structured attribute values in span filters (2.20.0)

Filtering spans in a trace can match stringified object and array attribute values.

### HTTP status summaries in traces (2.20.0-update-2)

The trace view shows HTTP status summary chips for scanning the response codes captured in a trace.

### Reloading incomplete traces (2026-11-jaegertracing-jaeger-release-notes)

The trace view provides an explicit reload action for incomplete traces, so you can fetch the trace again after more spans arrive.

## DAG controls and selector matching

### DAG search and layout controls (2.5.0)

The DAG view adds graph search, depth and layout controls, and the `sfdp` layout option.

### DAG node context menu (2.6.0)

Individual nodes in the trace DAG now have a context menu.

### Fuzzy search in UI selectors (1.76.0)

The Deep Dependencies and Quality Metrics selectors now support fuzzy matching when you type to find an option.

## Themes and OpenTelemetry terminology

### Theme selection and dark trace comparison

The experimental theme selector switches the UI to dark mode, including Ant Design components (1.76.0). The selector is enabled by default from 2.14.0; disabling theme switching in UI configuration defaults the UI to light mode. The trace comparison page follows the selected dark theme (2.15.0).

### Synthetic OpenTelemetry attributes (2.14.0)

The trace UI visually marks synthetic OpenTelemetry attributes, so they can be distinguished from attributes supplied with the trace.

### OpenTracing labels and OpenTelemetry terminology

The experimental UI feature flag `useopentelemetryterms` switches the interface to OpenTelemetry terminology (2.14.0). Jaeger 2.20 still uses OpenTracing labels: span tags represent OpenTelemetry attributes and span references represent links between spans (2-docs). The UI defaults to OpenTelemetry terminology in 2026-09-jaegertracing-jaeger-release-notes.

## Monitor page behavior

### Metrics on initial Monitor load (2.16.0-update-2)

The Monitor page now fetches Service Performance Monitoring (SPM) metrics on initial load.

### Monitor tab follows backend storage capabilities (2.17.0)

The query backend advertises metrics storage through its storage capabilities. The UI uses that signal to decide whether to show the Monitor tab.

### Monitor filters in URLs (2.20.0)

The Monitor page reads and updates its service, span kind, and timeframe filters in the URL, so opening a shared link restores those selections.

## MCP installation and migration

### MCP transport and migration into the query extension

(2.15.0; experimental) The `jaegermcp` extension exposes stored traces over Streamable HTTP for Model Context Protocol clients. Set `cors` to allow browser clients from other origins.

(2.20.0) Move MCP settings into `jaeger_query` and remove the standalone `jaegermcp` entry from the enabled extensions.

(2026-09-jaegertracing-jaeger-release-notes) Replace `ai.enable_mcp` with an `ai.mcp` configuration block. Omit `mcp` to leave it disabled.

```yaml
ai:
  mcp: {}
```

### Experimental MCP health tool removed (2.18.0)

The experimental MCP server drops its non-standard health tool. Remove calls to that tool from MCP clients when upgrading.

### AI sidecar MCP port (2026-10-jaegertracing-jaeger-release-notes)

The AI sidecar's default MCP URL uses Jaeger's query port, `16686`.

### Removed reference AI sidecar (2026-11-jaegertracing-jaeger-release-notes)

The release removes a reference AI sidecar. Deployments using that sidecar need a replacement before upgrading. [Sidecar removal](https://github.com/jaegertracing/jaeger/pull/9841)

## MCP discovery, search, and trace inspection

### Experimental MCP discovery and later result metadata

(2.15.0; experimental) Use `get_services` and `get_span_names` for discovery, then call `search_traces` to find matching traces. The extension uses the OpenTelemetry term `span_name`.

(2.18.0; experimental) The `get_span_names` handler lowercases `span_kind`, so callers can pass values such as `SERVER`.

(2.20.0) The `get_services` and `get_span_names` tools report `total_count` and `truncated`, so clients can tell when a response contains only part of the result set.

### Experimental MCP trace inspection (2.15.0)

Use `get_span_details` and `get_trace_errors` to inspect spans and errors, and `get_trace_topology` and `get_critical_path` to inspect trace structure and timing.

### MCP response limits, search depth, and duration validation

(2.17.0; experimental) MCP tool handlers now honor configured limits and enforce limits on responses.

(2.18.0-update-2; experimental) Use `search_depth` in calls to `search_traces` to control search depth. The tool's input schema defines the accepted values.

(2026-10-jaegertracing-jaeger-release-notes) The MCP `search_traces` tool rejects negative duration bounds before querying storage.

### MCP span ID validation (2.20.0-update-2)

MCP validates the format of `span_id` before querying storage. A malformed ID fails input validation before the tool attempts a lookup.

### Experimental MCP service dependency lookup (2.18.0)

Use the `get_service_dependencies` MCP tool to retrieve service dependency data.

### MCP critical-path behavior

(2.18.0-update-2; experimental) The MCP critical-path calculation no longer uses Jaeger v1-style reference types.

(2.20.0) The `get_critical_path` tool can return an empty path successfully.

### MCP topology span count (2026-11-jaegertracing-jaeger-release-notes)

The `get_trace_topology` tool returns `total_span_count`, which reports the trace’s total number of spans.

## MCP access, transport, and client guidance

### Experimental MCP tenancy (2.17.0)

The `jaegermcp` extension now enforces tenancy on tool requests.

### Experimental MCP client instructions (2.17.0)

The `jaegermcp` server now supplies system prompt instructions to clients using its tools.

### Experimental MCP skill discovery and operator skills

(2.20.0; experimental) MCP clients can use the `read_skill` tool to discover guidance on using Jaeger.

(2026-09-jaegertracing-jaeger-release-notes; experimental) Set `ai.skills_dir` to the directory containing operator-provided skills. Jaeger serves these skills under `custom/`.

### AI endpoint authentication (2026-11-jaegertracing-jaeger-release-notes)

Configure an authenticator through `ai.auth` on the query extension to require authentication on the AI endpoints. [Authenticator configuration](https://github.com/jaegertracing/jaeger/pull/9908)

### MCP Streamable HTTP settings (2026-11-jaegertracing-jaeger-release-notes)

Configure MCP transport options under `ai.mcp.streamable_http` in the query extension. [Transport options](https://github.com/jaegertracing/jaeger/pull/9857)

### MCP localhost protection behind a proxy (2026-11-jaegertracing-jaeger-release-notes)

For a proxied deployment that requires disabling MCP’s localhost protection, add this fragment to the query configuration.

```yaml
extensions:
  jaeger_query:
    ai:
      mcp:
        disable_localhost_protection: true
```

## MCP and AI tracing, identity, and metrics

### MCP and AI trace propagation and tool-call attributes

(2.18.0; experimental) The MCP server continues inbound trace context from the request’s SEP-414 `_meta` field, linking tool execution to the caller’s trace.

(2.18.0; experimental) The experimental AI integration adds tracing for its agent’s activity.

(2.20.0-update-2) The AI integration propagates trace context between the gateway and sidecar, so their spans can appear in the same trace. It also adds GenAI span attributes.

(2026-09-jaegertracing-jaeger-release-notes) The AI gateway and sidecar record tool arguments and results on MCP tool-call spans as `gen_ai.tool.call.arguments` and `gen_ai.tool.call.result`.

### Experimental MCP invocation metrics (2.18.0)

The MCP server emits OpenTelemetry metrics for tool invocations.

### ACP handshake headers and request identity

(2026-09-jaegertracing-jaeger-release-notes) The AI gateway can send configured HTTP headers during the handshake with an ACP agent.

(2026-11-jaegertracing-jaeger-release-notes) The AI gateway forwards captured request identity headers during the ACP agent handshake.

### Goose version for trace propagation (2026-11-jaegertracing-jaeger-release-notes)

Use Goose v1.55.0 or later for trace propagation in the AI integration.

## Contextual tools and AI-assisted interfaces

### Experimental contextual and session-scoped MCP tools

(2.18.0; experimental) The experimental AI integration adds an MCP endpoint for tools that depend on the current UI context.

(2.20.0; experimental) The AI gateway serves UI tools through a session-scoped MCP endpoint. Use the endpoint for the active session when invoking those tools.

### Experimental AG-UI endpoint (2.19.0)

Jaeger exposes an experimental AG-UI endpoint for agent-driven user interfaces.

### Experimental AI-assisted UI setting (2.19.0)

AI assistance is disabled by default. Enable it in the UI configuration with:

```json
{
  "ai": {
    "enabled": true
  }
}
```

### AI assistant chat (2.20.0-update-2)

The assistant renders Markdown and shows tool calls in the chat thread. Resize the assistant panel to make more room for the conversation.

## GenAI trace inspection

### GenAI timeline, message rendering, and execution summary

(2.20.0; experimental) Traces identified as GenAI automatically open in the GenAI timeline. In the GenAI span details tab, switch message content among the available plain text, Markdown, and JSON renderings.

(2026-10-jaegertracing-jaeger-release-notes) Choose **JSON (deep)** to expand JSON embedded in string values. The GenAI view also recognizes bare `gen_ai.input` and `gen_ai.output` attributes.

(2026-11-jaegertracing-jaeger-release-notes) The GenAI trace view includes an execution summary.

### GenAI span types in the timeline (2.20.0-update-2)

Timeline rows use distinct icons for LLM, tool, agent, and retrieval spans, so you can identify these operations while scanning a trace.
