# Compatibility and API migration

Use the attribution beside each item to distinguish release-specific behavior.
Evidence notes retain the original source locators; those documents are not bundled here.

## Runtime, installation, and removed integrations

### Agents package removal (4.52.1)

`transformers.agents` has been removed. Migrate agent code to `smolagents`.

### Apex integration removal (5.8.0)

Transformers removed its Apex integration, including Apex-backed RMSNorm. Migrate Apex mixed precision and fused operations to native PyTorch equivalents. [^source-1]

### Audio installation extra (2026-11-huggingface-transformers-release-notes)

In 5.23.0, the `transformers[audio]` extra installs `torchaudio`, `soundfile`, and `soxr`. Install `librosa` or `phonemizer` explicitly if your workflow imports them. [^source-2]

### CLI compatibility with the Hub client (5.14.0)

The `transformers` CLI works with `huggingface_hub` 1.22. [^source-3]

### CPU and XPU integrations (5.1.0)

Transformers removes its IPEX and CCL integrations for CPU and XPU. [^source-4]

### CTC language-model decoding (2026-11-huggingface-transformers-release-notes)

In 5.23.0, `Wav2Vec2ProcessorWithLM` and decoding through `pyctcdecode` and `kenlm` are deprecated. [^source-5]

### Dependency versions (5.13.0)

The release bumps the `safetensors` dependency to `0.8.0` and requires `peft` 0.19.1 or newer for adapter integration. [^source-6]

### Hub client version constraint (2026-09-huggingface-transformers-release-notes)

Transformers 5.18.0 raises the upper bound on the Hub client dependency to `huggingface_hub<3.0`. [^source-7]

### Initial TPU backend support (5.9.0)

Transformers adds initial support for the `torch_tpu` backend. [^source-8]

### Minimum PEFT version (5.10.3)

The patch corrects the minimum `peft` version required for adapter support. [^source-9]

### Minimum Python version (5.2.0)

Transformers now requires Python 3.10 or later. [^source-10]

### Model-specific release tags (4.50.0)

Since 4.49.0, model-specific releases have been published as Git tags such as `v4.49.0-<model>`. Install from the Transformers Git repository with the release tag. The tag can move as fixes land, so use a commit hash when the install needs to be reproducible.

```sh
python -m pip install "git+${transformers_git_url}@${release_tag}"
```

### PyPI version for the patch (5.10.3)

Git tag `v5.10.3` was published to PyPI as `transformers==5.10.4`. PyPI skipped `5.10.3`. [^source-11]

```sh
python -m pip install "transformers==5.10.4"
```

### PyTorch runtime and distributed checkpointing

**Minimum PyTorch version (4.56.0).**

Transformers now requires PyTorch 2.2 or newer. [^source-12]

**Minimum PyTorch version (5.1.0).**

Transformers now requires PyTorch 2.4 or newer. [^source-13]

**PyTorch requirement (5.15.0).**

Transformers drops PyTorch 2.4 support. Upgrade to PyTorch 2.5 or later before upgrading Transformers. [^source-14]

**Model loading on older PyTorch versions (2026-10-huggingface-transformers-release-notes).**

Transformers 5.20.1 restores model loading on PyTorch 2.6 and 2.7. Distributed checkpointing requires PyTorch 2.8 or newer. [^source-15]

### Research examples relocation (4.50.0)

The research examples have moved out of the Transformers checkout into the `transformers-research-projects` repository.

### TensorFlow and JAX backend deprecation (4.53.0)

The TensorFlow and JAX backends are deprecated. [^source-16]

### Tokenizers dependency compatibility (5.16.0)

