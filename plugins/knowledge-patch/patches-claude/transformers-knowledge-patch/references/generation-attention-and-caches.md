# Generation, attention, and caches

Guidance is grouped by task. Item attributions identify the release context;
merged entries retain distinct behavior for the versions stated.

## Cache interfaces and lifetime

### Cache API removals

*2026-10-huggingface-transformers-release-notes.*

Transformers 5.20.0 removes deprecated methods from `cache_utils.py`. Migrate custom generation code that still calls them to the current cache API.

### Cache capacity queries

*5.13.0.*

Use `get_max_length()` to query cache capacity. The cache API consolidates older capacity getters and properties into this method.

*4.55.0.*

`Cache.max_cache_len` reports the maximum layer capacity for a hybrid cache, which can exceed an individual sliding-window layer's capacity.

### Cache objects, keyword migration, and custom subclasses

*2026-11-huggingface-transformers-release-notes.*

In 5.24.0, use `cache` in model calls, `generate()`, `prepare_inputs_for_generation()`, masking utilities, and model outputs, and upgrade to `peft>=0.22.0` for PEFT integration. The legacy names `past_key_values` and `cache_params` warn and remain accepted until 5.40.0 in `forward()` and `prepare_inputs_for_generation()` and until 6.0.0 in `generate()`, with a `ValueError` when combined with `cache`.

```python
outputs = model(input_ids, cache=cache, use_cache=True)
cache = outputs.cache
```

*2026-11-huggingface-transformers-release-notes.*

In 5.24.0, custom `Cache.update()` overrides must accept the keyword argument in `cache.update(key_states, value_states, layer_idx, kwargs=kwargs)`, and legacy output field names still work for reads and construction. Version 5.24.1 improves compatibility with remote code that uses the old cache names.

*4.56.0; release section: `explicit-cache-initialization`.*

Cache-enabled forward calls return a `Cache` object, matching generation. Use the plural keyword `past_key_values` when passing a cache back to the model.

*4.51.0.*

`LlamaForCausalLM` drops support for legacy tuple caches in `past_key_values`. Use a `Cache` object such as `DynamicCache` when supplying the cache explicitly.

### Caching on non-generative models

*4.54.0.*

Models without generation support no longer use a KV cache.

### Encoder-decoder cache splitting

*5.2.0.*

`EncoderDecoderCache.batch_split()` has been removed.

### Generation input preparation and cache positions

*5.4.0.*

Drop `cache_position` from direct `forward()` calls to affected built-in models and from their `generate()` calls. Generation retains a compatibility path for remote-code models that still expect it.

*5.3.0.*

`generate()` passes the full `input_ids` sequence to `prepare_inputs_for_generation()`. Update custom overrides that depend on `cache_position` to slice generation inputs, since input preparation no longer uses it.

*4.55.0.*

`model.generate()` accepts a tensor passed as `cache_position`.

### Hybrid KV caches

*4.54.0; release section: `kv-caching`.*

A single KV cache can combine layers with different attention types. Use `CacheProcessor` to customize cache quantization or offloading.

### Native state-space and hybrid caches

*5.5.0.*

Replace custom cache workarounds with the library’s native cache classes for state-space models and for hybrids that combine state-space and attention layers.

### Per-layer cache settings

*2026-10-huggingface-transformers-release-notes.*

In 5.19.0, `DynamicCache` and `StaticCache` initialize each layer from its own model configuration. Heterogeneous layers can use different sliding windows, attention chunk sizes, convolution states, and attention head counts.

### Relative cache cropping

*5.15.0.*

`cache.crop()` now takes a strictly negative offset. To migrate a call that passed a target length, subtract the current sequence length from that target and call `crop()` only when the result is negative.

```python
offset = target_length - cache.get_seq_length()
if offset < 0:
    cache.crop(offset)
```

### Static cache constructor

*4.56.0.*

The positional argument order for `StaticCache` changed. Use keyword arguments when constructing the cache.

