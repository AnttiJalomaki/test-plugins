# Generation, caches, and serving

Use the attribution beside each item to distinguish release-specific behavior.
Evidence notes retain the original source locators; those documents are not bundled here.

## Cache API migration and lifetime

### Cache API removals (2026-10-huggingface-transformers-release-notes)

Transformers 5.20.0 removes deprecated methods from `cache_utils.py`. Migrate custom generation code that still calls them to the current cache API. [^source-1]

### Cache capacity queries

**Cache capacity getter (5.13.0).**

Use `get_max_length()` to query cache capacity. The cache API consolidates older capacity getters and properties into this method. [^source-2]

**Capacity of hybrid caches (4.55.0).**

`Cache.max_cache_len` reports the maximum layer capacity for a hybrid cache, which can exceed an individual sliding-window layer's capacity. [^source-3]

### Cache objects, call keywords, and subclass migration

**Cache keyword and output field (2026-11-huggingface-transformers-release-notes).**

In 5.24.0, use `cache` in model calls, `generate()`, `prepare_inputs_for_generation()`, masking utilities, and model outputs, and upgrade to `peft>=0.22.0` for PEFT integration. The legacy names `past_key_values` and `cache_params` warn and remain accepted until 5.40.0 in `forward()` and `prepare_inputs_for_generation()` and until 6.0.0 in `generate()`, with a `ValueError` when combined with `cache`. [^source-4]

```python
outputs = model(input_ids, cache=cache, use_cache=True)
cache = outputs.cache
```

**Custom caches and legacy outputs (2026-11-huggingface-transformers-release-notes).**

In 5.24.0, custom `Cache.update()` overrides must accept the keyword argument in `cache.update(key_states, value_states, layer_idx, kwargs=kwargs)`, and legacy output field names still work for reads and construction. Version 5.24.1 improves compatibility with remote code that uses the old cache names. [^source-5] [^source-6]

**Cache objects for causal generation (4.51.0).**

`LlamaForCausalLM` drops support for legacy tuple caches in `past_key_values`. Use a `Cache` object such as `DynamicCache` when supplying the cache explicitly.

**Cache objects in model calls (4.56.0).**

Cache-enabled forward calls return a `Cache` object, matching generation. Use the plural keyword `past_key_values` when passing a cache back to the model. [^source-7] [^source-8]

### Caching on non-generative models (4.54.0)

Models without generation support no longer use a KV cache. [^source-9]

### Generation input preparation and cache-position removal

**Cache position argument removal (5.4.0).**

Drop `cache_position` from direct `forward()` calls to affected built-in models and from their `generate()` calls. Generation retains a compatibility path for remote-code models that still expect it. [^source-10] [^source-11]

**Generation input preparation (5.3.0).**

`generate()` passes the full `input_ids` sequence to `prepare_inputs_for_generation()`. Update custom overrides that depend on `cache_position` to slice generation inputs, since input preparation no longer uses it. [^source-12]

**Explicit generation cache positions (4.55.0).**

`model.generate()` accepts a tensor passed as `cache_position`. [^source-13]

### Relative cache cropping (5.15.0)

`cache.crop()` now takes a strictly negative offset. To migrate a call that passed a target length, subtract the current sequence length from that target and call `crop()` only when the result is negative. [^source-14]

```python
offset = target_length - cache.get_seq_length()
if offset < 0:
    cache.crop(offset)
```

### Static cache constructor (4.56.0)

The positional argument order for `StaticCache` changed. Use keyword arguments when constructing the cache. [^source-15]

```python
from transformers import StaticCache

cache = StaticCache(config=model.config, max_cache_len=context_limit)
```

### Static cache lifetime (5.15.0)

A static cache created by `generate()` now belongs to the individual call. Manage an explicit cache if later calls need to reuse it. [^source-16]

## Cache implementations and attention compatibility

### Assisted decoding with encoder–decoder caches (5.14.0)

The 5.14.1 patch fixes assisted decoding for models that use `EncoderDecoderCache` and for OlmoHybrid. [^source-17]

### Cache support for sparse attention (5.6.0)

