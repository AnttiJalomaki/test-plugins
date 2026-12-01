# Agents, Tools, and Control Loops

## Loop completion and stop reasons

### Agent stop conditions

`ToolLoopAgent` evaluates `stopWhen` after a step returns tool results, with `isStepCount(20)` as the default. An array stops the loop when any condition matches, custom predicates receive `{ steps }`, and `stopWhen: isLoopFinished()` removes the step cap while preserving the loop's normal exits.

```ts
import { hasToolCall, isStepCount, ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model,
  tools,
  stopWhen: [isStepCount(10), hasToolCall('saveSummary')],
});
```

### Completion through a tool call

With `toolChoice: 'required'`, a tool declared with just a description and input schema can carry the final answer. Calling that tool ends the loop and leaves its arguments in `result.staticToolCalls`.

```ts
import { tool, ToolLoopAgent } from 'ai';
import { z } from 'zod';

const agent = new ToolLoopAgent({
  model,
  tools: {
    lookup: lookupTool,
    done: tool({
      description: 'Submit the final answer.',
      inputSchema: z.object({ answer: z.string() }),
    }),
  },
  toolChoice: 'required',
});

const result = await agent.generate({ prompt: 'Look up the answer, then call done.' });
const completion = result.staticToolCalls.find(call => call.toolName === 'done');
const answer = completion?.input.answer;
```

### Tool-loop stop reason (2026-11-ai-release-notes)

Read `stoppedBy` from `generateText` or `streamText` results, the `onEnd` callback event, or the finish stream part to determine why the loop ended.

## Runtime context and per-call settings

### Typed runtime context (2026-07)

Initialize shared orchestration state with `runtimeContext` and read it in `prepareStep`, approvals, and lifecycle callbacks. A step can return an updated `runtimeContext` for subsequent steps.

```ts
const agent = new ToolLoopAgent({
  model,
  runtimeContext: { audience: 'developers' },
  prepareStep: ({ runtimeContext }) => ({
    instructions: `Write for ${runtimeContext.audience}.`,
  }),
});
```

### Context scoped to each tool (2026-07)

Declare a tool's context shape with `contextSchema` and supply values under that tool's key in `toolsContext`. The tool reads its values from the second argument to `execute`.

```ts
const weather = tool({
  inputSchema: z.object({ city: z.string() }),
  contextSchema: z.object({ apiKey: z.string() }),
  execute: ({ city }, { context }) => getWeather(city, context.apiKey),
});
const result = await generateText({
  model, prompt, tools: { weather },
  toolsContext: { weather: { apiKey } },
});
```

### Per-step model call settings (2026-08)

A `prepareStep` callback can override model call settings for individual steps.

### Agent reasoning overrides (2026-08)

A `ToolLoopAgent` `prepareCall` callback can read and override the top-level `reasoning` setting.

### Default instructions middleware (2026-08)

`defaultInstructionsMiddleware` supplies default language model instructions while preserving call-level overrides.

## Durable workflow execution

### Durable agent runs (2026-07)

Construct `WorkflowAgent` from `@ai-sdk/workflow` with `{ model, tools, runtimeContext }` for runs that need to survive restarts or delayed approvals. It persists execution between steps and supports workflow streaming, `prepareCall`, provider model serialization, and approval resumption.

### Durable non-streaming generation (2026-10-ai-release-notes)

Call `await agent.generate({ prompt })` on a `WorkflowAgent` to run a durable tool loop and receive the core generation result with typed output. The loop defaults to a 20-step limit.

### Workflow step settings (2026-11-ai-release-notes)

In `WorkflowAgent.prepareStep`, returned `instructions` replace the current instructions and carry forward to later steps. Returned `providerOptions` merge with the agent's options, and returned `headers` override matching call headers.

### Durable workflow timeouts (2026-11-ai-release-notes)

Use `timeout: { totalMs, stepMs, firstChunkMs, chunkMs }` on `WorkflowAgent.generate()` or `.stream()`. The step limit applies to each model call, and the chunk limits apply to waits for model output during streaming.

## Tool definitions and results

### Tool execution context (4.1.0)

A tool’s `execute` callback receives `{ toolCallId, messages, abortSignal }` as its second argument. Use `toolCallId` to correlate annotations with the call, `messages` to inspect the conversation including previous tool calls and results, and `abortSignal` to propagate cancellation to operations such as `fetch`.

### Tool input examples

Set `inputExamples: [{ input: { format: 'brief' } }]` on a tool to show how to fill out its `inputSchema`. Providers without native support ignore the option.

