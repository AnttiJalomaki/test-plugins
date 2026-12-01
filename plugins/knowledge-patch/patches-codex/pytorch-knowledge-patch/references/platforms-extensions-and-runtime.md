# Platforms, Extensions, and Runtime

## Installation, wheel selection, and source builds

### CXX11 ABI and Manylinux changes for selected Linux binaries

*Source batch: 2.6.0.*

The experimental CUDA 12.6.3, aarch64, ROCm 6.2.4, and XPU Linux binaries use the `manylinux_2_28` platform and the C++11 ABI. Build custom C++ and CUDA extensions for those binaries with `_GLIBCXX_USE_CXX11_ABI=1`.

### Prototype Blackwell support with CUDA 12.8 wheels

*Source batch: 2.7.0.*

Use the CUDA 12.8 wheels for Blackwell on Linux x86-64 or ARM64. These wheels include Triton 3.3 support for compiling code on Blackwell with `torch.compile`.

```bash
pip install torch==2.7.0 --index-url https://download.pytorch.org/whl/cu128
```

### Experimental hardware-aware wheel variants

*Source batch: 2.8.0.*

A variant-enabled installer can choose a wheel for the same package version based on the detected CUDA GPU and driver. Install the experimental `uv` build on Linux x86 or AArch64, or on macOS.

```bash
curl -LsSf https://astral.sh/uv/install.sh | INSTALLER_DOWNLOAD_URL=https://wheelnext.astral.sh sh
```

On Windows x86, run the installer in PowerShell.

```powershell
$env:INSTALLER_DOWNLOAD_URL = 'https://wheelnext.astral.sh'
irm https://astral.sh/uv/install.ps1 | iex
```

### Expanded experimental wheel variants

*Source batch: 2.9.0.*

Hardware detection now covers CUDA 13 on Linux and Windows, and ROCm and XPU on Linux. Set `INSTALLER_DOWNLOAD_URL=https://wheelnext.astral.sh/v0.0.2` when installing the experimental `uv` build, then create an environment and install PyTorch.

```bash
uv venv
uv pip install torch==2.9.0
```

### CUDA wheel architecture limits

*Source batch: 2.8.0-update-2.*

The CUDA 12.8 and 12.9 builds drop GPU targets `sm50` through `sm60`. Use a CUDA 12.6 build for GPUs that require those targets.

### `segment_reduce` in Windows CUDA 12.9.1 wheels

*Source batch: 2.8.0-update-2.*

The Windows wheel built with CUDA 12.9.1 omits `torch.segment_reduce`. Use a different build if your code calls it.

### Linux AArch64 CUDA wheels

*Source batch: 2.9.0.*

Linux AArch64 wheels now cover every CUDA version supported by the 2.9 release.

### Python version requirements

*Source batch: 2.9.1.*

The 2.9 release series requires Python 3.10 or later. Python 3.14 and free-threaded Python 3.14t builds are available as previews.

### Python 3.14 compilation support

*Source batch: 2.10.0.*

`torch.compile` supports Python 3.14, with experimental support for the free-threaded Python 3.14t build.

### Triton package name

*Source batch: 2.10.0-update-2.*

Update dependency pins and installation scripts that refer to `pytorch-triton` to use the renamed `triton` package.

### Python source distribution

*Source batch: 2.10.0-update-2.*

The release includes a PEP 517 source distribution for Python builds from source.

### CUDA wheel defaults and GPU support

*Source batch: 2.11.0.*

PyPI now installs CUDA 13.0 wheels on Linux x86-64 and AArch64. On x86-64, CUDA 13.0 requires SM 7.5 or newer, and the CUDA 12.8 and 12.9 binaries drop Volta (SM 7.0). Use `https://download.pytorch.org/whl/cu128` as the pip index for CUDA 12.8 on supported GPUs, or install CUDA 12.6 for Maxwell, Pascal, and Volta.

```bash
pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cu126
```

### CUDA wheel availability

*Source batch: 2.12.0.*

The 2.12 release drops CUDA 12.8 wheels. Switch install scripts from the `cu128` index to `cu130`, or use `cu126` for older drivers. Binary builds now also include CUDA 13.2.1.

### Build requirements

*Source batch: 2.12.0.*

