# Serving, pipelines, and tools

Guidance is grouped by task. Item attributions identify the release context;
merged entries retain distinct behavior for the versions stated.

## Continuous batching

### Attention selection in batch generation

*5.9.0.*

`generate_batch()` restores the model's attention implementation and handles request offsets correctly.

### Continuous batching

*4.57.0.*

Load a causal language model with a paged attention backend, then pass one token-ID list per request to `model.generate_batch()`. The result maps request IDs to objects with `generated_tokens`. Continuous batching supports full and sliding-window attention and is available through `transformers serve`.

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

model = AutoModelForCausalLM.from_pretrained(
    checkpoint, dtype=torch.bfloat16, _attn_implementation="sdpa_paged",
    device_map="auto",
)
tokenizer = AutoTokenizer.from_pretrained(checkpoint, padding_side="left")
model.generation_config.max_new_tokens = 32
inputs = [tokenizer(prompt)["input_ids"] for prompt in prompts]
for result in model.generate_batch(inputs=inputs).values():
    print(tokenizer.decode(result.generated_tokens))
```

### Continuous batching attention backends

*2026-10-huggingface-transformers-release-notes.*

In 5.19.0, use `sdpa` or `flash_attention_2` directly for continuous batching. Their `paged|` aliases are deprecated, eager attention still uses `paged|eager`, and continuous batching supports XPU.

```python
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(checkpoint, attn_implementation="sdpa")
outputs = model.generate_batch(inputs=token_id_batches)
```

### Continuous batching for long sequences

*5.7.0.*

Continuous batching corrects KV-cache deduplication and memory estimation for sequences of 16K tokens and longer.

### Continuous batching in inference mode

*2026-11-huggingface-transformers-release-notes.*

In 5.24.0, continuous batching can run inside `torch.inference_mode()`.

### Continuous batching kernel

*5.4.0.*

Continuous batching can use the new `paged_attention` kernel.

### Continuous batching request order

*5.1.0.*

Continuous batching preserves the submission order of incoming requests.

### Continuous batching setup

*5.15.0.*

Continuous batching can switch to a Flash Attention backend automatically. Setting its configuration on `GenerationConfig` is deprecated. [Configuration deprecation, #47291](https://github.com/huggingface/transformers/pull/47291)

### CPU offloading for continuous batching

*5.7.0.*

Continuous batching can offload request state to CPU memory to free GPU capacity.

### OpenTelemetry removal in continuous batching

*5.9.0.*

Continuous batching drops its OpenTelemetry integration.

### Paged caches with mixed attention types

*2026-09-huggingface-transformers-release-notes.*

Continuous batching in 5.18.0 supports caching models whose layers use different attention types.

### Paged KV caches on CPU

*5.1.0.*

Paged KV cache support now extends to CPU.

### Per-request sampling in continuous batching

*5.7.0.*

Requests in the same continuous batch can use different sampling settings. The continuous-batching path also drops the stale warning about `num_return_sequences`.

### Tensor parallelism in continuous batching

*5.9.0.*

Continuous batching can run tensor-parallel models across devices.

## Serving endpoints and CLI

### Audio and video serving inputs

*5.6.0.*

The serving API now accepts audio and video inputs for checkpoints that support those modalities.

### Chat CLI generation settings

*4.52.1.*

Use `transformers chat` with the checkpoint as the first positional argument. Pass generation settings as additional `key=value` arguments interpreted through `GenerationConfig`.

```sh
transformers chat "$checkpoint" do_sample=False max_new_tokens=10
```

### CLI compatibility with the Hub client

*5.14.0.*

The `transformers` CLI works with `huggingface_hub` 1.22.

### CLI without serving dependencies

*5.13.0.*

The `transformers` CLI can run commands that do not need the optional `serve` extra without installing it.

### GGUF in the chat CLI

*2026-09-huggingface-transformers-release-notes.*

The serving path used by `transformers chat` can load GGUF models in 5.18.0.

### Legacy text completion endpoint

*5.6.0.*

`transformers serve` accepts legacy text completion requests at `POST /v1/completions`. Send the prompt in the `prompt` field.

### Local inference server

*4.54.0; release section: `transformers-serve`.*

Run `transformers serve` to start the local server split out of `transformers chat`. It supports text and vision-language inference and exposes `/v1/chat/completions`, `/v1/responses`, `/v1/audio/transcriptions`, and `/v1/models`.

### Model ownership in serving responses

*5.9.0.*

Read `owned_by` as a string on each model returned by `GET /v1/models`.

### Requests to a pinned server

*5.6.0.*

When the server is pinned to a model, a request naming a different model returns HTTP 400. Use the pinned model ID in the request.

### Serving CLI options

*5.6.0.*

`transformers serve` exposes `--compile` and `--model-timeout` for compilation and model timeout configuration.

### Serving response fields

*5.13.0.*

Serving preserves fields defined on Pydantic subclasses when serializing responses.

### Tool-call history in serving

*5.6.0.*

The server forwards `tool_calls` and `tool_call_id` from conversation history to the processor and uses `parse_response()` to parse generated tool calls.

## Pipeline behavior and inputs

### Assisted sampling across tokenizers

*4.50.0.*

A `text-generation` pipeline can sample with an assistant checkpoint that uses a different tokenizer from the main checkpoint. Pass the assistant checkpoint as `assistant_model` and enable sampling with `do_sample=True`.

```python
from transformers import pipeline

