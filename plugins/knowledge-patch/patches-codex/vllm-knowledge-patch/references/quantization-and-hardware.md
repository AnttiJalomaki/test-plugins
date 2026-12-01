# Quantization and Hardware

## Online quantization and layer selection

### Online MXFP8 quantization

(0.19-0.22) Version 0.19 adds online MXFP8 quantization for dense and MoE models. Version 0.20 moves it to the new online quantization frontend.

### FP8 quantization options

(0.24.0) Online FP8 quantization supports per-token activation scales and per-channel weight scales. The `fp8_e5m2` KV cache dtype is also allowed with checkpoints that use a non-FP8 weight dtype. [#44132](https://github.com/vllm-project/vllm/pull/44132), [#45040](https://github.com/vllm-project/vllm/pull/45040)

### Per-token NVFP4 quantization

(0.23-0.26) Use `nvfp4_per_token` for online per-token NVFP4 quantization of MoE layers. [#48538](https://github.com/vllm-project/vllm/pull/48538)

### Online MXFP4 quantization

(0.28.0) The online quantization path can quantize weights to MXFP4 at load time. [#49347](https://github.com/vllm-project/vllm/pull/49347)

### Per-layer quantization configuration

`--quantization-config` can configure `linear` and `moe` layers separately and carry ignore patterns. Passing a recognized online shorthand to `--quantization` populates the corresponding configuration automatically.

### Online FP8 re-quantization

(2026-10-vllm-release-notes) Set `--quantization-config.linear fp8_per_channel` to re-quantize linear layers online. [#55684](https://github.com/vllm-project/vllm/pull/55684)

```sh
vllm serve "$MODEL" --quantization-config.linear fp8_per_channel
```

## GGUF checkpoints

### GGUF model locations

(0.7-0.10) Version 0.9 adds CUDA graph support for GGUF on V1. Version 0.10 extends GGUF model locations to include model hub repository paths and URLs.

### GGUF repository loading

(0.11-0.14) Version 0.12 lets a repository-backed GGUF model select a quantization variant with the model identifier form `repo_id:quant_type`.

## Checkpoint formats and quantized kernels

### Quantized checkpoint and cache formats

(0.15-0.18) Version 0.15 adds compressed-tensors MXFP4 W4A16 for MoE and supports FP8 KV-cache scales per tensor or per attention head. ModelOpt MXFP8 reaches dense checkpoints in 0.16 and MoE checkpoints in 0.18.

### MXFP4 linear layers and CPU MoE

(0.22.0) Compressed-tensors checkpoints can use MXFP4 in linear layers. CPU execution supports MXFP4 W4A16 MoE checkpoints. [#41664](https://github.com/vllm-project/vllm/pull/41664), [#41922](https://github.com/vllm-project/vllm/pull/41922)

### NVFP4 checkpoint compatibility

(0.22.0) ModelOpt adds W4A16 NVFP4 fused MoE with mixed-precision dispatch. The Quark loader accepts NVFP4 checkpoints. [#42566](https://github.com/vllm-project/vllm/pull/42566), [#35859](https://github.com/vllm-project/vllm/pull/35859)

### AutoRound W4A16

(0.22.0) AutoRound checkpoints can use W4A16 quantization. [#39778](https://github.com/vllm-project/vllm/pull/39778)

### Quantized checkpoint formats

(0.23.0) ModelOpt supports quantized language-model heads and MXFP8 for non-gated MoE. Compressed-tensors supports WNA8O8Int linear layers, WNInt embeddings, and asymmetric WNA16 MoE through Marlin. [#42124](https://github.com/vllm-project/vllm/pull/42124), [#42958](https://github.com/vllm-project/vllm/pull/42958), [#44340](https://github.com/vllm-project/vllm/pull/44340), [#44025](https://github.com/vllm-project/vllm/pull/44025)

### Quantized kernel compatibility

(0.23.0) CUDA falls back to Triton for W4A16 shapes that fail Marlin alignment requirements, and Marlin MoE supports SM 12.x. RDNA3 gfx1100 supports W4A16 and fused W4A16 MoE. [#43731](https://github.com/vllm-project/vllm/pull/43731), [#40923](https://github.com/vllm-project/vllm/pull/40923), [#41394](https://github.com/vllm-project/vllm/pull/41394), [#44075](https://github.com/vllm-project/vllm/pull/44075)

### Quantized checkpoint compatibility

(0.24.0) The `modelopt_mixed` format supports SM75 and SM80 through SM86. XPU supports AWQ and W4A16 INT4 MoE with `group_size=32`, and CPU supports W4A16 INT4 MoE. [#45375](https://github.com/vllm-project/vllm/pull/45375), [#45306](https://github.com/vllm-project/vllm/pull/45306), [#43404](https://github.com/vllm-project/vllm/pull/43404), [#45136](https://github.com/vllm-project/vllm/pull/45136), [#43409](https://github.com/vllm-project/vllm/pull/43409)

(2026-09-vllm-release-notes) AutoRound supports block-wise FP8, and Humming supports MoE checkpoints with MXFP4 weights and block-FP8 activations or compressed-tensors WNA16. XPU supports AutoRound MXFP8 MoE and INC INT4 W4A8 linear layers. [#47434](https://github.com/vllm-project/vllm/pull/47434), [#51332](https://github.com/vllm-project/vllm/pull/51332), [#48918](https://github.com/vllm-project/vllm/pull/48918), [#51248](https://github.com/vllm-project/vllm/pull/51248), [#50501](https://github.com/vllm-project/vllm/pull/50501)

### Humming weight-only quantization

(0.25.0) Humming supports packed 2-, 3-, 5-, 6-, and 7-bit weights for weight-only inference. [#46389](https://github.com/vllm-project/vllm/pull/46389)

### Quantized MoE compatibility

(0.25.0) The Transformers backend supports FP8 MoE, and CPU supports compressed-tensors W8A8 INT8 MoE. Marlin supports grouped INT8 WNA16 MoE, and FlashInfer supports MXINT4 MoE with gated SiLU. [#46820](https://github.com/vllm-project/vllm/pull/46820), [#42920](https://github.com/vllm-project/vllm/pull/42920), [#47154](https://github.com/vllm-project/vllm/pull/47154), [#46518](https://github.com/vllm-project/vllm/pull/46518)

### Low-bit quantized inference

(0.23-0.26) Humming accepts compressed-tensors configurations with 2- through 7-bit weights and 4- or 8-bit activations. XPU adds INT2 weight-only quantization for linear layers. [#46390](https://github.com/vllm-project/vllm/pull/46390), [#47521](https://github.com/vllm-project/vllm/pull/47521)

### INT4 on the MoE emulation backend

(0.26.0) The MoE emulation backend supports INT4 quantization. [#48451](https://github.com/vllm-project/vllm/pull/48451)

### FP4 and MXFP8 quantization compatibility

(0.27.0) Compressed-tensors checkpoints can use Qutlass FP4, CuTe DSL MoE supports ReLU² with NVFP4, and INC supports MXFP8 linear layers. XPU supports AutoRound W4A16 MoE and MXFP4 linear layers and MoE. [#43229](https://github.com/vllm-project/vllm/pull/43229), [#49580](https://github.com/vllm-project/vllm/pull/49580), [#47514](https://github.com/vllm-project/vllm/pull/47514), [#47124](https://github.com/vllm-project/vllm/pull/47124)

### ModelOpt backend selection

(0.27.0) ModelOpt W4A16 honors `--linear-backend`. ModelOpt FP8 can run through emulation on SM80. [#50273](https://github.com/vllm-project/vllm/pull/50273), [#50019](https://github.com/vllm-project/vllm/pull/50019)

### Mixed-dtype RMSNorm with static quantization

From 0.25.1, the FlashInfer all-reduce, RMSNorm, and static-quantization fusion requires matching activation and RMSNorm weight dtypes. A BF16 residual stream with FP32 RMSNorm weights follows the unfused path, avoiding corrupted output in affected NVFP4 deployments. [#48330](https://github.com/vllm-project/vllm/pull/48330)

### MXFP4 with FlashInfer CuTe DSL

Version 0.26 adds MXFP4 quantization support to the FlashInfer CuTe DSL path. [#48417](https://github.com/vllm-project/vllm/pull/48417)

### FlashInfer CuTe DSL quantization backends

Version 0.24 adds NVFP4 GEMM and MXFP8 linear support to the FlashInfer CuTe DSL path. [#42235](https://github.com/vllm-project/vllm/pull/42235), [#46393](https://github.com/vllm-project/vllm/pull/46393)

### SwiGLU clamping with NVFP4 MoE

Version 0.24 adds SwiGLU clamping for NVFP4 MoE on GPUs outside the Blackwell family. The `flashinfer_cutlass` MoE backend supports clamped NVFP4 inference. [#45836](https://github.com/vllm-project/vllm/pull/45836), [#46492](https://github.com/vllm-project/vllm/pull/46492)

### Quantization backend defaults

(2026-10-vllm-release-notes) Humming is preferred over Marlin on SM90. MXFP4 W4A4 checkpoints fall back to W4A16 with a warning when a W4A4 kernel is unavailable. [#56997](https://github.com/vllm-project/vllm/pull/56997), [#60079](https://github.com/vllm-project/vllm/pull/60079)

## KV-cache precision and backend requirements

### FP8 KV cache backends

(0.7-0.10) FP8 KV cache support reaches the CPU backend in 0.8, V1 on ROCm in 0.9, and TPU in 0.10.

### Low-bit KV-cache formats

(0.19-0.22) Version 0.20 adds TurboQuant two-bit KV-cache compression. Version 0.21 extends TurboQuant to hybrid models and uniform quantization, and adds NVFP4 KV-cache support.

### NVFP4 KV cache validation

(0.23.0) Selecting the NVFP4 KV-cache dtype now fails early on unsupported GPU architectures. [#43669](https://github.com/vllm-project/vllm/pull/43669)

### Low-bit KV cache compatibility

(0.25.0) Triton supports INT4 KV-cache quantization at per-token, per-head granularity. NVFP4 KV cache supports skipping layers with sliding-window attention. [#40835](https://github.com/vllm-project/vllm/pull/40835), [#42890](https://github.com/vllm-project/vllm/pull/42890)

### MLA cache quantization exclusions

(0.23-0.26) MLA honors `kv_cache_dtype_skip_layers` so selected layers can retain their cache precision when KV-cache quantization is enabled. [#47309](https://github.com/vllm-project/vllm/pull/47309)

### TurboQuant and FlashAttention version

For a resolved `turboquant_*` KV-cache dtype, the July 28 engine selects FlashAttention 2 when the version is unset or set to 3 or higher. Set `--attention-config.flash_attn_version=2` explicitly to avoid the override warning.

### Low-precision KV cache compatibility

(2026-10-vllm-release-notes) NVFP4 KV cache supports SM8x, SM90, and SM12x, including XQA decode on SM12x. ROCm adds the `ultraquant_4bit` cache dtype. [#46963](https://github.com/vllm-project/vllm/pull/46963), [#60620](https://github.com/vllm-project/vllm/pull/60620), [#60452](https://github.com/vllm-project/vllm/pull/60452), [#57057](https://github.com/vllm-project/vllm/pull/57057)

```sh
vllm serve "$MODEL" --kv-cache-dtype ultraquant_4bit
```

## Batch-invariant inference

### Batch invariance with quantization and compilation

(0.22.0) Batch-invariant inference supports CUTLASS FP8 and the CUTLASS NVFP4 linear path. Compile mode also supports batch invariance on SM80. [#40408](https://github.com/vllm-project/vllm/pull/40408), [#39912](https://github.com/vllm-project/vllm/pull/39912), [#42456](https://github.com/vllm-project/vllm/pull/42456)

### XPU batch invariance

(0.26.0) XPU adds batch-invariant kernels for workloads that need results to stay consistent as batch composition changes. [#41934](https://github.com/vllm-project/vllm/pull/41934)

### Batch-invariant NVFP4 MoE

(0.28.0) Batch-invariant execution now supports NVFP4 MoE through the CUTLASS backend. [#40372](https://github.com/vllm-project/vllm/pull/40372)

### Batch invariance compatibility

(2026-10-vllm-release-notes) ROCm now supports batch-invariant inference. `VLLM_BATCH_INVARIANT=1` can also be used with custom all-reduce. [#52231](https://github.com/vllm-project/vllm/pull/52231), [#58623](https://github.com/vllm-project/vllm/pull/58623)

## CPU architectures and platform compatibility

### CPU deployment support

(0.7-0.10) Version 0.8 supports s390x CPUs with the VXE instruction set. Version 0.10 adds V1 support for ARM and ppc64le, INT8 quantization on ARM CPUs, and unprivileged CPU deployment in Docker and Kubernetes.

### Hardware and dtype compatibility

(0.25.0) XPU supports W8A8 FP8 linear layers with multiple quantization granularities. RISC-V RVV supports W4A8 INT4 matrix multiplication and BF16 at VLEN=256, PowerPC supports FP16, and DeepGEMM supports SM120. [#43645](https://github.com/vllm-project/vllm/pull/43645), [#45269](https://github.com/vllm-project/vllm/pull/45269), [#45243](https://github.com/vllm-project/vllm/pull/45243), [#46135](https://github.com/vllm-project/vllm/pull/46135), [#47304](https://github.com/vllm-project/vllm/pull/47304)

### CPU backend compatibility

(0.28.0) The CPU backend can run supported MLA models. It also supports GPTQ and AWQ on s390x and unquantized MoE on Power with VSX. [#49453](https://github.com/vllm-project/vllm/pull/49453), [#51148](https://github.com/vllm-project/vllm/pull/51148), [#51624](https://github.com/vllm-project/vllm/pull/51624)

### Gaudi quantization backend

Use the `vllm-gaudi` backend for Gaudi quantization.

### CPU W4A8 MoE inference

Version 0.25 supports the `w4a8_int8` quantization path for MoE on CPU. [#46739](https://github.com/vllm-project/vllm/pull/46739)

### RISC-V attention and INT8 inference

Version 0.22 adds RVV attention kernels, including support for `VLEN=256`. Version 0.24 adds oneDNN W8A8 INT8 support on RISC-V. [#40119](https://github.com/vllm-project/vllm/pull/40119), [#42943](https://github.com/vllm-project/vllm/pull/42943), [#44478](https://github.com/vllm-project/vllm/pull/44478)

### Quantized linear layers on Zen CPUs

Version 0.22.1 prefers zentorch on Zen CPUs for dynamic symmetric INT8 W8A8 and GPTQ W4A16 linear inference. Other CPU architectures, GPU and XPU retain their existing paths. [#41813](https://github.com/vllm-project/vllm/pull/41813)

### PowerPC inference

(2026-10-vllm-release-notes) `dtype=auto` now selects bfloat16 on PowerPC. POWER10 supports AWQ and GPTQ. [#58528](https://github.com/vllm-project/vllm/pull/58528), [#59149](https://github.com/vllm-project/vllm/pull/59149)

## ROCm and XPU execution

### XPU quantization support

(0.22.0) XPU deployments gain support for GPTQ int4, block-scaled FP8, MXFP8 MoE, and compressed-tensors W4A4 MXFP4. [#37844](https://github.com/vllm-project/vllm/pull/37844), [#42952](https://github.com/vllm-project/vllm/pull/42952), [#41918](https://github.com/vllm-project/vllm/pull/41918), [#38896](https://github.com/vllm-project/vllm/pull/38896)

### XPU memory management

(0.23.0) XPU deployments support transparent sleep mode and both CPU and tiered KV cache offloading. [#37149](https://github.com/vllm-project/vllm/pull/37149), [#36423](https://github.com/vllm-project/vllm/pull/36423)

### ROCm quantization and expert parallelism

(0.25.0) QuickReduce supports INT3 quantization. Expert-parallel load balancing supports Quark OCP MXFP4 MoE, and the high-throughput dual-batch-overlap path supports combined data and expert parallelism. [#45666](https://github.com/vllm-project/vllm/pull/45666), [#47220](https://github.com/vllm-project/vllm/pull/47220), [#46990](https://github.com/vllm-project/vllm/pull/46990)

### ROCm W4A16 linear layers

(0.26.0) ROCm adds a `HybridW4A16` kernel for quantized linear layers. [#40977](https://github.com/vllm-project/vllm/pull/40977)

### XPU wheels and linear backend

(0.28.0) The release pipeline builds an XPU wheel. XPU also gains a PyTorch linear backend with blockwise GEMM support. [#52108](https://github.com/vllm-project/vllm/pull/52108), [#49664](https://github.com/vllm-project/vllm/pull/49664), [#50826](https://github.com/vllm-project/vllm/pull/50826)

### ROCm inference on gfx120x

Version 0.28 enables AITER and FP8 inference on gfx120x. [#43615](https://github.com/vllm-project/vllm/pull/43615)

### ROCm and XPU attention backends

(2026-10-vllm-release-notes) ROCm adds `aiter_flydsl` for Gated DeltaNet prefill and `ROCM_SEGMENTED_ATTN` for RDNA. XPU supports MLA through `FLASH_ATTN_MLA`. `VLLM_ROCM_AITER_MLA_DCP_VERIFY` defaults to `auto`. [#59965](https://github.com/vllm-project/vllm/pull/59965), [#57560](https://github.com/vllm-project/vllm/pull/57560), [#59132](https://github.com/vllm-project/vllm/pull/59132), [#58297](https://github.com/vllm-project/vllm/pull/58297)

## GPU architecture and backend selection

### Backend defaults

(0.23.0) Hopper uses Triton as the default MoE backend. On ROCm, AITER is the default top-k and top-p sampler. [#44220](https://github.com/vllm-project/vllm/pull/44220), [#43331](https://github.com/vllm-project/vllm/pull/43331)

### FlashAttention 4 on SM100

(0.27.0) FlashAttention 4 supports FP8 KV cache and head dimension 256 on SM100. [#42569](https://github.com/vllm-project/vllm/pull/42569), [#42669](https://github.com/vllm-project/vllm/pull/42669)

### New GPU architecture targets

(0.27.0) CUDA builds support the `sm_107` target, including NVLink all-reduce paths on that architecture. ROCm adds the `gfx1250` target. [#49387](https://github.com/vllm-project/vllm/pull/49387), [#49647](https://github.com/vllm-project/vllm/pull/49647), [#46516](https://github.com/vllm-project/vllm/pull/46516)

### Triton tensor descriptors for fused MoE

(0.27.0) Set `VLLM_TRITON_USE_TD=1` to select Triton's tensor-descriptor path for fused MoE. [#42436](https://github.com/vllm-project/vllm/pull/42436)

### FlashInfer XQA on SM12x

Version 0.28 adds FlashInfer XQA decode support on SM12x. [#49718](https://github.com/vllm-project/vllm/pull/49718)

### FP4 on SM120 and SM121

Version 0.22 adds the FlashInfer b12x MoE and FP4 GEMM backends for SM120 and SM121. [#40082](https://github.com/vllm-project/vllm/pull/40082)

## Dated hardware compatibility matrices

### Hardware support for checkpoint formats

The July 28 compatibility matrix lists GPTQ on Volta (SM 7.0) and x86 CPUs, and GGUF on Volta and ROCm. Marlin starts at Turing (SM 7.5), with MXFP4 excluded on Turing.

### Hardware support for LLM Compressor recipes

The July 28 matrix lists INT8 W4A8 only on Arm CPUs among the tested platforms. It lists INT8 W8A8 on x86 and Arm CPUs and on Turing through Hopper, and FP8 W8A8 on Ada and Hopper.

## Out-of-tree quantization methods

### Registering an out-of-tree quantization method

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

### Custom linear layer methods

Return a `QuantizeMethodBase` instance for a `LinearBase` layer, using `UnquantizedLinearMethod` as a starting point. Implement `create_weights(self, layer, *weight_args, **extra_weight_attrs)` and `apply(self, layer, x, bias=None)`, with `apply` returning the layer output tensor.

### Custom fused MoE methods

In the July 28 API, return a `FusedMoEMethodBase` instance initialized with `layer.moe_config`, or use `UnquantizedFusedMoEMethod` to keep MoE weights unquantized. Implement `create_weights(self, layer, num_experts, hidden_size, intermediate_size_per_partition, params_dtype, **extra_weight_attrs)`, `apply(self, layer, router, x, router_logits)`, and `get_fused_moe_quant_config(self, layer)`, which returns a `FusedMoEQuantConfig` or `None`.
