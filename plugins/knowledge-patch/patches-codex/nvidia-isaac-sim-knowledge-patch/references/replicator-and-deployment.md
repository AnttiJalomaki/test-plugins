# Replicator, synthetic data, and deployment

Each item is scoped to its attributed release or developer build.

## Agent configuration, actors, navigation, and behavior scripting

### Reusable Replicator behaviors

(4.5.0)

The modular behavior-scripting workflow lets synthetic-data pipelines reuse persistent, configurable behaviors.

### Mobile-robot animation

(5.0.0)

Use `isaacsim.anim.robot` to control autonomous mobile robot animations.

### Replicator Agent commands and streaming

(5.0.0)

`isaacsim.replicator.agent` supports custom commands and NavMesh Areas and includes a built-in RTSP writer.

### Actor SDG navigation and settings

(5.1.0)

Actor SDG updated its Navigation Mesh API and removed unused settings. Review Navigation Mesh calls and settings when migrating Actor SDG integrations.

### Replicator Agent controls and serialization

(6.0.0)

Replicator Agent adds behavior-tree actor control, collision triggers, stop and halt behavior, and custom writers. Review existing serialized agent configurations when upgrading because configuration serialization changed.

### Replicator Agent 1.x configuration

(6.0.0-migration)

Move `scene.asset_path` to the required `environment.base_stage_asset_path`, which accepts an Isaac asset-relative path, URL, or absolute path, and validate the migrated config with the Pydantic v2 models. Convert `simulation_length` from 30 FPS frames to `simulation_duration` in seconds (300 frames become 10 seconds), select onboard robot cameras with `camera_prim_paths`, and remove character `filters`.

```yaml
environment:
  base_stage_asset_path: /path/to/scene.usd
simulation_duration: 10.0
```

### Replicator Agent behavior configuration

(6.0.0-migration)

Replace text command files and JSON transition maps with inline YAML `routines` and `triggers`, and move top-level `response`, `event`, and `incident` sections into triggers on actor groups. The UI workflow has three steps after the removal of Generate Random Commands and Save Commands.

### Replicator Agent headless entry point and animation dependency

(6.0.0-migration)

Run headless jobs with `actor_sdg.py` in place of `sdg_scheduler.py` and migrate animation imports and extension dependencies from `omni.anim.people` to `omni.anim.behavior.core`.

### Replicator Agent writer and duration

(4.5.0-update-2)

`IRABasicWriter` supports all Replicator annotators. Configure Simulation Length in frames when migrating agent jobs that previously specified seconds.

### NavMesh rebaking at startup

(5.0.0-update-2)

`isaacsim.app.setup` forces `persistent/exts/omni.anim.navigation.core/navMesh/config/autoRebakeOnChanges` to `false` at startup. Rebake explicitly after scene changes or enable automatic rebaking after the extension starts.

### NavMesh experience settings

(5.1.0-update-2)

`isaacsim.exp.base.kit` supplies `/persistent/exts/omni.anim.navigation.core/navMesh/config/autoRebakeOnChanges` in 5.1. Set overrides in your experience now that `isaacsim.app.setup` has stopped setting it. The release drops `omni.anim.navigation.meshtools` from its dependencies.

### Headless Replicator behaviors

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`isaacsim.replicator.behavior` can now run without the property window. For a custom UI, subscribe to `isaacsim.replicator.behavior.EXPOSED_VARS_CHANGED` to refresh when exposed variables change, as `isaacsim.replicator.behavior.ui` does.

### Behavior-tree JSON generation

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`omni.ai.behavior_tree_gen.core` and `omni.ai.behavior_tree_gen.bridge` generate behavior-tree JSON from natural-language scenario descriptions.

### Replicator Agent character USD

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Store character definitions in the character USD schema to reuse them across scenes, and spawn characters and assign their behaviors through the agent configuration. Replicator Agent and scene captioning can now produce annotated sensor data and captions from the same run.

### Replicator Agent spawn poses

(2026-09-nvidia-isaac-sim-release-notes)

