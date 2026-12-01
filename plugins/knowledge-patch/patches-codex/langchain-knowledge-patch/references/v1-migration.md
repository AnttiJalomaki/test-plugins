# v1 Migration and Core Types

## Package and runtime migrations

### Python and Core version requirements

*Attribution: `2026-11-langchain-ai-langchain-release-notes`.*

LangChain 1.5.0 requires Python 3.11 or later and `langchain-core>=1.8.0`. On Python 3.10, the last supported series are `langchain` 1.4.x and `langchain-core` 1.7.x.

### JavaScript package migration

*Attribution: `1.0.0`.*

Install or upgrade with `npm install langchain @langchain/core`. Install `@langchain/classic` for legacy chains, retrievers, the indexing API, and former community re-exports. Imports from `langchain/chains` move to `@langchain/classic/chains`.

### Consolidated Python generative AI integration

`langchain-google-genai` 4.0 supports the direct API and the enterprise agent platform through the same SDK interface. Check the [migration guide](https://github.com/langchain-ai/langchain-google/discussions/1422) when upgrading code that imports from `langchain-google-vertexai`, where the release introduces deprecations.

## Content blocks and provider integrations

### Standard content block support at launch

*Attribution: `1.0.0`.*

Python's `content_blocks` was supported by `langchain-anthropic`, `langchain-aws`, `langchain-openai`, `langchain-google-genai`, and `langchain-ollama`. JavaScript's `contentBlocks` was supported by `langchain`, `@langchain/core`, `@langchain/anthropic`, and `@langchain/openai`.

### Standard model refusal content blocks

*Attribution: `2026-11-langchain-ai-langchain-release-notes`.*

Model refusals can appear as standardized content blocks. LangChain 1.4.9 requires `langchain-core>=1.7.5` for refusal handling.

### JavaScript provider-executed tools

`@langchain/openai` 1.2 adds provider-side file search, web search, code interpreter, image generation, computer use, shell, and MCP connector tools. `@langchain/anthropic` 1.3 adds provider-side text editor, web fetch, computer use, tool search, and MCP toolsets.

## Core tracing

### Gateway metadata in traces

*Attribution: `core-1.5.6`.*

LangChain Core now includes gateway metadata in traces, where you can inspect it when troubleshooting calls routed through a gateway.

### Tracer address support

*Attribution: `2026-10-langchain-ai-langchain-release-notes`.*

The core `LangChainTracer` gains support for accepting an address in the 1.4.7 release notes.
