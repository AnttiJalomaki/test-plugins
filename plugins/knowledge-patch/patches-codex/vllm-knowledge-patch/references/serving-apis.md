# Serving APIs

## Completions and Chat Completions

### Batched chat completions

(0.19-0.22) Version 0.19 adds `/v1/chat/completions/batch` for sending multiple chat completions in one request.

### Chat completion request and response fields

(0.19-0.22) Version 0.21 accepts `prompt_embeds` as a message content part and can return rendered prompt text. Responses from the compatibility API also expose `system_fingerprint`.

### Prompt truncation side

(0.22.0) The compatibility API can now choose whether prompt truncation discards tokens from the beginning or end of the prompt. [#43260](https://github.com/vllm-project/vllm/pull/43260)

### Chat response fields

(0.24.0) Chat responses omit `tool_calls` when the list is empty. Multimodal prompt token counts are reported in `usage.prompt_tokens_details`. [#44105](https://github.com/vllm-project/vllm/pull/44105), [#45458](https://github.com/vllm-project/vllm/pull/45458)

### Excluding words in Completions

(0.23-0.26) Version 0.26 accepts `bad_words` on `POST /v1/completions`. For example, send `{"model":"my-model","prompt":"Describe the view.","max_tokens":32,"bad_words":["beautiful"]}`. [#46793](https://github.com/vllm-project/vllm/pull/46793)

### Logprobs for selected token IDs

(0.23-0.26) The Python serving frontend exposes `logprob_token_ids` on its compatibility endpoints so clients can request log probabilities for specific token IDs. [0.26 API and frontend](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#api--frontend)

### Reasoning output control on the Python frontend

(0.26.0) For models outside the Harmony format, include `{"include_reasoning": false}` in a supported compatibility request to omit reasoning from the response. [#44301](https://github.com/vllm-project/vllm/pull/44301)

### Completion prompt-list limit

(0.26.0) The Completions API now bounds the number of prompts in a single request. Split larger lists across requests. [#47845](https://github.com/vllm-project/vllm/pull/47845)

### Chat v2 compatibility

(0.27.0) The server accepts requests from clients using the Chat v2 API schema. [#47189](https://github.com/vllm-project/vllm/pull/47189)

### Completion and chat request compatibility

Omit `suffix` from `/v1/completions` requests and `image_url.detail` from `/v1/chat/completions` requests. Chat Completions ignores the `user` field.

## Request priority, IDs, and session routing

### Request priority and session IDs

(0.28.0) The server can read request priority from an HTTP header and pass a session ID through to the engine request. [#51089](https://github.com/vllm-project/vllm/pull/51089), [#48048](https://github.com/vllm-project/vllm/pull/48048)

### Request IDs in the Python frontend

Start the server with `--enable-request-id-headers`, then pass `extra_headers={"X-Request-Id": "request-42"}` to the Completions or Chat Completions SDK call. Read `completion._request_id` from the returned object.

### Priority header precedence

`X-Vllm-Priority` accepts an integer and overrides the JSON `priority` field on Completions, Chat Completions, and Responses requests. Nonzero priorities require priority scheduling on the server.

```python
completion = client.chat.completions.create(
    model="your-served-model",
    messages=[{"role": "user", "content": "Hello!"}],
    extra_headers={"X-Vllm-Priority": "-10"},
)
```

## Logprobs, generation defaults, and training masks

### Python frontend logprob controls

(0.7-0.10) In 0.8, set `"return_tokens_as_token_id": true` in a request to return token IDs in logprob output. In 0.10, a logprobs mode lets rollout clients select which processing stage supplies log probabilities.

(0.11-0.14) In 0.11, a Completions request can ask for full-vocabulary logprobs with `{"logprobs": -1}`. Version 0.12 moves flat logprob output control from an environment variable to `SamplingParams`.

### Generation-config output token defaults

(0.15-0.18) From 0.17, `max_tokens` from `generation_config` supplies the default when a request omits its token limit. A request can override it, subject to the model's length limits.

### Training loss masks

(0.25.0) Set `"return_loss_mask": true` to request a loss mask when generating training data. [#46846](https://github.com/vllm-project/vllm/pull/46846)

### Output cap and prompt budgeting

(2026-10-vllm-release-notes) `max_tokens` caps generated tokens. Prompt admission budgets the prompt independently of the requested output cap. [#57035](https://github.com/vllm-project/vllm/pull/57035)

## Responses state, tools, sampling, and streaming

### Response and tokenizer APIs

(0.7-0.10) Version 0.10 introduces the Responses API and a tokenizer-info endpoint that reports tokenizer and chat-template information. Required tool calls support schemas with `$defs`.

### Responses conversation state

(0.11-0.14) Version 0.12 supports multi-turn Responses requests outside the Harmony format and parses reasoning items supplied as input. Version 0.14 supports streaming MCP tool events in the Responses API.

### Responses request and streaming options

(0.15-0.18) Version 0.15 accepts `prompt_cache_key`, supports partial message generation, and exposes `include_stop_str_in_output`, while 0.16 adds sampling controls and returned token IDs. Version 0.17 supports structured outputs and streaming reasoning parts, and 0.18 adds streamed tool and function calls.

### Responses tool choice and chat templates

(0.19-0.22) Version 0.21 supports streaming tool calls with required or explicitly named tool choice and accepts resubmitted output items with missing fields. Version 0.22 accepts per-request template overrides such as `{"chat_template_kwargs":{"enable_thinking":false}}` for templates with that switch.

### Responses tool namespaces

(0.25.0) The Responses API accepts namespace tools so a client can group related functions under a namespace. [#47024](https://github.com/vllm-project/vllm/pull/47024)

### Responses retrieval and cancellation

Use `/v1/responses/{response_id}` to retrieve a response and `/v1/responses/{response_id}/cancel` to cancel it.

### Responses API reasoning events

(2026-10-vllm-release-notes) Update streaming handlers from `response.reasoning_part.added` and `response.reasoning_part.done` to `response.content_part.added` and `response.content_part.done`. Reasoning parts carry `part.type == "reasoning_text"`. [#59652](https://github.com/vllm-project/vllm/pull/59652)

### Responses API sampling options

(2026-10-vllm-release-notes) Responses requests now accept `min_p` and `stop_token_ids`. [#48084](https://github.com/vllm-project/vllm/pull/48084), [#56592](https://github.com/vllm-project/vllm/pull/56592)

## Tool calling, reasoning parsers, and chat templates

### V1 structured outputs

(0.7-0.10) Version 0.9 allows structured outputs with speculative decoding and adds support for `"tool_choice": "required"` with XGrammar and structural tags with Guidance. It also deprecates `--enable-reasoning`.

### Parallel tool calls

(0.11-0.14) In 0.12, tool calling honors `{"parallel_tool_calls": false}` so callers can restrict a response to at most one tool call.

### Default chat template arguments

(0.11-0.14) Version 0.14 lets the server supply default chat-template kwargs. For a template with an `enable_thinking` switch, run `vllm serve "$MODEL" --default-chat-template-kwargs '{"enable_thinking":false}'`.

### Unified reasoning and tool parsing

(0.23.0) `Parser.parse()` provides a single interface for extracting both reasoning and tool calls. The Responses API now uses that interface. [#44267](https://github.com/vllm-project/vllm/pull/44267), [#42977](https://github.com/vllm-project/vllm/pull/42977)

### Streaming tool and reasoning parsers

(0.24.0) Chat serving now uses the unified tool and reasoning parser, and the new Streaming Parser Engine handles incremental parsing for supported models. Rust tool parsers are also accessible from Python through a bridge. [#45548](https://github.com/vllm-project/vllm/pull/45548), [#45413](https://github.com/vllm-project/vllm/pull/45413), [#44624](https://github.com/vllm-project/vllm/pull/44624)

### Strict function calling

(0.24.0) Chat Completions and Responses support strict function schemas. In Chat Completions set `"strict": true` inside `tools[].function`. In Responses set it on the function tool object in `tools[]`. [#45003](https://github.com/vllm-project/vllm/pull/45003), [#45396](https://github.com/vllm-project/vllm/pull/45396)

### Harmony strict tool calling

(0.27.0) The Harmony format supports strict function schemas and constrained decoding. [#45560](https://github.com/vllm-project/vllm/pull/45560)

### Harmony end-of-stream parsing

Version 0.25 flushes pending Harmony parser output at the end of the sequence and can return raw output when parsing ends in a nonterminal state. [#46437](https://github.com/vllm-project/vllm/pull/46437), [#47062](https://github.com/vllm-project/vllm/pull/47062), [#47379](https://github.com/vllm-project/vllm/pull/47379)

### Checkpoint-provided tool and reasoning parsers

(2026-10-vllm-release-notes) Both frontends support the `hf` parser, which reads the checkpoint's `response_template`. Tool parser compatibility is checked at server startup. [#58604](https://github.com/vllm-project/vllm/pull/58604), [#58602](https://github.com/vllm-project/vllm/pull/58602), [#59005](https://github.com/vllm-project/vllm/pull/59005), [#59749](https://github.com/vllm-project/vllm/pull/59749)

```sh
vllm serve "$MODEL" --tool-call-parser hf --reasoning-parser hf
```

### Structured outputs and required tool streaming

(2026-10-vllm-release-notes) `tool_choice="required"` supports streaming, and XGrammar supports the JSON Schema `propertyNames` keyword. Schemas nested more than 64 levels return HTTP 400. [#60354](https://github.com/vllm-project/vllm/pull/60354), [#57594](https://github.com/vllm-project/vllm/pull/57594), [#60036](https://github.com/vllm-project/vllm/pull/60036)

### Chat template validation

(2026-10-vllm-release-notes) Chat templates undergo static validation and render under `VLLM_CHAT_TEMPLATE_RENDER_TIMEOUT`. Responses requests reject a user-supplied `chat_template` inside `chat_template_kwargs`, and the Rust frontend caps template execution. [#50300](https://github.com/vllm-project/vllm/pull/50300)

## Structured generation and schema failures

### Structured outputs with beam search

(0.24.0) Beam-search generation can use structured-output constraints. [#35022](https://github.com/vllm-project/vllm/pull/35022)

### Structured-output failure and termination handling

(0.23-0.26) Version 0.25 rejects degenerate `structured_outputs` requests, and 0.26 handles grammar compilation failures while keeping the engine running. [#45346](https://github.com/vllm-project/vllm/pull/45346), [#47312](https://github.com/vllm-project/vllm/pull/47312)

(0.28.0) With XGrammar, request stop tokens are masked until the grammar terminates. The server rejects NUL bytes in `structured_outputs.regex` and treats negative token IDs as out of vocabulary. [#49227](https://github.com/vllm-project/vllm/pull/49227), [#50595](https://github.com/vllm-project/vllm/pull/50595), [#51796](https://github.com/vllm-project/vllm/pull/51796), [#51795](https://github.com/vllm-project/vllm/pull/51795)

(2026-09-vllm-release-notes) A terminal grammar can end generation before `min_tokens` is reached. The server rejects unsupported schema combinations of string patterns and length constraints. [#54218](https://github.com/vllm-project/vllm/pull/54218), [#49996](https://github.com/vllm-project/vllm/pull/49996)

## Messages requests and cache accounting

### Messages thinking and token counting

(0.15-0.18) Version 0.17 supports thinking blocks, the `count_tokens` API, and `tool_choice=none` on the Messages API. Version 0.18 also accepts redacted thinking blocks.

### Messages API structured output and system messages

(0.23.0) The Messages API supports structured output and effort controls. It also accepts system instructions in the `messages` array, for example `{"role":"system","content":"Answer briefly."}`. [#42396](https://github.com/vllm-project/vllm/pull/42396), [#44283](https://github.com/vllm-project/vllm/pull/44283)

### Messages API cache behavior

(0.24.0) `/v1/messages` reports cache usage. System messages placed mid-conversation retain their position, allowing earlier turns to remain eligible for prefix-cache reuse. [#40912](https://github.com/vllm-project/vllm/pull/40912), [#46025](https://github.com/vllm-project/vllm/pull/46025), [#44602](https://github.com/vllm-project/vllm/pull/44602)

### Messages cache creation counts

(0.23-0.26) Messages responses populate `num_cache_creation_tokens` to report newly cached tokens. [0.26 API and frontend](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#api--frontend)

### Prefix-cache salting on Messages requests

(0.27.0) Include `{"cache_salt":"tenant-specific-salt"}` in a Messages request to place it in a separate prefix-cache namespace. [#49498](https://github.com/vllm-project/vllm/pull/49498)

### Messages API behavior

(0.28.0) Client-caused errors on `/v1/messages` return 4xx responses. The route preserves `disable_parallel_tool_use` and applies limits to stop sequences. [#52246](https://github.com/vllm-project/vllm/pull/52246), [#52021](https://github.com/vllm-project/vllm/pull/52021), [#51997](https://github.com/vllm-project/vllm/pull/51997)

### Messages sampling extensions and stop reasons

(2026-09-vllm-release-notes) The compatibility handlers forward `vllm_xargs` to sampling parameters. A Messages response can report `{"stop_reason":"stop_sequence"}`. [#53308](https://github.com/vllm-project/vllm/pull/53308), [#45807](https://github.com/vllm-project/vllm/pull/45807)

## Embeddings, scoring, and pooling requests

### Scoring and embedding truncation

(0.7-0.10) Version 0.8 makes `/score` available for embedding models. Version 0.9 adds embedding truncation control, and 0.10 adds `tokenization_kwargs` for configuring embedding truncation.

### Embedding response format

(0.11-0.14) Version 0.13 supports binary embeddings with `{"encoding_format": "bytes_only"}` and permits multiple images or audio inputs in one embedding request.

### Scoring request inputs

(0.15-0.18) In 0.15, `/score` accepts `data_1` with `data_2` or `queries` with `documents`. Version 0.16 standardizes the pooling scoring schema and returns a result for each document in a multi-document request.

### Embeddings from messages

(0.24.0) `POST /v1/embeddings` can embed a conversation supplied as `messages` and accepts `chat_template_kwargs` when rendering it. For example, send `{"model":"my-embedding-model","messages":[{"role":"user","content":"Find related documents."}],"chat_template_kwargs":{}}`. [#45173](https://github.com/vllm-project/vllm/pull/45173)

### Pooling padding and truncation

(2026-09-vllm-release-notes) Pooling requests can set padding. The server truncates prompts before padding and truncates parallel arrays alongside the prompt. [#51157](https://github.com/vllm-project/vllm/pull/51157), [#54364](https://github.com/vllm-project/vllm/pull/54364), [#54407](https://github.com/vllm-project/vllm/pull/54407), [#54509](https://github.com/vllm-project/vllm/pull/54509)

### Cache salts in scoring and embeddings

(2026-10-vllm-release-notes) Requests to `/generative_scoring` accept `cache_salt`, and chunked `/v1/embeddings` requests now preserve it. [#60841](https://github.com/vllm-project/vllm/pull/60841), [#47696](https://github.com/vllm-project/vllm/pull/47696)

## Incremental input, Realtime, and speech

### Transcription and translation timestamps

(0.11-0.14) Version 0.12 adds timestamp support to speech transcription and translation responses. Request `{"response_format": "verbose_json"}` for the detailed response format.

### Incremental input and Realtime sessions

(0.15-0.18) In 0.15, engines accept an async generator yielding `StreamingInput` objects so callers can supply input incrementally within one session. Version 0.16 adds a WebSocket Realtime API for streaming audio with supported models.

### Batch transcription and beam search

(0.15-0.18) Version 0.15 adds `avg_logprob` and `compression_ratio` to `verbose_json` segments, 0.16 accepts transcription and translation through `run_batch`, and 0.17 adds automatic transcription language detection on supported models. Version 0.18 adds beam search for encoder–decoder speech recognition both offline and through the transcription API.

### Speech response formats and timestamps

(0.27.0) On the supported speaker-diarization path, request `response_format=diarized_json` to receive speaker-labeled transcription. Speech-to-text chunk timestamps are now cumulative across the original audio. [#48543](https://github.com/vllm-project/vllm/pull/48543), [#41131](https://github.com/vllm-project/vllm/pull/41131)

## Render, derender, and direct inference routes

### GPU-less rendering

(0.15-0.18) In 0.18, run `vllm launch render "$MODEL"` to serve prompt and multimodal preprocessing on a host without a GPU. The rendering service can be deployed separately from GPU inference.

### KV transfer parameters on more endpoints

(0.19-0.22) In 0.19, routers for disaggregated prefill and decode can pass `kv_transfer_params` on Messages and Responses requests.

### Render token offsets

(0.25.0) Render endpoints expose token offsets for aligning rendered tokens with their input. [#44226](https://github.com/vllm-project/vllm/pull/44226)

### Derender request bounds

(0.26.0) Derender endpoints validate resource bounds and reject requests that exceed them. [#47260](https://github.com/vllm-project/vllm/pull/47260)

### Generation and derender request fields

(0.28.0) `/inference/v1/generate` accepts `content_parts`. The `model` field is optional on all `/derender` request types. [#51478](https://github.com/vllm-project/vllm/pull/51478), [#51463](https://github.com/vllm-project/vllm/pull/51463)

### Compatibility render routes

(2026-09-vllm-release-notes) Use `/v1/messages/render` for Messages requests or `/cohere/v2/chat/render` for Chat v2 requests when rendering prompts separately from inference. [#45803](https://github.com/vllm-project/vllm/pull/45803), [#53219](https://github.com/vllm-project/vllm/pull/53219)

### Inference route request and response behavior

(2026-09-vllm-release-notes) On the Python frontend, `/inference/v1/generate` accepts `kv_transfer_params` for disaggregated serving and forwards `cache_salt` for prompts supplied as `content_parts`. It returns all choices when given `{"n":2}`. [#42644](https://github.com/vllm-project/vllm/pull/42644), [#54315](https://github.com/vllm-project/vllm/pull/54315), [#52399](https://github.com/vllm-project/vllm/pull/52399)

### Direct generation responses

(2026-10-vllm-release-notes) `/inference/v1/generate` accepts `{"output_mode":"text"}`, can return `stop_reason`, and uses integer token IDs for logprobs. [#58588](https://github.com/vllm-project/vllm/pull/58588), [#60251](https://github.com/vllm-project/vllm/pull/60251), [#58181](https://github.com/vllm-project/vllm/pull/58181)

### Multimodal render payload

(2026-10-vllm-release-notes) On render requests, migrate from `return_mm_kwargs` to `mm_payload`. [#61427](https://github.com/vllm-project/vllm/pull/61427), [#60728](https://github.com/vllm-project/vllm/pull/60728)

## gRPC, endpoint extensions, and structured decisions

### gRPC serving

(0.11-0.14) Version 0.14 adds a gRPC server entrypoint for clients that use a binary protocol over HTTP/2.

### gRPC from the serve command

(0.15-0.18) In 0.18, run `vllm serve "$MODEL" --grpc` to select gRPC serving through the standard CLI.

### gRPC deployment scope

(0.25.0) The gRPC serving interface is documented for private use. [#45903](https://github.com/vllm-project/vllm/pull/45903)

### Serving endpoint plugins

(0.23-0.26) Extensions can add server routes through the endpoint plugin framework. [#47454](https://github.com/vllm-project/vllm/pull/47454)

### Structured decision endpoint

(2026-10-vllm-release-notes) `POST /v1/systemone` is enabled by default. It handles `choice`, `noul`, and `score` questions over structured state. [#59299](https://github.com/vllm-project/vllm/pull/59299), [#60677](https://github.com/vllm-project/vllm/pull/60677), [#60696](https://github.com/vllm-project/vllm/pull/60696)

## Rust frontend endpoints and transports

### Rust frontend endpoints

(0.23.0) The Rust frontend gains streaming generation, dynamic LoRA management, and the `/version` and `/server_info` endpoints. It exposes a router extension hook and aggregates sleep-state queries and prefix-cache resets across data-parallel engines. [#43779](https://github.com/vllm-project/vllm/pull/43779), [#43778](https://github.com/vllm-project/vllm/pull/43778), [#43854](https://github.com/vllm-project/vllm/pull/43854), [#43942](https://github.com/vllm-project/vllm/pull/43942), [#43774](https://github.com/vllm-project/vllm/pull/43774), [#43429](https://github.com/vllm-project/vllm/pull/43429)

### Rust frontend routes

(0.24.0) The Rust frontend exposes `/tokenize` and `/detokenize` plus the engine controls `/pause`, `/resume`, `/is_paused`, `/abort_requests`, and `/get_world_size`. `/v1/models` now includes model metadata. [#44222](https://github.com/vllm-project/vllm/pull/44222), [#44499](https://github.com/vllm-project/vllm/pull/44499), [#44382](https://github.com/vllm-project/vllm/pull/44382), [#44801](https://github.com/vllm-project/vllm/pull/44801), [#45950](https://github.com/vllm-project/vllm/pull/45950)

### Rust frontend serving controls

(0.25.0) The Rust frontend can run the data-parallel supervisor and exposes routes for controlling the profiler. It accepts the `repetition_detection` sampling parameter. [#47076](https://github.com/vllm-project/vllm/pull/47076), [#46306](https://github.com/vllm-project/vllm/pull/46306), [#46684](https://github.com/vllm-project/vllm/pull/46684)

### Rust gRPC control plane

(0.27.0) The Rust frontend exposes engine-aware health reporting and abort control over gRPC. Clients can discover servers, models, and KV event sources through that interface. [#48992](https://github.com/vllm-project/vllm/pull/48992), [#49255](https://github.com/vllm-project/vllm/pull/49255), [#49491](https://github.com/vllm-project/vllm/pull/49491), [#50033](https://github.com/vllm-project/vllm/pull/50033)

### Rust standalone renderer

(0.28.0) The Rust frontend can run as a standalone renderer for deployments that separate prompt rendering from inference. [#50289](https://github.com/vllm-project/vllm/pull/50289)

### Rust gRPC capabilities

(0.28.0) The Rust frontend supports image inputs over gRPC and exposes reinforcement-learning lifecycle controls. Clients can route to an explicit data-parallel rank, and the protobuf schemas are published to Buf. [#50368](https://github.com/vllm-project/vllm/pull/50368), [#51316](https://github.com/vllm-project/vllm/pull/51316), [#51178](https://github.com/vllm-project/vllm/pull/51178), [#51276](https://github.com/vllm-project/vllm/pull/51276)

### Rust frontend gRPC audio, video, and LoRA

(2026-09-vllm-release-notes) The Rust frontend accepts audio and video inputs over gRPC and exposes LoRA lifecycle controls on the same transport. [#53760](https://github.com/vllm-project/vllm/pull/53760), [#52840](https://github.com/vllm-project/vllm/pull/52840), [#52031](https://github.com/vllm-project/vllm/pull/52031), [#53756](https://github.com/vllm-project/vllm/pull/53756)

### Rust frontend controls

(2026-10-vllm-release-notes) The Rust frontend accepts `--grpc-port`, `--stream-interval`, and request-level `logprob_token_ids`. `vllm-proto` 0.5.0 exposes `Control.Shutdown`. [#59659](https://github.com/vllm-project/vllm/pull/59659), [#60589](https://github.com/vllm-project/vllm/pull/60589), [#59549](https://github.com/vllm-project/vllm/pull/59549), [#59316](https://github.com/vllm-project/vllm/pull/59316)

## Rust frontend request controls

### Rust request IDs, reasoning, and sampling controls

(0.23.0) Start the Rust frontend with `--enable-request-id-headers` to enable request ID headers. Set `"include_reasoning": false` in a request to suppress reasoning output. [#43883](https://github.com/vllm-project/vllm/pull/43883), [#44391](https://github.com/vllm-project/vllm/pull/44391)

(0.24.0) The Rust frontend honors `"thinking_token_budget": 128` to cap thinking tokens and `"parallel_tool_calls": false` to limit a response to one tool call. It can also report usage continuously during streaming. [#46137](https://github.com/vllm-project/vllm/pull/46137), [#44760](https://github.com/vllm-project/vllm/pull/44760), [#43965](https://github.com/vllm-project/vllm/pull/43965)

(0.23-0.26) The Rust frontend honors `"continue_final_message": true` to continue the last message in a chat request. [#47844](https://github.com/vllm-project/vllm/pull/47844)

(2026-09-vllm-release-notes) The Rust frontend honors `--generation-config vllm` to use the server's generation defaults and accepts a request limit such as `{"truncate_prompt_tokens":2048}`. [#53044](https://github.com/vllm-project/vllm/pull/53044), [#48584](https://github.com/vllm-project/vllm/pull/48584)

### Rust frontend language-only mode

(0.23.0) On the Rust frontend, `--language-model-only` skips the multimodal processor. [#44500](https://github.com/vllm-project/vllm/pull/44500)

### Rust multimodal inputs

(0.23-0.26) The Rust frontend accepts audio and video inputs on supported multimodal models. [#47959](https://github.com/vllm-project/vllm/pull/47959), [0.26 API and frontend](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#api--frontend)

### Rust multimodal limits

(0.27.0) The Rust frontend honors per-modality input limits set at launch, for example `vllm serve "$MODEL" --limit-mm-per-prompt '{"image":2}'`. [#49604](https://github.com/vllm-project/vllm/pull/49604)

### Rust tools from developer messages

(0.28.0) The Rust frontend can take dynamic tool definitions from developer messages. [#51144](https://github.com/vllm-project/vllm/pull/51144)

### Rust tool parser migration

(2026-10-vllm-release-notes) `qwen3_xml` now aliases `qwen3_coder` for XML. Select `--tool-call-parser qwen3_json` for the JSON format. [#60136](https://github.com/vllm-project/vllm/pull/60136)

## Streaming and request validation

### Serving validation controls

(0.19-0.22) Version 0.19 adds a server-side sequence limit, for example `VLLM_MAX_N_SEQUENCES=4`. Version 0.21 adds `VLLM_SKIP_MODEL_NAME_VALIDATION` to bypass model-name validation.

### Serving validation

(0.23.0) The server rejects out-of-vocabulary token IDs on the logprob path and invalid `thinking_token_budget` values. Several `ParallelConfig` integer settings now reject zero and negative values, and the scheduler rejects out-of-range `max_num_scheduled_tokens`. [#44042](https://github.com/vllm-project/vllm/pull/44042), [#43402](https://github.com/vllm-project/vllm/pull/43402), [#44057](https://github.com/vllm-project/vllm/pull/44057), [#43794](https://github.com/vllm-project/vllm/pull/43794), [#44207](https://github.com/vllm-project/vllm/pull/44207)

### Request validation

(0.24.0) Send only one input form per `/v2/embed` request, keep rerank `top_n` non-negative, and request a supported dimension for Matryoshka embeddings. Non-finite `temperature` and `repetition_penalty` values fail validation. [#45640](https://github.com/vllm-project/vllm/pull/45640), [#46119](https://github.com/vllm-project/vllm/pull/46119), [#46313](https://github.com/vllm-project/vllm/pull/46313), [#45116](https://github.com/vllm-project/vllm/pull/45116)

### Audio and regex request limits

(0.24.0) Speech-to-text checks audio upload size before loading the full upload into memory, and Chat Completions limits decoded audio duration. Structured-output regex compilation has a timeout. [#45510](https://github.com/vllm-project/vllm/pull/45510), [#45908](https://github.com/vllm-project/vllm/pull/45908), [#45118](https://github.com/vllm-project/vllm/pull/45118)

### Request errors

(0.27.0) Request error handling uses a `VLLMError` hierarchy. Non-numeric logprob inputs return HTTP 400. [#49665](https://github.com/vllm-project/vllm/pull/49665), [#49144](https://github.com/vllm-project/vllm/pull/49144)

### JSON bodies and cache salts

(0.28.0) Endpoints that expect a JSON object return HTTP 400 for non-object bodies. If a request supplies `cache_salt`, its value must be nonempty. [#51654](https://github.com/vllm-project/vllm/pull/51654), [#52528](https://github.com/vllm-project/vllm/pull/52528), [#50816](https://github.com/vllm-project/vllm/pull/50816)

### Streaming response behavior

(2026-09-vllm-release-notes) Idle SSE streams can emit keep-alive comments, so clients should skip those lines when reading events. Streamed Completions with `{"echo":true}` now report offsets that account for the echoed prompt, and batched Chat Completions honor `echo`. [#51034](https://github.com/vllm-project/vllm/pull/51034), [#47815](https://github.com/vllm-project/vllm/pull/47815), [#52529](https://github.com/vllm-project/vllm/pull/52529)

### Request size and token validation

(2026-09-vllm-release-notes) Keep `cache_salt` at 1024 characters or fewer and supply only in-vocabulary `stop_token_ids`. The server rejects oversized media before completing the download and applies `VLLM_MAX_AUDIO_CLIP_FILESIZE_MB` on all audio paths. [#54353](https://github.com/vllm-project/vllm/pull/54353), [#54196](https://github.com/vllm-project/vllm/pull/54196), [#51896](https://github.com/vllm-project/vllm/pull/51896), [#53561](https://github.com/vllm-project/vllm/pull/53561)
