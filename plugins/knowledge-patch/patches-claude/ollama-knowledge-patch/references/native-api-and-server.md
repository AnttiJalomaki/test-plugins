# Native API and server operation

## Thinking, tools, and generation behavior

### Thinking controls

For supported models, `POST /api/generate` and `POST /api/chat` accept a top-level `think` boolean or one of `"low"`, `"medium"`, `"high"`, and `"max"`. Chat puts the model's reasoning in `message.thinking`. [Generate request fields](sources/_index-rest-api.md#parameters) · [Chat request fields](sources/_index-rest-api.md#parameters-1)

Starting in 0.40.17, a request to disable thinking selects the model’s lowest supported reasoning level. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Read tool calls as chat streams

Collect `message.tool_calls` as chunks arrive on `POST /api/chat`. A tool call can arrive with `done: false`, with its `function.arguments` already a JSON object, and the final chunk can report `done_reason: "stop"`. [Streamed tool call example](sources/_index-rest-api.md#chat-request-streaming-with-tools)

### JSON Schema keywords in tool definitions

Starting in 0.40.17, tool definitions sent through the API retain JSON Schema keywords beyond the fields the server explicitly models. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Manage context in raw generation

With `raw: true`, `POST /api/generate` expects the complete templated prompt and omits the deprecated `context` array from the response. Keep any conversation state on the client in this mode. [Raw mode example](sources/_index-rest-api.md#request-raw-mode)

### Runaway repetition threshold

Starting in 0.34.1, the runaway repetition detector requires 100 repeated tokens, reducing false positives on output such as OCR transcriptions. [Release notes](sources/2026-09-ollama-ollama-release-notes.md#v0341)

Attribution: `2026-09-ollama-ollama-release-notes`.

## Lifecycle and download progress

### Identify chat model load and unload responses

Send `messages: []` to `POST /api/chat` to preload a model, or include `keep_alive: 0` with that empty array to unload it. The response uses `done: true` and sets `done_reason` to `"load"` or `"unload"`. [Load example](sources/_index-rest-api.md#load-a-model-1) · [Unload example](sources/_index-rest-api.md#unload-a-model-1)

```sh
curl -fsS http://localhost:11434/api/chat --json '{"model":"llama3.2","messages":[],"keep_alive":0}'
```

### Resume a model pull and track its progress

Retry a cancelled `POST /api/pull` request to resume the download. Concurrent pulls of the same model share progress, and each streamed layer update is keyed by `digest` and can omit `completed` before any bytes arrive. [Pull behavior](sources/_index-rest-api.md#pull-a-model) · [Progress response](sources/_index-rest-api.md#response-32)

## Context configuration

### Override the context window default

The FAQ lists a 4,096-token default and documents `OLLAMA_CONTEXT_LENGTH` as the server-wide override. In an interactive session, use `/set parameter num_ctx 8192` to change the window for that session. [Context window settings](sources/ollama-faq.md#how-can-i-specify-the-context-window-size)

```sh
OLLAMA_CONTEXT_LENGTH=8192 ollama serve
```

### Change context shift without reloading

Starting in 0.40.17, changing the context shift setting takes effect without a model reload. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04017)

Attribution: `2026-11-ollama-ollama-release-notes`.

## Prompt timing and model inspection

### Cached prompt reporting and uncached evaluation time

Starting in 0.33.3, the server reports a cached prompt-token count. [Release notes](sources/ollama-0.33.3-releases.md#whats-changed)

On the final streamed `POST /api/generate` response, `prompt_eval_duration` measures only the evaluation of uncached prompt tokens. Subtract `prompt_eval_cached_count` from `prompt_eval_count` to get the token count for that duration. [Final streamed response fields](sources/_index-rest-api.md#response)

Attribution: `0.33.0`.

### Discover a model’s thinking controls

Starting in 0.34.3, `ollama show` reports the model’s thinking levels and default, and `/api/show` returns them as `thinking.values` and `thinking.default`. Set `MODEL` to the model you want to inspect. [CLI and API examples](sources/2026-09-ollama-ollama-release-notes.md#v0343)

```sh
ollama show "$MODEL"
curl -fsS http://localhost:11434/api/show --json "{\"model\":\"$MODEL\"}"
```

Attribution: `2026-09-ollama-ollama-release-notes`.

### Inspect renderer, parser, and chat template source

Starting in 0.40.7, `ollama show` reports a model’s renderer, parser, and chat template provenance. Read the same values from `renderer`, `parser`, and `template_source` in the `POST /api/show` response. [Model metadata](sources/2026-10-ollama-ollama-release-notes.md#v0407)

Attribution: `2026-10-ollama-ollama-release-notes`.

### Retrieve full tokenizer metadata

Set `verbose: true` on `POST /api/show` to populate arrays such as `tokenizer.ggml.tokens`, `tokenizer.ggml.token_type`, and `tokenizer.ggml.merges` in `model_info`. [Show response example](sources/_index-rest-api.md#response-29)

```sh
curl -fsS http://localhost:11434/api/show --json '{"model":"llava","verbose":true}'
```

## Native embeddings

### Set embedding length on the native endpoint

Pass `dimensions` in `POST /api/embed` to request a specific number of values in each embedding. [Embedding request fields](sources/_index-rest-api.md#parameters-7)

```sh
curl -fsS http://localhost:11434/api/embed --json '{"model":"all-minilm","input":"A short example.","dimensions":128}'
```

## Reverse proxies, tunnels, and browser origins

### Set the upstream Host header for a loopback server

When forwarding to the loopback-bound server, set the upstream `Host` header to `localhost:11434`. Use `proxy_set_header Host localhost:11434;` in the reverse proxy configuration or set the header when opening a tunnel. [Reverse proxy](sources/ollama-faq.md#how-can-i-use-ollama-with-a-proxy-server) · [Tunnel flags](sources/ollama-faq.md#how-can-i-use-ollama-with-ngrok) · [Alternative tunnel flags](sources/ollama-faq.md#how-can-i-use-ollama-with-cloudflare-tunnel)

```sh
ngrok http 11434 --host-header="localhost:11434"
cloudflared tunnel --url http://localhost:11434 --http-host-header="localhost:11434"
```

### Allow browser extension origins

Add the extension origin to the server's comma-separated `OLLAMA_ORIGINS` setting. The wildcards below allow every extension from the three listed browser schemes. [Allowed origins](sources/ollama-faq.md#how-can-i-allow-additional-web-origins-to-access-ollama)

```sh
OLLAMA_ORIGINS='chrome-extension://*,moz-extension://*,safari-web-extension://*' ollama serve
```
