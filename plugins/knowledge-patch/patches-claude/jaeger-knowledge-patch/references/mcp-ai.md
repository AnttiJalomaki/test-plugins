# MCP and AI Integrations

## Enabling and migrating MCP

### Experimental MCP extension

(2.15.0)

The `jaegermcp` extension exposes stored traces over Streamable HTTP for Model Context Protocol clients. Set `cors` to allow browser clients from other origins.

### MCP configuration moves to the query extension

(2.20.0)

Move MCP settings into `jaeger_query` and remove the standalone `jaegermcp` entry from the enabled extensions.

### MCP configuration block

(2026-09-jaegertracing-jaeger-release-notes)

Replace `ai.enable_mcp` with an `ai.mcp` configuration block. Omit `mcp` to leave it disabled.

```yaml
ai:
  mcp: {}
```

### MCP Streamable HTTP settings

(2026-11-jaegertracing-jaeger-release-notes)

Configure MCP transport options under `ai.mcp.streamable_http` in the query extension. [Transport options](https://github.com/jaegertracing/jaeger/pull/9857)

### AI endpoint authentication

(2026-11-jaegertracing-jaeger-release-notes)

Configure an authenticator through `ai.auth` on the query extension to require authentication on the AI endpoints. [Authenticator configuration](https://github.com/jaegertracing/jaeger/pull/9908)

### MCP localhost protection behind a proxy

(2026-11-jaegertracing-jaeger-release-notes)

For a proxied deployment that requires disabling MCP’s localhost protection, add this fragment to the query configuration.

```yaml
extensions:
  jaeger_query:
    ai:
      mcp:
        disable_localhost_protection: true
```

### Experimental MCP tenancy

(2.17.0)

The `jaegermcp` extension now enforces tenancy on tool requests.

### Experimental MCP health tool removed

(2.18.0)

The experimental MCP server drops its non-standard health tool. Remove calls to that tool from MCP clients when upgrading.

## Discovering and searching trace data

### Experimental MCP discovery and search

(2.15.0)

Use `get_services` and `get_span_names` for discovery, then call `search_traces` to find matching traces. The extension uses the OpenTelemetry term `span_name`.

### MCP discovery result counts

(2.20.0)

The `get_services` and `get_span_names` tools report `total_count` and `truncated`, so clients can tell when a response contains only part of the result set.

### Experimental MCP span-kind normalization

(2.18.0)

The `get_span_names` handler lowercases `span_kind`, so callers can pass values such as `SERVER`.

### Experimental MCP search depth

(2.18.0-update-2)

Use `search_depth` in calls to `search_traces` to control search depth. The tool's input schema defines the accepted values.

### MCP trace search duration bounds

(2026-10-jaegertracing-jaeger-release-notes)

The MCP `search_traces` tool rejects negative duration bounds before querying storage.

### MCP span ID validation

(2.20.0-update-2)

MCP validates the format of `span_id` before querying storage. A malformed ID fails input validation before the tool attempts a lookup.

### Experimental MCP tool limits

(2.17.0)

MCP tool handlers now honor configured limits and enforce limits on responses.

### Experimental MCP client instructions

(2.17.0)

The `jaegermcp` server now supplies system prompt instructions to clients using its tools.

## Inspecting traces and dependencies

### Experimental MCP trace inspection

(2.15.0)

Use `get_span_details` and `get_trace_errors` to inspect spans and errors, and `get_trace_topology` and `get_critical_path` to inspect trace structure and timing.

### Experimental MCP critical-path references

(2.18.0-update-2)

The MCP critical-path calculation no longer uses Jaeger v1-style reference types.

### Empty MCP critical paths

(2.20.0)

The `get_critical_path` tool can return an empty path successfully.

### Experimental MCP service dependency lookup

(2.18.0)

Use the `get_service_dependencies` MCP tool to retrieve service dependency data.

### MCP topology span count

(2026-11-jaegertracing-jaeger-release-notes)

The `get_trace_topology` tool returns `total_span_count`, which reports the trace’s total number of spans.

## Skills and contextual UI tools

### Experimental MCP skill discovery

(2.20.0)

MCP clients can use the `read_skill` tool to discover guidance on using Jaeger.

### Experimental operator-provided MCP skills

(2026-09-jaegertracing-jaeger-release-notes)

Set `ai.skills_dir` to the directory containing operator-provided skills. Jaeger serves these skills under `custom/`.

### Experimental AI contextual tooling endpoint

(2.18.0)

The experimental AI integration adds an MCP endpoint for tools that depend on the current UI context.

### Experimental session-scoped MCP tools

(2.20.0)

The AI gateway serves UI tools through a session-scoped MCP endpoint. Use the endpoint for the active session when invoking those tools.

## AI endpoints, sidecars, and authentication

### Experimental AG-UI endpoint

(2.19.0)

Jaeger exposes an experimental AG-UI endpoint for agent-driven user interfaces.

### Experimental AI-assisted UI setting

(2.19.0)

AI assistance is disabled by default. Enable it in the UI configuration with:

```json
{
  "ai": {
    "enabled": true
  }
}
```

### AI sidecar MCP port

(2026-10-jaegertracing-jaeger-release-notes)

The AI sidecar's default MCP URL uses Jaeger's query port, `16686`.

### Removed reference AI sidecar

(2026-11-jaegertracing-jaeger-release-notes)

The release removes a reference AI sidecar. Deployments using that sidecar need a replacement before upgrading. [Sidecar removal](https://github.com/jaegertracing/jaeger/pull/9841)

### ACP handshake headers

(2026-09-jaegertracing-jaeger-release-notes)

The AI gateway can send configured HTTP headers during the handshake with an ACP agent.

### ACP request identity forwarding

(2026-11-jaegertracing-jaeger-release-notes)

The AI gateway forwards captured request identity headers during the ACP agent handshake.

## Tracing and measuring AI activity

### Experimental MCP trace context propagation

(2.18.0)

The MCP server continues inbound trace context from the request’s SEP-414 `_meta` field, linking tool execution to the caller’s trace.

### Experimental MCP invocation metrics

(2.18.0)

The MCP server emits OpenTelemetry metrics for tool invocations.

### Experimental AI agent tracing

(2.18.0)

The experimental AI integration adds tracing for its agent’s activity.

### AI gateway and sidecar tracing

(2.20.0-update-2)

The AI integration propagates trace context between the gateway and sidecar, so their spans can appear in the same trace. It also adds GenAI span attributes.

### MCP tool-call span attributes

(2026-09-jaegertracing-jaeger-release-notes)

The AI gateway and sidecar record tool arguments and results on MCP tool-call spans as `gen_ai.tool.call.arguments` and `gen_ai.tool.call.result`.

### Goose version for trace propagation

(2026-11-jaegertracing-jaeger-release-notes)

Use Goose v1.55.0 or later for trace propagation in the AI integration.
