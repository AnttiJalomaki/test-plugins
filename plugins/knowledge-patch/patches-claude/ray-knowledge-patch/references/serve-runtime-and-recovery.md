# Ray Serve Runtime and Recovery

## API migration and configuration constraints

### Removed Serve environment settings (2.54.0)

Serve removed `RAY_SERVE_DEFAULT_HTTP_HOST`, `RAY_SERVE_DEFAULT_HTTP_PORT`, `RAY_SERVE_DEFAULT_GRPC_PORT`, `RAY_SERVE_HTTP_KEEP_ALIVE_TIMEOUT_S`, `RAY_SERVE_REQUEST_PROCESSING_TIMEOUT_S`, `RAY_SERVE_ENABLE_JSON_LOGGING`, and `RAY_SERVE_ALWAYS_RUN_PROXY_ON_HEAD_NODE`. Configure HTTP, gRPC, and logging through `http_options`, `grpc_options`, and `LoggingConfig`.

### Serve HTTP options migration (2.57.0)

Set `proxy_location` in place of the deprecated `HTTPOptions.location`. A nonzero `HTTPOptions.num_cpus` now raises an error.

### Direct ingress deployment compatibility (2.57.0)

Serve raises an error when an ingress deployment under direct ingress uses a custom request router or `serve.multiplexed`.

### Serve ingress subclass initialization (2.56.0-2.57.0)

Serve raises an error when a subclass of an `@serve.ingress` class defines a synchronous `__init__`.

### Serve protobuf compatibility (2.56.0-2.57.0)

Ray Serve adds protobuf 7 compatibility in 2.56.1.

## Deployment handles, HTTP, and gRPC

### Response chaining and typing

**Chaining deployment-handle calls.**

Pass a `DeploymentResponse` directly as an argument to another deployment handle's `.remote()` call. Await the final response to get the result of the chain.

```python
async def __call__(self, text):
    summary = self.summarizer.summarize.remote(text)
    return await self.translator.translate.remote(summary)
```

**Serve response chains across event loops.**

