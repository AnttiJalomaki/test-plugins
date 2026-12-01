# Distributed Training and Checkpointing

## FSDP2 sharding, scheduling, and gradient precision

### Root resharding in FSDP2

*Source batch: 2.8.0-update-2.*

An explicit `fully_shard(model, reshard_after_forward=True)` now reshards the root module after the forward pass. Omitting the option keeps the root unsharded after forward.

### Custom FSDP2 collectives

*Source batch: 2.9.1.*

FSDP2 supports custom all-gather and reduce-scatter implementations in 2.9. `set_allocate_memory_from_process_group` raises an error when used with custom communication hooks.

### Compiling FSDP2 hooks

*Source batch: 2.12.0.*

FSDP2 hooks now require graph breaks when using compiled autograd. Compile the sharded model with `fullgraph=False`, compile the inner model before applying `fully_shard`, or disable compiled autograd for that step.

### FSDP2 mesh placement

*Source batch: 2.12.0.*

FSDP2 supports per-parameter meshes, so separate groups of parameters can shard over different meshes. For DTensor parameters on a full SPMD mesh, `fully_shard` accepts `DataParallelMeshDims` to identify the data-parallel dimensions. [Per-parameter meshes](https://github.com/pytorch/pytorch/pull/173509) · [Full SPMD mesh](https://github.com/pytorch/pytorch/pull/176334)

### FSDP2 reduce-scatter scheduling

*Source batch: 2.13.0.*

Use `FSDPModule.set_separate_reduce_scatter_group` to opt into a dedicated NCCL communicator, allowing reduce-scatter to overlap all-gather. Use `set_reduce_scatter_max_input_buffers` to allow multiple reduce-scatter input buffers to remain in flight. [Communicator](https://github.com/pytorch/pytorch/pull/186335) · [Buffers](https://github.com/pytorch/pytorch/pull/186000)

### FSDP2 forward-mode differentiation

*Source batch: 2.13.0.*

`torch.func.jvp` supports models wrapped with `fully_shard` or `replicate`, including with mixed precision.

### FSDP2 gradient dtype

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

With `MixedPrecisionPolicy(reduce_dtype=None)`, FSDP2 now accumulates and reduces gradients in each parameter’s `grad_dtype`, which defaults to the original parameter dtype. Set `reduce_dtype` explicitly to preserve the previous behavior, for example `MixedPrecisionPolicy(param_dtype=torch.bfloat16, reduce_dtype=torch.bfloat16)` for BF16 accumulation and reduction with FP32 parameters.

### Per-parameter FSDP2 mixed precision

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Pass `param_dtype_override_fn` to `MixedPrecisionPolicy` to choose a compute dtype for individual parameters in a `fully_shard` group while retaining a single all-gather for that group.

### Manual gradient reduction

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

For FSDP2, call `model.set_manual_backward_finalization(True)` before backward and `model.finalize_backward(async_op=True)` afterward to get a `GradientReductionHandle` and overlap the reduction with compute. With DDP, set `ddp.require_manual_backward_finalization = True` and then call `ddp.finalize_backward()` after backward.

### Explicit FSDP2 prefetching

*Source batch: fsdp2-and-float8.*

Set forward and backward prefetch lists on sharded modules to schedule multiple all-gathers in execution order. Call `model.unshard()` before the forward pass to issue the root group's all-gather earlier.

```python
first, second, third = model.layers[:3]
first.set_modules_to_forward_prefetch([second, third])
third.set_modules_to_backward_prefetch([second, first])

model.unshard()
out = model(x)
```

### FSDP1 configuration migration

*Source batch: fsdp2-and-float8.*

Pass the excluded parameters as `ignored_params` to `fully_shard` when migrating FSDP1 `ignored_states`. Migrate `BACKWARD_POST` configurations to FSDP2's pre-backward scheduling.

```python
from torch.distributed.fsdp import fully_shard

fully_shard(model, ignored_params=set(model.head.parameters()))
```

### Tensorwise float8 weight all-gather

*Source batch: fsdp2-and-float8.*

TorchAO float8 linear layers with tensorwise scaling can use FSDP2 float8 weight all-gathers. The same model can run scaled dot-product attention in BF16.

## DeviceMesh and DTensor gradients and debugging

### Flattened DeviceMesh dimensions

*Source batch: 2.10.0-update-2.*

Slicing the root mesh by a dimension created with `_flatten()` now emits a deprecation warning. Keep the returned mesh and use it directly, for example `dp_cp_mesh = mesh_3d["dp", "cp"]._flatten()`.

### `DeviceMesh` process-group initialization

*Source batch: 2.11.0.*

`torch.compile` can trace `DeviceMesh.get_group()` using the groups registered when the mesh is constructed. Call `torch.distributed.init_process_group()` before constructing the mesh or loading a saved DTensor that constructs one.

### `DTensor.to_local()` gradient placement

*Source batch: 2.11.0.*

When `grad_placements` is omitted, `DTensor.to_local()` now gives `Partial` mesh dimensions a `Replicate` placement in backward. Set `dt.to_local(grad_placements=[Partial()])` to retain a `Partial` gradient placement on a one-dimensional mesh.

### DTensor gradients

*Source batch: 2.12.0.*

`DTensor.from_local` accepts `grad_placements` to control the placements used when converting the backward gradient to a local tensor. DTensor redistribution also supports second derivatives.

### Single-process DTensor debugging

*Source batch: 2.10.0-update-2.*

Initialize a fake process group and enter `LocalTensorMode` from `torch.distributed._local_tensor` to simulate multiple DTensor ranks in one process. DTensor operations in the context produce `LocalTensor` objects that hold the per-rank shards. Use `maybe_run_for_local_tensor` for rank-specific logic.

## Stores, collectives, subgroups, and transport

### Prebound sockets with the libuv TCPStore

*Source batch: 2.8.0-update-2.*

`torch.distributed.TCPStore` accepts `master_listen_fd` with `use_libuv=True`. Pass the bound socket's file descriptor when creating the server store.

### Gloo collective coverage

*Source batch: 2.8.0-update-2.*

Gloo process groups now support `torch.distributed.reduce_scatter` and `torch.distributed.ReduceOp.AVG`.

### Noncontiguous distributed gather inputs

*Source batch: 2.9.1.*

Version 2.9.1 fixes a crash in `torch.distributed.gather` triggered by noncontiguous input tensors.

### Shrinking NCCL process groups

*Source batch: 2.10.0-update-2.*

Distributed c10d exposes `shrink_group`, which uses `ncclCommShrink` to create a smaller NCCL process group by excluding ranks.

### Differentiable distributed collectives

*Source batch: 2.11.0.*

Functional collectives now support autograd, so training code can backpropagate through them without wrapping the collectives in custom `torch.autograd.Function` classes.

### Compiled distributed collectives

*Source batch: 2.12.0.*

Calls to `torch.distributed.nn.functional` now raise `RuntimeError` under `torch.compile`. Migrate compiled calls to `torch.distributed._functional_collectives`, which also accepts noncontiguous inputs in 2.12.

```python
import torch
from torch.distributed import _functional_collectives as funcol

@torch.compile
def sum_across_ranks(x, group):
    return funcol.all_reduce(x, reduceOp="sum", group=group)
```

### Gloo all-to-all

*Source batch: 2.12.0.*

`torch.distributed.all_to_all` now supports Gloo process groups.

### Distributed barrier timeouts

*Source batch: 2.12.0.*

Pass `timeout=datetime.timedelta(seconds=30)` to `torch.distributed.barrier()` to set a timeout for that call.

### Single-tensor collective names

*Source batch: 2.13.0.*

Use `dist.all_gather_single(output, input)` and `dist.reduce_scatter_single(output, input)` with `import torch.distributed as dist`. The old `all_gather_into_tensor` and `reduce_scatter_tensor` names now emit `FutureWarning`.

### Subgroups with torchcomms

*Source batch: 2.13.0.*

With the torchcomms distributed backend enabled, `dist.new_group()` goes through `split_group` and raises `NotImplementedError` for options it cannot honor, including `use_local_synchronization=True` and `sort_ranks=False`.

### Custom process group subgroup creation

*Source batch: 2.14.0.*

Custom Python process groups that implement `new_group()` must accept the keyword argument `backend`. `torch.distributed.new_group()` now forwards the resolved backend when delegating to that method.

### Split-group nonmember sentinel

*Source batch: 2.14.0.*

For a rank absent from every split, `torch.distributed.split_group()` now returns `torch.distributed.GroupMember.NON_GROUP_MEMBER`. Replace `is None` membership checks with equality against that sentinel.

### One-sided distributed transport

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

The experimental `torch.distributed._transport` API offers stream-ordered one-sided transfers through NIXL and supports capturing those transfers in a CUDA graph.

### Rank consistency for compiled collectives

*Source batch: compile-and-flexattention.*

When ranks compile independently, a rank-local recompile or divergent compilation decisions can lead to an NCCL timeout. Use `torch._dynamo.mark_unbacked(x, dim)` for a rank-varying dimension whose runtime size must stay out of specialization decisions.

## NCCL, XCCL, and Symmetric Memory

### API-unstable XCCL distributed backend

*Source batch: 2.8.0.*

XCCL supports DDP, FSDP, pipeline parallelism, and tensor parallelism on XPU. PyTorch can select XCCL for XPU devices, or workers launched with `torchrun` can select it explicitly at process-group initialization.

```python
import torch.distributed as dist

dist.init_process_group(backend="xccl")
```

### API-unstable Symmetric Memory programming

*Source batch: 2.9.0.*

Symmetric tensors allocated with the `CUDA` or `NVSHMEM` backend allow GPUs to access one another's memory directly, and the NVSHMEM plugin for Triton lets custom kernels issue puts and gets. `torch.ops.symm_mem` exposes collectives such as `one_shot_all_reduce`, `two_shot_all_reduce_`, and `multimem_all_gather_out`, plus `all_to_all_vdev` and `all_to_all_vdev_2d` for MoE token dispatch and `all_to_all_vdev_2d_offset` for token combination.

### Symmetric Memory allocation controls

*Source batch: 2.10.0-update-2.*

The CUDA Symmetric Memory backend supports memory pools through `get_mem_pool`. Use `set_signal_pad_size` to configure the signal pad size.

### Symmetric Memory group setup

*Source batch: 2.11.0.*

Remove calls to `torch.distributed.symmetric_memory.enable_symm_mem_for_group`. The call is deprecated because Symmetric Memory now obtains the store directly from the process group.

### Symmetric memory for custom operators

*Source batch: 2.13.0.*

Use `lib.register_symm_mem_args()` to declare which operator arguments require symmetric-memory allocation. On ROCm, symmetric memory now also supports rocSHMEM operations from Triton. [Argument registration](https://github.com/pytorch/pytorch/pull/173513) · [rocSHMEM integration](https://github.com/pytorch/pytorch/pull/178658)

### Distributed NCCL backend selection

*Source batch: 2.14.0.*

Select the experimental `nccl2` explicitly with `torch.distributed.init_process_group(backend="nccl2")`, or set `TORCH_DIST_USE_NCCL2=1` to select it through `backend="nccl"`. `nccl2` supports eager communicator splitting, in-place reconfiguration, and one-sided windows, while `nccl-legacy` selects the original backend explicitly and `nccl-lazy` creates per-peer point-to-point communicators on demand.

### NCCL backend default

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

The new default `nccl` implementation eagerly initializes each group on one CUDA device, using `device_id` or `LOCAL_RANK` modulo the device count, with global rank as the fallback when `LOCAL_RANK` is unset. To roll back temporarily in 2.15, select `nccl-legacy` or set `TORCH_DIST_USE_NCCL2=0` on every rank before group creation.

### Asynchronous NCCL all-gather

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

With the new `nccl` backend, `all_gather(..., async_op=True).get_future()` resolves to the list of per-rank tensors. Read the supplied output list after completion to work with either backend.

### Lazy NCCL communicator initialization

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Create `options = torch.distributed.ProcessGroupNCCL.Options()`, set `options.lazy_init = True`, and pass `pg_options=options` when creating an `nccl` or `nccl-lazy` group to defer communicator creation until first use.

### NCCL symmetric windows after pool growth

*Source batch: 2.14.0.*

Segments allocated after `backend.register_mem_pool(pool, symm=True)` are ordinary registered NCCL buffers. To add them to symmetric windows, have all ranks collectively call `backend.deregister_mem_pool(pool)` and then `backend.register_mem_pool(pool, symm=True)` after allocating.

### NCCL symmetric windows after allocation

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

With the new `nccl` backend, `backend.register_mem_pool(pool, symm=True)` now covers segments added after pool registration.

## Pipeline and context parallelism

### Prototype native context parallelism for SDPA

*Source batch: 2.7.0.*

Inside the Context Parallel context, every `torch.nn.functional.scaled_dot_product_attention` call runs with context parallelism. The supported SDPA backends are FlashAttention, memory-efficient attention, and cuDNN attention.

### Context Parallel APIs

*Source batch: 2.10.0-update-2.*

Context Parallel moves from a context manager to functional APIs and adds a Context Parallel plan for `parallelize_module`. FlexAttention context parallelism uses the `flex_cp_forward` custom op. [Functional API change](https://github.com/pytorch/pytorch/pull/164500)

### Pipeline loss arguments

*Source batch: 2.13.0.*

In a pipeline schedule, pass loss-specific keyword arguments via `schedule.step(inputs, target=targets, loss_kwargs={"token_count": token_count})` when the loss accepts a `token_count` argument.

### Pipeline receive scheduling

*Source batch: 2.13.0.*

Set `overlap_pp_comm=False` on a pipeline schedule to defer each receive until just before its consuming computation. The option defaults to `True` and can help on ROCm when an outstanding receive blocks unrelated compute.

### Pre-split pipeline microbatches

*Source batch: 2.14.0.*

Pass `arg_mbs`, `kwarg_mbs`, and `target_mbs` to pipeline schedules when positional inputs, keyword inputs, or targets are already split into microbatches.

### Pipeline gradient accumulation

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

For a pipeline with FSDP stages, use `schedule.step(..., finalize_gradients=False)` to accumulate across schedule runs and pass `finalize_gradients=True` on the last run.

### Pipeline peer communicators

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Use `torch.distributed.config.pipeline_per_edge_p2p = True` or `TORCH_DISTRIBUTED_PIPELINE_PER_EDGE_P2P=1` to allocate a communicator per directed rank pair. The old `pipeline_per_direction_p2p` attribute raises and `TORCH_DISTRIBUTED_PIPELINE_PER_DIRECTION_P2P` is ignored.

## Distributed checkpoint formats and loading

### API-unstable safetensors support in Distributed Checkpoint

*Source batch: 2.8.0.*

Distributed Checkpoint can save, load, and reshard checkpoints in the safetensors format.

### Checkpointing partially reduced DTensors

*Source batch: 2.10.0-update-2.*

Checkpointing APIs now raise `RuntimeError` on DTensors with a `Partial` placement. Redistribute the tensor to a non-partial placement before checkpointing it.

### Custom tensors in distributed checkpoints

*Source batch: 2.14.0.*

Implement the `CheckpointableTensor` protocol on tensor objects by exposing `global_shape`, `global_offsets`, `local_offsets`, and `local_sizes` so Distributed Checkpoint can save and load their local data.

### Distributed checkpoint compatibility

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Distributed Checkpoint 2.15 records tensor strides in `.metadata`, so `dcp.load` on 2.14 or earlier cannot read checkpoints written by 2.15. Keep older producers when older readers are required, since 2.15 has no legacy write option.

### Filesystem-backed distributed checkpoints

*Source batch: 2026-10-pytorch-pytorch-release-notes.*

Import `FsspecReader` and `FsspecWriter` from `torch.distributed.checkpoint`. `FsspecWriter` now supports `dcp.async_save` via `cache_staged_state_dict`, inserted before `overwrite`, so pass `overwrite` and later options by keyword.

### Loading a full checkpoint into a meta-initialized FSDP2 model

*Source batch: fsdp2-and-float8.*

On each rank, convert the full checkpoint tensors to DTensors using the corresponding sharded entries' mesh and placements. Load with `assign=True` to install the materialized tensors into the model after sharding it on the meta device.

```python
from copy import copy

from torch.distributed.tensor import DTensor, distribute_tensor

sharded_state = copy(full_state_dict)
for name, target in model.state_dict().items():
    if isinstance(target, DTensor) and name in full_state_dict:
        sharded_state[name] = distribute_tensor(
            full_state_dict[name], target.device_mesh, target.placements
        )
model.load_state_dict(sharded_state, assign=True)
```

## Launch configuration and diagnostics

### Distributed debug output directory

*Source batch: 2.11.0.*

The C++ `DebugInfoWriter` writes under `$XDG_CACHE_HOME/torch` when `XDG_CACHE_HOME` is set and falls back to `~/.cache/torch` otherwise.

### `torchrun` rendezvous and shutdown

*Source batch: 2.12.0.*

Single-node `torchrun --nproc-per-node=4 train.py` now uses `c10d` rendezvous with an OS-assigned free port. Pass `--master-port=29500` to retain the old fixed port, and use `--shutdown-timeout` to set the grace period between SIGTERM and SIGKILL.

### Hostnames in `torchrun` logs

*Source batch: 2.14.0.*

Pass `--log-line-prefix-template='[${hostname}] '` to `torchrun` to prefix worker log lines with the hostname. Quote the template so the shell passes `${hostname}` to `torchrun`.
