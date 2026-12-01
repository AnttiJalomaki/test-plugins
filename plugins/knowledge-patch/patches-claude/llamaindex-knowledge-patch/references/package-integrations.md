# Package integrations

Source batches: `2026-09-llamaindex-python-release-notes`, `2026-11-llamaindex-python-release-notes`, `0.14.24`.

## Resolve dependencies for compatible provider adapters

### Provider adapters require `llama-index-llms-openai-like` 0.8.x

The 0.14.25 release set raises the `llama-index-llms-openai-like` dependency to 0.8.x for the `llama-index-llms-` packages ending in `aibadgr`, `apertis`, `asi`, `cometapi`, `contextual`, `databricks`, `deepseek`, `featherlessai`, `groq`, `helicone`, `heroku`, `llama-api`, `localai`, `meta`, `minimax`, `modelslab`, `nebius`, `netmind`, `neutrino`, `opea`, `paieas`, `pipeshift`, `sarvam`, `stepfun`, `together`, and `vercel-ai-gateway`.

### Compatibility with `llama-index-llms-openai` 0.8.x

The updated `llama-index-embeddings-anyscale` and `llama-index-llms-` packages ending in `anyscale`, `baseten`, `deepinfra`, `everlyai`, `fireworks`, `keywordsai`, `monsterapi`, `nvidia`, `openrouter`, `ovhcloud`, `perplexity`, `portkey`, `upstage`, and `yi` allow `llama-index-llms-openai` 0.8.x. `llama-index-llms-openai-like` 0.8.1 also supports that dependency series. [Integration constraints](https://github.com/run-llama/llama_index/pull/24125) · [Compatibility in 0.8.1](https://github.com/run-llama/llama_index/pull/23249)

### SDK 3.x compatibility

`llama-index-llms-openai` 0.8.4 allows the `openai` 3.x SDK in its dependencies.

## Configure Bedrock embeddings and Converse

### Optional asynchronous SDK dependency (0.14.24)

`llama-index-embeddings-bedrock` and `llama-index-llms-bedrock-converse` make `aioboto3` optional. Install it separately when using their asynchronous SDK paths.

### Local validation of embedding payloads (0.14.24)

`llama-index-embeddings-bedrock` rejects empty embedding payloads before making a service request.

### Disabled thinking (0.14.24)

`llama-index-llms-bedrock-converse` accepts `"type": "disabled"` in the thinking configuration.

### Forced tool choice in Converse requests

`llama-index-llms-bedrock-converse` 0.15.5 stops forcing `toolChoice` for the newly supported model that rejects forced tool selection. [Affected model and change](https://github.com/run-llama/llama_index/pull/23208)

### Temperature in Converse requests

`llama-index-llms-bedrock-converse` 0.15.5 omits `temperature` from requests for the newly supported models that reject it. [Affected models and change](https://github.com/run-llama/llama_index/pull/23212)

### Block binding in thinking configuration

`llama-index-llms-bedrock-converse` 0.15.5 supports `block_binding` in its thinking configuration for compatible models. [Configuration change](https://github.com/run-llama/llama_index/pull/23476)

## Configure Google GenAI defaults and function responses

### Omitted generation settings (0.14.24)

`llama-index-llms-google-genai` leaves unspecified generation parameters out of its request, allowing the service defaults to apply.

### Default model selection (0.14.24)

`llama-index-llms-google-genai` 0.10.0 changes the model selected when none is specified. Set `model` explicitly to preserve your choice across the upgrade.

### Default temperature by model generation

`llama-index-llms-google-genai` 0.11.3 supplies its default `temperature` only for models older than generation 3. Generation 3 and later use the service default when the caller leaves `temperature` unset.

### Function response IDs in `google-genai`

`llama-index-llms-google-genai` 0.11.2 preserves tool request IDs so function responses can be matched to the originating calls.

### Image attachments in `google-genai` function responses

`llama-index-llms-google-genai` 0.11.2 retains images returned in function responses, allowing the model to receive them as part of the tool result.

## Retain Responses API tool attachments

### Image and file attachments in Responses API tool results

`llama-index-llms-openai` 0.8.1 retains images and files returned by tools when using the Responses API.

## Budget local model context

### Effective context window (0.14.24)

`llama-index-llms-llama-cpp` reports the effective model context window for token budgeting.

## Update instrumentation and tool SDKs

### OpenTelemetry instrumentation minimum (0.14.24)

`llama-index-observability-otel` 0.6.4 requires `llama-index-instrumentation>=0.5.0`.

### MCP SDK major version (0.14.24)

`llama-index-tools-mcp` 0.5.0 moves to the `mcp` 2.x SDK. Update application dependency pins when upgrading the integration.

## Resolve vector-store client compatibility

### Pinecone client compatibility (0.14.24)

`llama-index-vector-stores-pinecone` 0.8.1 supports client major versions 8 and 9.

### Qdrant client compatibility (0.14.24)

`llama-index-vector-stores-qdrant` 0.10.3 restores compatibility with `qdrant-client` 1.19.0.
