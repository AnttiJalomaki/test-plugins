---
name: nvidia-isaac-sim-knowledge-patch
description: NVIDIA Isaac Sim
version: "6.2.0"
license: MIT
metadata:
  author: Nevaberry
---


# NVIDIA Isaac Sim compatibility guidance

Load this skill when migrating Isaac Sim applications, extension dependencies,
robot assets, sensor pipelines, synthetic-data workflows, or ROS 2 integrations.
Use the topic references for complete API details and release-specific behavior.
Items marked as prerelease in the references retain their developer-build scope.

## Reference index

| Reference | Topics |
| --- | --- |
| [Extensions and Core APIs](references/extensions-and-core-apis.md) | Extension replacements, application lifecycle, simulation timing, USD and Fabric, asset roots, code servers, benchmarks, UI tests |
| [Physics and robotics](references/physics-and-robotics.md) | PhysX and experimental Newton, URDF and MJCF, asset transformation, robot schemas, policies, controllers, gain tuning, teleoperation |
| [Replicator and deployment](references/replicator-and-deployment.md) | Agent configuration, randomization, writers, MobilityGen, NuRec, containers, streaming, bundled dependencies |
| [ROS 2 integration](references/ros2-integration.md) | Bridge libraries, workspaces, TF and joint states, Simulation Interfaces, sensor publishing, UCX, ZeroMQ |
| [RTX sensors and rendering](references/rtx-sensors-and-rendering.md) | Sensor migration, cameras, lidar, radar, acoustic sensors, output processing, materials, physics sensors |

## Breaking changes and deprecations

### Extension and Core API migration

The `omni.isaac.*` compatibility shims are removed in 6.0.
Migrate `isaacsim.core.api`, `isaacsim.core.prims`, and `isaacsim.core.utils`
to `isaacsim.core.experimental.*` and `isaacsim.core.simulation_manager`.
Replace `isaacsim.asset.browser` with `omni.simready.content.browser`.
Use the repository generator instead of the deprecated `isaacsim.examples.extension`:

```bash
./repo.sh template new
```

Replace `isaacsim.replicator.mobility_gen` with
`isaacsim.replicator.experimental.mobility_gen`, retaining the existing UI extension if used.
Replace `isaacsim.replicator.domain_randomization` with
`isaacsim.replicator.experimental.domain_randomization`; its OmniGraph node IDs
still use the `isaacsim.replicator.domain_randomization` namespace.

### Robot policies and packaging

In 6.2, remove Cortex imports, sample dependencies, and menu integrations.
Replace `RMPflowCortex` with a supported policy such as `RMPflow` or the UR10
`RMPflowSuction`, and sequence actions in the application.
The legacy `PolicyController` and articulation-owning classes in
`isaacsim.robot.policy.examples` raise `RuntimeError` with replacement code
when constructed; use `PolicySpec`, `RobotPolicyRunner`, and the matching bundled policy specification.

Update downstream C++ includes from `.h` to `.hpp` and use supported package-root
exports for cross-extension Python imports.
The URDF exporter and URDF and MJCF importers ship in `isaacsim-asset`.
Controllers, cuMotion, and experimental motion generation ship in
`isaacsim-robot-motion` and retain their public import paths.
Declare and install `aioboto3` if your application imports it; it is no longer bundled.

### Camera and RTX sensor migration

Migrate legacy camera and RTX calls to `isaacsim.sensors.experimental.rtx`.
JSON-configured Camera prims used as RTX sensors must switch to OmniSensor prims;
the Camera-prim path was removed in 6.0.
Author cameras with `RtxCamera` and acquire frames with `CameraSensor`.
Replace `frequency` or `dt` with `tick_rate` in hertz, use N×3 positions and
translations and N×4 orientations, and replace legacy frame methods with
explicit annotators and `get_data()`.

