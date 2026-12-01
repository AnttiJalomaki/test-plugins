# Compatibility APIs

Source batches: `api-compatibility`, `2026-11-ollama-ollama-release-notes`, `2026-09-ollama-ollama-release-notes`, `2026-10-ollama-ollama-release-notes`, `0.32.6`, `openai-compatibility`, `releases`.

Source paths below are provenance pointers retained from the supplied changelog; those source documents are not bundled here.

## Messages API and shared request behavior

### Connect to the Messages API

Starting in 0.14.0, clients can send requests to `/v1/messages`, including tool calls, extended thinking, and image input. Set the SDK base URL to `http://localhost:11434` and supply a placeholder API key such as `ollama`, which the local server ignores. SDK setup: `sources/ollama-anthropic-api-compatibility.md#using-the-anthropic-sdk` · Supported features: `sources/ollama-anthropic-api-compatibility.md#supported-features`

### Packaged sampling defaults in compatibility requests

Starting in 0.40.14, compatibility endpoints use the model’s packaged sampling values when clients omit `temperature` and `top_p`, matching `/api/chat`. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04014`

### Tool search and response compaction

Version 0.34.0 adds tool search and response compaction to the compatibility API. Release notes: `sources/2026-09-ollama-ollama-release-notes.md#v0340`

### Streaming generation failures

Starting in 0.40.9, streamed `/v1/responses` and `/v1/messages` requests report generation failures even after producing partial output. Streaming errors: `sources/2026-10-ollama-ollama-release-notes.md#v0409`

## Chat completions

### Account for chat request limits

The chat completions endpoint supports tools, but clients must omit `tool_choice`, `logit_bias`, `user`, `n`, and requests for log probabilities. Chat request fields: `sources/ollama-openai-compatibility.md#v1chatcompletions`

### Control thinking in chat completions

On `/v1/chat/completions`, thinking models accept both `reasoning_effort` and `reasoning.effort`. Either field accepts `"high"`, `"medium"`, `"low"`, `"max"`, or `"none"`. Chat request fields: `sources/ollama-openai-compatibility.md#v1chatcompletions`

```json
{
  "model": "local-thinking-model",
  "messages": [{"role": "user", "content": "Explain why the sky is blue."}],
  "reasoning": {"effort": "max"}
}
```

### Send images in chat completions

Put a base64 data URL in the `image_url` content part for `/v1/chat/completions`. Fetch and encode remote images on the client before sending them. Vision example: `sources/ollama-openai-compatibility.md#v1chatcompletions-with-vision-example`

```python
from base64 import b64encode
from pathlib import Path

image = b64encode(Path("photo.png").read_bytes()).decode("ascii")
image_part = {"type": "image_url", "image_url": f"data:image/png;base64,{image}"}
```

### Chat completion streaming

In streamed `/v1/chat/completions` responses, `role` appears only in the first chunk, `finish_reason` arrives in its own chunk, and usage arrives in a separate chunk when `stream_options.include_usage` is set to `true`. A truncated response reports `"length"` as its finish reason.

## Responses: history, tools, and streaming

### Manage Responses API history on the client

`/v1/responses` has been stateless since its introduction in 0.13.3. Send conversation history in `input` and omit `previous_response_id` and `conversation`. Responses request fields: `sources/ollama-openai-compatibility.md#v1responses`

Starting in 0.40.16, `/v1/responses` honors the `truncation` request field. The endpoint no longer silently truncates by default. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04016`

### Responses conversation history

Starting in 0.40.5, `/v1/responses` accepts continued conversation history containing custom tool calls. Version 0.40.7 also supports continuing after switching between models with and without thinking, and accepts compaction items from another provider in the history. Custom tool calls: `sources/2026-10-ollama-ollama-release-notes.md#v0405` · Model switches and compaction items: `sources/2026-10-ollama-ollama-release-notes.md#v0407`

Starting in 0.40.14, `/v1/responses` preserves readable content in the supplied `input` history, including prior assistant refusals. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04014`

### Call functions through Responses

Send function definitions in `tools` on `/v1/responses`. The endpoint also accepts `instructions` for per-request guidance and `max_output_tokens` to cap generated tokens. Responses request fields: `sources/_index-openai-compatibility.md#v1responses`

### Read reasoning summaries from Responses

`/v1/responses` supports reasoning summaries for thinking models. Responses features: `sources/ollama-openai-compatibility.md#v1responses`

### Web search in the Responses API

The `/v1/responses` endpoint supports web search starting in 0.32.11. Release notes: `sources/_index-releases.md#v03211`

### Responses tool-call event ordering

Version 0.40.7 fixes the ordering of streamed client tool-call events around reasoning items and prevents duplicate tool-call events in that case. Streaming behavior: `sources/2026-10-ollama-ollama-release-notes.md#v0407`

## Legacy completions

### Use suffixes with legacy completions

`/v1/completions` accepts a string `prompt` and supports `suffix` for text after the generated span. Omit `best_of`, `echo`, `logit_bias`, `user`, `n`, and requests for log probabilities. Completion request fields: `sources/ollama-openai-compatibility.md#v1completions`

On `/v1/completions`, set `stream_options.include_usage` to `true` with `stream: true` to receive usage data. Legacy completion request fields: `sources/_index-openai-compatibility.md#v1completions`

## Embeddings and model discovery

### Send text to the embeddings endpoint

`/v1/embeddings` takes one string or a list of strings in `input`, so clients that send token IDs need to supply the original text. Set `dimensions` to request a specific embedding length. Embedding request fields: `sources/ollama-openai-compatibility.md#v1embeddings`

`/v1/embeddings` accepts `encoding_format` to select the output representation. Omit `user` when sending embedding requests. Embedding request fields: `sources/_index-openai-compatibility.md#v1embeddings`

### Interpret model metadata

In both `/v1/models` and `/v1/models/{model}`, `created` is the model's last modification time and `owned_by` is the registry username, which defaults to `"library"`. Model fields: `sources/ollama-openai-compatibility.md#v1models`

Starting in 0.40.16, the model list in `/v1/models` is `[]` when no models are installed. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04016`

## Client model names and context windows

### Match a hard-coded client model name

If a client always sends a particular `model` value, register an installed local model under that identifier with `ollama cp`. Set `CLIENT_MODEL` to the exact identifier the client sends and `LOCAL_MODEL` to the installed model name. Model names: `sources/_index-openai-compatibility.md#default-model-names`

```sh
ollama cp "$LOCAL_MODEL" "$CLIENT_MODEL"
```

### Set context size for compatible clients

Set `PARAMETER num_ctx` in a Modelfile to choose the context window for a model exposed to compatible clients. Replace `base-model` with an installed model, run `ollama create local-32k -f Modelfile`, and send `local-32k` as the request's `model`. Context size: `sources/_index-openai-compatibility.md#setting-the-context-size`

```dockerfile
FROM base-model
PARAMETER num_ctx 32768
```