generate = pipeline(
    "text-generation", model=checkpoint, assistant_model=assistant_checkpoint
)
answer = generate("Alice and Bob", max_new_tokens=50, do_sample=True)
```

### Automatic pipeline precision

*4.53.0.*

Pipelines now default to automatic dtype selection when loading a checkpoint. Pass an explicit `torch_dtype` to request a fixed precision.

### Classification pipeline scoring

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, image, video, and audio classification pipelines honor the checkpoint's `problem_type`. Audio classification returns raw scores for regression, sigmoid scores for multi-label classification, and softmax scores otherwise.

### Empty processor options in multimodal pipelines

*5.16.0.*

Multimodal pipelines honor an explicit `processor_kwargs={}`. [Processor overrides, #48044](https://github.com/huggingface/transformers/pull/48044)

### Image classification from arrays and tensors

*5.13.0.*

The `image-classification` pipeline accepts NumPy arrays and tensors as image inputs.

### Image-text inference batches

*4.57.0.*

Image-text inference supports batches with more than one example.

### Image-text pipeline post-processing

*4.50.0.*

The `image-text-to-text` pipeline accepts keyword arguments for post-processing the generated output.

### Multimodal pipeline inputs and tensor returns

*2026-11-huggingface-transformers-release-notes.*

In 5.24.0, the any-to-any pipeline accepts media-only inputs, and multimodal pipelines accept string assistant prefills. When a multimodal pipeline returns tensors for a chat, `input_text` contains the input messages.

### Pipeline code revision pinning

*2026-10-huggingface-transformers-release-notes.*

In 5.22.0, `pipeline()` forwards `code_revision` to every loader it invokes. Set it to the desired remote-code revision when pinning a pipeline's code.

### Pipeline generation defaults

*5.16.0.*

`model.generation_config` takes precedence over pipeline defaults when both supply a generation setting. [Configuration precedence, #47953](https://github.com/huggingface/transformers/pull/47953)

### Pipeline task changes

*5.3.0.*

The pipeline cleanup affects `question-answering`, `visual-question-answering`, and `image-to-image`. Review calls using those task IDs when upgrading to 5.3 and migrate affected calls to the updated task or replacement pipeline.

### Single-token decision scoring

*2026-11-huggingface-transformers-release-notes; release section: `jev`.*

In 5.23.0, use the experimental `pipeline("decision", model=checkpoint)` or the checkpoint model's `decide()` method to score single-token labels at the final prompt token. For the new decision head, the checkpoint includes `head.safetensors` and `judge_config.json`.

### Speech pipeline word timestamps

*4.54.0.*

The affected speech-recognition pipeline now interprets each timestamp token as the end of the associated token when computing word-level timestamps.

### Speech recognition pipeline arguments

*5.1.0.*

`num_frames` has been removed from the automatic speech recognition pipeline.

### Stop sequences in the image-to-text generation pipeline

*github-releases.*

The `image-text-to-text` pipeline handles `stop_sequence` correctly in 5.15.0. [Pipeline stop handling, #47032](https://github.com/huggingface/transformers/pull/47032)

## Tool schemas and response parsing

### Chat response parsing

*5.15.0.*

Serving uses one parser for tool calls, reasoning, and content in both streamed and complete responses. Inline tool-call arguments are typed according to the called tool's JSON Schema. [Argument types, #47529](https://github.com/huggingface/transformers/pull/47529)

### Integer tool arguments in parsed responses

*2026-10-huggingface-transformers-release-notes.*

In 5.20.0, `parse_response()` accepts whole-number floats such as `3.0` for tool arguments declared as integers.

### Python-style tool-call parsing

*2026-11-huggingface-transformers-release-notes.*

In 5.24.0, response parsing supports the `python-call-list` content parser. The `unquoted_keys` parser also handles bare keys with surrounding whitespace.

### Response parsing transformations

*5.16.0.*

Response parsing supports path transforms and joining repeated values. [Parser changes, #47648](https://github.com/huggingface/transformers/pull/47648)

### Response schemas, templates, and processor parsing

*5.15.0.*

The old `response_schema` is deprecated. Serving supports `response_template` for response parsing. [Schema deprecation, #47320](https://github.com/huggingface/transformers/pull/47320) [Serving templates, #47626](https://github.com/huggingface/transformers/pull/47626)

*5.5.0.*

Processors expose `parse_response()` for parsing generated responses with a response schema. The response parsing spec again supports regular-expression substitutions.

*5.3.0.*

`response_schema` survives saving and reloading.

### Streaming chat response parsing

*5.13.0.*

Chat parsing can operate incrementally as a generated response streams in.

### Tool JSON schemas for methods, choices, and annotations

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, `get_json_schema()` supports `Enum` annotations and raises on unsupported custom classes. In 5.24.0, it also accepts argument types in parentheses in docstrings.

*2026-09-huggingface-transformers-release-notes.*

In 5.18.0, `get_json_schema()` retains item types and enum values in unions involving `list`, `dict`, and `Literal`. Bare `list` and `tuple` annotations map to arrays, and bare `dict` maps to an object.

*github-releases.*

In 5.14.0, `get_json_schema()` can process docstring choices with non-string values, such as numbers. [Schema generation, #47072](https://github.com/huggingface/transformers/pull/47072)

*5.2.0.*

`get_json_schema()` accepts instance methods, static methods, and class methods for tool definitions.