Building PyTorch from source now requires C++20 and, for CUDA builds, a toolkit at least as new as CUDA 12.6. `torch.utils.cpp_extension` also builds extensions with C++20, and macOS binaries now target macOS 14.0.

### CPython wheel availability

*Source batch: 2.13.0.*

Linux wheels now cover Python 3.15, including free-threaded 3.15t, through the PyTorch wheel index. The 2.13 release drops free-threaded 3.13t wheels. Use Python 3.14t to migrate a 3.13t environment.

### CPU compilation with ROCm wheels

*Source batch: 2.13.0.*

On a GPU-less host, the `2.13.0+rocm7.2` wheel can fail on the first CPU `torch.compile` call with `Can't detect vectorized ISA for CPU`. Use a ROCm image with that wheel, or install a standard CPU or CUDA build for GPU-less environments. [Tracked regression](https://github.com/pytorch/pytorch/issues/189194)

### Bazel source builds

*Source batch: 2.13.0.*

PyTorch removed its Bazel build files. Use the CMake-backed pip workflow from the source checkout, for example `pip install --no-build-isolation -e .`.

### NCCL minimum for source builds

*Source batch: 2.13.0.*

Building against a system NCCL now requires NCCL 2.23 or later.

### Source builds via PEP 517

*Source batch: 2.14.0.*

Build a wheel from the source checkout with `python -m build --wheel --no-isolation`, since direct `setup.py` build commands now print replacements. The shim forwards `install` and `develop` to pip through 2.15, stops accepting direct commands in 2.16, and is scheduled for removal in 2.18.

### Python 3.15 wheels

*Source batch: 2.14.0.*

Python 3.15 and free-threaded 3.15t wheels now also cover Windows x86-64 and macOS arm64. Use a supported earlier Python version for `torch.compile`.

### ROCm 7.14 wheels

*Source batch: 2.14.0.*

ROCm 7.14 wheels use the TheRock pip SDK and preload their ROCm dependencies. Support for `gfx1250` is a technology preview with CK attention and GEMM, FP8 grouped GEMM, and int4 matrix multiplication still unavailable there.

### CUDA 13.2.2 Linux binaries

*Source batch: 2026-09-pytorch-pytorch-release-notes.*

The PyTorch 2.14.1 Linux binaries for CUDA 13.2 now ship CUDA 13.2.2. This fixes a `cublasLtMatmul()` bug introduced in CUDA 13.2 Update 1 that could ignore tensor-wide scaling in NVFP4 matrix multiplications and a compiler bug present since CUDA 12.8 that could produce incorrect results in kernels with nested thread divergence.

### CUDA wheels

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

PyPI defaults to CUDA 13.2, and `pip install torch==2.15.0 --index-url https://download.pytorch.org/whl/cu134` selects CUDA 13.4. The 2.15 CUDA builds require driver 580 or newer and Turing (SM 7.5) or newer, so pin 2.14 on the `cu126` or `cu130` index if you need either of those builds.

### Python wheels and compilation

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

PyTorch 2.15 wheels require Python 3.11 or newer. `torch.compile` now supports Python 3.15, and the 3.15 and 3.15t wheels are built against CPython 3.15.0rc2, after the ABI freeze.

### ROCm wheels

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

PyTorch 2.15 publishes `rocm7.14` and `rocm10.0` wheels and drops `rocm7.2` and the `gfx900` and `gfx906` targets. For those GPUs, use PyTorch 2.14 with `rocm7.2` or set `PYTORCH_ROCM_ARCH` to the required target when building from source.

### cuRAND for extensions

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Linux CUDA wheels no longer install or preload `libcurand`. If an extension calls the cuRAND host API, install the matching dependency explicitly, for example `pip install "cuda-toolkit[curand]==13.2.2"` for a CUDA 13.2.2 wheel.

## CPU and XPU execution

### Prototype XPU support from Linux source builds

*Source batch: 2.4.0.*

Build PyTorch from source on Linux to use the prototype `xpu` backend with Data Center GPU Max Series hardware. Both eager execution and `torch.compile` are supported.

### Prototype TorchInductor CPU on Windows

*Source batch: 2.5.0.*

The TorchInductor CPU backend for `torch.compile` now supports Windows with MSVC (`cl`), Clang (`clang-cl`), or the Intel compiler (`icx-cl`).

### Prototype CPU float16 execution

*Source batch: 2.5.0.*

CPU `torch.float16` execution is supported in both eager mode and the TorchInductor C++ backend.

### Prototype XPU support for client GPUs

*Source batch: 2.5.0.*

Preview and nightly pip wheels add support for Core Ultra processors with integrated Arc graphics and for discrete Arc GPUs. These client GPUs also gain initial Windows support.

### Prototype XPU release wheels

*Source batch: 2.6.0.*

XPU release wheels can be installed on Windows, Linux, and WSL 2 without installing and activating a separate GPU development bundle. Windows release wheels include `torch`, `torchvision`, and `torchaudio`, and XPU hardware support now includes Arc B-Series GPUs.

### Prototype XPU compilation, export, and profiling

*Source batch: 2.7.0.*

On Windows 11, `torch.compile` supports XPU devices. On Linux, XPU supports `torch.export` and AOTInductor, and profiling is available on both Windows and Linux.

### API-unstable SYCL custom operators on XPU

*Source batch: 2.8.0.*

On Linux, use the C++ extension API to implement XPU custom operators with SYCL kernels.

### API-unstable A16W4 inference on XPU

*Source batch: 2.8.0.*

TorchAO supports 4-bit weight-only quantization on XPU with BF16 or FP16 activations. It supports both rounding to nearest (RTN) and activation-aware weight quantization (AWQ).

### Expanded XPU support

*Source batch: 2.10.0.*

XPU supports Core Ultra Series 3 processors with Arc graphics on Windows and Linux, and the C++ extension API supports SYCL custom operators on Windows. XPU also adds complex `matmul`, basic FP8 operations such as type promotion and shape operations, and FP8 scaled matrix multiplication with tensor-wise or channel-wise scaling.

### XPU graph capture

*Source batch: 2.11.0.*

Use `XPUGraph` to capture a sequence of XPU operations and replay it on the device. [XPU graph API](https://docs.pytorch.org/docs/2.11/xpu.html#graphs)

### XPU device telemetry

*Source batch: 2.13.0.*

The `torch.xpu` namespace now exposes device temperature, frequency, power draw, engine utilization, memory bandwidth usage, and used device memory. Device properties also expose `last_level_cache_size` and `is_integrated_gpu`.

### XPU memory pools

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Keep a reference to the allocator passed to `torch.xpu.MemPool`, since the pool’s `allocator` property was removed. Pool construction now also accepts `no_split` and `use_on_oom`.

### Cross-process XPU events

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Create `torch.xpu.Event(interprocess=True)` to share it through `torch.multiprocessing` or export and import the event with `ipc_handle()` and `from_ipc_handle()`.

## Extension registration, ABI, and interoperability

### Prototype device extension autoloading

*Source batch: 2.5.0.*

An out-of-tree device package can register an entry point in the `torch.backends` group so that `import torch` loads the extension. Declare the entry point in the package's `pyproject.toml`.

```toml
[project.entry-points."torch.backends"]
my_device = "my_device:register"
```

### API-unstable limited libtorch ABI for extensions

*Source batch: 2.8.0.*

C++ and CUDA extensions can use `STABLE_TORCH_LIBRARY` for operator registration and `torch::stable::Tensor` in kernels. Extensions that stay within the limited stable ABI can run against a different libtorch version from the one they were built against.

### Expanded limited libtorch ABI for extensions

*Source batch: 2.9.0.*

The preview header `torch/csrc/stable/accelerator.h` exposes device guards and stream utilities, and `torch::stable::Tensor` gains a default constructor plus `is_cpu`, `scalar_type`, and `get_device_index`. The stable operator header `torch/csrc/stable/ops.h` adds `amax`, `narrow`, `pad`, and dtype overloads for `new_empty` and `new_zeros`.

### Stable libtorch ABI additions

*Source batch: 2.11.0.*

Stable-ABI extensions can use the `Float8_e8m0fnu` and `Float4_e2m1fn_x2` dtypes and query tensor layout with `torch::stable::Tensor::layout()`.

### Stable AOTInductor shims

*Source batch: 2.13.0.*

Generated stable C shims are gated by `TORCH_TARGET_VERSION`. With a 2.13 or newer target, extensions can recover the original error text through `STABLE_TORCH_ERROR_CODE_CHECK` and the `torch_exception_get_what` shims. Use `torch::stable::accelerator::Stream::nativeHandle()` for native stream access when `TORCH_FEATURE_VERSION >= 2.13`.

### DLPack device enum renames

*Source batch: 2.8.0-update-2.*

DLPack 1.0 renames `torch.utils.dlpack.DLDeviceType.kDLGPU` to `kDLCUDA` and `kDLCPUPinned` to `kDLCUDAHost`.

### NVTX3 discovery in downstream CMake projects

*Source batch: 2.8.0-update-2.*

Projects that obtained `torch::nvtx3` through `find_package(Torch REQUIRED)` must now discover NVTX3 and configure the target themselves if they use it.

### Headers for inline extensions

*Source batch: 2.8.0-update-2.*

Pass `no_implicit_headers=True` to `torch.utils.cpp_extension.load_inline()` to supply the required headers in your extension source.

### DLPack on MPS

*Source batch: 2.9.1.*

MPS tensors support DLPack interchange in 2.9.

### Backend-native stream handles

*Source batch: 2.11.0.*

Read `torch.accelerator.current_stream().native_handle` to pass the underlying stream to an external library. The handle is backend-specific, such as a `cudaStream_t` on CUDA or a `sycl::queue*` on XPU.

### ROCm hipify v2

*Source batch: 2.11.0.*

Hipify drops the old Caffe2 translation rules. For ROCm extensions, retain CUDA C++ class names and let hipify translate CUDA runtime calls and source paths. The `*MasqueradingAsCUDA` classes are deprecated compatibility shims.

### C++ autograd node ownership

*Source batch: 2.13.0.*

Adjust code that consumes `Tensor::grad_fn()` to use `c10::intrusive_ptr<torch::autograd::Node>`. Construct custom C++ nodes with `c10::make_intrusive<CustomCppNode>()`.

### C++ storage materialization hooks

*Source batch: 2.13.0.*

Extensions that used `StorageImpl::is_cow()` or `StorageImpl::maybe_materialize_cow()` must migrate to the materializer API. Register a `void(StorageImpl*)` callback with `storage.set_materializer(&materialize)` to run it once on the next mutable data-pointer access. Query or clear the registration with `has_materializer()` or `clear_materializer()`.

### C++ integral type checks

*Source batch: 2.14.0.*

C++ calls to `scalar.isIntegral()` and `c10::isIntegralType(dtype)` now require an explicit `includeBool` argument. Pass `false` to retain the previous behavior.

### C++ MPS version checks

*Source batch: 2.14.0.*

With `<ATen/mps/MPSDevice.h>`, replace `at::mps::is_macos_13_or_newer` with `at::mps::is_macos_at_least`. Update the enum names too, for example `at::mps::MacOSVersion::MACOS_VER_15_0_PLUS` becomes `at::mps::MacOSVersion::MACOS_15_0`.

### Read-only DLPack exchange

*Source batch: 2.14.0.*

Use `tensor.__dlpack__(read_only=True)` or `torch.utils.dlpack.ReadOnlyTensorWrapper` when exporting to a compatible DLPack consumer. The read-only path can preserve copy-on-write semantics.

## CUDA and ROCm runtime and linear algebra

### cuDNN workaround for BF16 3D convolution

*Source batch: 2.9.1.*

If `torch.nn.functional.conv3d` with `torch.bfloat16` inputs hits the 2.9.0 memory regression, upgrade to 2.9.1 and install cuDNN 9.15 or later from PyPI for your CUDA build.

### MIOpen Immediate Mode

*Source batch: 2.9.1.*

Set `torch.backends.miopen.immediate = True` to enable MIOpen Immediate Mode directly in 2.9. The mode previously depended on `deterministic=True` and `benchmark=False`.

### CUDA allocator memory limit

*Source batch: 2.10.0-update-2.*

Set `PYTORCH_CUDA_ALLOC_CONF=per_process_memory_fraction:0.8` before launch to cap the CUDA allocator at 80% of device memory per process.

### ROCm version metadata

*Source batch: 2.10.0-update-2.*

Use `torch.version.rocm` for the ROCm release version. `torch.version.hip` identifies the HIP version separately.

### hipBLASLt TF32 configuration

*Source batch: 2.10.0-update-2.*

Remove `HIPBLASLT_ALLOW_TF32` from ROCm launch configs. hipBLASLt now allows TF32 without that environment variable.

### ROCm runtime kernel compilation

*Source batch: 2.10.0-update-2.*

ROCm supports `torch.cuda._compile_kernel`, and `torch.utils.cpp_extension.load_inline` also supports ROCm on Windows.

### CUDA linear algebra backend selection

*Source batch: 2.11.0.*

`torch.backends.cuda.preferred_linalg_library("magma")` is deprecated. On CUDA, `torch.linalg.svd` always uses cuSOLVER, `torch.linalg.solve_triangular` and `torch.triangular_solve` use cuBLAS, and `torch.linalg.lstsq` uses cuSOLVER or cuBLAS regardless of the MAGMA preference.

### ROCm release and device assertions

*Source batch: 2.11.0.*

The ROCm binaries and container images move to ROCm 7.2. ROCm builds support device-side assertions via `TORCH_USE_HIP_DSA`.

### MIOpen channels-last defaults

*Source batch: 2.11.0.*

MIOpen channels-last handling is opt-in again. Set `PYTORCH_MIOPEN_SUGGEST_NHWC=1` for the general path and `PYTORCH_MIOPEN_SUGGEST_NHWC_BATCHNORM=1` for batch normalization.

### CUDA linear algebra routing

*Source batch: 2.12.0.*

On CUDA, `torch.linalg.eigh`, `torch.cholesky_inverse`, and `torch.cholesky_solve` now use cuSOLVER, while `torch.linalg.lu_solve` uses cuSOLVER or cuBLAS. These calls now bypass the MAGMA preference.

### ROCm allocator and Symmetric Memory support

*Source batch: 2.12.0.*

ROCm supports expandable allocator segments and Symmetric Memory collectives backed by rocSHMEM.

### Preemptive allocator OOM rejection

*Source batch: 2.12.0.*

Set `PYTORCH_CUDA_ALLOC_CONF=per_process_memory_fraction:0.8,throw_on_cudamalloc_oom:True` to reject allocations over the configured fraction before trying the CUDA allocation.

### CUDA green-context streams

*Source batch: 2.14.0.*

Replace deprecated `GreenContext.set_context()` and `pop_context()` calls with `with torch.cuda.stream(ctx.Stream()):` around the work. Use CUDA events to synchronize with streams outside the green context when needed.

### cuBLASLt grouped matrix multiplication

*Source batch: 2.14.0.*

With CUDA 13.3 or later on Hopper and Blackwell, eligible FP16 grouped GEMM uses cuBLASLt by default. Set `torch.backends.cuda.matmul.prefer_cublaslt_grouped_gemm = True` for BF16 and ensure matrices and leading dimensions are 16-byte aligned.

### BLAS workspaces

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

CUDA and ROCm now allocate BLAS workspaces per operation, so extensions using `torch.cuda.current_blas_handle()` must supply any workspace they need. `TORCH_CUBLAS_WORKSPACE_CACHE=1` restores caching and is required for `TORCH_CUBLASLT_UNIFIED_WORKSPACE` to take effect, but cached workspaces can cause replay failures with multiple graphs captured on one stream.

### Pivoted LU on CUDA

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Pivoted LU now uses cuSOLVER even when `torch.backends.cuda.preferred_linalg_library("magma")` is set, including when called internally by `solve`, `inv`, `det`, or `slogdet`. Explicit `pivot=False` still uses MAGMA when preferred.

### CUDA green-context partitions

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Use `GreenContext.split` and `torch.cuda.green_contexts.SMPartition` for disjoint SM allocations, and read `GreenContext.sm_count` for the actual allocation. Splitting requires CUDA driver and `cuda.bindings` versions of at least 13.1, and using `locality_domain_ids` to restrict the partition requires at least 13.4.

## MPS execution and linear algebra

### Inductor on MPS

*Source batch: 2.8.0-update-2.*

The Inductor backend of `torch.compile` now supports models and tensors on `mps`.

### MPS operating system support

*Source batch: 2.8.0-update-2.*

PyTorch 2.8 is the last release with MPS support on macOS Ventura. PyTorch 2.9 requires macOS Sonoma or newer for MPS.

### Sparse tensors on MPS

*Source batch: 2.10.0-update-2.*

The MPS sparse backend includes COO `exp` and backward support for sparse sum and `sparse_mask`.

### Asynchronous MPS errors

*Source batch: 2.11.0.*

MPS can report GPU indexing errors asynchronously. Call `torch.mps.synchronize()` after an indexing operation to surface errors such as an out-of-bounds index.

### MPS operator coverage

*Source batch: 2.11.0.*

MPS adds `log_normal_`, `cauchy_`, `geometric_`, and `torch.special.erfcx`, and extends `grid_sampler_2d` to all modes. `baddbmm` and `addbmm` now accept integer and complex tensors on MPS.

### MPS unified memory

*Source batch: 2.12.0.*

All MPS tensors now use unified memory, including tensors that previously used device-only storage.

### MPS linear algebra coverage

*Source batch: 2.14.0.*

MPS Cholesky supports complex inputs, and `torch.linalg.matrix_exp` supports real and complex MPS inputs on macOS 15 or newer.

### MPS least squares for complex batched inputs

*Source batch: 2026-09-pytorch-pytorch-release-notes.*

On MPS, `torch.linalg.lstsq` now returns correct solutions for batched complex underdetermined systems.

### MPS singular value decomposition accuracy

*Source batch: 2026-09-pytorch-pytorch-release-notes.*

For rank-deficient or ill-conditioned inputs on MPS, `torch.linalg.svd` now returns an orthogonal `U` and more accurate small singular values.

### MPS linear algebra above 8,192 elements

*Source batch: 2026-09-pytorch-pytorch-release-notes.*

`torch.linalg.svd`, `torch.linalg.svdvals`, and `torch.linalg.lstsq` no longer raise a Metal pipeline-state error on MPS for inputs with more than 8,192 elements.

### Complex MPS inputs to `torch.svd` with `out=`

*Source batch: 2026-09-pytorch-pytorch-release-notes.*

`torch.svd(..., out=...)` now accepts complex inputs on MPS without triggering an internal assertion.

### MPS operating system requirement

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

MPS now requires macOS 15 or newer. On macOS 14, `torch.backends.mps.is_available()` returns `False`, so use 2.14 to keep running on MPS there.

### MPS streams

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Create streams with `torch.mps.Stream()` and select one with `with torch.mps.stream(stream):`. MPS tensors now support `tensor.record_stream(stream)`.

### MPS scaled and grouped matrix multiplication

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

`torch.nn.functional.scaled_mm` accepts `torch.float8_e4m3fn` inputs on MPS, and `torch.nn.functional.grouped_mm` now has a native MPS implementation.

## Profiling, diagnostics, and memory snapshots

### Profiler memory timelines

*Source batch: 2.10.0-update-2.*

`torch.profiler.profile.export_memory_timeline()` is deprecated. Use `torch.cuda.memory._record_memory_history` and `torch.cuda.memory._export_memory_snapshot` for CUDA memory profiling.

### Profiler post-processing timeout

*Source batch: 2.11.0.*

Set `post_process_timeout_s` on the profiler to limit how long post-processing can block execution.

### Profiler event metadata

*Source batch: 2.12.0.*

Replace `event.metadata_json` with `event.event_metadata` when reading profiler event metadata.

### Profiler activity and module options

*Source batch: 2.14.0.*

Replace `use_cuda=True` with `activities=[torch.profiler.ProfilerActivity.CPU, torch.profiler.ProfilerActivity.CUDA]` for `torch.profiler.profile`, or with `use_device="cuda"` for `torch.autograd.profiler.profile`. Use `with_stack=True` to record eager module events when migrating from the deprecated `with_modules` option.

### CUPTI range profiling options

*Source batch: 2.14.0.*

Remove `profiler_metrics` and `profiler_measure_per_kernel` from `torch.profiler._ExperimentalConfig` for the retired CUPTI range profiler. Non-default values now emit `FutureWarning`.

### Profiler event summaries

*Source batch: 2.14.0.*

`prof.key_averages()` excludes individual Python function events by default. Pass `include_python_functions=True` to include them.

### Pinned host memory snapshots

*Source batch: 2.14.0.*

Call `torch.cuda.memory._record_memory_history(record_pinned_host_memory=True)` to add pinned allocator data to the snapshot's `host_segments` and `host_traces`. Add `record_cuda=False` to record pinned host memory alone.

### Profiler event metadata migration

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Read the `FunctionEvent.metadata` dict, for example `event.metadata["grid"]`, with `_ExperimentalConfig(expose_kineto_event_metadata=True)`. The `metadata_json` property and constructor argument were removed, and `event_metadata` is deprecated.

### Per-activity profiler configuration

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Use `torch.profiler.ProfilerActivityConfig` and `torch.profiler.PerformanceMetricsConfig` to configure metrics per activity group. Passing the removed `profiler_metrics` or `profiler_measure_per_kernel` keyword to `_ExperimentalConfig` now raises `TypeError`.

### Cuspy profiler backend

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Use `torch.profiler.CuspyConfig` for the experimental CUDA profiler, or change `_ExperimentalConfig(custom_profiler_config=...)` backend values to `"cuspy"` and `"cuspy_async_export"`. The previous names silently select Kineto, and pending async exports now use `prof.take_pending_cuspy_export()`.

### C++ stack symbolization

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

`TORCH_SHOW_CPP_STACKTRACES=1` and CUDA memory snapshots now default to `dladdr`, which reports library offsets and exported symbols. Set `TORCH_SYMBOLIZE_MODE=addr2line` or `TORCH_DISABLE_ADDR2LINE=0` to recover file and line information.

### CUDA snapshot metadata

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Read `entry.get("internal_metadata") == "mallocWithAddress"` for the allocator tag in `torch.cuda.memory._snapshot()` traces. The separate `user_metadata` field reflects what was set through `torch.cuda.memory._set_memory_metadata`, which now accepts dicts.

### CUDA graph annotations

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Pass `annotation_config={"record_py_stacks": True}` to `torch.cuda.graph` and read kernel launch stacks with `torch.cuda.graph_annotations.get_kernel_py_stacks()` on CUPTI 13.3 or newer. Reset or destroy the graph to release its annotations because `clear_kernel_annotations()` is deprecated.

## Tensor operators and linear algebra

### BF16 cuDNN recurrent networks

*Source batch: 2.10.0-update-2.*

The cuDNN RNN backend now accepts BF16 inputs.

### Grouped and scaled matrix multiplication

*Source batch: 2.10.0-update-2.*

`torch.nn.functional` adds `grouped_mm`, `scaled_mm`, and `scaled_grouped_mm` for grouped or low-precision matrix products. `scaled_mm` supports NVFP4 two-level scaling.

### Random generators for tensor-like sampling

*Source batch: 2.10.0-update-2.*

The `rand*_like` functions accept a `generator` argument, for example `torch.rand_like(x, generator=torch.Generator(device=x.device).manual_seed(7))`.

### Negative indices in `take_along_dim`

*Source batch: 2.10.0-update-2.*

`torch.take_along_dim` accepts negative indices, so index `-1` selects the last element along the chosen dimension.

### Sparse real and complex views

*Source batch: 2.11.0.*

`torch.view_as_real` and `torch.view_as_complex` now accept sparse tensors.

### Linear cross-entropy loss

*Source batch: 2.13.0.*

`torch.nn.LinearCrossEntropyLoss` combines the final linear projection and the cross-entropy loss without materializing the full logits tensor. The reference and chunked `linear_cross_entropy` paths support a `linear_bias` argument. [Module](https://github.com/pytorch/pytorch/pull/181573) · [Bias support](https://github.com/pytorch/pytorch/pull/185129)

### Polar decomposition

*Source batch: 2.14.0.*

Use `u, h = torch.linalg.polar(a)` for matrices with at least as many rows as columns, where `a = u @ h`. Backward is supported on CPU, CUDA, and MPS.

### Positive-definite matrix square roots

*Source batch: 2.14.0.*

Use `root = torch.linalg.matrix_sqrth(a)` for the principal square root of a symmetric or Hermitian positive-definite matrix. It supports batching, autograd, `vmap`, and `torch.compile`.

### Low-precision accelerator FFT

*Source batch: 2.14.0.*

`torch.fft` operations and `torch.stft` accept BF16 on CUDA and FP16 or BF16 on XPU. Native CUDA BF16 FFT requires SM80 or newer and power-of-two transform sizes, with FP32 promotion for unsupported CUDA and XPU cases.

### Batched repeat counts

*Source batch: 2.14.0.*

Under `torch.vmap`, `torch.repeat_interleave` accepts batched `repeats` when you supply a common `output_size` for every example.

### Grid sampling

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

`torch.nn.functional.grid_sample(..., mode="bicubic")` now accepts 5-D input. The operator also adds forward-mode automatic differentiation.