Ray Serve 2.53.0 fixes a deadlock when awaiting an intermediate `DeploymentResponse` in a chain of deployment calls that spans different event loops. [Response chaining fix](https://github.com/ray-project/ray/pull/59385)

**Serve handle and response typing.**

Ray Serve 2.53.0 improves generic annotations on `DeploymentHandle`, `DeploymentResponse`, and `DeploymentResponseGenerator` so static type checkers can better infer response types. [Serve typing changes](https://github.com/ray-project/ray/pull/59363) · [Generator typing](https://github.com/ray-project/ray/pull/58522)

### Serve handle broadcast (2.56.0-2.57.0)

A Serve deployment handle can broadcast a call to the deployment's replicas.

### Multiple methods per Serve route

Ray Serve 2.53.0 supports route matching for multiple HTTP methods on a single path, such as `GET` and `PUT`. [Route matching](https://github.com/ray-project/ray/pull/58927)

### Inherited methods in FastAPI ingress

Ray Serve 2.53.0 handles inherited methods in FastAPI class-based views, allowing an ingress class to inherit endpoint methods from a base class. [Inherited method support](https://github.com/ray-project/ray/pull/59410)

### Serve deployment wrapper metadata

Ray Serve 2.53.0 preserves the original class's `__qualname__`, `__module__`, `__doc__`, and `__annotations__` on deployment wrappers from decorators such as `@serve.ingress`. [Class metadata](https://github.com/ray-project/ray/pull/58478)

### HTTP and gRPC errors

**HTTP errors from deployments.**

An unhandled deployment exception returns HTTP 500 with traceback information. The replica can continue to serve subsequent requests.

**Serve gRPC errors (2.54.0).**

If a deployment sets a gRPC status code on the context and then raises, the client receives that status code. Error messages are limited to 4 KB.

### Bidirectional gRPC streaming in Serve (2.55.0)

Serve exposes public client APIs for end-to-end bidirectional gRPC streaming, so clients and deployments can both stream messages on the same RPC.

### Serve HTTP request lifecycle (2.56.0)

The HTTP proxy supports per-request timeouts and detects client disconnects. Forwarding request bodies to custom ingress routers requires explicit opt-in.

### Serve backpressure responses (2.58.0)

Serve lets you configure the HTTP status code and `Retry-After` header returned when backpressure rejects a request. [Status code](https://github.com/ray-project/ray/pull/65193) · [Retry header](https://github.com/ray-project/ray/pull/65319)

### Serve replica token authentication (2.58.0)

With token authentication enabled, requests to a replica's `ASGIService` must present a valid token.

## Ingress, HAProxy, and request routing

### HAProxy installation, binary selection, and ports

**HAProxy ingress in Serve (2.55.0).**

Serve supports HAProxy-based ingress with a fallback proxy and configurable load-balancing settings.

**HAProxy binary and stats port (2.56.0).**

Enable experimental support for the `ray-haproxy` package with `RAY_SERVE_EXPERIMENTAL_PIP_HAPROXY=1`. Serve looks for the bundled binary before `RAY_SERVE_HAPROXY_BINARY_PATH` and uses `RAY_SERVE_HAPROXY_STATS_PORT` to configure the statistics port.

**HAProxy package and default binary (2.57.0).**

The `ray[serve]` extra includes `ray-haproxy`, which supplies the default HAProxy binary. Ray images no longer compile the binary from source.

**HAProxy port quarantine (2.56.0-2.57.0).**

The default `RAY_SERVE_PORT_QUARANTINE_S` now follows HAProxy's `hard-stop-after` setting plus a margin.

### Serve request routing (2.56.0)

Serve supports custom ingress routers with HAProxy and exposes `choose_replica()` and `dispatch()` on deployment handles to separate replica selection from dispatch, with replica-side slot reservation. Serve adds experimental round-robin routing, `ConsistentHashRouter` for session affinity, and `CapacityQueueRouter` for token-based capacity scheduling.

### Serve replica selection metadata (2.56.0-2.57.0)

Serve exposes per-replica metadata through a hook on `ReplicaSelection`, making it available to callers after replica selection.

### Ingress router fallback (2.56.0-2.57.0)

Serve sends ingress-router requests through the fallback proxy when the pinned replica cannot be used.

### HAProxy ingress protocol support (2.57.0)

HAProxy direct ingress supports gRPC streaming, unary RPC metrics, and custom request IDs. HAProxy ingress also supports `root_path`.

### Serve root paths with Uvicorn

Ray Serve 2.54.0 honors `root_path` with Uvicorn 0.26.0 and later, so deployments can keep their configured URL prefix when upgrading Uvicorn. [Root path compatibility](https://github.com/ray-project/ray/pull/57555)

### Direct ingress listening address

In Ray Serve 2.56.0, direct ingress listens on `0.0.0.0` so HAProxy can route to replicas on other nodes. [Ingress binding](https://github.com/ray-project/ray/pull/62515)

### Serve ingress router scaling (2.58.0)

Serve supports scaling ingress request router replicas per proxy node. [Scaling change](https://github.com/ray-project/ray/pull/64724)

## Autoscaling, placement, and batching

### External Serve autoscaling (2.53.0)

Set `external_scaler_enabled` on a Serve application to let an external autoscaler control replica counts.

```yaml
applications:
  - name: inference
    import_path: app:deployment
    external_scaler_enabled: true
```

### Custom autoscaling policies

**Stateful Serve autoscaling policies (2.53.0).**

Custom application-level autoscaling policies can carry state across control-loop iterations.

**Standard settings in custom Serve autoscaling policies (2.54.0).**

Decorate a custom policy with `apply_autoscaling_config` to apply Serve's standard autoscaling delays, scaling factors, and replica bounds.

**Class-based Serve autoscaling policies (2.55.0).**

Serve accepts class-based autoscaling policies and supports passing policy parameters through `policy_kwargs`.

### Broker queues and asynchronous inference

**Serve autoscaling from broker queues (2.54.0).**

`TaskConsumer` deployments can scale with pending tasks in Redis or RabbitMQ queues. A `QueueMonitor` actor measures the queue length for the autoscaler.

**Async inference autoscaling (2.55.0).**

`AsyncInferenceAutoscalingPolicy` can account for both in-flight HTTP requests and queued tasks when scaling async inference.

### Serve autoscaling validation (2.54.0)

Set `lookback_period_s` strictly greater than `metrics_interval_s` in the autoscaling config.

### Serve scheduling by node label (2.54.0)

Serve deployments support `label_selector` for replica scheduling and `bundle_label_selector` for placement-group bundle scheduling.

### Serve replica gang scheduling (2.55.0)

Serve can place a group of replicas together for workloads whose replicas depend on each other. Autoscaling, rolling updates, and migration account for replica gangs.

### Serve replica node ranks (2.53.0)

Serve tracks both the node rank and the rank local to the node, which distributed replicas can use to coordinate across and within nodes.

### Downscale order and deployment updates

**Serve downscale order (2.53.0).**

Serve prioritizes stopping the most recently scaled-up replicas during downscale, preserving longer-lived replicas.

**Serve deployment updates (2.56.0).**

Serve preserves replicas on nodes that match the primary label during downscale by stopping replicas on nonmatching nodes first. The deprecated `DeploymentMode` API has been removed.

### Batch sizing and multiplexed model IDs

**Custom Serve batch sizing (2.53.0).**

`@serve.batch` accepts a custom size function. With that function, `max_batch_size` can express a budget such as the total token count across requests.

**Serve batching with model multiplexing (2.54.0).**

Each `@serve.batch` batch contains requests for a single multiplexed model ID.

### Serve replica thread-pool limit (2.54.0)

The default executor on the replica's user-code event loop, used by `asyncio.to_thread()`, is capped by the deployment's `num_cpus`.

## Controller, actor lifecycle, and recovery

### Serve controller configuration (2.56.0)

Use `ControllerOptions` to set the Serve controller's `runtime_env`. Serve also lets operators configure the percentage of replicas updated at a time during a rolling update.

### Deployment-scoped Serve actors (2.55.0)

Serve can configure and manage actors at deployment scope for work shared across a deployment's replicas. The Serve controller manages their lifecycle and checks their health.

### Serve auxiliary actor cleanup

In Ray 2.54.0, deployments can register auxiliary actors with the Serve controller for automatic cleanup when `serve.shutdown()` runs. [Actor registration](https://github.com/ray-project/ray/pull/60067)

### Serve replica garbage collection (2.56.0-2.57.0)

Serve freezes Python's garbage collector by default after initializing a replica. Objects tracked at that point are excluded from later garbage collections.

### Dependency-ordered Serve shutdown (2.58.0)

Serve supports dependency-ordered shutdown so a deployment can finish shutting down before the deployments it calls. [Shutdown change](https://github.com/ray-project/ray/pull/64922)

### Recovery after actor or node failure

Serve replaces failed replicas and restarts failed proxies. When Ray restarts the controller, Serve restores its configuration from GCS, while a node failure can drop live connections and queued requests. Use KubeRay `RayService` for recovery from a full cluster failure.

### Serving during a controller outage

HTTP, gRPC, and `DeploymentHandle` requests can continue during a controller outage. Autoscaling pauses until the controller recovers and resumes with fresh metrics.

### Per-node REST management API

Each Ray cluster node provides a Serve REST API server that can handle management requests for the Serve instance.

### Serve deployment dependency graphs (2.53.0)

The Serve REST API exposes the deployment dependency graph for an application.

## Metrics, tracing, and logs

### Serve autoscaling logs (2.54.0)

The controller emits structured JSON `serve_autoscaling_snapshot` logs for autoscaling-enabled deployments, with duplicate events reduced by a summarizer.

### Serve autoscaling and request metrics

Ray Serve 2.53.0 exports `ray_serve_deployment_target_replicas` and `ray_serve_autoscaling_decision_replicas` to Prometheus to track replica targets and autoscaling decisions. It also exposes batching statistics and router queue latency metrics. [Autoscaling metrics](https://github.com/ray-project/ray/pull/59220) · [Batching metrics](https://github.com/ray-project/ray/pull/59232) · [Router metrics](https://github.com/ray-project/ray/pull/59233)

### Serve controller status endpoint (2.56.0-2.57.0)

The `/api/serve/applications/` endpoint exposes controller health metrics and includes `max_replicas_per_node` in the response.

### Serve controller metric tags (2.56.0-2.57.0)

Set `RAY_SERVE_CONTROLLER_METRICS_INCLUDE_HIGH_CARDINALITY_TAGS` to control whether Serve includes high-cardinality tags in controller metrics.

### Serve gRPC tracing

Ray Serve 2.55.0 propagates trace context across inter-deployment gRPC calls and includes additional attributes for streaming requests. [Trace propagation](https://github.com/ray-project/ray/pull/61089) · [Streaming attributes](https://github.com/ray-project/ray/pull/61451)

### Serve access logs

Ray Serve 2.55.0 adds the client IP address to access logs. [Serve release notes](https://github.com/ray-project/ray/releases/tag/ray-2.55.0)

### YAML export of Serve autoscaling enums

In Ray Serve 2.53.0, `serve build` can serialize autoscaling configurations that use `AggregationFunction` enum values to YAML. [Enum serialization](https://github.com/ray-project/ray/pull/58509)

## LLM API and engine compatibility

### Dependencies, API status, and removed options

**Ray LLM Transformers dependency.**

Ray LLM 2.53.0 updates its `transformers` dependency to version `4.57.3`. [Dependency update](https://github.com/ray-project/ray/pull/58980)

**vLLM structured outputs (2.54.0).**

Ray LLM updates vLLM to 0.15.0 and supports structured outputs while retaining compatibility with `guided_decoding`.

**Ray LLM API stability and vLLM version (2.55.0).**

Ray Data LLM and Ray Serve LLM APIs are now beta. The vLLM integration updates to 0.18.0.

**Ray LLM and vLLM migration (2.56.0).**

Ray LLM updates vLLM to 0.22.0 and removes `guided_decoding`, `truncate_prompt_tokens`, and `build_llm_processor`.

**Serve LLM vLLM compatibility (2.57.0).**

Ray LLM upgrades to vLLM 0.25.1. `VLLMEngineConfig` now identifies cached models by `model_id`.

**Ray LLM vLLM compatibility (2.58.0).**

Ray LLM upgrades its vLLM integration to 0.26.0 and preserves mapping-valued frontend arguments.

### Serve LLM config generator removal (2.57.0)

Serve LLM removes its config generator.

### Ray LLM accelerator types (2.56.0-2.57.0)

Use the `AcceleratorType` alias in place of `GPUType`. Ray LLM now validates `accelerator_type` in CPU-only engine configurations.

### SGLang inference and direct streaming

**SGLang inference engine (2.55.0).**

Ray LLM supports SGLang for streaming chat and completion requests, tokenization and detokenization, and embeddings. It supports multi-GPU tensor and pipeline parallelism.

**SGLang direct streaming (2.57.0).**

Serve LLM uses SGLang's `RayEngine` and serves its native API-compatible app for direct streaming. Direct-streaming mode also exposes `/classify` and `/pooling`.

### Ray LLM tokenization endpoints (2.54.0)

Ray LLM adds `/tokenize` and `/detokenize` for converting between text and token IDs.

### Ray LLM inference control plane (2.54.0)

Ray LLM adds sleep, wakeup, pause, and resume operations. Use `/collective_rpc` to synchronize inference weights during RLHF.

### Ray LLM classification and scoring (2.54.0)

Ray LLM supports classification and scoring models and adds a `pooling` parameter.

## LLM routing, streaming, and model loading

### Ray Serve LLM direct streaming (2.56.0)

Set `RAY_SERVE_LLM_ENABLE_DIRECT_STREAMING=1` to separate token streaming from ingress request handling. Use 2.56.1 or later with body-aware routers such as `PrefixCacheAffinityRouter` to pick up the fix for routing hangs in this mode.

### Ray Serve LLM session affinity (2.56.0)

Set `RAY_SERVE_SESSION_ID_HEADER_KEY` to the name of the HTTP header that carries the session ID for sticky routing.

### KV-cache routing and CPU offload

**Experimental KV-cache-aware routing (2.57.0).**

`KVAwareRouter` and `KVRouterActor` route tokenized requests using replica KV-cache state and prefill and decode token load. Full support is planned for 2.58.

**Serve LLM KV-cache routing with CPU offload (2.58.0).**

The completed KV-aware routing path tokenizes on the `LLMRouter` ingress replica and passes those tokens to the engine. With KV-cache offloading, blocks cached on CPU count toward a replica's cache hit.

### MoRIIO KV connector (2.57.0)

Serve LLM supports MoRIIO as a KV-connector backend for disaggregated prefill and decode. Its vLLM plugin advertises worker IP addresses for cross-node connections.

### Serve LLM engine request IDs (2.56.0-2.57.0)

An explicit `request.request_id` takes precedence over the Serve-generated ID when the request reaches the inference engine.

### Streaming model weights from Blob storage (2.58.0)

Use an `az://` model URI with RunAI Streamer to stream model weights from Blob storage. [Model loading guide](https://github.com/ray-project/ray/pull/64825)

### Serve LLM dashboards

Ray Serve LLM 2.58.0 adds dashboards for KV-cache offloading and reloading and for SGLang engine metrics. [KV cache dashboard](https://github.com/ray-project/ray/pull/65122) · [SGLang dashboard](https://github.com/ray-project/ray/pull/64797)

## LLM placement and capacity

### CPU inference in Serve LLM (2.54.0)

Ray Serve LLM supports serving inference on CPUs.

### Fractional vLLM worker GPUs (2.53.0)

Ray LLM infers `VLLM_RAY_PER_WORKER_GPUS` from fractional placement-group bundles.

### Per-worker placement group bundles (2.55.0)

Set `bundle_per_worker` in the Ray LLM placement group configuration to specify each worker's resource bundle.

### Multi-host TPU inference (2.56.0)

Set `LLMConfig.topology` for multi-host TPU inference. The TPU accelerator now uses per-host placement bundles by default.

### Ray LLM queue settings (2.56.0)

`max_tasks_in_flight_per_actor` is now a first-class config field. The default `max_pending_requests` follows vLLM's GPU-dependent `max_num_seqs`.

### WideEP data-parallel fault tolerance (2.55.0)

Ray LLM supports fault tolerance at the data-parallel group level for WideEP deployments.
