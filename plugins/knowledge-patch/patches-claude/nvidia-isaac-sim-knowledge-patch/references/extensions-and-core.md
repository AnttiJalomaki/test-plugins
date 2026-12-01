# Extensions, Core APIs, and Compatibility Boundaries

Use the release attribution beside each item to retain its scope. Items marked Prerelease describe Early Developer Release guidance.

## Runtime and toolchain dependencies

### Kit and bundled toolchain versions

**4.5.0**. Isaac Sim 4.5.0 uses Kit 106.5.0.

**5.0.0**. Isaac Sim 5.0.0 uses Kit 107.3.1.

**5.1.0**. Isaac Sim 5.1.0 uses Kit 107.3.3.

**6.0.0**. Isaac Sim 6.0.0 uses Kit 110.1.1.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** This Early Developer Release uses Kit 110.0.0 and ships `omni.warp.core` 1.12.0. The dependency list drops `omni.warp`, and the Help menu drops its Warp Sample Scenes entry.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). Isaac Sim 6.0.1 GA uses Kit SDK 110.1.2 and PhysX extensions 110.1.13. Update version pins for `omni.kit.asset_converter` and `omni.kit.tool.asset_importer` to 6.0.1 and `omni.kit.tool.asset_exporter` to 5.0.1 when matching the bundled asset toolchain.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Isaac Sim 6.1.0 uses Kit SDK 110.3.0.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Isaac Sim 6.2.0 uses Kit SDK 110.4.0, Replicator 1.13.38, and Isaac Teleop 1.4.145.

### ML archives and Python dependencies

**4.5.0** (4.5.0-update-2). The CUDA 11.8 package set contains `torch==2.5.1+cu118`, `torchvision==0.20.1+cu118`, and `torchaudio==2.5.0+cu118`, with NCCL 2.20.5 for CUDA 11.

**5.0.0** (5.0.0-update-2). The 5.0 ML archive uses PyTorch `2.7.0+cu128` and no longer bundles `gymnasium`. Declare `gymnasium` separately if your workflow imports it.

**5.1.0** (5.1.0-update-2). The core archive removes `numpy-quaternion`, `selenium`, `construct`, `nvsmi`, and `plotly` and pins `osqp==0.6.7.post3`. Jinja2 and `typing-extensions` come from `omni.kit.pip_archive`, and the ARM64 ML archive uses SymPy 1.13.3.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `omni.isaac.ml_archive` is deprecated, so install PyTorch directly or explicitly enable the archive if your application still relies on it. Its bundled versions are `torch==2.11.0+cu128`, `torchvision==0.26.0+cu128`, and `torchaudio==2.11.0+cu128`.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** For this build, `omni.isaac.ml_archive` bundles `torch==2.10.0+cu128`, `torchaudio==2.10.0+cu128`, and `torchvision==0.25.0+cu128`.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). The Newton physics and tensor extensions use `newton` 1.2.1 in 6.0.1. `omni.pip.compute` 1.9.2 drops `pynvvideocodec==2.1.0`, so declare the codec separately if your extension imports it.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Declare and install `aioboto3` in your environment if your application imports it. It was removed from the bundled dependencies.

### Source distribution

**5.0.0**. The 5.0 codebase is available under Apache 2.0 in the `isaac-sim/IsaacSim` repository.

## Extension migration and packaging

### Behavior tree extensions

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The Kit dependency list adds `omni.behavior.tree.core` and `omni.behavior.tree.schema` and drops `omni.behavior.composer`, `omni.behavior.composer.schema`, and `omni.behavior.composer.ui`.

### Binding module imports

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Direct imports of affected extension bindings now go through the extension's `bindings` subpackage, for example `isaacsim.core.experimental.prims.bindings._<name>`. Update dependencies that import a binary module directly from the former top-level location.

### C++ header names

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Update downstream Isaac Sim C++ include directives from `.h` to `.hpp`.

### C++ symbol visibility

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Native extensions can use the `ISAACSIM_EXPORT` and `ISAACSIM_IMPORT` visibility macros provided by `isaacsim.core.includes` in `Defines.h`.

### Core API deprecations

**6.0.0**. Migrate code using `isaacsim.core.api`, `isaacsim.core.prims`, or `isaacsim.core.utils` to `isaacsim.core.experimental.*` and `isaacsim.core.simulation_manager`.

### Extension deprecation schedules and removals