Set explicit spawn positions and orientations in the `isaacsim.replicator.agent` group panels to fix character and robot starting poses. Sensor-group placement is optional.

## Object randomization, incidents, captions, and generation

### Incident generation

(5.0.0)

Use `isaacsim.replicator.incident` to generate box-topple, fire, and fluid-spill events in synthetic scenes.

### Scene captions and spatial graphs

(5.0.0)

`isaacsim.replicator.caption` generates natural-language descriptions of 2D scenes and 3D spatial graphs.

### Replicator Object preview and randomization

(5.0.0)

`isaacsim.replicator.object` provides an embedded preview and a transform-distribution visualizer. Its dependency-randomization examples show how to configure related randomizations.

### Variable object sizes within bins

(4.5.0-update-2)

The Replicator Object bin-pack harmonizer can place instances of the same mutable object at different sizes in a single bin.

### Replicator domain randomization graph IDs

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

With `isaacsim.replicator.experimental.domain_randomization` enabled, OmniGraph node IDs still use the `isaacsim.replicator.domain_randomization` namespace. The implementation provides compatibility bridges for the legacy context, views, and simulation context.

### Replicator Object physics randomization

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

`isaacsim.replicator.object` can randomize mass, friction, and restitution across objects. Its scene-generation strategies now include pyramid stacking and force application in either world or local space.

### FlowUSD incident capture

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

The FlowUSD fire and smoke writer captures volumetric fire and smoke alongside RGB, depth, and semantic-segmentation outputs from `isaacsim.replicator.incident` workflows.

### Replicator Object bin packing

(2026-09-nvidia-isaac-sim-release-notes)

`isaacsim.replicator.object` supports gravity-stable object placement in bins and an optional fill ratio.

### Incident spill segmentation

(2026-09-nvidia-isaac-sim-release-notes)

Semantic-segmentation output from `isaacsim.replicator.incident` now includes spill liquids.

### Scene caption model settings

(2026-09-nvidia-isaac-sim-release-notes)

Configure the caption model in either the `isaacsim.replicator.caption` UI or `CaptionAPI`.

### Scene generation endpoints

(2026-09-nvidia-isaac-sim-release-notes)

`omni.ai.langchain.agent.chat_iro` accepts user-supplied models and endpoints, including self-hosted NIM endpoints.

### Replicator interval filtering

(2026-10-nvidia-isaac-sim-release-notes)

`OgnIntervalFiltering` writes a flat index array to `outputs:indices` and clears it when no environment matches. Update graph consumers that expect nested indices or rely on earlier matches persisting.

### Replicator material buckets

(2026-10-nvidia-isaac-sim-release-notes)

Material-property bucket ranges now use the normal distribution's standard deviation directly. Recheck bucket coverage when reusing an existing randomization configuration.

### Replicator grasp YAML

(2026-10-nvidia-isaac-sim-release-notes)

The loader skips malformed `grasp_phases` entries and reports unknown component names. Check the diagnostics when a configured grasp phase is missing at runtime.

### Deformable data generation

(2026-10-nvidia-isaac-sim-release-notes)

Replicator includes deformable-object synthetic data examples that capture 3D bounding boxes.

### Action and event model configuration

(2026-10-nvidia-isaac-sim-release-notes)

The action and event generation tools can select models automatically or use locally configured models. Credentials can be updated in the application.

## Writers, annotators, capture, and rendering synchronization

### PoseWriter box size

(5.0.0-update-2)

`PoseWriter` now reports oriented bounding-box dimensions. Update downstream consumers that interpreted the size as world-axis-aligned extents.

### Replicator writer initialization

(5.1.0-update-2)

Initialize custom writers with an empty annotator list before adding their annotators.

```python
self.annotators = []
```

### Synthetic Recorder capture state

(5.1.0-update-2)

`isaacsim.replicator.synthetic_recorder` restores the previous capture-on-play setting after recording.

### Synthetic Recorder backend selection

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Use `backend_type` to select Disk or S3 in Synthetic Recorder configurations. The UI's S3 checkbox now switches the actual backend, and the loader still accepts `use_s3` in older configurations.

