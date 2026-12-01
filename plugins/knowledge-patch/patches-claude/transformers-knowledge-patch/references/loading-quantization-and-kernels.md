# Loading, quantization, and kernels

Guidance is grouped by task. Item attributions identify the release context;
merged entries retain distinct behavior for the versions stated.

## Precision and quantization configuration

### AutoRound precision options

*2026-09-huggingface-transformers-release-notes.*

AutoRound accepts 5-, 6-, and 7-bit weight quantization in 5.17.0.

```python
from transformers import AutoRoundConfig

quantization_config = AutoRoundConfig(bits=5)
```

*4.52.1.*

AutoRound is now supported as a weight quantization method, with settings down to 2-bit precision.

### Compressed-tensors formats, FP8 kernels, and cache quantization

*5.16.0.*

The loader reverts the 5.15.0 format-based test for whether weights are compressed, restoring the expected module layout for packed-format checkpoints. [Detection revert, #48072](https://github.com/huggingface/transformers/pull/48072)

*5.15.0.*

Compressed-tensors checkpoints can use FP8 kernels. The loader uses the checkpoint's declared format to determine whether its weights are compressed.

*5.16.0.*

The loader sets up KV-cache quantization for compressed-tensors checkpoints whose weights are unquantized. [Cache setup, #47904](https://github.com/huggingface/transformers/pull/47904)

### Custom quantization registration

*4.50.0.*

Decorate a `QuantizationConfigMixin` subclass with `@register_quantization_config("custom")` and an `HfQuantizer` subclass with `@register_quantizer("custom")` using the same method key. Pass an instance of the registered configuration to `from_pretrained`.

```python
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    model_id, quantization_config=CustomConfig(), torch_dtype="auto"
)
```

### Dtype keyword and checkpoint precision

*5.0.0; release section: `default-dtype-update`.*

`from_pretrained()` now defaults to `dtype="auto"`, so it loads weights in the checkpoint's saved precision by default. Set `dtype` explicitly when you need a fixed precision.

*4.56.0; release section: `new-standard`.*

Use `dtype` where Transformers APIs previously took `torch_dtype`. Existing `torch_dtype` calls continue to work during the transition.

```python
import torch
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(checkpoint, dtype=torch.bfloat16)
```

### Four Over Six dtype configuration

*5.6.0.*

Four Over Six quantization now exposes dtype configuration options.

### FP-Quant

*4.54.0; release section: `fp-quant`.*

Use `FPQuantConfig()` for on-load MXFP4 post-training quantization on a Blackwell GPU with QuTLASS. For emulation without Blackwell hardware or QuTLASS, use `FPQuantConfig(pseudoquant=True)`.

```python
import torch
from transformers import AutoModelForCausalLM, FPQuantConfig

model = AutoModelForCausalLM.from_pretrained(
    checkpoint,
    quantization_config=FPQuantConfig(),
    device_map="cuda",
    torch_dtype=torch.bfloat16,
)
```

### FP8 block scales in `ue8m0` format

*5.13.0.*

FP8 quantization rounds `ue8m0` block scales before quantizing weights so dequantization agrees with the stored inverse scale. Requantizing the same weights can produce different values.

### FP8 exclusions across weight conversion

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, FP8 loading applies checkpoint weight-name conversions to `modules_to_not_convert` entries so the exclusions follow the renamed modules.

### FP8 safetensors loading

*4.51.0.*

Transformers can load checkpoints stored as FP8 safetensors. FP8 capability detection also recognizes Ada GPUs.

### MXFP4 dequantization dtype

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, MXFP4 experts dequantize to the requested model dtype.

### MXFP4 device placement

*4.56.0; release section: `mxfp4`.*

MXFP4 checkpoints load on CPU with dequantization enabled. Specifying CPU placement in `device_map` enables dequantization by default, and GPU support extends to compute capability 7.5 and newer.

### MXFP4 weights on XPU

*2026-09-huggingface-transformers-release-notes.*

In 5.17.0, loading MXFP4 weights on XPU with `use_kernels=True` keeps those weights quantized.

### NVFP4 quantization while loading

*5.16.0.*

The Hub-kernel backend can quantize BF16 weights to NVFP4 on the fly, so it can start from a BF16 checkpoint.

### Quantization arguments

*5.0.0; release section: `quantization-changes`.*

`from_pretrained()` no longer accepts `load_in_4bit` or `load_in_8bit` directly. Pass the flag through `quantization_config`, as in `from_pretrained(checkpoint, quantization_config=BitsAndBytesConfig(load_in_4bit=True))`.

### Quantization backend support

*5.3.0.*

Metal quantization supports MPS devices through MLX. Four Over Six (4/6) quantization adds an NVFP4 option for Blackwell GPUs.

### Quantization of nested text models

*5.6.0.*

`AutoModelForCausalLM.from_pretrained()` now propagates `quantization_config` to the text sub-configuration of composite models.

### Quantized multimodal input dtype

*5.13.0.*

Affected BitsAndBytes-quantized vision and audio embedders cast their inputs to the compute dtype. Outputs can change when upgrading from a release that used the integer storage dtype for these inputs.

### Requantization

*4.56.0.*

Attempting to quantize an already quantized model raises an error.

### SINQ quantization

*5.2.0.*

SINQ is available through the Transformers 5 quantization integration.

### Static FP8 experts on multiple GPUs

*5.4.0.*

Static FP8 expert weights are supported in multi-GPU inference.

### torchao configuration, autoquant removal, and serialization

*5.1.0.*

Transformers no longer supports `torchao.autoquant` in its quantization integration.

*5.4.0.*

The torchao quantization integration now requires torchao 0.15.0 or later.

*4.50.0.*

The torchao integration supports `autoquant`, quantization on CPU, and `AOBaseConfig` instances for configuring quantization.

*5.7.0.*

Checkpoints quantized to NVFP4 with torchao can be serialized with `save_pretrained()`.

## Checkpoint formats and device placement

### Automatic placement of differently sized modules

*github-releases.*

When computing a `device_map`, 5.14.0 accounts for different sizes among modules that must remain on one device. [Device placement, #47203](https://github.com/huggingface/transformers/pull/47203)

### Checkpoint loading without memory mapping

*5.6.0.*

Use `AutoModelForCausalLM.from_pretrained(checkpoint, disable_mmap=True)` to disable memory mapping when loading weights. The loader can also detect `hf-mount` automatically.

### Checkpoint weight paths

*5.14.0.*

The loader rejects path traversal in the `transformers_weights` configuration field. Keep the configured weights path within the checkpoint directory.

### Full disk offloading

*5.13.0.*

Model loading supports offloading the entire model's weights to disk.

### GGUF device placement

*4.51.0.*

GGUF loading rejects `"disk"` targets in `device_map`. Use CPU placement for modules that need to be offloaded from GPU memory.

### GGUF loading for hybrid convolutional checkpoints

*2026-10-huggingface-transformers-release-notes.*

The 5.20.0 GGUF loader supports the hybrid convolutional text architecture previously handled through the standard checkpoint loader.

### GGUF loading for mixture-of-experts checkpoints

*4.55.0.*

GGUF loading now supports the mixture-of-experts architecture introduced alongside its dense counterpart in 4.51.0.

### GGUF loading for reasoning checkpoints

*5.6.0.*

The reasoning checkpoint family introduced in 4.55 now has full GGUF loading support.

### GGUF text checkpoint loading

*4.52.1.*

GGUF loading now supports the text backbone and its quantization-aware-trained checkpoint variants.

### MXFP4 reasoning checkpoints, output delimiter, and kernels

*4.55.0; release section: `overview-of-capabilities-and-architecture`.*

The new text reasoning checkpoints ship with MXFP4-quantized expert weights and load directly with `AutoModelForCausalLM`. With MXFP4, the smaller checkpoint fits in 16 GB of GPU memory and the larger in 80 GB.

```python
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    checkpoint, device_map="auto", torch_dtype="auto"
)
```

*4.55.0; release section: `flash-attention-3`.*

In decoded output from these reasoning checkpoints, the final answer begins after `<|channel|>final<|message|>`.

*4.55.0; release section: `flash-attention-3`.*

Run `python -m pip install --upgrade kernels` and select the sink-aware kernel at load time. The release tested it on Hopper GPUs with PyTorch 2.7 and 2.8.

```python
model = AutoModelForCausalLM.from_pretrained(
    checkpoint, device_map="auto", torch_dtype="auto",
    attn_implementation="kernels-community/vllm-flash-attn3",
)
```

*4.55.0; release section: `other-optimizations`, `architecture`.*

On hardware that cannot run the MXFP4 weights, load the checkpoint with `use_kernels=True` to enable MegaBlocks for the expert layers. This kernel requires bfloat16, which takes about 48 GB for the smaller checkpoint.

### Quark checkpoint loading

*4.50.0.*

Install `amd-quark` to load Quark-quantized checkpoints directly with `AutoModelForCausalLM.from_pretrained(model_id)`. The release example moves the loaded model to CUDA with `.to("cuda")`.

## Weight conversion, tying, and saving

### Adapter checkpoint key remapping

*5.15.0.*

`from_pretrained()` now honors `key_mapping` when loading PEFT models, so checkpoint keys can be remapped during loading. [Adapter loading, #46766](https://github.com/huggingface/transformers/pull/46766)

### Default Hub shard size

*5.0.0; release section: `shard-size`.*

The default shard size for model checkpoints serialized on the Hub increases from 5 GB to 50 GB.

### Dynamic checkpoint conversion

*5.0.0; release section: `dynamic-weight-loading`.*

`WeightConverter` maps checkpoint keys to model keys by applying ordered operations when loading weights. Conversions can be reversed on save, so a model can use fused weights in memory while keeping the checkpoint's original layout.

```python
conversion = WeightConverter(
    ["self_attn.q_proj", "self_attn.k_proj", "self_attn.v_proj"],
    "self_attn.qkv_proj",
    operations=[Concatenate(dim=0)],
)
```

### GPTNeoX and GPTBigCode compatibility

*5.14.0.*

GPTNeoX remaps the checkpoint language-model head from `embed_out` to `lm_head`. GPTBigCode declares `_supports_attention_backend = True`, enabling attention backend selection for the vLLM Transformers modeling backend.

### Recursive checkpoint conversion

*5.4.0.*

Dynamic weight conversion applies recursively to nested models, so loading a composite checkpoint also applies its submodels' conversion mappings.

### Recursive weight tying

*4.56.0.*

Weight tying now traverses submodels, so composite models apply their submodels' weight ties.

### Resized language-model heads

*5.5.0.*

Running `post_init()` now preserves the weights of a resized language-model head.

### Saving converted and offloaded weights

*5.14.0.*

`save_pretrained()` supports saving a model when offloading and checkpoint weight conversions are both in use.

### Saving dequantized weights

*5.5.0.*

`save_pretrained()` can save checkpoints whose weight conversions dequantized tensors on load. The reverse conversion passes the dequantized tensors through.

### Weight tying with duplicate checkpoint entries

*5.4.0.*

Loading now ties weights when both keys in the configured tie are present in the checkpoint and contain identical weights. This includes checkpoints that save a duplicate copy of the tied tensor.

## Kernel opt-in, registration, and runtime support

### Accelerated linear-attention and Mamba kernel controls

*2026-09-huggingface-transformers-release-notes.*

In 5.18.0, `use_mamba_kernels` is deprecated and has no effect. Set `use_kernels=True` when loading a compatible model to opt into accelerated kernels.

*5.15.0.*

State-space, gated delta, and convolution-only models now use native implementations by default. Load the model with `use_kernels=True` to retain accelerated kernel selection.

*5.6.0.*

The affected hybrid state-space mixer now honors `use_mamba_kernels=False`.

### AITER kernels on ROCm

*5.13.0.*

Transformers can route supported ROCm operations to AITER Triton kernels.

### Custom kernels on Neuron

*5.4.0.*

Custom kernel integration now supports Neuron devices.

### DeepGEMM fallback and device support

*5.14.0.*

The DeepGEMM Triton fallback handles unset or misconfigured `CUDA_HOME` more reliably. The 5.14.1 patch also fixes DeepGEMM execution across multiple devices.

### Expert kernels from the Hub

*5.7.0.*

Models with configurable experts can load custom expert kernels registered on the Hub.

### Flash Attention 2 Hub kernel revision

*5.16.0.*

The default Hub kernel revision for Flash Attention 2 is now `v3`. [Default revision, #47863](https://github.com/huggingface/transformers/pull/47863)

### FP8 kernel update

*github-releases.*

Transformers 5.14.1 bumps the FP8 kernel version. The release index identifies NaNs as a symptom addressed by the FP8 kernel update. [FP8 kernels, #47344](https://github.com/huggingface/transformers/pull/47344)

### Gated delta kernels on GB10

*5.13.0.*

The gated delta network in the affected 3.6-generation checkpoints can load Hub kernels on GB10 (SM121).

### Hub kernel revisions

*4.56.0.*

Append `@<revision>` to the kernel repository in `attn_implementation` to select a specific revision, as in `attn_implementation=f"{kernel_repo}@{revision}"`.

### Kernel fallback requirement

*2026-10-huggingface-transformers-release-notes.*

Transformers 5.20.0 requires `kernels>=0.17.2` for kernel integration. The `use_fallback=KernelizeFallback.ALL` setting uses the original implementation if loading a kernel fails.

### Kernel repository format

*5.13.0.*

The kernels interface now requires the updated repository format. Migrate entries that use model-type repositories before upgrading.

### Local kernel repository arguments

*5.14.0.*

Remove the deprecated `package_name` argument from `LocalLayerRepository` calls.

### MegaBlocks on XPU

*5.1.0.*

The MegaBlocks expert kernel is available on XPU for mixture-of-experts execution.

### Minimum version of the kernels package

*5.2.0.*

The runtime dependency check for `kernels` now requires version 0.10.2 or later, matching the package requirement.

### Opt-in custom kernels

*4.53.0.*

Installing `kernels` no longer activates supported custom kernels automatically. Pass `use_kernels=True` when loading a compatible checkpoint.

```python
import torch
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    checkpoint, torch_dtype=torch.bfloat16, device_map="cuda", use_kernels=True
)
```

### Pinned kernel for protein structure prediction

*github-releases.*

Transformers 5.16.1 pins the structure-prediction kernel to a specific commit and corrects its repository paths. [Kernel pin, #48186](https://github.com/huggingface/transformers/pull/48186)

### Rotary-kernel compatibility

*5.7.0.*

The rotary-kernel compatibility fix covers the multimodal text-generation family introduced in 4.53 and the fixed-image-budget family introduced in 5.5.

### SonicMoE expert backend

*5.7.0.*

SonicMoE is available as an expert backend for mixture-of-experts execution.

### Standalone functions in kernel configuration

*2026-09-huggingface-transformers-release-notes.*

In 5.17.0, `KernelConfig` mappings can register standalone functions such as RoPE. The configuration can also opt out of inheriting the default mappings.
