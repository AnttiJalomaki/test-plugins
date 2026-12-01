# Export, AOTInductor, and Custom Operators

## Export entry points and supported inputs

### Removal of `export_for_training` (2.11.0)

Replace `torch.export.export_for_training(model, args)` with `torch.export.export(model, args)`. The replacement produces the same graph as the removed entry point.

### Dynamic integer export inputs (2.8.0-update-2)

`torch.export` can now accept a Python integer input marked dynamic, so the exported program can take other values within its constraints.

### Recurrent model export (2.11.0)

`torch.export` can capture recurrent modules such as `nn.LSTM` and `nn.GRU` on GPUs. LSTM export also supports dynamic shapes.

### Export serialization types (2.12.0)

`torch.export.save` supports Microscaling (MX) formats, including `torch.float8_e8m0fnu` scales. Export serialization also supports `torch.uint32`, `torch.uint64`, and nested lists of floats.

## Shape specifications, guards, and tensor-derived sizes

### Inferring shape relationships with `Dim.AUTO` (Usage guidance)

`Dim.AUTO` can infer relationships involving multiple axes, such as a vector length equal to the product of two input dimensions. Tracing with a sample size of 0 or 1 can specialize that axis even under `Dim.AUTO`, so use a sample size of at least 2 for an axis that should vary.

```python
import torch
from torch.export import Dim, export

class AddFlattened(torch.nn.Module):
    def forward(self, x, y):
        return x.flatten() + y

ep = export(
    AddFlattened(),
    (torch.ones(3, 4), torch.ones(12)),
    dynamic_shapes={"x": (Dim.AUTO, Dim.AUTO), "y": (Dim.AUTO,)},
)
ep.module()(torch.ones(5, 6), torch.ones(30))
```

### Fixed sizes in dynamic shape specs (Usage guidance)

An integer in a dimension spec, as in `dynamic_shapes={"x": {0: Dim.AUTO, 1: 4}}`, fixes that axis and checks that the sample input matches. Use `Dim.STATIC` to take the size from the sample input, since per-dimension `None` is deprecated.

### Exported module shape guards (2.9.1)

In 2.9, `ExportedProgram.module()` adds input shape guards by default. Pass `check_guards=False` to omit the guard submodule, or pass `prefer_deferred_runtime_asserts_over_guards=True` to `torch.export.export` to prefer deferred runtime assertions. The latter replaces `allow_complex_guards_as_runtime_asserts`.

### Tracing the origin of shape guards (Usage guidance)

Run with `TORCH_LOGS=+dynamic` and copy the expression from the relevant `[guard added]` line into `TORCHDYNAMO_EXTENDED_DEBUG_GUARD_ADDED` for a more detailed trace. To trace a symbol back to its creation, set `TORCHDYNAMO_EXTENDED_DEBUG_CREATE_SYMBOL` to its logged name, such as `u0`.

```bash
TORCH_LOGS=+dynamic TORCHDYNAMO_EXTENDED_DEBUG_GUARD_ADDED='Eq(s2, s4)' python export_model.py
```

### Bounds for tensor-derived indices (Usage guidance)

Use `torch._check` before indexing to give export the bounds of an index read from a tensor. The checks also enforce those bounds at runtime.

```python
import torch

class Select(torch.nn.Module):
    def forward(self, index, values):
        i = index.item()
        torch._check(i >= 0)
        torch._check(i < values.shape[0])
        return values[i]

ep = torch.export.export(Select(), (torch.tensor(2), torch.arange(5)))
ep.module()(torch.tensor(3), torch.arange(5))
```

### Repeating tensors by a data-dependent count (Usage guidance)

Python `range(n)` requires a concrete integer when export traces a loop. Tensor `repeat` can keep a count from `.item()` symbolic and inserts a runtime check for a nonnegative count.

```python
import torch

class RepeatRows(torch.nn.Module):
    def forward(self, count, row):
        return row.unsqueeze(0).repeat(count.item(), 1)

ep = torch.export.export(RepeatRows(), (torch.tensor(2), torch.ones(4)), strict=False)
ep.module()(torch.tensor(3), torch.ones(4))
```

## Custom operators, schemas, and decompositions

### Custom operator output storage (2.9.1)

In 2.9, a registered custom operator whose result shares storage with an input can silently produce incorrect results under `torch.compile`. Clone a returned view to give the result independent storage, and use `torch.library.opcheck` to catch aliasing that violates the operator schema.

### Bare PyObject in operator schemas (2.13.0)

