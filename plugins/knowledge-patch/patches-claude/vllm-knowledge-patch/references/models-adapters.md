# Models, Multimodal Integration, Adapters, and Lifecycle

Load the sections relevant to the task. Batch attributions identify the
scope of each claim, including defaults and interfaces that change over time.

## Model integration and loading

### Audio through the Transformers modeling backend

**Source: 0.27.0.**

The Transformers modeling backend can serve supported audio models. [#39330](https://github.com/vllm-project/vllm/pull/39330)

### Custom model forward signatures

**Source: 0.7-0.10.**

In 0.8, remove `kv_cache` and `attn_metadata` from custom model `forward` signatures. The attention backend reads both from `forward_context`.

### Diffusion decoder compatibility

**Source: 0.23-0.26.**

Version 0.24 adds structured-output guardrails for diffusion decoders, and 0.25 adds tensor parallelism for a supported diffusion language model. [#45468](https://github.com/vllm-project/vllm/pull/45468), [0.25 model support](https://github.com/vllm-project/vllm/releases/tag/v0.25.0#model-support)

### Diffusion language models

**Source: 0.24.0.**

Diffusion language models are supported, including a CPU execution path. [#45163](https://github.com/vllm-project/vllm/pull/45163), [#45690](https://github.com/vllm-project/vllm/pull/45690)

### FP32 generation head

**Source: 0.23-0.26.**

In 0.26, use `head_dtype` to select FP32 for the generation head (`lm_head`). This also works with LoRA. [#48390](https://github.com/vllm-project/vllm/pull/48390), [0.26 highlights](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#highlights)

### GGUF model locations

**Source: 0.7-0.10.**

Version 0.9 adds CUDA graph support for GGUF on V1. Version 0.10 extends GGUF model locations to include model hub repository paths and URLs.

### GGUF repository loading

**Source: 0.11-0.14.**

Version 0.12 lets a repository-backed GGUF model select a quantization variant with the model identifier form `repo_id:quant_type`.

### Hidden-state extraction for hybrid attention

**Source: 0.22.0.**

The `extract_hidden_states` method now works with hybrid-attention models. [#39949](https://github.com/vllm-project/vllm/pull/39949)

### Legacy model implementations

**Source: 0.25.0.**

Several legacy model implementations were removed. The linked changes identify which checkpoints are affected. [#46362](https://github.com/vllm-project/vllm/pull/46362), [#46605](https://github.com/vllm-project/vllm/pull/46605), [#46706](https://github.com/vllm-project/vllm/pull/46706), [#47143](https://github.com/vllm-project/vllm/pull/47143), [#47263](https://github.com/vllm-project/vllm/pull/47263), [#46806](https://github.com/vllm-project/vllm/pull/46806)

### Model-class overrides

**Source: 0.25.0.**

Use `model_class_overrides` to override model class selection when testing an implementation. [#47148](https://github.com/vllm-project/vllm/pull/47148)

### Native model implementation changes

**Source: 2026-09-vllm-release-notes.**

Check existing checkpoints against the removed architectures and the native implementations migrated to the Transformers modeling backend before upgrading. [Removed architectures](https://github.com/vllm-project/vllm/pull/53608), [backend migrations](https://github.com/vllm-project/vllm/pull/53615)

### Restricted checkpoint loading

**Source: 0.11-0.14.**

Version 0.14 switches affected checkpoint load paths to `torch.load(..., weights_only=True)`, which can reject files that require reconstructing Python objects.

### Weight loading compatibility

**Source: 2026-10-vllm-release-notes.**

Fast Start and the sharded-state loader support pipeline parallelism. `reload_weights` supports the `runai_streamer` load format. [#55477](https://github.com/vllm-project/vllm/pull/55477), [#52110](https://github.com/vllm-project/vllm/pull/52110), [#58124](https://github.com/vllm-project/vllm/pull/58124)

## LoRA adapters

### BF16 MoE LoRA

**Source: 0.23-0.26.**

FlashInfer supports LoRA inference for BF16 mixture-of-experts models. [#48632](https://github.com/vllm-project/vllm/pull/48632)

### LoRA adapter loading

**Source: 2026-10-vllm-release-notes.**

LoRA loading applies PEFT `rank_pattern` and `alpha_pattern` and rejects unsupported PEFT features. Migrate LoRA adapters away from Tensorizer, whose LoRA support was removed. [#59801](https://github.com/vllm-project/vllm/pull/59801), [#60225](https://github.com/vllm-project/vllm/pull/60225), [#60024](https://github.com/vllm-project/vllm/pull/60024)

### LoRA adapter sources and formats

**Source: 0.15-0.18.**

Version 0.16 adds a model-hub LoRA resolver, and 0.17 can load quantized adapters such as QLoRA directly. Version 0.18 adds LoRA support for a speech recognition backend.

### LoRA module selection and expert parallelism

**Source: 0.19-0.22.**

In 0.19, run `vllm serve "$MODEL" --enable-lora --lora-target-modules "$TARGET_MODULE"` to restrict LoRA to a selected module. Version 0.21 adds initial expert-parallel support for LoRA, and 0.22 allows 2D and 3D MoE adapters to coexist.

### LoRA with fused MoE

**Source: 0.11-0.14.**

Version 0.12 supports `--fully-sharded-loras` for fused MoE. Version 0.13 adds MoE LoRA support for AWQ Marlin and GPTQ Marlin checkpoints, and 0.14 makes Marlin the default MXFP4 LoRA backend.

### Local LoRA resolution

**Source: 0.7-0.10.**

Version 0.9 adds a local-directory LoRA resolver plugin for installations that resolve adapters from disk.

## Training, weight transfer, and sleep lifecycle

### Aborting requests from the RLHF API

**Source: 0.23-0.26.**

Training controllers using the RLHF development API can call `/abort_requests` to cancel requests. [0.26 API and frontend](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#api--frontend)

### CPU offload coverage

**Source: 2026-09-vllm-release-notes.**

`--cpu-offload-params` can select parameters in vision and audio towers. CPU offloading also works on ROCm 7.13 and later. [#53120](https://github.com/vllm-project/vllm/pull/53120), [#43018](https://github.com/vllm-project/vllm/pull/43018)

### Explicit training weight-update boundaries

**Source: 0.19-0.22.**

Version 0.21 adds `/start_weight_update` and `/finish_weight_update` so training clients can mark the beginning and end of weight synchronization.

### Level 2 sleep with LoRA

**Source: releases-part-001.**

Version 0.28 supports the level 2 sleep, wake, and weight reload sequence with LoRA enabled. [#39935](https://github.com/vllm-project/vllm/pull/39935)

### Rank-local and sparse weight updates

**Source: 2026-09-vllm-release-notes.**

Trainer integrations can send rank-local updates over IPC. Sparse updates expressed in checkpoint coordinates can go through native weight loaders. [#52497](https://github.com/vllm-project/vllm/pull/52497), [#50723](https://github.com/vllm-project/vllm/pull/50723), [#53751](https://github.com/vllm-project/vllm/pull/53751)

### Releasing tagged allocations during training

**Source: releases-part-001.**

Version 0.28 adds `CuMemAllocator.discard()`, which lets training integrations release GPU allocations selectively by tag. [#52514](https://github.com/vllm-project/vllm/pull/52514)

### Rollout weight versions

**Source: 0.27.0.**

RL rollout outputs can carry a weight-version tag so a trainer can associate each rollout with the weights that generated it. [#49040](https://github.com/vllm-project/vllm/pull/49040)

### Router replay with FlashInfer MoE

**Source: releases-part-001.**

Version 0.27 can return router replay output from the FlashInfer monolithic MoE kernel for training integrations that consume routing decisions. [#44214](https://github.com/vllm-project/vllm/pull/44214)

### Selective weight offload flags

**Source: engine-and-openai-server.**

Pass parameter names to `--cpu-offload-params` for UVA offload or `--offload-params` for prefetch offload. Configure prefetch groups with `--offload-group-size` and `--offload-num-in-group`, and set the prefetch step with `--offload-prefetch-step`.

### Selective weight offloading

**Source: 0.15-0.18.**

Version 0.17 supports selecting which weights to offload to CPU and prefetching offloaded weights before use.

### Sharded trainer weight transfers

**Source: 2026-09-vllm-release-notes.**

The `sharded_rdt` weight-transfer backend lets each worker pull its own tensor-parallel or expert-parallel weight shard over NIXL or Ray Direct Transport. [#43375](https://github.com/vllm-project/vllm/pull/43375)

### Sleep settings and responses

**Source: 2026-10-vllm-release-notes.**

Use `--sleep-preserve-parameter-names 'draft.*'` to preserve matching parameters during sleep. Enable `sleep_mode_offload_cudagraph` to opt in to CUDA graph offloading. Level 2 sleep preserves FP8 KV scales. Invalid sleep levels return HTTP 400. [#61046](https://github.com/vllm-project/vllm/pull/61046), [#59160](https://github.com/vllm-project/vllm/pull/59160), [#59523](https://github.com/vllm-project/vllm/pull/59523), [#57163](https://github.com/vllm-project/vllm/pull/57163), [#52864](https://github.com/vllm-project/vllm/pull/52864)

### Sleep-mode backends

**Source: 0.25.0.**

Platform integrations can supply a pluggable sleep-mode backend. Sleep-mode capability flags work independently of the distributed communicator. [#44074](https://github.com/vllm-project/vllm/pull/44074), [#47243](https://github.com/vllm-project/vllm/pull/47243)

### Sparse NCCL weight updates

**Source: 0.23.0.**

NCCL weight synchronization can apply sparse updates in place to the serving model. [#40096](https://github.com/vllm-project/vllm/pull/40096)

### Stateful IPC weight transfers

**Source: releases-part-001.**

Trainer integrations can use stateful sends over IPC in 0.27. [#48981](https://github.com/vllm-project/vllm/pull/48981)

### Stateful trainer weight transfers

**Source: 0.28.0.**

Trainer integrations can use stateful sends with both NCCL and sparse NCCL weight transfer. [#50902](https://github.com/vllm-project/vllm/pull/50902)

### Training weight synchronization and request pause

**Source: 0.15-0.18.**

Version 0.16 adds NCCL weight synchronization, layerwise reloading, and engine pause and resume that preserves requests. Version 0.17 adds IPC weight synchronization and sleep level 0 with enqueue and wait, and 0.18 gates insecure weight-sync deserialization behind an explicit opt-in.

### Weight transfer and rollout metadata

**Source: 2026-10-vllm-release-notes.**

Training integrations can use the `modelexpress` weight-transfer backend, call `POST /weight_checker`, and release weight-transfer communicators while serving inference. Rollout outputs can carry token-level weight-version spans, and `--enable-nccl-comm-suspend` allows the MNNVL workspace to be released. [#58399](https://github.com/vllm-project/vllm/pull/58399), [#51350](https://github.com/vllm-project/vllm/pull/51350), [#61060](https://github.com/vllm-project/vllm/pull/61060), [#59582](https://github.com/vllm-project/vllm/pull/59582), [#61070](https://github.com/vllm-project/vllm/pull/61070), [#59360](https://github.com/vllm-project/vllm/pull/59360)

### Worker control for post-training

**Source: 0.7-0.10.**

In 0.7, post-training controllers gain `LLM.collective_rpc` for worker calls along with `LLM.sleep`, `LLM.wake_up`, and `LLM.reset_prefix_cache`. Version 0.10 adds worker RPCs for reloading weights and updating configuration while the engine is running.

## Multimodal encoders and media processing

### Automatic video loader selection

**Source: 0.23-0.26.**

Version 0.23 automatically selects the registered video loader for a vision-language model. [#44126](https://github.com/vllm-project/vllm/pull/44126)

### DeepStream video decoding

**Source: 0.26.0.**

Video deployments can use DeepStream as a decoding backend. [#42424](https://github.com/vllm-project/vllm/pull/42424)

### Image mode on load

**Source: releases-part-001.**

Version 0.27 preserves the original image mode when loading through `ImageIO`. Preprocessing code that requires RGB should convert the image explicitly. [#49159](https://github.com/vllm-project/vllm/pull/49159)

### Media URL caching

**Source: 0.19-0.22.**

Version 0.20 makes caching content fetched from media URLs available through opt-in `VLLM_MEDIA_CACHE` configuration.

### Multimodal encoder settings

**Source: engine-and-openai-server.**

`--mm-encoder-only` selects encoder-only mode, and `--mm-encoder-tp-mode`, `--mm-encoder-attn-backend`, and `--mm-encoder-attn-dtype` configure the encoder independently. Use `--mm-encoder-fp8-scale-path` to load FP8 scales or `--mm-encoder-fp8-scale-save-path` to save them.

### Multimodal input configuration

**Source: 0.27.0.**

The CLI can select the multimodal hashing algorithm, and PyNvVideoCodec decoder concurrency is configurable. Base64 media data URLs can include RFC 2397 media-type parameters before `;base64`. [#49686](https://github.com/vllm-project/vllm/pull/49686), [#49753](https://github.com/vllm-project/vllm/pull/49753), [#48973](https://github.com/vllm-project/vllm/pull/48973)

### Multimodal inputs on the Python frontend

**Source: 2026-09-vllm-release-notes.**

The Python frontend accepts video embeddings, and preprocessing honors modality-scoped `mm_processor_kwargs`. [#54242](https://github.com/vllm-project/vllm/pull/54242), [#53808](https://github.com/vllm-project/vllm/pull/53808)

### Multimodal media UUIDs

**Source: 0.11-0.14.**

Version 0.11 lets callers associate media with UUIDs and omit the media payload on a later request that has a cached entry for the UUID.

### Multimodal model extensions

**Source: 0.7-0.10.**

For V1 support in 0.7, implement the merged multimodal processor and the model's `get_*_embeddings` hooks. Version 0.8 deprecates the legacy input mapper for out-of-tree multimodal models.

### Multimodal render payload

**Source: 2026-10-vllm-release-notes.**

On render requests, migrate from `return_mm_kwargs` to `mm_payload`. [#61427](https://github.com/vllm-project/vllm/pull/61427), [#60728](https://github.com/vllm-project/vllm/pull/60728)

### Shared-memory tensor arena

**Source: 2026-10-vllm-release-notes.**

`--enable-shm-tensor-arena` now defaults to on. The arena uses shared memory to distribute large multimodal tensors to workers. [#51207](https://github.com/vllm-project/vllm/pull/51207)

### TorchCodec and system FFmpeg

**Source: releases-part-001.**

From 0.25.1, a missing system FFmpeg installation surfaces as a runtime error when TorchCodec is used. Servers that use another decoder can start even when TorchCodec is installed and FFmpeg is missing. [#47888](https://github.com/vllm-project/vllm/pull/47888)

### Video cache keys

**Source: releases-part-001.**

From 0.27, video hashing uses the original source bytes. Re-encoding a clip can change its multimodal cache key even when the visible content stays the same. [#49607](https://github.com/vllm-project/vllm/pull/49607)

### Video decoder migration

**Source: 2026-09-vllm-release-notes.**

The PyAV video decoder backend is removed. Switch affected deployments to OpenCV or TorchCodec. [#54231](https://github.com/vllm-project/vllm/pull/54231)

### Video decoding backends

**Source: 0.25.0.**

TorchCodec is available as a video decoder. Configure GPU video backends at deployment time because requests can no longer select them. [#46609](https://github.com/vllm-project/vllm/pull/46609), [#47259](https://github.com/vllm-project/vllm/pull/47259)

### Video through the Transformers modeling backend

**Source: 2026-10-vllm-release-notes.**

The Transformers modeling backend now accepts video inputs. [#57441](https://github.com/vllm-project/vllm/pull/57441)

## Pooling and embeddings

### Pooling across tasks

**Source: 0.7-0.10.**

Version 0.10 lets a single model serve multiple pooling tasks with multiple poolers and dynamically configurable pooling parameters.
