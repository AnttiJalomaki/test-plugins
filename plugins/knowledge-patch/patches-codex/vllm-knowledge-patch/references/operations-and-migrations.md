# Operations and Migrations

## Engine, configuration, and Python API migrations

### V0 engine removal

(0.11-0.14) Version 0.11 makes V1 the only engine and removes the V0 implementations and options such as `max_seq_len_to_capture`. Version 0.12 also removes `num_lookahead_slots`, `best_of`, and LoRA extra vocabulary support.

### Config and plugin migrations

(0.11-0.14) Version 0.12 deprecates the `xformers` backend and explicit `seed=None`. Version 0.13 removes the `embed_input_ids` and `embed_multimodal` fallbacks for model plugins and deprecates `--convert reward` in favor of `--convert embed`.

### Removed serving fields and settings

(0.15-0.18) Version 0.16 removes the deprecated `reasoning_content` message field and `VLLM_ALL2ALL_BACKEND` environment variable. Version 0.17 removes per-request logits processors, and 0.18 removes `swap_space`.

### Deprecated and removed settings

(0.19-0.22) Version 0.19 deprecates `--calculate-kv-scales` and `--disable-frontend-multiprocessing`, and removes per-tensor-per-channel FP8 and Sparse24 support. Version 0.22 removes deprecated MLA prefill arguments and the old import locations of `get_tokenizer` and `resolve_hf_chat_template`.

### PagedAttention removal

