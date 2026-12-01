# Extensions, Core APIs, and application compatibility

Each item is scoped to its attributed release or developer build.

## Extension dependencies and package migration

### Extension namespace migration

(4.5.0)

Use the 4.5 migration table to update extension dependencies from the affected `omni.isaac.*` names to their `isaacsim.*` replacements. The deprecated compatibility names were scheduled for removal in 5.0.

### Extension ID replacements

(4.5.0-migration)

Use deprecation warnings to find replacement IDs and review Python imports and settings paths that reference the renamed extensions.

- `omni.exporter.urdf` → `isaacsim.asset.exporter.urdf`
- `omni.isaac.app.selector` → `isaacsim.app.selector`
- `omni.isaac.app.setup` → `isaacsim.app.setup`
- `omni.isaac.ui_template` → `isaacsim.examples.ui`
- `omni.isaac.ui` → `isaacsim.gui.components`
- `omni.isaac.unit_converter` → `omni.usd.metrics_assembler`
- `omni.isaac.universal_robots` → `isaacsim.robot.manipulators.examples`
- `omni.isaac.utils` → `isaacsim.core.utils`
- `omni.isaac.version` → `isaacsim.core.version`
- `omni.isaac.vscode` → `isaacsim.code_editor.vscode`
- `omni.isaac.wheeled_robots.ui` → `isaacsim.robot.wheeled_robots.ui`
- `omni.isaac.window.about` → `isaacsim.app.about`
- `omni.kit.property.isaac` → `isaacsim.gui.property`
- `omni.replicator.agent.camera_calibration` → `isaacsim.replicator.agent.camera_calibration`
- `omni.replicator.agent.core` → `isaacsim.replicator.agent.core`
- `omni.replicator.agent.ui` → `isaacsim.replicator.agent.ui`

### Extensions split across packages

(4.5.0-migration)

Choose the replacement dependencies based on which features your application uses.

- `omni.isaac.wheeled_robots` → `isaacsim.robot.wheeled_robots` and `isaacsim.robot.wheeled_robots.examples`
- `omni.replicator.isaac` → `isaacsim.replicator.domain_randomization`, `isaacsim.replicator.examples`, and `isaacsim.replicator.writers`

### Deprecated extensions without a direct rename

(4.5.0-migration)

Isaac Sim 4.5 deprecated `omni.isaac.dynamic_control`, `omni.isaac.examples_nodes`, and `omni.isaac.repl` without a direct rename and scheduled their removal for 5.0.

### Extensions removed in 4.5

(4.5.0-migration)

The Dofbot example (`omni.isaac.dofbot`) and partition tool (`omni.isaac.partition`) were removed, along with `omni.isaac.benchmark_environments`, `omni.isaac.cortex_sync`, `omni.isaac.robot_benchmark`, and `omni.isaac.ocs2`. Use Omniverse Physics Inspector in place of `omni.isaac.physics_inspector`.

### Deprecated-extension removal

(5.1.0)

Isaac Sim 5.1 announced that all deprecated extensions would be removed in 6.0. Update dependencies to their supported replacements before upgrading.

### Core API deprecations

(6.0.0)

Migrate code using `isaacsim.core.api`, `isaacsim.core.prims`, or `isaacsim.core.utils` to `isaacsim.core.experimental.*` and `isaacsim.core.simulation_manager`.

### Extension template command

(6.0.0)

Use the repository template generator in place of the deprecated `isaacsim.examples.extension`.

```bash
./repo.sh template new
```

### Replicator extension migration

(6.0.0)

Replace `isaacsim.replicator.mobility_gen` with `isaacsim.replicator.experimental.mobility_gen` and keep the existing UI extension if used. Replace `isaacsim.replicator.domain_randomization` with `isaacsim.replicator.experimental.domain_randomization`.

### Robot and motion-generation extension migration

(6.0.0)

Use `isaacsim.robot.experimental.wheeled_robots` and its companion nodes extension in place of `isaacsim.robot.wheeled_robots`. Migrate legacy Cortex and manipulator dependencies to their experimental framework and manipulator replacements. Migrate legacy Lula and motion-generation dependencies to the experimental motion-generation, cuMotion, and Pink extensions.