The long-context sparse-attention architecture introduced in 5.2 now supports `IndexCache`. [^source-18]

### Cached attention forwards (5.7.0)

The affected encoder–decoder family can reuse its cross-attention cache for long inputs. The gated-delta linear-attention hybrid can process multiple new tokens in a single forward pass with an existing cache. [^source-19]

### Compilable caches for multimodal generation (5.16.0)

The two affected audio-video generation integrations now work with a compilable cache. [Cache compatibility, #47872](https://github.com/huggingface/transformers/pull/47872)

### Disabling the cache for DeepSeek V4 (5.14.0)

DeepSeek V4 forward calls honor `use_cache=False`. [^source-20]

```python
outputs = model(**inputs, use_cache=False)
```

### Encoder-decoder cache splitting (5.2.0)

`EncoderDecoderCache.batch_split()` has been removed. [^source-21]

### Hybrid attention caching (5.3.0)

The new hybrid decoder interleaves full and linear attention layers. Its cache holds both attention keys and values and the recurrent state of the linear attention layers. [^source-22]

### Hybrid KV caches (4.54.0)

A single KV cache can combine layers with different attention types. Use `CacheProcessor` to customize cache quantization or offloading. [^source-23]

### Key/value sharing with the cache disabled (5.6.0)

The two affected multimodal families now share key/value states across layers even with `use_cache=False`. [^source-24]

### Native state-space and hybrid caches (5.5.0)

Replace custom cache workarounds with the library’s native cache classes for state-space models and for hybrids that combine state-space and attention layers. [^source-25]

### Non-static caches for real-time speech recognition (2026-09-huggingface-transformers-release-notes)

The real-time speech generation integration in 5.17.0 accepts compatible non-static cache implementations. [^source-26]

### Padding masks during cached recurrent inference (github-releases)

In 5.15.0, hybrid models apply recurrent-layer padding masks when continuing from a cache, including during chunked prefill. [Padding mask handling, #47087](https://github.com/huggingface/transformers/pull/47087)

### Per-layer cache settings (2026-10-huggingface-transformers-release-notes)

In 5.19.0, `DynamicCache` and `StaticCache` initialize each layer from its own model configuration. Heterogeneous layers can use different sliding windows, attention chunk sizes, convolution states, and attention head counts. [^source-27]

### SDPA prefill with a static cache (5.14.0)

SDPA can dispatch prefill to the FlashAttention kernel when using `StaticCache`. Use 5.14.1 for the fix to unpadded SDPA prefill with a static cache and `position_bias`, as used by Inkling. [^source-28] [^source-29]

### Sliding-window cache enforcement (5.1.0)

`generate()` now applies the configured sliding window to models that previously initialized their cache without the model config. Outputs can change for sequences that extend past the window. [^source-30]

### Sliding-window cache wraparound (github-releases)

Transformers 5.16.0 corrects an off-by-one error when the sliding-window cache wraps around. Long generations that exceed the cache window can produce different outputs after upgrading. [Cache indexing, #47708](https://github.com/huggingface/transformers/pull/47708)

### Sliding-window caches by default (4.56.0)

Generation ignores `cache_implementation="hybrid"` when it comes from the checkpoint. The default dynamic cache retains only the states needed by sliding-window or chunked attention layers. [^source-31] [^source-32]

### Sliding-window speculative decoding (5.15.0)

Sliding-window cache layers can roll back rejected draft tokens, enabling those layers to participate in speculative decoding. [^source-33]

### Static cache with Flash Attention (5.13.0)

Flash Attention can be paired with `StaticCache` again. [^source-34]

### Static caches for assisted decoding (2026-11-huggingface-transformers-release-notes)

In 5.24.0, assisted generation can use `cache_implementation="static"` with an assistant model, and generation can use a static cache with flex attention. [^source-35]

### Static caches for vision encoder-decoder generation (4.55.0)

Vision encoder-decoder models support `model.generate(pixel_values, cache_implementation="static")`. [^source-36]

## Generation inputs and constraints

### Conflicting generation constraints (2026-09-huggingface-transformers-release-notes)

Generation raises when the same token is both forced and suppressed in 5.17.0. In 5.18.0, `prefix_allowed_tokens_fn` can override a model-supplied `-inf` score, and unsatisfiable constraints raise an exception. [^source-37] [^source-38]

### CPU inputs during generation (5.13.0)

Generation can keep its input tensors on CPU while the model runs on the accelerator. This avoids retracing on Neuron and TPU devices. [^source-39]

### Generation input types (2026-10-huggingface-transformers-release-notes)

In 5.20.2, `generate()` preserves the original types of entries passed through `prepare_inputs_for_generation()`. This restores compatibility with multimodal inputs whose original types were lost during preparation. [^source-40]

### Multimodal inputs during generation (5.15.0)

`prepare_inputs_for_generation()` now drops multimodal inputs after prefill for the affected models. Custom generation overrides can rely on the shared input preparation for that step. [Input preparation, #47622](https://github.com/huggingface/transformers/pull/47622)

### Per-layer inputs in generation (5.9.0)

All variants of the affected multimodal family expose `per_layer_inputs`. Generation accepts it alongside precomputed `inputs_embeds`. [^source-41] [^source-42]

```python
output_ids = model.generate(inputs_embeds=prompt_embeddings, per_layer_inputs=layer_inputs)
```

### Token IDs for repetition penalties (5.9.0)

Supply `input_ids` when enabling a repetition penalty. Leave the penalty disabled for prompts available only as embeddings. [^source-43]

## Custom, assisted, and speculative decoding

### Assisted generation restrictions (5.13.0)

The affected short-convolution checkpoints now reject assisted generation in both their dense and mixture-of-experts variants. Use unassisted generation for these stateful checkpoints. [^source-44]

### Assisted sampling across tokenizers (4.50.0)

A `text-generation` pipeline can sample with an assistant checkpoint that uses a different tokenizer from the main checkpoint. Pass the assistant checkpoint as `assistant_model` and enable sampling with `do_sample=True`.

```python
from transformers import pipeline

generate = pipeline(
    "text-generation", model=checkpoint, assistant_model=assistant_checkpoint
)
answer = generate("Alice and Bob", max_new_tokens=50, do_sample=True)
```

### Beam search for state-space checkpoints (5.13.0)

Beam search works again for the affected state-space models. [^source-45]

### Beam search strategy removals (4.57.0)

`generate()` no longer provides built-in group beam search or constrained beam search. [^source-46]

### Chunked prefill and speculative decoding for state-space hybrids (5.13.0)

The five affected hybrid architectures with second-generation state-space blocks can use chunked prefill and speculative decoding. [^source-47]

### Custom candidate generators (2026-09-huggingface-transformers-release-notes)

Custom candidate generators for assisted decoding in 5.18.0 can omit `update_candidate_strategy`. [^source-48]

### Custom generation arguments (4.53.0)

`generate()` consumes `custom_generate` and `trust_remote_code` during dispatch. Custom decoding implementations no longer receive these arguments. [^source-49]

### DFlash with automatic device placement (5.15.1)

DFlash speculative decoding now places candidate tokens on the correct device when the model is loaded with `device_map="auto"`. [^source-50]

### DoLa and contrastive search (4.56.0)

Both decoding strategies now load through `custom_generate`. Use `transformers-community/dola` for DoLa and `transformers-community/contrastive-search` for contrastive search. [^source-51]

```python
output = model.generate(
    **inputs,
    custom_generate="transformers-community/contrastive-search",
    trust_remote_code=True,
    penalty_alpha=0.6,
    top_k=4,
)
```

### External multi-token prediction drafting (2026-10-huggingface-transformers-release-notes)

In 5.20.0, frameworks that manage their own drafting loop can use the `MtpModel` helpers for multi-token prediction. [^source-52]

### Greedy assisted decoding across tokenizers (5.14.0)

Assisted generation can use different tokenizers for the target and assistant during greedy decoding (`do_sample=False`). [^source-53]

### Logits for sampled speculative decoding (5.15.1)

With `do_sample=True`, candidate generators now align their logits with the distribution used to sample draft tokens. [^source-54]

### MTP configuration without `mlp_layer_types` (5.15.1)

Multi-token prediction (MTP) decoding works with configurations that omit `mlp_layer_types`. [^source-55]

### Multi-token prediction decoding (5.14.0)

Generation supports multi-token prediction (MTP) decoding on compatible models. [^source-56]

### Prompt lookup without an EOS token (5.13.0)

Prompt lookup decoding works with generation configurations that omit the EOS token. [^source-57]

### Relative imports in custom generation (4.57.0)

Repository-hosted custom generation code can use relative imports to load sibling modules. [^source-58]

### Repository-hosted generation methods (4.52.1)

Pass a generation repository to `model.generate` to use its decoding implementation for that call. Set `trust_remote_code=True` to authorize running the repository's code.

```python
output = model.generate(
    **inputs, custom_generate=generation_repo, trust_remote_code=True
)
```

### Speculative decoding and left padding for speech (5.16.0)

Speech speculative decoding preserves cleared token-suppression settings and avoids corrupting the cache. Long-form generation also computes decoder positions correctly for left-padded batches. [Suppression, #48108](https://github.com/huggingface/transformers/pull/48108) [Cache, #48000](https://github.com/huggingface/transformers/pull/48000) [Positions, #48028](https://github.com/huggingface/transformers/pull/48028)

### Speculative decoding with a shared KV cache (5.8.0)

A compatible text-only assistant can draft multiple tokens for the target during speculative decoding. It reuses the KV cache populated by the target model. [^source-59]

### Static ensemble verification (5.14.0)

Lossy speculative decoding supports static ensemble verification, which can accept more draft tokens. [^source-60]

## Continuous batching

### Attention selection in batch generation (5.9.0)

`generate_batch()` restores the model's attention implementation and handles request offsets correctly. [^source-61]

### Continuous batching for long sequences (5.7.0)

Continuous batching corrects KV-cache deduplication and memory estimation for sequences of 16K tokens and longer. [^source-62]

### Continuous batching in inference mode (2026-11-huggingface-transformers-release-notes)

In 5.24.0, continuous batching can run inside `torch.inference_mode()`. [^source-63]

### Continuous batching kernel (5.4.0)

Continuous batching can use the new `paged_attention` kernel. [^source-64]

### Continuous batching request order (5.1.0)

Continuous batching preserves the submission order of incoming requests. [^source-65]

### Continuous-batching setup and backend migration

**Continuous batching attention backends (2026-10-huggingface-transformers-release-notes).**

In 5.19.0, use `sdpa` or `flash_attention_2` directly for continuous batching. Their `paged|` aliases are deprecated, eager attention still uses `paged|eager`, and continuous batching supports XPU. [^source-66] [^source-67]

```python
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(checkpoint, attn_implementation="sdpa")
outputs = model.generate_batch(inputs=token_id_batches)
```

**Continuous batching setup (5.15.0).**

Continuous batching can switch to a Flash Attention backend automatically. Setting its configuration on `GenerationConfig` is deprecated. [^source-68] [Configuration deprecation, #47291](https://github.com/huggingface/transformers/pull/47291)

**Continuous batching (4.57.0).**

Load a causal language model with a paged attention backend, then pass one token-ID list per request to `model.generate_batch()`. The result maps request IDs to objects with `generated_tokens`. Continuous batching supports full and sliding-window attention and is available through `transformers serve`. [^source-69]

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

### CPU offloading for continuous batching (5.7.0)

Continuous batching can offload request state to CPU memory to free GPU capacity. [^source-70]

### OpenTelemetry removal in continuous batching (5.9.0)

Continuous batching drops its OpenTelemetry integration. [^source-71]

### Paged caches with mixed attention types (2026-09-huggingface-transformers-release-notes)

Continuous batching in 5.18.0 supports caching models whose layers use different attention types. [^source-72]

### Paged KV caches on CPU (5.1.0)

Paged KV cache support now extends to CPU. [^source-73]

### Per-request sampling in continuous batching (5.7.0)

Requests in the same continuous batch can use different sampling settings. The continuous-batching path also drops the stale warning about `num_return_sequences`. [^source-74]

### Tensor parallelism in continuous batching (5.9.0)

Continuous batching can run tensor-parallel models across devices. [^source-75]

## Serving routes, requests, responses, and CLI

### Audio and video serving inputs (5.6.0)

The serving API now accepts audio and video inputs for checkpoints that support those modalities. [^source-76]

### Chat CLI generation settings (4.52.1)

Use `transformers chat` with the checkpoint as the first positional argument. Pass generation settings as additional `key=value` arguments interpreted through `GenerationConfig`.

```sh
transformers chat "$checkpoint" do_sample=False max_new_tokens=10
```

### Chat response parsing (5.15.0)

Serving uses one parser for tool calls, reasoning, and content in both streamed and complete responses. Inline tool-call arguments are typed according to the called tool's JSON Schema. [^source-77] [Argument types, #47529](https://github.com/huggingface/transformers/pull/47529)

### CLI without serving dependencies (5.13.0)

The `transformers` CLI can run commands that do not need the optional `serve` extra without installing it. [^source-78]

### GGUF in the chat CLI (2026-09-huggingface-transformers-release-notes)

The serving path used by `transformers chat` can load GGUF models in 5.18.0. [^source-79]

### Legacy response schema (5.15.0)

The old `response_schema` is deprecated. Serving supports `response_template` for response parsing. [Schema deprecation, #47320](https://github.com/huggingface/transformers/pull/47320) [Serving templates, #47626](https://github.com/huggingface/transformers/pull/47626)

### Legacy text completion endpoint (5.6.0)

`transformers serve` accepts legacy text completion requests at `POST /v1/completions`. Send the prompt in the `prompt` field. [^source-80]

### Local inference server (4.54.0)

Run `transformers serve` to start the local server split out of `transformers chat`. It supports text and vision-language inference and exposes `/v1/chat/completions`, `/v1/responses`, `/v1/audio/transcriptions`, and `/v1/models`. [^source-81]

### Model ownership in serving responses (5.9.0)

Read `owned_by` as a string on each model returned by `GET /v1/models`. [^source-82]

### Requests to a pinned server (5.6.0)

When the server is pinned to a model, a request naming a different model returns HTTP 400. Use the pinned model ID in the request. [^source-83]

### Serving CLI options (5.6.0)

`transformers serve` exposes `--compile` and `--model-timeout` for compilation and model timeout configuration. [^source-84]

### Serving response fields (5.13.0)

Serving preserves fields defined on Pydantic subclasses when serializing responses. [^source-85]

### Tool-call history in serving (5.6.0)

The server forwards `tool_calls` and `tool_call_id` from conversation history to the processor and uses `parse_response()` to parse generated tool calls. [^source-86]

## Evidence locators

[^source-1]: Cache removals, #49605: `sources/2026-10-huggingface-transformers-release-notes.md#breaking-changes-1`.
[^source-2]: Cache API, #46862 and #46892: `sources/transformers-5.13.0-github-releases.md#cache`.
[^source-3]: Cache capacity, #39737: `sources/transformers-4.55.0-release.md#bugfixes-and-improvements`.
[^source-4]: Cache migration, #50585 and #50730: `sources/2026-11-huggingface-transformers-release-notes.md#breaking-changes-1`.
[^source-5]: Cache subclass API, #50585: `sources/2026-11-huggingface-transformers-release-notes.md#breaking-changes-1`.
[^source-6]: Remote-code compatibility, #51085: `sources/2026-11-huggingface-transformers-release-notes.md#vllm-related`.
[^source-7]: Cache initialization: `sources/transformers-4.56.0-release.md#explicit-cache-initialization`.
[^source-8]: Keyword change, #39956: `sources/transformers-4.56.0-release.md#bugfixes-and-improvements`.
[^source-9]: Breaking changes: `sources/transformers-4.54.0-release.md#breaking-changes`.
[^source-10]: Forward signatures: `sources/transformers-5.4.0-release.md#breaking-changes`.
[^source-11]: Generation compatibility: `sources/transformers-5.4.0-release.md#generation`.
[^source-12]: Input preparation, #44226 and #44130: `sources/transformers-5.3.0-release.md#generation`.
[^source-13]: Generation fix, #39300: `sources/transformers-4.55.0-release.md#bugfixes-and-improvements`.
[^source-14]: Breaking change, #47720: `sources/transformers-5.15.0-github-releases.md#breaking-changes`.
[^source-15]: Constructor change, #40100: `sources/transformers-4.56.0-release.md#bugfixes-and-improvements`.
[^source-16]: Cache lifetime, #47731: `sources/transformers-5.15.0-github-releases.md#generation`.
[^source-17]: Assisted decoding, #47361: `sources/transformers-5.14.1-github-releases.md#patch-release-v5141-1`.
[^source-18]: Index caching, #45424: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-19]: Cross-attention cache and gated-delta forward, #45540 and #45513: `sources/transformers-5.7.0-release.md#attention`.
[^source-20]: Cache option, #46965: `sources/transformers-5.14.0-github-releases.md#bugfixes-and-improvements`.
[^source-21]: Cache API removal, #43814: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-22]: Hybrid model support: `sources/transformers-5.3.0-release.md#olmohybrid`.
[^source-23]: KV cache changes: `sources/transformers-4.54.0-release.md#kv-caching`.
[^source-24]: Key/value sharing, #45312 and #45489: `sources/transformers-5.6.0-release.md#cache`.
[^source-25]: Cache migration, #44950: `sources/transformers-5.5.0-release.md#breaking-changes`.
[^source-26]: Cache compatibility, #48082: `sources/2026-09-huggingface-transformers-release-notes.md#cache`.
[^source-27]: Cache initialization, #48178: `sources/2026-10-huggingface-transformers-release-notes.md#cache`.
[^source-28]: Prefill, #47094: `sources/transformers-5.14.0-github-releases.md#kernels`.
[^source-29]: Position bias, #47359: `sources/transformers-5.14.1-github-releases.md#patch-release-v5141-1`.
[^source-30]: Generation cache change, #43679: `sources/transformers-5.1.0-release.md#breaking-changes`.
[^source-31]: Dynamic cache: `sources/transformers-4.56.0-release.md#cache`.
[^source-32]: Checkpoint defaults: `sources/transformers-4.56.0-release.md#saner-hub-defaults-for-hybrid-cache-implementation`.
[^source-33]: Rollback support, #47447: `sources/transformers-5.15.0-github-releases.md#generation`.
[^source-34]: Cache compatibility, #46914: `sources/transformers-5.13.0-github-releases.md#attention`.
[^source-35]: Cache support, #49415 and #50864: `sources/2026-11-huggingface-transformers-release-notes.md#cache-1`.
[^source-36]: Static cache support, #39773: `sources/transformers-4.55.0-release.md#bugfixes-and-improvements`.
[^source-37]: Force and suppress, #47511: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements`.
[^source-38]: Prefix constraints, #48927: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-39]: CPU generation inputs, #46590 and #46675: `sources/transformers-5.13.0-github-releases.md#generation`.
[^source-40]: Input casting, #49731: `sources/2026-10-huggingface-transformers-release-notes.md#patch-release-v5202`.
[^source-41]: Generation inputs, #46049: `sources/transformers-5.9.0-release.md#generation`.
[^source-42]: Variant support, #45927: `sources/transformers-5.9.0-release.md#bugfixes-and-improvements`.
[^source-43]: Token ID requirement, #45389: `sources/transformers-5.9.0-release.md#bugfixes-and-improvements`.
[^source-44]: Generation validation, #46937: `sources/transformers-5.13.0-github-releases.md#generation`.
[^source-45]: Beam search, #46819: `sources/transformers-5.13.0-github-releases.md#generation`.
[^source-46]: Breaking changes, #40495 and #40518: `sources/transformers-4.57.0-release.md#breaking-changes`.
[^source-47]: Hybrid generation, #46741: `sources/transformers-5.13.0-github-releases.md#generation`.
[^source-48]: Candidate generator API, #48982: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-49]: Generation change: `sources/transformers-4.53.0-release.md#bugfixes-and-improvements`.
[^source-50]: Release notes, #47877: `sources/transformers-releases-through-5.15.1.md`.
[^source-51]: Removed decoding strategies: `sources/transformers-4.56.0-release.md#remove-decoding-strategies`.
[^source-52]: Drafting helpers, #49544: `sources/2026-10-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-53]: Greedy decoding fix, #46936: `sources/transformers-5.14.0-github-releases.md#generation`.
[^source-54]: Release notes, #48007: `sources/transformers-releases-through-5.15.1.md`.
[^source-55]: Release notes, #48015: `sources/transformers-releases-through-5.15.1.md`.
[^source-56]: Generation support, #46229: `sources/transformers-5.14.0-github-releases.md#generation`.
[^source-57]: Prompt lookup, #46790: `sources/transformers-5.13.0-github-releases.md#generation`.
[^source-58]: Import fix, #40480: `sources/transformers-4.57.0-release.md#bugfixes-and-improvements`.
[^source-59]: Assistant integration: `sources/transformers-5.8.0-release.md#gemma-4-assistant`.
[^source-60]: Verification, #45979: `sources/transformers-5.14.0-github-releases.md#generation`.
[^source-61]: Batch generation, #45943: `sources/transformers-5.9.0-release.md#bugfixes-and-improvements`.
[^source-62]: Long-sequence handling, #45530: `sources/transformers-5.7.0-release.md#generation`.
[^source-63]: Inference mode, #50863: `sources/2026-11-huggingface-transformers-release-notes.md#continuous-batching`.
[^source-64]: Kernel support, #44379: `sources/transformers-5.4.0-release.md#kernels`.
[^source-65]: Request ordering, #43626: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-66]: Backend migration, #49112 and #49101: `sources/2026-10-huggingface-transformers-release-notes.md#breaking-changes`.
[^source-67]: XPU support, #49156: `sources/2026-10-huggingface-transformers-release-notes.md#bugfixes-and-improvements`.
[^source-68]: Backend selection, #47330: `sources/transformers-5.15.0-github-releases.md#attention`.
[^source-69]: Release example: `sources/transformers-4.57.0-release.md#continuous-batching`.
[^source-70]: Request offloading, #45184: `sources/transformers-5.7.0-release.md#bugfixes-and-improvements`.
[^source-71]: Instrumentation removal, #45984: `sources/transformers-5.9.0-release.md#bugfixes-and-improvements`.
[^source-72]: Continuous batching cache, #47809: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-73]: CPU cache, #42869: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-74]: Sampling, #45553 and #45582: `sources/transformers-5.7.0-release.md#generation`.
[^source-75]: Tensor parallelism, #45821: `sources/transformers-5.9.0-release.md#bugfixes-and-improvements`.
[^source-76]: Multimodal serving, #45220: `sources/transformers-5.6.0-release.md#serve`.
[^source-77]: Serving parser, #46267: `sources/transformers-5.15.0-github-releases.md#serve`.
[^source-78]: CLI dependencies, #46473: `sources/transformers-5.13.0-github-releases.md#serve`.
[^source-79]: Chat CLI loading, #49031: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-80]: Completions endpoint, #44558: `sources/transformers-5.6.0-release.md#serve`.
[^source-81]: Server routes: `sources/transformers-4.54.0-release.md#transformers-serve`.
[^source-82]: Response schema, #46006: `sources/transformers-5.9.0-release.md#bugfixes-and-improvements`.
[^source-83]: Model mismatch, #45443: `sources/transformers-5.6.0-release.md#serve`.
[^source-84]: Serving options, #45174: `sources/transformers-5.6.0-release.md#serve`.
[^source-85]: Response serialization, #46680: `sources/transformers-5.13.0-github-releases.md#serve`.
[^source-86]: Tool-call handling, #45418 and #45485: `sources/transformers-5.6.0-release.md#serve`.
