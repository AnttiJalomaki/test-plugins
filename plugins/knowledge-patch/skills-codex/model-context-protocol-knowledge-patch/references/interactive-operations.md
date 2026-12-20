# Interactive Operations

## Multi Round-Trip Requests

### Multi Round-Trip Requests and result types
Version boundary: Added in 2026-07-28

Multi Round-Trip Requests replace server-initiated requests such as `roots/list`, `sampling/createMessage`, and `elicitation/create` with an `InputRequiredResult` carrying `inputRequests`, and the client retries the original request with `inputResponses`. All results require `resultType`, set to `"input_required"` for interim results or `"complete"` for ordinary results, and clients must treat an omitted field from an earlier-protocol server as `"complete"`.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Progress and completion

### Descriptive progress updates
Version boundary: Added in 2025-03-26

A `ProgressNotification` can include a `message` field to report a descriptive status update.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/changelog>

### Completion capability
Version boundary: Added in 2025-03-26

Servers can use the `completions` capability to explicitly advertise support for argument autocompletion suggestions.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/changelog>

### Context-aware completion requests
Version boundary: Added in 2025-06-18

`CompletionRequest` can carry previously resolved variables in `context` so completion can use those values.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/changelog>

## Tools and resources

### Structured tool results and text fallback
Version boundary: Added in 2025-06-18

A tool can return a JSON object in `structuredContent` and, when it does, should also serialize the same JSON into a text block in `content` for older clients. If the tool declares an `outputSchema`, the server must return structured results that conform to it, and clients should validate them.

```json
{
  "content": [{"type": "text", "text": "{\"count\":3}"}],
  "structuredContent": {"count": 3}
}
```

Source: <https://modelcontextprotocol.io/specification/2025-06-18/server/tools>

### Tool schemas and structured results
Version boundary: Changed in 2026-07-28

`inputSchema` and `outputSchema` can use any JSON Schema 2020-12 keyword, and `structuredContent` can be any JSON value. The revision adds `$ref` resolution requirements and resource bounds for composition keywords.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Tool input validation errors
Version boundary: Changed in 2025-11-25

Tool input validation failures should be returned as Tool Execution Errors so the calling model can correct the input.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### Deterministic tool ordering
Version boundary: Changed in 2026-07-28

Servers should return tools from `tools/list` in a deterministic order so clients can cache the list consistently.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Resource links from tools
Version boundary: Added in 2025-06-18

A tool may return a `resource_link` item in `content` with a URI the client can fetch or subscribe to. Linked resources are not guaranteed to appear in `resources/list`.

```json
{"type": "resource_link", "uri": "file:///project/report.txt", "name": "report.txt"}
```

Source: <https://modelcontextprotocol.io/specification/2025-06-18/server/tools>

### Resources capability for embedded tool results
Version boundary: unversioned, documented as of 2025-06-18

Servers that embed resources in tool results should implement the `resources` capability.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/server/tools>

### Cacheable results
Version boundary: Added in 2026-07-28

Results from `tools/list`, `prompts/list`, `resources/list`, `resources/read`, and `resources/templates/list` must include `ttlMs` and `cacheScope` via `CacheableResult`. `ttlMs` is a freshness hint in milliseconds, `cacheScope` is `"public"` or `"private"` and controls whether shared intermediaries may cache the response, and both fields complement existing `listChanged` notifications.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "complete",
    "tools": [],
    "ttlMs": 30000,
    "cacheScope": "private"
  }
}
```

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Elicitation forms

### Elicitation request schemas
Version boundary: Added in 2025-06-18

Clients that support elicitation must advertise `capabilities.elicitation` as `{}` at initialization, and servers can send `elicitation/create` during another operation and must not ask for sensitive information. The flat `requestedSchema` object supports strings with optional format (`email`, `uri`, `date`, or `date-time`), numbers or integers, booleans with optional `default`, and string enums with optional display labels in `enumNames`.

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "elicitation/create",
  "params": {
    "message": "Choose a region",
    "requestedSchema": {
      "type": "object",
      "properties": {
        "region": {"type": "string", "enum": ["eu", "us"], "enumNames": ["Europe", "United States"]}
      },
      "required": ["region"]
    }
  }
}
```