### Experimental sensor APIs

(6.0.0)

Migrate `isaacsim.sensors.camera` and legacy RTX sensor calls to `isaacsim.sensors.experimental.rtx`, and legacy physics sensor calls to `isaacsim.sensors.experimental.physics`. Scenes using JSON-configured Camera prims as RTX sensors must switch to OmniSensor prims and the experimental RTX API because the Camera-prim path was removed.

### Extension removals

(6.0.0)

The `omni.isaac.*` compatibility shims are gone. Replace `isaacsim.asset.browser` with `omni.simready.content.browser`. The release also removes `isaacsim.app.selector`, `isaacsim.benchmark.examples`, and `isaacsim.replicator.scene_blox`.

### Additional extension migration targets

(4.5.0-update-2)

Update 4.5 extension dependencies to the IDs in the right column.

- `omni.isaac.asset_browser` and `omni.isaac.assets_check` → `isaacsim.asset.browser`
- `omni.isaac.block_world` → `isaacsim.asset.importer.heightmap`
- `omni.isaac.common_includes` → `isaacsim.core.includes`
- `omni.isaac.conveyor` and `omni.isaac.conveyor.ui` → `isaacsim.asset.gen.conveyor` and `isaacsim.asset.gen.conveyor.ui`, respectively
- `omni.isaac.cortex` and `omni.isaac.cortex.sample_behaviors` → `isaacsim.cortex.framework` and `isaacsim.cortex.behaviors`, respectively
- `omni.isaac.camera_inspector` and `omni.isaac.debug_draw` → `isaacsim.util.camera_inspector` and `isaacsim.util.debug_draw`, respectively
- `omni.isaac.merge_mesh` and `omni.isaac.physics_utilities` → `isaacsim.util.merge_mesh` and `isaacsim.util.physics`, respectively
- `omni.isaac.examples` and `omni.isaac.extension_templates` → `isaacsim.examples.interactive` and `isaacsim.examples.extension`, respectively
- `omni.isaac.franka` → `isaacsim.robot.manipulators.examples.franka`
- `omni.isaac.gain_tuner` and `omni.isaac.grasp_editor` → `isaacsim.robot_setup.gain_tuner` and `isaacsim.robot_setup.grasp_editor`, respectively
- `omni.isaac.jupyter_notebook` → `isaacsim.code_editor.jupyter`
- `omni.isaac.lula` and `omni.isaac.lula_test_widget` → `isaacsim.robot_motion.lula` and `isaacsim.robot_motion.lula_test_widget`, respectively
- `omni.isaac.occupancy_map` and `omni.isaac.occupancy_map.ui` → `isaacsim.asset.gen.omap` and `isaacsim.asset.gen.omap.ui`, respectively
- `omni.isaac.robot_assembler` and `omni.isaac.robot_description_editor` → `isaacsim.robot_setup.assembler` and `isaacsim.robot_setup.xrdf_editor`, respectively
- `omni.isaac.ros_bridge` → `isaacsim.ros1.bridge`
- `omni.isaac.ros2_bridge.robot_description` and `omni.isaac.tf_viewer` → `isaacsim.ros2.urdf` and `isaacsim.ros2.tf_viewer`, respectively
- `omni.isaac.scene_blox` and `omni.isaac.synthetic_recorder` → `isaacsim.replicator.scene_blox` and `isaacsim.replicator.synthetic_recorder`, respectively

### Sensor extension split

(4.5.0-update-2)

Replace `omni.isaac.sensor` with the extensions your application uses. `Camera` and `CameraView` are in `isaacsim.sensors.camera`, `ContactSensor`, `ImuSensor`, and `EffortSensor` are in `isaacsim.sensors.physics`, PhysX lidar and LightBeam are in `isaacsim.sensors.physx`, and RTX sensors are in `isaacsim.sensors.rtx`. Sensor menus moved to the corresponding `.ui` extensions.

### Mesh merge extension deprecation

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Migrate `isaacsim.util.merge_mesh` dependencies to `omni.scene.optimizer.core`.

### Robot animation and behavior dependencies

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

