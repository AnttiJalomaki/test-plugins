# Migration and runtime

Guidance is grouped by task. Item attributions identify the release context;
merged entries retain distinct behavior for the versions stated.

## Installation and dependency compatibility

### Agents package removal

*4.52.1.*

`transformers.agents` has been removed. Migrate agent code to `smolagents`.

### Apex integration removal

*5.8.0.*

Transformers removed its Apex integration, including Apex-backed RMSNorm. Migrate Apex mixed precision and fused operations to native PyTorch equivalents.

### Audio installation extra

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, the `transformers[audio]` extra installs `torchaudio`, `soundfile`, and `soxr`. Install `librosa` or `phonemizer` explicitly if your workflow imports them.

### CPU and XPU integrations

*5.1.0.*

Transformers removes its IPEX and CCL integrations for CPU and XPU.

### CTC language-model decoding

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, `Wav2Vec2ProcessorWithLM` and decoding through `pyctcdecode` and `kenlm` are deprecated.

### Dependency versions

*5.13.0.*

The release bumps the `safetensors` dependency to `0.8.0` and requires `peft` 0.19.1 or newer for adapter integration.

### Hub client version constraint

*2026-09-huggingface-transformers-release-notes.*

Transformers 5.18.0 raises the upper bound on the Hub client dependency to `huggingface_hub<3.0`.

### Initial TPU backend support

*5.9.0.*

Transformers adds initial support for the `torch_tpu` backend.

### Minimum PEFT version

*5.10.3.*

The patch corrects the minimum `peft` version required for adapter support.

### Minimum Python version

*5.2.0.*

Transformers now requires Python 3.10 or later.

### Model-specific release tags

*4.50.0.*

Since 4.49.0, model-specific releases have been published as Git tags such as `v4.49.0-<model>`. Install from the Transformers Git repository with the release tag. The tag can move as fixes land, so use a commit hash when the install needs to be reproducible.

```sh
python -m pip install "git+${transformers_git_url}@${release_tag}"
```

### PyPI version for the patch

*5.10.3.*

Git tag `v5.10.3` was published to PyPI as `transformers==5.10.4`. PyPI skipped `5.10.3`.

```sh
python -m pip install "transformers==5.10.4"
```

### PyTorch requirements and loading compatibility

*2026-10-huggingface-transformers-release-notes; release section: `some-real-patch-fixes`.*

Transformers 5.20.1 restores model loading on PyTorch 2.6 and 2.7. Distributed checkpointing requires PyTorch 2.8 or newer.

*5.15.0.*

Transformers drops PyTorch 2.4 support. Upgrade to PyTorch 2.5 or later before upgrading Transformers.

*5.1.0.*

Transformers now requires PyTorch 2.4 or newer.

*4.56.0; release section: `minimum-torch-version-is-now-22`.*

Transformers now requires PyTorch 2.2 or newer.

### Research examples relocation

*4.50.0.*

The research examples have moved out of the Transformers checkout into the `transformers-research-projects` repository.

### TensorFlow and JAX backend deprecation

*4.53.0; release section: `notable-repository-maintenance--refactors`.*

The TensorFlow and JAX backends are deprecated.

### TF32 on MUSA

*4.57.0.*

The TF32 flag now applies to the MUSA backend.

### Tokenizers dependency compatibility

*5.16.0.*

