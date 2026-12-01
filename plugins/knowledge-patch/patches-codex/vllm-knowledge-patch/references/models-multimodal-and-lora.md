# Models, Multimodal Processing, and LoRA

## Model extensions and loading

### Custom model forward signatures

(0.7-0.10) In 0.8, remove `kv_cache` and `attn_metadata` from custom model `forward` signatures. The attention backend reads both from `forward_context`.

### Multimodal model extensions

(0.7-0.10) For V1 support in 0.7, implement the merged multimodal processor and the model's `get_*_embeddings` hooks. Version 0.8 deprecates the legacy input mapper for out-of-tree multimodal models.

### Restricted checkpoint loading

(0.11-0.14) Version 0.14 switches affected checkpoint load paths to `torch.load(..., weights_only=True)`, which can reject files that require reconstructing Python objects.

### Hidden-state extraction for hybrid attention

(0.22.0) The `extract_hidden_states` method now works with hybrid-attention models. [#39949](https://github.com/vllm-project/vllm/pull/39949)

### Model-class overrides

(0.25.0) Use `model_class_overrides` to override model class selection when testing an implementation. [#47148](https://github.com/vllm-project/vllm/pull/47148)

### Repository ID resolution offline

With `HF_HUB_OFFLINE` enabled, the engine resolves model and tokenizer repository IDs to local paths using their respective revisions. Object-storage URIs skip this lookup.

## Pooling and diffusion models

### Pooling across tasks

(0.7-0.10) Version 0.10 lets a single model serve multiple pooling tasks with multiple poolers and dynamically configurable pooling parameters.

### Diffusion language models

(0.24.0) Diffusion language models are supported, including a CPU execution path. [#45163](https://github.com/vllm-project/vllm/pull/45163), [#45690](https://github.com/vllm-project/vllm/pull/45690)

### Diffusion decoder compatibility

(0.23-0.26) Version 0.24 adds structured-output guardrails for diffusion decoders, and 0.25 adds tensor parallelism for a supported diffusion language model. [#45468](https://github.com/vllm-project/vllm/pull/45468), [0.25 model support](https://github.com/vllm-project/vllm/releases/tag/v0.25.0#model-support)

## Transformers modeling backend

### Audio through the Transformers modeling backend

(0.27.0) The Transformers modeling backend can serve supported audio models. [#39330](https://github.com/vllm-project/vllm/pull/39330)

### Model-loading dependencies and backend

(0.28.0) The release updates Transformers to 5.15.0 and `huggingface-hub` to 1.27.0. The Transformers modeling backend now supports MLA and logit softcapping. [#51668](https://github.com/vllm-project/vllm/pull/51668), [#51422](https://github.com/vllm-project/vllm/pull/51422), [#48250](https://github.com/vllm-project/vllm/pull/48250), [#52173](https://github.com/vllm-project/vllm/pull/52173)

### Video through the Transformers modeling backend

(2026-10-vllm-release-notes) The Transformers modeling backend now accepts video inputs. [#57441](https://github.com/vllm-project/vllm/pull/57441)

## Multimodal media identity and caching

### Multimodal media UUIDs

(0.11-0.14) Version 0.11 lets callers associate media with UUIDs and omit the media payload on a later request that has a cached entry for the UUID.

### Media URL caching

(0.19-0.22) Version 0.20 makes caching content fetched from media URLs available through opt-in `VLLM_MEDIA_CACHE` configuration.

### Multimodal input configuration

(0.27.0) The CLI can select the multimodal hashing algorithm, and PyNvVideoCodec decoder concurrency is configurable. Base64 media data URLs can include RFC 2397 media-type parameters before `;base64`. [#49686](https://github.com/vllm-project/vllm/pull/49686), [#49753](https://github.com/vllm-project/vllm/pull/49753), [#48973](https://github.com/vllm-project/vllm/pull/48973)

### Video cache keys

From 0.27, video hashing uses the original source bytes. Re-encoding a clip can change its multimodal cache key even when the visible content stays the same. [#49607](https://github.com/vllm-project/vllm/pull/49607)

### Image mode on load

Version 0.27 preserves the original image mode when loading through `ImageIO`. Preprocessing code that requires RGB should convert the image explicitly. [#49159](https://github.com/vllm-project/vllm/pull/49159)

### Chunked prefill for vision-language prompts

V1 supports prefilling the text in a vision-language prompt across multiple scheduling steps. Its encoder cache keeps the vision embeddings available across those steps, so the image only needs to be encoded once for that prefill. [V1 architecture](https://vllm.ai/blog/2025-01-27-v1-alpha-release)

## Multimodal encoders and prompt inputs

### Automatic video loader selection

(0.23-0.26) Version 0.23 automatically selects the registered video loader for a vision-language model. [#44126](https://github.com/vllm-project/vllm/pull/44126)

### Vision encoder parallelism fallback

(0.23-0.26) The multimodal vision transformer falls back to data parallelism when tensor parallelism is unavailable. [#49046](https://github.com/vllm-project/vllm/pull/49046)

### Multimodal encoder settings

`--mm-encoder-only` selects encoder-only mode, and `--mm-encoder-tp-mode`, `--mm-encoder-attn-backend`, and `--mm-encoder-attn-dtype` configure the encoder independently. Use `--mm-encoder-fp8-scale-path` to load FP8 scales or `--mm-encoder-fp8-scale-save-path` to save them.

### Multimodal inputs on the Python frontend

(2026-09-vllm-release-notes) The Python frontend accepts video embeddings, and preprocessing honors modality-scoped `mm_processor_kwargs`. [#54242](https://github.com/vllm-project/vllm/pull/54242), [#53808](https://github.com/vllm-project/vllm/pull/53808)

## Video decoders and media validation

### Video decoding backends

(0.25.0) TorchCodec is available as a video decoder. Configure GPU video backends at deployment time because requests can no longer select them. [#46609](https://github.com/vllm-project/vllm/pull/46609), [#47259](https://github.com/vllm-project/vllm/pull/47259)

### Unprocessable image URLs

(0.25.0) Image URLs that the server cannot process now return HTTP 422. [#47165](https://github.com/vllm-project/vllm/pull/47165)

### DeepStream video decoding

(0.26.0) Video deployments can use DeepStream as a decoding backend. [#42424](https://github.com/vllm-project/vllm/pull/42424)

### TorchCodec and system FFmpeg

From 0.25.1, a missing system FFmpeg installation surfaces as a runtime error when TorchCodec is used. Servers that use another decoder can start even when TorchCodec is installed and FFmpeg is missing. [#47888](https://github.com/vllm-project/vllm/pull/47888)

### Video decoder migration

(2026-09-vllm-release-notes) The PyAV video decoder backend is removed. Switch affected deployments to OpenCV or TorchCodec. [#54231](https://github.com/vllm-project/vllm/pull/54231)

### Multimodal media validation

(2026-10-vllm-release-notes) Untrusted image inputs are restricted to allowlisted raster formats, which excludes EPS/PostScript and WMF. Shared-memory multimodal cache handles are signed and invalid handles are rejected. [#60022](https://github.com/vllm-project/vllm/pull/60022), [#59357](https://github.com/vllm-project/vllm/pull/59357)

## LoRA adapter discovery, loading, and targeting

### LoRA adapter discovery and formats

(0.7-0.10) Version 0.9 adds a local-directory LoRA resolver plugin for installations that resolve adapters from disk.

(0.15-0.18) Version 0.16 adds a model-hub LoRA resolver, and 0.17 can load quantized adapters such as QLoRA directly. Version 0.18 adds LoRA support for a speech recognition backend.

### LoRA module selection and expert parallelism

(0.19-0.22) In 0.19, run `vllm serve "$MODEL" --enable-lora --lora-target-modules "$TARGET_MODULE"` to restrict LoRA to a selected module. Version 0.21 adds initial expert-parallel support for LoRA, and 0.22 allows 2D and 3D MoE adapters to coexist.

### LoRA adapter loading

(2026-10-vllm-release-notes) LoRA loading applies PEFT `rank_pattern` and `alpha_pattern` and rejects unsupported PEFT features. Migrate LoRA adapters away from Tensorizer, whose LoRA support was removed. [#59801](https://github.com/vllm-project/vllm/pull/59801), [#60225](https://github.com/vllm-project/vllm/pull/60225), [#60024](https://github.com/vllm-project/vllm/pull/60024)

## LoRA kernels and generation heads

### LoRA with fused MoE

(0.11-0.14) Version 0.12 supports `--fully-sharded-loras` for fused MoE. Version 0.13 adds MoE LoRA support for AWQ Marlin and GPTQ Marlin checkpoints, and 0.14 makes Marlin the default MXFP4 LoRA backend.

### FP32 generation head

(0.23-0.26) In 0.26, use `head_dtype` to select FP32 for the generation head (`lm_head`). This also works with LoRA. [#48390](https://github.com/vllm-project/vllm/pull/48390), [0.26 highlights](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#highlights)

### BF16 MoE LoRA

(0.23-0.26) FlashInfer supports LoRA inference for BF16 mixture-of-experts models. [#48632](https://github.com/vllm-project/vllm/pull/48632)