The dependency list drops `isaacsim.anim.robot` and adds `isaacsim.anim.robot.core` and `isaacsim.anim.robot.schema`. For Replicator behavior scripts, migrate the `omni.kit.scripting` dependency to `omni.behavior.scripting.core`.

### Physics property extensions

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

The Early Developer Release drops `omni.kit.property.physx` from the Kit dependency list and adds `omni.kit.property.physics`, `omni.physics.ui`, and `omni.physics.physx.ui`. Check custom experiences that pin the previous physics property extension.

### Behavior tree extensions

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

The Kit dependency list adds `omni.behavior.tree.core` and `omni.behavior.tree.schema` and drops `omni.behavior.composer`, `omni.behavior.composer.schema`, and `omni.behavior.composer.ui`.

### C++ header names

(2026-09-nvidia-isaac-sim-release-notes)

Update downstream Isaac Sim C++ include directives from `.h` to `.hpp`.

### Public Python imports

(2026-09-nvidia-isaac-sim-release-notes)

Use the supported package-root exports when updating cross-extension Python imports.

### Independently packaged components

(2026-09-nvidia-isaac-sim-release-notes)

Asset Transformer, robot schemas, robot-motion schemas, Gain Tuner UI, and Python Server UI are split into independently packaged wheels or extensions.

### Robot tooling wheels

(2026-10-nvidia-isaac-sim-release-notes)

The URDF exporter and the URDF and MJCF importers ship in `isaacsim-asset`. Controllers, cuMotion, and experimental motion generation ship in `isaacsim-robot-motion` and retain their public import paths.

## Application setup, rendering options, and lifecycle

### Application template

(4.5.0)

The Isaac Sim App Template repository provides a starting point for building a custom Isaac Sim application.

### Integrated Compatibility Checker

(5.1.0)

Run the Compatibility Checker from the installed Isaac Sim distribution. It is included in every installation modality and replaces the standalone checker application.

### SimulationApp launch configuration

(4.5.0-update-2)

Use `create_new_stage` to open an empty stage at startup and `extra_args` to forward arguments to Kit. Remove `livesync_usd` from the configuration and update the renderer value from `RayTracedLighting` to `RaytracedLighting`.

```python
from isaacsim import SimulationApp

app = SimulationApp({
    "create_new_stage": True,
    "extra_args": ["--enable", "isaacsim.core.nodes"],
})
app.close()
```

### Application experience files

(4.5.0-update-2)

Shared application settings moved to `isaacsim.base.kit`. The app selector experience is `isaacsim.selector.kit` and its headless modes were merged.

### SimulationApp timing settings

(5.0.0-update-2)

`SimulationApp` leaves `/app/player/useFixedTimeStepping` to the experience and no longer sets `/rtx-default` settings. To disable fixed stepping, put this setting in the `.kit` experience passed to `SimulationApp`.

```toml
[settings]
app.player.useFixedTimeStepping = false
```

### SimulationApp crash reporting

(5.0.0-update-2)

`SimulationApp` enables `enable_crashreporter` by default and can write crash dumps. Set `enable_crashreporter=False` in its launch configuration to disable this behavior.

### Application selector launcher

(5.1.0-update-2)

Isaac Sim 5.1 deprecates `isaacsim.app.selector` and removes the app selector launcher. The installed desktop entry launches Isaac Sim directly.

### SimulationApp startup and shutdown

(5.1.0-update-2)

On Linux, `SimulationApp` forces headless mode when `DISPLAY` is unset. Pass `skip_cleanup=True` to `SimulationApp.close()` when cleanup must be skipped.

```python
app.close(skip_cleanup=True)
```

### Minimal rendering for standalone apps

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`SimulationApp` accepts `renderer="MinimalRendering"`. Use the separate `minimal_shading_mode` launch option to set `/rtx/minimal/mode` for that renderer.

```python
from isaacsim import SimulationApp

app = SimulationApp({'renderer': 'MinimalRendering'})
app.close()
```

### Standalone app shutdown status

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Use `SimulationApp.close(exit_code=...)` to propagate a failure status when fast shutdown is enabled. The atexit handler uses `wait_for_replicator=False`, so call `close()` explicitly when your workflow needs to wait for Replicator output.