```python
from isaacsim.sensors.experimental.rtx import CameraSensor, RtxCamera

camera = RtxCamera('/World/Camera', tick_rate=30.0, translations=[[0.0, 0.0, 1.0]])
sensor = CameraSensor(camera, resolution=(640, 480), annotators=['rgb'])
data, info = sensor.get_data('rgb')
```

Use `Lidar.create()`, `Radar.create()`, and `Acoustic.create()` with their
`LidarSensor`, `RadarSensor`, and `AcousticSensor` runtime wrappers.
Use the simulation timeline in place of wrapper lifecycle methods and the
`draw-point-cloud` writer in place of `enable_visualization()`.
Attach each required RTX lidar annotator or writer explicitly.
Replace removed TiM781 asset references with an asset from the picoScan100 family.

### Physics sensor data and ownership

Use `isaacsim.sensors.experimental.physics` for legacy physics sensor migrations.
Pair `IMU`, `Contact`, and `Raycast` authoring objects with their runtime wrappers.
Use `get_data()` for a dictionary or `get_sensor_reading()` for a raw struct.
Remove deprecated `read_gravity` arguments and the `readGravity` OmniGraph input;
consume the specific force reported by the IMU.
Replace `EffortSensor.update_dof_name()` and `EffortSensor.change_buffer_size()`
by constructing a new `EffortSensor` for the target joint path.

For raycast and joint-state sensors, `get_sensor_reading()` returns an owned snapshot.
Call it again to refresh, or use `get_sensor_reading_view()` for a read-only,
zero-copy live buffer. `JointStateSensorReading` fields, including `time`, are
read-only; construct a new reading when values need to change.

### ROS 2 publisher graphs and entity names

Feed ROS 2 TF and odometry publishers from `IsaacComputeTransformTree` instead
of deprecated direct `targetPrims` inputs. Set `targetPrims` on the compute node
and use `parentPrim` to override its default world frame.
For joint-state publishing, set `prim` on Isaac Read Joint State to the
articulation root and connect its outputs to ROS2 Publish Joint State.
The reference provides the complete port mappings.

Simulation Interfaces uses absolute USD prim paths for auto-generated entity
names in 6.2. Update clients that address entities by those names.
Core includes, core nodes, and ROS 2 simulation control prefer robot-schema
joint names; replace deprecated `isaac:nameOverride` with case-sensitive
`isaac:NameOverride` on joints.
Replace `URDFImportFromROS2Node` with `RobotDefinitionReader` and `URDFImporter`.

### UCX wire compatibility and timeouts

Upgrade external peers to Holoscan protocol 2 with pinned sensor schemas and
shared tensor joint definitions. Legacy Isaac OS wire codecs are incompatible
with the new nodes.
In 6.2, core `timeoutMs=0` polls once and `g_kUcxInfiniteTimeout` waits indefinitely.
Publisher nodes clamp zero to 100 ms; subscriber nodes keep a receive outstanding at zero.
`UCXSubscribeJointCommand` receives asynchronously, allowing the application
to continue running while a connected peer's message queue is empty.

## Common workflows

### Experimental Newton and actuator control

Use `isaacsim.core.experimental` for engine-neutral physics data.
Newton provides experimental C++ and Python tensor APIs modeled on the PhysX APIs.
Pass `backend="newton"` to `omni.physics.tensors.create_simulation_view()`.
Move USD-schema-backed solver properties from `MuJoCoSolverConfig` and
`XPBDSolverConfig` to the Newton physics scene where those config fields were removed.

Set `NewtonSolverOutputConfig` before physics initialization to request contact-force
and articulation solver outputs. After a Newton model rebuild, rigid-body,
articulation, and rigid-contact views return `False` from `check()`; recreate invalid views.
`ArticulationActuators.from_actuators` preserves supplied group order, so sort
inputs explicitly if downstream code requires DOF order.

### URDF export and asset tooling