Source: <https://modelcontextprotocol.io/specification/2025-06-18/client/elicitation>

### Elicitation response actions
Version boundary: Added in 2025-06-18

An `accept` result carries the submitted data in `content`, which both client and server should validate against the requested schema. An explicit refusal returns `decline` and dismissal without a choice returns `cancel`, both typically omitting `content`.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/client/elicitation>

### Elicitation mode negotiation
Version boundary: Changed in 2025-11-25

Clients that support elicitation must declare `capabilities.elicitation` and support at least one mode, advertised as `form: {}` or `url: {}` within that capability, with `{}` interpreted as form-only. Clients must interpret an omitted request `mode` as `"form"`, and servers must send only supported modes or receive a `-32602` error from the client.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation>

### Elicitation enum choices
Version boundary: Changed in 2025-11-25

The revised `EnumSchema` and `ElicitResult` support single-select and multi-select enums in both titled and untitled forms.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### Form choice schema shapes
Version boundary: unversioned, documented as of 2025-11-25

For single-select use `enum` or titled `oneOf` with `const` and `title`. Multi-select uses array `items.enum` for untitled values or `items.anyOf` for titled values, with optional `minItems` and `maxItems`.

```json
{
  "type": "object",
  "properties": {
    "region": {"type": "string", "oneOf": [{"const": "eu", "title": "Europe"}]},
    "formats": {"type": "array", "items": {"type": "string", "enum": ["csv", "json"]}},
    "days": {"type": "array", "minItems": 1, "items": {"anyOf": [{"const": "mon", "title": "Monday"}]}}
  }
}
```

Source: <https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation>

### Elicitation defaults
Version boundary: Added in 2025-11-25

Elicitation schemas now support default values for strings, numbers, and enums, extending default support to all primitive types.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

## URL elicitation

### URL elicitation completion
Version boundary: Changed in 2026-07-28

URL-mode elicitation removes `elicitationId` and `notifications/elicitation/complete`. Clients learn the outcome by retrying the original request, and servers that need correlation across retries encode their own identifier in `requestState`.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### URL elicitation requests and completion
Version boundary: Added in 2025-11-25

An `elicitation/create` request for an out-of-band interaction must carry `mode: "url"`, `message`, a valid `url`, and a unique string `elicitationId`. An `accept` result omits `content`, and the server may signal completion to the original client with `notifications/elicitation/complete` carrying `params.elicitationId`, which clients must ignore for unknown or completed IDs.

A server may return `-32042` only when URL elicitation is required before the request can proceed and must put the required URL-mode request parameters, each with its own `elicitationId`, in `error.data.elicitations`. Clients may retry automatically after the required elicitations are complete and should also provide manual retry or cancel controls in case the notification never arrives.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation>

### URL elicitation consent and identity
Version boundary: Added in 2025-11-25

Clients must show the full URL before obtaining explicit consent, must not prefetch it or its metadata, and must open it so neither client nor model can inspect the contents or user inputs. Servers must bind requests to the client and user, must not put sensitive user data or pre-authenticated access to a protected resource in the URL, and must associate elicitation state with the verified user, deriving identity from MCP authorization credentials for remote servers when possible.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation>

## Sampling

