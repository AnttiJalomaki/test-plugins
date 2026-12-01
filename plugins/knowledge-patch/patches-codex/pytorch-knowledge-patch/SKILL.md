---
name: pytorch-knowledge-patch
description: PyTorch
version: "2.15.0"
license: MIT
metadata:
  author: Nevaberry
---


# PyTorch Compatibility and Implementation Guidance

Load this skill when upgrading PyTorch, compiling or exporting models,
implementing custom operators, using distributed training, loading checkpoints,
or configuring device runtimes. Use the topic references for complete guidance,
examples, and release-specific attribution.

## Reference index

| Reference | Topics |
| --- | --- |
| [Migrations and security](references/migrations-and-security.md) | Restricted loading, repository trust, removed APIs, operator exceptions, autograd, activation checkpointing |
| [Compiler and attention](references/compiler-and-attention.md) | Graph breaks, dynamic shapes, control flow, caches, autotuning, CUDA Graphs, SDPA, FlexAttention |
| [Export, AOTInductor, and custom operators](references/export-aot-and-custom-ops.md) | ONNX migration, shape constraints, decompositions, packaging, operator schemas and aliasing |
| [Distributed training and checkpointing](references/distributed-and-checkpointing.md) | FSDP2, DTensor, collectives, NCCL, Symmetric Memory, pipelines, checkpoint compatibility |
| [Platforms, extensions, and runtime](references/platforms-extensions-and-runtime.md) | Wheels, source builds, stable ABI, CUDA, ROCm, XPU, MPS, profiling, tensor operators |

## Breaking changes and deprecations

### Wheel and device requirements

PyTorch 2.15 wheels require Python 3.11 or newer. Its CUDA builds require driver
580 or newer and Turing (SM 7.5) or newer. Pin 2.14 on the `cu126` or `cu130`
index if you need either of those builds. MPS now requires macOS 15 or newer;
on macOS 14, use 2.14 to keep running on MPS there.

Linux CUDA wheels no longer install or preload `libcurand`. If an extension
calls the cuRAND host API, install the matching dependency explicitly, for
example `pip install "cuda-toolkit[curand]==13.2.2"` for a CUDA 13.2.2 wheel.

### Restricted checkpoint loading

The default `torch.load(..., weights_only=True)` allowlist no longer includes
jagged or strided nested tensors, or builtin exceptions previously allowlisted
by importing `torch.distributed`. For a trusted jagged checkpoint, scope the
allowlist to the load; the migrations reference includes the exact example.

`torch.load(..., weights_only=True)` validates sparse tensor invariants
regardless of the global sparse validation setting. Regenerate or repair
checkpoints whose sparse tensors fail validation.

### Distributed checkpoint reader compatibility

Distributed Checkpoint 2.15 records tensor strides in `.metadata`, so `dcp.load`
on 2.14 or earlier cannot read checkpoints written by 2.15. Keep older producers
when older readers are required, since 2.15 has no legacy write option.

### FSDP2 gradient precision

With `MixedPrecisionPolicy(reduce_dtype=None)`, FSDP2 accumulates and reduces
gradients in each parameter's `grad_dtype`, which defaults to the original
parameter dtype. Set `reduce_dtype` explicitly to preserve the previous
behavior, for example
`MixedPrecisionPolicy(param_dtype=torch.bfloat16, reduce_dtype=torch.bfloat16)`
for BF16 accumulation and reduction with FP32 parameters.

### Exporter migration

Drop the `fallback` keyword from `torch.onnx.export`. To retain fallback
behavior, catch the Dynamo export failure and make a separate call with
`dynamo=False`. For Dynamo export, use `dynamic_shapes` in place of the
deprecated `dynamic_axes`.

The `dynamo=True` exporter removes JIT trace conversion and support for traced
or scripted modules. Give it the original `nn.Module` or a
`torch.export.ExportedProgram`. Replace `torch.export.export_for_training(model, args)`
with `torch.export.export(model, args)`; the replacement produces the same graph.

### Removed and deprecated interfaces

- User-facing `torch.jit` APIs emit deprecation warnings, and Python 3.14
  compatibility is unspecified. Use `torch.compile` for compilation or
  `torch.export` for graph export.
- Python and C++ named tensor APIs were removed. Track dimensions by position.
- The `torch.ao.quantization.pt2e` and `torch.ao.quantization.quantizer` modules
  were removed. Run `pip install torchao` and update PT2E imports as shown in
  the migrations reference.
- `torch.utils.data.Sampler` drops its unused `data_source` argument. In custom
  samplers that keep a dataset, store it on the subclass and call
  `super().__init__()` without it.

### Higher-order operators and compiled autograd

Dynamo rejects input mutation and aliasing in higher-order op bodies unless
the operator opts in, raising under `fullgraph=True` and graph-breaking
otherwise. For example, make a FlexAttention `score_mod` out-of-place by
returning `score + 1`.

FSDP2 hooks require graph breaks when using compiled autograd. Compile the
sharded model with `fullgraph=False`, compile the inner model before applying
`fully_shard`, or disable compiled autograd for that step.

### Profiler configuration

Read the `FunctionEvent.metadata` dict, for example `event.metadata["grid"]`,
with `_ExperimentalConfig(expose_kineto_event_metadata=True)`. The
`metadata_json` property and constructor argument were removed, and
`event_metadata` is deprecated.