Transformers can be installed with `tokenizers==0.23.1`. [Dependency constraint, #46381](https://github.com/huggingface/transformers/pull/46381)

## Configuration construction and model internals

### Auto-model construction from composite configs

*5.8.0.*

Pass the composite config to `from_config()` when a task-specific auto class maps to its text submodel. The factory unwraps `text_config` to construct that model.

```python
from transformers import AutoConfig, AutoModelForCausalLM

config = AutoConfig.from_pretrained(checkpoint)
model = AutoModelForCausalLM.from_config(config)
```

### Backbone configuration

*5.1.0.*

Configure composite-model backbones through `config.backbone_config`. The model constructs the backbone from that config and loads pretrained backbone weights only when they are present in the model checkpoint.

### Backbone feature indices

*5.1.0.*

Use `out_indices` in `BeitConfig` to select backbone feature outputs. Loading a legacy `segmentation_indices` setting migrates it to `out_indices`.

### Backbone feature selection on reload

*5.2.0.*

`TimmBackbone` preserves the configured `out_features` across save and load.

### Config construction and loading

*5.0.0.*

Use the regular constructor for composite configs, whose `from_xxx_config()` helpers have been removed. Load configs from a local path or Hub repository, as direct config-file URLs are no longer supported.

### Config dataclasses and nested defaults

*2026-10-huggingface-transformers-release-notes.*

In 5.20.0, `SubConfigSpec` centralizes sub-config initialization and collects defaults from dataclass fields. For affected custom composite configs, declare nested defaults in those fields.

*5.4.0.*

`PreTrainedConfig` and model-specific config classes now use dataclasses. Use keyword arguments for all config constructor parameters.

```python
from transformers import PreTrainedConfig

config = PreTrainedConfig(return_dict=True)
```

### Configuration class selection

*5.5.0.*

Pass `model_type` to `AutoConfig.from_pretrained()` to override the type recorded in the checkpoint. A registered config takes precedence over repository-provided config code.

```python
from transformers import AutoConfig

config = AutoConfig.from_pretrained(checkpoint, model_type=registered_model_type)
```

### Custom modeling compatibility

*5.13.0.*

Standardized layer declarations, mask and cache construction, and hybrid attention expand support for export and full-graph compilation. Review custom modeling code that depends on those internals when upgrading.

### Embedding weight tying for the tiled vision-language model

*5.1.0.*

The tiled vision-language configuration now exposes `tie_word_embeddings`.

### Input embedding keyword

*5.2.0.*

Use `inputs_embeds` wherever a call or override previously used the singular `input_embeds` keyword.

### Label count without a label map

*5.15.0.*

A configuration's `num_labels` can return `None` if `id2label` is unset. Handle that case before using it as an integer. [Config property, #47069](https://github.com/huggingface/transformers/pull/47069)

### Legacy linear layer types in custom models

*github-releases.*

Transformers 5.13.1 improves compatibility with custom model code that predates the new linear layer type names, including when `remap_legacy_layer_types` runs during model setup. [Legacy layer names, #47174](https://github.com/huggingface/transformers/pull/47174) [Layer type remapping, #47245](https://github.com/huggingface/transformers/pull/47245)

### Multimodal input embedding access

*5.9.0.*

`get_input_embeddings()` and `set_input_embeddings()` reach the text embeddings of multimodal wrappers that expose their text model as `language_model`.

### Nested config attributes

*5.0.0.*

For vision-language configs that moved to nested subconfigs, read text settings from `config.text_config`, as in `config.text_config.vocab_size`. Models without generation support no longer expose `model.config.generation_config`.

### Per-layer attention settings

*5.15.0.*

The affected multimodal checkpoint family now expresses heterogeneous attention settings through `per_layer_config`. Read that field when inspecting attention settings for individual layers. [Configuration change, #47384](https://github.com/huggingface/transformers/pull/47384)

### Per-layer model configuration

*5.14.0.*

Supported model configurations can specify different settings for individual layers in the same model.

### Removed attention features

*5.0.0; release section: `attention-related-features`.*

V5 removes head masking, head pruning, and the eager-only relative positional biases previously available in some encoders.

### Runtime compilation settings

*4.51.0.*

`ModernBertConfig` omits `reference_compile` when it is saved. Set this option for the environment where the model is loaded.

### Shared modeling imports

*2026-10-huggingface-transformers-release-notes.*

Transformers 5.20.0 removes incidental re-exports of components from other model modules. Import affected components from the modules that define them.

### Speech checkpoints with an omitted normalization setting

*5.9.0.*

The affected speech encoder accepts checkpoint configs that omit `conv_pos_batch_norm`.

### Standalone attention and expert modules

*5.1.0.*

Custom models can use supported attention and expert components as standalone modules.

### State-space time-step configuration

*5.1.0.*

Time-step parameters that were hardcoded now live in `BambaConfig`, `FalconH1Config`, and `GraniteMoeHybridConfig`.

### String keys in custom auto-model mappings

*github-releases.*

In 5.13.1, `_LazyAutoMapping.register()` handles string keys used by custom integrations. [Registration fix, #47148](https://github.com/huggingface/transformers/pull/47148)

### Vision-language MoE class names

*5.3.0.*

The affected vision-language MoE integration renamed its model and configuration classes to match vLLM and SGLang naming. Update direct imports and references to the renamed classes.

## Model output contracts

### Rotary offsets in model outputs

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, `ModelOutput` drops `rope_deltas`. Update callers that read that field from a model's return value.

### Router logits on mixture-of-experts outputs

*2026-10-huggingface-transformers-release-notes.*

In 5.19.0, every MoE model whose routers compute logits exposes them as `outputs.router_logits` when called with `output_router_logits=True`. The backbone returns `MoeModelOutputWithPast`, and the language-model head returns the corresponding MoE causal LM output.

### Shared multimodal model outputs

*2026-11-huggingface-transformers-release-notes.*

In 5.24.0, generative multimodal models return `MultimodalBaseModelOutputWithPast`, `MultimodalCausalLMOutputWithPast`, or their MoE variants from `forward()`. Update type checks to use the shared classes.

## Compilation and export

### Compilation default

*4.56.0; release section: `default-compilation-with-fullgraphfalse`.*

Compilation now defaults to `fullgraph=False`, allowing graph breaks. Set `fullgraph=True` explicitly when whole-graph compilation is required.

### Compile backend on Neuron

*5.14.0.*

Transformers uses `"neuron"` as the default `torch.compile` backend on Neuron.

### Encoder-decoder export to ExecuTorch

*4.51.0.*

`T5ForConditionalGeneration` supports ExecuTorch export of the encoder-decoder model.

### Export APIs, targets, persistence, and loading

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, `export()` returns an `ExportedModel` with the original model's call keywords and output class, and its ONNX program is an `onnx_ir.Model`. Use `save_pretrained()` in place of the old ONNX and OpenVINO `output_path` settings, `push_to_hub()` to publish an export, and `register_backend()` to add a custom backend.

```python
from transformers.exporters import ExportedModel, OnnxConfig, OnnxExporter

exported = OnnxExporter().export(model, inputs, OnnxConfig(dynamic=True, ort_fusions="cpu"))
exported.save_pretrained(export_dir)
reloaded = ExportedModel.from_pretrained(export_dir, device="cpu")
outputs = reloaded(**inputs)
```

*2026-11-huggingface-transformers-release-notes.*

Set `OnnxConfig(ort_fusions="cpu")` in 5.23.0 to emit runtime-specific fused operators during export. The setting also accepts `"cuda"`, `"webgpu"`, and `"dml"`.

*2026-11-huggingface-transformers-release-notes.*

In 5.24.0, loading pickled `.pt2` exports requires `trust_remote_code=True` because unpickling can execute code. Exported ONNX, OpenVINO, and ExecuTorch programs load without that flag.

*2026-10-huggingface-transformers-release-notes.*

In 5.20.0, the Dynamo, ONNX, OpenVINO, and ExecuTorch exporters can quantize models during export. The unified API integrates PT2E, ONNX Runtime, and NNCF for static and dynamic quantization, INT8 or INT4 weight-only compression, and configurable calibration.

*2026-09-huggingface-transformers-release-notes.*

The native Transformers exporters add an OpenVINO target in 5.18.0.

*5.13.0; release section: `hfexporters-native-unified-export-for-pytorch--onnx--executorch`.*

`transformers.exporters` provides `DynamoExporter`, `OnnxExporter`, and `ExecutorchExporter`, which return an `ExportedProgram`, `ONNXProgram`, and `ExecutorchProgramManager`, respectively. Use `export(model, inputs, config=...)` for a forward pass or `export_for_generation()` to capture separate `prefill` and `decode` programs for a causal language model and additional components for multimodal models. Shapes are dynamic by default.

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from transformers.exporters import OnnxConfig, OnnxExporter

checkpoint = "./causal-lm"
model = AutoModelForCausalLM.from_pretrained(checkpoint).eval()
inputs = AutoTokenizer.from_pretrained(checkpoint)("Hello", return_tensors="pt")
programs = OnnxExporter().export_for_generation(model, inputs, config=OnnxConfig(dynamic=True))
prefill, decode = programs["prefill"], programs["decode"]
```

### Half-precision compilation for object detection

*github-releases.*

Object-detection models affected by the sine position embedding crash now work with `torch.compile` in half precision in 5.14.0. [Compilation fix, #47238](https://github.com/huggingface/transformers/pull/47238)

### Precomputed embeddings in exportable decoders

*4.56.0.*

PyTorch-exportable decoders accept precomputed input embeddings.

### PyTorch export support

*5.0.0; release section: `updates-to-supported-torch-apis`.*

Transformers has dropped TorchScript and `torch.fx` support. The supported paths use Dynamo and `torch.export`.

## Custom code and cached files

### Custom modules from read-only sources

*5.8.0.*

Transformers keeps cached copies of custom modules writable when the source files are read-only.

### Read-only cache refresh

*5.15.0.*

`cached_files()` no longer silently returns stale files when a refresh encounters a read-only filesystem. [Cache behavior, #47852](https://github.com/huggingface/transformers/pull/47852)
