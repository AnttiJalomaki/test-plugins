---
name: nvidia-isaac-sim-knowledge-patch
description: NVIDIA Isaac Sim
version: "6.2.0"
license: MIT
metadata:
  author: Nevaberry
---


# NVIDIA Isaac Sim Knowledge Patch

Load this skill when migrating Isaac Sim applications, extension dependencies,
robot assets, physics backends, sensor pipelines, synthetic-data workflows,
ROS 2 graphs, or deployment configurations. Use the topic references for full
API details, examples, defaults, and release-specific behavior.

> [!CAUTION]
> Reference items marked **Prerelease** describe Early Developer Release
> guidance that may change before stable release. Preserve that scope when
> applying the guidance.

## Reference index

| Reference | Topics |
| --- | --- |
| [Extensions and core](references/extensions-and-core.md) | Extension replacements, runtime dependencies, application lifecycle, USD utilities, code servers, benchmarks, UI tests |
| [Physics and simulation](references/physics-and-simulation.md) | PhysX and experimental Newton, stepping, callbacks, tensor views, controllers, policies, kinematics, gain tuning, system identification |
| [Sensors and rendering](references/sensors-and-rendering.md) | Sensor migrations, cameras, lidar, radar, acoustic sensors, physics sensors, material authoring, multitick rendering |
| [ROS 2 and deployment](references/ros-and-deployment.md) | Bridge libraries, publisher graphs, Simulation Control, workspaces, UCX, ZeroMQ, containers, streaming |
| [Synthetic data and assets](references/synthetic-data-and-assets.md) | Replicator, MobilityGen, teleoperation, robot import/export, schemas, assembly, Asset Transformer, storage, maps |

## Breaking changes and extension migration

For 6.0 migrations, move code using `isaacsim.core.api`, `isaacsim.core.prims`,
or `isaacsim.core.utils` to `isaacsim.core.experimental.*` and
`isaacsim.core.simulation_manager`. The `omni.isaac.*` compatibility shims are
gone. Replace `isaacsim.asset.browser` with `omni.simready.content.browser`.
The release also removes `isaacsim.app.selector`, `isaacsim.benchmark.examples`,
and `isaacsim.replicator.scene_blox`.

Use the repository template generator in place of the deprecated
`isaacsim.examples.extension`:

```bash
./repo.sh template new
```

Replace `isaacsim.replicator.mobility_gen` with
`isaacsim.replicator.experimental.mobility_gen` and keep the existing UI
extension if used. Replace `isaacsim.replicator.domain_randomization` with
`isaacsim.replicator.experimental.domain_randomization`. Its OmniGraph node IDs
still use the `isaacsim.replicator.domain_randomization` namespace.

Use `isaacsim.robot.experimental.wheeled_robots` and its companion nodes
extension in place of `isaacsim.robot.wheeled_robots`. Migrate legacy Lula and
motion-generation dependencies to the experimental motion-generation,
cuMotion, and Pink extensions.

For 6.2 applications, remove Cortex imports, sample dependencies, and menu
integrations. Replace `RMPflowCortex` with a supported policy such as `RMPflow`
or the UR10 `RMPflowSuction`, and sequence actions in the application.

The legacy `PolicyController` and articulation-owning classes in
`isaacsim.robot.policy.examples` raise `RuntimeError` when constructed in 6.1.
Replace them with `PolicySpec`, `RobotPolicyRunner`, and the matching bundled
policy specification. Import Robot Poser kinematics, math, and inverse
kinematics APIs from `isaacsim.robot.poser`; they were removed from
`isaacsim.robot.schema`.

Update downstream Isaac Sim C++ includes from `.h` to `.hpp` for 6.1, and use
supported package-root exports for cross-extension Python imports. In 6.2,
the URDF exporter and URDF/MJCF importers ship in `isaacsim-asset`; controllers,
cuMotion, and experimental motion generation ship in `isaacsim-robot-motion`
and retain their public import paths.

## Sensor API and data migrations

For 6.0, migrate `isaacsim.sensors.camera` and legacy RTX sensor calls to
`isaacsim.sensors.experimental.rtx`, and legacy physics sensor calls to
`isaacsim.sensors.experimental.physics`. Scenes using JSON-configured Camera
prims as RTX sensors must switch to OmniSensor prims and the experimental RTX
API because the Camera-prim path was removed.

