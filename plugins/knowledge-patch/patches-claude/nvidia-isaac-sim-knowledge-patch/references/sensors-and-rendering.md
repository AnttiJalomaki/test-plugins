# Sensors and Rendering

Use the release attribution beside each item to retain its scope. Items marked Prerelease describe Early Developer Release guidance.

## Sensor API and schema migration

### Codeless sensor schemas

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). The range and Isaac sensor schemas are now codeless, so C++ consumers should use generic USD prim APIs and the tokens in `sensor_tokens.h`. Existing Python wrappers under `omni.isaac.RangeSensorSchema` and `omni.isaac.IsaacSensorSchema` remain available.

### Experimental sensor APIs

**6.0.0**. Migrate `isaacsim.sensors.camera` and legacy RTX sensor calls to `isaacsim.sensors.experimental.rtx`, and legacy physics sensor calls to `isaacsim.sensors.experimental.physics`. Scenes using JSON-configured Camera prims as RTX sensors must switch to OmniSensor prims and the experimental RTX API because the Camera-prim path was removed.

### Legacy RTX sensor JSON tools

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `isaacsim.sensors.rtx` drops its tools for manipulating deprecated JSON sensor configurations. Finish converting custom JSON configurations to USD before moving a workflow that depends on those tools to this build.

### PhysX range and proximity sensors

**4.5.0** (4.5.0-update-2). Migrate `omni.isaac.range_sensor` and `omni.isaac.proximity_sensor` to `isaacsim.sensors.physx`. Rename `ProximitySensor` and `ProximitySensorManager` to `Sensor` and `SensorManager`. The range sensor UI and examples moved to `isaacsim.sensors.physx.ui` and `isaacsim.sensors.physx.examples`, which add LightBeam entries and remove the PhysX ultrasonic entries.

### PhysX sensor migration to physics raycasts

**6.0 sensor migration** (6.0-guide). Isaac Sim 6.0 provides physics raycast migration paths for legacy PhysX Lidar, PhysX Generic Sensor, and PhysX Lightbeam. [PhysX Lidar](https://docs.isaacsim.omniverse.nvidia.com/latest/migration_guides/isaac_sim_6_0/sensors_physx_lidar_to_physics_raycast.html) · [PhysX Generic Sensor](https://docs.isaacsim.omniverse.nvidia.com/latest/migration_guides/isaac_sim_6_0/sensors_physx_generic_to_physics_raycast.html) · [PhysX Lightbeam](https://docs.isaacsim.omniverse.nvidia.com/latest/migration_guides/isaac_sim_6_0/sensors_physx_lightbeam_to_physics_raycast.html)

### Removed ultrasonic sensor schemas

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `UltrasonicArray`, `UltrasonicEmitter`, `UltrasonicFiringGroup`, and `UltrasonicMaterialAPI` were removed.

### Sensor extension split

**4.5.0** (4.5.0-update-2). Replace `omni.isaac.sensor` with the extensions your application uses. `Camera` and `CameraView` are in `isaacsim.sensors.camera`, `ContactSensor`, `ImuSensor`, and `EffortSensor` are in `isaacsim.sensors.physics`, PhysX lidar and LightBeam are in `isaacsim.sensors.physx`, and RTX sensors are in `isaacsim.sensors.rtx`. Sensor menus moved to the corresponding `.ui` extensions.

## Camera authoring, acquisition, and calibration

### Camera annotator data and cleanup

**5.0.0** (5.0.0-update-2). Pass `annotator_device` to `Camera` to select where annotator data is read, and use the option on `Camera.initialize()` to control whether it attaches RGB. Call `destroy()` on `Camera` or `CameraView` when you need to release its resources explicitly.

### Camera annotator names

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The legacy `Camera` attaches `bounding_box_2d_tight_fast`, `bounding_box_2d_loose_fast`, `instance_segmentation_fast`, and `instance_id_segmentation_fast` where the fast annotators are available.

### Camera asset menu names

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). The camera menu takes its models from `isaacsim.sensors.experimental.rtx.SUPPORTED_CAMERA_CONFIGS` and derives the default prim prefix from the USD filename stem. Hyphens and dots become underscores, so scripts using hard-coded paths to menu-created cameras may need updates.

