# Engine and Runtime

## Engine and runner selection

### V1 rollout and V0 backend removal

(0.7-0.10) V1 is opt-in in 0.7 with `VLLM_USE_V1=1` and becomes the default for supported workloads in 0.8, with `VLLM_USE_V1=0` as the opt-out. In 0.10, ROCm joins the platforms that default to V1, and the V0 CPU, XPU, TPU, and HPU backends are removed.

### Experimental GPU runner

(0.11-0.14) The GPU Model Runner V2 introduced in 0.12 remains disabled by default in 0.14. It gains min-p sampling in 0.13 and support for `logit_bias`, `allowed_token_ids`, and `min_tokens` in 0.14.

### Model Runner V2 defaults and capabilities

(0.15-0.18) Model Runner V2 gains vision-language support in 0.15 and supports pipeline parallelism, decode context parallelism, and piecewise and mixed CUDA graphs in 0.17. Version 0.17 also supports pooling and speculative decoding with combined data and expert parallelism, with probabilistic rejection sampling added in 0.18.

(0.19-0.22) Version 0.21 adds hybrid-model support and `logprob_token_ids` to Model Runner V2. In 0.22, eligible dense models use V2 by default, with automatic fallback to V1 when a KV connector or another unsupported feature is configured.

(0.23.0) Automatic runner selection now uses Model Runner V2 for two additional dense decoder families. [#43458](https://github.com/vllm-project/vllm/pull/43458)

(0.24.0) Quantized models are now eligible for Model Runner V2 by default. V2 also supports DFlash speculative decoding. [#44446](https://github.com/vllm-project/vllm/pull/44446), [#44586](https://github.com/vllm-project/vllm/pull/44586)

(0.25.0) Model Runner V2 is now the default for all dense models. It adds EVS, realtime embeddings, prefix caching for hybrids with Mamba layers, bidirectional attention on multimodal prefixes, and dynamic speculative decoding with full CUDA graphs. [#44443](https://github.com/vllm-project/vllm/pull/44443), [#46535](https://github.com/vllm-project/vllm/pull/46535), [#46762](https://github.com/vllm-project/vllm/pull/46762), [#42406](https://github.com/vllm-project/vllm/pull/42406), [#46942](https://github.com/vllm-project/vllm/pull/46942), [#45953](https://github.com/vllm-project/vllm/pull/45953)

(0.27.0) V2 supports encoder-only attention, sequence embeddings and classification, and token-level embeddings and classification. It also supports multimodal execution on CPU. [#49331](https://github.com/vllm-project/vllm/pull/49331), [#48791](https://github.com/vllm-project/vllm/pull/48791), [#50293](https://github.com/vllm-project/vllm/pull/50293), [#50574](https://github.com/vllm-project/vllm/pull/50574), [#50073](https://github.com/vllm-project/vllm/pull/50073)

(0.27.0) Enabling prefill context parallelism now selects Model Runner V2. [#50034](https://github.com/vllm-project/vllm/pull/50034)

(0.28.0) V2 supports weight offloading, encoder CUDA graphs, and attention-free models. It also honors `thinking_token_budget` and supports token-wise pooling on decoder models and pooling through the Transformers backend. [#51413](https://github.com/vllm-project/vllm/pull/51413), [#49852](https://github.com/vllm-project/vllm/pull/49852), [#52374](https://github.com/vllm-project/vllm/pull/52374), [#46727](https://github.com/vllm-project/vllm/pull/46727), [#50931](https://github.com/vllm-project/vllm/pull/50931), [#52425](https://github.com/vllm-project/vllm/pull/52425)

In 0.22, Model Runner V2 supports reloading weights after sleep, calling `update_config`, and running models whose layers share KV cache. [#42673](https://github.com/vllm-project/vllm/pull/42673), [#42783](https://github.com/vllm-project/vllm/pull/42783), [#35045](https://github.com/vllm-project/vllm/pull/35045)

Version 0.22 adds experimental support for running Model Runner V2 with Triton on CPU. [#43225](https://github.com/vllm-project/vllm/pull/43225)

(2026-09-vllm-release-notes) Model Runner V2 is the default across model families and now supports prompt embeddings and `extract_hidden_states`. Sequence parallelism, dual-batch overlap, elastic expert parallelism, custom logits processors, some speculative methods, and some ROCm models still trigger fallback to V1, which is deprecated and targeted for removal in 0.32. [Default change](https://github.com/vllm-project/vllm/pull/53183), [fallback tracking](https://github.com/vllm-project/vllm/issues/47172), [prompt embeddings](https://github.com/vllm-project/vllm/pull/42963), [hidden-state extraction](https://github.com/vllm-project/vllm/pull/49811)

(2026-10-vllm-release-notes) ROCm now defaults to Model Runner V2, with model-specific V1 exceptions removed. V2 supports variable-length GPU n-gram drafts, drain-then-commit elastic expert parallelism, pipeline parallelism combined with prefill context parallelism for MLA, and `STOCK_TORCH_COMPILE` mode. [#56360](https://github.com/vllm-project/vllm/pull/56360), [#40704](https://github.com/vllm-project/vllm/pull/40704), [#53934](https://github.com/vllm-project/vllm/pull/53934), [#59139](https://github.com/vllm-project/vllm/pull/59139), [#59079](https://github.com/vllm-project/vllm/pull/59079)

## Compilation, CUDA graphs, and autotuning

### Compilation and scheduler options

(0.7-0.10) In 0.7, V1 enables `torch.compile` by default, and `vllm serve "$MODEL" -O3` explicitly enables compilation. In 0.10, `vllm serve "$MODEL" --async-scheduling` opts into experimental overlap between scheduling and GPU execution.

### CUDA graph and compilation settings

(0.11-0.14) Version 0.11 defaults to `FULL_AND_PIECEWISE` CUDA graphs, retaining piecewise capture for workloads that only support it. Version 0.12 exposes optimization levels `-O0` through `-O3` for trading startup time against inference performance, and 0.13 removes the old `-O.xx` syntax.

### Triton autotuning override

(0.23-0.26) In 0.24, set `VLLM_TRITON_FORCE_FIRST_CONFIG=1` to skip Triton autotuning and use the first kernel configuration. [#42425](https://github.com/vllm-project/vllm/pull/42425)

### FP4 GEMM autotuning default

(0.26.0) The engine now skips CuTe DSL autotuning for `fp4_gemm` by default. [#48268](https://github.com/vllm-project/vllm/pull/48268)

### Blackwell CUDA graph capture default

(0.28.0) The default maximum CUDA graph capture size on Blackwell is now 1024. [#49390](https://github.com/vllm-project/vllm/pull/49390)

### Breakable CUDA graphs

Version 0.22 introduces experimental breakable CUDA graphs. Version 0.23 adds support for them in Model Runner V2. [#42304](https://github.com/vllm-project/vllm/pull/42304), [#44050](https://github.com/vllm-project/vllm/pull/44050)

### CUDA graphs with custom FlexAttention masks

Version 0.24 supports full CUDA graph capture with custom FlexAttention mask functions. [#45232](https://github.com/vllm-project/vllm/pull/45232)

## Async scheduling

### Async scheduling defaults and compatibility

(0.11-0.14) On 0.11.0, async scheduling can corrupt generated text during preemption. Version 0.14 enables async scheduling by default, including with structured outputs, and skips automatic enablement for pipeline parallelism, the CPU backend, and speculative methods other than MTP or EAGLE. To opt out, run `vllm serve "$MODEL" --no-async-scheduling`.

(0.15-0.18) Version 0.15 lifts the pipeline-parallel restriction on `--async-scheduling`, and 0.16 completes support for the combination. Run `vllm serve "$MODEL" --pipeline-parallel-size 2 --async-scheduling`.

(0.24.0) Multimodal models can use async scheduling when requests supply prompt embeddings. [#45673](https://github.com/vllm-project/vllm/pull/45673)

(0.28.0) Speculative decoding with a draft model now enables async scheduling automatically. [#48341](https://github.com/vllm-project/vllm/pull/48341)

## Configuration syntax and tuning presets

### Deployment tuning presets

(0.15-0.18) Version 0.17 accepts `--performance-mode balanced`, `--performance-mode interactivity`, or `--performance-mode throughput`. The same release adds `--moe-backend` for explicit MoE kernel selection.

### Nested engine flags and numeric suffixes

Pass a config object as JSON or set individual fields with dotted flags. Typed config objects accept bare numeric suffixes inside the JSON argument, with lowercase `k/m/g/t` for decimal and uppercase `K/M/G/T` for binary units. The same suffixes work on scalar limits such as `--kv-cache-memory-bytes` and `--max-num-scheduled-tokens`.

```sh
vllm serve "$MODEL" --compilation-config.max_cudagraph_capture_size=1024
vllm serve "$MODEL" --compilation-config '{"max_cudagraph_capture_size": 1K}'
```

### Dedicated flags for nested settings

Set each CUDA graph capture limit through its dedicated flag or its field in `--compilation-config`. The engine rejects duplicate settings for `cudagraph_capture_sizes`, `max_cudagraph_capture_size`, and the backend set by `--attention-backend` or `--attention-config.backend`.

### Concurrent-batch limit in VllmConfig

From 0.23, integrations that read `max_concurrent_batches` should look it up on `VllmConfig`. [#44274](https://github.com/vllm-project/vllm/pull/44274)

## Batch limits, admission, and context sizing

### Automatic context length

(0.11-0.14) Version 0.14 can size the context limit to available GPU memory at startup. Run `vllm serve "$MODEL" --max-model-len auto`.

### Scheduler KV-cache watermark

(0.23-0.26) Version 0.24 adds a KV-cache watermark that leaves room for active requests to grow, reducing preemptions. [#44594](https://github.com/vllm-project/vllm/pull/44594)

### Startup memory profile reuse

(0.26.0) Operators can opt in to persisting the memory-profiling result and reusing it on later server starts. [#47388](https://github.com/vllm-project/vllm/pull/47388)

### Batch token limit default

(0.28.0) The default `max_num_batched_tokens` rises from 8192 to 16384. Set the limit explicitly if a deployment depends on the lower cap. [#51726](https://github.com/vllm-project/vllm/pull/51726)

### Scheduler limits by entry point

The July 28 engine uses different automatic batch limits for `LLM` and `vllm serve`, and its CPU limits scale with `tensor_parallel_size * pipeline_parallel_size`. `--performance-mode throughput` doubles the automatic `max_num_batched_tokens` and `max_num_seqs` where those limits are unset.

### Batch token limits for long or multimodal inputs

With chunked prefill disabled, the engine raises the automatic `max_num_batched_tokens` to at least `max_model_len`. It can also raise the budget to fit the largest single item of a multimodal prefix language model, then applies `max_num_seqs * max_model_len` as the upper bound.

### Queue admission limits

(2026-09-vllm-release-notes) Cap the pending queue by request count, token count, or both. [#49445](https://github.com/vllm-project/vllm/pull/49445)

```sh
vllm serve "$MODEL" --max-num-queued-reqs 128 --max-num-queued-tokens 32768
```

### Sparse MLA workspace default

(2026-10-vllm-release-notes) `sparse_mla_prefill_workspace_factor` defaults to `2` when `max_model_len` exceeds 256K. [#61023](https://github.com/vllm-project/vllm/pull/61023)

### Startup validation

(2026-10-vllm-release-notes) Startup rejects incompatible `--prefix-match-unit` settings, `max_num_scheduled_tokens=0`, negative `--device-ids`, and HiSparse combined with `cudagraph_mode=FULL`. [#58021](https://github.com/vllm-project/vllm/pull/58021), [#60714](https://github.com/vllm-project/vllm/pull/60714), [#49053](https://github.com/vllm-project/vllm/pull/49053), [#59688](https://github.com/vllm-project/vllm/pull/59688)

## Device placement

### Device placement and visibility masks

(0.24.0) Use the `device_ids` argument for explicit device placement. The engine leaves `CUDA_VISIBLE_DEVICES` under the caller's control, and use of that variable on ROCm is deprecated. [#45026](https://github.com/vllm-project/vllm/pull/45026), [#46636](https://github.com/vllm-project/vllm/pull/46636)

Integer `--device-ids` values index the visible set when a GPU visibility mask is present. Use distinct integers or distinct UUIDs within a single list, and select GPUs through placement groups on Ray.

```sh
CUDA_VISIBLE_DEVICES=2,5 vllm serve "$MODEL" --tensor-parallel-size 2 --device-ids 0,1
```

## Attention backends and custom implementations

### Attention backend configuration

(0.11-0.14) In 0.13, migrate `VLLM_ATTENTION_BACKEND` to `--attention-backend`. For an MLA deployment with prefix caching disabled, use `--attention-backend TRITON_MLA`. In 0.14, offline callers can pass `attention_config` to `LLM`.

### Attention backend defaults and selection

(0.15-0.18) Version 0.15 defaults to FlashInfer MLA with TRTLLM prefill on Blackwell, and 0.17 adds FlashAttention 4. Version 0.18 accepts `--attention-backend auto` for automatic backend selection and disables cascade attention by default.

### MLA backend defaults

(0.19-0.22) Version 0.19 defaults to FlashInfer for sparse MLA with an FP8 KV cache. Version 0.20 defaults to FlashAttention 4 for MLA prefill and supports paged KV with head dimension 512 on SM90 and later.

### MLA prefill backend registration

(0.23.0) Extensions can register out-of-tree MLA prefill backends. [#43325](https://github.com/vllm-project/vllm/pull/43325)

### FlashAttention block sizes and MLA backends

(0.25.0) Hybrid models can use FlashAttention without the previous block-size restriction. Hopper deployments can select sparse MLA with `--attention-backend FLASH_ATTN_MLA_SPARSE`, and ROCm deployments can select `ROCM_AITER_FA` for MLA prefill. [#36701](https://github.com/vllm-project/vllm/pull/36701), [#46189](https://github.com/vllm-project/vllm/pull/46189), [#45033](https://github.com/vllm-project/vllm/pull/45033)

### Attention backends per KV-cache group

(0.23-0.26) Version 0.26 can select a different attention backend for each KV-cache group in a hybrid model. Attention backends declare sliding-window support as a capability. [#48012](https://github.com/vllm-project/vllm/pull/48012), [0.26 engine core](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#engine-core)

### Sparse MLA decoding

(0.28.0) The new sparse MLA path supports ordinary decoding, multi-token prediction (MTP), and DSpark speculation. [#51538](https://github.com/vllm-project/vllm/pull/51538)

### Gated DeltaNet prefill backend

Select the Gated DeltaNet prefill implementation with `--gdn-prefill-backend flashinfer`, `--gdn-prefill-backend triton`, or `--gdn-prefill-backend cutedsl`.

### Text-only attention for prefix language models

In 0.27, text-only serving of a prefix language model can select attention backends that would be ineligible for its multimodal path. [#48796](https://github.com/vllm-project/vllm/pull/48796)

### AITER attention sinks

In 0.23, the ROCm AITER FlashAttention backend supports attention sinks. [#43817](https://github.com/vllm-project/vllm/pull/43817)

## Sampling, seeds, and output controls

### Engine seed and disabled top-k

(0.7-0.10) The engine seed defaults to `None` in 0.8, then defaults to `0` for V1 in 0.9. In 0.9, use `SamplingParams(top_k=0)` to disable top-k filtering, with `-1` still accepted, and expect the V1 engine seed to affect the caller's random state if `VLLM_USE_V1_MULTIPROCESSING=0`.

### Per-request streaming interval

(0.27.0) Set `SamplingParams(stream_interval=4)` to control how often a streaming request emits output. [#49754](https://github.com/vllm-project/vllm/pull/49754)

### Deterministic decode replay

(2026-09-vllm-release-notes) Use `trace_decode_token_ids` to replay a recorded decode token sequence deterministically. [#46701](https://github.com/vllm-project/vllm/pull/46701)

### Prompt logprob token IDs

(2026-10-vllm-release-notes) Supply `SamplingParams.prompt_logprob_token_ids` per row. [#56984](https://github.com/vllm-project/vllm/pull/56984)

### Offline chat priority

(2026-10-vllm-release-notes) `LLM.chat()` now accepts the `priority` keyword. [#57243](https://github.com/vllm-project/vllm/pull/57243)

### Watermarking request default

(2026-10-vllm-release-notes) With engine-level watermarking configured, omitting the request's watermarking field enables it. Pass `false` to opt out. [#56801](https://github.com/vllm-project/vllm/pull/56801)

## Worker control, pause, and sleep

### Worker control for post-training

(0.7-0.10) In 0.7, post-training controllers gain `LLM.collective_rpc` for worker calls along with `LLM.sleep`, `LLM.wake_up`, and `LLM.reset_prefix_cache`. Version 0.10 adds worker RPCs for reloading weights and updating configuration while the engine is running.

### Training weight synchronization and request pause

(0.15-0.18) Version 0.16 adds NCCL weight synchronization, layerwise reloading, and engine pause and resume that preserves requests. Version 0.17 adds IPC weight synchronization and sleep level 0 with enqueue and wait, and 0.18 gates insecure weight-sync deserialization behind an explicit opt-in.

### Sleep-mode backends

(0.25.0) Platform integrations can supply a pluggable sleep-mode backend. Sleep-mode capability flags work independently of the distributed communicator. [#44074](https://github.com/vllm-project/vllm/pull/44074), [#47243](https://github.com/vllm-project/vllm/pull/47243)

### Aborting requests from the RLHF API

(0.23-0.26) Training controllers using the RLHF development API can call `/abort_requests` to cancel requests. [0.26 API and frontend](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#api--frontend)

### Releasing tagged allocations during training

Version 0.28 adds `CuMemAllocator.discard()`, which lets training integrations release GPU allocations selectively by tag. [#52514](https://github.com/vllm-project/vllm/pull/52514)

### Level 2 sleep with LoRA

Version 0.28 supports the level 2 sleep, wake, and weight reload sequence with LoRA enabled. [#39935](https://github.com/vllm-project/vllm/pull/39935)

### Sleep settings and responses

(2026-10-vllm-release-notes) Use `--sleep-preserve-parameter-names 'draft.*'` to preserve matching parameters during sleep. Enable `sleep_mode_offload_cudagraph` to opt in to CUDA graph offloading. Level 2 sleep preserves FP8 KV scales. Invalid sleep levels return HTTP 400. [#61046](https://github.com/vllm-project/vllm/pull/61046), [#59160](https://github.com/vllm-project/vllm/pull/59160), [#59523](https://github.com/vllm-project/vllm/pull/59523), [#57163](https://github.com/vllm-project/vllm/pull/57163), [#52864](https://github.com/vllm-project/vllm/pull/52864)

## Weight synchronization and rollout metadata

### Explicit training weight-update boundaries

(0.19-0.22) Version 0.21 adds `/start_weight_update` and `/finish_weight_update` so training clients can mark the beginning and end of weight synchronization.

### Sparse NCCL weight updates

(0.23.0) NCCL weight synchronization can apply sparse updates in place to the serving model. [#40096](https://github.com/vllm-project/vllm/pull/40096)

### Runtime draft weight updates

(0.23-0.26) The speculative draft model's weights can be updated while the engine is running. [#46725](https://github.com/vllm-project/vllm/pull/46725)

### Rollout weight versions

(0.27.0) RL rollout outputs can carry a weight-version tag so a trainer can associate each rollout with the weights that generated it. [#49040](https://github.com/vllm-project/vllm/pull/49040)

### Stateful trainer weight transfers

(0.28.0) Trainer integrations can use stateful sends with both NCCL and sparse NCCL weight transfer. [#50902](https://github.com/vllm-project/vllm/pull/50902)

### Stateful IPC weight transfers

Trainer integrations can use stateful sends over IPC in 0.27. [#48981](https://github.com/vllm-project/vllm/pull/48981)

### Router replay with FlashInfer MoE

Version 0.27 can return router replay output from the FlashInfer monolithic MoE kernel for training integrations that consume routing decisions. [#44214](https://github.com/vllm-project/vllm/pull/44214)

### Sharded trainer weight transfers

(2026-09-vllm-release-notes) The `sharded_rdt` weight-transfer backend lets each worker pull its own tensor-parallel or expert-parallel weight shard over NIXL or Ray Direct Transport. [#43375](https://github.com/vllm-project/vllm/pull/43375)

### Rank-local and sparse weight updates

(2026-09-vllm-release-notes) Trainer integrations can send rank-local updates over IPC. Sparse updates expressed in checkpoint coordinates can go through native weight loaders. [#52497](https://github.com/vllm-project/vllm/pull/52497), [#50723](https://github.com/vllm-project/vllm/pull/50723), [#53751](https://github.com/vllm-project/vllm/pull/53751)

### Weight transfer and rollout metadata

(2026-10-vllm-release-notes) Training integrations can use the `modelexpress` weight-transfer backend, call `POST /weight_checker`, and release weight-transfer communicators while serving inference. Rollout outputs can carry token-level weight-version spans, and `--enable-nccl-comm-suspend` allows the MNNVL workspace to be released. [#58399](https://github.com/vllm-project/vllm/pull/58399), [#51350](https://github.com/vllm-project/vllm/pull/51350), [#61060](https://github.com/vllm-project/vllm/pull/61060), [#59582](https://github.com/vllm-project/vllm/pull/59582), [#61070](https://github.com/vllm-project/vllm/pull/61070), [#59360](https://github.com/vllm-project/vllm/pull/59360)

### Weight loading compatibility

(2026-10-vllm-release-notes) Fast Start and the sharded-state loader support pipeline parallelism. `reload_weights` supports the `runai_streamer` load format. [#55477](https://github.com/vllm-project/vllm/pull/55477), [#52110](https://github.com/vllm-project/vllm/pull/52110), [#58124](https://github.com/vllm-project/vllm/pull/58124)

## Selective parameter offloading

### Selective parameter offloading

(0.15-0.18) Version 0.17 supports selecting which weights to offload to CPU and prefetching offloaded weights before use.

Pass parameter names to `--cpu-offload-params` for UVA offload or `--offload-params` for prefetch offload. Configure prefetch groups with `--offload-group-size` and `--offload-num-in-group`, and set the prefetch step with `--offload-prefetch-step`.

(2026-09-vllm-release-notes) `--cpu-offload-params` can select parameters in vision and audio towers. CPU offloading also works on ROCm 7.13 and later. [#53120](https://github.com/vllm-project/vllm/pull/53120), [#43018](https://github.com/vllm-project/vllm/pull/43018)

## Platform-specific memory and batching behavior

### Container memory checks

(0.27.0) The engine respects cgroup memory limits across platforms and fails early if `/dev/shm` is too small. Size the container's shared-memory mount for the deployment. [#49966](https://github.com/vllm-project/vllm/pull/49966), [#48879](https://github.com/vllm-project/vllm/pull/48879)

### Prefix caching and chunked prefill defaults

Supported hybrid models in the July 28 engine require `--enable-prefix-caching` to opt in. That engine forces prefix caching and chunked prefill off on RISC-V CPUs even if explicitly enabled.

### NUMA binding in restricted environments

From 0.24, startup can continue when the environment blocks `numactl --membind`. [#45438](https://github.com/vllm-project/vllm/pull/45438)

### Pinned memory on WSL2

Version 0.24 supports pinned host memory under WSL2. [#41496](https://github.com/vllm-project/vllm/pull/41496)

### Shared-memory tensor arena

(2026-10-vllm-release-notes) `--enable-shm-tensor-arena` now defaults to on. The arena uses shared memory to distribute large multimodal tensors to workers. [#51207](https://github.com/vllm-project/vllm/pull/51207)
