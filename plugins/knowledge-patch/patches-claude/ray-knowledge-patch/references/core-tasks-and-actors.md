# Core Tasks and Actors

## API and dependency migration

### Local mode removed (2.55.0)

Ray removed support for `ray.init(local_mode=True)`.

### Ray Core API migration (2.56.0)

`DAGNode.execute()` is deprecated. `ray.put()` removes its experimental `_owner` argument.

### Pydantic and announced dependency minimums

**Planned Pydantic V1 removal (2.53.0).**

The release notes identify 2.56.0 as the planned first release without Pydantic V1 support.

**Dependency compatibility (2.56.0).**

Ray 2.56.0 requires Pydantic V2. The release notes announce minimums for 2.57.0 of NumPy 2.1, protobuf 5.26, pandas 2.2.3, PyArrow 18.0.0, Pydantic 2.9, grpcio 1.66, and SciPy 1.14.1.

## Actor calls, typing, cancellation, and generators

### Static typing for actor handles

Wrap the class with `ray.remote(MyClass)` to preserve its type, and mark methods with `@ray.method` so type checkers can infer remote call signatures. Annotate the wrapped class as `ActorClass[MyClass]` and the handle as `ActorProxy[MyClass]`, both from `ray.actor`.

```python
import ray
from ray.actor import ActorClass, ActorProxy

class Calculator:
    @ray.method
    def double(self, value: int) -> int:
        return 2 * value

CalculatorActor: ActorClass[Calculator] = ray.remote(Calculator)
calculator: ActorProxy[Calculator] = CalculatorActor.remote()
result: ray.ObjectRef[int] = calculator.double.remote(21)
print(ray.get(result))
```

### Actor task ordering by concurrency group (2.55.0)

Ray sequences in-order actor tasks within each concurrency group. Code that needs an order across groups must coordinate it explicitly.

### Synchronous and asynchronous actor cancellation

**Cooperative cancellation in synchronous actors (2.54.0).**

A running synchronous actor method can poll `ray.get_runtime_context().is_canceled()` to detect cancellation and exit.

**Async actor cancellation.**

Calling `ray.cancel(ref)` on a running async actor method requests cancellation of its `asyncio.Task`, which can take effect when the method yields control at an `await`. Calling `ray.get_runtime_context().is_canceled()` inside an async actor task raises `RuntimeError`.

### Running closures on actors (2.57.0)

`__ray_call__` is a `DeveloperAPI` for running a closure on an actor.

### Dead actors in ActorPool