Author cameras with `RtxCamera` and acquire frames with `CameraSensor`.
Replace `frequency` or `dt` with `tick_rate` in hertz, use N×3 `positions` and
`translations` and N×4 `orientations`, and replace `add_*_to_frame()` and
`get_current_frame()` with explicit annotators and `get_data()`.

```python
from isaacsim.sensors.experimental.rtx import CameraSensor, RtxCamera

camera = RtxCamera('/World/Camera', tick_rate=30.0, translations=[[0.0, 0.0, 1.0]])
sensor = CameraSensor(camera, resolution=(640, 480), annotators=['rgb'])
data, info = sensor.get_data('rgb')
```

Replace `IsaacSensorCreateRtxLidar`, `IsaacSensorCreateRtxRadar`, and
`IsaacSensorCreateRtxUltrasonic` with `Lidar.create()`, `Radar.create()`, and
`Acoustic.create()` and pass their results to `LidarSensor`, `RadarSensor`,
and `AcousticSensor`, respectively. For `LidarRtx` migration, pass
`config_file_name` as `config` and drop the legacy `name` argument.

Use the simulation timeline in place of the RTX wrapper's `initialize()`,
`pause()`, `resume()`, and `is_paused()` methods. Replace
`enable_visualization()` with the `draw-point-cloud` writer, and keep
`isaacsim.sensors.rtx.nodes` available for the active point-cloud annotator.

Motion BVH is enabled by default for RTX lidar and radar in 5.0 and disabled
by default for RTX sensors in 5.1. Enable it explicitly when needed; RTX radar
Doppler measurements require Motion BVH. With multitick, the lidar creation
command defaults `omni:sensor:Core:accumulateOutputs` to `True` and
`omni:sensor:Core:skipDroppingInvalidPoints` to `False`. Opt in to retaining
invalid returns when the consumer depends on them.

For 6.1 IMU code, remove deprecated `read_gravity` inputs on
`IMUSensor.get_sensor_reading()` and `IMUSensor.get_data()` and the `readGravity`
OmniGraph input; consume the reported specific force. Construct a new
`EffortSensor` for the target joint path in place of deprecated
`EffortSensor.update_dof_name()` and `EffortSensor.change_buffer_size()`.

In 6.2, raycast and joint-state `get_sensor_reading()` returns an owned
snapshot. Call it again to refresh, or use `get_sensor_reading_view()` for a
read-only, zero-copy live buffer. `JointStateSensorReading` fields, including
`time`, are read-only; construct a new reading to change values.

## ROS 2 graphs and transport compatibility

For 6.0 publisher graphs, wire `IsaacComputeTransformTree` outputs into ROS 2
TF and odometry publishers in place of deprecated direct `targetPrims` inputs.
Set `targetPrims` on Isaac Compute Transform Tree and use `parentPrim` to
override the default world frame. Set `prim` on Isaac Read Joint State
(`isaacsim.sensors.physics.nodes`) to the articulation root and wire its
outputs to ROS2 Publish Joint State. The references contain the port mappings.

Use sensor tick rates for acquisition cadence, and set deprecated
`frameSkipCount` and `fullScan` inputs to `0` on ROS 2 sensor helpers. Feed
`ROS2PublishPointCloud` with per-field pointers from
`IsaacExtractRTXSensorPointCloud`. For optional intensity, timestamp, or radial
velocity fields, supply a nonzero pointer and enable the matching `output*` flag.

In 6.2, Simulation Interfaces uses absolute USD prim paths for auto-generated
names. Update clients addressing those names. Core includes, core nodes, and
ROS 2 simulation control prefer robot-schema joint names; replace deprecated
`isaac:nameOverride` with the case-sensitive `isaac:NameOverride` fallback.

Upgrade external UCX peers for 6.2 to Holoscan protocol 2 with the pinned
sensor schemas and shared tensor joint definitions. Legacy Isaac OS wire
codecs are incompatible. At the core level, `timeoutMs=0` polls once and
`g_kUcxInfiniteTimeout` waits indefinitely; publisher nodes clamp zero to
100 ms, while subscriber nodes keep a receive outstanding at zero.

