# Synthetic Data, Replicator, and Assets

Use the release attribution beside each item to retain its scope. Items marked Prerelease describe Early Developer Release guidance.

## Replicator Agent and reusable behaviors

### Action and event model configuration

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). The action and event generation tools can select models automatically or use locally configured models. Credentials can be updated in the application.

### Actor SDG navigation and settings

**5.1.0**. Actor SDG updated its Navigation Mesh API and removed unused settings. Review Navigation Mesh calls and settings when migrating Actor SDG integrations.

### Behavior-tree JSON generation

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `omni.ai.behavior_tree_gen.core` and `omni.ai.behavior_tree_gen.bridge` generate behavior-tree JSON from natural-language scenario descriptions.

### Replicator Agent behavior configuration

**6.0.0-migration**. Replace text command files and JSON transition maps with inline YAML `routines` and `triggers`, and move top-level `response`, `event`, and `incident` sections into triggers on actor groups. The UI workflow has three steps after the removal of Generate Random Commands and Save Commands.

### Replicator Agent character USD

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Store character definitions in the character USD schema to reuse them across scenes, and spawn characters and assign their behaviors through the agent configuration. Replicator Agent and scene captioning can now produce annotated sensor data and captions from the same run.

### Replicator Agent commands and streaming

**5.0.0**. `isaacsim.replicator.agent` supports custom commands and NavMesh Areas and includes a built-in RTSP writer.

### Replicator Agent configuration and serialization

**6.0.0**. Replicator Agent adds behavior-tree actor control, collision triggers, stop and halt behavior, and custom writers. Review existing serialized agent configurations when upgrading because configuration serialization changed.

**6.0.0-migration**. Move `scene.asset_path` to the required `environment.base_stage_asset_path`, which accepts an Isaac asset-relative path, URL, or absolute path, and validate the migrated config with the Pydantic v2 models. Convert `simulation_length` from 30 FPS frames to `simulation_duration` in seconds (300 frames become 10 seconds), select onboard robot cameras with `camera_prim_paths`, and remove character `filters`.

```yaml
environment:
  base_stage_asset_path: /path/to/scene.usd
simulation_duration: 10.0
```

**4.5.0** (4.5.0-update-2). `IRABasicWriter` supports all Replicator annotators. Configure Simulation Length in frames when migrating agent jobs that previously specified seconds.

### Replicator Agent headless entry point and animation dependency

**6.0.0-migration**. Run headless jobs with `actor_sdg.py` in place of `sdg_scheduler.py` and migrate animation imports and extension dependencies from `omni.anim.people` to `omni.anim.behavior.core`.

### Replicator Agent spawn poses

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Set explicit spawn positions and orientations in the `isaacsim.replicator.agent` group panels to fix character and robot starting poses. Sensor-group placement is optional.

### Reusable Replicator behaviors

**4.5.0**. The modular behavior-scripting workflow lets synthetic-data pipelines reuse persistent, configurable behaviors.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `isaacsim.replicator.behavior` can now run without the property window. For a custom UI, subscribe to `isaacsim.replicator.behavior.EXPOSED_VARS_CHANGED` to refresh when exposed variables change, as `isaacsim.replicator.behavior.ui` does.

## Randomization, writers, and synthetic scenes

### Deformable data generation

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Replicator includes deformable-object synthetic data examples that capture 3D bounding boxes.

### Incident capture and segmentation

**5.0.0**. Use `isaacsim.replicator.incident` to generate box-topple, fire, and fluid-spill events in synthetic scenes.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The FlowUSD fire and smoke writer captures volumetric fire and smoke alongside RGB, depth, and semantic-segmentation outputs from `isaacsim.replicator.incident` workflows.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Semantic-segmentation output from `isaacsim.replicator.incident` now includes spill liquids.

### Mobile-robot animation

**5.0.0**. Use `isaacsim.anim.robot` to control autonomous mobile robot animations.

### Pose writer outputs

**5.0.0** (5.0.0-update-2). `PoseWriter` now reports oriented bounding-box dimensions. Update downstream consumers that interpreted the size as world-axis-aligned extents.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The pose writer supports `pinholeOpenCV` and `fisheyePolynomial` projection modes. DOPE helper utilities moved into `DOPEWriter`.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). The `Pose` annotator returns an empty result for empty semantic types and accepts extent records with trailing metadata.

### Replicator extension and graph migration