(0.25.0) The legacy PagedAttention implementation has been removed. [#47361](https://github.com/vllm-project/vllm/pull/47361)

### Partial prefill options removed

(0.27.0) Remove `max_num_partial_prefills` and `max_long_partial_prefills` from engine configuration when upgrading. The corresponding `--max-num-partial-prefills` and `--max-long-partial-prefills` CLI flags are also removed. [#49244](https://github.com/vllm-project/vllm/pull/49244)

### Fused MoE factory rename

(0.27.0) Custom integrations that reference `FusedMoE` need to update the symbol to `FusedMoEFactory`. [#44941](https://github.com/vllm-project/vllm/pull/44941)

### Removed engine settings

(0.28.0) Remove `calculate_kv_scales` and `override_attention_dtype` from existing configurations. The former enabled runtime calculation of KV-cache scales, which this release removes. [#49389](https://github.com/vllm-project/vllm/pull/49389), [#48684](https://github.com/vllm-project/vllm/pull/48684)

### Removed compilation passes

(2026-10-vllm-release-notes) Remove `PassConfig.enable_sp`, `fuse_gemm_comms`, and `sp_min_token_num` from compilation configs. The `torch.compile` sequence parallelism and AsyncTP passes have been removed. [#60517](https://github.com/vllm-project/vllm/pull/60517)

### Removed cascade attention

(2026-10-vllm-release-notes) Remove `--disable-cascade-attn` from launch scripts. Cascade attention has been removed, and the flag emits a warning before its scheduled removal in 0.33. [#61126](https://github.com/vllm-project/vllm/pull/61126)

### Removed Mamba cache mode

(2026-10-vllm-release-notes) `--mamba-cache-mode all` now fails validation. [#58997](https://github.com/vllm-project/vllm/pull/58997)

### Removed Python and benchmark interfaces

(2026-10-vllm-release-notes) For pause calls that used `wait_for_inflight_requests`, pass `mode="wait"`. Remove calls to `AsyncLLM.pause_generation()`, `IOProcessor.output_to_response`, `vllm.scripts.main()`, and imports of `vllm._rust_tool_parser`; throughput benchmarks must stop using `--dataset` and the `sonnet` dataset. [#60923](https://github.com/vllm-project/vllm/pull/60923), [#60129](https://github.com/vllm-project/vllm/pull/60129), [#59744](https://github.com/vllm-project/vllm/pull/59744)

## Serving and model implementation migrations

### Legacy model implementations

(0.25.0) Several legacy model implementations were removed. The linked changes identify which checkpoints are affected. [#46362](https://github.com/vllm-project/vllm/pull/46362), [#46605](https://github.com/vllm-project/vllm/pull/46605), [#46706](https://github.com/vllm-project/vllm/pull/46706), [#47143](https://github.com/vllm-project/vllm/pull/47143), [#47263](https://github.com/vllm-project/vllm/pull/47263), [#46806](https://github.com/vllm-project/vllm/pull/46806)

### Legacy API server entry point

(0.25.0) The legacy `api_server.py` has moved to the examples directory. [#46783](https://github.com/vllm-project/vllm/pull/46783)

### Serving module deprecation

(2026-09-vllm-release-notes) Replace `python -m vllm.entrypoints.openai.api_server` in launch scripts with `vllm serve "$MODEL"`. [#52131](https://github.com/vllm-project/vllm/pull/52131)

### Native model implementation changes

(2026-09-vllm-release-notes) Check existing checkpoints against the removed architectures and the native implementations migrated to the Transformers modeling backend before upgrading. [Removed architectures](https://github.com/vllm-project/vllm/pull/53608), [backend migrations](https://github.com/vllm-project/vllm/pull/53615)

## Quantization and kernel setting migrations

### Removed quantization formats

(0.15-0.18) Version 0.15 removes DeepSpeedFp8 and RTN and deprecates HQQ. Version 0.16 removes BitBlas and Marlin 24.

### GPTQ backend consolidation

(0.22.0) The GPTQ backend previously identified by `gptq_marlin` is consolidated under `auto_gptq`. This affects configurations that select the GPTQ backend by name. [#38288](https://github.com/vllm-project/vllm/pull/38288)

### Backend selection flags

(0.22.0) Migrate environment-based kernel selection to `--moe-backend` for MoE layers or `--linear-backend` for linear layers where the flags cover those settings. [#43148](https://github.com/vllm-project/vllm/pull/43148)

```sh
vllm serve "$MODEL" --linear-backend "$LINEAR_BACKEND"
```

### CPU AWQ backend consolidation

(0.23.0) Configurations that selected `cpu_awq` can select `awq_marlin`, which now includes the CPU AWQ path. [#43841](https://github.com/vllm-project/vllm/pull/43841)

### GGUF quantization plugin

(0.24.0) GGUF quantization moves to a plugin. Ensure the plugin is available in deployments that load quantized GGUF checkpoints. [#39612](https://github.com/vllm-project/vllm/pull/39612)

### Retired quantization selectors and classes

(0.25.0) ROCm no longer lists `gptq_marlin` as a supported quantization scheme. The old online FP8 MoE quantization class is deprecated. [#46655](https://github.com/vllm-project/vllm/pull/46655), [#44514](https://github.com/vllm-project/vllm/pull/44514)

### bitsandbytes moves to a plugin

(0.28.0) Install the out-of-tree bitsandbytes plugin to continue loading bitsandbytes checkpoints after upgrading. [#43529](https://github.com/vllm-project/vllm/pull/43529)

### Removed kernel settings

(2026-09-vllm-release-notes) Replace `VLLM_TEST_FORCE_FP8_MARLIN` with explicit `--linear-backend` or `--moe-backend` selection. Remove `VLLM_ROCM_USE_AITER_FP4_ASM_GEMM` because ROCm now defaults to preshuffled W4A4 assembly GEMM, and drop the retired `--attention-config.use_prefill_decode_attention` setting. [#52182](https://github.com/vllm-project/vllm/pull/52182), [#53141](https://github.com/vllm-project/vllm/pull/53141), [#52557](https://github.com/vllm-project/vllm/pull/52557)

## Python, PyTorch, CUDA, and compiler requirements

### Wheel and runtime requirements

(0.7-0.10) Version 0.8 pairs PyTorch 2.6.0 with default CUDA 12.4 wheels. Version 0.9 moves to PyTorch 2.7.0 and default CUDA 12.8 wheels, drops CUDA 12.4, and provides CUDA 12.6 artifacts, while 0.10 moves CUDA builds to PyTorch 2.7.1.

### Wheel and build requirements

(0.11-0.14) Version 0.11 moves CPU builds to PyTorch 2.8 and requires C++17 for source builds. Version 0.12 moves to PyTorch 2.9.0 with CUDA 12.9, and 0.14 requires PyTorch 2.9.1 with the default wheel still built for CUDA 12.9.

### Runtime upgrade and CUDA library resolution

(0.15-0.18) The CPU runtime moves to PyTorch 2.10 in 0.15, and 0.17 raises the runtime baseline to PyTorch 2.10.0. For `CUBLAS_STATUS_INVALID_VALUE` with CUDA 12.9+, the 0.17 workarounds include removing system CUDA library paths from `LD_LIBRARY_PATH` or installing with `uv pip install vllm --torch-backend=auto`, and the 0.18 notes point to a refreshed PyTorch 2.10.0 wheel that fixes the mismatch.

### CUDA, PyTorch, and wheel requirements

(0.19-0.22) Version 0.20 moves the default CUDA wheel and serving image to CUDA 13.0, upgrades CUDA and XPU to PyTorch 2.11, and adds Python 3.14 support. For CUDA 12.9, use `uv pip install vllm==0.20.0 --torch-backend=cu129`. The CUDA 13.0 wheels move to `manylinux_2_28` in 0.21, followed by the CUDA 12.9 wheels in 0.22.

### C++20 source builds

(0.19-0.22) Version 0.21 requires a C++20-compatible compiler when building from source.

### Transformers major-version migration

(0.19-0.22) Version 0.20 supports `transformers>=5` and version 0.21 deprecates Transformers v4.

### PyTorch 2.13 upgrade

(0.27.0) Upgrade the runtime to PyTorch 2.13.0 with torchvision 0.28.0 and Triton 3.7.1. CPU and XPU builds also move to PyTorch 2.13, so rebuild deployment environments and extensions that depend on the previous runtime. [#48155](https://github.com/vllm-project/vllm/pull/48155), [#50412](https://github.com/vllm-project/vllm/pull/50412), [#48677](https://github.com/vllm-project/vllm/pull/48677)

### Runtime and source-build requirements

(2026-10-vllm-release-notes) vLLM 0.32 requires Python 3.11–3.14, `transformers>=5.16.1,<5.20.0`, and `tokenizers>=0.23.2`. CUDA source builds require GCC 13, and macOS wheels now use the stable Python ABI. [#60402](https://github.com/vllm-project/vllm/pull/60402), [#57387](https://github.com/vllm-project/vllm/pull/57387), [#59762](https://github.com/vllm-project/vllm/pull/59762), [#59796](https://github.com/vllm-project/vllm/pull/59796), [#60259](https://github.com/vllm-project/vllm/pull/60259), [#60312](https://github.com/vllm-project/vllm/pull/60312)

## Accelerator and model-loading dependencies

### Optional runtime dependencies

(0.15-0.18) Version 0.16 deprecates IPEX for XPU in favor of `vllm-xpu-kernels`. In 0.18, install Ray explicitly for Ray-backed deployments, and `kaldi_native_fbank` becomes optional.

### Build and runtime dependencies

(0.23.0) The release moves to ROCm 7.2.3 with AITER 0.1.13.post1, FlashInfer 0.6.12, XPU kernels 0.1.7, and `tpu-inference` 0.21.0. FlashInfer CuTe DSL JIT builds use `libcublas-dev`. [#43136](https://github.com/vllm-project/vllm/pull/43136), [#44265](https://github.com/vllm-project/vllm/pull/44265), [#44036](https://github.com/vllm-project/vllm/pull/44036), [#41019](https://github.com/vllm-project/vllm/pull/41019), [#44621](https://github.com/vllm-project/vllm/pull/44621), [#39855](https://github.com/vllm-project/vllm/pull/39855)

### Accelerator dependencies

(0.24.0) ROCm moves to PyTorch 2.11. XPU moves to `torch-xpu` 2.12, `vllm-xpu-kernels` 0.1.10, and NIXL 0.10.1, while TPU moves to `tpu-inference` 0.22.1. [#45362](https://github.com/vllm-project/vllm/pull/45362), [#42262](https://github.com/vllm-project/vllm/pull/42262), [#40367](https://github.com/vllm-project/vllm/pull/40367), [#40287](https://github.com/vllm-project/vllm/pull/40287), [#45793](https://github.com/vllm-project/vllm/pull/45793)

### Serving dependencies and container builds

(0.24.0) The server requires Starlette 1.0.1 or later, and `mistral_common` is now optional. CUDA Dockerfiles use GCC 12 for C++20 builds. [#45675](https://github.com/vllm-project/vllm/pull/45675), [#45305](https://github.com/vllm-project/vllm/pull/45305), [#44923](https://github.com/vllm-project/vllm/pull/44923)

### Runtime dependencies

(0.25.0) The release updates FlashInfer to 0.6.13, `tpu-inference` to 0.23.0, `aiter` to 0.1.16.post2, `vllm_xpu_kernels` to 0.1.10.1, and `huggingface-hub` to 1.22.0. ROCm uses the PyTorch 2.11 stable ABI, and FlashAttention 3 builds against the PyTorch stable API. [#46683](https://github.com/vllm-project/vllm/pull/46683), [#46568](https://github.com/vllm-project/vllm/pull/46568), [#46692](https://github.com/vllm-project/vllm/pull/46692), [#46607](https://github.com/vllm-project/vllm/pull/46607), [#47551](https://github.com/vllm-project/vllm/pull/47551), [#47128](https://github.com/vllm-project/vllm/pull/47128), [#46644](https://github.com/vllm-project/vllm/pull/46644)

(0.23-0.26) Version 0.26 updates Transformers to 5.13.0, FlashInfer to 0.6.14, `tpu-inference` to 0.24.0, and `vllm_xpu_kernels` to 0.1.11.1. [#47867](https://github.com/vllm-project/vllm/pull/47867), [0.26 dependencies](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#dependencies)

### NIXL dependency

(0.26.0) The release updates NIXL to 1.3.1. [#47559](https://github.com/vllm-project/vllm/pull/47559)

### FlashMLA build ABI

(0.26.0) FlashMLA is built against the stable PyTorch ABI. [#48174](https://github.com/vllm-project/vllm/pull/48174)

### Accelerator and model-loading dependencies

(0.27.0) The release updates Transformers to 5.14.1, FlashInfer to 0.6.16.post3, AITER to 0.1.19, and `tpu-inference` to 0.26.0. The serving image ships NCCL 2.30.7, which enables DeepEP v2 in that image. [#49223](https://github.com/vllm-project/vllm/pull/49223), [#50892](https://github.com/vllm-project/vllm/pull/50892), [#49361](https://github.com/vllm-project/vllm/pull/49361), [#50522](https://github.com/vllm-project/vllm/pull/50522), [#45321](https://github.com/vllm-project/vllm/pull/45321)

### Native runtime dependencies

(2026-10-vllm-release-notes) The release updates NIXL to 1.5.0 and CuTe DSL to 4.8.0. ROCm deployments use AITER 0.1.24.post1 and MoRI 1.2.3.post1. [#56907](https://github.com/vllm-project/vllm/pull/56907), [#59480](https://github.com/vllm-project/vllm/pull/59480), [#59794](https://github.com/vllm-project/vllm/pull/59794), [#56073](https://github.com/vllm-project/vllm/pull/56073)

### FlashInfer kernel installation and autotuning

(2026-10-vllm-release-notes) Run `vllm download-kernels` to install precompiled FlashInfer kernels. The wheel drops its `flashinfer-jit-cache` dependency. `vllm preload --preload-autotune` preserves the autotune table across restarts. [#58765](https://github.com/vllm-project/vllm/pull/58765), [#60052](https://github.com/vllm-project/vllm/pull/60052), [#60085](https://github.com/vllm-project/vllm/pull/60085)

## Wheels, containers, and source builds

### Non-root serving image

(0.22.0) The serving-image Dockerfile adds a non-root build target for deployments that require the server to run as an unprivileged user. [#40275](https://github.com/vllm-project/vllm/pull/40275)

### Deployment images

(0.23-0.26) Version 0.26 adds nightly and release XPU images and arm64 image builds for SM10x and SM110. Power container builds use prebuilt wheels. [#48126](https://github.com/vllm-project/vllm/pull/48126), [#48041](https://github.com/vllm-project/vllm/pull/48041), [#46017](https://github.com/vllm-project/vllm/pull/46017)

### Native macOS CPU wheels

(0.26.0) The CPU build now produces native arm64 wheels for macOS. [#48289](https://github.com/vllm-project/vllm/pull/48289)

### ROCm runtime and wheel installation

(0.28.0) The ROCm stack moves to PyTorch 2.12 and Triton 3.7. Use the release-specific ROCm 7.2.2 wheel index. [#50607](https://github.com/vllm-project/vllm/pull/50607), [release artifacts](https://github.com/vllm-project/vllm/releases/tag/v0.28.0)

```sh
pip install vllm --extra-index-url https://wheels.vllm.ai/rocm/0.28.0/rocm722
```

### Runtime container base

(0.28.0) The runtime image moves to Ubuntu 24.04 and ships `rdma-core` newer than 44. [#51058](https://github.com/vllm-project/vllm/pull/51058)

### CUDA 12.9 serving image tags

For the 0.28 release, select the `-cu129` tag explicitly when deploying with CUDA 12.9. The `-cu129-ubuntu2404` variant also selects Ubuntu 24.04. [0.28 release artifacts](https://github.com/vllm-project/vllm/releases/tag/v0.28.0)

```sh
docker pull vllm/vllm-openai:v0.28.0-cu129
docker pull vllm/vllm-openai:v0.28.0-cu129-ubuntu2404
```

### NIXL wheels in CUDA images

Version 0.22.1 keeps the NIXL wheel that matches the container's CUDA major version. This resolves the `libcudart.so.12` import failure for `nixl_ep` in CUDA 13 images. [#44266](https://github.com/vllm-project/vllm/pull/44266)

### Build variant selection

(2026-09-vllm-release-notes) Builds that select an unavailable precompiled CUDA variant now fail. The Rust frontend build uses `protox` in place of `protoc`. [#52545](https://github.com/vllm-project/vllm/pull/52545), [#52892](https://github.com/vllm-project/vllm/pull/52892)

### ROCm and XPU wheel indexes

(2026-09-vllm-release-notes) Version 0.29.0 publishes ROCm wheels on the ROCm 7.2.3 index and XPU wheels on a versioned XPU index. [Release wheels](https://github.com/vllm-project/vllm/releases/tag/v0.29.0#python-wheels)

```sh
# ROCm
pip install vllm --extra-index-url https://wheels.vllm.ai/rocm/0.29.0/rocm723

# XPU
uv pip install vllm --extra-index-url https://wheels.vllm.ai/0.29.0/xpu \
  --extra-index-url https://download.pytorch.org/whl/xpu --index-strategy unsafe-best-match
```

### Precompiled wheels for source checkouts

(2026-10-vllm-release-notes) With `VLLM_USE_PRECOMPILED` enabled, a source build can find a compatible published wheel within the last 20 commits. [#58871](https://github.com/vllm-project/vllm/pull/58871)

## Authentication, browser origins, and serialization

### Worker serialization

(0.7-0.10) Version 0.9 gates V1's pickle serialization fallback behind `VLLM_ALLOW_INSECURE_SERIALIZATION`. Worker integrations that depend on the fallback can enable it with `VLLM_ALLOW_INSECURE_SERIALIZATION=1`.

### Serving authentication

(0.19-0.22) Version 0.22 applies API-key authorization to `/v2` endpoints. Clients of a server configured with an API key must authenticate on those routes.

(0.24.0) The Rust frontend supports API-key authentication and CORS. [#44321](https://github.com/vllm-project/vllm/pull/44321), [#45753](https://github.com/vllm-project/vllm/pull/45753)

(0.28.0) `--api-key` protects a subset of server endpoints. Enforce authentication at ingress when the deployment requires it for every route. [#51999](https://github.com/vllm-project/vllm/pull/51999)

### Browser origins

(2026-10-vllm-release-notes) CORS defaults to an empty origin allowlist in both frontends. Configure `--allowed-origins` for browser clients on a separate origin. [#61009](https://github.com/vllm-project/vllm/pull/61009)

```sh
vllm serve "$MODEL" --allowed-origins '["https://app.example.com"]'
```

## Health, TLS, logging, and shutdown

### Serving health and load

(0.7-0.10) Version 0.8 adds `/load` for server load statistics and `/is_sleeping` for checking sleep state. The HTTP server also gains support for rotating TLS keys while serving.

### Model inspection

(0.11-0.14) Version 0.14 exposes the loaded modules, attention backends, and quantization in the model inspection view. Start the server with `VLLM_LOG_MODEL_INSPECTION=1 vllm serve "$MODEL"` or call `print(llm)` on an existing `LLM` instance.

### Frontend process count and configuration

(0.15-0.18) In 0.15, the server can choose `api_server_count` based on data-parallel size. Version 0.16 accepts nested configuration in YAML and adds `--disable-access-log-for-endpoints` to suppress access logs for selected routes.

### Serving timeouts

(0.15-0.18) Version 0.18 adds `--distributed-timeout-seconds` for distributed operations and a graceful shutdown timeout for in-flight requests.

### CPU distributed timeout

(0.19-0.22) Version 0.22 adds `--cpu-distributed-timeout-seconds` to control the timeout for CPU distributed operations.

### Rust frontend TLS

(0.25.0) The Rust frontend supports static HTTPS and mutual TLS for HTTP and gRPC. Its TLS implementation uses `native-tls` and OpenSSL. [#45890](https://github.com/vllm-project/vllm/pull/45890), [#46696](https://github.com/vllm-project/vllm/pull/46696)

### Request logging levels

With `--enable-log-requests`, INFO logs the request ID, parameters, and LoRA request, and DEBUG also logs prompt inputs. Set the level with `VLLM_LOGGING_LEVEL` and use `--aggregate-engine-logging` to combine engine statistics across data-parallel ranks.

### Shutdown timeout semantics

`--shutdown-timeout` defaults to `0`, which aborts in-flight requests on shutdown. Set a positive number of seconds to let them finish within that window.

## Metrics and cache events

### Prometheus metric deprecations

(0.7-0.10) Version 0.8 deprecates `vllm:time_in_queue_requests`, `vllm:model_forward_time_milliseconds`, and `vllm:model_execute_time_milliseconds` and adds the `--show-hidden-metrics-for-version` compatibility flag. Version 0.10 deprecates the `gpu_` prefix for metrics that also apply to other devices.

### Inter-token latency metric migration

(0.15-0.18) In 0.15, update monitoring queries from `vllm:time_per_output_token_seconds` to `vllm:inter_token_latency_seconds`.

### KV cache event metadata

(0.22.0) KV cache events now expose cache metadata to event consumers. [#40984](https://github.com/vllm-project/vllm/pull/40984)

### KV transfer accounting

(0.23.0) `iteration_tokens_total` excludes tokens transferred by KV connectors. [#43346](https://github.com/vllm-project/vllm/pull/43346)

### Cache and parser observability

(0.24.0) `vllm:cache_config_info` reports group-aware KV cache capacity, and `vllm:tool_call_parser_invocations_total` counts tool-parser calls. KV event consumers can receive map-encoded events. [#42206](https://github.com/vllm-project/vllm/pull/42206), [#44448](https://github.com/vllm-project/vllm/pull/44448), [#42892](https://github.com/vllm-project/vllm/pull/42892)

### Per-request timing metrics

(0.25.0) Chat Completions and Completions responses can expose request timings in the `metrics` field. [#46768](https://github.com/vllm-project/vllm/pull/46768)

### KV offloading metrics and events

(0.23-0.26) KV offloading exposes metrics with separate CPU cache usage gauges for reads and writes. Event consumers can receive `BlockStored` events from the offloading tiers. [#45958](https://github.com/vllm-project/vllm/pull/45958), [0.26 engine core](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#engine-core)

### Tier lookup latency metrics

(0.26.0) Tiered KV offloading reports synchronous and asynchronous lookup delays in separate histograms. [#47679](https://github.com/vllm-project/vllm/pull/47679)

### KV offloading metrics rename

(0.28.0) Update monitoring queries from `kv_offload_tiering_block_queries` and `kv_offload_tiering_block_hits` to `kv_offload_tiering_chunk_queries` and `kv_offload_tiering_chunk_hits`. These counters now use chunks as their unit. [#52812](https://github.com/vllm-project/vllm/pull/52812)

### Serving metrics and log formatting

(2026-10-vllm-release-notes) Scrape `vllm:prompt_tokens_cached_by_source_total`, `vllm:num_requests_kv_fetch_by_stage`, `vllm:admission_rejections_total`, and `vllm:watermark_requests` for cache and admission telemetry. Set histogram buckets with `--custom-histogram-buckets` or configure JSON logs through `LoggingConfig.formatter`. [#56318](https://github.com/vllm-project/vllm/pull/56318), [#58874](https://github.com/vllm-project/vllm/pull/58874), [#55812](https://github.com/vllm-project/vllm/pull/55812), [#58715](https://github.com/vllm-project/vllm/pull/58715), [#48867](https://github.com/vllm-project/vllm/pull/48867), [#58739](https://github.com/vllm-project/vllm/pull/58739)

## Benchmarking and deployment recipes

### Serving benchmarks

(0.23.0) `vllm bench serve` can replay supported workload traces with timing. Use `--chat-template-kwargs '{"enable_thinking":true}'` to benchmark thinking mode with a chat template that supports that switch. [#39795](https://github.com/vllm-project/vllm/pull/39795), [#44244](https://github.com/vllm-project/vllm/pull/44244)

(0.24.0) `vllm bench serve` supports the BFCL tool-calling dataset. Multi-turn benchmarks accept an API key and custom HTTP headers. [#42457](https://github.com/vllm-project/vllm/pull/42457), [#44516](https://github.com/vllm-project/vllm/pull/44516)

### Interactive chat timings

(0.23-0.26) Starting in 0.25, `vllm chat` prints time to first token and tokens per second. [#46775](https://github.com/vllm-project/vllm/pull/46775)

### Native Rust benchmark CLI

(0.23-0.26) The Rust frontend release includes the native `vllm-bench` port. [0.26 API and frontend](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#api--frontend)

### Rust benchmark delegation

(0.27.0) `vllm bench serve` can opt in to delegating to the native Rust benchmark implementation, which is integrated into the main CLI. [#48930](https://github.com/vllm-project/vllm/pull/48930), [#50081](https://github.com/vllm-project/vllm/pull/50081)

### Config-based deployment and benchmarking

(0.28.0) Recipes integrate with the native configuration paths for deployment and benchmarking. [#51308](https://github.com/vllm-project/vllm/pull/51308), [#51878](https://github.com/vllm-project/vllm/pull/51878)
