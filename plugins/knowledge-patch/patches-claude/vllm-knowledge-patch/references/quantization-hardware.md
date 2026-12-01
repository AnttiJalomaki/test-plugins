# Quantization Formats, Hardware, and Extensions

Load the sections relevant to the task. Batch attributions identify the
scope of each claim, including defaults and interfaces that change over time.

## Checkpoint formats and online quantization

### AutoRound W4A16

**Source: 0.22.0.**

AutoRound checkpoints can use W4A16 quantization. [#39778](https://github.com/vllm-project/vllm/pull/39778)

### CPU W4A8 MoE inference

**Source: releases-part-001.**

Version 0.25 supports the `w4a8_int8` quantization path for MoE on CPU. [#46739](https://github.com/vllm-project/vllm/pull/46739)

### FP4 and MXFP8 quantization compatibility

**Source: 0.27.0.**

Compressed-tensors checkpoints can use Qutlass FP4, CuTe DSL MoE supports ReLU² with NVFP4, and INC supports MXFP8 linear layers. XPU supports AutoRound W4A16 MoE and MXFP4 linear layers and MoE. [#43229](https://github.com/vllm-project/vllm/pull/43229), [#49580](https://github.com/vllm-project/vllm/pull/49580), [#47514](https://github.com/vllm-project/vllm/pull/47514), [#47124](https://github.com/vllm-project/vllm/pull/47124)

### FP8 quantization options

**Source: 0.24.0.**

Online FP8 quantization supports per-token activation scales and per-channel weight scales. The `fp8_e5m2` KV cache dtype is also allowed with checkpoints that use a non-FP8 weight dtype. [#44132](https://github.com/vllm-project/vllm/pull/44132), [#45040](https://github.com/vllm-project/vllm/pull/45040)

### Humming weight-only quantization

**Source: 0.25.0.**

Humming supports packed 2-, 3-, 5-, 6-, and 7-bit weights for weight-only inference. [#46389](https://github.com/vllm-project/vllm/pull/46389)

### INT4 on the MoE emulation backend

**Source: 0.26.0.**

The MoE emulation backend supports INT4 quantization. [#48451](https://github.com/vllm-project/vllm/pull/48451)

### Low-bit quantized inference

**Source: 0.23-0.26.**

Humming accepts compressed-tensors configurations with 2- through 7-bit weights and 4- or 8-bit activations. XPU adds INT2 weight-only quantization for linear layers. [#46390](https://github.com/vllm-project/vllm/pull/46390), [#47521](https://github.com/vllm-project/vllm/pull/47521)

### MXFP4 linear layers and CPU MoE

**Source: 0.22.0.**

Compressed-tensors checkpoints can use MXFP4 in linear layers. CPU execution supports MXFP4 W4A16 MoE checkpoints. [#41664](https://github.com/vllm-project/vllm/pull/41664), [#41922](https://github.com/vllm-project/vllm/pull/41922)

### MXFP4 with FlashInfer CuTe DSL

**Source: releases-part-001.**

Version 0.26 adds MXFP4 quantization support to the FlashInfer CuTe DSL path. [#48417](https://github.com/vllm-project/vllm/pull/48417)

### NVFP4 checkpoint compatibility

**Source: 0.22.0.**

ModelOpt adds W4A16 NVFP4 fused MoE with mixed-precision dispatch. The Quark loader accepts NVFP4 checkpoints. [#42566](https://github.com/vllm-project/vllm/pull/42566), [#35859](https://github.com/vllm-project/vllm/pull/35859)

### Online FP8 re-quantization

**Source: 2026-10-vllm-release-notes.**

Set `--quantization-config.linear fp8_per_channel` to re-quantize linear layers online. [#55684](https://github.com/vllm-project/vllm/pull/55684)

```sh
vllm serve "$MODEL" --quantization-config.linear fp8_per_channel
```

### Online MXFP4 quantization

**Source: 0.28.0.**

The online quantization path can quantize weights to MXFP4 at load time. [#49347](https://github.com/vllm-project/vllm/pull/49347)

### Online MXFP8 quantization

**Source: 0.19-0.22.**

Version 0.19 adds online MXFP8 quantization for dense and MoE models. Version 0.20 moves it to the new online quantization frontend.

### Per-layer quantization configuration

**Source: engine-and-openai-server.**

`--quantization-config` can configure `linear` and `moe` layers separately and carry ignore patterns. Passing a recognized online shorthand to `--quantization` populates the corresponding configuration automatically.

### Per-token NVFP4 quantization

**Source: 0.23-0.26.**

Use `nvfp4_per_token` for online per-token NVFP4 quantization of MoE layers. [#48538](https://github.com/vllm-project/vllm/pull/48538)

### Quantized MoE compatibility

**Source: 0.25.0.**

The Transformers backend supports FP8 MoE, and CPU supports compressed-tensors W8A8 INT8 MoE. Marlin supports grouped INT8 WNA16 MoE, and FlashInfer supports MXINT4 MoE with gated SiLU. [#46820](https://github.com/vllm-project/vllm/pull/46820), [#42920](https://github.com/vllm-project/vllm/pull/42920), [#47154](https://github.com/vllm-project/vllm/pull/47154), [#46518](https://github.com/vllm-project/vllm/pull/46518)

### Quantized checkpoint and cache formats

**Source: 0.15-0.18.**

Version 0.15 adds compressed-tensors MXFP4 W4A16 for MoE and supports FP8 KV-cache scales per tensor or per attention head. ModelOpt MXFP8 reaches dense checkpoints in 0.16 and MoE checkpoints in 0.18.

### Quantized checkpoint compatibility

**Source: 0.24.0.**

The `modelopt_mixed` format supports SM75 and SM80 through SM86. XPU supports AWQ and W4A16 INT4 MoE with `group_size=32`, and CPU supports W4A16 INT4 MoE. [#45375](https://github.com/vllm-project/vllm/pull/45375), [#45306](https://github.com/vllm-project/vllm/pull/45306), [#43404](https://github.com/vllm-project/vllm/pull/43404), [#45136](https://github.com/vllm-project/vllm/pull/45136), [#43409](https://github.com/vllm-project/vllm/pull/43409)

**Source: 2026-09-vllm-release-notes.**

AutoRound supports block-wise FP8, and Humming supports MoE checkpoints with MXFP4 weights and block-FP8 activations or compressed-tensors WNA16. XPU supports AutoRound MXFP8 MoE and INC INT4 W4A8 linear layers. [#47434](https://github.com/vllm-project/vllm/pull/47434), [#51332](https://github.com/vllm-project/vllm/pull/51332), [#48918](https://github.com/vllm-project/vllm/pull/48918), [#51248](https://github.com/vllm-project/vllm/pull/51248), [#50501](https://github.com/vllm-project/vllm/pull/50501)

### Quantized checkpoint formats

**Source: 0.23.0.**

ModelOpt supports quantized language-model heads and MXFP8 for non-gated MoE. Compressed-tensors supports WNA8O8Int linear layers, WNInt embeddings, and asymmetric WNA16 MoE through Marlin. [#42124](https://github.com/vllm-project/vllm/pull/42124), [#42958](https://github.com/vllm-project/vllm/pull/42958), [#44340](https://github.com/vllm-project/vllm/pull/44340), [#44025](https://github.com/vllm-project/vllm/pull/44025)

### Quantized kernel compatibility

**Source: 0.23.0.**

CUDA falls back to Triton for W4A16 shapes that fail Marlin alignment requirements, and Marlin MoE supports SM 12.x. RDNA3 gfx1100 supports W4A16 and fused W4A16 MoE. [#43731](https://github.com/vllm-project/vllm/pull/43731), [#40923](https://github.com/vllm-project/vllm/pull/40923), [#41394](https://github.com/vllm-project/vllm/pull/41394), [#44075](https://github.com/vllm-project/vllm/pull/44075)

### Quantized linear layers on Zen CPUs

**Source: releases-part-002.**

Version 0.22.1 prefers zentorch on Zen CPUs for dynamic symmetric INT8 W8A8 and GPTQ W4A16 linear inference. Other CPU architectures, GPU and XPU retain their existing paths. [#41813](https://github.com/vllm-project/vllm/pull/41813)

### SwiGLU clamping with NVFP4 MoE

**Source: releases-part-002.**

Version 0.24 adds SwiGLU clamping for NVFP4 MoE on GPUs outside the Blackwell family. The `flashinfer_cutlass` MoE backend supports clamped NVFP4 inference. [#45836](https://github.com/vllm-project/vllm/pull/45836), [#46492](https://github.com/vllm-project/vllm/pull/46492)

## Hardware and execution compatibility

### Batch invariance compatibility

**Source: 2026-10-vllm-release-notes.**

ROCm now supports batch-invariant inference. `VLLM_BATCH_INVARIANT=1` can also be used with custom all-reduce. [#52231](https://github.com/vllm-project/vllm/pull/52231), [#58623](https://github.com/vllm-project/vllm/pull/58623)

### Batch invariance with quantization and compilation

**Source: 0.22.0.**

Batch-invariant inference supports CUTLASS FP8 and the CUTLASS NVFP4 linear path. Compile mode also supports batch invariance on SM80. [#40408](https://github.com/vllm-project/vllm/pull/40408), [#39912](https://github.com/vllm-project/vllm/pull/39912), [#42456](https://github.com/vllm-project/vllm/pull/42456)

### Batch-invariant NVFP4 MoE

**Source: 0.28.0.**

Batch-invariant execution now supports NVFP4 MoE through the CUTLASS backend. [#40372](https://github.com/vllm-project/vllm/pull/40372)

### CPU backend compatibility

**Source: 0.28.0.**

The CPU backend can run supported MLA models. It also supports GPTQ and AWQ on s390x and unquantized MoE on Power with VSX. [#49453](https://github.com/vllm-project/vllm/pull/49453), [#51148](https://github.com/vllm-project/vllm/pull/51148), [#51624](https://github.com/vllm-project/vllm/pull/51624)

### FP4 on SM120 and SM121

**Source: releases-part-002.**

Version 0.22 adds the FlashInfer b12x MoE and FP4 GEMM backends for SM120 and SM121. [#40082](https://github.com/vllm-project/vllm/pull/40082)

### FlashInfer XQA on SM12x

**Source: releases-part-001.**

Version 0.28 adds FlashInfer XQA decode support on SM12x. [#49718](https://github.com/vllm-project/vllm/pull/49718)

### Hardware and dtype compatibility

**Source: 0.25.0.**

XPU supports W8A8 FP8 linear layers with multiple quantization granularities. RISC-V RVV supports W4A8 INT4 matrix multiplication and BF16 at VLEN=256, PowerPC supports FP16, and DeepGEMM supports SM120. [#43645](https://github.com/vllm-project/vllm/pull/43645), [#45269](https://github.com/vllm-project/vllm/pull/45269), [#45243](https://github.com/vllm-project/vllm/pull/45243), [#46135](https://github.com/vllm-project/vllm/pull/46135), [#47304](https://github.com/vllm-project/vllm/pull/47304)

### Hardware support for LLM Compressor recipes

**Source: quantization.**

The July 28 matrix lists INT8 W4A8 only on Arm CPUs among the tested platforms. It lists INT8 W8A8 on x86 and Arm CPUs and on Turing through Hopper, and FP8 W8A8 on Ada and Hopper.

### Hardware support for checkpoint formats

**Source: quantization.**

The July 28 compatibility matrix lists GPTQ on Volta (SM 7.0) and x86 CPUs, and GGUF on Volta and ROCm. Marlin starts at Turing (SM 7.5), with MXFP4 excluded on Turing.

### Mixed-dtype RMSNorm with static quantization

**Source: releases-part-001.**

From 0.25.1, the FlashInfer all-reduce, RMSNorm, and static-quantization fusion requires matching activation and RMSNorm weight dtypes. A BF16 residual stream with FP32 RMSNorm weights follows the unfused path, avoiding corrupted output in affected NVFP4 deployments. [#48330](https://github.com/vllm-project/vllm/pull/48330)

### NUMA binding in restricted environments

**Source: releases-part-002.**

From 0.24, startup can continue when the environment blocks `numactl --membind`. [#45438](https://github.com/vllm-project/vllm/pull/45438)

### New GPU architecture targets

**Source: 0.27.0.**

CUDA builds support the `sm_107` target, including NVLink all-reduce paths on that architecture. ROCm adds the `gfx1250` target. [#49387](https://github.com/vllm-project/vllm/pull/49387), [#49647](https://github.com/vllm-project/vllm/pull/49647), [#46516](https://github.com/vllm-project/vllm/pull/46516)

### Pinned memory on WSL2

**Source: releases-part-002.**

Version 0.24 supports pinned host memory under WSL2. [#41496](https://github.com/vllm-project/vllm/pull/41496)

### PowerPC inference

**Source: 2026-10-vllm-release-notes.**

`dtype=auto` now selects bfloat16 on PowerPC. POWER10 supports AWQ and GPTQ. [#58528](https://github.com/vllm-project/vllm/pull/58528), [#59149](https://github.com/vllm-project/vllm/pull/59149)

### RISC-V attention and INT8 inference

**Source: releases-part-002.**

Version 0.22 adds RVV attention kernels, including support for `VLEN=256`. Version 0.24 adds oneDNN W8A8 INT8 support on RISC-V. [#40119](https://github.com/vllm-project/vllm/pull/40119), [#42943](https://github.com/vllm-project/vllm/pull/42943), [#44478](https://github.com/vllm-project/vllm/pull/44478)

### ROCm W4A16 linear layers

**Source: 0.26.0.**

ROCm adds a `HybridW4A16` kernel for quantized linear layers. [#40977](https://github.com/vllm-project/vllm/pull/40977)

### ROCm inference on gfx120x

**Source: releases-part-001.**

Version 0.28 enables AITER and FP8 inference on gfx120x. [#43615](https://github.com/vllm-project/vllm/pull/43615)

### XPU batch invariance

**Source: 0.26.0.**

XPU adds batch-invariant kernels for workloads that need results to stay consistent as batch composition changes. [#41934](https://github.com/vllm-project/vllm/pull/41934)

### XPU memory management

**Source: 0.23.0.**

XPU deployments support transparent sleep mode and both CPU and tiered KV cache offloading. [#37149](https://github.com/vllm-project/vllm/pull/37149), [#36423](https://github.com/vllm-project/vllm/pull/36423)

### XPU quantization support

**Source: 0.22.0.**

XPU deployments gain support for GPTQ int4, block-scaled FP8, MXFP8 MoE, and compressed-tensors W4A4 MXFP4. [#37844](https://github.com/vllm-project/vllm/pull/37844), [#42952](https://github.com/vllm-project/vllm/pull/42952), [#41918](https://github.com/vllm-project/vllm/pull/41918), [#38896](https://github.com/vllm-project/vllm/pull/38896)

## Backend selection and migrations

### Backend defaults

**Source: 0.23.0.**

Hopper uses Triton as the default MoE backend. On ROCm, AITER is the default top-k and top-p sampler. [#44220](https://github.com/vllm-project/vllm/pull/44220), [#43331](https://github.com/vllm-project/vllm/pull/43331)

### Backend selection flags

**Source: 0.22.0.**

Migrate environment-based kernel selection to `--moe-backend` for MoE layers or `--linear-backend` for linear layers where the flags cover those settings. [#43148](https://github.com/vllm-project/vllm/pull/43148)

```sh
vllm serve "$MODEL" --linear-backend "$LINEAR_BACKEND"
```

### CPU AWQ backend consolidation

**Source: 0.23.0.**

Configurations that selected `cpu_awq` can select `awq_marlin`, which now includes the CPU AWQ path. [#43841](https://github.com/vllm-project/vllm/pull/43841)

### FP4 GEMM autotuning default

**Source: 0.26.0.**

The engine now skips CuTe DSL autotuning for `fp4_gemm` by default. [#48268](https://github.com/vllm-project/vllm/pull/48268)

### FlashInfer CuTe DSL quantization backends

**Source: releases-part-002.**

Version 0.24 adds NVFP4 GEMM and MXFP8 linear support to the FlashInfer CuTe DSL path. [#42235](https://github.com/vllm-project/vllm/pull/42235), [#46393](https://github.com/vllm-project/vllm/pull/46393)

### GGUF quantization plugin

**Source: 0.24.0.**

GGUF quantization moves to a plugin. Ensure the plugin is available in deployments that load quantized GGUF checkpoints. [#39612](https://github.com/vllm-project/vllm/pull/39612)

### GPTQ backend consolidation

**Source: 0.22.0.**

The GPTQ backend previously identified by `gptq_marlin` is consolidated under `auto_gptq`. This affects configurations that select the GPTQ backend by name. [#38288](https://github.com/vllm-project/vllm/pull/38288)

### Gaudi quantization backend

**Source: quantization.**

Use the `vllm-gaudi` backend for Gaudi quantization.

### ModelOpt backend selection

**Source: 0.27.0.**

ModelOpt W4A16 honors `--linear-backend`. ModelOpt FP8 can run through emulation on SM80. [#50273](https://github.com/vllm-project/vllm/pull/50273), [#50019](https://github.com/vllm-project/vllm/pull/50019)

### Quantization backend defaults

**Source: 2026-10-vllm-release-notes.**

Humming is preferred over Marlin on SM90. MXFP4 W4A4 checkpoints fall back to W4A16 with a warning when a W4A4 kernel is unavailable. [#56997](https://github.com/vllm-project/vllm/pull/56997), [#60079](https://github.com/vllm-project/vllm/pull/60079)

### Removed kernel settings

**Source: 2026-09-vllm-release-notes.**

Replace `VLLM_TEST_FORCE_FP8_MARLIN` with explicit `--linear-backend` or `--moe-backend` selection. Remove `VLLM_ROCM_USE_AITER_FP4_ASM_GEMM` because ROCm now defaults to preshuffled W4A4 assembly GEMM, and drop the retired `--attention-config.use_prefill_decode_attention` setting. [#52182](https://github.com/vllm-project/vllm/pull/52182), [#53141](https://github.com/vllm-project/vllm/pull/53141), [#52557](https://github.com/vllm-project/vllm/pull/52557)

### Removed quantization formats

**Source: 0.15-0.18.**

Version 0.15 removes DeepSpeedFp8 and RTN and deprecates HQQ. Version 0.16 removes BitBlas and Marlin 24.

### Retired quantization selectors and classes

**Source: 0.25.0.**

ROCm no longer lists `gptq_marlin` as a supported quantization scheme. The old online FP8 MoE quantization class is deprecated. [#46655](https://github.com/vllm-project/vllm/pull/46655), [#44514](https://github.com/vllm-project/vllm/pull/44514)

### Triton tensor descriptors for fused MoE

**Source: 0.27.0.**

Set `VLLM_TRITON_USE_TD=1` to select Triton's tensor-descriptor path for fused MoE. [#42436](https://github.com/vllm-project/vllm/pull/42436)

### bitsandbytes moves to a plugin

**Source: 0.28.0.**

Install the out-of-tree bitsandbytes plugin to continue loading bitsandbytes checkpoints after upgrading. [#43529](https://github.com/vllm-project/vllm/pull/43529)

## Extension contracts

### Custom fused MoE methods

**Source: quantization.**

In the July 28 API, return a `FusedMoEMethodBase` instance initialized with `layer.moe_config`, or use `UnquantizedFusedMoEMethod` to keep MoE weights unquantized. Implement `create_weights(self, layer, num_experts, hidden_size, intermediate_size_per_partition, params_dtype, **extra_weight_attrs)`, `apply(self, layer, router, x, router_logits)`, and `get_fused_moe_quant_config(self, layer)`, which returns a `FusedMoEQuantConfig` or `None`.

### Custom linear layer methods

**Source: quantization.**

Return a `QuantizeMethodBase` instance for a `LinearBase` layer, using `UnquantizedLinearMethod` as a starting point. Implement `create_weights(self, layer, *weight_args, **extra_weight_attrs)` and `apply(self, layer, x, bias=None)`, with `apply` returning the layer output tensor.

### Fused MoE factory rename

**Source: 0.27.0.**

Custom integrations that reference `FusedMoE` need to update the symbol to `FusedMoEFactory`. [#44941](https://github.com/vllm-project/vllm/pull/44941)

### Registering an out-of-tree quantization method

**Source: quantization.**

Decorate a `QuantizationConfig` subclass with `register_quantization_config`, then import its module before passing the registered name to `LLM(quantization=...)`. The engine calls `from_config` with the checkpoint's quantization dictionary and uses `get_quant_method(layer, prefix)` to select a method for each layer, with `None` to skip a layer.

```python
import torch
from vllm import LLM
from vllm.model_executor.layers.linear import LinearBase, UnquantizedLinearMethod
from vllm.model_executor.layers.quantization import register_quantization_config
from vllm.model_executor.layers.quantization.base_config import QuantizationConfig


@register_quantization_config("example_quant")
class ExampleQuantConfig(QuantizationConfig):
    def get_name(self):
        return "example_quant"

    def get_supported_act_dtypes(self):
        return [torch.float16, torch.bfloat16]

    @classmethod
    def get_min_capability(cls):
        return -1  # No minimum GPU compute capability.

    @staticmethod
    def get_config_filenames():
        return []  # No separate configuration files to look for.

    @classmethod
    def from_config(cls, config):
        return cls()

    def get_quant_method(self, layer, prefix):
        if isinstance(layer, LinearBase):
            return UnquantizedLinearMethod()
        return None


llm = LLM(model="/path/to/checkpoint", quantization="example_quant")
```

## Quantized caches

### FP8 KV cache backends

**Source: 0.7-0.10.**

FP8 KV cache support reaches the CPU backend in 0.8, V1 on ROCm in 0.9, and TPU in 0.10.

### Low-bit KV cache compatibility

**Source: 0.25.0.**

Triton supports INT4 KV-cache quantization at per-token, per-head granularity. NVFP4 KV cache supports skipping layers with sliding-window attention. [#40835](https://github.com/vllm-project/vllm/pull/40835), [#42890](https://github.com/vllm-project/vllm/pull/42890)

### Low-bit KV-cache formats

**Source: 0.19-0.22.**

Version 0.20 adds TurboQuant two-bit KV-cache compression. Version 0.21 extends TurboQuant to hybrid models and uniform quantization, and adds NVFP4 KV-cache support.

### Low-precision KV cache compatibility

**Source: 2026-10-vllm-release-notes.**

NVFP4 KV cache supports SM8x, SM90, and SM12x, including XQA decode on SM12x. ROCm adds the `ultraquant_4bit` cache dtype. [#46963](https://github.com/vllm-project/vllm/pull/46963), [#60620](https://github.com/vllm-project/vllm/pull/60620), [#60452](https://github.com/vllm-project/vllm/pull/60452), [#57057](https://github.com/vllm-project/vllm/pull/57057)

```sh
vllm serve "$MODEL" --kv-cache-dtype ultraquant_4bit
```

### MLA cache quantization exclusions

**Source: 0.23-0.26.**

MLA honors `kv_cache_dtype_skip_layers` so selected layers can retain their cache precision when KV-cache quantization is enabled. [#47309](https://github.com/vllm-project/vllm/pull/47309)

### NVFP4 KV cache validation

**Source: 0.23.0.**

Selecting the NVFP4 KV-cache dtype now fails early on unsupported GPU architectures. [#43669](https://github.com/vllm-project/vllm/pull/43669)
