# Migration and Packaging

## Removed APIs and integrations

### v0.11 removes `ServiceContext` and `LLMPredictor`

Source batch: `llamaindex-v0.11-v0.12-api`.

`ServiceContext.from_defaults()` raises an error in v0.11. Assign the LLM instance itself to `Settings.llm` for a process default, or pass the LLM and embedding instances directly to components that need their own configuration.

```python
from llama_index.core import Settings

Settings.llm = llm
Settings.embed_model = embed_model
```

### v0.11 adopts Pydantic v2

Source batch: `llamaindex-v0.11-v0.12-api`.

Core moves to Pydantic v2. Check custom components and event models for Pydantic v1 validator and serialization APIs, and verify that integrations support v2.

### IPEX integrations removed

Source batch: `2026-09-llamaindex-python-release-notes`.

Core 0.14.25 removes the deprecated `ipex-llm` and `optimum-intel` IPEX integrations. Migrate code that uses either integration before upgrading.

## Dependency resolution

### Integrations upgrade alongside core

Source batch: `llamaindex-v0.11-v0.12-api`.

The v0.11 and v0.12 releases both bumped the `llama-index-*` packages alongside core. Resolve the upgrade for all installed distributions together because each integration has its own version and core constraints.

### v0.11 makes `pandas` optional

Source batch: `llamaindex-v0.11-v0.12-api`.

Declare `pandas` as an application dependency if your code or the features it uses require it.

### v0.12 unpins NumPy

Source batch: `llamaindex-v0.11-v0.12-api`.

Core removes its NumPy version pin in v0.12. Resolve NumPy against the constraints of the full environment.

### Optional asynchronous SDK dependency

Source batch: `0.14.24`.

`llama-index-embeddings-bedrock` and `llama-index-llms-bedrock-converse` make `aioboto3` optional. Install it separately when using their asynchronous SDK paths.

### OpenTelemetry instrumentation minimum

Source batch: `0.14.24`.

`llama-index-observability-otel` 0.6.4 requires `llama-index-instrumentation>=0.5.0`.

### MCP SDK major version

Source batch: `0.14.24`.

`llama-index-tools-mcp` 0.5.0 moves to the `mcp` 2.x SDK. Update application dependency pins when upgrading the integration.

### Provider adapters require `llama-index-llms-openai-like` 0.8.x

Source batch: `2026-09-llamaindex-python-release-notes`.

The 0.14.25 release set raises the `llama-index-llms-openai-like` dependency to 0.8.x for the `llama-index-llms-` packages ending in `aibadgr`, `apertis`, `asi`, `cometapi`, `contextual`, `databricks`, `deepseek`, `featherlessai`, `groq`, `helicone`, `heroku`, `llama-api`, `localai`, `meta`, `minimax`, `modelslab`, `nebius`, `netmind`, `neutrino`, `opea`, `paieas`, `pipeshift`, `sarvam`, `stepfun`, `together`, and `vercel-ai-gateway`.

### Compatibility with `llama-index-llms-openai` 0.8.x

Source batch: `2026-11-llamaindex-python-release-notes`.