### Replicator PyTorch output

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`PytorchWriter` and `PytorchListener` in `isaacsim.replicator.writers` are deprecated.

### Replicator Fabric randomization

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Enable `enableWriteToFabric` for Fabric-based randomization and use `wait_for_render=False` to skip waiting for stage synchronization on a capture step.

```python
import omni.replicator.core as rep

rep.orchestrator.step(wait_for_render=False)
```

### Pose writer projection support

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

The pose writer supports `pinholeOpenCV` and `fisheyePolynomial` projection modes. DOPE helper utilities moved into `DOPEWriter`.

### Replicator and async rendering

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

With a Replicator capture pipeline attached, throttling leaves async rendering disabled on timeline pause or stop. Attached annotators keep that behavior in effect between capture steps, even when the orchestrator temporarily reports that it is stopped.

### Pose annotator inputs and empty results

(2026-10-nvidia-isaac-sim-release-notes)

The `Pose` annotator returns an empty result for empty semantic types and accepts extent records with trailing metadata.

## MobilityGen recording, replay, and NuRec scenes

### MobilityGen multisensor recording

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Use `MobilityGenMultiSensorRobot` or `MobilityGenSensorRig` with a YAML `sensor_rig` block scaffolded by `generate_sensor_rigs.py`. Replay renders cameras and reapplies calibration overrides from `sensor_overrides.usda`, while lidar, IMU, and radar are discovered only.

### MobilityGen recording format

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

New recordings use named arrays in `state/common/*.npz` and include the assets needed for replay. Run `migrate_recordings.py` to convert older pickled `.npy` dictionaries.

### MobilityGen NuRec replay

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

MobilityGen detects NuRec stages via `ParticleField` prims and limits replay to RGB output.

(2026-10-nvidia-isaac-sim-release-notes)

NuRec replay honors the requested RGB and depth flags. Set those flags explicitly if a replay must retain the previous RGB-only output.

### USDZ mobility assets

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Both the MobilityGen API and its UI can load USDZ assets.

### NuRec volume detection

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

MobilityGen uses `isaacsim.replicator.nurec_utils` for shared NuRec detection and rendering utilities. Detection now recognizes `OmniNuRecFieldAsset` and `omni:nurec:isNuRecVolume` in addition to the existing particle representation.

### NuRec teleoperation with SPG

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

In the MobilityGen teleoperation UI, the chase viewport for a Sparse Pixel Gaussian scene uses the scene's authored PPISP graph. Enable `omni.rtx.spg` for these scenes because the teleoperation build checks rendering prerequisites and aborts if they are unmet.

### Headless MobilityGen recording

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

Use `RecordingSession` in `isaacsim.replicator.experimental.mobility_gen` to drive scene building and recording from a script. Its extension also exports `collect_input()` to cache a scene for recording by copying `.usdz` intact or collecting `.usd`, `.usda`, and `.usdc` files with their dependencies, which preserves packaged SPG launchers.

### MobilityGen replay controls

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

`replay_directory.py` accepts `--warmup_frames`, `--max_frames`, `--skip_completed`, and `--self_contained`. Replay disables multi-GPU rendering and warns when `render_rt_subframes` is below the recommended value for a NuRec scene.

### MobilityGen segmentation

(2026-10-nvidia-isaac-sim-release-notes)

Instance ID segmentation is separate from semantic segmentation across readers, storage, and legacy recording. Select the stream that corresponds to the labels your consumer expects.

## Installation, containers, streaming, and host compatibility

### Arm deployment

(5.1.0)

Isaac Sim 5.1 adds DGX Spark support and multi-architecture Docker support. Live streaming is unavailable on `aarch64` in this release.

### Rootless containers

(5.1.0)

Isaac Sim containers run as a rootless user by default.

### 6.0.1 installation artifacts

(6.0.0)

The 6.0.0 documentation covers the feature release, and the download matrix lists 6.0.1 as the packaged patch for Linux x86_64, Linux aarch64, and Windows. The separate 2.0.0 WebRTC client is available for those platforms and for macOS x86_64 and aarch64. The 6.0.1 offline asset pack requires all five parts. Verify and combine them before extracting.

