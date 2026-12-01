# Training and distributed execution

Use the attribution beside each item to distinguish release-specific behavior.
Evidence notes retain the original source locators; those documents are not bundled here.

## Tensor, pipeline, and expert parallelism

### Adapter loading with tensor parallelism (5.6.0)

Adapters can now load into models sharded with tensor parallelism. [^source-1]

### CPU tensor parallelism (4.51.0)

Tensor parallel execution is available on CPU for models that support tensor parallelism.

### Decoder-only tensor parallelism (5.3.0)

The tensor-parallel all-reduce behavior changed for both dense and mixture-of-experts decoder-only models. Update custom tensor-parallel configurations and checkpoint conversion mappings for the corrected behavior. [^source-2]

### Expert parallel training (4.54.0)

Set `enable_expert_parallel=True` in `distributed_config` to distribute the experts of the supported mixture-of-experts architecture across devices during training. [^source-3]

### Expert parallelism without tensor sharding (2026-11-huggingface-transformers-release-notes)

In 5.24.1, `tp_plan={}` is accepted when enabling expert parallelism on its own. [^source-4]

### Expert-parallel dispatch plans (2026-11-huggingface-transformers-release-notes)

In 5.23.0, migrate `ep_router` plans to `ep_dispatch_experts`, which also handles the affected MXFP4 experts. The new `ep_implementation` setting offers all-reduce for inference and all-to-all for training, with `deepgemm_megamoe` available for compatible experts. [^source-5] [^source-6]

### Expert-parallel routing and FP8 scales (5.13.0)

The router contract changed across affected mixture-of-experts models, and FP8 handling now honors the configured scale format. Review custom expert-parallel configurations and FP8 conversion mappings when upgrading. [^source-7]

### Expert-parallel token dispatch (2026-10-huggingface-transformers-release-notes)

In 5.19.0, the `ep_dispatch_experts` plan rule enables token dispatch with independent expert- and tensor-parallel sizes, and `Trainer` supports expert parallelism. In 5.20.0, `enable_expert_parallel` applies only the expert-parallel plan. [^source-8] [^source-9]

### Parallel execution of multimodal experts (5.6.0)

The built-in tensor-parallel plan now covers the expert layers of the 26B multimodal mixture-of-experts architecture. The instruction-tuned checkpoint with 4B active parameters also supports expert parallelism. [^source-10] [^source-11]

### PEFT adapters with DTensor (2026-09-huggingface-transformers-release-notes)

In 5.18.0, PEFT integrates with DTensor-based tensor parallelism. `AutoModel.from_pretrained()` also restores adapter weights saved through `modules_to_save`. [^source-12]

### Pipeline and tensor parallelism together (2026-09-huggingface-transformers-release-notes)

Inference can combine pipeline parallelism and tensor parallelism on a shared device mesh in 5.18.0. [^source-13]

### Pipeline-parallel generation (5.16.0)