```python
from transformers import StaticCache

cache = StaticCache(config=model.config, max_cache_len=context_limit)
```

### Static cache lifetime

*5.15.0.*

A static cache created by `generate()` now belongs to the individual call. Manage an explicit cache if later calls need to reuse it.

## Cache behavior and architecture compatibility

### Assisted decoding with encoder–decoder caches

*5.14.0.*

The 5.14.1 patch fixes assisted decoding for models that use `EncoderDecoderCache` and for OlmoHybrid.

### Assisted generation restrictions

*5.13.0.*

The affected short-convolution checkpoints now reject assisted generation in both their dense and mixture-of-experts variants. Use unassisted generation for these stateful checkpoints.

### Beam search for state-space checkpoints

*5.13.0.*

Beam search works again for the affected state-space models.

### Cache support for sparse attention

*5.6.0.*

The long-context sparse-attention architecture introduced in 5.2 now supports `IndexCache`.

### Cached attention forwards

*5.7.0.*

The affected encoder–decoder family can reuse its cross-attention cache for long inputs. The gated-delta linear-attention hybrid can process multiple new tokens in a single forward pass with an existing cache.

### Chunked prefill and speculative decoding for state-space hybrids

*5.13.0.*

The five affected hybrid architectures with second-generation state-space blocks can use chunked prefill and speculative decoding.

### Compilable caches for multimodal generation

*5.16.0.*