Schema parsing now rejects bare `PyObject` in argument and return types, including a schema such as `foo(PyObject x) -> ()` that parsed in 2.12.

### Custom operator mutation tags (2.13.0)

Use `torch.Tag.inplace` for an operator whose first positional argument is its sole mutable tensor and whose return aliases that tensor. Use `torch.Tag.out` for a caller-supplied output tensor. Both tags get generated fake kernels, and `torch.compile` can functionalize tagged in-place custom operators. [Custom operator tutorial](https://docs.pytorch.org/tutorials/advanced/python_custom_ops.html)

```python
import torch

lib = torch.library.Library("example_ops", "DEF")
lib.define("increment_(Tensor(a!) x) -> Tensor(a!)", tags=(torch.Tag.inplace,))
lib.impl("increment_", lambda x: x.add_(1), "CPU")
torch.ops.example_ops.increment_(torch.zeros(2))
```

### Native custom operator exceptions (2026-10-pytorch-pytorch-release-notes)

Calls through `torch.ops.*` and `torch._C._dispatch_call_boxed` now use PyTorch exception translation, bypassing custom pybind11 translators. Use `TORCH_CHECK_VALUE` in C++ when Python callers need `ValueError`, and account for `TORCH_WARN` reaching Python’s warnings system, including under `-W error`.

### Overriding a Core ATen decomposition (Usage guidance)

Use `torch.export.default_decompositions()` to get an editable Core ATen decomposition table. Set the entry for a specific operator overload, then pass the table to `run_decompositions`.

```python
import torch

def lower_conv2d(
    x, weight, bias=None, stride=(1, 1), padding=(0, 0), dilation=(1, 1), groups=1
):
    return torch.ops.aten.convolution.default(
        x, weight, bias, stride, padding, dilation, False, (0, 0), groups
    )

ep = torch.export.export(torch.nn.Conv2d(3, 4, 3), (torch.randn(1, 3, 8, 8),))
table = torch.export.default_decompositions()
table[torch.ops.aten.conv2d.default] = lower_conv2d
decomposed = ep.run_decompositions(decomp_table=table)
```

## ONNX defaults, dependencies, and fallback migration

### ONNX opsets and dependency requirement (2.8.0-update-2)

With `dynamo=False`, `torch.onnx.export` now defaults to opset 18. Pass `opset_version=17` to retain the previous opset. With `dynamo=True`, install `onnxscript>=0.3.1` and select from opsets 18 through 23.

### ONNX exporter defaults (2.9.1)

In 2.9, `torch.onnx.export` defaults to `dynamo=True` and ONNX opset 20. Pass `dynamo=False` to use the TorchScript exporter, or `opset_version=18` if the downstream runtime requires opset 18.

### ONNX export migration (2.10.0-update-2)

`torch.onnx.export` now defaults to `fallback=False`. Pass `fallback=True` to retain the 2.9 behavior when Dynamo export fails. For Dynamo export, use `dynamic_shapes` in place of the deprecated `dynamic_axes`.

### ONNX fallback removal (2.11.0)

Drop the `fallback` keyword from `torch.onnx.export`. To retain fallback behavior, catch the Dynamo export failure and make a separate call with `dynamo=False`.

### Opt-in ONNX draft export (2.9.1)

The Dynamo ONNX exporter no longer falls back to `torch.export.draft_export` after both regular export attempts fail. Set `TORCH_ONNX_ENABLE_DRAFT_EXPORT=True` when running the export script to enable that diagnostic path.

### Removed ONNX entry points (2.9.1)

Replace `torch.onnx.dynamo_export` with `torch.onnx.export` and remove calls to `torch.onnx.enable_fake_mode`, since the Dynamo exporter uses fake tensors by default. The `onnxrt` backend for `torch.compile` is also removed in 2.9.

### TorchScript inputs to the Dynamo ONNX exporter (2.8.0-update-2)

The `dynamo=True` exporter removes JIT trace conversion and support for traced or scripted modules. Give it the original `nn.Module` or a `torch.export.ExportedProgram`.

## ONNX custom lowering and dynamic shapes

### ONNX preservation of custom composite operators (2.7.1)

The ONNX exporter now preserves custom operators registered under `CompositeImplicitAutograd` during decomposition, so an ONNX lowering can target the original operator.

### Symbolic ONNX nodes in `forward` (2.8.0-update-2)

The Dynamo exporter can emit `torch.onnx.ops.symbolic` and `torch.onnx.ops.symbolic_multi_out` calls as ONNX nodes. Guard them with `torch.onnx.is_in_onnx_export()` when the module also runs eagerly.

```python
import torch

class Model(torch.nn.Module):
    def forward(self, x):
        if torch.onnx.is_in_onnx_export():
            return torch.onnx.ops.symbolic(
                "custom_domain::CustomOp", (x,), {}, dtype=x.dtype, shape=x.shape, version=1
            )
        return x

torch.onnx.export(Model(), (torch.ones(2),), dynamo=True)
```

### ONNX custom translations (2.11.0)

In `torch.onnx.export(custom_translation_table=...)`, map each operator to one callable. Sequence values now raise `TypeError`, so handle any type-dependent dispatch inside that callable.

### ONNX dynamic shape inference (2.11.0)

Use `InputObserver.infer_dynamic_shapes()` to infer `dynamic_shapes` from observed inputs. The observer can force the first dimension to be dynamic and account for custom empty tensor shapes. [InputObserver](https://github.com/pytorch/pytorch/pull/172838)

## AOTInductor packaging, constants, and runners

### Beta AOTInductor PT2 archives (2.6.0)

A PT2 archive bundles the files needed to run an AOTInductor-compiled model in another environment. One archive can hold multiple models and additional metadata.

### CPU Triton models in AOTInductor (2.13.0)

Package CPU models that use Triton kernels with `torch._inductor.aoti_compile_and_package` and load them with `torch._inductor.aoti_load_package`. The archive now includes the multiple shared libraries emitted per kernel.

### External AOTInductor constants (2.14.0)

The C API `AOTInductorModelContainerCreateWithExternalConstants` constructs a container from caller-owned weight tensors for uses such as zero-copy sharing over CUDA IPC. The caller retains ownership and the container skips loading constants from the package.

### AOTInductor package runners (2026-10-pytorch-pytorch-release-notes)

Use `torch._inductor.aoti_load_package("model.pt2", num_runners=2, use_stream_affinity=True)` to keep each non-null CUDA or XPU stream on the same model instance across calls. The loader also accepts an extracted package directory.

## AOTInductor freezing, deployment, and debugging

### Beta CPU freezing in AOTInductor (2.4.0)

AOTInductor can serialize MKLDNN weights on CPU, so freezing now works for models that use operators such as MKLDNN convolution and linear. Set the flag before compiling the model.

```bash
export TORCHINDUCTOR_FREEZING=1
```

### Prototype CUTLASS and CK backends in AOTInductor (2.6.0)

AOTInductor can autotune CUTLASS and CK GEMM kernels for deployment in a C++ runtime, including for models with dynamic shapes.

### Ahead-of-time compilation for Windows CPU (2.9.1)

AOTInductor adds CPU deployment support on Windows in 2.9.

### AOTInductor Windows cross-compilation (2.10.0-update-2)

AOTInductor supports cross-compiling Windows artifacts with MinGW.

### Beta AOTInductor minifier (2.6.0)

Use the AOTInductor minifier to reduce a failing model to a minimal `nn.Module` that reproduces the AOTInductor error.

## AOTInductor ABI compatibility and shims

### Beta ABI-compatible AOTInductor artifacts (2.6.0)

In ABI-compatible mode, AOTInductor generates code against stable libtorch C interfaces so compiled models can run with newer libtorch versions without recompilation.

### Stable AOTInductor shims (2.13.0)

Generated stable C shims are gated by `TORCH_TARGET_VERSION`. With a 2.13 or newer target, extensions can recover the original error text through `STABLE_TORCH_ERROR_CODE_CHECK` and the `torch_exception_get_what` shims. Use `torch::stable::accelerator::Stream::nativeHandle()` for native stream access when `TORCH_FEATURE_VERSION >= 2.13`.

## Dynamo ahead-of-time compilation and precompile artifacts

### Dynamo ahead-of-time compilation (2.12.0)

Dynamo exposes `torch._dynamo.aot_compile` for ahead-of-time compilation with the `aot_eager` and `inductor` backends. [AOT compilation API](https://github.com/pytorch/pytorch/pull/179917)

### Compiler precompile artifacts (2026-10-pytorch-pytorch-release-notes)

`torch.compiler.precompile` is now a module with `capture` and `load` functions that write and read separate Python and cache files. Pass `tracer=MakeFxTracer(decompositions=...)` to `capture` for custom decompositions.

```python
import torch

with torch.compiler.precompile.capture(
    lambda x: x.sin(), artifact_path="model.py", cache_path="model.cache"
) as capture:
    capture(torch.ones(4))
run = torch.compiler.precompile.load("model.py", "model.cache")
```