### SimulationApp running state

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

`SimulationApp.is_running()` can return true before a USD stage opens or after it closes. Use a separate stage check when a workflow requires an open stage.

### Fast shutdown watchdog

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

Set `shutdown_watchdog_timeout` in the `SimulationApp` launch config to control how long fast shutdown waits for Kit teardown. The default is 120 seconds, after which the watchdog dumps all thread stacks and force-exits a hung process.

```python
from isaacsim import SimulationApp

app = SimulationApp({"headless": True, "fast_shutdown": True, "shutdown_watchdog_timeout": 60})
app.close()
```

### Synchronous USD loading

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

`SimulationApp`'s `sync_loads` option and benchmark `set_sync_mode` now use `/omni/kit/plugin/syncUsdLoads`. Synchronous loading takes effect through these entry points in 6.0.1.

### SimulationApp renderer defaults

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

`SimulationApp` uses separate default render settings for `PathTracing` and `RealTimePathTracing`.

### Shutdown after explicit Replicator steps

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

`SimulationApp.close()` waits for Replicator workflows even when capture was driven by explicit Replicator steps.

### SimulationApp launch settings

(2026-09-nvidia-isaac-sim-release-notes)

Set `active_cuda_gpus` on `SimulationApp` to select renderer GPUs by CUDA device order. The default CPU thread limit drops from 32 to 16.

## Runtime and toolchain compatibility

### Kit baseline

(4.5.0)

Isaac Sim 4.5.0 uses Kit 106.5.0.

(5.0.0)

Isaac Sim 5.0.0 uses Kit 107.3.1.

(5.1.0)

Isaac Sim 5.1.0 uses Kit 107.3.3.

(6.0.0)

Isaac Sim 6.0.0 uses Kit 110.1.1.

### Source distribution

(5.0.0)

The 5.0 codebase is available under Apache 2.0 in the `isaac-sim/IsaacSim` repository.

### Early Developer Release runtime

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

This Early Developer Release uses Kit 110.0.0 and ships `omni.warp.core` 1.12.0. The dependency list drops `omni.warp`, and the Help menu drops its Warp Sample Scenes entry.

### Kit SDK and asset converter versions

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

Isaac Sim 6.0.1 GA uses Kit SDK 110.1.2 and PhysX extensions 110.1.13. Update version pins for `omni.kit.asset_converter` and `omni.kit.tool.asset_importer` to 6.0.1 and `omni.kit.tool.asset_exporter` to 5.0.1 when matching the bundled asset toolchain.

### Robot import converter versions

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

For this developer build, the importer notes list `urdf-usd-converter` 0.1.0 and `mjcf-usd-converter` 0.1.0a8. Use these pins when matching its standalone converter environment.

### Kit SDK baseline

(2026-09-nvidia-isaac-sim-release-notes)

Isaac Sim 6.1.0 uses Kit SDK 110.3.0.

### Kit and bundled extension versions

(2026-10-nvidia-isaac-sim-release-notes)

Isaac Sim 6.2.0 uses Kit SDK 110.4.0, Replicator 1.13.38, and Isaac Teleop 1.4.145.

### aioboto3 dependency removal

(2026-10-nvidia-isaac-sim-release-notes)

Declare and install `aioboto3` in your environment if your application imports it. It was removed from the bundled dependencies.

## Simulation scenes, callbacks, time, and cloning

### PhysicsContext initialization

(4.5.0-update-2)

Remove the `backend` and `device` arguments from `PhysicsContext` construction.

### SimulationContext play and pause

(4.5.0-update-2)

`play()`, `play_async()`, `pause()`, and `pause_async()` call the application update loop to apply the timeline change.

### World reset and physics results

(4.5.0-update-2)

`world.reset()` now preserves the configured default state of rigid prim and articulation objects. GPU many-to-one articulation and rigid-body interactions now conserve momentum, articulations no longer miss collisions in the reported self-collision case, and CPU and GPU contact handling agree for mechanisms joined by D6 joints in the corrected case.

### Clone environment IDs and replication cleanup

(4.5.0-update-2)

