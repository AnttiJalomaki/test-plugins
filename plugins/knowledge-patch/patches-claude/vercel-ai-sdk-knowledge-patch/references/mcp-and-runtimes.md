# MCP and Provider-Managed Runtimes

## MCP protocol, transport, and authentication

### MCP client protocol and transport (2026-07)

MCP clients support protocol `2025-11-25`, server metadata and instructions, and public `listTools()`. Tool definitions can expose `outputSchema`, responses can return `structuredContent`, and tool results and prompts can contain `resource_link` content. HTTP and SSE redirects error by default, and transports support custom `fetch`.

### MCP transport compatibility

The built-in HTTP and SSE transports accept `authProvider` for OAuth, and `createMCPClient` also accepts transport instances such as `StreamableHTTPClientTransport` from `@modelcontextprotocol/sdk/client/streamableHttp.js`. Session management, stream resumption, and server notifications require a full MCP client.

```ts
import { createMCPClient } from '@ai-sdk/mcp';
import { Experimental_StdioMCPTransport } from '@ai-sdk/mcp/mcp-stdio';

const localClient = await createMCPClient({
  transport: new Experimental_StdioMCPTransport({
    command: 'node',
    args: ['./mcp-server.js'],
  }),
});
```

## MCP tools and definition drift

### Selective MCP tools and typed results

Use `tools({ schemas })` to load only the named tools with local input schemas, using `z.object({})` for tools with zero arguments. Calls return a raw `CallToolResult` by default, and a local `outputSchema` returns validated data from `structuredContent` or, when that field is absent, from JSON parsed from text content, throwing when content is missing or fails validation.

```ts
import { z } from 'zod';

const tools = await mcpClient.tools({
  schemas: {
    'get-status': {
      inputSchema: z.object({}),
      outputSchema: z.object({ healthy: z.boolean() }),
    },
  },
});
const status = await tools['get-status'].execute(
  {},
  { messages: [], toolCallId: 'status-1' },
);
```

### MCP tool-definition drift (2026-07)

With 7.0.19, use `fingerprintTools` to record a trusted tool set's descriptions, input schemas, and titles, then use `detectToolDrift` on later fetches before exposing the tools to the model. The application stores the baseline and decides how to handle changes.

## MCP resources, prompts, and elicitation

### MCP resources

The application fetches MCP resources and decides when to pass their contents to the model. List concrete resources or URI templates, then read a resource by URI.

```ts
const resources = await mcpClient.listResources();
const templates = await mcpClient.listResourceTemplates();
const resource = await mcpClient.readResource({ uri: 'file:///example/document.txt' });
```

### Experimental MCP prompts

Retrieve messages from a server-defined prompt by name, passing any template parameters in `arguments`.

```ts
const prompts = await mcpClient.experimental_listPrompts();
const prompt = await mcpClient.experimental_getPrompt({
  name: 'code_review',
  arguments: { code: 'const total = 1 + 2;' },
});
```

### MCP elicitation

Advertise `capabilities: { elicitation: {} }` and register `onElicitationRequest` with `ElicitationRequestSchema` to handle requests for user input during tool execution. Return `accept` with `content` matching `requestedSchema`, `decline` when the user withholds the data, or `cancel` when the user cancels the operation.

```ts
import { createMCPClient, ElicitationRequestSchema } from '@ai-sdk/mcp';

const client = await createMCPClient({
  transport: { type: 'sse', url: 'https://example.com/sse' },
  capabilities: { elicitation: {} },
});

client.onElicitationRequest(ElicitationRequestSchema, async ({ params }) => {
  const content = await getInputFromUser(params.message, params.requestedSchema);
  return { action: 'accept', content };
});
```

## MCP app rendering

### MCP Apps (2026-07)

Use `experimental_MCPAppRenderer` from `@ai-sdk/react` for app-bearing tool UI parts. Supply `part`, `sandbox: { url: '/mcp-app-sandbox' }`, a `loadResource` callback for `app.resourceUri`, and `handlers: { allowedTools: ['refreshDashboard'] }`. Apps render in sandboxed iframes and can keep app-only tools separate from model-visible tools.