**4.5.0-migration**. Isaac Sim 4.5 deprecated `omni.isaac.dynamic_control`, `omni.isaac.examples_nodes`, and `omni.isaac.repl` without a direct rename and scheduled their removal for 5.0.

**4.5.0-migration**. The Dofbot example (`omni.isaac.dofbot`) and partition tool (`omni.isaac.partition`) were removed, along with `omni.isaac.benchmark_environments`, `omni.isaac.cortex_sync`, `omni.isaac.robot_benchmark`, and `omni.isaac.ocs2`. Use Omniverse Physics Inspector in place of `omni.isaac.physics_inspector`.

**5.1.0**. Isaac Sim 5.1 announced that all deprecated extensions would be removed in 6.0. Update dependencies to their supported replacements before upgrading.

**6.0.0**. The `omni.isaac.*` compatibility shims are gone. Replace `isaacsim.asset.browser` with `omni.simready.content.browser`. The release also removes `isaacsim.app.selector`, `isaacsim.benchmark.examples`, and `isaacsim.replicator.scene_blox`.

### Extension namespace migration

**4.5.0**. Use the 4.5 migration table to update extension dependencies from the affected `omni.isaac.*` names to their `isaacsim.*` replacements. The deprecated compatibility names were scheduled for removal in 5.0.

**4.5.0-migration**. Use deprecation warnings to find replacement IDs and review Python imports and settings paths that reference the renamed extensions.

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

**4.5.0-migration**. Choose the replacement dependencies based on which features your application uses.

- `omni.isaac.wheeled_robots` → `isaacsim.robot.wheeled_robots` and `isaacsim.robot.wheeled_robots.examples`
- `omni.replicator.isaac` → `isaacsim.replicator.domain_randomization`, `isaacsim.replicator.examples`, and `isaacsim.replicator.writers`

**4.5.0** (4.5.0-update-2). Update 4.5 extension dependencies to the IDs in the right column.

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

### Independently packaged components

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Asset Transformer, robot schemas, robot-motion schemas, Gain Tuner UI, and Python Server UI are split into independently packaged wheels or extensions.

### Interactive example base classes

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `isaacsim.examples.interactive` is deprecated in favor of `isaacsim.examples.base`. The legacy `base_sample` module moved to `isaacsim.cortex.examples`.

### Mesh merge extension deprecation

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Migrate `isaacsim.util.merge_mesh` dependencies to `omni.scene.optimizer.core`.

### Public Python imports

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Use the supported package-root exports when updating cross-extension Python imports.

### Robot animation and behavior dependencies

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The dependency list drops `isaacsim.anim.robot` and adds `isaacsim.anim.robot.core` and `isaacsim.anim.robot.schema`. For Replicator behavior scripts, migrate the `omni.kit.scripting` dependency to `omni.behavior.scripting.core`.

### Robot tooling wheels

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). The URDF exporter and the URDF and MJCF importers ship in `isaacsim-asset`. Controllers, cuMotion, and experimental motion generation ship in `isaacsim-robot-motion` and retain their public import paths.

## Application setup and lifecycle

### Application and extension templates

**4.5.0**. The Isaac Sim App Template repository provides a starting point for building a custom Isaac Sim application.

**6.0.0**. Use the repository template generator in place of the deprecated `isaacsim.examples.extension`.

```bash
./repo.sh template new
```

### Application experiences and selector

**4.5.0** (4.5.0-update-2). Shared application settings moved to `isaacsim.base.kit`. The app selector experience is `isaacsim.selector.kit` and its headless modes were merged.

**5.1.0** (5.1.0-update-2). Isaac Sim 5.1 deprecates `isaacsim.app.selector` and removes the app selector launcher. The installed desktop entry launches Isaac Sim directly.

### Application launch configuration

**4.5.0** (4.5.0-update-2). Use `create_new_stage` to open an empty stage at startup and `extra_args` to forward arguments to Kit. Remove `livesync_usd` from the configuration and update the renderer value from `RayTracedLighting` to `RaytracedLighting`.

```python
from isaacsim import SimulationApp

app = SimulationApp({
    "create_new_stage": True,
    "extra_args": ["--enable", "isaacsim.core.nodes"],
})
app.close()
```

**5.0.0** (5.0.0-update-2). `SimulationApp` leaves `/app/player/useFixedTimeStepping` to the experience and no longer sets `/rtx-default` settings. To disable fixed stepping, put this setting in the `.kit` experience passed to `SimulationApp`.

```toml
[settings]
app.player.useFixedTimeStepping = false
```