### Camera authoring and acquisition

**6.0.0-migration**. Author the camera with `RtxCamera` and acquire frames with `CameraSensor`. Replace `frequency` or `dt` with `tick_rate` in hertz, pass N×3 `positions` and `translations` and N×4 `orientations`, and replace `add_*_to_frame()` and `get_current_frame()` with explicit annotators and `get_data()`.

```python
from isaacsim.sensors.experimental.rtx import CameraSensor, RtxCamera

camera = RtxCamera('/World/Camera', tick_rate=30.0, translations=[[0.0, 0.0, 1.0]])
sensor = CameraSensor(camera, resolution=(640, 480), annotators=['rgb'])
data, info = sensor.get_data('rgb')
```

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Use a path list or regular expression with `RtxCamera` to author or wrap multiple Camera prims. Pass a single prim to runtimes that require a single camera.

### Camera distortion and projection

**5.0.0**. The Camera API supports native OpenCV pinhole and fisheye lens-distortion models.

**6.0.0-migration**. Replace the legacy fisheye polynomial setters with the OpenCV fisheye or pinhole USD lens-distortion schema.

**5.0.0** (5.0.0-update-2). `Camera` defaults to pinhole projection and no longer authors `OmniLensDistortionFthetaAPI` by default. Aperture checks enforce square pixels, so check both aperture dimensions when migrating a calibrated camera.

**5.1.0** (5.1.0-update-2). `Camera.set_opencv_pinhole_properties()` and `Camera.set_opencv_fisheye_properties()` set the USD `imageSize` attribute from the camera resolution.

### Camera placement and calibration

**5.0.0**. `isaacsim.sensors.rtx.placement` uses scene layout and coverage to place and calibrate cameras.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `isaacsim.sensors.rtx.placement` can randomize maximum-coverage camera placements. `isaacsim.sensors.rtx.calibration` exposes camera intrinsics and extrinsics and visualizes field-of-view coverage.

### Camera point-cloud output

**5.0.0** (5.0.0-update-2). `Camera.get_pointcloud()` can return points in camera or world coordinates and uses the `pointcloud` annotator when attached. The depth fallback uses a half-pixel offset, and CUDA point-cloud data retains its leading singleton dimension `(1, N, 3)`.

### Depth camera authoring and compatibility

**5.0.0**. `SingleViewDepthSensor` supports tunable depth noise.

**6.0.0-migration**. Replace `SingleViewDepthSensor` with `SingleViewDepthCameraSensor(RtxCamera.create(...), annotators=[...])`.

**5.0.0** (5.0.0-update-2). Use `SingleViewDepthSensorAsset` for USD camera assets with template render products. It creates the corresponding `SingleViewDepthSensor` objects and their render products.

**5.1.0** (5.1.0-update-2). `SingleViewDepthSensorAsset` honors its position, orientation, and translation at construction. Its `initialize()` validates depth sensor attributes before writing them to render-product prims.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The Early Developer Release notes name `isaacsim.sensors.experimental.camera` as the replacement for `isaacsim.sensors.camera`. Author `omni:rtx:post:depthSensor:outlierRemovalEnabled` as a boolean and read `CameraView.get_data()` resolution in `(width, height)` order.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). `SingleViewDepthSensor` can wrap a depth sensor backed by an existing, user-defined render product.

### Legacy camera and IMU frame checks

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). In 6.0.0 GA, `Camera.get_dt()` returns `0.0` when the rendering frequency is unknown, and `Camera.attach_annotator()` requires an initialized camera. Legacy `IMUSensor.get_current_frame()` now includes an `is_valid` field.

### Sensor types and camera ISP

**6.0.0**. The release adds structured-light cameras and an RTX acoustic sensor. Author camera ISP configuration directly in USD.

### Tiled camera acquisition