Pass `enable_env_ids=True` to `Cloner.clone()` when co-locating physics-replicated environments. Disabling replication on a clone call leaves existing replication registered unless you explicitly request unregistration.

### Simulation Gate step zero

(4.5.0-update-2)

Set the simulation gate's step input to `0` to suppress downstream execution.

### Rendering rate and manual loop mode

(5.0.0-update-2)

Set `/app/runLoops/main/rateLimitEnabled` to `true` for the specified render rate to update `/app/runLoops/main/rateLimitFrequency` and the timeline target framerate. An explicit rendering rate activates manual loop mode independently of the rate limiter, and with `set_defaults=False` the fallback render timestep comes from the stage’s time codes per second.

### Physics scene and device defaults

(5.0.0-update-2)

PhysX scene stabilization defaults to off, and requesting a CUDA physics device automatically disables continuous collision detection (CCD). `SimulationContext.clear_instance()` restores the default physics device to `cpu`.

### Explicit physics initialization

(5.0.0-update-2)

Call `SimulationManager.initialize_physics()` to control when initialization occurs and account for the two physics steps it executes. `SimulationContext.reset()` and `reset_async()` initialize physics if play has yet to do so, and `/app/player/playSimulations=False` suppresses initialization and warmup on play.

### Physics callbacks

(5.0.0-update-2)

Replace `IsaacEvents.PHYSICS_STEP` with `IsaacEvents.PRE_PHYSICS_STEP` or `IsaacEvents.POST_PHYSICS_STEP`, depending on when the callback needs to run. `SimulationManager.register_callback()` accepts `order` and `name`, and default callbacks can be enabled or disabled individually.

### Simulation time APIs

(5.0.0-update-2)

Use `isaacsim.core.simulation_manager` for simulation time, step counts, and state. Remove uses of the deleted `IsaacReadTimes` node and the old `*_at_swh_frame` time bindings.

### Time nodes and annotators

(5.0.0-update-2)

`IsaacReadSimulationTime` and `IsaacReadSystemTime` take `referenceTimeNumerator` and `referenceTimeDenominator` directly. Use `IsaacReadSimulationTimeAnnotator` or `IsaacReadSystemTimeAnnotator` for annotator graphs.

### In-memory USD stages

(5.0.0-update-2)

`SimulationContext` and `SimulationManager` support in-memory stages. Core stage utilities can create an in-memory stage and scope it to the current thread, and the Cloner supports cloning in Fabric.

### Render-product frame timing

(5.1.0-update-2)

The core OmniGraph nodes use a render-product frame-time node to correct inconsistent publishing rates caused by upstream frame-time nodes.

### Time queries before simulation starts

(5.1.0-update-2)

`SimulationManager` returns the current time when its time storage has no samples, which can occur before the first simulation run.

### Rendering and loop throttling

(5.1.0-update-2)

`isaacsim.core.throttling` uses opt-in Carb settings to toggle async rendering and manual loop mode. Enabling async rendering takes effect after ten frames.

### Multitick time input

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Multitick reads simulation time from the `/ExternalSimulationTime` Fabric prim. The old `set_next_simulation_time` API and `SWHExternalSimulationTime` event parameter were removed.

### Fabric render history timing

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`RenderingManager.set_dt()` now updates `/app/settings/fabricDefaultSimPeriodNumerator` and `/app/settings/fabricDefaultSimPeriodDenominator` so newly created Fabric histories use the requested render period.

### Physics scene and viewport helpers

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Use `PhysicsScene` from `isaacsim.core.simulation_manager` for engine-neutral scene code and `ViewportManager` from `isaacsim.core.rendering_manager` for camera view setup or render-product utilities. Switching engines through `SimulationManager` recreates scene wrappers and clears stale solver-specific scene APIs.

### Remote physics engine selection

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`SimulationManager.get_active_physics_engine()` and `switch_physics_engine()` recognize `"remotesim"`. `create_scene()` supports that engine through `PhysicsScene`, and `Articulation` supports DOF target writes with this backend.

### Legacy physics callback timing

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`SimulationContext.add_physics_callback()` now registers callbacks before the physics step. Move callbacks that consume results of the completed step to the simulation manager's `SimulationEvent.PHYSICS_POST_STEP` event.