Ray 2.58.0 evicts dead actors from `ActorPool` so later submissions use the remaining actors. [Actor eviction](https://github.com/ray-project/ray/pull/64646)

### Task event setting precedence

An actor method's `enable_task_events` setting overrides the actor's setting, so a call can opt in even when the actor disables reporting. Nested tasks use their own settings, so configure `enable_task_events` on each task whose events you want to suppress.

```python
quiet_calculator = CalculatorActor.options(enable_task_events=False).remote()
result = quiet_calculator.double.options(enable_task_events=True).remote(21)
```

### Async streaming generator backpressure (2.57.0)

Async streaming generators support backpressure. Ray adds actor-level backpressure configuration and a `_num_objects_per_yield` setting.

### Lost streaming generator results (2.58.0)

`ray.get()` fails if an object yielded by a non-restartable streaming generator has been lost.

### Core worker reply thread default (2.53.0)

Core workers now default to two gRPC reply threads. Set `RAY_core_worker_num_server_call_thread` to override the default.

## Resources, isolation, and accelerator scheduling

### Resource isolation and memory pressure

**Custom cgroup path for resource isolation (2.54.0).**

Pass `cgroup_path` to `ray.init()` to select a writable cgroup for Ray resource isolation.

```python
import ray

ray.init(enable_resource_isolation=True, cgroup_path="/sys/fs/cgroup/ray")
```

**Resource isolation and memory pressure (2.55.0).**

Ray resource isolation adds a pressure-based memory monitor, time-based worker termination, and cgroup constraints.

**Worker termination under memory pressure (2.57.0).**

Ray now prefers terminating tasks over actors under memory pressure.

**System cgroup memory reservation (2.56.0-2.57.0).**

The threshold memory monitor logs an error when the system cgroup exceeds its memory reservation. Adjust the reservation with `ray start --system-reserved-memory`.

### In-place raylet resource resizing (2.55.0)

Ray exposes `ResizeRayletResourceInstances` through GCS and its Python client to resize a running raylet's resource instances. The KubeRay provider supports this resize path.

### GPU-domain placement groups (2.56.0)

Placement groups can pack bundles on nodes that share a `ray.io/gpu-domain` label value. This lets a placement group span nodes within a GPU domain.

### Topology-aware scheduling (2.57.0)

Ray Core exposes `topology_strategy` as a public option for topology-aware placement.

### TPU placement groups (2.58.0)

Use `SubslicePlacementGroup` to gang-schedule TPU subslices. `SlicePlacementGroup` now supports single-host TPUs, and Ray accounts for `tpu7x` and multi-core TPU chips.

### Accelerator scheduling support (2.58.0)

Ray Core adds `mps` GPU support and `ZE_AFFINITY_MASK` mapping for GPU assignment. It also adds `gb200` and `gb300` accelerator constants and the `TTNPU` custom resource.

### Experimental Ray Sandbox (2.58.0)

Ray Sandbox runs task and actor code under gVisor and supports running Docker-built images directly. [Sandbox documentation](https://github.com/ray-project/ray/pull/65503)

## Serialization and direct transport

### Zero-copy PyTorch tensor serialization (2.53.0)

Set `RAY_ENABLE_ZERO_COPY_TORCH_TENSORS=1` to enable zero-copy serialization for read-only PyTorch tensors.

### Transport backends, payloads, and memory registration

**Ray Direct Transport backends (2.54.0).**

Ray Direct Transport supports CUDA IPC and lets applications register custom transports at runtime.

**Ray Direct Transport payload support (2.55.0).**

Ray Direct Transport adds support for transfers beyond PyTorch tensors.

**Ray Direct Transport retries and NIXL memory (2.56.0).**

Ray Direct Transport supports retries and exposes `deregister_nixl_memory` to release NIXL memory registrations.

**Ray Direct Transport over LIBFABRIC (2.56.0-2.57.0).**

Ray Direct Transport enables the `LIBFABRIC` backend for NIXL and updates NIXL to 1.2.0.

**NIXL cross-device transfers (2.58.0).**

Ray Direct Transport's NIXL backend supports transferring data across devices.

## Runtime environments and cluster commands

### Excluding files from cluster uploads (2.53.0)

Use a `.rayignore` file to exclude files from cluster uploads. For example, put `local-data/` on its own line to exclude that directory.

### Authenticated runtime environment downloads (2.54.0)

Set `RAY_RUNTIME_ENV_BEARER_TOKEN` for runtime environment downloads that need bearer authentication. HTTP downloads also support redirects.

### Working directory archives (2.56.0)

A remote `runtime_env["working_dir"]` URI can point to a `.tar.gz` archive. The `ray job submit --working-dir` option also accepts local ZIP files and `http://` URLs.

### uv in Ray Client mode (2.55.0)

Ray Client connections now support `uv`.

### Job entrypoint placement labels (2.54.0)

Ray Jobs can use node labels to constrain placement of the job entrypoint.

### Job submission resolver arguments (2.55.0)

Extra keyword arguments passed to `JobSubmissionClient` are forwarded to the cluster information resolver.

### Attaching to a specific cluster node (2.54.0)

Use `ray attach cluster.yaml --ip 10.0.0.7` to attach to a cluster node by IP address.

### Stopping named actors from the CLI (2.54.0)

Use `ray kill-actor --name my_actor --namespace my_namespace` to target a named actor. The command supports graceful and forced shutdown.

### Failure signal handler control for JVM HDFS (2.53.0)

Set `RAY_DISABLE_FAILURE_SIGNAL_HANDLER=1` to disable Ray's failure signal handler when using JVM-backed HDFS.

## Authentication, recovery, and process cleanup

### Dashboard browser request rejection (2.51.2)

The Ray Dashboard’s browser-request filter now rejects requests that carry `Sec-Fetch-*` or other browser-specific headers (CVE-2025-62593).

### Token authentication handling (2.53.0)

Python raises `AuthenticationError` when loading a token fails. The Dashboard accepts `X-Ray-Authorization` as a fallback token header, and the `get-auth-token` CLI no longer requires token mode to be selected.

### Embedded RocksDB for GCS fault tolerance (2.57.0)

Set these variables in the GCS server's environment to persist GCS state with embedded RocksDB. Choose a directory on persistent storage for recovery.

```sh
export RAY_gcs_storage=rocksdb
export RAY_gcs_storage_path=/var/lib/ray/gcs
```

### Ray shutdown and process cleanup (2.57.0)

On `SIGTERM`, `ray start --block` drains the node before shutting down. `process_group_cleanup_enabled` defaults to enabled, and `ray.shutdown()` waits for subprocesses to terminate.

## Observability and platform builds

### OpenTelemetry exporter transport security (2.55.0)

Ray's OpenTelemetry OTLP gRPC exporter supports TLS and mutual TLS configuration.

### Dashboard profiling (2.56.0)

Profiling endpoints are disabled by default. When enabled, the endpoints expose the `py-spy` options `--idle` and `--subprocesses`.

### Task events on the Dashboard head (2.58.0)

Enable `RAY_enable_task_events_to_dashboard_head` when starting the cluster to move task events out of GCS. The State APIs and `ray.timeline()` then read task events from the Dashboard head's in-memory store.

```sh
export RAY_enable_task_events_to_dashboard_head=1
```

### GPU metrics labeled by UUID

Ray 2.58.0 includes the GPU UUID in GPU metric labels, so monitoring queries can distinguish individual devices. [GPU metric labels](https://github.com/ray-project/ray/pull/65113)

### Worker lifecycle events

Ray 2.58.0 adds worker lifecycle events to the event export pipeline. [Event export](https://github.com/ray-project/ray/pull/64887)

### Ray History Server storage root (2.58.0)

Use `STORAGE_ROOT_DIR` in place of `RAY_ROOT_DIR` to configure the Ray History Server's storage root.

### Python, CUDA, wheels, and container images

**Python version and wheel compatibility (2.54.0).**

Ray dropped Python 3.9 support, declares Python 3.10 or later in wheel metadata, and adds experimental Python 3.13 images. `ray-cpp` wheels now use `py3-none` tags without a Python minor version.

**CUDA 13 images (2.55.0).**

Ray adds CUDA 13 builds for the `ray-llm` and core GPU images.

**Python 3.14 builds (2.57.0).**

Ray publishes Python 3.14 wheels and container images. The `ray-extra` image also has a `cu130` variant.

**Windows wheels and Arm64 images (2.58.0).**

Ray builds Windows wheels for Python 3.13 and 3.14. Ray LLM publishes `arm64` container images.