See [Roots, Sampling, and Logging](../SKILL.md#roots-sampling-and-logging).

### Sampling context values
Version boundary: Deprecated in 2026-07-28

The previously soft-deprecated `includeContext` values `"thisServer"` and `"allServers"` are formally Deprecated and will be removed no later than Sampling itself. Omit the field or use `"none"`.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Sampling context soft-deprecation
Version boundary: unversioned, documented as of 2025-11-25

The `includeContext` values `"thisServer"` and `"allServers"` are soft-deprecated. Servers should avoid them and should not use them unless the client declares `capabilities.sampling.context: {}`. Omitting the parameter defaults to `"none"`.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/client/sampling>

### Tool-enabled sampling
Version boundary: unversioned, documented as of 2025-11-25

A server may send `sampling/createMessage` with a `tools` array only to a client declaring `capabilities.sampling.tools: {}`, and optional `toolChoice.mode` is `"auto"` by default, `"required"` for at least one tool, or `"none"` to disallow tools. The client can return one or more assistant `tool_use` blocks with `stopReason: "toolUse"`, and the server executes the tools and supplies results in another sampling request.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/client/sampling>

### Sampling tool-result messages
Version boundary: unversioned, documented as of 2025-11-25

Each assistant message containing tool uses must be followed immediately by one user message containing only `tool_result` blocks, with one result per use matched by `toolUseId` to the use's `id`. Clients should return `-32602` for a missing tool result or a message mixing results with other content.

```json
[
  {"role": "assistant", "content": {"type": "tool_use", "id": "call_1", "name": "lookup", "input": {}}},
  {"role": "user", "content": {"type": "tool_result", "toolUseId": "call_1", "content": [{"type": "text", "text": "Found"}]}}
]
```

Source: <https://modelcontextprotocol.io/specification/2025-11-25/client/sampling>

## Tasks

### Tasks extension
Version boundary: Changed in 2026-07-28

Experimental tasks move from the core protocol to the official `io.modelcontextprotocol/tasks` extension. Poll `tasks/get` in place of blocking `tasks/result` and send client input with `tasks/update`. The extension removes `tasks/list` and lets servers return task handles without per-request opt-in.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Experimental task negotiation
Version boundary: Added in 2025-11-25

For experimental tasks, receivers must advertise supported request types at initialization using `capabilities.tasks.requests.tools.call: {}` on servers and `capabilities.tasks.requests.sampling.createMessage: {}` or `capabilities.tasks.requests.elicitation.create: {}` on clients, with separate `tasks.list` and `tasks.cancel` capability members. Requestors should only augment advertised requests, and receivers must process requests of unadvertised types normally, ignoring any task augmentation.

Clients must only augment tool calls if the server advertises `tasks.requests.tools.call` and the tool's `execution.taskSupport` in `tools/list` is `"optional"` or `"required"`, and they must augment calls marked `"required"` when the server advertises that capability. With the capability advertised, the server should return `-32601` for augmented calls to tools with missing or `"forbidden"` support and must return `-32601` for normal calls to tools that require tasks.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks>

### Task creation and retention
Version boundary: Added in 2025-11-25

Add `task` to the original request's `params` with an optional `ttl` in milliseconds from creation. An accepting receiver must return a `CreateTaskResult` with a receiver-generated string `taskId` unique among its tasks and initial status `working`, and `tasks/get` must report the actual `ttl` (`null` for unlimited). Once a finite TTL elapses, the receiver may delete the task and its result regardless of status.

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"lookup","task":{"ttl":60000}}}
```

Source: <https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks>

### Task polling, input, and results
Version boundary: Added in 2025-11-25

Requestors should poll `tasks/get` by `taskId` at the advised `pollInterval` in milliseconds until `input_required` or a terminal status (`completed`, `failed`, or `cancelled`), and must not rely on optional `notifications/tasks/status`. Receivers should set `input_required` when they need input, and requestors should then call `tasks/result` to receive input requests, which may arrive on any SSE stream including GET.

`tasks/result` must wait for a terminal status and then return the underlying operation's result or JSON-RPC error. A tool result with `isError: true` puts the task in `failed` and is still returned as a tool result.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks>

### Task message correlation
Version boundary: Added in 2025-11-25

Task-related requests, responses, and notifications must carry `_meta["io.modelcontextprotocol/related-task"] = {"taskId":"…"}`, including the result payload from `tasks/result`. For `tasks/get`, `tasks/result`, and `tasks/cancel` requests, the receiver must use `params.taskId` and ignore correlation metadata, which requestors should omit and receivers should omit on `tasks/get`, `tasks/list`, and `tasks/cancel` results and status notifications.

The initial request's `progressToken` remains valid throughout the task lifetime.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks>

### Task cancellation and access
Version boundary: Added in 2025-11-25

For a valid `tasks/cancel`, the receiver should try to stop execution and must set `cancelled` before replying and retain that status even if execution finishes, while a cancellation request for a terminal task must return `-32602`. Receivers may delete cancelled tasks immediately.

Receivers must bind tasks to the authorization context when provided and restrict task operations and listings to that context. If binding is unavailable, receivers must generate cryptographically secure, unguessable task IDs and should omit `tasks.list` if they cannot identify requestors.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks>