### Physics simulation interface migration

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Asset validation physics rules use `IPhysicsSimulation.initialize()` and `IPhysicsSimulation.close()` from `omni.physics.core` after removal of `attach_stage()` and `detach_stage()`. The simulation manager also uses `omni.physics` for simulation startup and simulation events.

### Physics scene utilities

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Use `PhysxScene`, `NewtonMjcScene`, and `NewtonXpbdScene` when code needs engine- or solver-specific scene configuration. `get_physics_scene_paths()` lists the stage's physics scenes, and `cleanup_invalid_physics_scenes()` removes tracked scenes whose USD prims have become invalid.

### Physics-step graphs on Newton

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

The 6.0.0 GA `OnPhysicsStep` node uses the active backend's `IPhysicsSimulation` events. Graphs using it can execute on Newton as well as PhysX.

### Articulation Controller command validation

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

In 6.0.0 GA, `IsaacArticulationController` checks all three command arrays before applying any of them and rejects lengths that differ from an explicit joint selection. It skips `NaN` entries, so use those entries for joints that should receive no new command.

### Native physics-scene validity

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

In C++, call `PhysicsScene::isValid()` to check the underlying USD prim and `ISimulationManager::cleanupInvalidPhysicsScenes()` to remove invalid scene entries after layer edits.

### Early Developer Release multitick loop input

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

In this developer build, `omni.kit.loop-isaac` exposes the Python binding `set_next_simulation_time()`. When `/rtx/hydra/supportMultiTickRate` is enabled, the run loop receives `SWHExternalSimulationTime`.

## USD, Fabric, transforms, and native interfaces

### Single-prim transform preservation

(5.0.0-update-2)

Set `reset_xform_properties=False` when wrapping a single prim whose authored transform ops need to survive. The articulation state and controller nodes now preserve those ops when they construct their wrappers.

### Semantic labels

(5.0.0-update-2)

Replace `add_update_semantics()` with `add_labels()` for `UsdSemantics.LabelsAPI`. Upgrading removes the old `SemanticsAPI`, and `upgrade_prim_semantics_to_labels()` no longer accepts `keep_old_semantics`.

### Fabric updates on physics-only steps

(5.1.0-update-2)

The core API can force a Fabric update during a physics-only step. Toggling Fabric also preserves the configured value of `/physics/outputVelocitiesLocalSpace`.

### Experimental scalar inputs

(5.1.0-update-2)

The experimental materials, objects, and prims extensions accept basic Python `bool`, `int`, and `float` values as inputs.

### Experimental ground plane and plane shape

(5.1.0-update-2)

`isaacsim.core.experimental.objects` adds a `GroundPlane` object and support for the USD `Plane` shape.

### Experimental stage utilities

(5.1.0-update-2)

`isaacsim.core.experimental.utils` can set stage units, read and set the up axis and time codes, save and close the stage, and generate the next free path. Its prim utilities can create prim attributes.

### Euler angle input order

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Pass `[roll, pitch, yaw]` in XYZ order to the experimental `euler_angles_to_quaternion()` and `euler_angles_to_rotation_matrix()` helpers in both extrinsic and intrinsic mode. Remove any input reversal used to compensate for the old convention.

### Binding module imports

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Direct imports of affected extension bindings now go through the extension's `bindings` subpackage, for example `isaacsim.core.experimental.prims.bindings._<name>`. Update dependencies that import a binary module directly from the former top-level location.

### Kit menu callbacks

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Extension menu registrations moved from `onclick_fn` to `onclick_action`. Update menu registrations that still pass the deprecated callback field.

### Hydra textures on existing render products

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Use the `IsaacAttachHydraTexture` OmniGraph node in `isaacsim.core.nodes` to attach Hydra textures and RenderVars on demand to a RenderProduct prim already on the stage.

### Relative transforms and camera look-at

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

In `isaacsim.core.experimental.utils`, use `transform.compute_relative_transform` with world matrices or `xform.get_relative_transform` with USD prims. `transform.look_at_matrix` builds a `Gf.Matrix4d` camera transform from eye and target positions and handles collinear inputs.

