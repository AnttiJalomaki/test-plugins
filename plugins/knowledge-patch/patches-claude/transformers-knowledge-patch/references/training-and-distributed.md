# Training and distributed execution

Guidance is grouped by task. Item attributions identify the release context;
merged entries retain distinct behavior for the versions stated.

## Tensor, expert, and pipeline parallelism

### Adapter loading with tensor parallelism

*5.6.0.*

Adapters can now load into models sharded with tensor parallelism.

### CPU tensor parallelism

*4.51.0.*

Tensor parallel execution is available on CPU for models that support tensor parallelism.

### Decoder-only tensor parallelism

*5.3.0.*

The tensor-parallel all-reduce behavior changed for both dense and mixture-of-experts decoder-only models. Update custom tensor-parallel configurations and checkpoint conversion mappings for the corrected behavior.

### Distributed process-group initialization

*2026-11-huggingface-transformers-release-notes.*

In 5.22.2, Transformers supplies `device_id` only when initializing an NCCL process group.

### Distributed training results

*5.6.0.*

Expert-parallel execution corrects cases that could silently produce wrong results or NaN loss. FSDP also corrects cases that yielded NaN weights on ranks other than rank 0.

### Expert parallel training

*4.54.0.*

Set `enable_expert_parallel=True` in `distributed_config` to distribute the experts of the supported mixture-of-experts architecture across devices during training.

### Expert parallelism without tensor sharding

*2026-11-huggingface-transformers-release-notes.*

In 5.24.1, `tp_plan={}` is accepted when enabling expert parallelism on its own.

### Expert-parallel dispatch plans

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, migrate `ep_router` plans to `ep_dispatch_experts`, which also handles the affected MXFP4 experts. The new `ep_implementation` setting offers all-reduce for inference and all-to-all for training, with `deepgemm_megamoe` available for compatible experts.

### Expert-parallel routing and FP8 scales

*5.13.0.*

The router contract changed across affected mixture-of-experts models, and FP8 handling now honors the configured scale format. Review custom expert-parallel configurations and FP8 conversion mappings when upgrading.

### Expert-parallel token dispatch

*2026-10-huggingface-transformers-release-notes.*

In 5.19.0, the `ep_dispatch_experts` plan rule enables token dispatch with independent expert- and tensor-parallel sizes, and `Trainer` supports expert parallelism. In 5.20.0, `enable_expert_parallel` applies only the expert-parallel plan.

### Hybrid sharding with expert parallelism

*2026-11-huggingface-transformers-release-notes.*

In 5.23.0, set `dp_replicate_size` on `DistributedConfig` to configure the data-parallel replication dimension for hybrid sharded data parallelism. This configuration can be combined with expert parallelism.

### Parallel execution of multimodal experts

*5.6.0.*

The built-in tensor-parallel plan now covers the expert layers of the 26B multimodal mixture-of-experts architecture. The instruction-tuned checkpoint with 4B active parameters also supports expert parallelism.

### PEFT adapters with DTensor

*2026-09-huggingface-transformers-release-notes.*

In 5.18.0, PEFT integrates with DTensor-based tensor parallelism. `AutoModel.from_pretrained()` also restores adapter weights saved through `modules_to_save`.

### Pipeline and tensor parallelism together

*2026-09-huggingface-transformers-release-notes.*

Inference can combine pipeline parallelism and tensor parallelism on a shared device mesh in 5.18.0.

### Pipeline-parallel generation

*5.16.0.*

