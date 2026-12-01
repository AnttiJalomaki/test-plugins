# Compiler and Attention

## Tracing, graph breaks, and debugging

### Beta TorchDynamo exception and mapping support

*Source batch: 2.5.0.*

TorchDynamo adds support for tracing exception handling and `collections.abc.MutableMapping` types under `torch.compile`.

### Beta TorchFunctionMode support in torch.compile

*Source batch: 2.7.0.*

A `TorchFunctionMode` can override `torch.*` operations in code run by `torch.compile`. Use a mode to rewrite an operation for a specific backend.

### Region-scoped graph-break policy

*Source batch: 2.9.0.*

Use `torch._dynamo.error_on_graph_break(True)` as a context manager or decorator to raise on graph breaks, and nest a `False` scope to resume compilation after breaks in that region. Set `fullgraph=False` to allow this, since `fullgraph=True` requires the entire function to be captured in a single graph.

```python
import torch

@torch.compile(fullgraph=False)
def f(x):
    with torch._dynamo.error_on_graph_break(True):
        y = x.sin()
        with torch._dynamo.error_on_graph_break(False):
            torch._dynamo.graph_break()
            return y.cos()

f(torch.ones(2))
```

### Graph-break errors after a Dynamo checkpoint

*Source batch: 2.9.1.*

In 2.9.0, a nonempty Dynamo checkpoint could cause compilation to resume after a graph break with `error_on_graph_break=True`. Version 2.9.1 fixes that path so the configured error is raised.

### Full-graph scalar and dynamic-output capture

*Source batch: 2.10.0-update-2.*

`torch.compile(fullgraph=True)` now enables both `capture_scalar_outputs` and `capture_dynamic_output_shape_ops` automatically. This lets Dynamo trace calls such as `Tensor.item()` and `torch.nonzero()` within a full graph.

### Printing in compiled code

*Source batch: 2.10.0-update-2.*

Use `torch._higher_order_ops.print` to print from a compiled region while preserving the print's position in the graph.

### Compiler debugging controls

*Source batch: 2.11.0.*

Set `TORCH_COMPILE_OVERRIDE_BACKENDS="0-5:aot_eager;6-10:inductor"` to select backends by graph range, or use a filter such as `">10:eager"` to bisect failures. Set `TORCH_DYNAMO_AUTOMATIC_DYNAMIC_SHAPES=0` to disable automatic dynamic shapes process-wide.

### Dynamo leaf functions

*Source batch: 2.11.0.*

Mark a function with `torch._dynamo.decorators.leaf_function` to keep Dynamo and AOTAutograd from tracing into its body.

### `fullgraph=True` eager fallback warning

*Source batch: 2.12.0.*

`torch.compile(fullgraph=True)` now warns when a call executes without running any compiled code, for example when a custom `TorchDispatchMode` causes Dynamo to bypass the frame. The release notes specify that this becomes an error in 2.13.

### Skipped frames with full-graph compilation

*Source batch: 2.13.0.*