The pipeline-parallel inference engine integrates with `generate()` and supports checkpoints with either tied or untied embeddings. [Inference engine, #47289](https://github.com/huggingface/transformers/pull/47289)

### Tensor parallelism for multimodal conditional generation (5.5.0)

The hybrid vision-language mixture-of-experts conditional generator now has a built-in tensor-parallel plan. [^source-14]

### Tensor parallelism moves to DTensor (5.16.0)

Tensor-parallel inference and training use PyTorch's DTensor backend. The legacy `tp_plan` argument to `from_pretrained()` enters a deprecation cycle, and both release notes list the same compatibility restoration. [Backend change, #47579](https://github.com/huggingface/transformers/pull/47579) [^source-15] [^source-16]

### Tensor parallelism with quantized checkpoints (4.52.1)

Distributed inference with tensor parallelism supports `compressed-tensors`, FP8, and FBGEMM FP8 quantization in this release.

### Tensor-parallel layer dimensions (5.4.0)

Tensor-parallel sharding updates parent module attributes such as `in_features` and `out_features`. Adapter integrations that inspect those attributes now see the sharded dimensions. [^source-17]

### Tensor-parallel training (4.50.0)

Accelerate now supports tensor-parallel training for Transformers models.

## Sharding, distributed initialization, and checkpoints

### Distributed process-group initialization (2026-11-huggingface-transformers-release-notes)

In 5.22.2, Transformers supplies `device_id` only when initializing an NCCL process group. [^source-18]

### Distributed training results (5.6.0)

Expert-parallel execution corrects cases that could silently produce wrong results or NaN loss. FSDP also corrects cases that yielded NaN weights on ranks other than rank 0. [^source-19]

### FSDP and tensor-parallel checkpoint portability (2026-10-huggingface-transformers-release-notes)

In 5.20.0, model and optimizer checkpoints from combined FSDP and tensor-parallel training can be saved and loaded across different parallel configurations. [^source-20]

### FSDP plans and checkpoints (5.15.0)

Transformers supplies FSDP plans for 94 `ForCausalLM` classes and supports saving and loading distributed FSDP checkpoints. [^source-21]

### Fully sharded training with expert parallelism (2026-09-huggingface-transformers-release-notes)

In 5.18.0, FSDP2 and expert parallelism can run together on a two-dimensional device mesh with dimensions named `fsdp` and `tp`. [^source-22]

### Hybrid sharding with expert parallelism (2026-11-huggingface-transformers-release-notes)

In 5.23.0, set `dp_replicate_size` on `DistributedConfig` to configure the data-parallel replication dimension for hybrid sharded data parallelism. This configuration can be combined with expert parallelism. [^source-23]

### Native FSDP2 (5.14.0)

Transformers adds a native FSDP2 module for fully sharded training. [^source-24]

### Registered buffers in ZeRO-3 loading (5.6.0)

`from_pretrained()` now restores registered buffers when loading under ZeRO-3. [^source-25]

### Static-graph distributed training (5.6.0)

Set `TrainingArguments(output_dir="out", ddp_static_graph=True)` to enable DistributedDataParallel static-graph mode for training with a fixed graph. [^source-26]

## Loss normalization, labels, and evaluation

### Context parallelism during evaluation (5.16.0)

Evaluation now applies the configured context parallelism. [Evaluation support, #48167](https://github.com/huggingface/transformers/pull/48167)

### Encoder–decoder training loss (5.15.0)

Trainer now aligns encoder–decoder losses with their targets and counts the corresponding target tokens for loss normalization. [Loss alignment and counting, #46903](https://github.com/huggingface/transformers/pull/46903)

### Evaluation out-of-memory with automatic batch sizing (2026-09-huggingface-transformers-release-notes)

In 5.18.0, evaluation raises on an out-of-memory error when `auto_find_batch_size=True`. Set an evaluation batch size that fits the available memory. [^source-27]

### Label smoothing with gradient accumulation (5.15.0)

When label smoothing and gradient accumulation are enabled together, Trainer now avoids inflating gradients. [Gradient scaling, #47261](https://github.com/huggingface/transformers/pull/47261)

### Loss scaling for partial accumulation windows (4.55.0)

When a gradient accumulation window contains fewer batches than `gradient_accumulation_steps`, Trainer scales the loss using the actual size of that window. [^source-28]

### Loss scaling in custom Trainer implementations (2026-10-huggingface-transformers-release-notes)

In 5.19.0, use `Trainer.loss_is_scaled_for_ga` to declare whether a custom `compute_loss()` already scales its loss for gradient accumulation. [^source-29]

### Pre-shifted decoder-only training labels (2026-09-huggingface-transformers-release-notes)

Decoder-only text and vision-language losses honor an explicit `shift_labels` tensor in 5.17.0, so custom training code can supply labels it has already aligned with the logits. [^source-30]

### Sequence-parallel evaluation (5.2.0)

`Trainer` can evaluate with sequence parallelism enabled. It uses the DeepSpeed sequence-parallel process group when Accelerate supplies no device mesh. [^source-31]

### Sequence-parallel loss with DeepSpeed (5.14.0)

DeepSpeed sequence-parallel training now aggregates loss correctly across sequence shards. [^source-32]

### Special token IDs during training (4.56.0)

Trainer updates the model configuration's special token IDs to match the tokenizer at training time. [^source-33]

### Token averaging across devices (4.54.0)

`TrainingArguments.average_tokens_across_devices` now defaults to `True`, so loss normalization uses token counts across devices. Set `average_tokens_across_devices=False` to keep per-device normalization. [^source-34]

## Collators, optimizers, callbacks, and training backends

### Liger Kernel during hyperparameter search (5.3.0)

Trainer enables Liger Kernel during hyperparameter search when it is configured for training. [^source-35]

### Packed position IDs (5.15.0)

Use `DataCollatorWithFlattening(position_ids_start=2)` when the model expects each packed sequence's position IDs to begin at 2. [Collator option, #47525](https://github.com/huggingface/transformers/pull/47525)

### Resuming SwanLab runs (5.2.0)

The SwanLab integration accepts a run ID and resume settings and forwards them when initializing the run. [^source-36]

### Seeded whole-word masking (4.51.0)

Pass `seed=` to `DataCollatorForWholeWordMask` to reproduce its random mask sequence across runs.

### StableAdamW optimizer (4.54.0)

StableAdamW is now available as a training optimizer. [^source-37]

### TF32 on MUSA (4.57.0)

The TF32 flag now applies to the MUSA backend. [^source-38]

### Trackio callback configuration (5.2.0)

`TrackioCallback` drops GPU tracking and environment-variable configuration. [^source-39]

### Trackio callback dependency (4.55.0)

`TrackioCallback` can run in environments without `pynvml`. [^source-40]

### Trainer optimizer arguments (5.3.0)

Trainer now forwards `optim_args` to SGD, Adagrad, and RMSprop. [^source-41]

## Gradient checkpointing, memory, and model-specific training

### Adapter training on FP8 weights (2026-10-huggingface-transformers-release-notes)

In 5.22.0, PEFT can train adapters such as LoRA on FP8-quantized base weights. Both dense and grouped expert FP8 matrix multiplications support backward passes. [^source-42]

### Auxiliary detection losses with denoising disabled (5.7.0)

The affected object detector can train with denoising disabled and auxiliary decoder losses enabled at the same time. [^source-43]

### Gradient checkpointing at layer intervals (5.16.0)

Use `every_n_layers` to checkpoint selected layers at an interval. [Checkpointing option, #48200](https://github.com/huggingface/transformers/pull/48200)

### Gradient checkpointing for hybrid state-space training (5.7.0)

The affected hybrid state-space language model supports gradient checkpointing. Enable it with `gradient_checkpointing=True` in `TrainingArguments`. [^source-44]

### Gradient checkpointing offload (2026-09-huggingface-transformers-release-notes)

Enable offloading of activations saved by gradient checkpointing with the `offload` option in 5.17.0. [^source-45]

```python
model.gradient_checkpointing_enable(offload=True)
```

### MPS graph cache clearing in Trainer (5.14.0)

`torch_empty_cache_steps` also clears the MPS graph cache, which can grow when batch lengths vary. [^source-46]

```python
from transformers import TrainingArguments

args = TrainingArguments(output_dir="out", torch_empty_cache_steps=100)
```

### Text-only training for multimodal checkpoints (5.6.0)

The multimodal family introduced in 5.5 can train on samples that contain text alone. [^source-47]

## Evidence locators

[^source-1]: Adapter loading, #45155: `sources/transformers-5.6.0-release.md#parallelization`.
[^source-2]: Tensor parallelism, #43722: `sources/transformers-5.3.0-release.md#breaking-changes`.
[^source-3]: Supported architecture: `sources/transformers-4.54.0-release.md#parallelisation`.
[^source-4]: Expert-only parallelism, #50996: `sources/2026-11-huggingface-transformers-release-notes.md#distributed`.
[^source-5]: Plan migration, #49615, #49613 and #49606: `sources/2026-11-huggingface-transformers-release-notes.md#breaking-changes`.
[^source-6]: Collectives, #49429: `sources/2026-11-huggingface-transformers-release-notes.md#parallelization`.
[^source-7]: Router and scale changes, #46818: `sources/transformers-5.13.0-github-releases.md#breaking-changes`.
[^source-8]: Dispatch and Trainer, #48865 and #48873: `sources/2026-10-huggingface-transformers-release-notes.md#parallelization`.
[^source-9]: Plan application, #49633: `sources/2026-10-huggingface-transformers-release-notes.md#parallelization-1`.
[^source-10]: Tensor-parallel plan, #45219: `sources/transformers-5.6.0-release.md#parallelization`.
[^source-11]: Expert parallelism, #45279: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-12]: Adapter integration, #48485 and #48595: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-13]: Inference mesh, #48155: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-14]: Tensor-parallel plan, #45124: `sources/transformers-5.5.0-release.md#bugfixes-and-improvements`.
[^source-15]: 5.16.0 compatibility notes: `sources/transformers-5.16.0-github-releases.md#parallelization`.
[^source-16]: 5.16.1 compatibility notes: `sources/transformers-5.16.1-github-releases.md#small-patch-fixes`.
[^source-17]: Module attributes, #44421: `sources/transformers-5.4.0-release.md#parallelization`.
[^source-18]: Distributed initialization, #50281: `sources/2026-11-huggingface-transformers-release-notes.md#patch-release-v5222-1`.
[^source-19]: Expert parallelism, #45473 and FSDP, #45050: `sources/transformers-5.6.0-release.md#parallelization`.
[^source-20]: Distributed checkpoints, #49256 and #48802: `sources/2026-10-huggingface-transformers-release-notes.md#parallelization-1`.
[^source-21]: Model plans and checkpoint support, #47165 and #47357: `sources/transformers-5.15.0-github-releases.md#parallelization`.
[^source-22]: Training mesh, #48516: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-23]: Hybrid sharding, #50285 and #50293: `sources/2026-11-huggingface-transformers-release-notes.md#bugfixes-and-improvements`.
[^source-24]: FSDP2 integration, #46707: `sources/transformers-5.14.0-github-releases.md#bugfixes-and-improvements`.
[^source-25]: Buffer loading, #45402: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-26]: Trainer option, #45519: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
[^source-27]: Trainer evaluation, #49198: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements-1`.
[^source-28]: Trainer change, #39659: `sources/transformers-4.55.0-release.md#bugfixes-and-improvements`.
[^source-29]: Loss scaling, #49240: `sources/2026-10-huggingface-transformers-release-notes.md#bugfixes-and-improvements`.
[^source-30]: Loss alignment, #48493: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements`.
[^source-31]: Evaluation, #43517 and process group, #43799: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-32]: Loss aggregation, #47073: `sources/transformers-5.14.0-github-releases.md#bugfixes-and-improvements`.
[^source-33]: Token alignment, #38441: `sources/transformers-4.56.0-release.md#bugfixes-and-improvements`.
[^source-34]: Training default: `sources/transformers-4.54.0-release.md#breaking-changes`.
[^source-35]: Kernel behavior, #44329: `sources/transformers-5.3.0-release.md#kernels`.
[^source-36]: Resume support, #43719 and #43848: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-37]: Optimizer addition: `sources/transformers-4.54.0-release.md#bugfixes-and-improvements`.
[^source-38]: Backend support, #33187: `sources/transformers-4.57.0-release.md#bugfixes-and-improvements`.
[^source-39]: Callback changes, #43371: `sources/transformers-5.2.0-release.md#bugfixes-and-improvements`.
[^source-40]: Optional dependency change, #39851: `sources/transformers-4.55.0-release.md#bugfixes-and-improvements`.
[^source-41]: Optimizer arguments, #44203: `sources/transformers-5.3.0-release.md#bugfixes-and-improvements`.
[^source-42]: FP8 adapter training, #50031 and #50117: `sources/2026-10-huggingface-transformers-release-notes.md#quantization`.
[^source-43]: Auxiliary losses, #45601: `sources/transformers-5.7.0-release.md#bugfixes-and-improvements`.
[^source-44]: Checkpointing support, #45625: `sources/transformers-5.7.0-release.md#bugfixes-and-improvements`.
[^source-45]: Checkpointing, #48444 and #48590: `sources/2026-09-huggingface-transformers-release-notes.md#bugfixes-and-improvements`.
[^source-46]: Cache clearing, #45818: `sources/transformers-5.14.0-github-releases.md#cache`.
[^source-47]: Text-only training, #45454: `sources/transformers-5.6.0-release.md#bugfixes-and-improvements`.