The updated `llama-index-embeddings-anyscale` and `llama-index-llms-` packages ending in `anyscale`, `baseten`, `deepinfra`, `everlyai`, `fireworks`, `keywordsai`, `monsterapi`, `nvidia`, `openrouter`, `ovhcloud`, `perplexity`, `portkey`, `upstage`, and `yi` allow `llama-index-llms-openai` 0.8.x. `llama-index-llms-openai-like` 0.8.1 also supports that dependency series. [Integration constraints](https://github.com/run-llama/llama_index/pull/24125) · [Compatibility in 0.8.1](https://github.com/run-llama/llama_index/pull/23249)

### SDK 3.x compatibility

Source batch: `2026-11-llamaindex-python-release-notes`.

`llama-index-llms-openai` 0.8.4 allows the `openai` 3.x SDK in its dependencies.

### LangChain bridge imports

Source batch: `2026-11-llamaindex-python-release-notes`.

`llama-index-core` 0.14.26 and `llama-index-llms-langchain` 0.9.0 restore bridge imports affected by the `langchain-community` deprecation.

## Python requirements

### v0.12 drops Python 3.8 support

Source batch: `llamaindex-v0.11-v0.12-api`.

Check the Python requirement of the release you install. The later `llama-index==0.14.23` starter distribution declares Python `>=3.10,<4.0`.

### Higher minimum Python versions for three integrations

Source batch: `2026-09-llamaindex-python-release-notes`.

`llama-index-readers-zep` 0.5.1, `llama-index-retrievers-vectorize` 0.3.1, and `llama-index-tools-hive` 0.3.1 raise their minimum Python versions. Check each package's `Requires-Python` metadata when upgrading on an older interpreter.

### Higher minimum Python versions

Source batch: `2026-11-llamaindex-python-release-notes`.

The 0.14.26 release set raises the minimum Python version for `llama-index-core`, `llama-index-agent-agentmesh`, and the packages listed below. On older interpreters, check the target package version's `Requires-Python` before upgrading. [Release notes](https://github.com/run-llama/llama_index/releases/tag/v0.14.26)

- `llama-index-callbacks-` packages ending in `argilla`, `arize-phoenix`, `honeyhive`, `langfuse`, `literalai`, `openinference`, `opik`, `promptlayer`, `uptrain`, and `wandb`.
- `llama-index-embeddings-` packages ending in `adapter`, `alephalpha`, `alibabacloud-aisearch`, `anyscale`, `autoembeddings`, `azure-inference`, `azure-openai`, `baseten`, `bedrock`, `clarifai`, `clip`, `cloudflare-workersai`, `cohere`, `dashscope`, `databricks`, `deepinfra`, `elasticsearch`, `fastembed`, `fireworks`, `gaudi`, `gigachat`, `google-genai`, `heroku`, `huggingface`, `huggingface-api`, `huggingface-openvino`, `ibm`, `instructor`, `isaacus`, `jinaai`, `langchain`, `litellm`, `llamafile`, `llm-rails`, and `mistralai`.

### Python 3.14 support for the Qdrant integration

Source batch: `2026-11-llamaindex-python-release-notes`.

`llama-index-vector-stores-qdrant` 0.10.4 relaxes its `Requires-Python` upper bound to allow installation on Python 3.14.

## Bedrock embeddings and Converse requests

### Local validation of embedding payloads

Source batch: `0.14.24`.

`llama-index-embeddings-bedrock` rejects empty embedding payloads before making a service request.

### Disabled thinking

Source batch: `0.14.24`.

`llama-index-llms-bedrock-converse` accepts `"type": "disabled"` in the thinking configuration.

### Forced tool choice in Converse requests

Source batch: `2026-11-llamaindex-python-release-notes`.

`llama-index-llms-bedrock-converse` 0.15.5 stops forcing `toolChoice` for the newly supported model that rejects forced tool selection. [Affected model and change](https://github.com/run-llama/llama_index/pull/23208)

### Temperature in Converse requests

Source batch: `2026-11-llamaindex-python-release-notes`.

`llama-index-llms-bedrock-converse` 0.15.5 omits `temperature` from requests for the newly supported models that reject it. [Affected models and change](https://github.com/run-llama/llama_index/pull/23212)

### Block binding in thinking configuration

Source batch: `2026-11-llamaindex-python-release-notes`.

`llama-index-llms-bedrock-converse` 0.15.5 supports `block_binding` in its thinking configuration for compatible models. [Configuration change](https://github.com/run-llama/llama_index/pull/23476)

## Google GenAI defaults and function responses

### Omitted generation settings

Source batch: `0.14.24`.

`llama-index-llms-google-genai` leaves unspecified generation parameters out of its request, allowing the service defaults to apply.

### Default model selection

Source batch: `0.14.24`.

`llama-index-llms-google-genai` 0.10.0 changes the model selected when none is specified. Set `model` explicitly to preserve your choice across the upgrade.

### Default temperature by model generation

Source batch: `2026-11-llamaindex-python-release-notes`.

`llama-index-llms-google-genai` 0.11.3 supplies its default `temperature` only for models older than generation 3. Generation 3 and later use the service default when the caller leaves `temperature` unset.

### Function response IDs in `google-genai`

Source batch: `2026-09-llamaindex-python-release-notes`.

`llama-index-llms-google-genai` 0.11.2 preserves tool request IDs so function responses can be matched to the originating calls.

### Image attachments in `google-genai` function responses

Source batch: `2026-09-llamaindex-python-release-notes`.

`llama-index-llms-google-genai` 0.11.2 retains images returned in function responses, allowing the model to receive them as part of the tool result.

## Tool attachments in the Responses API

### Image and file attachments in Responses API tool results

Source batch: `2026-09-llamaindex-python-release-notes`.

`llama-index-llms-openai` 0.8.1 retains images and files returned by tools when using the Responses API.

## Local model context window

### Effective context window

Source batch: `0.14.24`.

`llama-index-llms-llama-cpp` reports the effective model context window for token budgeting.
