# API migrations

Source batches: `llamaindex-v0.11-v0.12-api`, `2026-09-llamaindex-python-release-notes`, `2026-11-llamaindex-python-release-notes`.

## Configure components and update custom models

### v0.11 removes `ServiceContext` and `LLMPredictor`

`ServiceContext.from_defaults()` raises an error in v0.11. Assign the LLM instance itself to `Settings.llm` for a process default, or pass the LLM and embedding instances directly to components that need their own configuration.

```python
from llama_index.core import Settings

Settings.llm = llm
Settings.embed_model = embed_model
```

### v0.11 adopts Pydantic v2

Core moves to Pydantic v2. Check custom components and event models for Pydantic v1 validator and serialization APIs, and verify that integrations support v2.

## Remove deprecated integrations

### IPEX integrations removed

Core 0.14.25 removes the deprecated `ipex-llm` and `optimum-intel` IPEX integrations. Migrate code that uses either integration before upgrading.

## Resolve application and integration dependencies

### Integrations upgrade alongside core

The v0.11 and v0.12 releases both bumped the `llama-index-*` packages alongside core. Resolve the upgrade for all installed distributions together because each integration has its own version and core constraints.

### v0.11 makes `pandas` optional

Declare `pandas` as an application dependency if your code or the features it uses require it.

### v0.12 unpins NumPy

Core removes its NumPy version pin in v0.12. Resolve NumPy against the constraints of the full environment.

## Check interpreter requirements

### v0.12 drops Python 3.8 support

Check the Python requirement of the release you install. The later `llama-index==0.14.23` starter distribution declares Python `>=3.10,<4.0`.

### Higher minimum Python versions for three integrations

`llama-index-readers-zep` 0.5.1, `llama-index-retrievers-vectorize` 0.3.1, and `llama-index-tools-hive` 0.3.1 raise their minimum Python versions. Check each package's `Requires-Python` metadata when upgrading on an older interpreter.

### Higher minimum Python versions

The 0.14.26 release set raises the minimum Python version for `llama-index-core`, `llama-index-agent-agentmesh`, and the packages listed below. On older interpreters, check the target package version's `Requires-Python` before upgrading. [Release notes](https://github.com/run-llama/llama_index/releases/tag/v0.14.26)

- `llama-index-callbacks-` packages ending in `argilla`, `arize-phoenix`, `honeyhive`, `langfuse`, `literalai`, `openinference`, `opik`, `promptlayer`, `uptrain`, and `wandb`.
- `llama-index-embeddings-` packages ending in `adapter`, `alephalpha`, `alibabacloud-aisearch`, `anyscale`, `autoembeddings`, `azure-inference`, `azure-openai`, `baseten`, `bedrock`, `clarifai`, `clip`, `cloudflare-workersai`, `cohere`, `dashscope`, `databricks`, `deepinfra`, `elasticsearch`, `fastembed`, `fireworks`, `gaudi`, `gigachat`, `google-genai`, `heroku`, `huggingface`, `huggingface-api`, `huggingface-openvino`, `ibm`, `instructor`, `isaacus`, `jinaai`, `langchain`, `litellm`, `llamafile`, `llm-rails`, and `mistralai`.

### Python 3.14 support for the Qdrant integration

`llama-index-vector-stores-qdrant` 0.10.4 relaxes its `Requires-Python` upper bound to allow installation on Python 3.14.

## Use LangChain bridges

### LangChain bridge imports

`llama-index-core` 0.14.26 and `llama-index-llms-langchain` 0.9.0 restore bridge imports affected by the `langchain-community` deprecation.