**5.0.0** (5.0.0-update-2). `SimulationApp` enables `enable_crashreporter` by default and can write crash dumps. Set `enable_crashreporter=False` in its launch configuration to disable this behavior.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `SimulationApp` accepts `renderer="MinimalRendering"`. Use the separate `minimal_shading_mode` launch option to set `/rtx/minimal/mode` for that renderer.

```python
from isaacsim import SimulationApp

app = SimulationApp({'renderer': 'MinimalRendering'})
app.close()
```

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `SimulationApp` uses separate default render settings for `PathTracing` and `RealTimePathTracing`.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Set `active_cuda_gpus` on `SimulationApp` to select renderer GPUs by CUDA device order. The default CPU thread limit drops from 32 to 16.

### Application shutdown and running state

**5.1.0** (5.1.0-update-2). On Linux, `SimulationApp` forces headless mode when `DISPLAY` is unset. Pass `skip_cleanup=True` to `SimulationApp.close()` when cleanup must be skipped.

```python
app.close(skip_cleanup=True)
```

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Use `SimulationApp.close(exit_code=...)` to propagate a failure status when fast shutdown is enabled. The atexit handler uses `wait_for_replicator=False`, so call `close()` explicitly when your workflow needs to wait for Replicator output.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `SimulationApp.is_running()` can return true before a USD stage opens or after it closes. Use a separate stage check when a workflow requires an open stage.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). Set `shutdown_watchdog_timeout` in the `SimulationApp` launch config to control how long fast shutdown waits for Kit teardown. The default is 120 seconds, after which the watchdog dumps all thread stacks and force-exits a hung process.

```python
from isaacsim import SimulationApp

app = SimulationApp({"headless": True, "fast_shutdown": True, "shutdown_watchdog_timeout": 60})
app.close()
```

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `SimulationApp.close()` waits for Replicator workflows even when capture was driven by explicit Replicator steps.

### Interactive example lifecycle

**4.5.0** (4.5.0-update-2). Find interactive examples under **Window → Examples → Robotics Examples**. The base sample extension supplies UI templates, and each example now owns its extension startup and shutdown.

### NavMesh startup settings

**5.0.0** (5.0.0-update-2). `isaacsim.app.setup` forces `persistent/exts/omni.anim.navigation.core/navMesh/config/autoRebakeOnChanges` to `false` at startup. Rebake explicitly after scene changes or enable automatic rebaking after the extension starts.

**5.1.0** (5.1.0-update-2). `isaacsim.exp.base.kit` supplies `/persistent/exts/omni.anim.navigation.core/navMesh/config/autoRebakeOnChanges` in 5.1. Set overrides in your experience now that `isaacsim.app.setup` has stopped setting it. The release drops `omni.anim.navigation.meshtools` from its dependencies.

### Synchronous USD loading

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). `SimulationApp`'s `sync_loads` option and benchmark `set_sync_mode` now use `/omni/kit/plugin/syncUsdLoads`. Synchronous loading takes effect through these entry points in 6.0.1.

## Core USD and transform utilities

### Clone environment IDs and replication cleanup

**4.5.0** (4.5.0-update-2). Pass `enable_env_ids=True` to `Cloner.clone()` when co-locating physics-replicated environments. Disabling replication on a clone call leaves existing replication registered unless you explicitly request unregistration.

### Euler angle input order

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Pass `[roll, pitch, yaw]` in XYZ order to the experimental `euler_angles_to_quaternion()` and `euler_angles_to_rotation_matrix()` helpers in both extrinsic and intrinsic mode. Remove any input reversal used to compensate for the old convention.

### Experimental ground plane and plane shape

**5.1.0** (5.1.0-update-2). `isaacsim.core.experimental.objects` adds a `GroundPlane` object and support for the USD `Plane` shape.

### Experimental scalar inputs

**5.1.0** (5.1.0-update-2). The experimental materials, objects, and prims extensions accept basic Python `bool`, `int`, and `float` values as inputs.

### Experimental stage utilities

**5.1.0** (5.1.0-update-2). `isaacsim.core.experimental.utils` can set stage units, read and set the up axis and time codes, save and close the stage, and generate the next free path. Its prim utilities can create prim attributes.

### Experimental USD objects

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `isaacsim.core.experimental.objects` now supports USD camera authoring. Its shape classes accept a `colors` parameter for display colors.

### Fabric transform attributes

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `XformPrim` creates `FabricHierarchyLocalMatrix` and `FabricHierarchyWorldMatrix` when they are missing, so code reading these Fabric transforms can rely on the wrapper to initialize the attributes.