**6.0.0**. Replace `isaacsim.replicator.mobility_gen` with `isaacsim.replicator.experimental.mobility_gen` and keep the existing UI extension if used. Replace `isaacsim.replicator.domain_randomization` with `isaacsim.replicator.experimental.domain_randomization`.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). With `isaacsim.replicator.experimental.domain_randomization` enabled, OmniGraph node IDs still use the `isaacsim.replicator.domain_randomization` namespace. The implementation provides compatibility bridges for the legacy context, views, and simulation context.

### Replicator Fabric randomization

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Enable `enableWriteToFabric` for Fabric-based randomization and use `wait_for_render=False` to skip waiting for stage synchronization on a capture step.

```python
import omni.replicator.core as rep

rep.orchestrator.step(wait_for_render=False)
```

### Replicator grasp YAML

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). The loader skips malformed `grasp_phases` entries and reports unknown component names. Check the diagnostics when a configured grasp phase is missing at runtime.

### Replicator interval filtering

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). `OgnIntervalFiltering` writes a flat index array to `outputs:indices` and clears it when no environment matches. Update graph consumers that expect nested indices or rely on earlier matches persisting.

### Replicator material buckets

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Material-property bucket ranges now use the normal distribution's standard deviation directly. Recheck bucket coverage when reusing an existing randomization configuration.

### Replicator Object placement and randomization

**5.0.0**. `isaacsim.replicator.object` provides an embedded preview and a transform-distribution visualizer. Its dependency-randomization examples show how to configure related randomizations.

**4.5.0** (4.5.0-update-2). The Replicator Object bin-pack harmonizer can place instances of the same mutable object at different sizes in a single bin.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `isaacsim.replicator.object` can randomize mass, friction, and restitution across objects. Its scene-generation strategies now include pyramid stacking and force application in either world or local space.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). `isaacsim.replicator.object` supports gravity-stable object placement in bins and an optional fill ratio.

### Replicator PyTorch output

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `PytorchWriter` and `PytorchListener` in `isaacsim.replicator.writers` are deprecated.

### Replicator writer initialization

**5.1.0** (5.1.0-update-2). Initialize custom writers with an empty annotator list before adding their annotators.

```python
self.annotators = []
```

### Scene captions and model configuration

**5.0.0**. `isaacsim.replicator.caption` generates natural-language descriptions of 2D scenes and 3D spatial graphs.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Configure the caption model in either the `isaacsim.replicator.caption` UI or `CaptionAPI`.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). `omni.ai.langchain.agent.chat_iro` accepts user-supplied models and endpoints, including self-hosted NIM endpoints.

### Semantic labels

**5.0.0** (5.0.0-update-2). Replace `add_update_semantics()` with `add_labels()` for `UsdSemantics.LabelsAPI`. Upgrading removes the old `SemanticsAPI`, and `upgrade_prim_semantics_to_labels()` no longer accepts `keep_old_semantics`.

### Synthetic Recorder backend and capture state

**5.1.0** (5.1.0-update-2). `isaacsim.replicator.synthetic_recorder` restores the previous capture-on-play setting after recording.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Use `backend_type` to select Disk or S3 in Synthetic Recorder configurations. The UI's S3 checkbox now switches the actual backend, and the loader still accepts `use_s3` in older configurations.

## MobilityGen and teleoperation

### Headless MobilityGen recording

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). Use `RecordingSession` in `isaacsim.replicator.experimental.mobility_gen` to drive scene building and recording from a script. Its extension also exports `collect_input()` to cache a scene for recording by copying `.usdz` intact or collecting `.usd`, `.usda`, and `.usdc` files with their dependencies, which preserves packaged SPG launchers.

### MobilityGen multisensor recording

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Use `MobilityGenMultiSensorRobot` or `MobilityGenSensorRig` with a YAML `sensor_rig` block scaffolded by `generate_sensor_rigs.py`. Replay renders cameras and reapplies calibration overrides from `sensor_overrides.usda`, while lidar, IMU, and radar are discovered only.

### MobilityGen NuRec detection and replay

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). MobilityGen detects NuRec stages via `ParticleField` prims and limits replay to RGB output.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). MobilityGen uses `isaacsim.replicator.nurec_utils` for shared NuRec detection and rendering utilities. Detection now recognizes `OmniNuRecFieldAsset` and `omni:nurec:isNuRecVolume` in addition to the existing particle representation.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). NuRec replay honors the requested RGB and depth flags. Set those flags explicitly if a replay must retain the previous RGB-only output.

### MobilityGen recording format

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). New recordings use named arrays in `state/common/*.npz` and include the assets needed for replay. Run `migrate_recordings.py` to convert older pickled `.npy` dictionaries.

