# Migrations and Security

## Checkpoint loading and repository trust

### Audit implicit `torch.load` call sites (Usage guidance)

Use TorchFix to find `torch.load` call sites that omit `weights_only` so you can set the intended loading policy explicitly before upgrading to 2.6. [Migration announcement](https://dev-discuss.pytorch.org/t/bc-breaking-change-torch-load-is-being-flipped-to-use-weights-only-true-by-default-in-the-nightlies-after-137602/2573)

### Restricted checkpoint loading (2026-10-pytorch-pytorch-release-notes)

The default `torch.load(..., weights_only=True)` allowlist no longer includes jagged or strided nested tensors, or builtin exceptions previously allowlisted by importing `torch.distributed`. For a trusted jagged checkpoint, scope the allowlist to the load.

```python
import torch
from torch.nested._internal.nested_tensor import NestedTensor, _rebuild_njt

with torch.serialization.safe_globals([_rebuild_njt, NestedTensor]):
    tensor = torch.load("nested.pt", weights_only=True)
```

### Sparse checkpoint validation (2.14.0)

`torch.load(..., weights_only=True)` now validates sparse tensor invariants regardless of the global sparse validation setting. Regenerate or repair checkpoints whose sparse tensors fail validation.

### Safetensors loading (2.13.0)

`torch.load` now supports loading safetensors files. [Loading support](https://github.com/pytorch/pytorch/pull/170592)

### Restricted distributed object deserialization (2.14.0)

Pass `weights_only=True` to distributed object collectives to opt into restricted deserialization.

### `torch.hub` repository trust (2.11.0)

`torch.hub.load`, `torch.hub.list`, and `torch.hub.help` now default to `trust_repo="check"`, which prompts for repositories outside the trusted list. Replace `trust_repo=None` with `"check"`, or use `trust_repo=True` for a repository you have verified and need to load unattended.

## Removed and deprecated Python APIs

### TorchScript deprecation (2.10.0-update-2)

User-facing `torch.jit` APIs now emit deprecation warnings, and Python 3.14 compatibility is unspecified. Use `torch.compile` for compilation or `torch.export` for graph export.

### Named tensor removal (2.13.0)

Track dimensions by position. Python and C++ named tensor APIs were removed, including `Tensor.names`, `rename()`, `refine_names()`, `align_to()`, `align_as()`, `torch.align_tensors()`, factory `names=` arguments, and C++ `Dimname` and `DimnameList`.

### Sampler constructor (2.10.0-update-2)

`torch.utils.data.Sampler` drops its unused `data_source` argument. In custom samplers that keep a dataset, store it on the subclass and call `super().__init__()` without it.

### DataPipe sharding imports (2.10.0-update-2)

Import `SHARDING_PRIORITIES` and `ShardingFilterIterDataPipe` from `torch.utils.data.datapipes.iter.sharding`. The deprecated aliases in `torch.utils.data.datapipes.iter.grouping` have been removed.

### PT2E quantization imports (2.11.0)

Run `pip install torchao` and update the imports for PT2E utilities and quantizers. The `torch.ao.quantization.pt2e` and `torch.ao.quantization.quantizer` modules were removed.

```python
from torchao.quantization.pt2e import convert_pt2e, prepare_pt2e
from torchao.quantization.pt2e.quantizer.x86_inductor_quantizer import X86InductorQuantizer
```

### Quantized dtype creation warnings (2.13.0)

Creating tensors with `torch.quint8`, `torch.qint8`, or `torch.qint32` now emits a deprecation warning in Python and C++. [Migration guidance](https://github.com/pytorch/pytorch/issues/184982)

### Removed Cholesky and QR entry points (2.14.0)

Replace `torch.cholesky` and `Tensor.cholesky` with `torch.linalg.cholesky(a)`, using `.mH` on the result for an upper factor. Replace `torch.qr` and `Tensor.qr` with `torch.linalg.qr(a, mode="reduced")` for `some=True` or `mode="complete"` for `some=False`.

### Reinitializing PyTorch (2026-10-pytorch-pytorch-release-notes)

Reloading `torch` or retrying an import after initialization failed now raises `ImportError`. Restart the process before retrying initialization.

## Operator exceptions and output semantics

### Unsupported operator dtype exceptions (2.8.0-update-2)

Affected operators now raise `NotImplementedError` for unsupported dtypes, such as `torch.nn.Hardshrink` on an integer tensor. Use that class when dispatching on the specific error type.

### Specific exceptions from `torch.cat` (2.9.1)

In 2.9, `torch.cat` can raise `ValueError`, `IndexError`, or `TypeError` for invalid calls that previously raised `RuntimeError`. Update exception handlers that depend on the old exception type.

### Complex dtype errors (2026-10-pytorch-pytorch-release-notes)

Undefined operations such as `torch.sort` on complex tensors now raise `TypeError`, so update callers that catch `RuntimeError` for those cases. An operation that is merely unimplemented for the dtype, such as `torch.nansum` on complex tensors, now raises `NotImplementedError`.

### CUDA histogram output dtype (2026-10-pytorch-pytorch-release-notes)

`torch.histc(x, out=out)` now requires `out.dtype == x.dtype` on CUDA, including when `out` has a wider dtype. Use `out.copy_(torch.histc(x))` to keep a differently typed destination.

### Direct quantized convolution calls (2.13.0)

`onednn::qconv2d_pointwise.binary` and `.binary_tensor` return fresh tensors. Read the return value when calling these operators directly, since the `qaccum` input is now preserved.

## Gradient and dtype behavior

### Leaf views in custom autograd functions (2.8.0-update-2)

A custom `torch.autograd.Function` now raises `RuntimeError` if it mutates a view of a leaf tensor that requires gradients, even when it calls `ctx.mark_dirty`.

### Gradient dtype on leaf tensors (2.10.0-update-2)

A leaf tensor can now use a gradient dtype distinct from its own dtype. [Gradient dtype API](https://github.com/pytorch/pytorch/pull/164751)

### Clamp and min/max gradients at ties (2.14.0)

At a scalar clamp bound, the input gradient at equality is now zero. Clamp with tensor bounds, `fmin`, and `fmax` split ordinary ties evenly, so use `torch.where(value >= bound, value, bound)` to give `value` the full gradient at a lower-bound tie.

### Complex promotion from BF16 (2.14.0)

`torch.result_type(torch.ones(4, dtype=torch.bfloat16), 1j)` now returns `torch.bcomplex32`, a shell dtype with BF16 real and imaginary components and limited operator coverage. Cast the real input to `torch.complex64` before combining it with a complex scalar if you need the previous precision or operator coverage.

### Custom autograd output gradient dtypes (2.14.0)

In a custom `torch.autograd.Function`, call `ctx.set_output_grad_dtype(*dtypes)` once from `forward` or `setup_context`. Each dtype specifies how to cast an incoming gradient independently of the output’s storage dtype, with `None` keeping the incoming gradient dtype.

### In-place gradient accumulation in custom backward (2026-10-pytorch-pytorch-release-notes)

In `torch.autograd.Function.backward`, use a non-`None` entry from `ctx.input_grad_buffers` to accumulate that input’s gradient synchronously and return `None` for the input. Keep an out-of-place fallback because availability depends on backward order, and these buffers are unavailable with `create_graph=True`, anomaly detection, or post-hooks on the producing node.

### Early release of saved autograd tensors (2.11.0)

Set `clear_saved_tensors_on_access = True` on a `torch.autograd.Function` subclass to release the context’s references when backward first reads `ctx.saved_tensors`. Unpack the saved tensors once and reuse the local variables.

### Autograd node creation hooks (2.14.0)

Use `with torch.autograd.graph.node_creation_hook(callback):` to receive each fully populated autograd node created on the current thread. The callback can attach metadata or register backward hooks, including on nodes created during checkpoint recomputation or higher-order differentiation.

## Activation checkpoint hooks and effects

### Activation checkpoint side effects (2.10.0-update-2)

Dynamo's `skip_fwd_side_effects_in_bwd_under_checkpoint` flag allows compiled activation checkpointing to skip forward side effects during backward recomputation.

### Selective activation checkpoint hooks (2.14.0)

With `use_reentrant=False`, pass `respect_saved_tensors_hooks=True` to `checkpoint` to let surrounding `saved_tensors_hooks` handle tensors retained by selective activation checkpointing. Pass `False` to bypass them explicitly, since the current default `None` bypasses them and emits `FutureWarning` when hooks are active.

### Checkpointing ordered effects (2026-10-pytorch-pytorch-release-notes)

In eager selective activation checkpointing, `PREFER_RECOMPUTE` saves outputs of non-aliasing ordered-effect operators outside `c10d`, so backward skips replaying their effects. Return `CheckpointPolicy.MUST_RECOMPUTE` to replay the operator in eager mode and use a save policy under `torch.compile`, where `MUST_RECOMPUTE` on effectful operators raises.

## Profiler API migrations and diagnostics

### Profiler memory timelines (2.10.0-update-2)

`torch.profiler.profile.export_memory_timeline()` is deprecated. Use `torch.cuda.memory._record_memory_history` and `torch.cuda.memory._export_memory_snapshot` for CUDA memory profiling.

### Profiler activity and module options (2.14.0)

Replace `use_cuda=True` with `activities=[torch.profiler.ProfilerActivity.CPU, torch.profiler.ProfilerActivity.CUDA]` for `torch.profiler.profile`, or with `use_device="cuda"` for `torch.autograd.profiler.profile`. Use `with_stack=True` to record eager module events when migrating from the deprecated `with_modules` option.

### CUPTI range profiling options (2.14.0)

Remove `profiler_metrics` and `profiler_measure_per_kernel` from `torch.profiler._ExperimentalConfig` for the retired CUPTI range profiler. Non-default values now emit `FutureWarning`.

### Per-activity profiler configuration (2026-10-pytorch-pytorch-release-notes)

Use `torch.profiler.ProfilerActivityConfig` and `torch.profiler.PerformanceMetricsConfig` to configure metrics per activity group. Passing the removed `profiler_metrics` or `profiler_measure_per_kernel` keyword to `_ExperimentalConfig` now raises `TypeError`.

### Profiler event metadata (2.12.0)

Replace `event.metadata_json` with `event.event_metadata` when reading profiler event metadata.

### Profiler event metadata migration (2026-10-pytorch-pytorch-release-notes)

Read the `FunctionEvent.metadata` dict, for example `event.metadata["grid"]`, with `_ExperimentalConfig(expose_kineto_event_metadata=True)`. The `metadata_json` property and constructor argument were removed, and `event_metadata` is deprecated.

### Cuspy profiler backend (2026-10-pytorch-pytorch-release-notes)

Use `torch.profiler.CuspyConfig` for the experimental CUDA profiler, or change `_ExperimentalConfig(custom_profiler_config=...)` backend values to `"cuspy"` and `"cuspy_async_export"`. The previous names silently select Kineto, and pending async exports now use `prof.take_pending_cuspy_export()`.

### Profiler event summaries (2.14.0)

`prof.key_averages()` excludes individual Python function events by default. Pass `include_python_functions=True` to include them.

### Profiler post-processing timeout (2.11.0)

Set `post_process_timeout_s` on the profiler to limit how long post-processing can block execution.

### C++ stack symbolization (2026-10-pytorch-pytorch-release-notes)

`TORCH_SHOW_CPP_STACKTRACES=1` and CUDA memory snapshots now default to `dladdr`, which reports library offsets and exported symbols. Set `TORCH_SYMBOLIZE_MODE=addr2line` or `TORCH_DISABLE_ADDR2LINE=0` to recover file and line information.

## Memory profiling and snapshot metadata

### Pinned host memory snapshots (2.14.0)

Call `torch.cuda.memory._record_memory_history(record_pinned_host_memory=True)` to add pinned allocator data to the snapshot's `host_segments` and `host_traces`. Add `record_cuda=False` to record pinned host memory alone.

### CUDA snapshot metadata (2026-10-pytorch-pytorch-release-notes)

Read `entry.get("internal_metadata") == "mallocWithAddress"` for the allocator tag in `torch.cuda.memory._snapshot()` traces. The separate `user_metadata` field reflects what was set through `torch.cuda.memory._set_memory_metadata`, which now accepts dicts.