**6.0.0-migration**. Replace `CameraView`'s `prim_paths_expr` and `output_annotators` with `TiledCameraSensor`'s explicit `paths` list and `annotators`. `TiledCameraSensor` also accepts an experimental Core camera object.

```python
from isaacsim.sensors.experimental.rtx import RtxCamera, TiledCameraSensor

paths = ['/World/env_0/Camera', '/World/env_1/Camera']
RtxCamera(paths[0], positions=[[0.0, 0.0, 5.0]])
RtxCamera(paths[1], positions=[[2.0, 0.0, 5.0]])
tiled = TiledCameraSensor(paths=paths, resolution=(256, 256), annotators=['rgb'])
data, info = tiled.get_data('rgb', tiled=True)
```

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). `TiledCameraSensor` accepts `tick_rate`, schemas, and attributes, and its `authoring_object` now returns the `RtxCamera` wrapper.

```python
from isaacsim.sensors.experimental.rtx import TiledCameraSensor

tiled = TiledCameraSensor(
    paths=["/World/Camera0", "/World/Camera1"],
    resolution=(256, 256),
    annotators=["rgb"],
    tick_rate=30.0,
)
cameras = tiled.authoring_object
```

## RTX lidar, radar, and acoustic data

### Lidar configurations and asset paths

**4.5.0**. The legacy SICK lidar configurations were removed. Scenes or scripts that select one of those configurations need a different lidar configuration.

**5.0.0**. Update references to OmniLidar USD assets to use their new location under `/Isaac/Sensors`.

**5.0.0** (5.0.0-update-2). `isaacsim.sensors.rtx.SUPPORTED_LIDAR_CONFIGS` lists supported configurations, and `exts."isaacsim.sensors.rtx".supportedLidarConfigs` identifies the corresponding USD assets. A matching configuration passed to `IsaacSensorCreateRtxLidar` adds a USD reference and the command returns the resulting sensor prim.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Replace references to the removed TiM781 asset with an asset from the picoScan100 family.

### Lidar point-cloud graphs and annotators

**5.0.0**. Replace the legacy RTX point-cloud and scan-buffer nodes with `OgnIsaacExtractRTXSensorPointCloud`. `OgnIsaacReadRTXLidarData` was also removed. Use the standalone examples for the supported lidar-data reading workflow.

**5.1.0**. Replace `OgnIsaacExtractRTXSensorPointCloud` in RTX lidar graphs with the per-frame point-cloud output of `OgnIsaacCreateRTXLidarScanBuffer`.

**5.0.0** (5.0.0-update-2). Wire `dataPtr` and `cudaStream` into `IsaacExtractRTXSensorPointCloud` and use its `cudaStream` output for downstream CUDA work. The node no longer emits azimuth, elevation, or range.

**5.1.0** (5.1.0-update-2). The `IsaacExtractRTXSensorPointCloudNoAccumulator` annotator keeps its name and uses `IsaacCreateRTXLidarScanBuffer` in per-frame mode.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). `IsaacExtractRTXSensorPointCloud` now passes Cartesian point clouds through, so graphs can feed already-Cartesian data through the extraction node.

### Lidar scan accumulation and invalid returns

**5.0.0** (5.0.0-update-2). `IsaacSensorCreateRtxLidar` sets `omni:sensor:Core:skipDroppingInvalidPoints` to `True` on created OmniLidar prims. Consumers that require only valid returns must account for the retained invalid points.

**5.0.0** (5.0.0-update-2). `IsaacCreateRTXLidarScanBuffer` is available in the 5.0 release and feeds `IsaacComputeRTXLidarFlatScan`. Flat scans require a 2D lidar with every emitter at zero elevation and report azimuth in the range 0–360 degrees.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). With multitick, set `omni:sensor:Core:accumulateOutputs` on the `OmniLidar` prim to control full-scan accumulation. The creation command defaults it to `True` and `omni:sensor:Core:skipDroppingInvalidPoints` to `False`, so code that depends on retained invalid returns now needs to opt in.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `IsaacCreateRTXLidarScanBuffer` keeps its `transform` output across frames. Scan-buffer outputs reset only when `enablePerFrameOutput=True`, so graphs can keep the accumulated scan available between updates.