### MobilityGen replay controls

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). `replay_directory.py` accepts `--warmup_frames`, `--max_frames`, `--skip_completed`, and `--self_contained`. Replay disables multi-GPU rendering and warns when `render_rt_subframes` is below the recommended value for a NuRec scene.

### MobilityGen segmentation

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Instance ID segmentation is separate from semantic segmentation across readers, storage, and legacy recording. Select the stream that corresponds to the labels your consumer expects.

### NuRec teleoperation with SPG

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). In the MobilityGen teleoperation UI, the chase viewport for a Sparse Pixel Gaussian scene uses the scene's authored PPISP graph. Enable `omni.rtx.spg` for these scenes because the teleoperation build checks rendering prerequisites and aborts if they are unmet.

### Teleoperation input, recording, and locomotion

**6.0.0**. New extensions support teleoperation and recording or replaying episodes in HDF5.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Teleoperation supports MCAP recording and replay with typed providers for live and MCAP input. It also exposes cross-platform capability discovery and supports non-VR and debug workflows on Windows.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Teleoperation supports physics-velocity locomotion, configuration-driven floating grippers, and shared Kit OpenXR and CloudXR sessions. Convert old revolute grasp targets from radians to degrees and express prismatic grasp targets in stage linear units.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Grasp maps can be relative to the gripper definition. Gripper asset references accept asset-root fragments, URIs, absolute paths, and files relative to the definition.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Use the single-arm IK profile for velocity-driven base locomotion. IK resolves arm joints by name and leaves gripper DOFs to the gripper controls.

### USDZ mobility assets

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Both the MobilityGen API and its UI can load USDZ assets.

## Robot import and URDF export

### Asset Structure 3.0 file layout

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The URDF and MJCF 3.0 importers write geometry as binary USDC and materials, instances, base, and physics layers as text USDA. Separate MuJoCo and PhysX definitions let the two engines use different tuning values.

### Batch robot imports and URDF package lookup

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). The URDF and MJCF dialogs can import multiple files with independent options for each file. The URDF dialog also fills each file's ROS package table from the `package://` references it finds.

### Imported articulation and mimic schemas

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). URDF and MJCF importers now author `NewtonArticulationRootAPI` with `newton:selfCollisionEnabled` in place of `PhysxArticulationAPI`. Mimic joints use `NewtonMimicAPI` with `newton:mimicJoint`, `newton:mimicCoef0`, and `newton:mimicCoef1`, and the runtime consumes that schema directly.

### Imported link density

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `apply_link_density()` in `isaacsim.asset.importer.utils` applies `MassAPI` as needed before setting density and skips links with an authored positive `physics:mass`. Density authoring adds `MassAPI` only for non-default density in the importers, and the separate `add_rigid_body_schemas()` pass is slated for removal.

### MJCF joint layout across physics variants

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Multiple single-axis joints between the same pair of bodies become a single D6 joint in the PhysX overlay. The MuJoCo and Newton variants keep the individual per-DOF joints, so joint paths and topology can differ across variants of the same imported asset.

### MJCF Kit command deprecations

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). `MJCFCreateImportConfig` and `MJCFCreateAsset` are deprecated in 6.0.0 GA. Use `MJCFImporterConfig` and `import_mjcf()` for Python import workflows.

### MJCF scene import

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The MJCF importer adds a scene import option. The importer now uses `isaacsim.pip.newton` in place of its pip prebundle dependency.

### PhysX dependencies in asset tooling

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `isaacsim.asset.exporter.urdf` explicitly depends on `omni.physics.physx`. The heightmap importer uses `isaacsim.core.experimental.objects` for ground-plane creation and drops its PhysX dependency for that operation.

### Robot import converter versions

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** For this developer build, the importer notes list `urdf-usd-converter` 0.1.0 and `mjcf-usd-converter` 0.1.0a8. Use these pins when matching its standalone converter environment.

### Robot schema in importers

**5.0.0** (5.0.0-update-2). The MJCF and URDF importers author robot-schema metadata, and the MJCF importer supports equality constraints. Robot Schema classes now use the `Isaac` prefix, and the parsing utilities build a kinematic tree from schema joint relationships.

### URDF and MJCF base selection

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Set `fix_base=True` on `URDFImporterConfig` or `MJCFImporterConfig` to fix the base to the world, `False` for a floating base, or `None` to preserve the source asset's base authoring. `None` is the new default for MJCF, and the import dialogs expose the three choices as **Fixed**, **Mobile**, and **Source**.