Transformers can be installed with `tokenizers==0.23.1`. [Dependency constraint, #46381](https://github.com/huggingface/transformers/pull/46381)

## Tokenizer construction, migration, and serialization

### Chinese word segmentation dependency (4.57.0)

The Chinese word segmentation path that previously depended on `jieba` now uses `rjieba`. [^source-17]

### Custom token type IDs (5.0.0)

Implement `create_token_type_ids_from_sequences()` directly on a custom tokenizer subclass if it needs to generate token type IDs. The base class implementation was removed. [^source-18]

### Entity marker tokenization (2026-10-huggingface-transformers-release-notes)

In 5.20.0, the affected entity-aware tokenizers normalize markers such as `<ent>` while keeping them intact as special tokens. Decoding uses ordinary vocabulary-token spacing and drops these markers with `skip_special_tokens=True`. [^source-19]

### Native Tekken tokenization (5.15.0)

`AutoTokenizer.from_pretrained()` can now load checkpoints with Tekken-format tokenizers natively. [^source-20]

### OCR tokenizer class selection (5.8.0)

Tokenizer loading now accounts for the incorrect tokenizer class in the affected OCR checkpoint's Hub metadata. [^source-21]

### Preserving decoded spaces

**Decoding spaces after tokenizer conversion (5.4.0).**

Conversion for the affected tokenizer sets `clean_up_tokenization_spaces=False`, preserving tokenization spaces during decoding. [^source-22]

**Fast BPE decoding preserves spacing (5.7.0).**

Fast byte-pair encoding tokenizers now skip `clean_up_tokenization()` when decoding, preserving the decoded spacing. [^source-23]

### SentencePiece Unigram compatibility (5.3.0)

The vLLM tokenizer fallback for Transformers 5 now handles SentencePiece Unigram tokenizers with a precompiled character map. [^source-24]

### Special token access (5.0.0)

Use `special_tokens_map` for named tokens, `extra_special_tokens` for additional tokens (including values passed as `additional_special_tokens`), and `all_special_tokens` for both. Access `AddedToken` objects through `_special_tokens_map` or `_extra_special_tokens` when migrating from `special_tokens_map_extended` or `all_special_tokens_extended`. [^source-25]

### Tokenizer backends (5.0.0)

`AutoTokenizer.from_pretrained()` selects among `TokenizersBackend` (preferred), `SentencePieceBackend`, `PythonBackend`, and `MistralCommonBackend` based on available files and dependencies. Model-specific implementations use `tokenization_<model>.py`, and custom Python tokenizers can subclass `PythonBackend`, the successor to `PreTrainedTokenizer`. [^source-26] [^source-27]

### Tokenizer class name resolution (5.4.0)

`AutoTokenizer` strips `Fast` only when it appears at the end of a class name. Class names containing `Fast` elsewhere keep that part of the name during resolution. [^source-28]

### Tokenizer class selection for reasoning checkpoints (5.7.0)

A class-resolution change was reverted so `AutoTokenizer.from_pretrained()` loads the expected tokenizer class for the affected reasoning checkpoints. [^source-29]

### Tokenizer encoding and decoding (5.0.0)

`encode_plus()` is deprecated in favor of `tokenizer(...)`, and `decode()` now handles single sequences and encoded batches, as in `tokenizer.decode(tokenizer.encode(["hello", "world"]))`. Migrate `batch_decode()` calls to `decode()` and decode generated sequences individually if they are held in a nested Python list. [^source-30] [^source-31]

### Tokenizer mapping for distilled reasoning checkpoints (5.8.0)

The affected distilled checkpoints now resolve to the tokenizer mapping for their underlying text backbone. [^source-32]

### Tokenizer method removals (5.0.0)

Replace `as_target_tokenizer()`, `_switch_to_input_mode()`, and `_switch_to_target_mode()` with `tokenizer(text_target=targets)`. `sanitize_special_tokens()` and `parse_response()` were removed from the base API, while `prepare_for_model()`, `build_inputs_with_special_tokens()`, and `truncate_sequences()` now belong to `PythonBackend`. [^source-33]

### Tokenizer padding argument removal (4.52.1)

Tokenizer calls no longer accept the deprecated `pad_to_max_length` argument.

### Tokenizer post-processing on checkpoint load (github-releases)

Transformers 5.16.0 applies the tokenizer post-processor override when loading the affected checkpoint, correcting invalid text generation. [Tokenizer loading, #47988](https://github.com/huggingface/transformers/pull/47988)

### Tokenizer resolution with `mistral-common` (5.12.1)

With `mistral-common` installed, `AutoTokenizer.from_pretrained()` now correctly resolves the tokenizer for checkpoints that use this backend. [^source-34]

### Tokenizer selection for legacy checkpoints (5.2.0)

`AutoTokenizer.from_pretrained()` drops directory-name inference for configs without `model_type`. Set the correct `model_type` in the checkpoint's `config.json` if it depended on that fallback. [^source-35]

### Tokenizer serialization (5.0.0)

New saves put special tokens in `tokenizer_config.json` and added tokens in `tokenizer.json`. `added_tokens_decoder` is saved only when `tokenizer.json` is absent, and loading still accepts older `special_tokens_map.json` and `added_tokens.json` files. [^source-36]

### Trainable tokenizer initialization (5.0.0)

`LlamaTokenizer()` starts with an untrained tokenizer, and the constructor also accepts in-memory `vocab` and `merges`. Load vocabulary files with `from_pretrained()` when migrating code that passed `vocab_file` to the constructor. [^source-37]

```python
from transformers import LlamaTokenizer

blank = LlamaTokenizer()
tokenizer = LlamaTokenizer(
    vocab={"<unk>": 0, "<s>": 1, "</s>": 2, "h": 3, "i": 4, "hi": 5},
    merges=[("h", "i")],
)
```

## Configuration and composite models

### Attention-only configurations of a hybrid model (5.7.0)

The affected hybrid state-space architecture now accepts configurations made entirely of attention layers. [^source-38]

### Auto-model construction from composite configs (5.8.0)

Pass the composite config to `from_config()` when a task-specific auto class maps to its text submodel. The factory unwraps `text_config` to construct that model. [^source-39]

```python
from transformers import AutoConfig, AutoModelForCausalLM

config = AutoConfig.from_pretrained(checkpoint)
model = AutoModelForCausalLM.from_config(config)
```

### Backbone configuration (5.1.0)

Configure composite-model backbones through `config.backbone_config`. The model constructs the backbone from that config and loads pretrained backbone weights only when they are present in the model checkpoint. [^source-40]

### Backbone feature indices (5.1.0)

Use `out_indices` in `BeitConfig` to select backbone feature outputs. Loading a legacy `segmentation_indices` setting migrates it to `out_indices`. [^source-41]

### Config construction and loading (5.0.0)

Use the regular constructor for composite configs, whose `from_xxx_config()` helpers have been removed. Load configs from a local path or Hub repository, as direct config-file URLs are no longer supported. [^source-42]

### Configuration class selection (5.5.0)

Pass `model_type` to `AutoConfig.from_pretrained()` to override the type recorded in the checkpoint. A registered config takes precedence over repository-provided config code. [^source-43]

```python
from transformers import AutoConfig

config = AutoConfig.from_pretrained(checkpoint, model_type=registered_model_type)
```

### Embedding weight tying for the tiled vision-language model (5.1.0)

The tiled vision-language configuration now exposes `tie_word_embeddings`. [^source-44]

### Keyword-only model configs (5.4.0)

`PreTrainedConfig` and model-specific config classes now use dataclasses. Use keyword arguments for all config constructor parameters. [^source-45]

```python
from transformers import PreTrainedConfig

config = PreTrainedConfig(return_dict=True)
```

### Label count without a label map (5.15.0)

A configuration's `num_labels` can return `None` if `id2label` is unset. Handle that case before using it as an integer. [Config property, #47069](https://github.com/huggingface/transformers/pull/47069)

### Multimodal input embedding access (5.9.0)

`get_input_embeddings()` and `set_input_embeddings()` reach the text embeddings of multimodal wrappers that expose their text model as `language_model`. [^source-46]

### Nested config attributes (5.0.0)

For vision-language configs that moved to nested subconfigs, read text settings from `config.text_config`, as in `config.text_config.vocab_size`. Models without generation support no longer expose `model.config.generation_config`. [^source-47]

### Nested configuration initialization (2026-10-huggingface-transformers-release-notes)

In 5.20.0, `SubConfigSpec` centralizes sub-config initialization and collects defaults from dataclass fields. For affected custom composite configs, declare nested defaults in those fields. [^source-48]

### Per-layer configuration

**Per-layer model configuration (5.14.0).**

Supported model configurations can specify different settings for individual layers in the same model. [^source-49]

**Per-layer attention settings (5.15.0).**

The affected multimodal checkpoint family now expresses heterogeneous attention settings through `per_layer_config`. Read that field when inspecting attention settings for individual layers. [Configuration change, #47384](https://github.com/huggingface/transformers/pull/47384)

### Rotary configuration and YaRN

**Original context length for YaRN (4.51.0).**

YaRN accepts `original_max_position_embeddings` as an optional key in `rope_scaling`. Set it to the original context length when that differs from the extended context length.

**Rotary embedding parameters (5.0.0).**

Rotary settings now live under `config.rope_parameters`, as in `config.rope_parameters["rope_theta"]` and `config.rope_parameters["rope_type"]`. For configs with different rotary settings per layer type, select the layer type in that dictionary first. [^source-50]

**Rotary scaling in remote-code configurations (2026-10-huggingface-transformers-release-notes).**

Transformers 5.21.1 restores support for assigning `rope_scaling` during config initialization, including configurations loaded as remote code by vLLM. [^source-51]

### Speech checkpoints with an omitted normalization setting (5.9.0)

The affected speech encoder accepts checkpoint configs that omit `conv_pos_batch_norm`. [^source-52]

### State-space time-step configuration (5.1.0)

Time-step parameters that were hardcoded now live in `BambaConfig`, `FalconH1Config`, and `GraniteMoeHybridConfig`. [^source-53]

## Model imports, outputs, and extension points

### Annotation format rename (5.1.0)

Use `AnnotationFormat` in code that imported or referenced the removed `AnnotionFormat` spelling. [^source-54]

### Attention mask imports (2026-11-huggingface-transformers-release-notes)

In 5.24.0, `modeling_attn_mask_utils.py` was removed, so migrate callers of its mask helpers to `transformers.masking_utils`. The 5.24.1 patch restores the legacy module for remote-code compatibility. [^source-55] [^source-56]

### Custom modeling compatibility (5.13.0)

Standardized layer declarations, mask and cache construction, and hybrid attention expand support for export and full-graph compilation. Review custom modeling code that depends on those internals when upgrading. [^source-57]

### GPTNeoX and GPTBigCode compatibility (5.14.0)

GPTNeoX remaps the checkpoint language-model head from `embed_out` to `lm_head`. GPTBigCode declares `_supports_attention_backend = True`, enabling attention backend selection for the vLLM Transformers modeling backend. [^source-58]

### Input embedding keyword (5.2.0)

Use `inputs_embeds` wherever a call or override previously used the singular `input_embeds` keyword. [^source-59]

### Legacy linear layer types in custom models (github-releases)

Transformers 5.13.1 improves compatibility with custom model code that predates the new linear layer type names, including when `remap_legacy_layer_types` runs during model setup. [Legacy layer names, #47174](https://github.com/huggingface/transformers/pull/47174) [Layer type remapping, #47245](https://github.com/huggingface/transformers/pull/47245)

### Private multimodal processor helpers (5.15.0)

Several multimodal processors removed private helpers, including `_is_url` and `_build_image_tokens`. Replace direct imports of those helpers in downstream code. [^source-60]

### Removed attention features (5.0.0)

V5 removes head masking, head pruning, and the eager-only relative positional biases previously available in some encoders. [^source-61]

### Rotary offsets in model outputs (2026-11-huggingface-transformers-release-notes)

In 5.23.0, `ModelOutput` drops `rope_deltas`. Update callers that read that field from a model's return value. [^source-62]

### Router logits on mixture-of-experts outputs (2026-10-huggingface-transformers-release-notes)

In 5.19.0, every MoE model whose routers compute logits exposes them as `outputs.router_logits` when called with `output_router_logits=True`. The backbone returns `MoeModelOutputWithPast`, and the language-model head returns the corresponding MoE causal LM output. [^source-63]

### Shared modeling imports (2026-10-huggingface-transformers-release-notes)

Transformers 5.20.0 removes incidental re-exports of components from other model modules. Import affected components from the modules that define them. [^source-64]

### Shared multimodal model outputs (2026-11-huggingface-transformers-release-notes)

In 5.24.0, generative multimodal models return `MultimodalBaseModelOutputWithPast`, `MultimodalCausalLMOutputWithPast`, or their MoE variants from `forward()`. Update type checks to use the shared classes. [^source-65]

### String keys in custom auto-model mappings (github-releases)

In 5.13.1, `_LazyAutoMapping.register()` handles string keys used by custom integrations. [Registration fix, #47148](https://github.com/huggingface/transformers/pull/47148)

### Time-series auto-model import (4.53.0)

The time-series prediction auto class is now importable from the package root. [^source-66]

```python
from transformers import AutoModelForTimeSeriesPrediction
```

### Vision rotary embeddings (2026-09-huggingface-transformers-release-notes)

In 5.17.0, custom vision models with their own 2D or 3D RoPE grid interleaving need to migrate their frequency computation to the shared implementation in `modeling_rope_utils.py`. [^source-67]

### Vision-language MoE class names (5.3.0)

The affected vision-language MoE integration renamed its model and configuration classes to match vLLM and SGLang naming. Update direct imports and references to the renamed classes. [^source-68]

## Exporting, persisting, and loading exported models

### Encoder-decoder export to ExecuTorch (4.51.0)

`T5ForConditionalGeneration` supports ExecuTorch export of the encoder-decoder model.

### Native export API, persistence, fusions, and trust

**Native model exporters (5.13.0).**

`transformers.exporters` provides `DynamoExporter`, `OnnxExporter`, and `ExecutorchExporter`, which return an `ExportedProgram`, `ONNXProgram`, and `ExecutorchProgramManager`, respectively. Use `export(model, inputs, config=...)` for a forward pass or `export_for_generation()` to capture separate `prefill` and `decode` programs for a causal language model and additional components for multimodal models. Shapes are dynamic by default. [^source-69]

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from transformers.exporters import OnnxConfig, OnnxExporter

checkpoint = "./causal-lm"
model = AutoModelForCausalLM.from_pretrained(checkpoint).eval()
inputs = AutoTokenizer.from_pretrained(checkpoint)("Hello", return_tensors="pt")
programs = OnnxExporter().export_for_generation(model, inputs, config=OnnxConfig(dynamic=True))
prefill, decode = programs["prefill"], programs["decode"]
```

**Exported model persistence (2026-11-huggingface-transformers-release-notes).**

In 5.23.0, `export()` returns an `ExportedModel` with the original model's call keywords and output class, and its ONNX program is an `onnx_ir.Model`. Use `save_pretrained()` in place of the old ONNX and OpenVINO `output_path` settings, `push_to_hub()` to publish an export, and `register_backend()` to add a custom backend. [^source-70]

```python
from transformers.exporters import ExportedModel, OnnxConfig, OnnxExporter

exported = OnnxExporter().export(model, inputs, OnnxConfig(dynamic=True, ort_fusions="cpu"))
exported.save_pretrained(export_dir)
reloaded = ExportedModel.from_pretrained(export_dir, device="cpu")
outputs = reloaded(**inputs)
```

**ONNX Runtime export fusions (2026-11-huggingface-transformers-release-notes).**

Set `OnnxConfig(ort_fusions="cpu")` in 5.23.0 to emit runtime-specific fused operators during export. The setting also accepts `"cuda"`, `"webgpu"`, and `"dml"`. [^source-71]

**Export loading and trust (2026-11-huggingface-transformers-release-notes).**

In 5.24.0, loading pickled `.pt2` exports requires `trust_remote_code=True` because unpickling can execute code. Exported ONNX, OpenVINO, and ExecuTorch programs load without that flag. [^source-72]

### OpenVINO export (2026-09-huggingface-transformers-release-notes)

The native Transformers exporters add an OpenVINO target in 5.18.0. [^source-73]

### Precomputed embeddings in exportable decoders (4.56.0)

PyTorch-exportable decoders accept precomputed input embeddings. [^source-74]

### PyTorch export support (5.0.0)

Transformers has dropped TorchScript and `torch.fx` support. The supported paths use Dynamo and `torch.export`. [^source-75]

### Quantization during export (2026-10-huggingface-transformers-release-notes)

In 5.20.0, the Dynamo, ONNX, OpenVINO, and ExecuTorch exporters can quantize models during export. The unified API integrates PT2E, ONNX Runtime, and NNCF for static and dynamic quantization, INT8 or INT4 weight-only compression, and configurable calibration. [^source-76]

## Compilation settings and compatibility

### Compilation default (4.56.0)

Compilation now defaults to `fullgraph=False`, allowing graph breaks. Set `fullgraph=True` explicitly when whole-graph compilation is required. [^source-77]

### Compile backend on Neuron (5.14.0)

Transformers uses `"neuron"` as the default `torch.compile` backend on Neuron. [^source-78]

### Half-precision compilation for object detection (github-releases)

Object-detection models affected by the sine position embedding crash now work with `torch.compile` in half precision in 5.14.0. [Compilation fix, #47238](https://github.com/huggingface/transformers/pull/47238)

### Runtime compilation settings (4.51.0)

`ModernBertConfig` omits `reference_compile` when it is saved. Set this option for the environment where the model is loaded.

## Evidence locators

[^source-1]: Breaking change, #45723: `sources/transformers-5.8.0-release.md#breaking-changes`.
[^source-2]: Audio dependencies, #50610: `sources/2026-11-huggingface-transformers-release-notes.md#breaking-changes`.
[^source-3]: CLI compatibility, #47064: `sources/transformers-5.14.0-github-releases.md#bugfixes-and-improvements`.
[^source-4]: Backend removals, #42852: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-5]: Decoder deprecation, #50408: `sources/2026-11-huggingface-transformers-release-notes.md#breaking-changes`.
[^source-6]: Dependency changes, #46523 and #46442: `sources/transformers-5.13.0-github-releases.md#bugfixes-and-improvements`.
[^source-7]: Dependency bound, #49083: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-8]: Backend support, #45918: `sources/transformers-5.9.0-release.md#bugfixes-and-improvements`.
[^source-9]: Dependency lower bound, #46605: `sources/transformers-5.10.3-github-releases.md#patch-release-v5104`.
[^source-10]: Python requirement, #44009: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-11]: Release notes: `sources/transformers-5.10.3-github-releases.md#patch-release-v5104`.
[^source-12]: Runtime requirement: `sources/transformers-4.56.0-release.md#minimum-torch-version-is-now-22`.
[^source-13]: Runtime requirement, #41307: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-14]: Runtime change, #47609: `sources/transformers-5.15.0-github-releases.md#bugfixes-and-improvements`.
[^source-15]: Loading compatibility, #49652 and #49657: `sources/2026-10-huggingface-transformers-release-notes.md#some-real-patch-fixes`.
[^source-16]: Backend deprecation: `sources/transformers-4.53.0-release.md#notable-repository-maintenance--refactors`.
[^source-17]: Dependency change, #40383: `sources/transformers-4.57.0-release.md#bugfixes-and-improvements`.
[^source-18]: Tokenizer subclass changes: `sources/transformers-5.0.0-release.md#7-deprecated--modified-features`.
[^source-19]: Entity tokens, #48408: `sources/2026-10-huggingface-transformers-release-notes.md#breaking-changes-1`.
[^source-20]: Tokenizer support, #47507: `sources/transformers-5.15.0-github-releases.md#tokenization`.
[^source-21]: OCR checkpoint mapping, #45739: `sources/transformers-5.8.0-release.md#tokenization`.
[^source-22]: Conversion default, #44914: `sources/transformers-5.4.0-release.md#tokenization`.
[^source-23]: BPE cleanup, #44915: `sources/transformers-5.7.0-release.md#bugfixes-and-improvements`.
[^source-24]: Tokenizer compatibility, #44255: `sources/transformers-5.3.0-release.md`.
[^source-25]: Special tokens: `sources/transformers-5.0.0-release.md#7-deprecated--modified-features`.
[^source-26]: Backend selection: `sources/transformers-5.0.0-release.md#backend-architecture-changes-moving-away-from-the-slowfast-tokenizer-separation`.
[^source-27]: Custom tokenizers: `sources/transformers-5.0.0-release.md#defining-a-tokenizers-outside-of-the-existing-backends`.
[^source-28]: Class name resolution, #44443: `sources/transformers-5.4.0-release.md#tokenization`.
[^source-29]: Tokenizer class selection, #45680: `sources/transformers-5.7.0-release.md#tokenizers`.
[^source-30]: Decoding: `sources/transformers-5.0.0-release.md#2-simplified-decoding-api`.
[^source-31]: Encoding: `sources/transformers-5.0.0-release.md#3-unified-encoding-api`.
[^source-32]: Distilled checkpoint mapping, #45741: `sources/transformers-5.8.0-release.md#tokenization`.
[^source-33]: Tokenizer method changes: `sources/transformers-5.0.0-release.md#7-deprecated--modified-features`.
[^source-34]: Tokenizer resolution fix, #46667: `sources/transformers-5.12.1-github-releases.md#patch-release-v5121`.
[^source-35]: Tokenizer selection, #43791: `sources/transformers-5.2.0-release.md#breaking-changes`.
[^source-36]: Tokenizer files: `sources/transformers-5.0.0-release.md#5-removed-legacy-configuration-file-saving`.
[^source-37]: Tokenizer constructors: `sources/transformers-5.0.0-release.md#1-direct-tokenizer-initialization-with-vocab-and-merges`.
[^source-38]: Attention-only configuration, #45514: `sources/transformers-5.7.0-release.md#attention`.
[^source-39]: Config unwrapping, #45770: `sources/transformers-5.8.0-release.md#bugfixes-and-improvements`.
[^source-40]: Backbone loading, #43323: `sources/transformers-5.1.0-release.md#breaking-changes`.
[^source-41]: Config migration, #43505: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-42]: Configuration changes: `sources/transformers-5.0.0-release.md#configuration`.
[^source-43]: Type override, #45058 and config precedence, #45094: `sources/transformers-5.5.0-release.md#bugfixes-and-improvements`.
[^source-44]: Configuration field, #43379: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-45]: Config migration: `sources/transformers-5.4.0-release.md#breaking-changes`.
[^source-46]: Embedding access, #46029: `sources/transformers-5.9.0-release.md#bugfixes-and-improvements`.
[^source-47]: Configuration access: `sources/transformers-5.0.0-release.md#configuration`.
[^source-48]: Sub-config initialization, #48282: `sources/2026-10-huggingface-transformers-release-notes.md#breaking-changes-1`.
[^source-49]: Heterogeneous configuration, #45333: `sources/transformers-5.14.0-github-releases.md#bugfixes-and-improvements`.
[^source-50]: Rotary configuration: `sources/transformers-5.0.0-release.md#configuration`.
[^source-51]: Config setter, #50080: `sources/2026-10-huggingface-transformers-release-notes.md#patch-release-v5211-1`.
[^source-52]: Checkpoint compatibility, #45921: `sources/transformers-5.9.0-release.md#bugfixes-and-improvements`.
[^source-53]: Configurable time steps, #43461: `sources/transformers-5.1.0-release.md#bugfixes-and-improvements`.
[^source-54]: Removed alias, #42983: `sources/transformers-5.1.0-release.md#breaking-changes`.
[^source-55]: Mask API migration, #50728: `sources/2026-11-huggingface-transformers-release-notes.md#multimodal-outputs`.
[^source-56]: Legacy module restoration, #51124: `sources/2026-11-huggingface-transformers-release-notes.md#vllm-related`.
[^source-57]: Modeling changes, #46738: `sources/transformers-5.13.0-github-releases.md#breaking-changes`.
[^source-58]: Compatibility change, #47198: `sources/transformers-5.14.0-github-releases.md#release-v5140`.
[^source-59]: Keyword change, #43916: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-60]: Breaking change, #46556: `sources/transformers-5.15.0-github-releases.md#breaking-changes`.
[^source-61]: Attention removals: `sources/transformers-5.0.0-release.md#attention-related-features`.
[^source-62]: Output removal, #50153: `sources/2026-11-huggingface-transformers-release-notes.md#breaking-changes`.
[^source-63]: Router outputs, #48920: `sources/2026-10-huggingface-transformers-release-notes.md#breaking-changes`.
[^source-64]: Import migration, #49473: `sources/2026-10-huggingface-transformers-release-notes.md#breaking-changes-1`.
[^source-65]: Shared output types, #50379: `sources/2026-11-huggingface-transformers-release-notes.md#multimodal-outputs`.
[^source-66]: Import change: `sources/transformers-4.53.0-release.md#bugfixes-and-improvements`.
[^source-67]: Migration, #48105: `sources/2026-09-huggingface-transformers-release-notes.md#breaking-changes`.
[^source-68]: Naming changes, #44299: `sources/transformers-5.3.0-release.md#breaking-changes`.
[^source-69]: Exporter API: `sources/transformers-5.13.0-github-releases.md#hfexporters-native-unified-export-for-pytorch--onnx--executorch`.
[^source-70]: Export API, #50029 and #50032: `sources/2026-11-huggingface-transformers-release-notes.md#exporters-export-share-and-run-any-model-on-its-backend-50029-50032-50309-50311`.
[^source-71]: Runtime fusions, #50309: `sources/2026-11-huggingface-transformers-release-notes.md#exporters-export-share-and-run-any-model-on-its-backend-50029-50032-50309-50311`.
[^source-72]: Export loading, #50813 and #50886: `sources/2026-11-huggingface-transformers-release-notes.md#exporters`.
[^source-73]: Exporter, #47003: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-74]: Decoder export, #39836: `sources/transformers-4.56.0-release.md#bugfixes-and-improvements`.
[^source-75]: PyTorch API changes: `sources/transformers-5.0.0-release.md#updates-to-supported-torch-apis`.
[^source-76]: Export quantization: `sources/2026-10-huggingface-transformers-release-notes.md#exporters`.
[^source-77]: Compilation default: `sources/transformers-4.56.0-release.md#default-compilation-with-fullgraphfalse`.
[^source-78]: Backend default, #47035: `sources/transformers-5.14.0-github-releases.md#bugfixes-and-improvements`.