### Headless web viewing

(6.0.0)

Use the Docker Compose web viewer for headless deployments where a browser viewer is sufficient. The desktop WebRTC client is optional with this setup.

### Launcher and Nucleus distribution

(6.0.0)

Omniverse Launcher, Nucleus Workstation, and Nucleus Cache were deprecated for removal starting October 1, 2025. Use Enterprise Nucleus Server for Nucleus and Live Sync, and Hub Workstation Cache in place of Nucleus Cache.

### Streaming clients

(5.0.0-update-2)

The Omniverse Streaming Client loses support in 5.0. Isaac Sim 5.0 adds support for live-streaming over the Internet.

### Camera RTSP streaming

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Enable `isaacsim.streaming.rtsp` to stream camera render products over RTSP. It publishes the rendered frames via a Replicator writer backed by `omni.kit.livestream.rtsp`.

### Container streaming on DGX Spark

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

The containers now support live streaming on DGX Spark. Deployments can run multiple Isaac Sim instances on one host and configure the signaling and stream ports through environment variables.

### Container extension hot reload

(2026-09-nvidia-isaac-sim-release-notes)

Container development supports opt-in hot reload for bind-mounted Python extensions. [Container hot-reload setup](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_container.html#isaac-sim-container-ext-hot-reload)

### Container shader cache

(2026-09-nvidia-isaac-sim-release-notes)

The container setup includes a persistent Kit shader-cache mount for reuse across runs.

### Docker Compose WebRTC viewer

(2026-09-nvidia-isaac-sim-release-notes)

The Compose viewer now uses the React-based Omniverse Web SDK sample.

### Linux compatibility

(2026-10-nvidia-isaac-sim-release-notes)

Conda environments require a libstdc++ that provides `CXXABI_1.3.15`. Ubuntu 22.04 is supported in 6.2 and is marked for removal in a future release.

### Newton WebRTC streaming

(2026-10-nvidia-isaac-sim-release-notes)

Use the Newton WebRTC streaming launcher or set `ISAACSIM_PHYSICS_ENGINE=newton` for Docker Compose. Compose defaults to PhysX.

```bash
ISAACSIM_PHYSICS_ENGINE=newton docker compose up
```

## Bundled packages and explicit dependencies

### Bundled ML package versions

(4.5.0-update-2)

The CUDA 11.8 package set contains `torch==2.5.1+cu118`, `torchvision==0.20.1+cu118`, and `torchaudio==2.5.0+cu118`, with NCCL 2.20.5 for CUDA 11.

### Bundled ML environment

(5.0.0-update-2)

The 5.0 ML archive uses PyTorch `2.7.0+cu128` and no longer bundles `gymnasium`. Declare `gymnasium` separately if your workflow imports it.

### Bundled Python packages

(5.1.0-update-2)

The core archive removes `numpy-quaternion`, `selenium`, `construct`, `nvsmi`, and `plotly` and pins `osqp==0.6.7.post3`. Jinja2 and `typing-extensions` come from `omni.kit.pip_archive`, and the ARM64 ML archive uses SymPy 1.13.3.

### PyTorch archive dependency

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`omni.isaac.ml_archive` is deprecated, so install PyTorch directly or explicitly enable the archive if your application still relies on it. Its bundled versions are `torch==2.11.0+cu128`, `torchvision==0.26.0+cu128`, and `torchaudio==2.11.0+cu128`.

### Early Developer Release PyTorch archive

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

For this build, `omni.isaac.ml_archive` bundles `torch==2.10.0+cu128`, `torchaudio==2.10.0+cu128`, and `torchvision==0.25.0+cu128`.

### Newton and video codec dependencies

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

The Newton physics and tensor extensions use `newton` 1.2.1 in 6.0.1. `omni.pip.compute` 1.9.2 drops `pynvvideocodec==2.1.0`, so declare the codec separately if your extension imports it.
