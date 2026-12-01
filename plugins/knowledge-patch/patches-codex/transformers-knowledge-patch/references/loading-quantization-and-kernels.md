# Loading, quantization, and kernels

Use the attribution beside each item to distinguish release-specific behavior.
Evidence notes retain the original source locators; those documents are not bundled here.

## Checkpoint loading, placement, conversion, and saving

### Adapter checkpoint key remapping (5.15.0)

`from_pretrained()` now honors `key_mapping` when loading PEFT models, so checkpoint keys can be remapped during loading. [Adapter loading, #46766](https://github.com/huggingface/transformers/pull/46766)

### Automatic placement of differently sized modules (github-releases)

When computing a `device_map`, 5.14.0 accounts for different sizes among modules that must remain on one device. [Device placement, #47203](https://github.com/huggingface/transformers/pull/47203)

### Checkpoint loading without memory mapping (5.6.0)

Use `AutoModelForCausalLM.from_pretrained(checkpoint, disable_mmap=True)` to disable memory mapping when loading weights. The loader can also detect `hf-mount` automatically. [^source-1]

### Checkpoint weight paths (5.14.0)

The loader rejects path traversal in the `transformers_weights` configuration field. Keep the configured weights path within the checkpoint directory. [^source-2]

### Custom modules from read-only sources (5.8.0)

Transformers keeps cached copies of custom modules writable when the source files are read-only. [^source-3]

### Default checkpoint dtype (5.0.0)

`from_pretrained()` now defaults to `dtype="auto"`, so it loads weights in the checkpoint's saved precision by default. Set `dtype` explicitly when you need a fixed precision. [^source-4]

### Default Hub shard size (5.0.0)

The default shard size for model checkpoints serialized on the Hub increases from 5 GB to 50 GB. [^source-5]

### Dtype argument (4.56.0)

Use `dtype` where Transformers APIs previously took `torch_dtype`. Existing `torch_dtype` calls continue to work during the transition. [^source-6]

```python
import torch
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(checkpoint, dtype=torch.bfloat16)
```

### Dynamic checkpoint conversion (5.0.0)

`WeightConverter` maps checkpoint keys to model keys by applying ordered operations when loading weights. Conversions can be reversed on save, so a model can use fused weights in memory while keeping the checkpoint's original layout. [^source-7]

```python
conversion = WeightConverter(
    ["self_attn.q_proj", "self_attn.k_proj", "self_attn.v_proj"],
    "self_attn.qkv_proj",
    operations=[Concatenate(dim=0)],
)
```

### Full disk offloading (5.13.0)

Model loading supports offloading the entire model's weights to disk. [^source-8]

### Read-only cache refresh (5.15.0)

`cached_files()` no longer silently returns stale files when a refresh encounters a read-only filesystem. [Cache behavior, #47852](https://github.com/huggingface/transformers/pull/47852)

### Recursive checkpoint conversion (5.4.0)

Dynamic weight conversion applies recursively to nested models, so loading a composite checkpoint also applies its submodels' conversion mappings. [^source-9]

### Recursive weight tying (4.56.0)

Weight tying now traverses submodels, so composite models apply their submodels' weight ties. [^source-10]

### Resized language-model heads (5.5.0)

Running `post_init()` now preserves the weights of a resized language-model head. [^source-11]

### Saving converted and offloaded weights (5.14.0)

`save_pretrained()` supports saving a model when offloading and checkpoint weight conversions are both in use. [^source-12]

### Saving dequantized weights (5.5.0)

`save_pretrained()` can save checkpoints whose weight conversions dequantized tensors on load. The reverse conversion passes the dequantized tensors through. [^source-13]

### Weight tying with duplicate checkpoint entries (5.4.0)

Loading now ties weights when both keys in the configured tie are present in the checkpoint and contain identical weights. This includes checkpoints that save a duplicate copy of the tied tensor. [^source-14]

### YaRN scaling in checkpoint conversion (5.8.0)

The affected checkpoint conversion script now honors YaRN's `apply_scale` setting. [^source-15]

## Quantization configuration and formats

### AutoRound precision choices

**AutoRound quantization (4.52.1).**

AutoRound is now supported as a weight quantization method, with settings down to 2-bit precision.

**AutoRound bit widths (2026-09-huggingface-transformers-release-notes).**

AutoRound accepts 5-, 6-, and 7-bit weight quantization in 5.17.0. [^source-16]

```python
from transformers import AutoRoundConfig

quantization_config = AutoRoundConfig(bits=5)
```

### Compressed-tensors formats and KV-cache quantization

**Compressed-tensors quantization (5.15.0).**

Compressed-tensors checkpoints can use FP8 kernels. The loader uses the checkpoint's declared format to determine whether its weights are compressed. [^source-17]

**Packed compressed-tensors checkpoints (5.16.0).**

The loader reverts the 5.15.0 format-based test for whether weights are compressed, restoring the expected module layout for packed-format checkpoints. [Detection revert, #48072](https://github.com/huggingface/transformers/pull/48072)

**KV-cache-only compressed-tensors checkpoints (5.16.0).**

The loader sets up KV-cache quantization for compressed-tensors checkpoints whose weights are unquantized. [Cache setup, #47904](https://github.com/huggingface/transformers/pull/47904)

### Custom quantization registration (4.50.0)

Decorate a `QuantizationConfigMixin` subclass with `@register_quantization_config("custom")` and an `HfQuantizer` subclass with `@register_quantizer("custom")` using the same method key. Pass an instance of the registered configuration to `from_pretrained`.

```python
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    model_id, quantization_config=CustomConfig(), torch_dtype="auto"
)
```

### Four Over Six dtype configuration (5.6.0)

Four Over Six quantization now exposes dtype configuration options. [^source-18]

### FP-Quant (4.54.0)

Use `FPQuantConfig()` for on-load MXFP4 post-training quantization on a Blackwell GPU with QuTLASS. For emulation without Blackwell hardware or QuTLASS, use `FPQuantConfig(pseudoquant=True)`. [^source-19]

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

### FP8 block scales in `ue8m0` format (5.13.0)

FP8 quantization rounds `ue8m0` block scales before quantizing weights so dequantization agrees with the stored inverse scale. Requantizing the same weights can produce different values. [^source-20]

### FP8 exclusions across weight conversion (2026-11-huggingface-transformers-release-notes)

In 5.23.0, FP8 loading applies checkpoint weight-name conversions to `modules_to_not_convert` entries so the exclusions follow the renamed modules. [^source-21]

### FP8 kernel update (github-releases)

Transformers 5.14.1 bumps the FP8 kernel version. The release index identifies NaNs as a symptom addressed by the FP8 kernel update. [FP8 kernels, #47344](https://github.com/huggingface/transformers/pull/47344) [^source-22]

### FP8 safetensors loading (4.51.0)

Transformers can load checkpoints stored as FP8 safetensors. FP8 capability detection also recognizes Ada GPUs.

### MXFP4 dequantization dtype (2026-11-huggingface-transformers-release-notes)

In 5.23.0, MXFP4 experts dequantize to the requested model dtype. [^source-23]

### MXFP4 device placement (4.56.0)

MXFP4 checkpoints load on CPU with dequantization enabled. Specifying CPU placement in `device_map` enables dequantization by default, and GPU support extends to compute capability 7.5 and newer. [^source-24]

### MXFP4 weights on XPU (2026-09-huggingface-transformers-release-notes)

In 5.17.0, loading MXFP4 weights on XPU with `use_kernels=True` keeps those weights quantized. [^source-25]

### Native MXFP4 reasoning checkpoints

**Native MXFP4 checkpoint loading (4.55.0).**

The new text reasoning checkpoints ship with MXFP4-quantized expert weights and load directly with `AutoModelForCausalLM`. With MXFP4, the smaller checkpoint fits in 16 GB of GPU memory and the larger in 80 GB. [^source-26]

```python
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    checkpoint, device_map="auto", torch_dtype="auto"
)
```

**Final-answer delimiter (4.55.0).**

In decoded output from these reasoning checkpoints, the final answer begins after `<|channel|>final<|message|>`. [^source-27]

**Flash Attention 3 with attention sinks (4.55.0).**

Run `python -m pip install --upgrade kernels` and select the sink-aware kernel at load time. The release tested it on Hopper GPUs with PyTorch 2.7 and 2.8. [^source-28]

```python
model = AutoModelForCausalLM.from_pretrained(
    checkpoint, device_map="auto", torch_dtype="auto",
    attn_implementation="kernels-community/vllm-flash-attn3",
)
```

**MegaBlocks for bfloat16 inference (4.55.0).**

On hardware that cannot run the MXFP4 weights, load the checkpoint with `use_kernels=True` to enable MegaBlocks for the expert layers. This kernel requires bfloat16, which takes about 48 GB for the smaller checkpoint. [^source-29] [^source-30]

### NVFP4 quantization while loading (5.16.0)

The Hub-kernel backend can quantize BF16 weights to NVFP4 on the fly, so it can start from a BF16 checkpoint. [^source-31]

### Quantization arguments (5.0.0)

`from_pretrained()` no longer accepts `load_in_4bit` or `load_in_8bit` directly. Pass the flag through `quantization_config`, as in `from_pretrained(checkpoint, quantization_config=BitsAndBytesConfig(load_in_4bit=True))`. [^source-32]

### Quantization backend support (5.3.0)

Metal quantization supports MPS devices through MLX. Four Over Six (4/6) quantization adds an NVFP4 option for Blackwell GPUs. [^source-33]

### Quantization of nested text models (5.6.0)

`AutoModelForCausalLM.from_pretrained()` now propagates `quantization_config` to the text sub-configuration of composite models. [^source-34]

### Quantized multimodal input dtype (5.13.0)

Affected BitsAndBytes-quantized vision and audio embedders cast their inputs to the compute dtype. Outputs can change when upgrading from a release that used the integer storage dtype for these inputs. [^source-35]

### Quark checkpoint loading (4.50.0)

Install `amd-quark` to load Quark-quantized checkpoints directly with `AutoModelForCausalLM.from_pretrained(model_id)`. The release example moves the loaded model to CUDA with `.to("cuda")`.

### Requantization (4.56.0)

Attempting to quantize an already quantized model raises an error. [^source-36]

### SINQ quantization (5.2.0)

SINQ is available through the Transformers 5 quantization integration. [^source-37]

### Static FP8 experts on multiple GPUs (5.4.0)

Static FP8 expert weights are supported in multi-GPU inference. [^source-38]

### torchao configuration and serialization

**torchao quantization (4.50.0).**

The torchao integration supports `autoquant`, quantization on CPU, and `AOBaseConfig` instances for configuring quantization.

**torchao autoquant removal (5.1.0).**

Transformers no longer supports `torchao.autoquant` in its quantization integration. [^source-39]

**Minimum torchao version (5.4.0).**

The torchao quantization integration now requires torchao 0.15.0 or later. [^source-40]

**Saving torchao NVFP4 checkpoints (5.7.0).**

Checkpoints quantized to NVFP4 with torchao can be serialized with `save_pretrained()`. [^source-41]

## GGUF checkpoints

### GGUF device placement (4.51.0)

GGUF loading rejects `"disk"` targets in `device_map`. Use CPU placement for modules that need to be offloaded from GPU memory.

### GGUF loading for hybrid convolutional checkpoints (2026-10-huggingface-transformers-release-notes)

The 5.20.0 GGUF loader supports the hybrid convolutional text architecture previously handled through the standard checkpoint loader. [^source-42]

### GGUF loading for mixture-of-experts checkpoints (4.55.0)

GGUF loading now supports the mixture-of-experts architecture introduced alongside its dense counterpart in 4.51.0. [^source-43]

### GGUF loading for reasoning checkpoints (5.6.0)

The reasoning checkpoint family introduced in 4.55 now has full GGUF loading support. [^source-44]

### GGUF text checkpoint loading (4.52.1)

GGUF loading now supports the text backbone and its quantization-aware-trained checkpoint variants. [^source-45]

## Attention registration, selection, masks, and visualization

### Additional attention backends (4.53.0)

Flash Attention 3 is available on supported models, and FlexAttention support has been restored for encoder-decoder models. [^source-46] [^source-47]

### Attention backends for relative-position encoder–decoders (5.15.0)

The affected encoder–decoder family now supports SDPA and other backends through `ALL_ATTENTION_FUNCTIONS`. Pass `attn_implementation="eager"` when loading a checkpoint to preserve the previous attention path. [Breaking change, #47014](https://github.com/huggingface/transformers/pull/47014)

### Attention interface for the masked-language encoder (5.1.0)

`ModernBertConfig` supports backend selection through the shared attention interface, including registered implementations. [^source-48]

### Attention mask sizing (5.2.0)

The shared attention mask interface applies across models, and eager attention uses the supplied mask as-is. When passing a prebuilt mask, make it broadcastable to the attention scores at the actual query and key lengths. [^source-49] [^source-50]

### Attention-mask visualization (4.50.0)

`AttentionMaskVisualizer` loads the model and tokenizer for `model_id` and displays the attention mask for the supplied prompt. Use `suffix=` to supply a separate suffix for inputs that support it.

```python
from transformers.utils.attention_visualizer import AttentionMaskVisualizer

visualizer = AttentionMaskVisualizer(model_id)
visualizer("Show the attention mask for this prompt.")
```

### Bidirectional attention (5.1.0)

Bidirectional attention can now be enabled across model architectures. [^source-51]

### Custom attention kernels on wrapper models (4.55.0)

Wrapper models can select a custom kernel through `attn_implementation`. [^source-52]

### Custom attention registration (4.51.0)

`AttentionInterface` supports registering custom attention functions. Models that use the interface can select a registered function by name through `attn_implementation`.

### Encoder masks in decoder cross-attention (5.16.0)

The affected decoder now applies `encoder_attention_mask` in cross-attention, so encoder padding can be masked. [Mask handling, #47946](https://github.com/huggingface/transformers/pull/47946)

### Explicit attention backend selection (4.53.0)

Setting `output_attentions=True` with an incompatible attention backend now raises a configuration error. Select `attn_implementation="eager"` when you need attention weights and your backend cannot return them. Automatic fallback to eager attention has been removed. [^source-53] [^source-54]

### Flash Attention 2 fallback on ROCm (2026-10-huggingface-transformers-release-notes)

In 5.20.0, `attn_implementation="flash_attention_2"` can use AITER on ROCm when `flash-attn` is absent. [^source-55]

### Flash Attention 2 training on XPU (5.3.0)

The fixed-length Flash Attention 2 path supports backpropagation on XPU. [^source-56]

### Flash Attention behavior (4.56.0)

Flash Attention uses the configured sliding-window size when the starting context is longer than the window and supports bidirectional attention. Flash Attention 2 can also continue generation from an existing cache. [^source-57] [^source-58]

### Flash Attention default for the masked-language encoder (5.2.0)

The masked-language encoder that adopted the shared attention interface in 5.1 now requires explicit backend selection to use Flash Attention. Set `attn_implementation` when loading a compatible checkpoint. [^source-59]

### Flash Attention dispatch by hardware (2026-09-huggingface-transformers-release-notes)

In 5.18.0, the default Flash Attention implementation depends on the hardware. Flash Attention 3 for the `gpt_oss` architecture on ROCm routes to `aiter-flash-attn`. [^source-60] [^source-61]

### Flash Attention versions (5.4.0)

Flash Attention 2 requires version 2.3.3 or later. Transformers adds initial Flash Attention 4 support with a fallback through the kernels integration. [^source-62] [^source-63]

### FlexAttention on PyTorch 2.5.1 (4.54.0)

This release fixes FlexAttention incompatibilities with PyTorch 2.5.1. [^source-64]

### Hub kernel revisions (4.56.0)

Append `@<revision>` to the kernel repository in `attn_implementation` to select a specific revision, as in `attn_implementation=f"{kernel_repo}@{revision}"`. [^source-65]

### Nested encoder attention settings (5.1.0)

Selecting an attention implementation for the encoder-decoder model now also applies it to `config.encoder.text_config`. [^source-66]

### One-dimensional Flash Attention positions (5.1.0)

The Flash Attention utilities accept one-dimensional `position_ids`. [^source-67]

### Rotary function calls in custom attention (5.6.0)

Inside an attention module, replace `self.rotary_fn(...)` with a direct call to the rotary function, `rotary_fn(...)`. Kernel registration no longer supplies the instance attribute. [^source-68]

### Rotary-kernel compatibility (5.7.0)

The rotary-kernel compatibility fix covers the multimodal text-generation family introduced in 4.53 and the fixed-image-budget family introduced in 5.5. [^source-69]

### Runtime attention selection from the Hub (4.54.0)

On supported models, `set_attn_implementation()` switches the attention backend after loading. Pass a Hub kernel repository to fetch the build compatible with the runtime. [^source-70]

```python
model.set_attn_implementation("kernels-community/flash-attn3")
```

### SDPA for speech models (5.16.0)

The affected speech encoders and speech translation models now accept `attn_implementation="sdpa"` when loading a checkpoint. [^source-71]

### SDPA for wrapped vision models (5.16.0)

`TimmWrapper` now declares SDPA support, so wrapped checkpoints can use `attn_implementation="sdpa"`. [Wrapper support, #47939](https://github.com/huggingface/transformers/pull/47939)

### Sliding-window masking for image tokens (5.13.0)

The two affected generations of multimodal checkpoints now apply local sliding-window boundaries to bidirectional attention between image tokens. The same image and prompt can produce different outputs after upgrading. [^source-72]

### Standalone attention and expert modules (5.1.0)

Custom models can use supported attention and expert components as standalone modules. [^source-73]

## Kernel configuration, dependencies, and hardware

### AITER kernels on ROCm (5.13.0)

Transformers can route supported ROCm operations to AITER Triton kernels. [^source-74]

### Custom kernels on Neuron (5.4.0)

Custom kernel integration now supports Neuron devices. [^source-75]

### DeepGEMM fallback and device support (5.14.0)

The DeepGEMM Triton fallback handles unset or misconfigured `CUDA_HOME` more reliably. The 5.14.1 patch also fixes DeepGEMM execution across multiple devices. [^source-76] [^source-77]

### Expert kernels from the Hub (5.7.0)

Models with configurable experts can load custom expert kernels registered on the Hub. [^source-78]

### Flash Attention 2 Hub kernel revision (5.16.0)

The default Hub kernel revision for Flash Attention 2 is now `v3`. [Default revision, #47863](https://github.com/huggingface/transformers/pull/47863)

### Gated delta kernels on GB10 (5.13.0)

The gated delta network in the affected 3.6-generation checkpoints can load Hub kernels on GB10 (SM121). [^source-79]

### Kernel dependency and fallback

**Minimum version of the kernels package (5.2.0).**

The runtime dependency check for `kernels` now requires version 0.10.2 or later, matching the package requirement. [^source-80]

**Kernel fallback requirement (2026-10-huggingface-transformers-release-notes).**

Transformers 5.20.0 requires `kernels>=0.17.2` for kernel integration. The `use_fallback=KernelizeFallback.ALL` setting uses the original implementation if loading a kernel fails. [^source-81]

### Kernel opt-in and Mamba migration

**Opt-in custom kernels (4.53.0).**

Installing `kernels` no longer activates supported custom kernels automatically. Pass `use_kernels=True` when loading a compatible checkpoint. [^source-82]

```python
import torch
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    checkpoint, torch_dtype=torch.bfloat16, device_map="cuda", use_kernels=True
)
```

**Linear-attention kernels (5.15.0).**

State-space, gated delta, and convolution-only models now use native implementations by default. Load the model with `use_kernels=True` to retain accelerated kernel selection. [^source-83]

**Disabling Mamba kernels (5.6.0).**

The affected hybrid state-space mixer now honors `use_mamba_kernels=False`. [^source-84]

**Mamba kernel configuration (2026-09-huggingface-transformers-release-notes).**

In 5.18.0, `use_mamba_kernels` is deprecated and has no effect. Set `use_kernels=True` when loading a compatible model to opt into accelerated kernels. [^source-85]

### Kernel repository format (5.13.0)

The kernels interface now requires the updated repository format. Migrate entries that use model-type repositories before upgrading. [^source-86]

### Local kernel repository arguments (5.14.0)

Remove the deprecated `package_name` argument from `LocalLayerRepository` calls. [^source-87]

### MegaBlocks on XPU (5.1.0)

The MegaBlocks expert kernel is available on XPU for mixture-of-experts execution. [^source-88]

### Metal attention for personal-information filtering (github-releases)

The personal-information detection model can use the `metal-flash-sdpa` kernel on MPS in 5.15.0. [MPS kernel support, #46740](https://github.com/huggingface/transformers/pull/46740)

### Pinned kernel for protein structure prediction (github-releases)

Transformers 5.16.1 pins the structure-prediction kernel to a specific commit and corrects its repository paths. [Kernel pin, #48186](https://github.com/huggingface/transformers/pull/48186)

### Rotary kernel availability (2026-10-huggingface-transformers-release-notes)

In 5.20.0, the Hub rotary kernel is used only for CUDA inference. Training uses the regular implementation to avoid incorrect gradients. [^source-89]

### SonicMoE expert backend (5.7.0)

SonicMoE is available as an expert backend for mixture-of-experts execution. [^source-90]

### Standalone functions in kernel configuration (2026-09-huggingface-transformers-release-notes)

In 5.17.0, `KernelConfig` mappings can register standalone functions such as RoPE. The configuration can also opt out of inheriting the default mappings. [^source-91]

## Evidence locators

[^source-1]: Memory mapping, #45547: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-2]: Path validation, #46890: `sources/transformers-5.14.0-github-releases.md#bugfixes-and-improvements`.
[^source-3]: Copy permissions, #45686: `sources/transformers-5.8.0-release.md#bugfixes-and-improvements`.
[^source-4]: Loading default: `sources/transformers-5.0.0-release.md#default-dtype-update`.
[^source-5]: Shard size: `sources/transformers-5.0.0-release.md#shard-size`.
[^source-6]: Dtype migration: `sources/transformers-4.56.0-release.md#new-standard`.
[^source-7]: Weight conversion: `sources/transformers-5.0.0-release.md#dynamic-weight-loading`.
[^source-8]: Full disk offloading, #46749 and #46905: `sources/transformers-5.13.0-github-releases.md#bugfixes-and-improvements`.
[^source-9]: Nested conversion, #44300: `sources/transformers-5.4.0-release.md#bugfixes-and-improvements`.
[^source-10]: Weight tying, #39996: `sources/transformers-4.56.0-release.md#bugfixes-and-improvements`.
[^source-11]: Weight preservation, #45079: `sources/transformers-5.5.0-release.md#bugfixes-and-improvements`.
[^source-12]: Saving with conversion, #47018: `sources/transformers-5.14.0-github-releases.md#bugfixes-and-improvements`.
[^source-13]: Dequantized saving, #44983: `sources/transformers-5.5.0-release.md#bugfixes-and-improvements`.
[^source-14]: Weight tying, #44497: `sources/transformers-5.4.0-release.md#breaking-changes`.
[^source-15]: Conversion fix, #45744: `sources/transformers-5.8.0-release.md#bugfixes-and-improvements`.
[^source-16]: Bit widths, #48481: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements`.
[^source-17]: Quantization support, #47216 and #47152: `sources/transformers-5.15.0-github-releases.md#quantization`.
[^source-18]: Dtype options, #45367: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-19]: Quantization support: `sources/transformers-4.54.0-release.md#fp-quant`.
[^source-20]: FP8 scale rounding, #46763: `sources/transformers-5.13.0-github-releases.md#quantization`.
[^source-21]: FP8 exclusion mapping, #50354: `sources/2026-11-huggingface-transformers-release-notes.md#quantization`.
[^source-22]: Release notes: `sources/_index-github-releases.md#kernels`.
[^source-23]: Expert dequantization, #50256: `sources/2026-11-huggingface-transformers-release-notes.md#quantization`.
[^source-24]: MXFP4 compatibility: `sources/transformers-4.56.0-release.md#mxfp4`.
[^source-25]: XPU loading, #47923: `sources/2026-09-huggingface-transformers-release-notes.md#quantization`.
[^source-26]: Checkpoint and loading details: `sources/transformers-4.55.0-release.md#overview-of-capabilities-and-architecture`.
[^source-27]: Decoding example: `sources/transformers-4.55.0-release.md#flash-attention-3`.
[^source-28]: Kernel setup: `sources/transformers-4.55.0-release.md#flash-attention-3`.
[^source-29]: Expert kernel requirements: `sources/transformers-4.55.0-release.md#other-optimizations`.
[^source-30]: Memory requirements: `sources/transformers-4.55.0-release.md#architecture`.
[^source-31]: Quantization support: `sources/transformers-5.16.0-github-releases.md#quantization`.
[^source-32]: Quantization migration: `sources/transformers-5.0.0-release.md#quantization-changes`.
[^source-33]: Quantization, #43934 and #43970: `sources/transformers-5.3.0-release.md#quantization`.
[^source-34]: Quantization configuration, #45494: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-35]: Embedder dtype, #46933 and #46904: `sources/transformers-5.13.0-github-releases.md#quantization`.
[^source-36]: Quantization validation, #39998: `sources/transformers-4.56.0-release.md#bugfixes-and-improvements`.
[^source-37]: SINQ support, #43112: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-38]: Static FP8 support, #44895: `sources/transformers-5.4.0-release.md#quantization`.
[^source-39]: Removed quantization path, #43561: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-40]: Dependency change, #44604: `sources/transformers-5.4.0-release.md#quantization`.
[^source-41]: NVFP4 serialization, #45573: `sources/transformers-5.7.0-release.md#bugfixes-and-improvements`.
[^source-42]: Architecture support, #49400: `sources/2026-10-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-43]: GGUF compatibility, #39638: `sources/transformers-4.55.0-release.md#bugfixes-and-improvements`.
[^source-44]: GGUF compatibility, #45506: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-45]: Supported backbone: `sources/transformers-4.52.1-release.md#gguf`.
[^source-46]: Flash Attention 3: `sources/transformers-4.53.0-release.md#flash-attention-3`.
[^source-47]: FlexAttention: `sources/transformers-4.53.0-release.md#bugfixes-and-improvements`.
[^source-48]: Attention interface adoption, #43030: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-49]: Mask interface, #42848: `sources/transformers-5.2.0-release.md#breaking-changes`.
[^source-50]: Eager mask handling, #42186: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-51]: Attention support, #43705: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-52]: Wrapper compatibility, #39823: `sources/transformers-4.55.0-release.md#bugfixes-and-improvements`.
[^source-53]: Breaking changes: `sources/transformers-4.53.0-release.md#breaking-changes`.
[^source-54]: Fallback change: `sources/transformers-4.53.0-release.md#bugfixes-and-improvements`.
[^source-55]: ROCm fallback, #49608: `sources/2026-10-huggingface-transformers-release-notes.md#kernels`.
[^source-56]: XPU support, #43905: `sources/transformers-5.3.0-release.md#bugfixes-and-improvements`.
[^source-57]: Window size correction: `sources/transformers-4.56.0-release.md#fix-sliding-window-in-flash-attention`.
[^source-58]: Cache continuation and causality, #39843 and #39707: `sources/transformers-4.56.0-release.md#bugfixes-and-improvements`.
[^source-59]: Default change, #43764: `sources/transformers-5.2.0-release.md#breaking-changes`.
[^source-60]: Hardware selection, #49109: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-61]: ROCm routing, #46837: `sources/2026-09-huggingface-transformers-release-notes.md#breaking-changes-1`.
[^source-62]: Version support: `sources/transformers-5.4.0-release.md#breaking-changes`.
[^source-63]: Fallback: `sources/transformers-5.4.0-release.md#kernels`.
[^source-64]: Compatibility fix: `sources/transformers-4.54.0-release.md#bugfixes-and-improvements`.
[^source-65]: Revision syntax, #40009: `sources/transformers-4.56.0-release.md#bugfixes-and-improvements`.
[^source-66]: Nested configuration, #43633: `sources/transformers-5.1.0-release.md#breaking-changes`.
[^source-67]: Position ID support, #43403: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-68]: Breaking change, #45420: `sources/transformers-5.6.0-release.md#breaking-changes`.
[^source-69]: Rotary kernel, #45564: `sources/transformers-5.7.0-release.md#kernels`.
[^source-70]: Hub kernels: `sources/transformers-4.54.0-release.md#kernels`.
[^source-71]: Supported model families: `sources/transformers-5.16.0-github-releases.md#breaking-changes`.
[^source-72]: Masking change, #46850: `sources/transformers-5.13.0-github-releases.md#breaking-changes`.
[^source-73]: Module reuse, #43622: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-74]: ROCm kernel routing, #46268: `sources/transformers-5.13.0-github-releases.md#kernels`.
[^source-75]: Device support, #44417: `sources/transformers-5.4.0-release.md#kernels`.
[^source-76]: Fallback, #47126: `sources/transformers-5.14.0-github-releases.md#kernels`.
[^source-77]: Multiple devices, #47323: `sources/transformers-5.14.1-github-releases.md#patch-release-v5141-1`.
[^source-78]: Expert kernel loading, #45577: `sources/transformers-5.7.0-release.md#kernels`.
[^source-79]: GB10 support, #46423: `sources/transformers-5.13.0-github-releases.md#kernels`.
[^source-80]: Kernel dependency check, #43753: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-81]: Kernel fallback, #49235: `sources/2026-10-huggingface-transformers-release-notes.md#breaking-changes-1`.
[^source-82]: Release notes: `sources/transformers-4.53.0-release.md#kernels`.
[^source-83]: Breaking change, #47630: `sources/transformers-5.15.0-github-releases.md#breaking-changes`.
[^source-84]: Kernel selection, #44853: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-85]: Config deprecation, #49155: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-86]: Kernel compatibility, #46039: `sources/transformers-5.13.0-github-releases.md#breaking-changes`.
[^source-87]: Argument removal, #47100: `sources/transformers-5.14.0-github-releases.md#kernels`.
[^source-88]: XPU kernel, #43435: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-89]: Rotary kernel, #49439: `sources/2026-10-huggingface-transformers-release-notes.md#kernels`.
[^source-90]: Backend integration, #45433: `sources/transformers-5.7.0-release.md#bugfixes-and-improvements`.
[^source-91]: Kernel registry, #48443: `sources/2026-09-huggingface-transformers-release-notes.md#kernels`.