## Sandboxes, harnesses, and uploaded skills

### Portable sandbox sessions (2026-07)

Pass a `SandboxSession` as `experimental_sandbox` to generation or override it per step. A tool gets the session from its execution options and can call `experimental_sandbox.run({ command: 'node --version' })` when a session is configured.

### Sandbox file operations and paths (2026-10-ai-release-notes)

`Experimental_SandboxSession` adds `stat`, `listDirectory`, and `deleteFile`. Relative paths, including a `workingDirectory` supplied to `run` or `spawn`, resolve from the sandbox's default working directory.

### External agent harnesses (2026-07)

Import `HarnessAgent` from `@ai-sdk/harness/agent` and construct it with `{ harness, sandbox, instructions, skills, tools }`, using a compatible adapter and sandbox. The resulting `Agent` supports the standard `generate` and `stream` APIs. Harness sessions can be parked and resumed, including interrupted turns.

### Uploaded skill references (2026-07)

Call `uploadSkill({ api: provider.skills(), files: [{ path, content }], displayTitle })` with the skill's files, including its `SKILL.md`. In the provider's container options, reference the uploaded skill as `{ type: 'custom', providerReference }` in `container.skills` for providers using that layout.

## Computer tools

### Computer tool screenshot results (4.0.0)

The beta `tools.computer_20241022()` factory takes display dimensions and an application-supplied `execute` callback. Map screenshot results to image content with `experimental_toToolResultContent`, then pass the configured tool as `tools: { computer }` to `generateText`.

```js
const computer = provider.tools.computer_20241022({
  displayWidthPx: 1920,
  displayHeightPx: 1080,
  execute: async ({ action, coordinate, text }) => {
    if (action === 'screenshot') {
      return { type: 'image', data: getScreenshot() };
    }
    return executeComputerAction(action, coordinate, text);
  },
  experimental_toToolResultContent: (result) =>
    typeof result === 'string'
      ? [{ type: 'text', text: result }]
      : [{ type: 'image', data: result.data, mimeType: 'image/png' }],
});
```

## Realtime browser and server sessions

### Realtime browser sessions (2026-07)

Use `experimental_useRealtime({ model: realtimeModel, api: { token: '/api/realtime/setup' }, onToolCall })` from `@ai-sdk/react` with an endpoint that issues ephemeral credentials. The hook returns UI messages for a browser WebSocket session and supports client-side handling of tool calls.

### Direct WebSocket Live sessions (2026-11-ai-release-notes)

Select the Live route with `gateway.experimental_realtime(modelId, { api: 'live' })` for IDs that need explicit routing and use `gateway.experimental_realtime.getToken` for a Live-bound client secret. Pass the token endpoint as `api.token` to `experimental_useRealtime` when the model declares the `client-secret-websocket` connection.

### Continuous realtime sessions (2026-09-ai-release-notes)

Compatible `experimental_realtime` factories support Live models over server WebSockets with client delegation. The application handles continuous audio and transcripts, runs its own agent and tools, and sends context back through the session.

### Continuous session controls (2026-09-ai-release-notes)

Continuous sessions reject `sendTextMessage`, `addToolOutput`, Responses delegation, and Live session updates, and the `autoContinueTools` option was removed. Use explicit relay transport mode for app-relayed WebSockets, and use `maxPlaybackBufferSeconds` only with continuous PCM playback.

### Browser-direct WebRTC (2026-09-ai-release-notes)

Experimental client-delegated Live sessions can use WebRTC by exchanging SDP through the application endpoint configured in `api.session`. The server sets data-channel permissions, and microphone tracks supplied by the caller remain caller-owned.

### Provider-owned realtime transports (2026-11-ai-release-notes)

Realtime providers can implement `createTransport` and declare the `provider` connection capability. Import `Experimental_RealtimeServerConnection`, `Experimental_RealtimeSessionIntent`, and `Experimental_RealtimeUsage` from `ai` for the server-side contract.