### URDF export limits, effort, and mimic joints

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Export validates required position and velocity limits before writing and raises `ValueError` for invalid limits. Continuous joints may omit both effort and velocity limits.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Eligible actuated joints without authored force limits export `effort=1e6`, while passive mimic followers can export zero independent effort and inherit bounds from the source joint. Author force limits explicitly if the synthesized effort is unsuitable.

### URDF export resources and geometry

**4.5.0** (4.5.0-update-2). The exporter generates material-derived `.mtl` files alongside OBJ meshes, includes USD inertia values, and uses the Isaac name override for a frame when present. Enable the ROS URI file-prefix option when exported resource paths need ROS URIs.

**5.1.0** (5.1.0-update-2). The URDF export UI supports local mesh paths.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). The exporter supports UDIM textures. Export now filters collision geometry correctly and applies scale once to meshes shared by the visual and collision geometry.

### URDF fixed-joint merging

**5.1.0** (5.1.0-update-2). Fixed-joint merging preserves a child link with a defined mass. Reference frames can still merge into their parent.

### URDF import and export entry points

**6.0.0**. Replace the deprecated `URDFImportFromROS2Node` with `RobotDefinitionReader` and `URDFImporter`.

**4.5.0** (4.5.0-update-2). URDF and MJCF importing moved to **File → Import**. The ROS 2 node-based URDF workflow moved under **File** and is available through the `URDFImportFromROS2Node` command in `isaacsim.ros2.urdf`.

**5.0.0** (5.0.0-update-2). Open the USD on the stage before exporting. URDF export options are now in the **File** menu’s export dialog, and the separate export-from-file option was removed.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Use `UsdToUrdfConverter` from the `isaacsim.asset.exporter.urdf` API extension and enable `isaacsim.asset.exporter.urdf.ui` for the export dialog. The exporter now serializes the scale of instanceable geometry containers in the URDF `<mesh scale=...>` attribute.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Enable `isaacsim.asset.importer.urdf.ui` for the URDF import dialog. The `isaacsim.ros2.urdf` extension depends on that UI and uses URDF importer 3.x, and joint tuning for both URDF and MJCF imports now lives in Gain Tuner.

### URDF import with missing meshes

**5.1.0** (5.1.0-update-2). The importer logs missing meshes as errors and continues importing the URDF. Inspect the error log for missing geometry even when the import completes.

### URDF mimic joint limits

**5.0.0** (5.0.0-update-2). Imported mimic joint limits now account for the sign of the gear ratio. Check any limit overrides that compensated for the previous behavior when reimporting a robot.

### URDF round-trip data

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Keep the `isaac:source_*` XML comments when round-tripping URDF so reimport can restore `DriveAPI` gains, MuJoCo actuator parameters, PhysX armature, capsule and cone geometry, and spherical and D6 joints. The standard URDF `<dynamics>`, `<limit effort>`, and `<calibration reference_position>` fields carry passive joint properties.

## Robot schemas, assembly, and inspection

### Robot Assembler payloads and lifecycle

**4.5.0** (4.5.0-update-2). `RobotAssembler.move_articulation_root()` was deprecated as articulation utilities moved to `isaacsim.core.utils.articulations`. Use `find_all_articulation_base_paths()` from that module to discover articulations on the stage.

**5.0.0** (5.0.0-update-2). Assemblies made directly on the source robot can apply changes on payloads and configure them with variants. Use the Robot Assembler API for scripted assembly as the old script-generation feature was removed.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `RobotAssembler` saves variant payloads under `payloads/<variant_set>/<variant_name>.usd` relative to the base asset.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Call `RobotAssembler.reset()` explicitly to tear down an in-progress assembly. The former public `assemble_rigid_bodies()` and `create_fixed_joint()` helpers are private.

### Robot asset variants

**4.5.0**. Robot assets can provide variants specifically for animation, physics simulation, or sensor simulation. Select the variant that matches the intended use.

### Robot Inspector

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The default and SDG layouts call the former **Robot Hierarchy** window **Robot Inspector**. Robot Inspector supports flat and nested link views and can fix or disable joints for debugging.

### Robot named-pose schema

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Use `CreateNamedPose` to author an `IsaacNamedPose` prim. Retrieve named poses with `GetAllNamedPoses` and inspect their start link, end link, joints, values, fixed flags, and validity with the `GetNamedPose*` utilities.

### Robot schema allowed tokens

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). Use `isaacsim.robot.schema.get_allowed_tokens(attribute)` to retrieve the `allowedTokens` declared for an attribute in the bundled `RobotSchema.usda`.