The two affected audio-video generation integrations now work with a compilable cache. [Cache compatibility, #47872](https://github.com/huggingface/transformers/pull/47872)

### Disabling the cache for DeepSeek V4

*5.14.0.*

DeepSeek V4 forward calls honor `use_cache=False`.

```python
outputs = model(**inputs, use_cache=False)
```

### Hybrid attention caching

*5.3.0; release section: `olmohybrid`.*

The new hybrid decoder interleaves full and linear attention layers. Its cache holds both attention keys and values and the recurrent state of the linear attention layers.

### Key/value sharing with the cache disabled

*5.6.0.*

The two affected multimodal families now share key/value states across layers even with `use_cache=False`.

### Non-static caches for real-time speech recognition

*2026-09-huggingface-transformers-release-notes.*

The real-time speech generation integration in 5.17.0 accepts compatible non-static cache implementations.

### Padding masks during cached recurrent inference

*github-releases.*

In 5.15.0, hybrid models apply recurrent-layer padding masks when continuing from a cache, including during chunked prefill. [Padding mask handling, #47087](https://github.com/huggingface/transformers/pull/47087)

### SDPA prefill with a static cache

*5.14.0.*

SDPA can dispatch prefill to the FlashAttention kernel when using `StaticCache`. Use 5.14.1 for the fix to unpadded SDPA prefill with a static cache and `position_bias`, as used by Inkling.

### Sliding-window cache enforcement

*5.1.0.*

`generate()` now applies the configured sliding window to models that previously initialized their cache without the model config. Outputs can change for sequences that extend past the window.

### Sliding-window cache wraparound

*github-releases.*

Transformers 5.16.0 corrects an off-by-one error when the sliding-window cache wraps around. Long generations that exceed the cache window can produce different outputs after upgrading. [Cache indexing, #47708](https://github.com/huggingface/transformers/pull/47708)

### Sliding-window caches by default

*4.56.0; release section: `saner-hub-defaults-for-hybrid-cache-implementation`.*

Generation ignores `cache_implementation="hybrid"` when it comes from the checkpoint. The default dynamic cache retains only the states needed by sliding-window or chunked attention layers.

### Sliding-window speculative decoding

*5.15.0.*

Sliding-window cache layers can roll back rejected draft tokens, enabling those layers to participate in speculative decoding.

### Speculative decoding and left padding for speech

*5.16.0.*

Speech speculative decoding preserves cleared token-suppression settings and avoids corrupting the cache. Long-form generation also computes decoder positions correctly for left-padded batches. [Suppression, #48108](https://github.com/huggingface/transformers/pull/48108) [Cache, #48000](https://github.com/huggingface/transformers/pull/48000) [Positions, #48028](https://github.com/huggingface/transformers/pull/48028)

### Static cache with Flash Attention

*5.13.0.*

Flash Attention can be paired with `StaticCache` again.

### Static caches for assisted decoding

*2026-11-huggingface-transformers-release-notes.*

In 5.24.0, assisted generation can use `cache_implementation="static"` with an assistant model, and generation can use a static cache with flex attention.

### Static caches for vision encoder-decoder generation

*4.55.0.*

Vision encoder-decoder models support `model.generate(pixel_values, cache_implementation="static")`.

## Attention selection, masks, and position inputs

### Additional attention backends

*4.53.0; release section: `flash-attention-3`.*

Flash Attention 3 is available on supported models, and FlexAttention support has been restored for encoder-decoder models.

### Attention backends for relative-position encoder–decoders

*5.15.0.*

The affected encoder–decoder family now supports SDPA and other backends through `ALL_ATTENTION_FUNCTIONS`. Pass `attn_implementation="eager"` when loading a checkpoint to preserve the previous attention path. [Breaking change, #47014](https://github.com/huggingface/transformers/pull/47014)

### Attention interface for the masked-language encoder

*5.1.0.*

`ModernBertConfig` supports backend selection through the shared attention interface, including registered implementations.

### Attention mask imports

*2026-11-huggingface-transformers-release-notes.*

In 5.24.0, `modeling_attn_mask_utils.py` was removed, so migrate callers of its mask helpers to `transformers.masking_utils`. The 5.24.1 patch restores the legacy module for remote-code compatibility.

### Attention mask sizing

*5.2.0.*

The shared attention mask interface applies across models, and eager attention uses the supplied mask as-is. When passing a prebuilt mask, make it broadcastable to the attention scores at the actual query and key lengths.

### Attention-mask visualization

*4.50.0.*

`AttentionMaskVisualizer` loads the model and tokenizer for `model_id` and displays the attention mask for the supplied prompt. Use `suffix=` to supply a separate suffix for inputs that support it.

```python
from transformers.utils.attention_visualizer import AttentionMaskVisualizer

visualizer = AttentionMaskVisualizer(model_id)
visualizer("Show the attention mask for this prompt.")
```

### Attention-only configurations of a hybrid model

*5.7.0.*

The affected hybrid state-space architecture now accepts configurations made entirely of attention layers.

### Bidirectional attention

*5.1.0.*

Bidirectional attention can now be enabled across model architectures.

### Custom attention kernels on wrapper models

*4.55.0.*

Wrapper models can select a custom kernel through `attn_implementation`.

### Custom attention registration

*4.51.0.*

`AttentionInterface` supports registering custom attention functions. Models that use the interface can select a registered function by name through `attn_implementation`.

### Encoder masks in decoder cross-attention

*5.16.0.*

The affected decoder now applies `encoder_attention_mask` in cross-attention, so encoder padding can be masked. [Mask handling, #47946](https://github.com/huggingface/transformers/pull/47946)

### Explicit attention backend selection

*4.53.0.*

Setting `output_attentions=True` with an incompatible attention backend now raises a configuration error. Select `attn_implementation="eager"` when you need attention weights and your backend cannot return them. Automatic fallback to eager attention has been removed.

### Flash Attention 2 fallback on ROCm

*2026-10-huggingface-transformers-release-notes.*

In 5.20.0, `attn_implementation="flash_attention_2"` can use AITER on ROCm when `flash-attn` is absent.

### Flash Attention behavior

*4.56.0; release section: `fix-sliding-window-in-flash-attention`.*

Flash Attention uses the configured sliding-window size when the starting context is longer than the window and supports bidirectional attention. Flash Attention 2 can also continue generation from an existing cache.

### Flash Attention default for the masked-language encoder

*5.2.0.*

The masked-language encoder that adopted the shared attention interface in 5.1 now requires explicit backend selection to use Flash Attention. Set `attn_implementation` when loading a compatible checkpoint.

### Flash Attention dispatch by hardware

*2026-09-huggingface-transformers-release-notes.*

In 5.18.0, the default Flash Attention implementation depends on the hardware. Flash Attention 3 for the `gpt_oss` architecture on ROCm routes to `aiter-flash-attn`.

### Flash Attention versions

*5.4.0.*

Flash Attention 2 requires version 2.3.3 or later. Transformers adds initial Flash Attention 4 support with a fallback through the kernels integration.

### FlexAttention on PyTorch 2.5.1

*4.54.0.*

This release fixes FlexAttention incompatibilities with PyTorch 2.5.1.

### Metal attention for personal-information filtering

*github-releases.*

The personal-information detection model can use the `metal-flash-sdpa` kernel on MPS in 5.15.0. [MPS kernel support, #46740](https://github.com/huggingface/transformers/pull/46740)

### Nested encoder attention settings

*5.1.0.*

Selecting an attention implementation for the encoder-decoder model now also applies it to `config.encoder.text_config`.

### One-dimensional Flash Attention positions

*5.1.0.*

The Flash Attention utilities accept one-dimensional `position_ids`.

### Rotary function calls in custom attention

*5.6.0.*

Inside an attention module, replace `self.rotary_fn(...)` with a direct call to the rotary function, `rotary_fn(...)`. Kernel registration no longer supplies the instance attribute.

### Rotary kernel availability

*2026-10-huggingface-transformers-release-notes.*

In 5.20.0, the Hub rotary kernel is used only for CUDA inference. Training uses the regular implementation to avoid incorrect gradients.

### Runtime attention selection from the Hub

*4.54.0.*

On supported models, `set_attn_implementation()` switches the attention backend after loading. Pass a Hub kernel repository to fetch the build compatible with the runtime.

```python
model.set_attn_implementation("kernels-community/flash-attn3")
```

### SDPA for speech models

*5.16.0.*

The affected speech encoders and speech translation models now accept `attn_implementation="sdpa"` when loading a checkpoint.

### SDPA for wrapped vision models

*5.16.0.*

`TimmWrapper` now declares SDPA support, so wrapped checkpoints can use `attn_implementation="sdpa"`. [Wrapper support, #47939](https://github.com/huggingface/transformers/pull/47939)

### Sliding-window masking for image tokens

*5.13.0.*

The two affected generations of multimodal checkpoints now apply local sliding-window boundaries to bidirectional attention between image tokens. The same image and prompt can produce different outputs after upgrading.

### Vision rotary embeddings

*2026-09-huggingface-transformers-release-notes.*

In 5.17.0, custom vision models with their own 2D or 3D RoPE grid interleaving need to migrate their frequency computation to the shared implementation in `modeling_rope_utils.py`.

## Decoding strategies and generation inputs

### Beam search strategy removals

*4.57.0.*

`generate()` no longer provides built-in group beam search or constrained beam search.

### Conflicting generation constraints

*2026-09-huggingface-transformers-release-notes.*

Generation raises when the same token is both forced and suppressed in 5.17.0. In 5.18.0, `prefix_allowed_tokens_fn` can override a model-supplied `-inf` score, and unsatisfiable constraints raise an exception.

### CPU inputs during generation

*5.13.0.*

Generation can keep its input tensors on CPU while the model runs on the accelerator. This avoids retracing on Neuron and TPU devices.

### Custom candidate generators

*2026-09-huggingface-transformers-release-notes.*

Custom candidate generators for assisted decoding in 5.18.0 can omit `update_candidate_strategy`.

### Custom generation arguments

*4.53.0.*

`generate()` consumes `custom_generate` and `trust_remote_code` during dispatch. Custom decoding implementations no longer receive these arguments.

### DFlash with automatic device placement

*5.15.1.*

DFlash speculative decoding now places candidate tokens on the correct device when the model is loaded with `device_map="auto"`.

### DoLa and contrastive search

*4.56.0; release section: `remove-decoding-strategies`.*

Both decoding strategies now load through `custom_generate`. Use `transformers-community/dola` for DoLa and `transformers-community/contrastive-search` for contrastive search.

```python
output = model.generate(
    **inputs,
    custom_generate="transformers-community/contrastive-search",
    trust_remote_code=True,
    penalty_alpha=0.6,
    top_k=4,
)
```

### External multi-token prediction drafting

*2026-10-huggingface-transformers-release-notes.*

In 5.20.0, frameworks that manage their own drafting loop can use the `MtpModel` helpers for multi-token prediction.

### Generation input types

*2026-10-huggingface-transformers-release-notes.*

In 5.20.2, `generate()` preserves the original types of entries passed through `prepare_inputs_for_generation()`. This restores compatibility with multimodal inputs whose original types were lost during preparation.

### Greedy assisted decoding across tokenizers

*5.14.0.*

Assisted generation can use different tokenizers for the target and assistant during greedy decoding (`do_sample=False`).

### Logits for sampled speculative decoding

*5.15.1.*

With `do_sample=True`, candidate generators now align their logits with the distribution used to sample draft tokens.

### MTP configuration without `mlp_layer_types`

*5.15.1.*

Multi-token prediction (MTP) decoding works with configurations that omit `mlp_layer_types`.

### Multi-token prediction decoding

*5.14.0.*

Generation supports multi-token prediction (MTP) decoding on compatible models.

### Multimodal inputs during generation

*5.15.0.*

`prepare_inputs_for_generation()` now drops multimodal inputs after prefill for the affected models. Custom generation overrides can rely on the shared input preparation for that step. [Input preparation, #47622](https://github.com/huggingface/transformers/pull/47622)

### Per-layer inputs in generation

*5.9.0.*

All variants of the affected multimodal family expose `per_layer_inputs`. Generation accepts it alongside precomputed `inputs_embeds`.

```python
output_ids = model.generate(inputs_embeds=prompt_embeddings, per_layer_inputs=layer_inputs)
```

### Prompt lookup without an EOS token

*5.13.0.*

Prompt lookup decoding works with generation configurations that omit the EOS token.

### Relative imports in custom generation

*4.57.0.*

Repository-hosted custom generation code can use relative imports to load sibling modules.

### Repository-hosted generation methods

*4.52.1.*

Pass a generation repository to `model.generate` to use its decoding implementation for that call. Set `trust_remote_code=True` to authorize running the repository's code.

```python
output = model.generate(
    **inputs, custom_generate=generation_repo, trust_remote_code=True
)
```

### Speculative decoding with a shared KV cache

*5.8.0; release section: `gemma-4-assistant`.*

A compatible text-only assistant can draft multiple tokens for the target during speculative decoding. It reuses the KV cache populated by the target model.

### Static ensemble verification

*5.14.0.*

Lossy speculative decoding supports static ensemble verification, which can accept more draft tokens.

### Token IDs for repetition penalties

*5.9.0.*

Supply `input_ids` when enabling a repetition penalty. Leave the penalty disabled for prompts available only as embeddings.

## Rotary configuration

### Original context length for YaRN

*4.51.0.*

YaRN accepts `original_max_position_embeddings` as an optional key in `rope_scaling`. Set it to the original context length when that differs from the extended context length.

### Rotary embedding parameters

*5.0.0.*

Rotary settings now live under `config.rope_parameters`, as in `config.rope_parameters["rope_theta"]` and `config.rope_parameters["rope_type"]`. For configs with different rotary settings per layer type, select the layer type in that dictionary first.

### Rotary scaling in remote-code configurations

*2026-10-huggingface-transformers-release-notes.*

Transformers 5.21.1 restores support for assigning `rope_scaling` during config initialization, including configurations loaded as remote code by vLLM.

### Temporal rotary scaling for still images

*5.6.0.*

The affected vision-language model now skips temporal RoPE scaling for still images.

### YaRN scaling in checkpoint conversion

*5.8.0.*

The affected checkpoint conversion script now honors YaRN's `apply_scale` setting.
