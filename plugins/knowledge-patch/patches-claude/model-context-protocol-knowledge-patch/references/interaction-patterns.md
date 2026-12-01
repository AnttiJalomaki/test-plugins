# Elicitation, Sampling, Tools, and Tasks

## Elicit form input

### Elicitation mode negotiation (2025-11-25-compat)

Advertise supported modes as `capabilities.elicitation.form: {}` and/or `capabilities.elicitation.url: {}`. An empty `elicitation` capability advertises form only, omitted `params.mode` means `"form"`, and clients must return `-32602` for an unsupported mode.

### Elicitation field schemas (2025-06-18-compat)

In `elicitation/create`, `requestedSchema` is a flat object with primitive fields. Boolean fields can set `default`, string choices use `enum` with optional display labels in `enumNames`, and the supported string formats are `email`, `uri`, `date`, and `date-time`.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "elicitation/create",
  "params": {
    "message": "Choose an export format",
    "requestedSchema": {
      "type": "object",
      "properties": {
        "format": {"type": "string", "enum": ["csv", "json"], "enumNames": ["CSV", "JSON"]},
        "includeHeaders": {"type": "boolean", "default": true}
      },
      "required": ["format"]
    }
  }
}
```

### Form elicitation choices (2025-11-25)

Form elicitation supports both single-select and multi-select enums, each with titled or untitled choices. Handle both kinds of selections in `ElicitResult`.

### Form choice schema shapes (2025-11-25-compat)

Use a string with `oneOf` entries of `{const, title}` for titled single-select fields. For multi-select, use an array with `items.enum` alongside `items.type: "string"` for untitled choices or `items.anyOf` for titled choices, with an array of selected values as the optional default.

```json
{
  "type": "array",
  "items": {"anyOf": [{"const": "csv", "title": "CSV"}, {"const": "json", "title": "JSON"}]},
  "minItems": 1,
  "default": ["csv"]
}
```

### Elicitation defaults (2025-11-25)

Form elicitation schemas can set `default` on string, number, and enum fields.

```json
{"type": "object", "properties": {"format": {"type": "string", "enum": ["csv", "json"], "default": "csv"}}}
```

### Elicitation response validation (2025-06-18-compat)

Both client and server should validate submitted `result.content` against `requestedSchema`. A response with `action: "decline"` or `action: "cancel"` typically omits `content`.

## Elicit interactions through a URL

### URL elicitation (2025-11-25)

Use URL mode when the client needs to direct the user to a URL to complete an interaction.

### URL elicitation errors and completion (2025-11-25-compat)

A URL-mode request has `mode: "url"`, `elicitationId`, `url`, and `message`. A server can return JSON-RPC error `-32042` with these same objects in `error.data.elicitations` when they must be completed before retrying.

### URL elicitation completion (2025-11-25-compat)

An `accept` response omits `content` and records consent to navigate. Completion may arrive separately as `notifications/elicitation/complete` with `params.elicitationId`, and clients must ignore unknown or already-completed IDs.

### URL elicitation consent and identity (2025-11-25-compat)

Clients must show the full URL before asking for consent, skip automatic prefetching, and use a browser context that keeps page contents and user input private from the client and model. Servers must verify that the user completing the interaction is the same user who requested it.

### URL elicitation retries (2026-07-28)

URL-mode elicitation drops `elicitationId` and `notifications/elicitation/complete`. Retry the original request to learn the outcome of the out-of-band interaction. Servers that need correlation across retries can encode their own identifier in `requestState`.

## Request sampling with tools

### Tool-enabled sampling (2025-11-25)

Supply tools in the sampling request's `tools` parameter and control tool selection with `toolChoice`.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "sampling/createMessage",
  "params": {
    "messages": [{"role": "user", "content": {"type": "text", "text": "Check the service status."}}],
    "maxTokens": 128,
    "tools": [{"name": "get_status", "inputSchema": {"type": "object"}}]
  }
}
```

### Sampling tool capability and result messages (2025-11-25-compat)

Send tool-enabled sampling only to clients advertising `capabilities.sampling.tools: {}`. After an assistant message with `tool_use` blocks, the next message must have role `user` and contain only `tool_result` blocks, with a matching `toolUseId` for every tool-use `id` (clients should return `-32602` for missing results or mixed content).