### Robot schema relationships and repair

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `PopulateRobotSchemaFromArticulation` and `RecalculateRobotSchema` default to `traversal="dfs"`, also accept `"bfs"`, and author link and joint relationships as prepend list ops. Pass `force_update=True` to `RecalculateRobotSchema` to rebuild the relationships and author cross-layer `deletedItems`.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `SaveRobotSchemaToRobotLayer` writes composed robot schema state to the layer that authors `IsaacRobotAPI`, translating paths for references. The **Tools → Robotics → Joint Inspector** exposes this operation as **Save to Robot Layer** and supports per-axis edits with PhysX and MuJoCo column sets.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `GetAllRobotComponents` in `isaacsim.robot.schema` returns prims in a robot subtree with Isaac robot, link, joint, site, or reference-point APIs. `GenerateRobotLinkTree` now includes the links and joints of attached sub-robots in the parent's kinematic tree.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `ValidateRobotSchemaRelationships` reports valid and invalid links and joints. An incremental `RecalculateRobotSchema` preserves the order of valid existing relationships, appends newly discovered items, and removes invalid entries.

### Robot self-collision visualization

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Use **Tools → Asset Editors → Robot Self-Collision Detector** to visualize overlapping colliders.

### Robot site and DOF-offset migration

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Replace `ApplyReferencePointAPI` with `ApplySiteAPI`, or detect sites on link-child Xforms with `DetectAndApplySites` and register them with `AddSitesToRobotLinks`. `UpdateDeprecatedSchemas` migrates reference points to sites, and `UpdateDeprecatedJointDofOrder` replaces old per-axis DOF offset attributes with the `DofOffsetOpOrder` token array.

### Robot site authoring in the Property panel

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The Property panel can apply `IsaacSiteAPI` to an Xformable prim.

### Robot USD schema

**4.5.0** (4.5.0-update-2). Replace `omni.usd.schema.isaac` with `isaacsim.robot.schema`. The 4.5 schema is codeless and ships with C-header and Python utilities.

### XRDF export and file helpers

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `isaacsim.robot_setup.xrdf_editor` can load and export XRDF 2.0.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). The 6.0.0 GA XRDF Editor omits mimic joints from exported XRDF. Use its `xrdf_io` module's `read_xrdf_file` and `write_xrdf_file` helpers for file operations without the UI.

## Asset Transformer and collection

### Asset collection

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). `_collect_assets` preserves files that were already collected when you rerun collection.

### Asset transformation rule lifecycle

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Treat `RuleInterface`'s `args["input_stage"]` as read-only, including its session layer. For temporary overrides, open a private `Usd.Stage` from `args["input_stage_path"]` and author in that stage's session layer.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). Use `RuleInterface.request_deletion` to queue a manager-owned working file for removal, and use `get_pending_deletions` to inspect the queue. The manager releases its working stage before draining the queue after each rule, so a rule that converts `payloads/<base>.usd` to `.usda` can avoid deleting a layer that is still open on Windows.

### Asset transformation rules for physics and geometry

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `isaacsim.asset.transformer.rules` adds `MergeMeshRule` for merging visual meshes under rigid bodies and `MjcToPhysxConversionRule` and `UrdfToMjcPhysxConversionRule` for translating joint and actuator properties. The bundled profile now runs `JointStateAPIRule` to add missing PhysX joint-state schemas to non-fixed joints.

### Asset transformer dependency paths

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). The 6.0.0 GA transformer resolves relative dependencies against the source root layer directory first and then against used sublayer directories. It leaves URI-style paths such as `omni://` intact and writes remapped relative paths with forward slashes on Windows.

### Asset Transformer mimic joints

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Asset Transformer preserves mimic metadata during conversion and reports conversion readiness.

### Asset Transformer stage saves

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). In 6.0.0 GA the Asset Transformer UI reads the stage from disk and prompts to save both new stages and stages with unsaved edits. Custom experiences that enable `isaacsim.asset.transformer.ui` now pull in `omni.kit.window.file` for that save operation.

### Asset Transformer texture routing

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). `MaterialsRoutingRule` now defaults to a lowercase `textures` directory and preserves existing directory casing and explicit folder settings. Set the texture-folder option if your pipeline requires a different casing for new directories.

### Built-in MDL lookup

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Use `is_builtin_mdl()` and `canonical_builtin_mdl_path()` in the asset transformer rules in place of `BUILTIN_MDL_FILES` and `BUILTIN_MDL_PATH_SUFFIXES`. Canonical forms such as `OmniPBR.mdl` resolve through Kit's material search paths.

