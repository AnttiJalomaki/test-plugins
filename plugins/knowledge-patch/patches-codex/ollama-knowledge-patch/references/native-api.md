# Native REST API

Source batches: `rest-api`, `2026-11-ollama-ollama-release-notes`, `0.33.0`, `2026-10-ollama-ollama-release-notes`, `2026-09-ollama-ollama-release-notes`.

Source paths below are provenance pointers retained from the supplied changelog; those source documents are not bundled here.

## Model creation, blobs, and downloads

### Import model files by digest

For a GGUF file or a Safetensors directory, upload each file to the local server with `POST /api/blobs/<digest>` using the raw bytes as the body, then send a filename-to-digest map as `files` in `POST /api/create`. Include the config and tokenizer files for Safetensors and use the same map format in `adapters` for LoRA files. Create a model: `sources/_index-rest-api.md#create-a-model` · Upload a blob: `sources/_index-rest-api.md#push-a-blob`

```sh
checksum=$(sha256sum model.gguf) &&
digest="sha256:${checksum%% *}" &&
curl -fsS --data-binary @model.gguf "http://localhost:11434/api/blobs/$digest" &&
curl -fsS http://localhost:11434/api/create --json @- <<JSON
{"model":"my-gguf-model","files":{"model.gguf":"$digest"},"stream":false}
JSON
```

`HEAD /api/blobs/<digest>` checks the local server and returns `200` for a stored blob or `404` for a missing one. Uploads return `201` when the blob is created and `400` if the bytes fail the SHA-256 digest check. Check a blob: `sources/_index-rest-api.md#check-if-a-blob-exists` · Upload a blob: `sources/_index-rest-api.md#push-a-blob`

### Select a renderer and parser when creating a model

On `POST /api/create`, the optional string fields `renderer` and `parser` select the model's named prompt renderer and response parser. Create request fields: `sources/_index-rest-api.md#parameters-2`

### Resume a model pull and track its progress

Retry a cancelled `POST /api/pull` request to resume the download. Concurrent pulls of the same model share progress, and each streamed layer update is keyed by `digest` and can omit `completed` before any bytes arrive. Pull behavior: `sources/_index-rest-api.md#pull-a-model` · Progress response: `sources/_index-rest-api.md#response-32`

## Generation, thinking, and streamed tools

### Set a thinking level on native requests

For supported models, `POST /api/generate` and `POST /api/chat` accept a top-level `think` boolean or one of `"low"`, `"medium"`, `"high"`, and `"max"`. Chat puts the model's reasoning in `message.thinking`. Generate request fields: `sources/_index-rest-api.md#parameters` · Chat request fields: `sources/_index-rest-api.md#parameters-1`

### Disabling thinking on models with reasoning levels

Starting in 0.40.17, a request to disable thinking selects the model’s lowest supported reasoning level. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

### Read tool calls as chat streams

Collect `message.tool_calls` as chunks arrive on `POST /api/chat`. A tool call can arrive with `done: false`, with its `function.arguments` already a JSON object, and the final chunk can report `done_reason: "stop"`. Streamed tool call example: `sources/_index-rest-api.md#chat-request-streaming-with-tools`

### JSON Schema keywords in tool definitions

Starting in 0.40.17, tool definitions sent through the API retain JSON Schema keywords beyond the fields the server explicitly models. Release notes: `sources/2026-11-ollama-ollama-release-notes.md#v04017`

### Manage context in raw generation

With `raw: true`, `POST /api/generate` expects the complete templated prompt and omits the deprecated `context` array from the response. Keep any conversation state on the client in this mode. Raw mode example: `sources/_index-rest-api.md#request-raw-mode`

### Cached prompt-token reporting

Starting in 0.33.3, the server reports a cached prompt-token count. Release notes: `sources/ollama-0.33.3-releases.md#whats-changed`

On the final streamed `POST /api/generate` response, `prompt_eval_duration` measures only the evaluation of uncached prompt tokens. Subtract `prompt_eval_cached_count` from `prompt_eval_count` to get the token count for that duration. Final streamed response fields: `sources/_index-rest-api.md#response`

### Identify chat model load and unload responses

Send `messages: []` to `POST /api/chat` to preload a model, or include `keep_alive: 0` with that empty array to unload it. The response uses `done: true` and sets `done_reason` to `"load"` or `"unload"`. Load example: `sources/_index-rest-api.md#load-a-model-1` · Unload example: `sources/_index-rest-api.md#unload-a-model-1`