### Preliminary tool results

A tool's `execute` can return an `AsyncIterable`, for example through an async generator, to emit progress updates. The final result is the last value yielded.

```ts
const lookup = tool({
  inputSchema: z.object({ id: z.string() }),
  async *execute({ id }) {
    yield { status: 'loading' };
    yield { status: 'ready', record: await loadRecord(id) };
  },
});
```

### Multimodal tool result serialization

In AI SDK 6, use `toModelOutput({ output })` to format tool output for a model that supports multimodal tool results. Return a `content` output whose `value` contains the text and media parts to send.

```ts
toModelOutput: ({ output }) => ({
  type: 'content',
  value: [{ type: 'media', data: output.pngBase64, mediaType: 'image/png' }],
}),
```

### Reused tool outputs in manual continuations (2026-09)

In `ai@5.0.253`, a manual continuation can reuse a JSON tool output with `undefined`-valued object properties, such as `{ status: 'ready', note: undefined }`.

## Tool input lifecycle

### Tool-input hook order (2026-08)

In non-streaming tool calls, `onInputStart` runs before `onInputAvailable`.

### Streamed tool input callbacks (2026-09-ai-release-notes)

`onInputAvailable` runs for valid streamed inputs and is routed to the repaired tool when repair changes the tool. Tool input callbacks receive the context configured for the individual tool.

### Tool input lifecycle hooks

In AI SDK 6, `onInputStart` and `onInputDelta` run only with `streamText`. Read partial argument text from `onInputDelta({ inputTextDelta })` and complete, validated arguments from `onInputAvailable({ input })`.

## Tool-call repair and failures

### Tool-call repair (4.1.0)

Set `experimental_repairToolCall` to recover from unknown tool names or invalid arguments. Return a replacement call with JSON-encoded `args`, or return `null` to skip repair.

```js
import { generateObject, generateText, NoSuchToolError } from 'ai';

const result = await generateText({
  model,
  prompt,
  tools,
  experimental_repairToolCall: async ({ toolCall, tools, error }) => {
    if (NoSuchToolError.isInstance(error)) return null;

    const { object } = await generateObject({
      model: repairModel,
      schema: tools[toolCall.toolName].parameters,
      prompt: `Fix the arguments for ${toolCall.toolName}: ${toolCall.args}`,
    });
    return { ...toolCall, args: JSON.stringify(object) };
  },
});
```

### Tool-call repair input

In the AI SDK 6 repair callback, `toolCall.input` holds the raw arguments and `inputSchema(toolCall)` provides the tool's JSON Schema. Return a replacement call with the corrected arguments in `input` as a JSON string.

### Tool error types (4.1.0)

Use `NoSuchToolError` for unknown tool names, `InvalidToolArgumentsError` for arguments that fail validation, `ToolExecutionError` for failures inside `execute`, and `ToolCallRepairError` for failures in the repair attempt.

### Tool execution failures

In AI SDK 6, exceptions from a tool's `execute` callback appear as `tool-error` parts in `generateText` step content or in `streamText`'s `fullStream`, so subsequent steps can receive the failure. Other streaming failures appear as `error` parts and can be logged with `onError({ error })`.

## Routing, discovery, and tool choice

### Code-mode tool routing (2026-08)

`generateText` introduced experimental code-mode routing as `experimental_toolCaller`. Support extends to `streamText` through `experimental_toolCallers` and to `ToolLoopAgent`, with simpler tool-caller configuration from 7.0.50.

### Tool discovery during a conversation (2026-09-ai-release-notes)

Code-mode can discover and update tools mid-conversation, and `WorkflowAgent` supports deferred tool discovery. Native tool search can also be used with direct tool calling.

### Deferred tool search (2026-10-ai-release-notes)

Supply a `search` callback to select and rank eligible deferred tools. Set `maxResults` to cap the number of tools returned.

### Streamed tool execution and denials (2026-09-ai-release-notes)

`streamText` blocks execution of calls that violate `toolChoice`, and tools governed by a tool caller are protected from direct execution. Automatically denied calls settle in UI streams.

### Tool choice enforcement (2026-10-ai-release-notes)

`toolChoice: 'none'` gates calls in `generateText` and `WorkflowAgent` as well as `streamText`. Rejected calls skip `repairToolCall` and `experimental_refineToolInput`, and streamed runs withhold the tool parts from clients.

## Approval policies and replay

### Per-run tool approval policies (2026-07)