With `fullgraph=True`, a skipped frame is allowed when a non-default compiler stance is active. [Compiler stance handling](https://github.com/pytorch/pytorch/pull/183623)

### Compiling forward-mode dual tensors

*Source batch: 2.14.0.*

Dynamo now graph-breaks on forward-mode AD dual tensors so their tangents are preserved. With `fullgraph=True`, this raises an error.

### Debugger for Dynamo tracing

*Source batch: 2.12.0.*

Call `breakpoint()` inside the function being traced to open Dynamo's `pdb`-style debugger. Use `bt`, `u`, and `d` to inspect nested traced frames.

## Compilation regions, caches, and artifacts

### Beta regional compilation

*Source batch: 2.5.0.*

Compile the instances of a repeated `nn.Module` individually so Dynamo can reuse the compiled region across layers. This reuse is enabled by `torch._dynamo.config.inline_inbuilt_nn_modules`, which defaults to `True` in 2.5.

```python
import torch
from torch import nn

class Block(nn.Module):
    def forward(self, x):
        return x + x.sin()

model = nn.Sequential(torch.compile(Block()), torch.compile(Block()))
output = model(torch.randn(8))
```

### API-unstable hierarchical compilation

*Source batch: 2.8.0.*

Within a model compiled with `torch.compile`, mark repeated operations with `nested_compile_region` so the compiler can compile the region once and reuse it on subsequent invocations.

### Nested compile-region options

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Only `fallback_by_default` and `max_autotune` are accepted in the forward and backward Inductor config patch dicts passed to `get_invoke_subgraph_compile_options`. Set other keys in the outer `torch.compile(..., options=...)` call, and pass the final values when creating the region options because the dicts are snapshotted.

### Per-function recompile limits

*Source batch: 2.12.0.*

Pass `torch.compile(fn, recompile_limit=12)` to override Dynamo's recompile cap for that function.

### Isolated compile caches

*Source batch: 2.13.0.*

Use `torch.compile(fn, isolate_recompiles=True)` when compiling the same function in different places and those calls need independent cache lookups and recompile limits.

### Compiler cache configuration

*Source batch: 2.10.0-update-2.*

Set `torch.compiler.config.force_disable_caches = True` to disable compiler caches through the public configuration API.

### Dynamo ahead-of-time compilation

*Source batch: 2.12.0.*

Dynamo exposes `torch._dynamo.aot_compile` for ahead-of-time compilation with the `aot_eager` and `inductor` backends. [AOT compilation API](https://github.com/pytorch/pytorch/pull/179917)

### Compiler precompile artifacts

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

`torch.compiler.precompile` is now a module with `capture` and `load` functions that write and read separate Python and cache files. Pass `tracer=MakeFxTracer(decompositions=...)` to `capture` for custom decompositions.

```python
import torch

with torch.compiler.precompile.capture(
    lambda x: x.sin(), artifact_path="model.py", cache_path="model.cache"
) as capture:
    capture(torch.ones(4))
run = torch.compiler.precompile.load("model.py", "model.cache")
```

### Inductor worker threads

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

On free-threaded Python, set `TORCH_COMPILE_WORKER_MODE=thread` or `auto` to use thread-based Inductor compile workers.

## Dynamic shapes and compiler configuration

### Dynamic dimensions that specialize

*Source batch: 2.8.0-update-2.*

Newly enforced shape guards can make a compiled call error when it specializes a dimension marked with `torch._dynamo.mark_dynamic`. Use `torch._dynamo.maybe_mark_dynamic(x, 0)` for a dimension that may specialize.

### Symbolic truth helper migration

*Source batch: 2.8.0-update-2.*

From `torch.fx.experimental.symbolic_shapes`, replace `definitely_true(x)` with `guard_or_false(x)` and `definitely_false(x)` with `not guard_or_true(x)`.

### Bounds for unbacked symbolic dimensions

*Source batch: 2.12.0.*

`torch._dynamo.mark_unbacked(x, 0, min=2, max=1024)` supplies bounds for the unbacked symbol representing dimension 0.

### Compile-time dynamic shape specs

*Source batch: 2.13.0.*

Dynamo accepts dynamic shape specs through `torch.compile`, including `SeqSpec` for lists and tuples and `ObjectSpec` for objects. [Compiler integration](https://github.com/pytorch/pytorch/pull/184501) · [SeqSpec](https://github.com/pytorch/pytorch/pull/185327) · [ObjectSpec](https://github.com/pytorch/pytorch/pull/182764)

### Shared dynamic shape declarations

*Source batch: 2.14.0.*

Attach a spec with `torch.fx.experimental.dynamic_spec.dynamic_spec` on a function or `nn.Module.forward` so `torch.compile`, `torch.export.export`, and `make_fx` pick it up automatically and reject conflicting call-site specs. `ShapesSpec` and `ParamsSpec` now also work via `dynamic_shapes=` in strict and non-strict export and `make_fx(tracing_mode="fake")`, with strict export accepting `DictSpec`, `ObjectSpec`, and `SeqSpec` containers. [Decorator](https://github.com/pytorch/pytorch/pull/187639)

### Static Dynamo sources

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

List sources that should stay static in `torch.compiler.config.static_sources` or `TORCH_COMPILE_STATIC_SOURCES`. Explicit `mark_dynamic` takes precedence over this list, which in turn overrides automatic dynamic shapes, PGO, and `dynamic=True`.

### Compiler configuration migrations

*Source batch: 2.8.0-update-2.*

- Drop `torch._dynamo.config.enable_cpp_framelocals_guard_eval`. It has no effect.
- Under Inductor's `rocm` config, replace `n_max_profiling_configs` with `ck_max_profiling_configs` and `ck_tile_max_profiling_configs`.
- Include `"ATEN"` in `max_autotune_gemm_backends` to retain ATen as a candidate. The deprecated `autotune_fallback_to_aten` no longer provides an implicit fallback.
- Drop `use_mixed_mm` and `mixed_mm_choice`. Set `descriptive_names` to `"torch"`, `"original_aten"`, or `"inductor_node"` where you used `False`.
- Set `custom_op_default_layout_constraint` in `torch._functorch.config`.
- For AOTInductor, switch to `aot_inductor.embed_kernel_binary` and `compile_wrapper_opt_level` in place of `aot_inductor.embed_cubin` and `aot_inductor.compile_wrapper_with_O0`. `emit_current_arch_binary` is deprecated.

*Source batch: 2.14.0.*

Set `torch.compiler.config.compile_on_one_rank = True` or `TORCH_COMPILE_ON_ONE_RANK=1` in place of the older distributed config and environment variable. Drop `torch._dynamo.config.enable_faithful_generator_behavior` overrides because generators now always trace lazily.

### Inlining built-in modules

*Source batch: 2.12.0.*

Remove explicit settings of `torch._dynamo.config.inline_inbuilt_nn_modules`. Setting the flag now emits a deprecation warning.

## Structured control flow, mutation, and aliasing

### API-unstable structured control flow

*Source batch: 2.8.0.*

Use `cond`, `while_loop`, `scan`, `associative_scan`, and `map` to preserve data-dependent control flow through compilation and export. Training support for `while_loop` is deferred in 2.8.

### Aliasing in higher-order operators

*Source batch: 2.8.0-update-2.*

Higher-order operators such as `torch.cond` now explicitly reject unsupported input and output aliasing or mutation during compilation. Return `x.clone()` from a branch that would otherwise return its input `x` directly.

### Gradients through `torch.cond`

*Source batch: 2.10.0-update-2.*

`torch.cond` supports autograd through the selected branch, so it can be used in a differentiable forward pass.

### Aliasing and mutation in `torch.cond`

*Source batch: 2.12.0.*

Dynamo now supports aliases and mutations in `torch.cond` branches under `torch.no_grad()`.

### Multi-way control flow

*Source batch: 2.14.0.*

Import the prototype with `from torch._higher_order_ops.switch import switch` to select a branch by index. Inductor supports CPU and GPU execution with dynamic shapes, multiple outputs, and AOTInductor, with support currently limited to inference outside CUDA Graph capture.

### Fixed-length scan

*Source batch: 2.14.0.*

Pass `xs=None, length=n` to the prototype `torch._higher_order_ops.scan` to execute a fixed number of steps without a sequence input.

### Mutation in higher-order operators

*Source batch: 2.14.0.*

Dynamo and AOTAutograd can trace permitted input mutations in `scan`, `map`, and `switch` with gradients disabled. Use a tracing backend that can handle these mutations, since Inductor lowering is pending.

### Mutation and aliasing in higher-order ops

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Dynamo rejects input mutation and aliasing in higher-order op bodies unless the operator opts in, raising under `fullgraph=True` and graph-breaking otherwise. For example, make a FlexAttention `score_mod` out-of-place by returning `score + 1`.

## Graph capture and replay

### API-unstable CUDAGraph partitioning

*Source batch: 2.8.0.*

Inductor can capture CUDA-safe portions of a graph while CPU operators, device copies, and capture-unsafe custom operators run outside the captured partitions.

### Restricting CUDAGraph capture sizes

*Source batch: 2.8.0-update-2.*

Set Inductor's `triton.cudagraph_capture_sizes` to capture only selected sizes. Inductor skips CUDAGraph capture for other sizes.

### CUDA stream support in compiled code

*Source batch: 2.10.0-update-2.*

Dynamo can trace `torch.cuda.stream` context managers under `torch.compile`.

### Accelerator graph capture

*Source batch: 2.12.0.*

`torch.accelerator.Graph` provides a shared capture and replay interface for CUDA, XPU, and out-of-tree backends that implement it. [Graph API](https://github.com/pytorch/pytorch/pull/171285)

### CUDA Graph capture of `torch.cond`

*Source batch: 2.12.0.*

CUDA 12.4 or newer can capture `torch.cond` with data-dependent predicates using conditional graph nodes. The `eager` and `cudagraphs` compiler backends support this in 2.12. Inductor support is pending.

### While loops in CUDA Graphs

*Source batch: 2.14.0.*

CUDA Graphs can now capture `torch.while_loop`.

### CUDA Graph Trees warmup and output lifetimes

*Source batch: 2.14.0.*

Call `torch.compiler.cudagraph_mark_warmup_incomplete()` to request another warmup iteration. Set `torch._inductor.config.triton.cudagraph_trees_generation_cloning = "user_visible"` to preserve live user-visible outputs across generations.

### CUDA Graph random state

*Source batch: 2.14.0.*

Remove `CUDAGraph.register_generator_state()` calls. Capture now registers a generator on its first RNG use, and Python-authored kernels can use `torch.Generator.philox_state()` to reserve Philox counter ranges that work across capture and replay.

## Compiler backends, autotuning, and numerical behavior

### TVM Relax backend

*Source batch: 2.14.0.*

`torch.compile(backend="tvm")` now requires `tvm.relax.frontend.torch`. Replace the Relay `scheduler` and `trials` options and the removed `tvm_meta_schedule` and `tvm_auto_scheduler` entry points with a Relax pipeline.

```python
import torch
import tvm

pipeline = tvm.relax.get_pipeline("static_shape_tuning", target="llvm", total_trials=2000)
compiled = torch.compile(model, backend="tvm", options={"pipeline": pipeline})
```

### Prototype CPU max-autotune GEMM templates

*Source batch: 2.5.0.*

TorchInductor can consider C++ GEMM templates in CPU `max-autotune` mode. On x86 CPUs, the templates cover FP32, BF16, FP16, and INT8 with epilogue fusions.

### ROCm 7 support for gfx950

*Source batch: 2.8.0.*

On gfx950 with ROCm 7, the Composable Kernel backend supports `max-autotune` templates for `matmul`, `addmm`, `conv2d`, `bmm`, and `_scaled_mm` in TorchInductor and AOTInductor.

### API-unstable CPU quantized LLM inference

*Source batch: 2.8.0.*

On supported x86 CPUs, `torch.compile(model, mode="max-autotune")` can lower quantized GEMMs for A16W8, DA8W8, and A16W4 inference to Inductor's GEMM templates.

### API-unstable CUTLASS backend for torch.compile

*Source batch: 2.8.0.*

The CUTLASS backend is now available through `torch.compile`, with support for `mm`, FP8 matrix multiplication, `addmm`, and `bmm`.

### Inductor layout freezing default

*Source batch: 2.12.0.*

`max-autotune` freezes layouts immediately by default again. To restore deferred freezing from 2.11, set `TORCHINDUCTOR_MAX_AUTOTUNE_DEFER_LAYOUT_FREEZING=1` or `torch._inductor.config.max_autotune_defer_layout_freezing = True` before compiling.

### Prototype CuTeDSL backend for Inductor

*Source batch: 2.13.0.*

Inductor adds a prototype CuTeDSL backend for selected GPU operations, including RMSNorm. [RMSNorm kernel](https://github.com/pytorch/pytorch/pull/182108)

### NVGEMM autotuning

*Source batch: 2.14.0.*

Inductor can autotune CuTeDSL NVGEMM kernels alongside Triton and ATen for eligible matrix multiplications, including `torch.addmm` with fused bias and scaled NVFP4 GEMM. Set `TORCHINDUCTOR_NVGEMM_MAX_PROFILING_CONFIGS=5` to reduce the default of ten profiled configurations.

### ROCm partitioned scatter default

*Source batch: 2.14.0.*

Inductor enables partitioned scatter by default on ROCm and replaces `partitioned_scatter_memory_budget` with memory-headroom controls. Set `partitioned_scatter_enabled = False` to opt out.

### Signed-zero ties in compiled min/max

*Source batch: 2.14.0.*

Set `torch._inductor.config.strict_signed_zero = True` if compiled Triton min/max must match eager signed-zero tie handling.

### Inductor Triton block pointers

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

With Triton builds that removed block pointers, `torch._inductor.config.triton.use_block_ptr=True` warns and uses the default indexing path. Use `torch._inductor.config.triton.use_tensor_descriptor = True` to opt into tensor descriptors.

### Inductor template fusion settings

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Use `torch._inductor.config.benchmark_template_fusion` and `max_template_fusion_benchmarked_choices` for benchmarking prologue and epilogue fusions. The corresponding epilogue-only names are deprecated aliases, and the environment variable is now `TORCHINDUCTOR_BENCHMARK_TEMPLATE_FUSION`.

### FlyDSL GEMM autotuning

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

On ROCm `gfx950`, add `FLYDSL` to `torch._inductor.config.max_autotune_gemm_backends` to try the experimental FP16/BF16 GEMM and grouped GEMM kernels or MXFP4/MXFP8 scaled GEMM kernels.

### Deterministic compilation

*Source batch: 2.10.0.*

`torch.compile` now honors `torch.use_deterministic_algorithms(True)` for run-to-run determinism.

### Numerical divergence debugging with `DebugMode`

*Source batch: 2.10.0.*

`DebugMode` logs dispatched operations and Inductor-compiled Triton kernels and supports custom dispatch hooks for annotations. Run two model versions on identical inputs and compare the input and output tensor hashes to find where they first diverge. [DebugMode tutorial](https://docs.pytorch.org/tutorials/recipes/debug_mode_tutorial.html)

### Eager rounding in fused operations

*Source batch: compile-and-flexattention.*

Set `torch._inductor.config.emulate_precision_casts = True` before compiling to preserve intermediate FP16 and BF16 rounding across fused operations. Reduction order and matmul kernel choices can still affect results.

### Prototype Foreach Map

*Source batch: 2.7.0.*

With `torch.compile`, Foreach Map applies a pointwise or user-defined Python function across lists of tensors. The same call can supply both scalar arguments and lists of tensors.

## Scaled dot-product and variable-length attention

### Beta cuDNN backend for scaled dot-product attention

*Source batch: 2.5.0.*

The fused cuDNN backend is enabled by default for eligible `torch.nn.functional.scaled_dot_product_attention` calls on H100 and newer GPUs.

### XPU scaled dot-product attention

*Source batch: 2.8.0-update-2.*

`torch.nn.functional.scaled_dot_product_attention` on XPU supports grouped-query attention (`enable_gqa=True`) and FP32 causal masks. The maximum head dimension increases from 256 to 576.

### Variable-length attention

*Source batch: 2.10.0.*

Use `torch.nn.attention.varlen.varlen_attn` for ragged or packed sequences. It supports forward and backward under `torch.compile` and uses FlashAttention-2 with BF16 or FP16 on CUDA GPUs from A100 onward. [API reference](https://docs.pytorch.org/docs/main/nn.attention.varlen.html#module-torch.nn.attention.varlen)

### Variable-length attention windows

*Source batch: 2.11.0.*

`varlen_attn` makes optional arguments such as `return_aux` and `scale` keyword-only and replaces `is_causal` with `window_size`. Use `(-1, -1)` for full attention (the default), `(-1, 0)` for causal attention, or `(W, 0)` for a causal sliding window.

```python
from torch.nn.attention.varlen import varlen_attn

out = varlen_attn(q, k, v, cu_seq_q, cu_seq_k, max_q, max_k, window_size=(-1, 0))
```

### Variable-length attention options

*Source batch: 2.12.0.*

Pass `enable_gqa=True` to `torch.nn.attention.varlen.varlen_attn` for grouped-query attention and `num_splits=1` to disable split-KV.

### MPS scaled dot-product attention

*Source batch: 2.13.0.*

The MPS Metal SDPA kernels now handle grouped-query attention (`enable_gqa=True`), causal attention (`is_causal=True`), floating-point attention masks, and head dimension 256.

### ROCm scaled dot-product attention

*Source batch: 2.13.0.*

The AOTriton 0.12b SDPA backend supports different query/key and value head dimensions and honors `torch.use_deterministic_algorithms`. The `gfx1100` and `gfx1151` targets graduate from experimental support.

### Rank-3 scaled dot-product attention

*Source batch: 2.14.0.*

Dense rank-3 inputs can now select fused SDPA backends on CPU, CUDA, ROCm, and XPU, which can change numerics and dropout RNG consumption. To preserve math-backend behavior such as second derivatives on CUDA, use `with sdpa_kernel(backends=[SDPBackend.MATH]):` with both names imported from `torch.nn.attention`.

### Paged variable-length attention

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

The cuDNN backend for `torch.nn.attention.varlen.varlen_attn` and `varlen_attn_out` supports causal grouped-query attention with a paged KV cache and head dimension 256 on Blackwell with cuDNN 9.24 or newer. `varlen_attn` now also honors the `sdpa_kernel` backend selection.

## FlexAttention masks, inputs, and backends

### Prototype FlexAttention on x86 CPUs

*Source batch: 2.6.0.*

Use the existing FlexAttention API on x86 CPUs through the TorchInductor C++ backend.

### Prototype FlexAttention inference support

*Source batch: 2.7.0.*

The FlexAttention decoding backend supports grouped-query attention (GQA) and PagedAttention. FlexAttention also supports nested jagged tensors and trainable attention biases.

### API-unstable FlexAttention on XPU

*Source batch: 2.9.0.*

The existing FlexAttention API now supports both forward and backward on `xpu`.

### FlexAttention input compatibility

*Source batch: 2.10.0-update-2.*

`torch.nn.attention.flex_attention.flex_attention` drops support for nested jagged tensor inputs. It also raises on sliced `BlockMask` objects. Construct the mask for the intended inputs directly.

### FlexAttention backend and dtype coverage

*Source batch: 2.11.0.*

FlexAttention now offers an experimental FlashAttention-4 backend on Hopper and Blackwell, with block-sparse backward, dynamic shapes, and backward score modifications. Compiled FlexAttention also supports keys and values at lower precision than the queries. [FlashAttention-4 setup](https://pytorch.org/blog/flexattention-flashattention-4-fast-and-flexible/)

### FlexAttention device and determinism support

*Source batch: 2.13.0.*

FlexAttention now supports `mps` tensors, and the CUDA flash kernel has a deterministic backward path. [MPS support](https://github.com/pytorch/pytorch/pull/182552) · [Deterministic backward](https://github.com/pytorch/pytorch/pull/174813)

### FlexAttention mask and kernel reuse

*Source batch: compile-and-flexattention.*

Rebuild the `BlockMask` when a new input changes the mask's block sparsity, and reuse it across layers that share the same mask and sequence lengths. Changes to captured tensor values or to block-sparsity metadata alone can reuse the compiled FlexAttention kernel.

### Document-local masks for packed sequences

*Source batch: compile-and-flexattention.*

Pack documents into one token sequence and require matching document IDs in the mask. Subtract each document's starting offset before applying a position-dependent rule such as bidirectional attention over the first 16 tokens of each document.

```python
import torch
from torch.nn.attention.flex_attention import create_block_mask, flex_attention

device = "cuda"
seq_len = 256
starts = torch.tensor([0, 96], device=device)
document_id = (torch.arange(seq_len, device=device) >= starts[1]).long()

def packed_prefix_mask(b, h, q_idx, kv_idx):
    q_doc, kv_doc = document_id[q_idx], document_id[kv_idx]
    q_pos = q_idx - starts[q_doc]
    kv_pos = kv_idx - starts[kv_doc]
    return (q_doc == kv_doc) & ((kv_pos < 16) | (kv_pos <= q_pos))

mask = create_block_mask(
    packed_prefix_mask, B=None, H=None, Q_LEN=seq_len, KV_LEN=seq_len, device=device
)
q, k, v = (torch.randn(1, 1, seq_len, 64, device=device, dtype=torch.float16) for _ in range(3))
out = torch.compile(flex_attention)(q, k, v, block_mask=mask)
```