Enable `isaacsim.ros2.control` for an in-process Controller Manager driven by
physics steps. It supports Humble and Jazzy on PhysX and Newton, including
multiple robots, sensors, mimic joints, and generated URDFs. Python launchers
set up the bundled ROS 2 environment automatically in 6.1; pass `--no-ros-env`
to opt out. Update workspace-owned Python launch-file references to XML.

## Asset and synthetic-data compatibility

For Replicator Agent 1.x, move `scene.asset_path` to the required
`environment.base_stage_asset_path` and validate with the Pydantic v2 models.
Convert `simulation_length` from 30 FPS frames to `simulation_duration` in
seconds: 300 frames become 10 seconds. Use `camera_prim_paths` for onboard
robot cameras and remove character `filters`. Replace command files and JSON
transition maps with inline YAML `routines` and `triggers`.

In 6.2, `OgnIntervalFiltering` writes flat indices to `outputs:indices` and
clears them when no environment matches. Material-property bucket ranges use
the normal distribution's standard deviation directly; recheck bucket
coverage when reusing configurations. MobilityGen separates instance ID and
semantic segmentation, and NuRec replay honors the requested RGB and depth flags.

URDF export in 6.2 validates required position and velocity limits before
writing and raises `ValueError` for invalid limits. Continuous joints may omit
both effort and velocity limits. Eligible actuated joints without authored
force limits export `effort=1e6`; passive mimic followers can export zero
independent effort and inherit bounds from the source joint. Author force
limits explicitly if the synthesized effort is unsuitable.

Update robot asset references from `Isaac/Robots/` to
`Isaac/Robots_Multiphysics/` for 6.1. In 6.2, the default and regional roots
and asset-pack downloads point to the 6.2 SimReady catalog. Asset-root startup
checks have a 10-second default timeout, up from 5 seconds.

## Physics and robot control

Use `isaacsim.core.experimental` for engine-neutral physics data. Newton
provides experimental C++ and Python tensor APIs modeled on the PhysX APIs.
Tensor-backed ROS 2 and OmniGraph nodes support Newton alongside PhysX.

For 6.2, set `NewtonSolverOutputConfig` before physics initialization to request
contact-force and articulation solver outputs. Newton model rebuilds invalidate
rigid-body, articulation, and rigid-contact views: `check()` returns `False`.
Recreate an invalid view before using it again.

`ArticulationActuators.from_actuators` preserves supplied group order in 6.2;
sort inputs explicitly if downstream code requires DOF order.
`HolonomicController` defaults to `None` for unlimited speed. Handle `None`
when reading limits and use finite, non-negative limits for speed saturation.

The beta System Identification tools optimize robot simulation parameters in
headless and interactive runs. For 6.2, run system identification in the Isaac
Sim Python environment because the standalone pip wheel was removed. Remove
`runtime.CarbLogHandler` and the Carb logging installation helpers. Set
`simulation.newton.mujoco_substeps` for system-identification runs with stiff drives.

## Multitick acquisition and deployment

Cameras and RTX lidar can render at sensor-specific rates and offsets driven
by physics simulation time. Multitick is the active rendering path across RTX
sensors, ROS 2, UCX, and `SimulationApp`. In 6.2, `RtxCamera` accepts a path
list or regular expression for multiple cameras; pass a single prim to
runtimes requiring a single camera. `TiledCameraSensor` accepts `tick_rate`,
schemas, and attributes, and its `authoring_object` returns the `RtxCamera` wrapper.

Camera gizmos can block RTX sensor rendering. Hide them through
**Show By Type → Cameras** or use this setting, which persists in `user.config.json`:

```bash
./isaac-sim.sh --/persistent/app/viewport/Viewport/Viewport0/scene/cameras/visible=false
```

In 6.1, set `active_cuda_gpus` on `SimulationApp` to select renderer GPUs by
CUDA device order; the default CPU thread limit drops from 32 to 16. Call
`SimulationApp.close()` explicitly when the workflow needs to wait for
Replicator output, since the atexit handler uses `wait_for_replicator=False`.

For 6.2, Conda needs a libstdc++ providing `CXXABI_1.3.15`. Declare and install
`aioboto3` separately if the application imports it. Use the Newton WebRTC
streaming launcher or set the physics engine for Docker Compose; Compose
defaults to PhysX:

```bash
ISAACSIM_PHYSICS_ENGINE=newton docker compose up
```