```sh
curl -fsS http://localhost:11434/api/chat --json '{"model":"llama3.2","messages":[],"keep_alive":0}'
```

### Cancellation of remote generation

Starting in 0.40.7, disconnecting the client also cancels the request on the hosted service when the server routes it to a remote model. Remote cancellation: `sources/2026-10-ollama-ollama-release-notes.md#v0407`

## Tokenizer metadata and embeddings

### Retrieve full tokenizer metadata

Set `verbose: true` on `POST /api/show` to populate arrays such as `tokenizer.ggml.tokens`, `tokenizer.ggml.token_type`, and `tokenizer.ggml.merges` in `model_info`. Show response example: `sources/_index-rest-api.md#response-29`

```sh
curl -fsS http://localhost:11434/api/show --json '{"model":"llava","verbose":true}'
```

### Set embedding length on the native endpoint

Pass `dimensions` in `POST /api/embed` to request a specific number of values in each embedding. Embedding request fields: `sources/_index-rest-api.md#parameters-7`

```sh
curl -fsS http://localhost:11434/api/embed --json '{"model":"all-minilm","input":"A short example.","dimensions":128}'
```

## Decision requests through API and CLI

### Decision model requests

Starting in 0.35.0, send a text `state` and named `questions` to `POST /v1/systemone` with a supported decision model selected in `DECISION_MODEL`. The response uses the same keys in `answers` and returns a selection with probabilities and confidence for `choice`, a condition probability for `noul`, or a score across ordered criteria for `score`. Supported models and request schema: `sources/2026-09-ollama-ollama-release-notes.md#decision-models`

```sh
ollama pull "$DECISION_MODEL"
curl -fsS http://localhost:11434/v1/systemone --json @- <<JSON
{
  "model": "$DECISION_MODEL",
  "state": "Checkout has returned 500 errors since 9 a.m.",
  "questions": {
    "label": {
      "type": "choice",
      "instructions": "Which label fits this ticket?",
      "criteria": {"billing": "Payments and refunds", "bug": "Software errors"}
    }
  }
}
JSON
```

### Images in decision model requests

Starting in 0.35.1, image-capable decision models accept a top-level `images` array of base64-encoded images that every question evaluates jointly with the text `state`. Set `VISION_DECISION_MODEL` to an installed image-capable decision model and read the example answer’s probability from `answers.has_text.noul`. Multimodal request and supported models: `sources/2026-09-ollama-ollama-release-notes.md#clef-decision-models`

```sh
image=$(base64 < screenshot.png | tr -d '\n')
curl -fsS http://localhost:11434/v1/systemone --json @- <<JSON
{
  "model": "$VISION_DECISION_MODEL",
  "state": "The user took this screenshot.",
  "images": ["$image"],
  "questions": {
    "has_text": {"type": "noul", "instructions": "Does the screenshot contain text?"}
  }
}
JSON
```

### Decision model requests from the CLI

Starting in 0.40.4, `ollama run <model> --ask` can answer a yes/no question, classify text into labels, or score against a rubric. Set `DECISION_MODEL` to a supported tag and pass the decision state as a positional argument or through stdin. Version 0.40.6 uses identifiers for `--ask` question keys. Stdin example: `sources/2026-10-ollama-ollama-release-notes.md#decision-models-in-the-cli` · Positional example: `sources/2026-10-ollama-ollama-release-notes.md#d3-decision-models` · Question keys: `sources/2026-10-ollama-ollama-release-notes.md#v0406`

```sh
ollama run "$DECISION_MODEL" --ask "Is a refund being requested?" < ticket.txt
ollama run "$DECISION_MODEL" "The card was charged twice." --ask "Is this a billing issue?"
```

### Hosted decision models

Starting in 0.40.5, pass one of the published decision model `:cloud` tags directly as the model identifier to run the decision remotely without a local pull. Hosted decision tags: `sources/2026-10-ollama-ollama-release-notes.md#v0405`

## Speech output

### macOS speech output

Starting in 0.40.11, `ollama run` on macOS can play audio generated from text or from a chat model’s reply. Set `SPEECH_MODEL` to the speech tag in the notes. Applications can stream speech audio through `/v1/audio/speech`. Speech model and usage: `sources/2026-10-ollama-ollama-release-notes.md#speech`

```sh
ollama run "$SPEECH_MODEL" "Your report is ready."
```