### Motion BVH and RTX output configuration

**4.5.0**. RTX lidar and radar expose controls for auxiliary-data output. RTX lidar also exposes control over velocity measurements.

**5.1.0**. Motion BVH is disabled by default for RTX sensors. Enable it explicitly in workflows that depend on it.

**6.0.0-migration**. Enable Motion BVH to get Doppler measurements from RTX radar. Author per-sensor auxiliary levels through `_replicator:rendervar:GenericModelOutput:channels` in place of the old per-modality USD attributes, and account for the last render-product attachment effectively setting the active level when sensors request different levels.

**5.0.0** (5.0.0-update-2). RTX lidar and radar data default to GPU output. Set OmniSensor auxiliary data levels on the sensor prim, as the former Carb setting no longer controls them.

**5.0.0** (5.0.0-update-2). Motion BVH is enabled by default for RTX lidar and radar in 5.0. The setting can be disabled for workflows that use other sensors.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** RTX sensor models use Hydra time via `omni.timeline`. Scan accumulation and post-processing default to the host, and `app.sensors.nv.[modality].outputBufferOnGPU=true` selects device processing for a modality.

```bash
./isaac-sim.sh --/app/sensors/nv/lidar/outputBufferOnGPU=true
```

### RTX graph output units

**4.5.0** (4.5.0-update-2). Recheck downstream unit conversions for `OgnIsaacComputeRTXLidarPointCloud`, `OgnIsaacComputeRTXRadarPointCloud`, and `OgnIsaacReadRTXLidarData`. The release corrects the output units of these nodes.

### RTX lidar frame payload

**5.0.0** (5.0.0-update-2). `LidarRtx.get_current_frame()` exposes data from each attached annotator. Its `rendering_frame` value includes both the numerator and denominator of the rational render time.

### RTX lidar frame validity and existing prims

**5.1.0** (5.1.0-update-2). `LidarRtx` skips simulation-time and annotator collection when the rational frame time is `0/0`. Wrapping an existing lidar prim preserves its position and orientation, and the scan-buffer node reports corrected sensor return timestamps.

### RTX lidar hit normal port

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Use `outputHitNormal` in `IsaacCreateRTXLidarScanBuffer` graphs. `IsaacCreateRTXLidarScanBufferNew` retains `outputNormal` as a deprecated alias.

### RTX Object ID segmentation

**5.1.0**. RTX sensors support Object ID semantic segmentation.

### RTX output attachment, parsing, and stable IDs

**5.0.0**. Attach each required annotator or writer explicitly. Creating an RTX lidar no longer attaches outputs implicitly.

**6.0.0-migration**. Pass the data from `get_data('generic-model-output')` to `parse_generic_model_output_data()` in place of `get_gmo_data(raw_pointer)`. Use the short `stable-id-map` annotator name and the module functions `parse_stable_id_map_data()` and `parse_object_ids()` in place of the wrapper's static stable-ID helpers.

**5.1.0** (5.1.0-update-2). Pass initialization keywords to `LidarRtx.attach_annotator()` or `attach_writer()`. Attach `GenericModelOutput` and `StableIdMap` to an existing `LidarRtx` instance and use its static helpers to decode object IDs as 128-bit stable IDs and map those IDs to prim paths.

```python
lidar.attach_annotator("GenericModelOutput")
lidar.attach_annotator("StableIdMap")
```

### RTX point-cloud viewport coloring

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Color RTX lidar and radar point clouds in the viewport by available metadata such as intensity or radial velocity.

### RTX return transforms

**5.0.0** (5.0.0-update-2). Replace uses of the removed `IsaacTransformRTXSensorReturns` node with the corresponding `omni.sensors.*` Carb settings.

### RTX sensor lifecycle and visualization

