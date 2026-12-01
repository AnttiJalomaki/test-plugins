# Engine, Runtime, and Configuration

Load the sections relevant to the task. Batch attributions identify the
scope of each claim, including defaults and interfaces that change over time.

## Configuration and interface migrations

### Concurrent-batch limit in VllmConfig

**Source: releases-part-002.**

From 0.23, integrations that read `max_concurrent_batches` should look it up on `VllmConfig`. [#44274](https://github.com/vllm-project/vllm/pull/44274)

### Config and plugin migrations

**Source: 0.11-0.14.**

Version 0.12 deprecates the `xformers` backend and explicit `seed=None`. Version 0.13 removes the `embed_input_ids` and `embed_multimodal` fallbacks for model plugins and deprecates `--convert reward` in favor of `--convert embed`.

### Config-based deployment and benchmarking

**Source: 0.28.0.**

Recipes integrate with the native configuration paths for deployment and benchmarking. [#51308](https://github.com/vllm-project/vllm/pull/51308), [#51878](https://github.com/vllm-project/vllm/pull/51878)

### Dedicated flags for nested settings

**Source: engine-and-openai-server.**

Set each CUDA graph capture limit through its dedicated flag or its field in `--compilation-config`. The engine rejects duplicate settings for `cudagraph_capture_sizes`, `max_cudagraph_capture_size`, and the backend set by `--attention-backend` or `--attention-config.backend`.

### Deployment tuning presets

**Source: 0.15-0.18.**

Version 0.17 accepts `--performance-mode balanced`, `--performance-mode interactivity`, or `--performance-mode throughput`. The same release adds `--moe-backend` for explicit MoE kernel selection.

### Deprecated and removed settings

**Source: 0.19-0.22.**

Version 0.19 deprecates `--calculate-kv-scales` and `--disable-frontend-multiprocessing`, and removes per-tensor-per-channel FP8 and Sparse24 support. Version 0.22 removes deprecated MLA prefill arguments and the old import locations of `get_tokenizer` and `resolve_hf_chat_template`.

### Device selection

**Source: 0.24.0.**

Use the `device_ids` argument for explicit device placement. The engine leaves `CUDA_VISIBLE_DEVICES` under the caller's control, and use of that variable on ROCm is deprecated. [#45026](https://github.com/vllm-project/vllm/pull/45026), [#46636](https://github.com/vllm-project/vllm/pull/46636)

### Engine seed and disabled top-k

**Source: 0.7-0.10.**

The engine seed defaults to `None` in 0.8, then defaults to `0` for V1 in 0.9. In 0.9, use `SamplingParams(top_k=0)` to disable top-k filtering, with `-1` still accepted, and expect the V1 engine seed to affect the caller's random state if `VLLM_USE_V1_MULTIPROCESSING=0`.

### GPU IDs under a visibility mask

**Source: engine-and-openai-server.**

Integer `--device-ids` values index the visible set when a GPU visibility mask is present. Use distinct integers or distinct UUIDs within a single list, and select GPUs through placement groups on Ray.

```sh
CUDA_VISIBLE_DEVICES=2,5 vllm serve "$MODEL" --tensor-parallel-size 2 --device-ids 0,1
```

### Model inspection

**Source: 0.11-0.14.**

Version 0.14 exposes the loaded modules, attention backends, and quantization in the model inspection view. Start the server with `VLLM_LOG_MODEL_INSPECTION=1 vllm serve "$MODEL"` or call `print(llm)` on an existing `LLM` instance.

### Nested engine flags and numeric suffixes

**Source: engine-and-openai-server.**

Pass a config object as JSON or set individual fields with dotted flags. Typed config objects accept bare numeric suffixes inside the JSON argument, with lowercase `k/m/g/t` for decimal and uppercase `K/M/G/T` for binary units. The same suffixes work on scalar limits such as `--kv-cache-memory-bytes` and `--max-num-scheduled-tokens`.

```sh
vllm serve "$MODEL" --compilation-config.max_cudagraph_capture_size=1024
vllm serve "$MODEL" --compilation-config '{"max_cudagraph_capture_size": 1K}'
```

### Removed Python and benchmark interfaces

**Source: 2026-10-vllm-release-notes.**

For pause calls that used `wait_for_inflight_requests`, pass `mode="wait"`. Remove calls to `AsyncLLM.pause_generation()`, `IOProcessor.output_to_response`, `vllm.scripts.main()`, and imports of `vllm._rust_tool_parser`; throughput benchmarks must stop using `--dataset` and the `sonnet` dataset. [#60923](https://github.com/vllm-project/vllm/pull/60923), [#60129](https://github.com/vllm-project/vllm/pull/60129), [#59744](https://github.com/vllm-project/vllm/pull/59744)

### Removed engine settings

**Source: 0.28.0.**

Remove `calculate_kv_scales` and `override_attention_dtype` from existing configurations. The former enabled runtime calculation of KV-cache scales, which this release removes. [#49389](https://github.com/vllm-project/vllm/pull/49389), [#48684](https://github.com/vllm-project/vllm/pull/48684)

### Removed serving fields and settings

**Source: 0.15-0.18.**

Version 0.16 removes the deprecated `reasoning_content` message field and `VLLM_ALL2ALL_BACKEND` environment variable. Version 0.17 removes per-request logits processors, and 0.18 removes `swap_space`.

### Repository ID resolution offline

**Source: engine-and-openai-server.**

With `HF_HUB_OFFLINE` enabled, the engine resolves model and tokenizer repository IDs to local paths using their respective revisions. Object-storage URIs skip this lookup.

### Worker serialization

**Source: 0.7-0.10.**

Version 0.9 gates V1's pickle serialization fallback behind `VLLM_ALLOW_INSECURE_SERIALIZATION`. Worker integrations that depend on the fallback can enable it with `VLLM_ALLOW_INSECURE_SERIALIZATION=1`.

## Scheduling, admission, and memory limits

### Async scheduling defaults and compatibility

**Source: 0.11-0.14.**

On 0.11.0, async scheduling can corrupt generated text during preemption. Version 0.14 enables async scheduling by default, including with structured outputs, and skips automatic enablement for pipeline parallelism, the CPU backend, and speculative methods other than MTP or EAGLE. To opt out, run `vllm serve "$MODEL" --no-async-scheduling`.

### Async scheduling with multimodal prompt embeddings

**Source: 0.24.0.**

Multimodal models can use async scheduling when requests supply prompt embeddings. [#45673](https://github.com/vllm-project/vllm/pull/45673)

### Async scheduling with pipeline parallelism

**Source: 0.15-0.18.**

Version 0.15 lifts the pipeline-parallel restriction on `--async-scheduling`, and 0.16 completes support for the combination. Run `vllm serve "$MODEL" --pipeline-parallel-size 2 --async-scheduling`.

### Automatic context length

**Source: 0.11-0.14.**

Version 0.14 can size the context limit to available GPU memory at startup. Run `vllm serve "$MODEL" --max-model-len auto`.

### Batch token limit default

**Source: 0.28.0.**

The default `max_num_batched_tokens` rises from 8192 to 16384. Set the limit explicitly if a deployment depends on the lower cap. [#51726](https://github.com/vllm-project/vllm/pull/51726)

### Batch token limits for long or multimodal inputs

**Source: engine-and-openai-server.**

With chunked prefill disabled, the engine raises the automatic `max_num_batched_tokens` to at least `max_model_len`. It can also raise the budget to fit the largest single item of a multimodal prefix language model, then applies `max_num_seqs * max_model_len` as the upper bound.

### Container memory checks

**Source: 0.27.0.**

The engine respects cgroup memory limits across platforms and fails early if `/dev/shm` is too small. Size the container's shared-memory mount for the deployment. [#49966](https://github.com/vllm-project/vllm/pull/49966), [#48879](https://github.com/vllm-project/vllm/pull/48879)

### Partial prefill options removed

**Source: 0.27.0.**

Remove `max_num_partial_prefills` and `max_long_partial_prefills` from engine configuration when upgrading. The corresponding `--max-num-partial-prefills` and `--max-long-partial-prefills` CLI flags are also removed. [#49244](https://github.com/vllm-project/vllm/pull/49244)

### Queue admission limits

**Source: 2026-09-vllm-release-notes.**

Cap the pending queue by request count, token count, or both. [#49445](https://github.com/vllm-project/vllm/pull/49445)

```sh
vllm serve "$MODEL" --max-num-queued-reqs 128 --max-num-queued-tokens 32768
```

### Scheduler KV-cache watermark

**Source: 0.23-0.26.**

Version 0.24 adds a KV-cache watermark that leaves room for active requests to grow, reducing preemptions. [#44594](https://github.com/vllm-project/vllm/pull/44594)

### Scheduler limits by entry point

**Source: engine-and-openai-server.**

The July 28 engine uses different automatic batch limits for `LLM` and `vllm serve`, and its CPU limits scale with `tensor_parallel_size * pipeline_parallel_size`. `--performance-mode throughput` doubles the automatic `max_num_batched_tokens` and `max_num_seqs` where those limits are unset.

### Startup memory profile reuse

**Source: 0.26.0.**

Operators can opt in to persisting the memory-profiling result and reusing it on later server starts. [#47388](https://github.com/vllm-project/vllm/pull/47388)

## Engine and model runner selection

### Model Runner V2 selection and capabilities

**Source: 0.11-0.14.**

The GPU Model Runner V2 introduced in 0.12 remains disabled by default in 0.14. It gains min-p sampling in 0.13 and support for `logit_bias`, `allowed_token_ids`, and `min_tokens` in 0.14.

**Source: 0.15-0.18.**

Model Runner V2 gains vision-language support in 0.15 and supports pipeline parallelism, decode context parallelism, and piecewise and mixed CUDA graphs in 0.17. Version 0.17 also supports pooling and speculative decoding with combined data and expert parallelism, with probabilistic rejection sampling added in 0.18.

**Source: 0.19-0.22.**

Version 0.21 adds hybrid-model support and `logprob_token_ids` to Model Runner V2. In 0.22, eligible dense models use V2 by default, with automatic fallback to V1 when a KV connector or another unsupported feature is configured.

**Source: 0.23.0.**

Automatic runner selection now uses Model Runner V2 for two additional dense decoder families. [#43458](https://github.com/vllm-project/vllm/pull/43458)

**Source: 0.24.0.**

Quantized models are now eligible for Model Runner V2 by default. V2 also supports DFlash speculative decoding. [#44446](https://github.com/vllm-project/vllm/pull/44446), [#44586](https://github.com/vllm-project/vllm/pull/44586)

**Source: 0.25.0.**

Model Runner V2 is now the default for all dense models. It adds EVS, realtime embeddings, prefix caching for hybrids with Mamba layers, bidirectional attention on multimodal prefixes, and dynamic speculative decoding with full CUDA graphs. [#44443](https://github.com/vllm-project/vllm/pull/44443), [#46535](https://github.com/vllm-project/vllm/pull/46535), [#46762](https://github.com/vllm-project/vllm/pull/46762), [#42406](https://github.com/vllm-project/vllm/pull/42406), [#46942](https://github.com/vllm-project/vllm/pull/46942), [#45953](https://github.com/vllm-project/vllm/pull/45953)

**Source: 0.27.0.**

V2 supports encoder-only attention, sequence embeddings and classification, and token-level embeddings and classification. It also supports multimodal execution on CPU. [#49331](https://github.com/vllm-project/vllm/pull/49331), [#48791](https://github.com/vllm-project/vllm/pull/48791), [#50293](https://github.com/vllm-project/vllm/pull/50293), [#50574](https://github.com/vllm-project/vllm/pull/50574), [#50073](https://github.com/vllm-project/vllm/pull/50073)

**Source: 0.27.0.**

Enabling prefill context parallelism now selects Model Runner V2. [#50034](https://github.com/vllm-project/vllm/pull/50034)

**Source: 0.28.0.**

V2 supports weight offloading, encoder CUDA graphs, and attention-free models. It also honors `thinking_token_budget` and supports token-wise pooling on decoder models and pooling through the Transformers backend. [#51413](https://github.com/vllm-project/vllm/pull/51413), [#49852](https://github.com/vllm-project/vllm/pull/49852), [#52374](https://github.com/vllm-project/vllm/pull/52374), [#46727](https://github.com/vllm-project/vllm/pull/46727), [#50931](https://github.com/vllm-project/vllm/pull/50931), [#52425](https://github.com/vllm-project/vllm/pull/52425)

**Source: releases-part-002.**

In 0.22, Model Runner V2 supports reloading weights after sleep, calling `update_config`, and running models whose layers share KV cache. [#42673](https://github.com/vllm-project/vllm/pull/42673), [#42783](https://github.com/vllm-project/vllm/pull/42783), [#35045](https://github.com/vllm-project/vllm/pull/35045)

**Source: 2026-09-vllm-release-notes.**

Model Runner V2 is the default across model families and now supports prompt embeddings and `extract_hidden_states`. Sequence parallelism, dual-batch overlap, elastic expert parallelism, custom logits processors, some speculative methods, and some ROCm models still trigger fallback to V1, which is deprecated and targeted for removal in 0.32. [Default change](https://github.com/vllm-project/vllm/pull/53183), [fallback tracking](https://github.com/vllm-project/vllm/issues/47172), [prompt embeddings](https://github.com/vllm-project/vllm/pull/42963), [hidden-state extraction](https://github.com/vllm-project/vllm/pull/49811)

**Source: 2026-10-vllm-release-notes.**

ROCm now defaults to Model Runner V2, with model-specific V1 exceptions removed. V2 supports variable-length GPU n-gram drafts, drain-then-commit elastic expert parallelism, pipeline parallelism combined with prefill context parallelism for MLA, and `STOCK_TORCH_COMPILE` mode. [#56360](https://github.com/vllm-project/vllm/pull/56360), [#40704](https://github.com/vllm-project/vllm/pull/40704), [#53934](https://github.com/vllm-project/vllm/pull/53934), [#59139](https://github.com/vllm-project/vllm/pull/59139), [#59079](https://github.com/vllm-project/vllm/pull/59079)

### Triton with Model Runner V2 on CPU

**Source: releases-part-002.**

Version 0.22 adds experimental support for running Model Runner V2 with Triton on CPU. [#43225](https://github.com/vllm-project/vllm/pull/43225)

### V0 engine removal

**Source: 0.11-0.14.**

Version 0.11 makes V1 the only engine and removes the V0 implementations and options such as `max_seq_len_to_capture`. Version 0.12 also removes `num_lookahead_slots`, `best_of`, and LoRA extra vocabulary support.

### V1 rollout and V0 backend removal

**Source: 0.7-0.10.**

V1 is opt-in in 0.7 with `VLLM_USE_V1=1` and becomes the default for supported workloads in 0.8, with `VLLM_USE_V1=0` as the opt-out. In 0.10, ROCm joins the platforms that default to V1, and the V0 CPU, XPU, TPU, and HPU backends are removed.

## Compilation and CUDA graphs

### Blackwell CUDA graph capture default

**Source: 0.28.0.**

The default maximum CUDA graph capture size on Blackwell is now 1024. [#49390](https://github.com/vllm-project/vllm/pull/49390)

### Breakable CUDA graphs

**Source: releases-part-002.**

Version 0.22 introduces experimental breakable CUDA graphs. Version 0.23 adds support for them in Model Runner V2. [#42304](https://github.com/vllm-project/vllm/pull/42304), [#44050](https://github.com/vllm-project/vllm/pull/44050)

### CUDA graph and compilation settings

**Source: 0.11-0.14.**

Version 0.11 defaults to `FULL_AND_PIECEWISE` CUDA graphs, retaining piecewise capture for workloads that only support it. Version 0.12 exposes optimization levels `-O0` through `-O3` for trading startup time against inference performance, and 0.13 removes the old `-O.xx` syntax.

### CUDA graphs with custom FlexAttention masks

**Source: releases-part-002.**

Version 0.24 supports full CUDA graph capture with custom FlexAttention mask functions. [#45232](https://github.com/vllm-project/vllm/pull/45232)

### Compilation and scheduler options

**Source: 0.7-0.10.**

In 0.7, V1 enables `torch.compile` by default, and `vllm serve "$MODEL" -O3` explicitly enables compilation. In 0.10, `vllm serve "$MODEL" --async-scheduling` opts into experimental overlap between scheduling and GPU execution.

### Removed compilation passes

**Source: 2026-10-vllm-release-notes.**

Remove `PassConfig.enable_sp`, `fuse_gemm_comms`, and `sp_min_token_num` from compilation configs. The `torch.compile` sequence parallelism and AsyncTP passes have been removed. [#60517](https://github.com/vllm-project/vllm/pull/60517)

### Triton autotuning override

**Source: 0.23-0.26.**

In 0.24, set `VLLM_TRITON_FORCE_FIRST_CONFIG=1` to skip Triton autotuning and use the first kernel configuration. [#42425](https://github.com/vllm-project/vllm/pull/42425)

## Attention backends

### AITER attention sinks

**Source: releases-part-002.**

In 0.23, the ROCm AITER FlashAttention backend supports attention sinks. [#43817](https://github.com/vllm-project/vllm/pull/43817)

### Attention backend configuration

**Source: 0.11-0.14.**

In 0.13, migrate `VLLM_ATTENTION_BACKEND` to `--attention-backend`. For an MLA deployment with prefix caching disabled, use `--attention-backend TRITON_MLA`. In 0.14, offline callers can pass `attention_config` to `LLM`.

### Attention backend defaults and selection

**Source: 0.15-0.18.**

Version 0.15 defaults to FlashInfer MLA with TRTLLM prefill on Blackwell, and 0.17 adds FlashAttention 4. Version 0.18 accepts `--attention-backend auto` for automatic backend selection and disables cascade attention by default.

### Attention backends per KV-cache group

**Source: 0.23-0.26.**

Version 0.26 can select a different attention backend for each KV-cache group in a hybrid model. Attention backends declare sliding-window support as a capability. [#48012](https://github.com/vllm-project/vllm/pull/48012), [0.26 engine core](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#engine-core)

### FlashAttention 4 on SM100

**Source: 0.27.0.**

FlashAttention 4 supports FP8 KV cache and head dimension 256 on SM100. [#42569](https://github.com/vllm-project/vllm/pull/42569), [#42669](https://github.com/vllm-project/vllm/pull/42669)

### FlashAttention block sizes and MLA backends

**Source: 0.25.0.**

Hybrid models can use FlashAttention without the previous block-size restriction. Hopper deployments can select sparse MLA with `--attention-backend FLASH_ATTN_MLA_SPARSE`, and ROCm deployments can select `ROCM_AITER_FA` for MLA prefill. [#36701](https://github.com/vllm-project/vllm/pull/36701), [#46189](https://github.com/vllm-project/vllm/pull/46189), [#45033](https://github.com/vllm-project/vllm/pull/45033)

### Gated DeltaNet prefill backend

**Source: engine-and-openai-server.**

Select the Gated DeltaNet prefill implementation with `--gdn-prefill-backend flashinfer`, `--gdn-prefill-backend triton`, or `--gdn-prefill-backend cutedsl`.

### MLA backend defaults

**Source: 0.19-0.22.**

Version 0.19 defaults to FlashInfer for sparse MLA with an FP8 KV cache. Version 0.20 defaults to FlashAttention 4 for MLA prefill and supports paged KV with head dimension 512 on SM90 and later.

### MLA prefill backend registration

**Source: 0.23.0.**

Extensions can register out-of-tree MLA prefill backends. [#43325](https://github.com/vllm-project/vllm/pull/43325)

### PagedAttention removal

**Source: 0.25.0.**

The legacy PagedAttention implementation has been removed. [#47361](https://github.com/vllm-project/vllm/pull/47361)

### ROCm and XPU attention backends

**Source: 2026-10-vllm-release-notes.**

ROCm adds `aiter_flydsl` for Gated DeltaNet prefill and `ROCM_SEGMENTED_ATTN` for RDNA. XPU supports MLA through `FLASH_ATTN_MLA`. `VLLM_ROCM_AITER_MLA_DCP_VERIFY` defaults to `auto`. [#59965](https://github.com/vllm-project/vllm/pull/59965), [#57560](https://github.com/vllm-project/vllm/pull/57560), [#59132](https://github.com/vllm-project/vllm/pull/59132), [#58297](https://github.com/vllm-project/vllm/pull/58297)

### Removed cascade attention

**Source: 2026-10-vllm-release-notes.**

Remove `--disable-cascade-attn` from launch scripts. Cascade attention has been removed, and the flag emits a warning before its scheduled removal in 0.33. [#61126](https://github.com/vllm-project/vllm/pull/61126)

### Sparse MLA decoding

**Source: 0.28.0.**

The new sparse MLA path supports ordinary decoding, multi-token prediction (MTP), and DSpark speculation. [#51538](https://github.com/vllm-project/vllm/pull/51538)

### Sparse MLA workspace default

**Source: 2026-10-vllm-release-notes.**

`sparse_mla_prefill_workspace_factor` defaults to `2` when `max_model_len` exceeds 256K. [#61023](https://github.com/vllm-project/vllm/pull/61023)

### Text-only attention for prefix language models

**Source: releases-part-001.**

In 0.27, text-only serving of a prefix language model can select attention backends that would be ineligible for its multimodal path. [#48796](https://github.com/vllm-project/vllm/pull/48796)

### TurboQuant and FlashAttention version

**Source: engine-and-openai-server.**

For a resolved `turboquant_*` KV-cache dtype, the July 28 engine selects FlashAttention 2 when the version is unset or set to 3 or higher. Set `--attention-config.flash_attn_version=2` explicitly to avoid the override warning.

## Installation, dependencies, and deployment images

### Accelerator and model-loading dependencies

**Source: 0.27.0.**

The release updates Transformers to 5.14.1, FlashInfer to 0.6.16.post3, AITER to 0.1.19, and `tpu-inference` to 0.26.0. The serving image ships NCCL 2.30.7, which enables DeepEP v2 in that image. [#49223](https://github.com/vllm-project/vllm/pull/49223), [#50892](https://github.com/vllm-project/vllm/pull/50892), [#49361](https://github.com/vllm-project/vllm/pull/49361), [#50522](https://github.com/vllm-project/vllm/pull/50522), [#45321](https://github.com/vllm-project/vllm/pull/45321)

### Accelerator dependencies

**Source: 0.24.0.**

ROCm moves to PyTorch 2.11. XPU moves to `torch-xpu` 2.12, `vllm-xpu-kernels` 0.1.10, and NIXL 0.10.1, while TPU moves to `tpu-inference` 0.22.1. [#45362](https://github.com/vllm-project/vllm/pull/45362), [#42262](https://github.com/vllm-project/vllm/pull/42262), [#40367](https://github.com/vllm-project/vllm/pull/40367), [#40287](https://github.com/vllm-project/vllm/pull/40287), [#45793](https://github.com/vllm-project/vllm/pull/45793)

### Build and runtime dependencies

**Source: 0.23.0.**

The release moves to ROCm 7.2.3 with AITER 0.1.13.post1, FlashInfer 0.6.12, XPU kernels 0.1.7, and `tpu-inference` 0.21.0. FlashInfer CuTe DSL JIT builds use `libcublas-dev`. [#43136](https://github.com/vllm-project/vllm/pull/43136), [#44265](https://github.com/vllm-project/vllm/pull/44265), [#44036](https://github.com/vllm-project/vllm/pull/44036), [#41019](https://github.com/vllm-project/vllm/pull/41019), [#44621](https://github.com/vllm-project/vllm/pull/44621), [#39855](https://github.com/vllm-project/vllm/pull/39855)

### Build variant selection

**Source: 2026-09-vllm-release-notes.**

Builds that select an unavailable precompiled CUDA variant now fail. The Rust frontend build uses `protox` in place of `protoc`. [#52545](https://github.com/vllm-project/vllm/pull/52545), [#52892](https://github.com/vllm-project/vllm/pull/52892)

### C++20 source builds

**Source: 0.19-0.22.**

Version 0.21 requires a C++20-compatible compiler when building from source.

### CPU deployment support

**Source: 0.7-0.10.**

Version 0.8 supports s390x CPUs with the VXE instruction set. Version 0.10 adds V1 support for ARM and ppc64le, INT8 quantization on ARM CPUs, and unprivileged CPU deployment in Docker and Kubernetes.

### CUDA 12.9 serving image tags

**Source: releases-part-001.**

For the 0.28 release, select the `-cu129` tag explicitly when deploying with CUDA 12.9. The `-cu129-ubuntu2404` variant also selects Ubuntu 24.04. [0.28 release artifacts](https://github.com/vllm-project/vllm/releases/tag/v0.28.0)

```sh
docker pull vllm/vllm-openai:v0.28.0-cu129
docker pull vllm/vllm-openai:v0.28.0-cu129-ubuntu2404
```

### CUDA, PyTorch, and wheel requirements

**Source: 0.19-0.22.**

Version 0.20 moves the default CUDA wheel and serving image to CUDA 13.0, upgrades CUDA and XPU to PyTorch 2.11, and adds Python 3.14 support. For CUDA 12.9, use `uv pip install vllm==0.20.0 --torch-backend=cu129`. The CUDA 13.0 wheels move to `manylinux_2_28` in 0.21, followed by the CUDA 12.9 wheels in 0.22.

### Deployment images

**Source: 0.23-0.26.**

Version 0.26 adds nightly and release XPU images and arm64 image builds for SM10x and SM110. Power container builds use prebuilt wheels. [#48126](https://github.com/vllm-project/vllm/pull/48126), [#48041](https://github.com/vllm-project/vllm/pull/48041), [#46017](https://github.com/vllm-project/vllm/pull/46017)

### FlashInfer kernel installation and autotuning

**Source: 2026-10-vllm-release-notes.**

Run `vllm download-kernels` to install precompiled FlashInfer kernels. The wheel drops its `flashinfer-jit-cache` dependency. `vllm preload --preload-autotune` preserves the autotune table across restarts. [#58765](https://github.com/vllm-project/vllm/pull/58765), [#60052](https://github.com/vllm-project/vllm/pull/60052), [#60085](https://github.com/vllm-project/vllm/pull/60085)

### FlashMLA build ABI

**Source: 0.26.0.**

FlashMLA is built against the stable PyTorch ABI. [#48174](https://github.com/vllm-project/vllm/pull/48174)

### Model-loading dependencies and backend

**Source: 0.28.0.**

The release updates Transformers to 5.15.0 and `huggingface-hub` to 1.27.0. The Transformers modeling backend now supports MLA and logit softcapping. [#51668](https://github.com/vllm-project/vllm/pull/51668), [#51422](https://github.com/vllm-project/vllm/pull/51422), [#48250](https://github.com/vllm-project/vllm/pull/48250), [#52173](https://github.com/vllm-project/vllm/pull/52173)

### NIXL dependency

**Source: 0.26.0.**

The release updates NIXL to 1.3.1. [#47559](https://github.com/vllm-project/vllm/pull/47559)

### NIXL wheels in CUDA images

**Source: releases-part-002.**

Version 0.22.1 keeps the NIXL wheel that matches the container's CUDA major version. This resolves the `libcudart.so.12` import failure for `nixl_ep` in CUDA 13 images. [#44266](https://github.com/vllm-project/vllm/pull/44266)

### Native macOS CPU wheels

**Source: 0.26.0.**

The CPU build now produces native arm64 wheels for macOS. [#48289](https://github.com/vllm-project/vllm/pull/48289)

### Native runtime dependencies

**Source: 2026-10-vllm-release-notes.**

The release updates NIXL to 1.5.0 and CuTe DSL to 4.8.0. ROCm deployments use AITER 0.1.24.post1 and MoRI 1.2.3.post1. [#56907](https://github.com/vllm-project/vllm/pull/56907), [#59480](https://github.com/vllm-project/vllm/pull/59480), [#59794](https://github.com/vllm-project/vllm/pull/59794), [#56073](https://github.com/vllm-project/vllm/pull/56073)

### Non-root serving image

**Source: 0.22.0.**

The serving-image Dockerfile adds a non-root build target for deployments that require the server to run as an unprivileged user. [#40275](https://github.com/vllm-project/vllm/pull/40275)

### Optional runtime dependencies

**Source: 0.15-0.18.**

Version 0.16 deprecates IPEX for XPU in favor of `vllm-xpu-kernels`. In 0.18, install Ray explicitly for Ray-backed deployments, and `kaldi_native_fbank` becomes optional.

### Precompiled wheels for source checkouts

**Source: 2026-10-vllm-release-notes.**

With `VLLM_USE_PRECOMPILED` enabled, a source build can find a compatible published wheel within the last 20 commits. [#58871](https://github.com/vllm-project/vllm/pull/58871)

### PyTorch 2.13 upgrade

**Source: 0.27.0.**

Upgrade the runtime to PyTorch 2.13.0 with torchvision 0.28.0 and Triton 3.7.1. CPU and XPU builds also move to PyTorch 2.13, so rebuild deployment environments and extensions that depend on the previous runtime. [#48155](https://github.com/vllm-project/vllm/pull/48155), [#50412](https://github.com/vllm-project/vllm/pull/50412), [#48677](https://github.com/vllm-project/vllm/pull/48677)

### ROCm and XPU wheel indexes

**Source: 2026-09-vllm-release-notes.**

Version 0.29.0 publishes ROCm wheels on the ROCm 7.2.3 index and XPU wheels on a versioned XPU index. [Release wheels](https://github.com/vllm-project/vllm/releases/tag/v0.29.0#python-wheels)

```sh
# ROCm
pip install vllm --extra-index-url https://wheels.vllm.ai/rocm/0.29.0/rocm723

# XPU
uv pip install vllm --extra-index-url https://wheels.vllm.ai/0.29.0/xpu \
  --extra-index-url https://download.pytorch.org/whl/xpu --index-strategy unsafe-best-match
```

### ROCm runtime and wheel installation

**Source: 0.28.0.**

The ROCm stack moves to PyTorch 2.12 and Triton 3.7. Use the release-specific ROCm 7.2.2 wheel index. [#50607](https://github.com/vllm-project/vllm/pull/50607), [release artifacts](https://github.com/vllm-project/vllm/releases/tag/v0.28.0)

```sh
pip install vllm --extra-index-url https://wheels.vllm.ai/rocm/0.28.0/rocm722
```

### Runtime and source-build requirements

**Source: 2026-10-vllm-release-notes.**

vLLM 0.32 requires Python 3.11–3.14, `transformers>=5.16.1,<5.20.0`, and `tokenizers>=0.23.2`. CUDA source builds require GCC 13, and macOS wheels now use the stable Python ABI. [#60402](https://github.com/vllm-project/vllm/pull/60402), [#57387](https://github.com/vllm-project/vllm/pull/57387), [#59762](https://github.com/vllm-project/vllm/pull/59762), [#59796](https://github.com/vllm-project/vllm/pull/59796), [#60259](https://github.com/vllm-project/vllm/pull/60259), [#60312](https://github.com/vllm-project/vllm/pull/60312)

### Runtime container base

**Source: 0.28.0.**

The runtime image moves to Ubuntu 24.04 and ships `rdma-core` newer than 44. [#51058](https://github.com/vllm-project/vllm/pull/51058)

### Runtime dependencies

**Source: 0.25.0.**

The release updates FlashInfer to 0.6.13, `tpu-inference` to 0.23.0, `aiter` to 0.1.16.post2, `vllm_xpu_kernels` to 0.1.10.1, and `huggingface-hub` to 1.22.0. ROCm uses the PyTorch 2.11 stable ABI, and FlashAttention 3 builds against the PyTorch stable API. [#46683](https://github.com/vllm-project/vllm/pull/46683), [#46568](https://github.com/vllm-project/vllm/pull/46568), [#46692](https://github.com/vllm-project/vllm/pull/46692), [#46607](https://github.com/vllm-project/vllm/pull/46607), [#47551](https://github.com/vllm-project/vllm/pull/47551), [#47128](https://github.com/vllm-project/vllm/pull/47128), [#46644](https://github.com/vllm-project/vllm/pull/46644)

**Source: 0.23-0.26.**

Version 0.26 updates Transformers to 5.13.0, FlashInfer to 0.6.14, `tpu-inference` to 0.24.0, and `vllm_xpu_kernels` to 0.1.11.1. [#47867](https://github.com/vllm-project/vllm/pull/47867), [0.26 dependencies](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#dependencies)

### Runtime upgrade and CUDA library resolution

**Source: 0.15-0.18.**

The CPU runtime moves to PyTorch 2.10 in 0.15, and 0.17 raises the runtime baseline to PyTorch 2.10.0. For `CUBLAS_STATUS_INVALID_VALUE` with CUDA 12.9+, the 0.17 workarounds include removing system CUDA library paths from `LD_LIBRARY_PATH` or installing with `uv pip install vllm --torch-backend=auto`, and the 0.18 notes point to a refreshed PyTorch 2.10.0 wheel that fixes the mismatch.

### Serving dependencies and container builds

**Source: 0.24.0.**

The server requires Starlette 1.0.1 or later, and `mistral_common` is now optional. CUDA Dockerfiles use GCC 12 for C++20 builds. [#45675](https://github.com/vllm-project/vllm/pull/45675), [#45305](https://github.com/vllm-project/vllm/pull/45305), [#44923](https://github.com/vllm-project/vllm/pull/44923)

### Transformers major-version migration

**Source: 0.19-0.22.**

Version 0.20 supports `transformers>=5` and version 0.21 deprecates Transformers v4.

### Wheel and build requirements

**Source: 0.11-0.14.**

Version 0.11 moves CPU builds to PyTorch 2.8 and requires C++17 for source builds. Version 0.12 moves to PyTorch 2.9.0 with CUDA 12.9, and 0.14 requires PyTorch 2.9.1 with the default wheel still built for CUDA 12.9.

### Wheel and runtime requirements

**Source: 0.7-0.10.**

Version 0.8 pairs PyTorch 2.6.0 with default CUDA 12.4 wheels. Version 0.9 moves to PyTorch 2.7.0 and default CUDA 12.8 wheels, drops CUDA 12.4, and provides CUDA 12.6 artifacts, while 0.10 moves CUDA builds to PyTorch 2.7.1.

### XPU wheels and linear backend

**Source: 0.28.0.**

The release pipeline builds an XPU wheel. XPU also gains a PyTorch linear backend with blockwise GEMM support. [#52108](https://github.com/vllm-project/vllm/pull/52108), [#49664](https://github.com/vllm-project/vllm/pull/49664), [#50826](https://github.com/vllm-project/vllm/pull/50826)