Move approval rules from the deprecated tool-level `needsApproval` to `toolApproval` on `generateText`, `streamText`, or `ToolLoopAgent`. For example, `toolApproval: { publishDraft: 'user-approval' }` gates that tool, while per-tool or catch-all functions can approve, deny, or ask the user.
Replay revalidates the input and policy. Opt-in HMAC signing binds the original input to the approval, and 7.0.19 preserves the signature when the approval becomes responded.

### Durable tool approval policies (2026-11-ai-release-notes)

Set `toolApproval` on a `WorkflowAgent` or on its `generate()` or `stream()` call to override a tool's `needsApproval` setting. Policy callbacks run in workflow context, with approved calls executing in the same step and denied calls returning `execution-denied` without pausing the workflow.

### Tool approval state (2026-08)

Client-rejected tool approvals emit a denied tool output state.

### Replaying approvals from message history (2026-09-ai-release-notes)

Pending approvals can be resumed from earlier messages until superseded by a user message. Replay preserves schema-transformed approved inputs and rejects histories whose reconstructed output differs, including signed histories missing the original input.

### Tool approval on replay (2026-10-ai-release-notes)

UI stream resumption preserves approval state. If the final tool message contains multiple responses for one tool call, the first response determines whether the tool executes.

### Tool metadata on approval replay (2026-11-ai-release-notes)

Approval continuations restore the server-defined tool metadata, dynamic status, and title before evaluating approval policies.

### Tool history sent to models (2026-10-ai-release-notes)

Include the result of an approved call when supplying later conversation context. The SDK withholds persisted outputs belonging to unavailable tools.

### Pending signed approvals (2026-08)

After upgrading to 7.0.36, signatures issued with the previous `experimental_toolApprovalSecret` format remain eligible for verification when every signed field is free of newlines.

### Signed tool approval upgrades (2026-11-ai-release-notes)

Automatic denials no longer receive approval signatures. Rotate `experimental_toolApprovalSecret` to invalidate signatures issued for denials by older versions, then request any still-pending approvals again.

### Tool approval across generation calls

In AI SDK 6, a call that encounters a tool requiring approval through `needsApproval` returns a `tool-approval-request` in its content. Append the generated messages and a tool-role message with the user's decisions, then call generation again with the same tools.

```ts
import { generateText, type ModelMessage, type ToolApprovalResponse } from 'ai';

const messages: ModelMessage[] = [
  { role: 'user', content: 'Publish the reviewed draft.' },
];
const tools = { publishDraft };
const result = await generateText({ model, messages, tools });
messages.push(...result.response.messages);

const approvals: ToolApprovalResponse[] = [];
for (const part of result.content) {
  if (part.type === 'tool-approval-request') {
    approvals.push({
      type: 'tool-approval-response',
      approvalId: part.approvalId,
      approved: await askUser(part.toolCall),
    });
  }
}
if (approvals.length > 0) {
  messages.push({ role: 'tool', content: approvals });
  await generateText({ model, messages, tools });
}
```

## Timeouts and cancellation

### Run, step, chunk, and tool timeouts (2026-07)

Configure `timeout: { totalMs: 60_000, stepMs: 10_000, chunkMs: 2_000, toolMs: 5_000 }` to bound the run, each step, the gap between chunks, and each tool by default. Use `timeout.tools` for per-tool limits. Abort reasons propagate to stream and UI consumers as `TimeoutError`.

### Streaming first-content timeout (2026-08)

Set `timeout.firstChunkMs` to cap the wait for the first content of each streaming step. Non-streaming `generateText` warns when it receives `firstChunkMs` or `chunkMs`.

```ts
const result = streamText({ model, prompt, timeout: { firstChunkMs: 2_000 } });
```

### Streaming output timeouts (2026-10-ai-release-notes)

`firstChunkMs` and `chunkMs` stop at the end of each model response and get fresh budgets on retry. Use `stepMs` to bound the complete step, including local tool execution.

### Agent timeouts and cancellation (2026-08)

`ToolLoopAgent` honors timeouts configured in its settings. Cancelling generation during tool execution preserves the abort reason.

## Steering messages

### Experimental steering (2026-10-ai-release-notes)

`generateText`, `streamText`, and `ToolLoopAgent` support experimental steering messages.

### Steering delivery and interruption (2026-11-ai-release-notes)

Use `steering.queue()` to defer a message until the current task completes, or use the interrupt option to cancel a model call before it emits output. Steering messages appear in UI streams and survive message conversion, and the delivery status accounts for messages transformed into parts or provider options by `prepareStep` and reports the run's stop reason for messages sent after it ends.