**6.0.0-migration**. Use the simulation timeline in place of the wrapper's `initialize()`, `pause()`, `resume()`, and `is_paused()` methods. Replace `enable_visualization()` with the `draw-point-cloud` writer and keep `isaacsim.sensors.rtx.nodes` available for the active point-cloud annotator.

### RTX sensor prims and creation

**5.0.0**. Author RTX sensors as native USD OmniSensor prims. Using Camera prims as RTX sensors is deprecated in 5.0.

**6.0.0-migration**. Replace `IsaacSensorCreateRtxLidar`, `IsaacSensorCreateRtxRadar`, and `IsaacSensorCreateRtxUltrasonic` with `Lidar.create()`, `Radar.create()`, and `Acoustic.create()` and pass their results to `LidarSensor`, `RadarSensor`, and `AcousticSensor` respectively. For `LidarRtx` migrations, pass `config_file_name` as `config`, use the plural transform inputs above, and drop the legacy `name` argument, which was also removed for cameras.

```python
from isaacsim.sensors.experimental.rtx import Lidar, LidarSensor

lidar = Lidar.create(
    '/World/Lidar', config='Example_Rotary', orientations=[[1.0, 0.0, 0.0, 0.0]]
)
sensor = LidarSensor(lidar, annotators=['generic-model-output'])
data, info = sensor.get_data('generic-model-output')
```

**6.0.0-migration**. `Acoustic.create()` authors `OmniAcoustic` prims with `OmniSensorGenericAcousticWpmAPI`. Create IDS sensors with the deprecated `IsaacSensorCreateRtxIDS` command or author them directly in USD.

**5.0.0** (5.0.0-update-2). Set `force_camera_prim=True` on RTX sensor creation commands only when a legacy workflow requires Camera prims. To migrate a custom lidar configuration, use the conversion tool to turn its JSON file into OmniLidar USDA.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Pass `variant` as a `dict[str, str]` to select more than one USD variant set with `Lidar.create()` or `IsaacSensorCreateRtxLidar`.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `IsaacSensorCreateRtxSensor` commands accept `usd_path` to add an arbitrary RTX sensor USD to the stage. `IsaacSensorCreateRtxRadar` checks for Motion BVH before creating the prim.

### Sensor Processing Graph authoring

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Use the Sensor Processing Graph (SPG) API to configure how RTX non-visual sensor data is processed.

## Physics sensors and reading ownership

### Effort sensor reconfiguration

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). `EffortSensor.update_dof_name()` and `EffortSensor.change_buffer_size()` are deprecated for removal in 7.0.0. Construct a new `EffortSensor` for the target joint path.

### IMU processing and specific force

**5.1.0**. Isaac Sim 5.1 supports device-side IMU processing.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Newton supports inertial measurement unit (IMU) and contact sensors.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). The `read_gravity` argument on `IMUSensor.get_sensor_reading()` and `IMUSensor.get_data()` and the corresponding `readGravity` OmniGraph input are deprecated. Remove those inputs and consume the specific force reported by the IMU.

### Physics sensor authoring and reads

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). In `isaacsim.sensors.experimental.physics`, pair `IMU`, `Contact`, and `Raycast` authoring objects with `IMUSensor`, `ContactSensor`, and `RaycastSensor` runtime wrappers. Pass a path or authoring object to the wrapper, use `get_data()` for a dictionary or `get_sensor_reading()` for a raw struct, and replace the former `*Backend` classes and `get_current_frame()` calls.

```python
from isaacsim.sensors.experimental.physics import IMU, IMUSensor

# On a stage with an existing rigid body at /World/Robot.
imu = IMUSensor(IMU.create('/World/Robot/IMU'))

# Read after a physics step.
data = imu.get_data()
```

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Pass `path` in place of `prim_path`, use keyword-only `(N, 3)` arrays for `positions`, `translations`, and `scales`, and use `(N, 4)` `wxyz` arrays for `orientations`. `reset_xform_op_properties` defaults to `True`, and wrapping multiple prims, the wrong prim type, or passing both `positions` and `translations` raises `ValueError`.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Use `sensor.imu`, `sensor.contact`, or `sensor.raycast` for authoring operations such as `get_world_poses()` or contact threshold and radius setters. The runtime wrappers dropped the old forwarding and `ContactSensor` setter and getter shims.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Experimental physics sensors use the physics frequency by default and remove sensor period and frequency arguments. The joint-state sensor reports all DOF positions, velocities, and efforts for an articulation.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The experimental IMU and contact creation commands include `Experimental` in their names to distinguish them from legacy commands.