### Prim routing configuration

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `PrimRoutingRule` raises `ValueError` for missing or empty `prim_types`. To skip routing, set the rule's `enabled` option to `false`.

### Standalone asset transformation

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `isaacsim.asset.transformer.rules.DEFAULT_PROFILE_PATH` points to the bundled `isaacsim_structure.json` profile. Call `register_all_rules()` from the rules extension when running profiles outside the Kit extension lifecycle.

## Asset access, validation, terrain, and maps

### Asset inertia validation

**5.1.0** (5.1.0-update-2). `isaacsim.asset.validation` checks the triangle inequality for diagonal inertia components. Each component must be at most the sum of the other two.

### Asset path resolution and discovery

**4.5.0** (4.5.0-update-2). `isaacsim.storage.native` replaces `omni.isaac.nucleus` and provides a synchronous `is_dir()`. The `get_nvidia_asset_root_path()` and `get_isaac_asset_root_path()` helpers are deprecated.

**5.1.0** (5.1.0-update-2). `isaacsim.storage.native.resolve_asset_path_async()` checks the original location and falls back to the asset root. Asset-root resolution accepts `skip_check` to omit verification, and `find_filtered_files()` and `find_filtered_files_async()` search recursively for USD files with configurable depth and pattern matching.

**5.1.0** (5.1.0-update-2). Use `isaacsim.storage.native.is_local_path()` to distinguish local paths from remote URLs. The extension's `is_absolute_path()` also recognizes HTTP and HTTPS URLs as absolute.

### Asset roots and catalog selection

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Set `ISAACSIM_ASSET_ROOT` in the process environment to override the default root resolved by `isaacsim.storage.native`.

```bash
export ISAACSIM_ASSET_ROOT=/path/to/local/assets
```

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `isaacsim.storage.native` exposes settings for the number of asset-root connectivity retries and the base delay between retries.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Isaac Sim 6.1 changes the default asset root for its SimReady catalog and adds Asset Region Profiles. [Asset access configuration](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/accessing_assets.html)

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Update robot asset references from `Isaac/Robots/` to `Isaac/Robots_Multiphysics/`.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). The default and regional asset roots and asset-pack downloads now point to the 6.2 SimReady catalog. Startup bounds asset-root checks with a 10-second default timeout, up from 5 seconds.

```bash
./isaac-sim.sh --/persistent/isaac/asset_root/timeout=5
```

### Asset validation tiers

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Use the corresponding SimReady foundation validation tiers for physics, joint, drive, robot-schema, and material checks. These rules moved out of `isaacsim.asset.validation`.

### Content Browser navigation and search

**4.5.0** (4.5.0-update-2). Double-click opens the original USD. Use the separate reference action to bring the asset into the current stage, and use the option panel to select a variant on assets that offer one.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). The 6.0.0 GA Content Browser resolves configured folder paths relative to `persistent.isaac.asset_root.default` and uses the defaults from `omni.simready.content.browser`. SimReady search offers File Index, AI, and WSCache modes.

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Use `isaacsim.gui.components.menu.open_content_browser_to_path()` to replace custom actions that opened a folder in the Asset Browser. The Early Developer Release removes the old Asset Browser menu and context-menu entries.

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The Content Browser's experimental **Assets Search** mode supports SimReady Profiles, Features, tags, and natural-language queries.

### Conveyor creation API

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Replace the `CreateConveyorBelt` Kit command with `create_conveyor_belt()` from `isaacsim.asset.gen.conveyor`. Dynamic mesh conveyors now get the `convexHull` collision approximation.

### Heightmap terrain generation

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). **Generate** adds terrain to the current stage by default. Choose **Overwrite Existing** to replace terrain when the current layer can clear it, and opt into a ground plane or lighting as needed.

### Occupancy map export and loading

**5.0.0** (5.0.0-update-2). The occupancy-map image window shows ROS YAML and defaults the generated image rotation to 180 degrees. Check the rotation when comparing new maps with exports from an earlier workflow.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Use **Save YAML** in the occupancy map visualization window to export the ROS map parameters alongside **Save Image**. **Image File Name** defaults to the stage name and pre-fills the image save dialog, and **Update YAML** updates the image reference without regenerating the map.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). `OccupancyMap.from_ros_yaml` can load maps through `omni.client`, so map YAML can be supplied from an Omniverse or other supported URL.