### Experimental USD objects

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

`isaacsim.core.experimental.objects` now supports USD camera authoring. Its shape classes accept a `colors` parameter for display colors.

### Fabric transform attributes

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

`XformPrim` creates `FabricHierarchyLocalMatrix` and `FabricHierarchyWorldMatrix` when they are missing, so code reading these Fabric transforms can rely on the wrapper to initialize the attributes.

### Warp matrices from row vectors

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

The deformable prim implementation uses `wp.matrix_from_rows()` to construct a matrix from row vectors under Warp 1.12. Apply the same change to custom code using the old row-vector form of `wp.mat33()`.

```python
import warp as wp

@wp.func
def deformation_gradient(row0: wp.vec3, row1: wp.vec3, row2: wp.vec3):
    return wp.matrix_from_rows(row0, row1, row2)
```

### C++ symbol visibility

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

Native extensions can use the `ISAACSIM_EXPORT` and `ISAACSIM_IMPORT` visibility macros provided by `isaacsim.core.includes` in `Defines.h`.

### USDRT pose writes

(2026-10-nvidia-isaac-sim-release-notes)

USDRT pose updates preserve non-unit scale across experimental prims and utilities.

## Asset storage, roots, and content browsing

### Asset storage helpers

(4.5.0-update-2)

`isaacsim.storage.native` replaces `omni.isaac.nucleus` and provides a synchronous `is_dir()`. The `get_nvidia_asset_root_path()` and `get_isaac_asset_root_path()` helpers are deprecated.

### Asset Browser open and reference actions

(4.5.0-update-2)

Double-click opens the original USD. Use the separate reference action to bring the asset into the current stage, and use the option panel to select a variant on assets that offer one.

### Asset path resolution and discovery

(5.1.0-update-2)

`isaacsim.storage.native.resolve_asset_path_async()` checks the original location and falls back to the asset root. Asset-root resolution accepts `skip_check` to omit verification, and `find_filtered_files()` and `find_filtered_files_async()` search recursively for USD files with configurable depth and pattern matching.

### Local and absolute asset paths

(5.1.0-update-2)

Use `isaacsim.storage.native.is_local_path()` to distinguish local paths from remote URLs. The extension's `is_absolute_path()` also recognizes HTTP and HTTPS URLs as absolute.

### Asset root override

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Set `ISAACSIM_ASSET_ROOT` in the process environment to override the default root resolved by `isaacsim.storage.native`.

```bash
export ISAACSIM_ASSET_ROOT=/path/to/local/assets
```

### Content Browser asset root

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

The 6.0.0 GA Content Browser resolves configured folder paths relative to `persistent.isaac.asset_root.default` and uses the defaults from `omni.simready.content.browser`. SimReady search offers File Index, AI, and WSCache modes.

### Content Browser navigation

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

Use `isaacsim.gui.components.menu.open_content_browser_to_path()` to replace custom actions that opened a folder in the Asset Browser. The Early Developer Release removes the old Asset Browser menu and context-menu entries.

### SimReady asset search

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

The Content Browser's experimental **Assets Search** mode supports SimReady Profiles, Features, tags, and natural-language queries.

### Asset-root connectivity retries

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

`isaacsim.storage.native` exposes settings for the number of asset-root connectivity retries and the base delay between retries.

### SimReady asset access

(2026-09-nvidia-isaac-sim-release-notes)

Isaac Sim 6.1 changes the default asset root for its SimReady catalog and adds Asset Region Profiles. [Asset access configuration](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/accessing_assets.html)

### Multiphysics robot asset paths

(2026-09-nvidia-isaac-sim-release-notes)

Update robot asset references from `Isaac/Robots/` to `Isaac/Robots_Multiphysics/`.

### Asset roots and startup timeout

(2026-10-nvidia-isaac-sim-release-notes)

The default and regional asset roots and asset-pack downloads now point to the 6.2 SimReady catalog. Startup bounds asset-root checks with a 10-second default timeout, up from 5 seconds.

```bash
./isaac-sim.sh --/persistent/isaac/asset_root/timeout=5
```