```json
[
  {"role":"assistant","content":{"type":"tool_use","id":"lookup-1","name":"get_status","input":{}}},
  {"role":"user","content":{"type":"tool_result","toolUseId":"lookup-1","content":[{"type":"text","text":"Ready"}]}}
]
```

### Sampling context soft-deprecation (2025-11-25-compat)

`includeContext` defaults to `"none"`. The `"thisServer"` and `"allServers"` values are soft-deprecated and should only be used with a client that declares `capabilities.sampling.context: {}`.

### Sampling context deprecation (2026-07-28)

The `includeContext` values `"thisServer"` and `"allServers"` are formally deprecated. Omit the field or use `"none"`.

## Return tool results and resources

### Structured tool result compatibility (2025-06-18-compat)

When a tool declares `outputSchema`, the server must return conforming `structuredContent` and the client should validate it. For older clients, also return the serialized JSON in a text block in `content`.

```json
{
  "content": [{"type": "text", "text": "{\"rows\":42}"}],
  "structuredContent": {"rows": 42}
}
```

### Resource links from tools (2025-06-18-compat)

Use the `uri` from a `resource_link` result to fetch or subscribe to the resource directly. The linked URI may be absent from `resources/list`.

### Embedded resources from tools (2025-06-18-compat)

Servers that return embedded `resource` items in tool results should implement the `resources` capability.

### Tool input validation errors (2025-11-25)

Report invalid tool arguments as tool execution errors so the model can correct the input and retry.

```json
{"isError": true, "content": [{"type": "text", "text": "The limit must be greater than zero."}]}
```

## Use the tasks extension

### Tasks extension (2026-07-28)

Tasks move out of core into the official `io.modelcontextprotocol/tasks` extension. Poll `tasks/get` and send client input with `tasks/update`. The extension drops `tasks/result` and `tasks/list`, and servers may return task handles without per-request opt-in.

## Use experimental core tasks

### Experimental tasks (2025-11-25)

Tasks let clients track durable requests by polling for status and retrieving the result later. This feature is experimental in this revision.

### Experimental task negotiation (2025-11-25-compat)

Under `capabilities.tasks.requests`, servers advertise `tools.call`, and clients advertise `sampling.createMessage` and/or `elicitation.create`, each as `{}`, with separate opt-ins at `capabilities.tasks.list` and `capabilities.tasks.cancel`.

### Per-tool task support (2025-11-25-compat)

With `capabilities.tasks.requests.tools.call` advertised, apply the tool’s `execution.taskSupport` setting from `tools/list`. An omitted setting means `"forbidden"`, `"optional"` permits either form, and calling a `"required"` tool without augmentation returns `-32601`.

### Task creation and retention (2025-11-25-compat)

Add `"task": {"ttl": 60000}` to the underlying request's `params` to ask the receiver to retain the task for 60,000 milliseconds from creation. The immediate JSON-RPC response has a `result.task` object with a receiver-generated `taskId`, status `"working"`, and ISO 8601 `createdAt` and `lastUpdatedAt` timestamps.

### Task polling and expiration (2025-11-25-compat)

Poll `tasks/get` with `params.taskId`, respecting its `pollInterval` in milliseconds when supplied, since `notifications/tasks/status` are optional. The response reports the actual `ttl` (which can differ from the request or be `null` for unlimited retention), and expiration can remove a task in any state.

### Task input and result handling (2025-11-25-compat)

On `input_required`, call `tasks/result` so the receiver can send follow-up requests while the response waits for a terminal state. The call returns the underlying operation’s result or JSON-RPC error, so a tool result with `isError: true` is returned in its original shape while the task status is `failed`.

### Task correlation metadata (2025-11-25-compat)

Carry `_meta["io.modelcontextprotocol/related-task"] = {taskId}` on task-related messages, including follow-up requests and successful `tasks/result` replies. Use `params.taskId` as the source of truth for `tasks/get`, `tasks/result`, and `tasks/cancel` requests, omitting the metadata from these requests and from `tasks/get`, `tasks/list`, and `tasks/cancel` results.

### Task cancellation (2025-11-25-compat)

`tasks/cancel` must set `cancelled` before replying, even if execution continues. Terminal tasks must reject cancellation with `-32602`, and cancelled tasks can be deleted immediately.

### Task access (2025-11-25-compat)

Receivers must bind tasks to the authorization context when available and limit task access and listing to that context. When context binding is unavailable, receivers must generate cryptographically secure task IDs.