### Physics sensor graph and native interfaces

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). The new `IsaacRaycastSensor` USD type supports configurable ray origins, directions, and time offsets and has an **Isaac Read Raycast Sensor** OmniGraph node. Native physics sensor interfaces take prim paths for reading or removing sensors, and `createSensor()` returns `bool` in place of the old integer handle.

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The deprecated physics sensor extension no longer owns its OmniGraph nodes. For ROS 2 graphs, `isaacsim.ros2.nodes` declares `isaacsim.sensors.physics.nodes` for the graph nodes and `isaacsim.sensors.experimental.physics` for the sensor implementation.

### Raycast and joint-state reading ownership

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). `get_sensor_reading()` returns an owned snapshot. Call it again to refresh the reading, or use `get_sensor_reading_view()` for a read-only, zero-copy live buffer.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Fields on `JointStateSensorReading`, including `time`, are read-only. Construct a new reading when values need to change.

## Non-visual sensor materials

### Non-visual material authoring and lookup

**5.1.0**. Author non-visual material properties for RTX sensors with USD attributes and the new material APIs.

**6.0.0-migration**. Migrate CSV non-visual material mappings to USD attributes under `omni:simready:nonvisual:*`.

**5.1.0** (5.1.0-update-2). USD material attributes are the default lookup source in 5.1 in place of CSV mappings. The `rtx.materialDb.nonVisualMaterialSemantics.prefix` setting uses `omni:simready:nonvisual`, and the material APIs can resolve an ID into its base, coating, and attribute components.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Author a visual shader such as `UsdPreviewSurface`, OmniPBR, or OmniGlass before applying `NonVisualMaterial` to a shaderless material that needs to render visually.

## Rendering cadence and render products

### Camera gizmos and RTX capture

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Camera gizmos can block RTX sensor rendering. Hide them through **Show By Type → Cameras** or pass the launch setting below, which persists in `user.config.json`.

```bash
./isaac-sim.sh --/persistent/app/viewport/Viewport/Viewport0/scene/cameras/visible=false
```

### Fabric render history timing

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `RenderingManager.set_dt()` now updates `/app/settings/fabricDefaultSimPeriodNumerator` and `/app/settings/fabricDefaultSimPeriodDenominator` so newly created Fabric histories use the requested render period.

### Hydra textures on existing render products

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Use the `IsaacAttachHydraTexture` OmniGraph node in `isaacsim.core.nodes` to attach Hydra textures and RenderVars on demand to a RenderProduct prim already on the stage.

### Rendering cadence and throttling

**6.0.0**. Cameras and RTX lidar can render at sensor-specific rates and offsets driven by physics simulation time. Multitick rendering is the active path across RTX sensors, ROS 2, UCX, and `SimulationApp`.

**5.1.0** (5.1.0-update-2). The core OmniGraph nodes use a render-product frame-time node to correct inconsistent publishing rates caused by upstream frame-time nodes.

**5.1.0** (5.1.0-update-2). `isaacsim.core.throttling` uses opt-in Carb settings to toggle async rendering and manual loop mode. Enabling async rendering takes effect after ten frames.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). With a Replicator capture pipeline attached, throttling leaves async rendering disabled on timeline pause or stop. Attached annotators keep that behavior in effect between capture steps, even when the orchestrator temporarily reports that it is stopped.

### Reusing an OmniGraph render product

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Connect an existing render-product prim to the `renderProductPrim` input on `IsaacCreateRenderProduct` to reuse it. The node also supports creating SRTX render products.