Export validates required position and velocity limits and raises `ValueError`
for invalid limits. Continuous joints may omit both effort and velocity limits.
Eligible actuated joints without authored force limits export `effort=1e6`;
passive mimic followers can export zero independent effort and inherit source-joint bounds.
Author force limits explicitly if the synthesized effort is unsuitable.

Treat `RuleInterface`'s `args["input_stage"]`, including its session layer, as read-only.
For temporary overrides, open a private `Usd.Stage` from `args["input_stage_path"]`
and author in that stage's session layer. Use `RuleInterface.request_deletion`
to queue removal of a manager-owned working file.
Update robot asset references from `Isaac/Robots/` to `Isaac/Robots_Multiphysics/`.

### Teleoperation, tuning, and controller limits

Teleoperation supports MCAP recording and replay with typed providers for live
and MCAP input. Convert old revolute grasp targets from radians to degrees;
express prismatic targets in stage linear units.
Use the single-arm IK profile for velocity-driven base locomotion; IK resolves
arm joints by name and leaves gripper DOFs to the gripper controls.

Run system identification in the Isaac Sim Python environment because its
standalone pip wheel was removed. Remove uses of `runtime.CarbLogHandler`
and the Carb logging installation helpers.
`HolonomicController` defaults to `None` for unlimited speed; handle `None`
when reading limits and use finite, non-negative limits for speed saturation.

### Replicator configuration and recording

For Agent configuration migration, move `scene.asset_path` to required
`environment.base_stage_asset_path` and validate with the Pydantic v2 models.
Convert `simulation_length` from 30 FPS frames to `simulation_duration` in seconds:
300 frames become 10 seconds. Replace text command files and JSON transition
maps with inline YAML `routines` and `triggers`.

`OgnIntervalFiltering` writes flat `outputs:indices` and clears it when no
environment matches. Update consumers expecting nested or persistent indices.
Material-property bucket ranges use the normal distribution's standard deviation
directly; recheck coverage when reusing configurations.
MobilityGen instance ID segmentation is separate from semantic segmentation.
NuRec replay honors requested RGB and depth flags; set them explicitly to retain RGB-only output.

### Sensor cadence, outputs, and rendering

Multitick lets cameras and RTX lidar render at sensor-specific rates and offsets
driven by physics simulation time. Use sensor tick rates for acquisition cadence
and set deprecated `frameSkipCount` and `fullScan` ROS 2 helper inputs to `0`.
With multitick, control lidar accumulation through `omni:sensor:Core:accumulateOutputs`.
The creation command defaults it to `True` and `omni:sensor:Core:skipDroppingInvalidPoints`
to `False`; opt in when code requires retained invalid returns.
Enable Motion BVH for RTX radar Doppler measurements.

Use the Sensor Processing Graph API to configure RTX non-visual data processing.
Author a visual shader such as `UsdPreviewSurface`, OmniPBR, or OmniGlass before
applying `NonVisualMaterial` to a shaderless material that needs to render visually.
Camera gizmos can block RTX sensor rendering; hide them through **Show By Type → Cameras**:

```bash
./isaac-sim.sh --/persistent/app/viewport/Viewport/Viewport0/scene/cameras/visible=false
```

### Application launch and ROS 2 deployment

Set `active_cuda_gpus` on `SimulationApp` to select renderer GPUs by CUDA device order.
The default CPU thread limit is 16 in 6.1.
Call `SimulationApp.close()` explicitly when the workflow needs to wait for Replicator output.
Python launchers set up bundled ROS 2 automatically; pass `--no-ros-env` to opt out.
Enable `isaacsim.ros2.control` for an in-process Controller Manager driven by physics steps.
It supports Humble and Jazzy on PhysX and Newton.

Use the Docker Compose web viewer for headless deployments where a browser viewer is sufficient.
For Newton streaming, use the Newton WebRTC launcher or set the engine for Compose;
Compose defaults to PhysX:

```bash
ISAACSIM_PHYSICS_ENGINE=newton docker compose up
```