Use `torch.profiler.ProfilerActivityConfig` and
`torch.profiler.PerformanceMetricsConfig` to configure metrics per activity
group. Passing the removed `profiler_metrics` or `profiler_measure_per_kernel`
keyword to `_ExperimentalConfig` raises `TypeError`.

## Compiler and attention quick reference

### Shape specialization and distributed compilation

Newly enforced shape guards can make a compiled call error when it specializes
a dimension marked with `torch._dynamo.mark_dynamic`. Use
`torch._dynamo.maybe_mark_dynamic(x, 0)` for a dimension that may specialize.

When ranks compile independently, a rank-local recompile or divergent
compilation decisions can lead to an NCCL timeout. Use
`torch._dynamo.mark_unbacked(x, dim)` for a rank-varying dimension whose runtime
size must stay out of specialization decisions.

### Compilation regions and cache controls

Within a model compiled with `torch.compile`, the API-unstable
`nested_compile_region` marks repeated operations so the compiler can compile
the region once and reuse it on subsequent invocations.

Only `fallback_by_default` and `max_autotune` are accepted in the forward and
backward Inductor config patch dicts passed to
`get_invoke_subgraph_compile_options`. Set other keys in the outer
`torch.compile(..., options=...)` call, and pass the final values when creating
the region options because the dicts are snapshotted.

Use `torch.compile(fn, isolate_recompiles=True)` when compiling the same
function in different places and those calls need independent cache lookups
and recompile limits. Pass `torch.compile(fn, recompile_limit=12)` to override
Dynamo's recompile cap for that function.

### FlexAttention mask and kernel reuse

Rebuild the `BlockMask` when a new input changes the mask's block sparsity, and
reuse it across layers that share the same mask and sequence lengths. Changes
to captured tensor values or to block-sparsity metadata alone can reuse the
compiled FlexAttention kernel.

`torch.nn.attention.flex_attention.flex_attention` drops support for nested
jagged tensor inputs. It also raises on sliced `BlockMask` objects. Construct
the mask for the intended inputs directly.

### Variable-length attention

Use `torch.nn.attention.varlen.varlen_attn` for ragged or packed sequences.
Optional arguments such as `return_aux` and `scale` are keyword-only, and
`window_size` replaces `is_causal`. Use `(-1, -1)` for full attention (the
default), `(-1, 0)` for causal attention, or `(W, 0)` for a causal sliding window.

Pass `enable_gqa=True` for grouped-query attention and `num_splits=1` to
disable split-KV. The cuDNN backend supports causal grouped-query attention
with a paged KV cache and head dimension 256 on Blackwell with cuDNN 9.24 or
newer. `varlen_attn` also honors the `sdpa_kernel` backend selection.

### Numerical behavior at compiled boundaries

Set `torch._inductor.config.emulate_precision_casts = True` before compiling
to preserve intermediate FP16 and BF16 rounding across fused operations.
Reduction order and matmul kernel choices can still affect results.

When calling `torch.autograd.grad(result, intermediate)`, compute `result`
outside the compiled region that returns `intermediate`. Eager autograd
receives gradients at the end of each compiled region's backward pass, so use
Compiled Autograd if earlier gradient updates matter and the entire backward
pass can be captured.

## Export and custom operator quick reference

### Dynamic shapes and tensor-derived values

`Dim.AUTO` can infer relationships involving multiple axes, such as a vector
length equal to the product of two input dimensions. Tracing with a sample
size of 0 or 1 can specialize that axis even under `Dim.AUTO`, so use a sample
size of at least 2 for an axis that should vary.

An integer in a dimension spec fixes that axis and checks that the sample
input matches. Use `Dim.STATIC` to take the size from the sample input, since
per-dimension `None` is deprecated. Use `torch._check` before indexing to give
export the bounds of an index read from a tensor; the checks also enforce
those bounds at runtime.

### Custom operator mutation tags

Use `torch.Tag.inplace` for an operator whose first positional argument is its
sole mutable tensor and whose return aliases that tensor. Use `torch.Tag.out`
for a caller-supplied output tensor. Both tags get generated fake kernels, and
`torch.compile` can functionalize tagged in-place custom operators.

### AOTInductor package runners

Use `torch._inductor.aoti_load_package("model.pt2", num_runners=2, use_stream_affinity=True)`
to keep each non-null CUDA or XPU stream on the same model instance across
calls. The loader also accepts an extracted package directory.

## Distributed training quick reference

### FSDP2 prefetching and materialization

Set forward and backward prefetch lists on sharded modules to schedule
multiple all-gathers in execution order. Call `model.unshard()` before the
forward pass to issue the root group's all-gather earlier.

To load a full checkpoint into a meta-initialized FSDP2 model, on each rank
convert the full checkpoint tensors to DTensors using the corresponding
sharded entries' mesh and placements. Load with `assign=True` to install the
materialized tensors into the model after sharding it on the meta device.

### NCCL initialization and rollback

The new default `nccl` implementation eagerly initializes each group on one
CUDA device, using `device_id` or `LOCAL_RANK` modulo the device count, with
global rank as the fallback when `LOCAL_RANK` is unset. To roll back temporarily
in 2.15, select `nccl-legacy` or set `TORCH_DIST_USE_NCCL2=0` on every rank before
group creation.

### Compiled collectives

Calls to `torch.distributed.nn.functional` raise `RuntimeError` under
`torch.compile`. Migrate compiled calls to
`torch.distributed._functional_collectives`, which also accepts noncontiguous
inputs in 2.12.
