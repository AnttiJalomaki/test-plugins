# Compatibility APIs

## Connect clients and choose model identifiers

### Connect to the Messages API

Starting in 0.14.0, clients can send requests to `/v1/messages`, including tool calls, extended thinking, and image input. Set the SDK base URL to `http://localhost:11434` and supply a placeholder API key such as `ollama`, which the local server ignores. [SDK setup](sources/ollama-anthropic-api-compatibility.md#using-the-anthropic-sdk) · [Supported features](sources/ollama-anthropic-api-compatibility.md#supported-features)

### Match a hard-coded client model name

If a client always sends a particular `model` value, register an installed local model under that identifier with `ollama cp`. Set `CLIENT_MODEL` to the exact identifier the client sends and `LOCAL_MODEL` to the installed model name. [Model names](sources/_index-openai-compatibility.md#default-model-names)

```sh
ollama cp "$LOCAL_MODEL" "$CLIENT_MODEL"
```

### Set context size for compatible clients

Set `PARAMETER num_ctx` in a Modelfile to choose the context window for a model exposed to compatible clients. Replace `base-model` with an installed model, run `ollama create local-32k -f Modelfile`, and send `local-32k` as the request's `model`. [Context size](sources/_index-openai-compatibility.md#setting-the-context-size)

```dockerfile
FROM base-model
PARAMETER num_ctx 32768
```

## Compatibility defaults and streaming failures

### Packaged sampling defaults in compatibility requests

Starting in 0.40.14, compatibility endpoints use the model’s packaged sampling values when clients omit `temperature` and `top_p`, matching `/api/chat`. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04014)

Attribution: `2026-11-ollama-ollama-release-notes`.

### Streaming generation failures

Starting in 0.40.9, streamed `/v1/responses` and `/v1/messages` requests report generation failures even after producing partial output. [Streaming errors](sources/2026-10-ollama-ollama-release-notes.md#v0409)

Attribution: `2026-10-ollama-ollama-release-notes`.

## Chat completions

### Account for chat request limits

The chat completions endpoint supports tools, but clients must omit `tool_choice`, `logit_bias`, `user`, `n`, and requests for log probabilities. [Chat request fields](sources/ollama-openai-compatibility.md#v1chatcompletions)

### Control thinking in chat completions

On `/v1/chat/completions`, thinking models accept both `reasoning_effort` and `reasoning.effort`. Either field accepts `"high"`, `"medium"`, `"low"`, `"max"`, or `"none"`. [Chat request fields](sources/ollama-openai-compatibility.md#v1chatcompletions)

```json
{
  "model": "local-thinking-model",
  "messages": [{"role": "user", "content": "Explain why the sky is blue."}],
  "reasoning": {"effort": "max"}
}
```

### Send images in chat completions

Put a base64 data URL in the `image_url` content part for `/v1/chat/completions`. Fetch and encode remote images on the client before sending them. [Vision example](sources/ollama-openai-compatibility.md#v1chatcompletions-with-vision-example)

```python
from base64 import b64encode
from pathlib import Path

image = b64encode(Path("photo.png").read_bytes()).decode("ascii")
image_part = {"type": "image_url", "image_url": f"data:image/png;base64,{image}"}
```

### Chat completion streaming

In streamed `/v1/chat/completions` responses, `role` appears only in the first chunk, `finish_reason` arrives in its own chunk, and usage arrives in a separate chunk when `stream_options.include_usage` is set to `true`. A truncated response reports `"length"` as its finish reason.

Attribution: `0.32.6`.

## Responses

### History and truncation

`/v1/responses` has been stateless since its introduction in 0.13.3. Send conversation history in `input` and omit `previous_response_id` and `conversation`. [Responses request fields](sources/ollama-openai-compatibility.md#v1responses)

Starting in 0.40.5, `/v1/responses` accepts continued conversation history containing custom tool calls. Version 0.40.7 also supports continuing after switching between models with and without thinking, and accepts compaction items from another provider in the history. [Custom tool calls](sources/2026-10-ollama-ollama-release-notes.md#v0405) · [Model switches and compaction items](sources/2026-10-ollama-ollama-release-notes.md#v0407)

Starting in 0.40.14, `/v1/responses` preserves readable content in the supplied `input` history, including prior assistant refusals. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04014)

Starting in 0.40.16, `/v1/responses` honors the `truncation` request field. The endpoint no longer silently truncates by default. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04016)

Attribution: `2026-10-ollama-ollama-release-notes`, `2026-11-ollama-ollama-release-notes`.

### Tools, reasoning summaries, and search

Send function definitions in `tools` on `/v1/responses`. The endpoint also accepts `instructions` for per-request guidance and `max_output_tokens` to cap generated tokens. [Responses request fields](sources/_index-openai-compatibility.md#v1responses)

`/v1/responses` supports reasoning summaries for thinking models. [Responses features](sources/ollama-openai-compatibility.md#v1responses)

The `/v1/responses` endpoint supports web search starting in 0.32.11. [Release notes](sources/_index-releases.md#v03211)

Version 0.34.0 adds tool search and response compaction to the compatibility API. [Release notes](sources/2026-09-ollama-ollama-release-notes.md#v0340)

Attribution: `2026-09-ollama-ollama-release-notes`.

### Responses tool-call event ordering

Version 0.40.7 fixes the ordering of streamed client tool-call events around reasoning items and prevents duplicate tool-call events in that case. [Streaming behavior](sources/2026-10-ollama-ollama-release-notes.md#v0407)

Attribution: `2026-10-ollama-ollama-release-notes`.

## Legacy completions

### Prompts, suffixes, request limits, and streamed usage

`/v1/completions` accepts a string `prompt` and supports `suffix` for text after the generated span. Omit `best_of`, `echo`, `logit_bias`, `user`, `n`, and requests for log probabilities. [Completion request fields](sources/ollama-openai-compatibility.md#v1completions)

On `/v1/completions`, set `stream_options.include_usage` to `true` with `stream: true` to receive usage data. [Legacy completion request fields](sources/_index-openai-compatibility.md#v1completions)

## Text embeddings and model metadata

### Embedding input and output

`/v1/embeddings` takes one string or a list of strings in `input`, so clients that send token IDs need to supply the original text. Set `dimensions` to request a specific embedding length. [Embedding request fields](sources/ollama-openai-compatibility.md#v1embeddings)

`/v1/embeddings` accepts `encoding_format` to select the output representation. Omit `user` when sending embedding requests. [Embedding request fields](sources/_index-openai-compatibility.md#v1embeddings)

### Model metadata and empty lists

In both `/v1/models` and `/v1/models/{model}`, `created` is the model's last modification time and `owned_by` is the registry username, which defaults to `"library"`. [Model fields](sources/ollama-openai-compatibility.md#v1models)

Starting in 0.40.16, the model list in `/v1/models` is `[]` when no models are installed. [Release notes](sources/2026-11-ollama-ollama-release-notes.md#v04016)

Attribution: `2026-11-ollama-ollama-release-notes`.

## Experimental image responses

### Decode experimental image-generation responses

On releases that expose `/v1/images/generations`, use a `size` string such as `"1024x1024"` and set `response_format` to `"b64_json"`, the only supported format. Decode the image from `data[0].b64_json` and omit `n`, `quality`, and `style`. [Image generation request fields](sources/ollama-openai-compatibility.md#v1imagesgenerations-experimental)

```json
{
  "model": "local-image-model",
  "prompt": "A bird on a branch",
  "size": "1024x1024",
  "response_format": "b64_json"
}
```

## Decision requests and capability discovery

### Decision model requests

Starting in 0.35.0, send a text `state` and named `questions` to `POST /v1/systemone` with a supported decision model selected in `DECISION_MODEL`. The response uses the same keys in `answers` and returns a selection with probabilities and confidence for `choice`, a condition probability for `noul`, or a score across ordered criteria for `score`. [Supported models and request schema](sources/2026-09-ollama-ollama-release-notes.md#decision-models)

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

Attribution: `2026-09-ollama-ollama-release-notes`.

### Decision model capability reporting

Starting in 0.35.1, `ollama show` and the model list report `decision` as the sole capability for decision models. Clients can use this to route them to decision requests. [Capability reporting](sources/2026-09-ollama-ollama-release-notes.md#v0351)

Attribution: `2026-09-ollama-ollama-release-notes`.

### Images in decision model requests

Starting in 0.35.1, image-capable decision models accept a top-level `images` array of base64-encoded images that every question evaluates jointly with the text `state`. Set `VISION_DECISION_MODEL` to an installed image-capable decision model and read the example answer’s probability from `answers.has_text.noul`. [Multimodal request and supported models](sources/2026-09-ollama-ollama-release-notes.md#clef-decision-models)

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

Attribution: `2026-09-ollama-ollama-release-notes`.

### Decision model requests from the CLI

Starting in 0.40.4, `ollama run <model> --ask` can answer a yes/no question, classify text into labels, or score against a rubric. Set `DECISION_MODEL` to a supported tag and pass the decision state as a positional argument or through stdin. Version 0.40.6 uses identifiers for `--ask` question keys. [Stdin example](sources/2026-10-ollama-ollama-release-notes.md#decision-models-in-the-cli) · [Positional example](sources/2026-10-ollama-ollama-release-notes.md#d3-decision-models) · [Question keys](sources/2026-10-ollama-ollama-release-notes.md#v0406)

```sh
ollama run "$DECISION_MODEL" --ask "Is a refund being requested?" < ticket.txt
ollama run "$DECISION_MODEL" "The card was charged twice." --ask "Is this a billing issue?"
```

Attribution: `2026-10-ollama-ollama-release-notes`.

### Hosted decision models

Starting in 0.40.5, pass one of the published decision model `:cloud` tags directly as the model identifier to run the decision remotely without a local pull. [Hosted decision tags](sources/2026-10-ollama-ollama-release-notes.md#v0405)

Attribution: `2026-10-ollama-ollama-release-notes`.

## Decision model modalities and platform support

### Decision model behavior on MLX

Version 0.40.4 adds MLX support on Apple silicon for the decision model family listed in the notes. For the other affected model listed there, the MLX runner now clips overlong decision states. [Affected decision models](sources/2026-10-ollama-ollama-release-notes.md#v0404)

Attribution: `2026-10-ollama-ollama-release-notes`.

### Audio input for decision models

Version 0.40.12 adds 2B decision models on Apple silicon with text and image input. Select the audio-capable variant to evaluate audio as well. [Decision variants and platform support](sources/2026-10-ollama-ollama-release-notes.md#d1-decision-models)

Attribution: `2026-10-ollama-ollama-release-notes`.

### Text and image decision models on ARM-based Macs

Version 0.40.15 adds a decision model family with 9B, 35B, and 27B vision variants on ARM-based Macs. All accept text, and the 35B and 27B variants also accept images. [Model tags and modalities](sources/2026-11-ollama-ollama-release-notes.md#autotrust-decision-models)

Attribution: `2026-11-ollama-ollama-release-notes`.
