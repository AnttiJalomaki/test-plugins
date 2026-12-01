# Distributed Execution, Parallelism, and Cache Topology

Load the sections relevant to the task. Batch attributions identify the
scope of each claim, including defaults and interfaces that change over time.

## Parallel execution and cluster setup

### Asynchronous preparation for elastic expert parallelism

**Source: 0.27.0.**

Elastic expert-parallel deployments can prepare a scaling operation asynchronously. [#47288](https://github.com/vllm-project/vllm/pull/47288)

### CPU distributed timeout

**Source: 0.19-0.22.**

Version 0.22 adds `--cpu-distributed-timeout-seconds` to control the timeout for CPU distributed operations.

### Containerized Ray cluster addresses

**Source: distributed-parallelism.**

Pass the head node's IP to `run_cluster.sh` on every host and set `VLLM_HOST_IP` to that host's own private IP on a network that untrusted parties cannot reach. Keep the helper shells running and start one server with `--distributed-executor-backend ray` from inside a cluster container.

```sh
# Head node
bash examples/ray_serving/run_cluster.sh vllm/vllm-openai "$HEAD_IP" \
  --head "$MODEL_CACHE_DIR" -e VLLM_HOST_IP="$HEAD_IP"

# Worker node
bash examples/ray_serving/run_cluster.sh vllm/vllm-openai "$HEAD_IP" \
  --worker "$MODEL_CACHE_DIR" -e VLLM_HOST_IP="$WORKER_IP"
```

### Data-parallel attention with tensor-parallel experts

**Source: distributed-parallelism.**

MoE deployments can use data parallelism for attention while applying tensor parallelism to the MoE layers.

### Data-parallel placement

**Source: 0.23.0.**

Ray data-parallel placement groups can target specific nodes. RDMA deployments can select the network interface per GPU worker. [#44669](https://github.com/vllm-project/vllm/pull/44669), [#42083](https://github.com/vllm-project/vllm/pull/42083)

### Data-parallel supervisor transport and startup

**Source: 0.23.0.**

The data-parallel supervisor supports TLS. The data-parallel coordinator startup timeout increases to 120 seconds. [#43688](https://github.com/vllm-project/vllm/pull/43688), [#42343](https://github.com/vllm-project/vllm/pull/42343)

### Decode context parallelism compatibility

**Source: 0.23-0.26.**

Decode context parallelism supports hybrid attention. It can also be combined with EAGLE speculative decoding on Tokenspeed MLA backends. [#40996](https://github.com/vllm-project/vllm/pull/40996), [0.26 distributed serving](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#large-scale-serving--distributed)

### Decode context parallelism for MLA

**Source: 0.25.0.**

Decode context parallelism supports both FlashInfer MLA and `FLASHINFER_MLA_SPARSE`. MLA decode can combine decode context parallelism with an FP8 KV cache. [#43729](https://github.com/vllm-project/vllm/pull/43729), [#46076](https://github.com/vllm-project/vllm/pull/46076), [#44044](https://github.com/vllm-project/vllm/pull/44044)

### DeepEP v2 hybrid transport

**Source: 2026-10-vllm-release-notes.**

DeepEP v2 defaults to hybrid NVLink and RDMA transport through `VLLM_DEEPEP_V2_ALLOW_HYBRID_MODE=1`. [#57991](https://github.com/vllm-project/vllm/pull/57991)

### Distributed collectives

**Source: 0.25.0.**

FlashInfer all-reduce defaults to MNNVL on a single node. NCCL symmetric memory also supports AllGather and ReduceScatter. [#47219](https://github.com/vllm-project/vllm/pull/47219), [#47589](https://github.com/vllm-project/vllm/pull/47589), [#46703](https://github.com/vllm-project/vllm/pull/46703)

### Elastic expert parallelism

**Source: 0.15-0.18.**

Version 0.17 adds initial support for changing the GPU count of a running MoE deployment, and 0.18 adds NIXL-EP integration. In 0.18, use `--enable-ep-weight-filter` to skip loading expert weights that belong to other ranks.

### Elastic expert-parallel frontend limit

**Source: 0.19-0.22.**

Version 0.19 caps the number of API server processes at one when elastic expert parallelism is enabled.

### Expert-parallel backend compatibility

**Source: 0.24.0.**

Expert parallelism supports DeepEP v2 and can combine NIXL EP with dual batch overlap. Asynchronous expert-parallel load balancing rejects the NCCL-based load-balancing backend. [#41183](https://github.com/vllm-project/vllm/pull/41183), [#45275](https://github.com/vllm-project/vllm/pull/45275), [#44978](https://github.com/vllm-project/vllm/pull/44978)

### Expert-parallel load balancing

**Source: 0.23.0.**

Expert-parallel load balancing now runs asynchronously by default when enabled. It can also use NIXL for zero-copy transfers. [#43219](https://github.com/vllm-project/vllm/pull/43219), [#41633](https://github.com/vllm-project/vllm/pull/41633)

### External data-parallel serving

**Source: engine-and-openai-server.**

With more than one data-parallel replica, built-in external load-balancing mode requires a MoE model. Use `--data-parallel-rank` to identify the single local rank, or let a multi-node launch with `--data-parallel-external-lb` infer it from the node rank. For dense models behind an external balancer, launch independent servers.

### Fault tolerance configuration

**Source: engine-and-openai-server.**

Enable the engine's fault-tolerance checks with `--enable-fault-tolerance` and select external balancing with `--data-parallel-external-lb` or `--data-parallel-rank`. In Python, passing a dictionary as `EngineArgs.fault_tolerance_config` enables fault tolerance automatically.

### Fault tolerance with external load balancing

**Source: 0.27.0.**

Deployments combining data parallelism and expert parallelism can use the simplified fault-tolerance framework with an external load balancer. [#44428](https://github.com/vllm-project/vllm/pull/44428)

### FlashInfer all-reduce default

**Source: 2026-09-vllm-release-notes.**

CUDA tensor-parallel groups enable FlashInfer all-reduce by default. Start the server with `VLLM_ALLREDUCE_USE_FLASHINFER=0 vllm serve "$MODEL"` to opt out. [#52998](https://github.com/vllm-project/vllm/pull/52998)

### GPUDirect RDMA in Kubernetes

**Source: distributed-parallelism.**

Add `IPC_LOCK` to the serving container and mount a memory-backed `emptyDir` at `/dev/shm`. With `NCCL_DEBUG=TRACE`, `[send] via NET/IB/GDRDMA` confirms GPUDirect RDMA and `[send] via NET/Socket` identifies TCP.

```yaml
spec:
  containers:
    - name: inference
      securityContext:
        capabilities:
          add: ["IPC_LOCK"]
      volumeMounts:
        - name: dshm
          mountPath: /dev/shm
  volumes:
    - name: dshm
      emptyDir:
        medium: Memory
```

### InfiniBand in Ray containers

**Source: parallelism-and-scaling.**

For InfiniBand, append `--privileged -e NCCL_IB_HCA=mlx5` to the arguments of `run_cluster.sh`. Set `NCCL_IB_HCA` to match the adapters on each host.

### Native multi-node launch validation

**Source: engine-and-openai-server.**

For `--nnodes` greater than 1, use `--data-parallel-backend mp` and a zero-based `--node-rank` below `--nnodes`. The node count must evenly divide `data_parallel_size * pipeline_parallel_size * tensor_parallel_size`.

### Native multiprocessing across nodes

**Source: distributed-parallelism.**

Start the same model with matching parallel sizes and the same `--master-addr` on all nodes. Rank 0 serves requests, and worker ranks start with `--headless`.

```sh
# Head node
vllm serve "$MODEL_PATH" --tensor-parallel-size 8 --pipeline-parallel-size 2 \
  --nnodes 2 --node-rank 0 --master-addr "$HEAD_IP"

# Worker node
vllm serve "$MODEL_PATH" --tensor-parallel-size 8 --pipeline-parallel-size 2 \
  --nnodes 2 --node-rank 1 --master-addr "$HEAD_IP" --headless
```

### Offline distributed inference

**Source: 0.7-0.10.**

Version 0.7 introduces SPMD-style offline inference under `torchrun`, and 0.8 adds V1 and `LLM` API compatibility with that launcher. Version 0.9 adds pipeline parallelism support for the multiprocessing executor and `torchrun`.

### P2P connection limits

**Source: 2026-10-vllm-release-notes.**

P2P ZMQ sessions are bounded by `VLLM_P2P_MAX_PEERS` (128), `VLLM_P2P_HANDSHAKE_TIMEOUT_S` (30 seconds), and `VLLM_P2P_IDLE_TIMEOUT_S` (300 seconds) by default. [#51504](https://github.com/vllm-project/vllm/pull/51504)

### Pipeline parallelism for uneven splits

**Source: distributed-parallelism.**

When the model fits on a four-GPU node but tensor parallelism cannot split it evenly, use one pipeline stage per GPU to partition the model by layer.

```sh
vllm serve "$MODEL_PATH" --tensor-parallel-size 1 --pipeline-parallel-size 4
```

### Prefill context parallelism for MLA

**Source: 0.26.0.**

Model Runner V2 supports prefill context parallelism for MLA through virtual batching. [#46570](https://github.com/vllm-project/vllm/pull/46570)

### ROCm quantization and expert parallelism

**Source: 0.25.0.**

QuickReduce supports INT3 quantization. Expert-parallel load balancing supports Quark OCP MXFP4 MoE, and the high-throughput dual-batch-overlap path supports combined data and expert parallelism. [#45666](https://github.com/vllm-project/vllm/pull/45666), [#47220](https://github.com/vllm-project/vllm/pull/47220), [#46990](https://github.com/vllm-project/vllm/pull/46990)

### Ray compiled-graph dependency

**Source: parallelism-and-scaling.**

Install Ray with its `cgraph` extra when setting up the Ray executor.

```sh
pip install "ray[cgraph]"
```

### Ray data parallelism with multiple API servers

**Source: releases-part-002.**

Version 0.22.1 fixes a startup hang in multi-node Ray data-parallel deployments with `num_api_servers > 1` by allocating the Ray data-parallel port up front. [#43864](https://github.com/vllm-project/vllm/pull/43864)

### Ray executor default

**Source: 0.19-0.22.**

Version 0.21 selects RayExecutorV2 by default for deployments that use Ray as their distributed executor.

### Ray placement group dependency

**Source: 2026-10-vllm-release-notes.**

Ray placement groups work with the base Ray installation. [#57648](https://github.com/vllm-project/vllm/pull/57648)

### Sequence parallelism without data parallelism

**Source: 0.25.0.**

Sequence parallelism can now run with data-parallel size 1. [#47070](https://github.com/vllm-project/vllm/pull/47070)

### Tensor parallelism across Ray nodes

**Source: parallelism-and-scaling.**

A single tensor-parallel group can span Ray nodes. For two eight-GPU nodes, set tensor parallelism to 16 and leave pipeline parallelism at its default of 1.

```sh
vllm serve "$MODEL_PATH" --tensor-parallel-size 16 --distributed-executor-backend ray
```

### Vision encoder parallelism fallback

**Source: 0.23-0.26.**

The multimodal vision transformer falls back to data parallelism when tensor parallelism is unavailable. [#49046](https://github.com/vllm-project/vllm/pull/49046)

### XPU sequence parallelism

**Source: 0.23-0.26.**

Version 0.24 adds sequence parallelism on XPU. [#38608](https://github.com/vllm-project/vllm/pull/38608)

## Disaggregated transfer and connectors

### Context parallelism in disaggregated serving

**Source: 2026-09-vllm-release-notes.**

NIXL supports decode context parallelism for disaggregated MLA deployments and prefill context parallelism on prefill producers. Use `--dcp-q-replicate` to enable query replication for decode context parallelism. [#50611](https://github.com/vllm-project/vllm/pull/50611), [#52779](https://github.com/vllm-project/vllm/pull/52779), [#50382](https://github.com/vllm-project/vllm/pull/50382)

### Decode-side KV lookup

**Source: 0.27.0.**

Split prefill and decode deployments can disable KV lookup on the decode side. [#50498](https://github.com/vllm-project/vllm/pull/50498)

### Disaggregated Gated DeltaNet serving

**Source: 0.22.0.**

NIXL supports splitting prefill and decode for Gated DeltaNet models. [#41869](https://github.com/vllm-project/vllm/pull/41869)

### Disaggregated KV cache compatibility

**Source: 0.25.0.**

Disaggregated prefill and decode support a secondary KV cache tier. The Mooncake connector supports Gated DeltaNet and MLA for the architectures covered by the change, and NIXL supports Mamba1 layers. [#42285](https://github.com/vllm-project/vllm/pull/42285), [#46807](https://github.com/vllm-project/vllm/pull/46807), [#45019](https://github.com/vllm-project/vllm/pull/45019)

### Disaggregated KV cache layouts

**Source: 0.11-0.14.**

Version 0.14 lets NIXL use a larger tensor-parallel size on prefill than on decode and supports different KV block sizes and layouts across the two sides. It also lets KV connectors work with multiple KV cache groups in the hybrid allocator.

### Disaggregated KV cache transfer

**Source: 0.7-0.10.**

Version 0.8 supports KV-cache offloading and disaggregated prefill through LMCache, including chunked prefill. Version 0.9 adds NIXL and supports using multiple KV connectors.

### Disaggregated KV transfer

**Source: 0.24.0.**

NIXL can push KV data from prefill workers to decode workers. Mooncake supports pipeline parallelism in disaggregated prefill and decode deployments. [#35264](https://github.com/vllm-project/vllm/pull/35264), [#44528](https://github.com/vllm-project/vllm/pull/44528)

### Disaggregated encoding with Model Runner V2

**Source: 0.28.0.**

V2 can separate encoding, prefill, and decoding into different instances. KV consumers in this setup can omit multimodal embeddings. [#38390](https://github.com/vllm-project/vllm/pull/38390), [#52697](https://github.com/vllm-project/vllm/pull/52697)

### Distributed KV connector layouts

**Source: 0.15-0.18.**

In 0.16, the Mooncake connector moves to a bootstrap-server setup, and NIXL Connector V2 gains a cross-layer KV cache layout.

### Encoder-cache connector lifecycle

**Source: releases-part-002.**

Version 0.23 adds a shutdown API for encoder-cache connectors and supports non-blocking cache lookups. [#42423](https://github.com/vllm-project/vllm/pull/42423), [#41627](https://github.com/vllm-project/vllm/pull/41627)

### Encoder-cache transfer

**Source: 0.23-0.26.**

Encoder-cache connectors support transfer parameters and include a CPU-offloading connector. [#42433](https://github.com/vllm-project/vllm/pull/42433), [#47423](https://github.com/vllm-project/vllm/pull/47423)

### KV transfer failure default

**Source: 0.15-0.18.**

In 0.17, the default KV load failure policy changes from `recompute` to `fail`. Set the policy to `recompute` explicitly to rebuild the missing KV cache after a transfer fails.

### KV transfer parameters on more endpoints

**Source: 0.19-0.22.**

In 0.19, routers for disaggregated prefill and decode can pass `kv_transfer_params` on Messages and Responses requests.

### KV transfer parameters with multiple connectors

**Source: 0.25.0.**

`MultiConnector` merges `kv_transfer_params` from its constituent connectors. Disaggregated serving also exposes usage information. [#46777](https://github.com/vllm-project/vllm/pull/46777), [#42748](https://github.com/vllm-project/vllm/pull/42748)

### MoRIIO routing across parallelism layouts

**Source: 0.27.0.**

MoRIIO can route KV reads between prefill and decode workers that use different tensor-parallel and data-parallel layouts. [#46116](https://github.com/vllm-project/vllm/pull/46116)

### Mooncake Store decode caching

**Source: 2026-09-vllm-release-notes.**

Enable `save_decode_cache` on the Mooncake Store connector to store KV produced during decode. The connector also supports prefix caching with hybrid models under decode context parallelism. [#52466](https://github.com/vllm-project/vllm/pull/52466), [#53324](https://github.com/vllm-project/vllm/pull/53324)

### Mooncake Store groups and tenants

**Source: 0.28.0.**

Mooncake Store supports store groups and tenant IDs. The serving image ships the official Mooncake wheels. [#44956](https://github.com/vllm-project/vllm/pull/44956), [#48069](https://github.com/vllm-project/vllm/pull/48069), [#51067](https://github.com/vllm-project/vllm/pull/51067)

### Multiprocess LMCache connector

**Source: 0.23.0.**

Use the `LMCacheMPConnector` connector type for the new multiprocess LMCache integration. [#42865](https://github.com/vllm-project/vllm/pull/42865)

### NIXL cache compatibility

**Source: 2026-10-vllm-release-notes.**

NIXL supports mixed KV-cache block sizes. TokenSpeed MLA supports block-interleaved decode context parallelism for heterogeneous NIXL disaggregation. [#58860](https://github.com/vllm-project/vllm/pull/58860), [#59462](https://github.com/vllm-project/vllm/pull/59462)

### NIXL disaggregation for hybrid attention and state-space layers

**Source: 0.27.0.**

NIXL can split prefill and decode for hybrid MLA and state-space models. Hybrid deployments can use different KV block sizes on the two sides, and the hybrid MLA and Mamba transfer path supports different tensor-parallel sizes. [#49762](https://github.com/vllm-project/vllm/pull/49762), [#49612](https://github.com/vllm-project/vllm/pull/49612), [#49297](https://github.com/vllm-project/vllm/pull/49297)

### NIXL handshake failures

**Source: 0.22.0.**

NIXL now applies the configured KV load failure policy when the handshake fails. A deployment using the recompute policy can rebuild the missing KV on that path. [#40364](https://github.com/vllm-project/vllm/pull/40364)

### NIXL lease renewal

**Source: 0.22.0.**

NIXL supports a renewal TTL for KV block leases on the prefill server, which controls how long it retains leased blocks after renewal. [#41383](https://github.com/vllm-project/vllm/pull/41383)

### NIXL prefill and decode layouts

**Source: 0.19-0.22.**

Version 0.20 adds disaggregated serving with unequal tensor-parallel sizes for supported state-space models. Version 0.21 upgrades NIXL to 1.x and supports KV transfers in both directions between prefill and decode nodes.

### NIXL push with pipeline-parallel prefill

**Source: 0.23-0.26.**

NIXL push mode supports prefill workers split across pipeline stages. [#45880](https://github.com/vllm-project/vllm/pull/45880)

### NIXL transfer mode compatibility

**Source: 0.28.0.**

NIXL includes the push or pull transfer mode in its compatibility check. Configure the prefill and decode peers with matching modes. [#50620](https://github.com/vllm-project/vllm/pull/50620)

### NIXL transfer role deprecation

**Source: 0.23.0.**

The `NixlConnector` role `kv_both` enters deprecation in this release. [#43874](https://github.com/vllm-project/vllm/pull/43874)

### P2P NCCL connector removal

**Source: 0.24.0.**

Deployments using `P2pNcclConnector` must switch connectors when upgrading because this release removes it. [#44854](https://github.com/vllm-project/vllm/pull/44854)

### Pipeline-parallel KV transfer

**Source: 0.23.0.**

Disaggregated KV connectors can aggregate handshake metadata across pipeline stages and pass connector outputs through intermediate stages. [#43720](https://github.com/vllm-project/vllm/pull/43720)

### XGMI for MoRI transfers

**Source: 0.22.0.**

The MoRI KV connector can use XGMI as a transfer backend on ROCm deployments. [#41753](https://github.com/vllm-project/vllm/pull/41753)

## KV offloading tiers and policies

### CPU offload layout across parallelism configurations

**Source: releases-part-001.**

In 0.28, tiered KV offloading has a canonical CPU layout for offload data that is independent of the serving parallelism configuration. [#48414](https://github.com/vllm-project/vllm/pull/48414)

### Custom KV offloading tiers

**Source: 0.28.0.**

Set `module_path` on a secondary tier to load an out-of-tree tier manager. Secondary tiers can report partial load results when only part of a load succeeds. [#51007](https://github.com/vllm-project/vllm/pull/51007), [#50321](https://github.com/vllm-project/vllm/pull/50321)

### Data-parallel KV tiering

**Source: 0.26.0.**

Tiered KV offloading now accounts for individual replicas in data-parallel deployments. [#47987](https://github.com/vllm-project/vllm/pull/47987)

### Disk offloading with the simple CPU connector

**Source: 0.28.0.**

`SimpleCPUOffloadConnector` can offload KV cache to disk. [#49644](https://github.com/vllm-project/vllm/pull/49644)

### Filesystem KV offloading

**Source: 0.24.0.**

The filesystem tier supports a cache layout independent of the serving parallelism configuration. [#44733](https://github.com/vllm-project/vllm/pull/44733)

### Hybrid and filesystem KV offloading

**Source: 0.19-0.22.**

Version 0.21 integrates KV offloading with the hybrid allocator for sliding-window groups and adds `MooncakeStoreConnector` for distributed KV offloading. Version 0.22 adds a filesystem-backed secondary tier and lets `MooncakeStoreConnector` offload to disk.

### KV cache offloading policies and backends

**Source: 0.15-0.18.**

Version 0.18 can gate CPU cache stores on block reuse frequency, supports offloading multiple KV groups, and adds FlexKV as an offloading backend.

### KV offloading configuration

**Source: 0.23-0.26.**

The object-store secondary tier supports workload identity. Use `blocks_per_chunk` to configure the chunk size for offloading with heterogeneous KV-cache groups. [0.26 engine core](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#engine-core)

### KV offloading extension points

**Source: 0.27.0.**

`CachePolicyFactory` provides pluggable eviction policies for KV offloading. KV events produced through `TieringOffloadingSpec` are self-describing. [#49114](https://github.com/vllm-project/vllm/pull/49114), [#48679](https://github.com/vllm-project/vllm/pull/48679)

### KV offloading layout preference

**Source: 0.22.0.**

KV offloading now prefers the HND cache layout. [#41928](https://github.com/vllm-project/vllm/pull/41928)

### KV offloading tier filters

**Source: 0.27.0.**

Use `TierFilter` and `TierMatcher` for per-request filtering of KV offloading tiers. [#48123](https://github.com/vllm-project/vllm/pull/48123)

### Object-store KV offloading and hybrid allocation

**Source: 0.23.0.**

Tiered KV offloading can use an object store as its secondary tier. The hybrid KV cache allocator is enabled by default for connectors that support it, and KV tiering supports models using that allocator. [#41968](https://github.com/vllm-project/vllm/pull/41968), [#41847](https://github.com/vllm-project/vllm/pull/41847), [#44287](https://github.com/vllm-project/vllm/pull/44287)

### Peer-to-peer KV offloading tier

**Source: 0.27.0.**

Tiered offloading can use a generic peer-to-peer secondary tier that looks up blocks on peers and serves blocks to them. [#48021](https://github.com/vllm-project/vllm/pull/48021)

### Peer-to-peer offloading defaults

**Source: 0.26.0.**

Peer-to-peer KV offloading can take its default host and port from environment variables. [#47636](https://github.com/vllm-project/vllm/pull/47636)

### Selective KV offloading

**Source: 0.23.0.**

Offloading policies can make per-request decisions through `on_new_request`, and the framework exposes an `on_schedule_end()` hook. Offloading can select blocks by token offset, and CPU offloading can skip blocks produced during decode. [#43205](https://github.com/vllm-project/vllm/pull/43205), [#44206](https://github.com/vllm-project/vllm/pull/44206), [#39983](https://github.com/vllm-project/vllm/pull/39983), [#43797](https://github.com/vllm-project/vllm/pull/43797)

## Prefix caching and multimodal reuse

### Block-aligned Mamba prefix caching

**Source: 0.15-0.18.**

In 0.15, run `vllm serve "$MODEL" --enable-prefix-caching --mamba-cache-mode align` to cache recurrent state at block boundaries on supported Mamba and hybrid architectures. Version 0.17 adds speculative decoding in this mode.

### Cache salts in scoring and embeddings

**Source: 2026-10-vllm-release-notes.**

Requests to `/generative_scoring` accept `cache_salt`, and chunked `/v1/embeddings` requests now preserve it. [#60841](https://github.com/vllm-project/vllm/pull/60841), [#47696](https://github.com/vllm-project/vllm/pull/47696)

### Chunked prefill for vision-language prompts

**Source: v1-architecture-and-batching.**

V1 supports prefilling the text in a vision-language prompt across multiple scheduling steps. Its encoder cache keeps the vision embeddings available across those steps, so the image only needs to be encoded once for that prefill. [V1 architecture](https://vllm.ai/blog/2025-01-27-v1-alpha-release)

### Deterministic prefix-cache seed

**Source: 2026-09-vllm-release-notes.**

The initial prefix-cache hash (`NONE_HASH`) is deterministic by default. Distributed KV-cache deployments can drop the fixed `PYTHONHASHSEED` used for this purpose. [#51875](https://github.com/vllm-project/vllm/pull/51875)

### Mamba prefix caching default

**Source: 0.28.0.**

Prefix caching is now enabled by default for Mamba models. [#50991](https://github.com/vllm-project/vllm/pull/50991)

### Multimodal cache reuse across requests

**Source: v1-architecture-and-batching.**

V1 can reuse preprocessed media across requests that contain the same input. For KV prefix reuse in a multi-turn conversation, preserve the shared prompt prefix and reuse the same image, since the cache key includes the image hash alongside the token IDs. [V1 architecture](https://vllm.ai/blog/2025-01-27-v1-alpha-release)

### NIXL Mamba prefix caching

**Source: 0.23.0.**

NIXL disaggregated serving adds a Mamba prefix-caching mode. [#42554](https://github.com/vllm-project/vllm/pull/42554)

### Partial KV-cache blocks

**Source: releases-part-001.**

Version 0.27 supports offloading the partial tail of prompts shorter than a cache block. Version 0.28 adds fine-grained prefix matching that can reuse a matching partial tail. [#49502](https://github.com/vllm-project/vllm/pull/49502), [#50507](https://github.com/vllm-project/vllm/pull/50507)

### Partial prefix-cache hits for hybrid models

**Source: 0.23-0.26.**

Hybrid models can reuse partial prefix-cache hits. Full reporting mode reports the blocks reused from the prefix cache. [#46384](https://github.com/vllm-project/vllm/pull/46384), [#45261](https://github.com/vllm-project/vllm/pull/45261)

### Prefix caching and chunked prefill defaults

**Source: engine-and-openai-server.**

Supported hybrid models in the July 28 engine require `--enable-prefix-caching` to opt in. That engine forces prefix caching and chunked prefill off on RISC-V CPUs even if explicitly enabled.

### Prefix-cache retention for SWA and SSM

**Source: 2026-09-vllm-release-notes.**

Replace the deprecated retention environment variable with the CLI argument, for example `--prefix-cache-retention-interval 0`. The default for SWA and SSM models changes from dense retention to `0`, with dense retention automatically restored on hybrid models using EAGLE or MTP. [#52216](https://github.com/vllm-project/vllm/pull/52216), [#55760](https://github.com/vllm-project/vllm/pull/55760), [#55861](https://github.com/vllm-project/vllm/pull/55861)

### Prefix-cache salting on Messages requests

**Source: 0.27.0.**

Include `{"cache_salt":"tenant-specific-salt"}` in a Messages request to place it in a separate prefix-cache namespace. [#49498](https://github.com/vllm-project/vllm/pull/49498)

### Removed Mamba cache mode

**Source: 2026-10-vllm-release-notes.**

`--mamba-cache-mode all` now fails validation. [#58997](https://github.com/vllm-project/vllm/pull/58997)

### Request cache isolation

**Source: 0.7-0.10.**

Version 0.9 introduces prefix-cache salting so requests share cached prefixes only within the same salt. Version 0.10 accepts `cache_salt` on Completions and Responses requests and adds a SHA-256 plus CBOR hash option for reproducible prefix-cache keys.

## Cache layout, specifications, and capacity

### BF16 state-space cache

**Source: 0.22.0.**

The state-space model cache now supports BF16. [#41680](https://github.com/vllm-project/vllm/pull/41680)

### CPU KV cache sizing

**Source: 0.24.0.**

CPU KV cache sizing now accounts for the process's cgroup memory limit. [#45086](https://github.com/vllm-project/vllm/pull/45086)

### Cross-layer KV layout for MLA

**Source: 0.23-0.26.**

Version 0.24 restores support for the cross-layer KV cache layout with MLA. [#45111](https://github.com/vllm-project/vllm/pull/45111)

### Custom KV cache specifications

**Source: 0.23.0.**

KV cache extensions can provide pluggable `KVCacheSpec` implementations. [#37505](https://github.com/vllm-project/vllm/pull/37505)

### KV-cache layout for attention backends

**Source: 0.26.0.**

The shared KV-cache layout packs K and V into the content dimension. Custom attention backends using the shared layout must read and write both there. [#44455](https://github.com/vllm-project/vllm/pull/44455)

### Startup KV-cache capacity

**Source: distributed-parallelism.**

`GPU KV cache size` reports the number of tokens the GPU cache can hold. `Maximum concurrency for N tokens per request` estimates how many requests fit at the configured maximum sequence length, `ModelConfig.max_model_len`.

### XPU KV-cache layout

**Source: 0.26.0.**

XPU attention supports the `HND` KV-cache layout. [#47975](https://github.com/vllm-project/vllm/pull/47975)

## Cache metrics and events

### KV cache event metadata

**Source: 0.22.0.**

KV cache events now expose cache metadata to event consumers. [#40984](https://github.com/vllm-project/vllm/pull/40984)

### KV offloading metrics and events

**Source: 0.23-0.26.**

KV offloading exposes metrics with separate CPU cache usage gauges for reads and writes. Event consumers can receive `BlockStored` events from the offloading tiers. [#45958](https://github.com/vllm-project/vllm/pull/45958), [0.26 engine core](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#engine-core)

### KV offloading metrics rename

**Source: 0.28.0.**

Update monitoring queries from `kv_offload_tiering_block_queries` and `kv_offload_tiering_block_hits` to `kv_offload_tiering_chunk_queries` and `kv_offload_tiering_chunk_hits`. These counters now use chunks as their unit. [#52812](https://github.com/vllm-project/vllm/pull/52812)

### KV transfer accounting

**Source: 0.23.0.**

`iteration_tokens_total` excludes tokens transferred by KV connectors. [#43346](https://github.com/vllm-project/vllm/pull/43346)

### Tier lookup latency metrics

**Source: 0.26.0.**

Tiered KV offloading reports synchronous and asynchronous lookup delays in separate histograms. [#47679](https://github.com/vllm-project/vllm/pull/47679)
