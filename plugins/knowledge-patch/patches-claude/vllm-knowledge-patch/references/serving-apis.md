# Serving APIs, Operations, and Security

Load the sections relevant to the task. Batch attributions identify the
scope of each claim, including defaults and interfaces that change over time.

## Server entry points, configuration, and transports

### API worker selection

**Source: 2026-10-vllm-release-notes.**

With `--api-server-count` greater than 1, each connection goes to the least-loaded API worker. [#60723](https://github.com/vllm-project/vllm/pull/60723)

### Chat v2 compatibility

**Source: 0.27.0.**

The server accepts requests from clients using the Chat v2 API schema. [#47189](https://github.com/vllm-project/vllm/pull/47189)

### Compatibility render routes

**Source: 2026-09-vllm-release-notes.**

Use `/v1/messages/render` for Messages requests or `/cohere/v2/chat/render` for Chat v2 requests when rendering prompts separately from inference. [#45803](https://github.com/vllm-project/vllm/pull/45803), [#53219](https://github.com/vllm-project/vllm/pull/53219)

### Frontend process count and configuration

**Source: 0.15-0.18.**

In 0.15, the server can choose `api_server_count` based on data-parallel size. Version 0.16 accepts nested configuration in YAML and adds `--disable-access-log-for-endpoints` to suppress access logs for selected routes.

### GPU-less rendering

**Source: 0.15-0.18.**

In 0.18, run `vllm launch render "$MODEL"` to serve prompt and multimodal preprocessing on a host without a GPU. The rendering service can be deployed separately from GPU inference.

### Generation and derender request fields

**Source: 0.28.0.**

`/inference/v1/generate` accepts `content_parts`. The `model` field is optional on all `/derender` request types. [#51478](https://github.com/vllm-project/vllm/pull/51478), [#51463](https://github.com/vllm-project/vllm/pull/51463)

### Incremental input and Realtime sessions

**Source: 0.15-0.18.**

In 0.15, engines accept an async generator yielding `StreamingInput` objects so callers can supply input incrementally within one session. Version 0.16 adds a WebSocket Realtime API for streaming audio with supported models.

### Legacy API server entry point

**Source: 0.25.0.**

The legacy `api_server.py` has moved to the examples directory. [#46783](https://github.com/vllm-project/vllm/pull/46783)

### Render token offsets

**Source: 0.25.0.**

Render endpoints expose token offsets for aligning rendered tokens with their input. [#44226](https://github.com/vllm-project/vllm/pull/44226)

### Response and tokenizer APIs

**Source: 0.7-0.10.**

Version 0.10 introduces the Responses API and a tokenizer-info endpoint that reports tokenizer and chat-template information. Required tool calls support schemas with `$defs`.

### Responses retrieval and cancellation

**Source: engine-and-openai-server.**

Use `/v1/responses/{response_id}` to retrieve a response and `/v1/responses/{response_id}/cancel` to cancel it.

### Serving endpoint plugins

**Source: 0.23-0.26.**

Extensions can add server routes through the endpoint plugin framework. [#47454](https://github.com/vllm-project/vllm/pull/47454)

### Serving module deprecation

**Source: 2026-09-vllm-release-notes.**

Replace `python -m vllm.entrypoints.openai.api_server` in launch scripts with `vllm serve "$MODEL"`. [#52131](https://github.com/vllm-project/vllm/pull/52131)

### Structured decision endpoint

**Source: 2026-10-vllm-release-notes.**

`POST /v1/systemone` is enabled by default. It handles `choice`, `noul`, and `score` questions over structured state. [#59299](https://github.com/vllm-project/vllm/pull/59299), [#60677](https://github.com/vllm-project/vllm/pull/60677), [#60696](https://github.com/vllm-project/vllm/pull/60696)

### gRPC deployment scope

**Source: 0.25.0.**

The gRPC serving interface is documented for private use. [#45903](https://github.com/vllm-project/vllm/pull/45903)

### gRPC from the serve command

**Source: 0.15-0.18.**

In 0.18, run `vllm serve "$MODEL" --grpc` to select gRPC serving through the standard CLI.

### gRPC serving

**Source: 0.11-0.14.**

Version 0.14 adds a gRPC server entrypoint for clients that use a binary protocol over HTTP/2.

## Generation, sampling, and streaming

### Batched chat completions

**Source: 0.19-0.22.**

Version 0.19 adds `/v1/chat/completions/batch` for sending multiple chat completions in one request.

### Chat completion request and response fields

**Source: 0.19-0.22.**

Version 0.21 accepts `prompt_embeds` as a message content part and can return rendered prompt text. Responses from the compatibility API also expose `system_fingerprint`.

### Chat response fields

**Source: 0.24.0.**

Chat responses omit `tool_calls` when the list is empty. Multimodal prompt token counts are reported in `usage.prompt_tokens_details`. [#44105](https://github.com/vllm-project/vllm/pull/44105), [#45458](https://github.com/vllm-project/vllm/pull/45458)

### Completion and chat request compatibility

**Source: engine-and-openai-server.**

Omit `suffix` from `/v1/completions` requests and `image_url.detail` from `/v1/chat/completions` requests. Chat Completions ignores the `user` field.

### Deterministic decode replay

**Source: 2026-09-vllm-release-notes.**

Use `trace_decode_token_ids` to replay a recorded decode token sequence deterministically. [#46701](https://github.com/vllm-project/vllm/pull/46701)

### Direct generation responses

**Source: 2026-10-vllm-release-notes.**

`/inference/v1/generate` accepts `{"output_mode":"text"}`, can return `stop_reason`, and uses integer token IDs for logprobs. [#58588](https://github.com/vllm-project/vllm/pull/58588), [#60251](https://github.com/vllm-project/vllm/pull/60251), [#58181](https://github.com/vllm-project/vllm/pull/58181)

### Excluding words in Completions

**Source: 0.23-0.26.**

Version 0.26 accepts `bad_words` on `POST /v1/completions`. For example, send `{"model":"my-model","prompt":"Describe the view.","max_tokens":32,"bad_words":["beautiful"]}`. [#46793](https://github.com/vllm-project/vllm/pull/46793)

### Generation-config output token defaults

**Source: 0.15-0.18.**

From 0.17, `max_tokens` from `generation_config` supplies the default when a request omits its token limit. A request can override it, subject to the model's length limits.

### Inference route request and response behavior

**Source: 2026-09-vllm-release-notes.**

On the Python frontend, `/inference/v1/generate` accepts `kv_transfer_params` for disaggregated serving and forwards `cache_salt` for prompts supplied as `content_parts`. It returns all choices when given `{"n":2}`. [#42644](https://github.com/vllm-project/vllm/pull/42644), [#54315](https://github.com/vllm-project/vllm/pull/54315), [#52399](https://github.com/vllm-project/vllm/pull/52399)

### Logprob controls

**Source: 0.11-0.14.**

In 0.11, a Completions request can ask for full-vocabulary logprobs with `{"logprobs": -1}`. Version 0.12 moves flat logprob output control from an environment variable to `SamplingParams`.

### Logprobs for selected token IDs

**Source: 0.23-0.26.**

The Python serving frontend exposes `logprob_token_ids` on its compatibility endpoints so clients can request log probabilities for specific token IDs. [0.26 API and frontend](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#api--frontend)

### Messages API behavior

**Source: 0.28.0.**

Client-caused errors on `/v1/messages` return 4xx responses. The route preserves `disable_parallel_tool_use` and applies limits to stop sequences. [#52246](https://github.com/vllm-project/vllm/pull/52246), [#52021](https://github.com/vllm-project/vllm/pull/52021), [#51997](https://github.com/vllm-project/vllm/pull/51997)

### Messages API cache behavior

**Source: 0.24.0.**

`/v1/messages` reports cache usage. System messages placed mid-conversation retain their position, allowing earlier turns to remain eligible for prefix-cache reuse. [#40912](https://github.com/vllm-project/vllm/pull/40912), [#46025](https://github.com/vllm-project/vllm/pull/46025), [#44602](https://github.com/vllm-project/vllm/pull/44602)

### Messages cache creation counts

**Source: 0.23-0.26.**

Messages responses populate `num_cache_creation_tokens` to report newly cached tokens. [0.26 API and frontend](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#api--frontend)

### Messages sampling extensions and stop reasons

**Source: 2026-09-vllm-release-notes.**

The compatibility handlers forward `vllm_xargs` to sampling parameters. A Messages response can report `{"stop_reason":"stop_sequence"}`. [#53308](https://github.com/vllm-project/vllm/pull/53308), [#45807](https://github.com/vllm-project/vllm/pull/45807)

### Offline chat priority

**Source: 2026-10-vllm-release-notes.**

`LLM.chat()` now accepts the `priority` keyword. [#57243](https://github.com/vllm-project/vllm/pull/57243)

### Output cap and prompt budgeting

**Source: 2026-10-vllm-release-notes.**

`max_tokens` caps generated tokens. Prompt admission budgets the prompt independently of the requested output cap. [#57035](https://github.com/vllm-project/vllm/pull/57035)

### Per-request streaming interval

**Source: 0.27.0.**

Set `SamplingParams(stream_interval=4)` to control how often a streaming request emits output. [#49754](https://github.com/vllm-project/vllm/pull/49754)

### Priority header precedence

**Source: openai-compatible-server.**

`X-Vllm-Priority` accepts an integer and overrides the JSON `priority` field on Completions, Chat Completions, and Responses requests. Nonzero priorities require priority scheduling on the server.

```python
completion = client.chat.completions.create(
    model="your-served-model",
    messages=[{"role": "user", "content": "Hello!"}],
    extra_headers={"X-Vllm-Priority": "-10"},
)
```

### Prompt logprob token IDs

**Source: 2026-10-vllm-release-notes.**

Supply `SamplingParams.prompt_logprob_token_ids` per row. [#56984](https://github.com/vllm-project/vllm/pull/56984)

### Prompt truncation side

**Source: 0.22.0.**

The compatibility API can now choose whether prompt truncation discards tokens from the beginning or end of the prompt. [#43260](https://github.com/vllm-project/vllm/pull/43260)

### Request priority and session IDs

**Source: 0.28.0.**

The server can read request priority from an HTTP header and pass a session ID through to the engine request. [#51089](https://github.com/vllm-project/vllm/pull/51089), [#48048](https://github.com/vllm-project/vllm/pull/48048)

### Responses API sampling options

**Source: 2026-10-vllm-release-notes.**

Responses requests now accept `min_p` and `stop_token_ids`. [#48084](https://github.com/vllm-project/vllm/pull/48084), [#56592](https://github.com/vllm-project/vllm/pull/56592)

### Responses request and streaming options

**Source: 0.15-0.18.**

Version 0.15 accepts `prompt_cache_key`, supports partial message generation, and exposes `include_stop_str_in_output`, while 0.16 adds sampling controls and returned token IDs. Version 0.17 supports structured outputs and streaming reasoning parts, and 0.18 adds streamed tool and function calls.

### Streaming response behavior

**Source: 2026-09-vllm-release-notes.**

Idle SSE streams can emit keep-alive comments, so clients should skip those lines when reading events. Streamed Completions with `{"echo":true}` now report offsets that account for the echoed prompt, and batched Chat Completions honor `echo`. [#51034](https://github.com/vllm-project/vllm/pull/51034), [#47815](https://github.com/vllm-project/vllm/pull/47815), [#52529](https://github.com/vllm-project/vllm/pull/52529)

### Token reporting for generation

**Source: 0.7-0.10.**

In 0.8, set `"return_tokens_as_token_id": true` in a request to return token IDs in logprob output. In 0.10, a logprobs mode lets rollout clients select which processing stage supplies log probabilities.

### Training loss masks

**Source: 0.25.0.**

Set `"return_loss_mask": true` to request a loss mask when generating training data. [#46846](https://github.com/vllm-project/vllm/pull/46846)

### Watermarking request default

**Source: 2026-10-vllm-release-notes.**

With engine-level watermarking configured, omitting the request's watermarking field enables it. Pass `false` to opt out. [#56801](https://github.com/vllm-project/vllm/pull/56801)

## Tools, reasoning, and structured outputs

### Checkpoint-provided tool and reasoning parsers

**Source: 2026-10-vllm-release-notes.**

Both frontends support the `hf` parser, which reads the checkpoint's `response_template`. Tool parser compatibility is checked at server startup. [#58604](https://github.com/vllm-project/vllm/pull/58604), [#58602](https://github.com/vllm-project/vllm/pull/58602), [#59005](https://github.com/vllm-project/vllm/pull/59005), [#59749](https://github.com/vllm-project/vllm/pull/59749)

```sh
vllm serve "$MODEL" --tool-call-parser hf --reasoning-parser hf
```

### Default chat template arguments

**Source: 0.11-0.14.**

Version 0.14 lets the server supply default chat-template kwargs. For a template with an `enable_thinking` switch, run `vllm serve "$MODEL" --default-chat-template-kwargs '{"enable_thinking":false}'`.

### Harmony end-of-stream parsing

**Source: releases-part-001.**

Version 0.25 flushes pending Harmony parser output at the end of the sequence and can return raw output when parsing ends in a nonterminal state. [#46437](https://github.com/vllm-project/vllm/pull/46437), [#47062](https://github.com/vllm-project/vllm/pull/47062), [#47379](https://github.com/vllm-project/vllm/pull/47379)

### Harmony strict tool calling

**Source: 0.27.0.**

The Harmony format supports strict function schemas and constrained decoding. [#45560](https://github.com/vllm-project/vllm/pull/45560)

### Messages API structured output and system messages

**Source: 0.23.0.**

The Messages API supports structured output and effort controls. It also accepts system instructions in the `messages` array, for example `{"role":"system","content":"Answer briefly."}`. [#42396](https://github.com/vllm-project/vllm/pull/42396), [#44283](https://github.com/vllm-project/vllm/pull/44283)

### Messages thinking and token counting

**Source: 0.15-0.18.**

Version 0.17 supports thinking blocks, the `count_tokens` API, and `tool_choice=none` on the Messages API. Version 0.18 also accepts redacted thinking blocks.

### Parallel tool calls

**Source: 0.11-0.14.**

In 0.12, tool calling honors `{"parallel_tool_calls": false}` so callers can restrict a response to at most one tool call.

### Reasoning output control on the Python frontend

**Source: 0.26.0.**

For models outside the Harmony format, include `{"include_reasoning": false}` in a supported compatibility request to omit reasoning from the response. [#44301](https://github.com/vllm-project/vllm/pull/44301)

### Responses API reasoning events

**Source: 2026-10-vllm-release-notes.**

Update streaming handlers from `response.reasoning_part.added` and `response.reasoning_part.done` to `response.content_part.added` and `response.content_part.done`. Reasoning parts carry `part.type == "reasoning_text"`. [#59652](https://github.com/vllm-project/vllm/pull/59652)

### Responses conversation state

**Source: 0.11-0.14.**

Version 0.12 supports multi-turn Responses requests outside the Harmony format and parses reasoning items supplied as input. Version 0.14 supports streaming MCP tool events in the Responses API.

### Responses tool choice and chat templates

**Source: 0.19-0.22.**

Version 0.21 supports streaming tool calls with required or explicitly named tool choice and accepts resubmitted output items with missing fields. Version 0.22 accepts per-request template overrides such as `{"chat_template_kwargs":{"enable_thinking":false}}` for templates with that switch.

### Responses tool namespaces

**Source: 0.25.0.**

The Responses API accepts namespace tools so a client can group related functions under a namespace. [#47024](https://github.com/vllm-project/vllm/pull/47024)

### Streaming tool and reasoning parsers

**Source: 0.24.0.**

Chat serving now uses the unified tool and reasoning parser, and the new Streaming Parser Engine handles incremental parsing for supported models. Rust tool parsers are also accessible from Python through a bridge. [#45548](https://github.com/vllm-project/vllm/pull/45548), [#45413](https://github.com/vllm-project/vllm/pull/45413), [#44624](https://github.com/vllm-project/vllm/pull/44624)

### Strict function calling

**Source: 0.24.0.**

Chat Completions and Responses support strict function schemas. In Chat Completions set `"strict": true` inside `tools[].function`. In Responses set it on the function tool object in `tools[]`. [#45003](https://github.com/vllm-project/vllm/pull/45003), [#45396](https://github.com/vllm-project/vllm/pull/45396)

### Structured output termination and schema checks

**Source: 2026-09-vllm-release-notes.**

A terminal grammar can end generation before `min_tokens` is reached. The server rejects unsupported schema combinations of string patterns and length constraints. [#54218](https://github.com/vllm-project/vllm/pull/54218), [#49996](https://github.com/vllm-project/vllm/pull/49996)

### Structured outputs and required tool streaming

**Source: 2026-10-vllm-release-notes.**

`tool_choice="required"` supports streaming, and XGrammar supports the JSON Schema `propertyNames` keyword. Schemas nested more than 64 levels return HTTP 400. [#60354](https://github.com/vllm-project/vllm/pull/60354), [#57594](https://github.com/vllm-project/vllm/pull/57594), [#60036](https://github.com/vllm-project/vllm/pull/60036)

### Structured outputs with beam search

**Source: 0.24.0.**

Beam-search generation can use structured-output constraints. [#35022](https://github.com/vllm-project/vllm/pull/35022)

### Structured-output failure handling

**Source: 0.23-0.26.**

Version 0.25 rejects degenerate `structured_outputs` requests, and 0.26 handles grammar compilation failures while keeping the engine running. [#45346](https://github.com/vllm-project/vllm/pull/45346), [#47312](https://github.com/vllm-project/vllm/pull/47312)

### Unified reasoning and tool parsing

**Source: 0.23.0.**

`Parser.parse()` provides a single interface for extracting both reasoning and tool calls. The Responses API now uses that interface. [#44267](https://github.com/vllm-project/vllm/pull/44267), [#42977](https://github.com/vllm-project/vllm/pull/42977)

### V1 structured outputs

**Source: 0.7-0.10.**

Version 0.9 allows structured outputs with speculative decoding and adds support for `"tool_choice": "required"` with XGrammar and structural tags with Guidance. It also deprecates `--enable-reasoning`.

## Pooling, scoring, and speech APIs

### Batch transcription and beam search

**Source: 0.15-0.18.**

Version 0.15 adds `avg_logprob` and `compression_ratio` to `verbose_json` segments, 0.16 accepts transcription and translation through `run_batch`, and 0.17 adds automatic transcription language detection on supported models. Version 0.18 adds beam search for encoder–decoder speech recognition both offline and through the transcription API.

### Embedding response format

**Source: 0.11-0.14.**

Version 0.13 supports binary embeddings with `{"encoding_format": "bytes_only"}` and permits multiple images or audio inputs in one embedding request.

### Embeddings from messages

**Source: 0.24.0.**

`POST /v1/embeddings` can embed a conversation supplied as `messages` and accepts `chat_template_kwargs` when rendering it. For example, send `{"model":"my-embedding-model","messages":[{"role":"user","content":"Find related documents."}],"chat_template_kwargs":{}}`. [#45173](https://github.com/vllm-project/vllm/pull/45173)

### Pooling padding and truncation

**Source: 2026-09-vllm-release-notes.**

Pooling requests can set padding. The server truncates prompts before padding and truncates parallel arrays alongside the prompt. [#51157](https://github.com/vllm-project/vllm/pull/51157), [#54364](https://github.com/vllm-project/vllm/pull/54364), [#54407](https://github.com/vllm-project/vllm/pull/54407), [#54509](https://github.com/vllm-project/vllm/pull/54509)

### Scoring and embedding truncation

**Source: 0.7-0.10.**

Version 0.8 makes `/score` available for embedding models. Version 0.9 adds embedding truncation control, and 0.10 adds `tokenization_kwargs` for configuring embedding truncation.

### Scoring request inputs

**Source: 0.15-0.18.**

In 0.15, `/score` accepts `data_1` with `data_2` or `queries` with `documents`. Version 0.16 standardizes the pooling scoring schema and returns a result for each document in a multi-document request.

### Speech response formats and timestamps

**Source: 0.27.0.**

On the supported speaker-diarization path, request `response_format=diarized_json` to receive speaker-labeled transcription. Speech-to-text chunk timestamps are now cumulative across the original audio. [#48543](https://github.com/vllm-project/vllm/pull/48543), [#41131](https://github.com/vllm-project/vllm/pull/41131)

### Transcription and translation timestamps

**Source: 0.11-0.14.**

Version 0.12 adds timestamp support to speech transcription and translation responses. Request `{"response_format": "verbose_json"}` for the detailed response format.

## Request validation and access controls

### API-key authorization for v2 routes

**Source: 0.19-0.22.**

Version 0.22 applies API-key authorization to `/v2` endpoints. Clients of a server configured with an API key must authenticate on those routes.

### API-key coverage

**Source: 0.28.0.**

`--api-key` protects a subset of server endpoints. Enforce authentication at ingress when the deployment requires it for every route. [#51999](https://github.com/vllm-project/vllm/pull/51999)

### Audio and regex request limits

**Source: 0.24.0.**

Speech-to-text checks audio upload size before loading the full upload into memory, and Chat Completions limits decoded audio duration. Structured-output regex compilation has a timeout. [#45510](https://github.com/vllm-project/vllm/pull/45510), [#45908](https://github.com/vllm-project/vllm/pull/45908), [#45118](https://github.com/vllm-project/vllm/pull/45118)

### Browser origins

**Source: 2026-10-vllm-release-notes.**

CORS defaults to an empty origin allowlist in both frontends. Configure `--allowed-origins` for browser clients on a separate origin. [#61009](https://github.com/vllm-project/vllm/pull/61009)

```sh
vllm serve "$MODEL" --allowed-origins '["https://app.example.com"]'
```

### Chat template validation

**Source: 2026-10-vllm-release-notes.**

Chat templates undergo static validation and render under `VLLM_CHAT_TEMPLATE_RENDER_TIMEOUT`. Responses requests reject a user-supplied `chat_template` inside `chat_template_kwargs`, and the Rust frontend caps template execution. [#50300](https://github.com/vllm-project/vllm/pull/50300)

### Completion prompt-list limit

**Source: 0.26.0.**

The Completions API now bounds the number of prompts in a single request. Split larger lists across requests. [#47845](https://github.com/vllm-project/vllm/pull/47845)

### Derender request bounds

**Source: 0.26.0.**

Derender endpoints validate resource bounds and reject requests that exceed them. [#47260](https://github.com/vllm-project/vllm/pull/47260)

### JSON bodies and cache salts

**Source: 0.28.0.**

Endpoints that expect a JSON object return HTTP 400 for non-object bodies. If a request supplies `cache_salt`, its value must be nonempty. [#51654](https://github.com/vllm-project/vllm/pull/51654), [#52528](https://github.com/vllm-project/vllm/pull/52528), [#50816](https://github.com/vllm-project/vllm/pull/50816)

### Multimodal media validation

**Source: 2026-10-vllm-release-notes.**

Untrusted image inputs are restricted to allowlisted raster formats, which excludes EPS/PostScript and WMF. Shared-memory multimodal cache handles are signed and invalid handles are rejected. [#60022](https://github.com/vllm-project/vllm/pull/60022), [#59357](https://github.com/vllm-project/vllm/pull/59357)

### Request errors

**Source: 0.27.0.**

Request error handling uses a `VLLMError` hierarchy. Non-numeric logprob inputs return HTTP 400. [#49665](https://github.com/vllm-project/vllm/pull/49665), [#49144](https://github.com/vllm-project/vllm/pull/49144)

### Request size and token validation

**Source: 2026-09-vllm-release-notes.**

Keep `cache_salt` at 1024 characters or fewer and supply only in-vocabulary `stop_token_ids`. The server rejects oversized media before completing the download and applies `VLLM_MAX_AUDIO_CLIP_FILESIZE_MB` on all audio paths. [#54353](https://github.com/vllm-project/vllm/pull/54353), [#54196](https://github.com/vllm-project/vllm/pull/54196), [#51896](https://github.com/vllm-project/vllm/pull/51896), [#53561](https://github.com/vllm-project/vllm/pull/53561)

### Request validation

**Source: 0.24.0.**

Send only one input form per `/v2/embed` request, keep rerank `top_n` non-negative, and request a supported dimension for Matryoshka embeddings. Non-finite `temperature` and `repetition_penalty` values fail validation. [#45640](https://github.com/vllm-project/vllm/pull/45640), [#46119](https://github.com/vllm-project/vllm/pull/46119), [#46313](https://github.com/vllm-project/vllm/pull/46313), [#45116](https://github.com/vllm-project/vllm/pull/45116)

### Serving validation

**Source: 0.23.0.**

The server rejects out-of-vocabulary token IDs on the logprob path and invalid `thinking_token_budget` values. Several `ParallelConfig` integer settings now reject zero and negative values, and the scheduler rejects out-of-range `max_num_scheduled_tokens`. [#44042](https://github.com/vllm-project/vllm/pull/44042), [#43402](https://github.com/vllm-project/vllm/pull/43402), [#44057](https://github.com/vllm-project/vllm/pull/44057), [#43794](https://github.com/vllm-project/vllm/pull/43794), [#44207](https://github.com/vllm-project/vllm/pull/44207)

### Serving validation controls

**Source: 0.19-0.22.**

Version 0.19 adds a server-side sequence limit, for example `VLLM_MAX_N_SEQUENCES=4`. Version 0.21 adds `VLLM_SKIP_MODEL_NAME_VALIDATION` to bypass model-name validation.

### Startup validation

**Source: 2026-10-vllm-release-notes.**

Startup rejects incompatible `--prefix-match-unit` settings, `max_num_scheduled_tokens=0`, negative `--device-ids`, and HiSparse combined with `cudagraph_mode=FULL`. [#58021](https://github.com/vllm-project/vllm/pull/58021), [#60714](https://github.com/vllm-project/vllm/pull/60714), [#49053](https://github.com/vllm-project/vllm/pull/49053), [#59688](https://github.com/vllm-project/vllm/pull/59688)

### Structured output termination and validation

**Source: 0.28.0.**

With XGrammar, request stop tokens are masked until the grammar terminates. The server rejects NUL bytes in `structured_outputs.regex` and treats negative token IDs as out of vocabulary. [#49227](https://github.com/vllm-project/vllm/pull/49227), [#50595](https://github.com/vllm-project/vllm/pull/50595), [#51796](https://github.com/vllm-project/vllm/pull/51796), [#51795](https://github.com/vllm-project/vllm/pull/51795)

### Unprocessable image URLs

**Source: 0.25.0.**

Image URLs that the server cannot process now return HTTP 422. [#47165](https://github.com/vllm-project/vllm/pull/47165)

## Rust frontend capabilities

### Native Rust benchmark CLI

**Source: 0.23-0.26.**

The Rust frontend release includes the native `vllm-bench` port. [0.26 API and frontend](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#api--frontend)

### Rust benchmark delegation

**Source: 0.27.0.**

`vllm bench serve` can opt in to delegating to the native Rust benchmark implementation, which is integrated into the main CLI. [#48930](https://github.com/vllm-project/vllm/pull/48930), [#50081](https://github.com/vllm-project/vllm/pull/50081)

### Rust chat continuation

**Source: 0.23-0.26.**

The Rust frontend honors `"continue_final_message": true` to continue the last message in a chat request. [#47844](https://github.com/vllm-project/vllm/pull/47844)

### Rust frontend TLS

**Source: 0.25.0.**

The Rust frontend supports static HTTPS and mutual TLS for HTTP and gRPC. Its TLS implementation uses `native-tls` and OpenSSL. [#45890](https://github.com/vllm-project/vllm/pull/45890), [#46696](https://github.com/vllm-project/vllm/pull/46696)

### Rust frontend access controls

**Source: 0.24.0.**

The Rust frontend supports API-key authentication and CORS. [#44321](https://github.com/vllm-project/vllm/pull/44321), [#45753](https://github.com/vllm-project/vllm/pull/45753)

### Rust frontend and data-parallel routing

**Source: 0.19-0.22.**

Version 0.22 introduces an experimental Rust frontend and a supervisor for data-parallel serving. The frontend build uses `setuptools-rust`, and the server forwards the `X-data-parallel-rank` request header.

### Rust frontend controls

**Source: 2026-10-vllm-release-notes.**

The Rust frontend accepts `--grpc-port`, `--stream-interval`, and request-level `logprob_token_ids`. `vllm-proto` 0.5.0 exposes `Control.Shutdown`. [#59659](https://github.com/vllm-project/vllm/pull/59659), [#60589](https://github.com/vllm-project/vllm/pull/60589), [#59549](https://github.com/vllm-project/vllm/pull/59549), [#59316](https://github.com/vllm-project/vllm/pull/59316)

### Rust frontend endpoints

**Source: 0.23.0.**

The Rust frontend gains streaming generation, dynamic LoRA management, and the `/version` and `/server_info` endpoints. It exposes a router extension hook and aggregates sleep-state queries and prefix-cache resets across data-parallel engines. [#43779](https://github.com/vllm-project/vllm/pull/43779), [#43778](https://github.com/vllm-project/vllm/pull/43778), [#43854](https://github.com/vllm-project/vllm/pull/43854), [#43942](https://github.com/vllm-project/vllm/pull/43942), [#43774](https://github.com/vllm-project/vllm/pull/43774), [#43429](https://github.com/vllm-project/vllm/pull/43429)

### Rust frontend gRPC audio, video, and LoRA

**Source: 2026-09-vllm-release-notes.**

The Rust frontend accepts audio and video inputs over gRPC and exposes LoRA lifecycle controls on the same transport. [#53760](https://github.com/vllm-project/vllm/pull/53760), [#52840](https://github.com/vllm-project/vllm/pull/52840), [#52031](https://github.com/vllm-project/vllm/pull/52031), [#53756](https://github.com/vllm-project/vllm/pull/53756)

### Rust frontend generation controls

**Source: 2026-09-vllm-release-notes.**

The Rust frontend honors `--generation-config vllm` to use the server's generation defaults and accepts a request limit such as `{"truncate_prompt_tokens":2048}`. [#53044](https://github.com/vllm-project/vllm/pull/53044), [#48584](https://github.com/vllm-project/vllm/pull/48584)

### Rust frontend language-only mode

**Source: 0.23.0.**

On the Rust frontend, `--language-model-only` skips the multimodal processor. [#44500](https://github.com/vllm-project/vllm/pull/44500)

### Rust frontend request controls

**Source: 0.23.0.**

Start the Rust frontend with `--enable-request-id-headers` to enable request ID headers. Set `"include_reasoning": false` in a request to suppress reasoning output. [#43883](https://github.com/vllm-project/vllm/pull/43883), [#44391](https://github.com/vllm-project/vllm/pull/44391)

**Source: 0.24.0.**

The Rust frontend honors `"thinking_token_budget": 128` to cap thinking tokens and `"parallel_tool_calls": false` to limit a response to one tool call. It can also report usage continuously during streaming. [#46137](https://github.com/vllm-project/vllm/pull/46137), [#44760](https://github.com/vllm-project/vllm/pull/44760), [#43965](https://github.com/vllm-project/vllm/pull/43965)

### Rust frontend routes

**Source: 0.24.0.**

The Rust frontend exposes `/tokenize` and `/detokenize` plus the engine controls `/pause`, `/resume`, `/is_paused`, `/abort_requests`, and `/get_world_size`. `/v1/models` now includes model metadata. [#44222](https://github.com/vllm-project/vllm/pull/44222), [#44499](https://github.com/vllm-project/vllm/pull/44499), [#44382](https://github.com/vllm-project/vllm/pull/44382), [#44801](https://github.com/vllm-project/vllm/pull/44801), [#45950](https://github.com/vllm-project/vllm/pull/45950)

### Rust frontend serving controls

**Source: 0.25.0.**

The Rust frontend can run the data-parallel supervisor and exposes routes for controlling the profiler. It accepts the `repetition_detection` sampling parameter. [#47076](https://github.com/vllm-project/vllm/pull/47076), [#46306](https://github.com/vllm-project/vllm/pull/46306), [#46684](https://github.com/vllm-project/vllm/pull/46684)

### Rust gRPC capabilities

**Source: 0.28.0.**

The Rust frontend supports image inputs over gRPC and exposes reinforcement-learning lifecycle controls. Clients can route to an explicit data-parallel rank, and the protobuf schemas are published to Buf. [#50368](https://github.com/vllm-project/vllm/pull/50368), [#51316](https://github.com/vllm-project/vllm/pull/51316), [#51178](https://github.com/vllm-project/vllm/pull/51178), [#51276](https://github.com/vllm-project/vllm/pull/51276)

### Rust gRPC control plane

**Source: 0.27.0.**

The Rust frontend exposes engine-aware health reporting and abort control over gRPC. Clients can discover servers, models, and KV event sources through that interface. [#48992](https://github.com/vllm-project/vllm/pull/48992), [#49255](https://github.com/vllm-project/vllm/pull/49255), [#49491](https://github.com/vllm-project/vllm/pull/49491), [#50033](https://github.com/vllm-project/vllm/pull/50033)

### Rust multimodal inputs

**Source: 0.23-0.26.**

The Rust frontend accepts audio and video inputs on supported multimodal models. [#47959](https://github.com/vllm-project/vllm/pull/47959), [0.26 API and frontend](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#api--frontend)

### Rust multimodal limits

**Source: 0.27.0.**

The Rust frontend honors per-modality input limits set at launch, for example `vllm serve "$MODEL" --limit-mm-per-prompt '{"image":2}'`. [#49604](https://github.com/vllm-project/vllm/pull/49604)

### Rust standalone renderer

**Source: 0.28.0.**

The Rust frontend can run as a standalone renderer for deployments that separate prompt rendering from inference. [#50289](https://github.com/vllm-project/vllm/pull/50289)

### Rust tool parser migration

**Source: 2026-10-vllm-release-notes.**

`qwen3_xml` now aliases `qwen3_coder` for XML. Select `--tool-call-parser qwen3_json` for the JSON format. [#60136](https://github.com/vllm-project/vllm/pull/60136)

### Rust tools from developer messages

**Source: 0.28.0.**

The Rust frontend can take dynamic tool definitions from developer messages. [#51144](https://github.com/vllm-project/vllm/pull/51144)

## Operations, metrics, and benchmarks

### Cache and parser observability

**Source: 0.24.0.**

`vllm:cache_config_info` reports group-aware KV cache capacity, and `vllm:tool_call_parser_invocations_total` counts tool-parser calls. KV event consumers can receive map-encoded events. [#42206](https://github.com/vllm-project/vllm/pull/42206), [#44448](https://github.com/vllm-project/vllm/pull/44448), [#42892](https://github.com/vllm-project/vllm/pull/42892)

### Inter-token latency metric migration

**Source: 0.15-0.18.**

In 0.15, update monitoring queries from `vllm:time_per_output_token_seconds` to `vllm:inter_token_latency_seconds`.

### Interactive chat timings

**Source: 0.23-0.26.**

Starting in 0.25, `vllm chat` prints time to first token and tokens per second. [#46775](https://github.com/vllm-project/vllm/pull/46775)

### Per-request timing metrics

**Source: 0.25.0.**

Chat Completions and Completions responses can expose request timings in the `metrics` field. [#46768](https://github.com/vllm-project/vllm/pull/46768)

### Prometheus metric deprecations

**Source: 0.7-0.10.**

Version 0.8 deprecates `vllm:time_in_queue_requests`, `vllm:model_forward_time_milliseconds`, and `vllm:model_execute_time_milliseconds` and adds the `--show-hidden-metrics-for-version` compatibility flag. Version 0.10 deprecates the `gpu_` prefix for metrics that also apply to other devices.

### Request IDs in the Python frontend

**Source: engine-and-openai-server.**

Start the server with `--enable-request-id-headers`, then pass `extra_headers={"X-Request-Id": "request-42"}` to the Completions or Chat Completions SDK call. Read `completion._request_id` from the returned object.

### Request logging levels

**Source: engine-and-openai-server.**

With `--enable-log-requests`, INFO logs the request ID, parameters, and LoRA request, and DEBUG also logs prompt inputs. Set the level with `VLLM_LOGGING_LEVEL` and use `--aggregate-engine-logging` to combine engine statistics across data-parallel ranks.

### Serving benchmarks

**Source: 0.23.0.**

`vllm bench serve` can replay supported workload traces with timing. Use `--chat-template-kwargs '{"enable_thinking":true}'` to benchmark thinking mode with a chat template that supports that switch. [#39795](https://github.com/vllm-project/vllm/pull/39795), [#44244](https://github.com/vllm-project/vllm/pull/44244)

**Source: 0.24.0.**

`vllm bench serve` supports the BFCL tool-calling dataset. Multi-turn benchmarks accept an API key and custom HTTP headers. [#42457](https://github.com/vllm-project/vllm/pull/42457), [#44516](https://github.com/vllm-project/vllm/pull/44516)

### Serving health and load

**Source: 0.7-0.10.**

Version 0.8 adds `/load` for server load statistics and `/is_sleeping` for checking sleep state. The HTTP server also gains support for rotating TLS keys while serving.

### Serving metrics and log formatting

**Source: 2026-10-vllm-release-notes.**

Scrape `vllm:prompt_tokens_cached_by_source_total`, `vllm:num_requests_kv_fetch_by_stage`, `vllm:admission_rejections_total`, and `vllm:watermark_requests` for cache and admission telemetry. Set histogram buckets with `--custom-histogram-buckets` or configure JSON logs through `LoggingConfig.formatter`. [#56318](https://github.com/vllm-project/vllm/pull/56318), [#58874](https://github.com/vllm-project/vllm/pull/58874), [#55812](https://github.com/vllm-project/vllm/pull/55812), [#58715](https://github.com/vllm-project/vllm/pull/58715), [#48867](https://github.com/vllm-project/vllm/pull/48867), [#58739](https://github.com/vllm-project/vllm/pull/58739)

### Serving timeouts

**Source: 0.15-0.18.**

Version 0.18 adds `--distributed-timeout-seconds` for distributed operations and a graceful shutdown timeout for in-flight requests.

### Shutdown timeout semantics

**Source: engine-and-openai-server.**

`--shutdown-timeout` defaults to `0`, which aborts in-flight requests on shutdown. Set a positive number of seconds to let them finish within that window.