### In-memory USD stages

**5.0.0** (5.0.0-update-2). `SimulationContext` and `SimulationManager` support in-memory stages. Core stage utilities can create an in-memory stage and scope it to the current thread, and the Cloner supports cloning in Fabric.

### Relative transforms and camera look-at

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). In `isaacsim.core.experimental.utils`, use `transform.compute_relative_transform` with world matrices or `xform.get_relative_transform` with USD prims. `transform.look_at_matrix` builds a `Gf.Matrix4d` camera transform from eye and target positions and handles collinear inputs.

### Single-prim transform preservation

**5.0.0** (5.0.0-update-2). Set `reset_xform_properties=False` when wrapping a single prim whose authored transform ops need to survive. The articulation state and controller nodes now preserve those ops when they construct their wrappers.

### USDRT pose writes

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). USDRT pose updates preserve non-unit scale across experimental prims and utilities.

## Code servers and menu integration

### Code editor server defaults

**5.0.0** (5.0.0-update-2). The Jupyter and VS Code servers bind to `127.0.0.1` by default. The Jupyter extension dropped the classic Notebook interface, and the VS Code extension defaults `carb_logs` to `False`.

### Kit menu callbacks

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Extension menu registrations moved from `onclick_fn` to `onclick_action`. Update menu registrations that still pass the deprecated callback field.

### Python code server authentication

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Enable `require_auth` and set `auth_token`, or leave the token empty for the server to generate one on startup. Clients send the `auth_token` JSON field or a `# isaacsim-python-server-token:` raw-source header.

### Python code server requests and background tasks

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `isaacsim.code_editor.python_server` accepts raw Python or a JSON envelope with `code`, `args`, `timeout`, `context`, and `fire_and_forget`, and named contexts keep independent globals. TCP clients finish the request with EOF before reading the reply.

```json
{"code": "print('ready')", "context": "setup", "timeout": 5}
```

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). A request with `fire_and_forget` returns a `task_id` immediately. Send an `introspect` request to query `contexts`, `context`, `tasks`, `task`, or `status`, or to `delete_context`.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `execution_timeout` and `keepalive_interval` both default to `0`, and requests can supply a `timeout` in their JSON envelope.

## Benchmarks and UI testing

### Benchmark recorders and metrics

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Configure the `rtf_stability` recorder with `/exts/isaacsim.benchmark.services/rtf_stability/window_wall_ms` and `/exts/isaacsim.benchmark.services/rtf_stability/export_window_samples`, with a default wall-time window of 100 ms. Benchmark frame-time sample trimming is off by default.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Pass `recorders=` to `BaseIsaacBenchmark` to select recorders and use `DEFAULT_RECORDERS` as the starting list. Register custom recorders with `@MeasurementDataRecorderRegistry.register()` and read frame-time recorder data through `sample_count` and `samples`.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Remove uses of `IsaacUpdateFrametimeCollector` and the `gpu_frametime=True` constructor option. `BaseIsaacBenchmark` and `BaseIsaacBenchmarkAsync` now share recorder logic, and each phase stops and collects the recorders it started.

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `isaacsim.benchmark.services` reports `Num App Updates` per phase. It also tracks CPU usage for the process and reports single-core mean, minimum, and maximum usage for the main thread.

### Benchmark service compatibility

**4.5.0** (4.5.0-update-2). Migrate `omni.isaac.benchmark.services` to `isaacsim.benchmark.services` and `omni.isaac.benchmarks` to `isaacsim.benchmark.examples`. Remove uses of `utils.SyncMode` and `utils.SampledScope`. The default backend is `OmniPerfKPIFile`, and asynchronous benchmarking is enabled conditionally outside standalone workflows.

### UI test utilities

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Use `MenuUITestCase` for menu UI tests, `find_enabled_widget_with_retry()` to poll for an enabled widget, and `wait_for_widget_enabled()` if the widget has already been found. Widget lookup with `find_widget_with_retry()` is also available as a standalone function in `menu_utils`.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). `isaacsim.test.utils.image_capture` exposes `capture_app_screenshot_async` for the whole application, `capture_viewport_screenshot_async` for a viewport, and `capture_frame_sequence_async` for multiple frames. Use `isaacsim.test.utils.image_io.save_annotator_data` to save array, dictionary, or PNG outputs.

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `menu_click_with_retry()` polls until each submenu is visible and available before following the next part of the menu path. `MenuUITestCase` also provides `new_stage()`.
