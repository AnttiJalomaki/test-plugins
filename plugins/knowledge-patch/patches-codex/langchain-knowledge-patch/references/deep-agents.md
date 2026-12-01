# Deep Agents

## Prompt, planning, and middleware configuration

### Deep Agents 0.7 prompt and planning defaults

The authored base prompt starts empty, and the default harness omits the `write_todos` tool, `todos` state channel, and planning instructions. Restore them with `create_deep_agent(..., middleware=[TodoListMiddleware()])`. A harness profile can also opt in.

### Replacing Deep Agents middleware

In Deep Agents 0.7, pass a middleware instance with the same `.name` as a built-in through `middleware=[...]` to replace that built-in in place. The same applies to a subagent's `middleware`.

### Deep Agents harness profiles

Register a `HarnessProfile` per provider or model to have `create_deep_agent` apply its system-prompt, tool, middleware, and subagent settings when selecting a model.

## Backend and filesystem migration

### Deep Agents 0.7 backend migration

Pass concrete `BackendProtocol` instances, supply an explicit `namespace` for `StoreBackend`, and use `ls`, `glob`, `grep`, and `ReadResult`. The old `BackendFactory`, `BACKEND_TYPES`, `FileFormat`, and `Unset` symbols were removed. New `FileData.content` values are strings. Existing `list[str]` content remains readable and converts on the next write.

### Deep Agents filesystem permissions and writes

In Deep Agents 0.7, `write_file` overwrites existing files, and `delete` can remove files and recursively remove directories. Use the `FilesystemMiddleware` tool allowlist to expose only the built-in tools the agent needs.

### Deep Agents filesystem output changes

Update parsers for Deep Agents 0.7. Empty `ls` and `glob` output is now `No files found`, and `read_file` drops its fixed-width line-number gutter. Paginated reads report the total and remaining lines and next `offset`. `grep` and `glob` can return partial results with `truncated`, and `grep` caps results at 1,000 matches and supports context lines.

### JavaScript Deep Agents backend protocol v2

In JavaScript Deep Agents 1.9.0-alpha.0, `BackendProtocolV2` uses structured results with an `error` field. Get text from `read().content` on the resolved result and use `readRaw()` for binary `Uint8Array` data. Rename `lsInfo`, `grepRaw`, and `globInfo` to `ls`, `grep`, and `glob`, or wrap an existing v1 backend with `adaptBackendProtocol`.

### Background subagents and multimodal reads

Python Deep Agents 0.5 and JavaScript Deep Agents 1.9.0-alpha.0 can launch non-blocking subagents through LangSmith Deployment. In Python, `read_file` also accepts PDFs, audio, and video files alongside images, and State and Store backends can persist binary files.

## Persistent files and checkpoint compatibility

### Versioned Deep Agents context storage

Use `ContextHubBackend` to persist skills, memories, and other agent files with version history. Each write creates a Hub commit.

### Delta checkpoint compatibility

`DeltaChannel` stores incremental writes, and `snapshot_frequency=K` saves a full snapshot every `K` steps. Deep Agents 0.6 uses this format for messages and files. Before downgrading, migrate persisted threads with [`delta-channel-dump`](https://github.com/langchain-ai/langgraph/tree/main/examples/delta-channel-dump) or discard them, since older releases cannot reconstruct delta checkpoints.

## Sandbox and model configuration

### Deep Agents sandbox integrations

Deep Agents 0.4 added pluggable sandboxes through packages such as `langchain-modal`, `langchain-daytona`, and `langchain-runloop`. Deep Agents 0.6 added experimental `CodeInterpreterMiddleware` for scoped QuickJS execution and programmatic tool calls.

### Deep Agents Responses API default

Deep Agents 0.4 uses the Responses API for `"openai:"` model strings. To disable provider-side storage while retaining encrypted reasoning context, pass an explicit model instance such as `init_chat_model(model_id, use_responses_api=True, store=False, include=["reasoning.encrypted_content"])` to `create_deep_agent`.

### Deep Agents overflow summarization

Summarization in Deep Agents 0.4 runs inside `wrap_model_call` and retains the full message history in graph state. It can also trigger in response to `ContextOverflowError` from a model integration.

## CLI automation

### Non-interactive CLI runs

Use the Deep Agents CLI's `-n` flag to run a task in headless mode from a script.