The pipeline-parallel inference engine integrates with `generate()` and supports checkpoints with either tied or untied embeddings. [Inference engine, #47289](https://github.com/huggingface/transformers/pull/47289)

### Registered buffers in ZeRO-3 loading

*5.6.0.*

`from_pretrained()` now restores registered buffers when loading under ZeRO-3.

### Static-graph distributed training

*5.6.0.*

Set `TrainingArguments(output_dir="out", ddp_static_graph=True)` to enable DistributedDataParallel static-graph mode for training with a fixed graph.

### Tensor parallelism for multimodal conditional generation

*5.5.0.*

The hybrid vision-language mixture-of-experts conditional generator now has a built-in tensor-parallel plan.

### Tensor parallelism moves to DTensor

*5.16.0; release section: `small-patch-fixes`.*

Tensor-parallel inference and training use PyTorch's DTensor backend. The legacy `tp_plan` argument to `from_pretrained()` enters a deprecation cycle, and the 5.16.0 and 5.16.1 release notes list the same compatibility restoration. [Backend change, #47579](https://github.com/huggingface/transformers/pull/47579)

### Tensor parallelism with quantized checkpoints

*4.52.1.*

Distributed inference with tensor parallelism supports `compressed-tensors`, FP8, and FBGEMM FP8 quantization in this release.

### Tensor-parallel layer dimensions

*5.4.0.*

Tensor-parallel sharding updates parent module attributes such as `in_features` and `out_features`. Adapter integrations that inspect those attributes now see the sharded dimensions.

### Tensor-parallel training

*4.50.0.*

Accelerate now supports tensor-parallel training for Transformers models.

## FSDP and distributed checkpoints

### FSDP and tensor-parallel checkpoint portability

*2026-10-huggingface-transformers-release-notes.*

In 5.20.0, model and optimizer checkpoints from combined FSDP and tensor-parallel training can be saved and loaded across different parallel configurations.

### FSDP plans and checkpoints

*5.15.0.*

Transformers supplies FSDP plans for 94 `ForCausalLM` classes and supports saving and loading distributed FSDP checkpoints.

### Fully sharded training with expert parallelism

*2026-09-huggingface-transformers-release-notes.*

In 5.18.0, FSDP2 and expert parallelism can run together on a two-dimensional device mesh with dimensions named `fsdp` and `tp`.

### Native FSDP2

*5.14.0.*

Transformers adds a native FSDP2 module for fully sharded training.

## Loss normalization and training inputs

### Auxiliary detection losses with denoising disabled

*5.7.0.*

The affected object detector can train with denoising disabled and auxiliary decoder losses enabled at the same time.

### Encoder–decoder training loss

*5.15.0.*

Trainer now aligns encoder–decoder losses with their targets and counts the corresponding target tokens for loss normalization. [Loss alignment and counting, #46903](https://github.com/huggingface/transformers/pull/46903)

### Label smoothing with gradient accumulation

*5.15.0.*

When label smoothing and gradient accumulation are enabled together, Trainer now avoids inflating gradients. [Gradient scaling, #47261](https://github.com/huggingface/transformers/pull/47261)

### Loss scaling for partial accumulation windows

*4.55.0.*

When a gradient accumulation window contains fewer batches than `gradient_accumulation_steps`, Trainer scales the loss using the actual size of that window.

### Loss scaling in custom Trainer implementations

*2026-10-huggingface-transformers-release-notes.*

In 5.19.0, use `Trainer.loss_is_scaled_for_ga` to declare whether a custom `compute_loss()` already scales its loss for gradient accumulation.

### Packed position IDs

*5.15.0.*

Use `DataCollatorWithFlattening(position_ids_start=2)` when the model expects each packed sequence's position IDs to begin at 2. [Collator option, #47525](https://github.com/huggingface/transformers/pull/47525)

### Pre-shifted decoder-only training labels

*2026-09-huggingface-transformers-release-notes.*

Decoder-only text and vision-language losses honor an explicit `shift_labels` tensor in 5.17.0, so custom training code can supply labels it has already aligned with the logits.

### Seeded whole-word masking

*4.51.0.*

Pass `seed=` to `DataCollatorForWholeWordMask` to reproduce its random mask sequence across runs.

### Sequence-parallel loss with DeepSpeed

*5.14.0.*

DeepSpeed sequence-parallel training now aggregates loss correctly across sequence shards.

### Special token IDs during training

*4.56.0.*

Trainer updates the model configuration's special token IDs to match the tokenizer at training time.

### Text-only training for multimodal checkpoints

*5.6.0.*

The multimodal family introduced in 5.5 can train on samples that contain text alone.

### Token averaging across devices

*4.54.0.*

`TrainingArguments.average_tokens_across_devices` now defaults to `True`, so loss normalization uses token counts across devices. Set `average_tokens_across_devices=False` to keep per-device normalization.

## Optimizers, callbacks, and training memory

### Adapter training on FP8 weights

*2026-10-huggingface-transformers-release-notes.*

In 5.22.0, PEFT can train adapters such as LoRA on FP8-quantized base weights. Both dense and grouped expert FP8 matrix multiplications support backward passes.

### Context parallelism during evaluation

*5.16.0.*

Evaluation now applies the configured context parallelism. [Evaluation support, #48167](https://github.com/huggingface/transformers/pull/48167)

### Evaluation out-of-memory with automatic batch sizing

*2026-09-huggingface-transformers-release-notes.*

In 5.18.0, evaluation raises on an out-of-memory error when `auto_find_batch_size=True`. Set an evaluation batch size that fits the available memory.

### Flash Attention 2 training on XPU

*5.3.0.*

The fixed-length Flash Attention 2 path supports backpropagation on XPU.

### Gradient checkpointing at layer intervals

*5.16.0.*

Use `every_n_layers` to checkpoint selected layers at an interval. [Checkpointing option, #48200](https://github.com/huggingface/transformers/pull/48200)

### Gradient checkpointing for hybrid state-space training

*5.7.0.*

The affected hybrid state-space language model supports gradient checkpointing. Enable it with `gradient_checkpointing=True` in `TrainingArguments`.

### Gradient checkpointing offload

*2026-09-huggingface-transformers-release-notes.*

Enable offloading of activations saved by gradient checkpointing with the `offload` option in 5.17.0.

```python
model.gradient_checkpointing_enable(offload=True)
```

### Liger Kernel during hyperparameter search

*5.3.0.*

Trainer enables Liger Kernel during hyperparameter search when it is configured for training.

### MPS graph cache clearing in Trainer

*5.14.0.*

`torch_empty_cache_steps` also clears the MPS graph cache, which can grow when batch lengths vary.

```python
from transformers import TrainingArguments

args = TrainingArguments(output_dir="out", torch_empty_cache_steps=100)
```

### Resuming SwanLab runs

*5.2.0.*

The SwanLab integration accepts a run ID and resume settings and forwards them when initializing the run.

### Sequence-parallel evaluation

*5.2.0.*

`Trainer` can evaluate with sequence parallelism enabled. It uses the DeepSpeed sequence-parallel process group when Accelerate supplies no device mesh.

### StableAdamW optimizer

*4.54.0.*

StableAdamW is now available as a training optimizer.

### Trackio callback configuration

*5.2.0.*

`TrackioCallback` drops GPU tracking and environment-variable configuration.

### Trackio callback dependency

*4.55.0.*

`TrackioCallback` can run in environments without `pynvml`.

### Trainer optimizer arguments

*5.3.0.*

Trainer now forwards `optim_args` to SGD, Adagrad, and RMSprop.