## Examples, code servers, benchmarks, and UI tests

### Interactive example lifecycle

(4.5.0-update-2)

Find interactive examples under **Window → Examples → Robotics Examples**. The base sample extension supplies UI templates, and each example now owns its extension startup and shutdown.

### Benchmark service compatibility

(4.5.0-update-2)

Migrate `omni.isaac.benchmark.services` to `isaacsim.benchmark.services` and `omni.isaac.benchmarks` to `isaacsim.benchmark.examples`. Remove uses of `utils.SyncMode` and `utils.SampledScope`. The default backend is `OmniPerfKPIFile`, and asynchronous benchmarking is enabled conditionally outside standalone workflows.

### Code editor server defaults

(5.0.0-update-2)

The Jupyter and VS Code servers bind to `127.0.0.1` by default. The Jupyter extension dropped the classic Notebook interface, and the VS Code extension defaults `carb_logs` to `False`.

### Interactive example base classes

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`isaacsim.examples.interactive` is deprecated in favor of `isaacsim.examples.base`. The legacy `base_sample` module moved to `isaacsim.cortex.examples`.

### Python code server request protocol

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`isaacsim.code_editor.python_server` accepts raw Python or a JSON envelope with `code`, `args`, `timeout`, `context`, and `fire_and_forget`, and named contexts keep independent globals. TCP clients finish the request with EOF before reading the reply.

```json
{"code": "print('ready')", "context": "setup", "timeout": 5}
```

### Python code server background tasks

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

A request with `fire_and_forget` returns a `task_id` immediately. Send an `introspect` request to query `contexts`, `context`, `tasks`, `task`, or `status`, or to `delete_context`.

### Python code server authentication

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Enable `require_auth` and set `auth_token`, or leave the token empty for the server to generate one on startup. Clients send the `auth_token` JSON field or a `# isaacsim-python-server-token:` raw-source header.

### Python code server timers

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`execution_timeout` and `keepalive_interval` both default to `0`, and requests can supply a `timeout` in their JSON envelope.

### Real-time factor measurement

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Configure the `rtf_stability` recorder with `/exts/isaacsim.benchmark.services/rtf_stability/window_wall_ms` and `/exts/isaacsim.benchmark.services/rtf_stability/export_window_samples`, with a default wall-time window of 100 ms. Benchmark frame-time sample trimming is off by default.

### Benchmark recorder selection

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Pass `recorders=` to `BaseIsaacBenchmark` to select recorders and use `DEFAULT_RECORDERS` as the starting list. Register custom recorders with `@MeasurementDataRecorderRegistry.register()` and read frame-time recorder data through `sample_count` and `samples`.

### Benchmark collector removal

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Remove uses of `IsaacUpdateFrametimeCollector` and the `gpu_frametime=True` constructor option. `BaseIsaacBenchmark` and `BaseIsaacBenchmarkAsync` now share recorder logic, and each phase stops and collects the recorders it started.

### UI test utilities

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Use `MenuUITestCase` for menu UI tests, `find_enabled_widget_with_retry()` to poll for an enabled widget, and `wait_for_widget_enabled()` if the widget has already been found. Widget lookup with `find_widget_with_retry()` is also available as a standalone function in `menu_utils`.

### UI test captures

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

`isaacsim.test.utils.image_capture` exposes `capture_app_screenshot_async` for the whole application, `capture_viewport_screenshot_async` for a viewport, and `capture_frame_sequence_async` for multiple frames. Use `isaacsim.test.utils.image_io.save_annotator_data` to save array, dictionary, or PNG outputs.

### Example simulation controls

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

Examples in `isaacsim.examples.base` use `app_utils` for simulation control and can set `rendering_dt`. The updated interactive examples also use `SimulationEvent` for physics callbacks.

### Benchmark update and CPU metrics

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

`isaacsim.benchmark.services` reports `Num App Updates` per phase. It also tracks CPU usage for the process and reports single-core mean, minimum, and maximum usage for the main thread.

### Menu navigation in UI tests

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

`menu_click_with_retry()` polls until each submenu is visible and available before following the next part of the menu path. `MenuUITestCase` also provides `new_stage()`.
