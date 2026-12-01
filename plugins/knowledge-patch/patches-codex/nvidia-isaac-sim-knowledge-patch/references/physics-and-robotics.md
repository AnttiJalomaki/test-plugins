# Physics and robotics

Each item is scoped to its attributed release or developer build.

## Physics, contacts, deformables, and articulation data

### Floating-base inverse dynamics

(4.5.0)

PhysX extends inverse-dynamics support for floating-base articulations to gravity and Coriolis compensation and mass-matrix computation.

### Articulation centroidal queries

(4.5.0)

PhysX adds APIs to compute an articulation’s center of mass and centroidal momentum matrix.

### CPU SDF colliders

(4.5.0)

Signed-distance-field triangle-mesh colliders now work with CPU simulation.

### Compliant mimic joints

(4.5.0)

Articulation mimic joints can use compliant constraints, which can improve stability in manipulation scenarios.

### OmniPVD state and error capture

(4.5.0)

OmniPVD can capture state before and after simulation, display it on a dedicated state timeline, and capture the error stream.

### GPU inverse-dynamics acceleration reports

(4.5.0)

Acceleration reports after GPU inverse-dynamics computations now reflect the computed acceleration in cases that previously reported zero.

### Joint friction and motor torque limits

(5.0.0)

Use `PhysxJointAxisAPI` for Stribeck-like joint friction and `PhysxDrivePerformanceEnvelopeAPI` for electric-motor torque limits that vary with speed.

### Beta deformable schema

(5.0.0)

The beta schema replaces separate particle-cloth and deformable-body workflows with support for surface and volume deformables. Enable it in Physics preferences and restart Isaac Sim.

### Spline-driven surface velocity

(5.0.0)

Use `PhysxSplinesSurfaceVelocityAPI` to make surface velocity follow a path authored as `UsdGeomBasisCurves`.

### Articulation contact solve order

(5.1.0)

Enable the option to solve articulation collision contacts last to reduce gripper penetration when joint parameters are poorly tuned.

### Experimental Newton physics

(6.0.0)

Use `isaacsim.core.experimental` for engine-neutral physics data. Newton provides experimental C++ and Python tensor APIs modeled on the PhysX APIs, and tensor-backed ROS 2 and OmniGraph nodes support Newton alongside PhysX. URDF and MJCF importers can author Newton schemas, and importers and robot policies select Newton-compatible USD variants when Newton is active.

### Named articulation actions

(4.5.0-update-2)

`ArticulationActions` accepts a `joint_names` argument.

### Volume deformable queries

(5.1.0-update-2)

`isaacsim.core.experimental.prims` can compute rotations, stresses, and gradients for volume deformable bodies.

### Articulation reaction forces by joint name

(5.1.0-update-2)

The articulation view resolves joint names to indices when querying measured joint reaction forces and torques. Callers supplying joint names can rely on the view to resolve the indices.

### Newton tensor views

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Pass `backend="newton"` to `omni.physics.tensors.create_simulation_view()`. `Articulation` exposes link, joint, and DOF names and indices before physics initialization, in the same order used after initialization.

### Newton direct-actuator control

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

For imported `mujoco:actuator` prims in `CTRL_DIRECT` mode, Newton's tensor API maps `set_dof_stiffnesses()`, `set_dof_dampings()`, and `set_dof_position_targets()` to MuJoCo PD actuator parameters.

### Newton contact defaults

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Newton's collision pipeline is the default when using the MuJoCo solver. Static colliders use a default `shape_gap` of `0.0`.

### Unfiltered contact reports

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`IPrimDataReader` provides `enableContactReporting()` and `getContactReport()` for capturing all contacts for prims, with result structs defined in `IPrimDataReader.h`. The provider implementation moved to `isaacsim.core.experimental.primdata`.

### Legacy particle and cloth APIs

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`ParticleMaterial` lift and drag arguments and accessors are deprecated no-ops after the corresponding PhysX attributes were removed. The legacy cloth and deformable implementations in `isaacsim.core.api` and `isaacsim.core.prims` are error stubs.

### Removed PhysX residual queries

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Remove `enable_residual_reporting()`, `get_solver_velocity_residual()`, and `get_solver_position_residual()` calls on `PhysicsContext`. Experimental `Articulation` drops `enable_residual_reports()` and `get_solver_residual_reports()`, and legacy `Articulation` and `SingleArticulation` drop `enable_residual_reports()`, `get_position_residuals()`, and `get_velocity_residuals()`.

### Experimental rigid-body contact tracking

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

`isaacsim.core.experimental.prims.RigidPrim` exposes `set_enabled_contact_tracking()` and `get_enabled_contact_tracking()`. Read aggregate forces with `get_net_contact_forces()` or `get_contact_force_matrix()`, and retrieve detailed contact and friction data with `get_contact_force_data()` and `get_friction_data()`.

### Native articulation DOF metadata

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

`IArticulationDataView.getDofNames()` and `getDofTypes()` return metadata in articulation order. For Newton, Python supplies this metadata through `IPrimDataReader.setArticulationDofMetadata()`.

### Drive performance envelope queries

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Experimental articulation drive-model property queries return values only for DOFs that have `PhysxDrivePerformanceEnvelopeAPI` applied. Account for that subset when matching results to joints.

### Newton solvers and scene configuration

(2026-09-nvidia-isaac-sim-release-notes)

The experimental Newton backend uses Newton 1.5.0 and adds support for Vertex Block Descent (VBD) and Extended Position-Based Dynamics (XPBD). Move solver properties backed by USD schemas from `MuJoCoSolverConfig` and `XPBDSolverConfig` to the Newton physics scene because those config fields were removed.

### Newton contacts and robot authoring

(2026-09-nvidia-isaac-sim-release-notes)

Newton supports hydroelastic contacts. The UI can author robots with MuJoCo and Newton schemas.

### Newton dependency versions

(2026-10-nvidia-isaac-sim-release-notes)

The Newton backend uses Newton 1.6.1, MuJoCo and MuJoCo Warp 3.12.0, `mujoco-usd-converter` 0.6.1, `newton-usd-schemas` 0.5.0, and Warp 1.17.0.

### Newton drive classes and actuator order

(2026-10-nvidia-isaac-sim-release-notes)

The actuator API supports Newton 1.6 drive classes and batches compatible USD-authored actuators. `ArticulationActuators.from_actuators` now preserves the supplied group order, so sort the inputs explicitly if downstream code requires DOF order.

### Newton solver outputs

(2026-10-nvidia-isaac-sim-release-notes)

Set `NewtonSolverOutputConfig` before physics initialization to request contact-force and articulation solver outputs.

### MuJoCo friction cone

(2026-10-nvidia-isaac-sim-release-notes)

Use the optional `MuJoCoSolverConfig.cone` override to select the MuJoCo friction cone.

### Newton articulation and contact queries

(2026-10-nvidia-isaac-sim-release-notes)

Newton articulation views support reading and setting joint friction, querying incoming joint wrenches and projected DOF forces, and computing gravity and Coriolis compensation forces on CPU and GPU. Newton rigid-contact queries now convert body-local contact points to world space correctly.

### Newton tensor views after model rebuilds

(2026-10-nvidia-isaac-sim-release-notes)

After Newton rebuilds its model, rigid-body, articulation, and rigid-contact views return `False` from `check()`. Recreate an invalid view before using it again.

### Newton state and tensor writes

(2026-10-nvidia-isaac-sim-release-notes)

`NewtonStage.state_temp` is always `None` in 6.2. Even substep counts now preserve all substeps and tensor-view writes, including during CUDA graph capture.

### Newton tensor setter inputs

(2026-10-nvidia-isaac-sim-release-notes)

Articulation and rigid-body setters accept boolean masks, and coordinate-layout position targets work with floating-base robots.

## Robot assets, import, export, and validation

### Robot asset variants

(4.5.0)

Robot assets can provide variants specifically for animation, physics simulation, or sensor simulation. Select the variant that matches the intended use.

### Importer entry points

(4.5.0-update-2)

URDF and MJCF importing moved to **File → Import**. The ROS 2 node-based URDF workflow moved under **File** and is available through the `URDFImportFromROS2Node` command in `isaacsim.ros2.urdf`.

### URDF export metadata and resource paths

(4.5.0-update-2)

The exporter generates material-derived `.mtl` files alongside OBJ meshes, includes USD inertia values, and uses the Isaac name override for a frame when present. Enable the ROS URI file-prefix option when exported resource paths need ROS URIs.

### URDF export from an open stage

(5.0.0-update-2)

Open the USD on the stage before exporting. URDF export options are now in the **File** menu’s export dialog, and the separate export-from-file option was removed.

### Robot schema in importers

(5.0.0-update-2)

The MJCF and URDF importers author robot-schema metadata, and the MJCF importer supports equality constraints. Robot Schema classes now use the `Isaac` prefix, and the parsing utilities build a kinematic tree from schema joint relationships.

### URDF mimic joint limits

(5.0.0-update-2)

Imported mimic joint limits now account for the sign of the gear ratio. Check any limit overrides that compensated for the previous behavior when reimporting a robot.

### URDF export mesh paths

(5.1.0-update-2)

The URDF export UI supports local mesh paths.

### URDF import with missing meshes

(5.1.0-update-2)

The importer logs missing meshes as errors and continues importing the URDF. Inspect the error log for missing geometry even when the import completes.

### URDF fixed-joint merging

(5.1.0-update-2)

Fixed-joint merging preserves a child link with a defined mass. Reference frames can still merge into their parent.

### Asset inertia validation

(5.1.0-update-2)

`isaacsim.asset.validation` checks the triangle inequality for diagonal inertia components. Each component must be at most the sum of the other two.

### URDF and MJCF base selection

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Set `fix_base=True` on `URDFImporterConfig` or `MJCFImporterConfig` to fix the base to the world, `False` for a floating base, or `None` to preserve the source asset's base authoring. `None` is the new default for MJCF, and the import dialogs expose the three choices as **Fixed**, **Mobile**, and **Source**.

### URDF round-trip data

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Keep the `isaac:source_*` XML comments when round-tripping URDF so reimport can restore `DriveAPI` gains, MuJoCo actuator parameters, PhysX armature, capsule and cone geometry, and spherical and D6 joints. The standard URDF `<dynamics>`, `<limit effort>`, and `<calibration reference_position>` fields carry passive joint properties.

### URDF exporter dependencies

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Use `UsdToUrdfConverter` from the `isaacsim.asset.exporter.urdf` API extension and enable `isaacsim.asset.exporter.urdf.ui` for the export dialog. The exporter now serializes the scale of instanceable geometry containers in the URDF `<mesh scale=...>` attribute.

### Batch robot imports and URDF package lookup

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

The URDF and MJCF dialogs can import multiple files with independent options for each file. The URDF dialog also fills each file's ROS package table from the `package://` references it finds.

### Imported articulation and mimic schemas

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

URDF and MJCF importers now author `NewtonArticulationRootAPI` with `newton:selfCollisionEnabled` in place of `PhysxArticulationAPI`. Mimic joints use `NewtonMimicAPI` with `newton:mimicJoint`, `newton:mimicCoef0`, and `newton:mimicCoef1`, and the runtime consumes that schema directly.

### MJCF joint layout across physics variants

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Multiple single-axis joints between the same pair of bodies become a single D6 joint in the PhysX overlay. The MuJoCo and Newton variants keep the individual per-DOF joints, so joint paths and topology can differ across variants of the same imported asset.

### Imported link density

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`apply_link_density()` in `isaacsim.asset.importer.utils` applies `MassAPI` as needed before setting density and skips links with an authored positive `physics:mass`. Density authoring adds `MassAPI` only for non-default density in the importers, and the separate `add_rigid_body_schemas()` pass is slated for removal.

### Asset Structure 3.0 file layout

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

The URDF and MJCF 3.0 importers write geometry as binary USDC and materials, instances, base, and physics layers as text USDA. Separate MuJoCo and PhysX definitions let the two engines use different tuning values.

### Importer UI and joint tuning

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Enable `isaacsim.asset.importer.urdf.ui` for the URDF import dialog. The `isaacsim.ros2.urdf` extension depends on that UI and uses URDF importer 3.x, and joint tuning for both URDF and MJCF imports now lives in Gain Tuner.

### MJCF scene import

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

The MJCF importer adds a scene import option. The importer now uses `isaacsim.pip.newton` in place of its pip prebundle dependency.

### MJCF Kit command deprecations

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

`MJCFCreateImportConfig` and `MJCFCreateAsset` are deprecated in 6.0.0 GA. Use `MJCFImporterConfig` and `import_mjcf()` for Python import workflows.

### PhysX dependencies in asset tooling

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

`isaacsim.asset.exporter.urdf` explicitly depends on `omni.physics.physx`. The heightmap importer uses `isaacsim.core.experimental.objects` for ground-plane creation and drops its PhysX dependency for that operation.

### Asset validation tiers

(2026-09-nvidia-isaac-sim-release-notes)

Use the corresponding SimReady foundation validation tiers for physics, joint, drive, robot-schema, and material checks. These rules moved out of `isaacsim.asset.validation`.

### URDF export limit validation

(2026-10-nvidia-isaac-sim-release-notes)

Export validates required position and velocity limits before writing and raises `ValueError` for invalid limits. Continuous joints may omit both effort and velocity limits.

### URDF effort defaults and mimic bounds

(2026-10-nvidia-isaac-sim-release-notes)

Eligible actuated joints without authored force limits export `effort=1e6`, while passive mimic followers can export zero independent effort and inherit bounds from the source joint. Author force limits explicitly if the synthesized effort is unsuitable.

### URDF mesh and texture export

(2026-10-nvidia-isaac-sim-release-notes)

The exporter supports UDIM textures. Export now filters collision geometry correctly and applies scale once to meshes shared by the visual and collision geometry.

## Asset transformation and collection

### Standalone asset transformation

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`isaacsim.asset.transformer.rules.DEFAULT_PROFILE_PATH` points to the bundled `isaacsim_structure.json` profile. Call `register_all_rules()` from the rules extension when running profiles outside the Kit extension lifecycle.

### Custom asset transformation rules

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Treat `RuleInterface`'s `args["input_stage"]` as read-only, including its session layer. For temporary overrides, open a private `Usd.Stage` from `args["input_stage_path"]` and author in that stage's session layer.

### Prim routing configuration

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`PrimRoutingRule` raises `ValueError` for missing or empty `prim_types`. To skip routing, set the rule's `enabled` option to `false`.

### Asset transformation rules for physics and geometry

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`isaacsim.asset.transformer.rules` adds `MergeMeshRule` for merging visual meshes under rigid bodies and `MjcToPhysxConversionRule` and `UrdfToMjcPhysxConversionRule` for translating joint and actuator properties. The bundled profile now runs `JointStateAPIRule` to add missing PhysX joint-state schemas to non-fixed joints.

### Built-in MDL lookup

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Use `is_builtin_mdl()` and `canonical_builtin_mdl_path()` in the asset transformer rules in place of `BUILTIN_MDL_FILES` and `BUILTIN_MDL_PATH_SUFFIXES`. Canonical forms such as `OmniPBR.mdl` resolve through Kit's material search paths.

### Deferred deletion in asset transformer rules

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

Use `RuleInterface.request_deletion` to queue a manager-owned working file for removal, and use `get_pending_deletions` to inspect the queue. The manager releases its working stage before draining the queue after each rule, so a rule that converts `payloads/<base>.usd` to `.usda` can avoid deleting a layer that is still open on Windows.

### Asset transformer dependency paths

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

The 6.0.0 GA transformer resolves relative dependencies against the source root layer directory first and then against used sublayer directories. It leaves URI-style paths such as `omni://` intact and writes remapped relative paths with forward slashes on Windows.

### Asset Transformer stage saves

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

In 6.0.0 GA the Asset Transformer UI reads the stage from disk and prompts to save both new stages and stages with unsaved edits. Custom experiences that enable `isaacsim.asset.transformer.ui` now pull in `omni.kit.window.file` for that save operation.

### Asset Transformer mimic joints

(2026-10-nvidia-isaac-sim-release-notes)

Asset Transformer preserves mimic metadata during conversion and reports conversion readiness.

### Asset Transformer texture routing

(2026-10-nvidia-isaac-sim-release-notes)

`MaterialsRoutingRule` now defaults to a lowercase `textures` directory and preserves existing directory casing and explicit folder settings. Set the texture-folder option if your pipeline requires a different casing for new directories.

### Asset collection

(2026-10-nvidia-isaac-sim-release-notes)

`_collect_assets` preserves files that were already collected when you rerun collection.

## Robot schemas, assembly, inspection, and poses

### Robot Assembler articulation utilities

(4.5.0-update-2)

`RobotAssembler.move_articulation_root()` was deprecated as articulation utilities moved to `isaacsim.core.utils.articulations`. Use `find_all_articulation_base_paths()` from that module to discover articulations on the stage.

### Robot USD schema

(4.5.0-update-2)

Replace `omni.usd.schema.isaac` with `isaacsim.robot.schema`. The 4.5 schema is codeless and ships with C-header and Python utilities.

### Robot Assembler payloads and variants

(5.0.0-update-2)

Assemblies made directly on the source robot can apply changes on payloads and configure them with variants. Use the Robot Assembler API for scripted assembly as the old script-generation feature was removed.

### Robot schema relationship authoring

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`PopulateRobotSchemaFromArticulation` and `RecalculateRobotSchema` default to `traversal="dfs"`, also accept `"bfs"`, and author link and joint relationships as prepend list ops. Pass `force_update=True` to `RecalculateRobotSchema` to rebuild the relationships and author cross-layer `deletedItems`.

### Saving composed robot schema edits

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`SaveRobotSchemaToRobotLayer` writes composed robot schema state to the layer that authors `IsaacRobotAPI`, translating paths for references. The **Tools → Robotics → Joint Inspector** exposes this operation as **Save to Robot Layer** and supports per-axis edits with PhysX and MuJoCo column sets.

### Robot component discovery

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`GetAllRobotComponents` in `isaacsim.robot.schema` returns prims in a robot subtree with Isaac robot, link, joint, site, or reference-point APIs. `GenerateRobotLinkTree` now includes the links and joints of attached sub-robots in the parent's kinematic tree.

### Robot Assembler variant paths

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`RobotAssembler` saves variant payloads under `payloads/<variant_set>/<variant_name>.usd` relative to the base asset.

### Robot Assembler lifecycle

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Call `RobotAssembler.reset()` explicitly to tear down an in-progress assembly. The former public `assemble_rigid_bodies()` and `create_fixed_joint()` helpers are private.

### Robot Poser IK results

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`RobotPoser.apply_pose()` accepts a `PoseResult` as well as a joint-name-to-position dictionary. Pass the result directly to skip pose application automatically when `success=False`.

### Robot Inspector

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

The default and SDG layouts call the former **Robot Hierarchy** window **Robot Inspector**. Robot Inspector supports flat and nested link views and can fix or disable joints for debugging.

### Robot self-collision visualization

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Use **Tools → Asset Editors → Robot Self-Collision Detector** to visualize overlapping colliders.

### Robot kinematic chains

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

`isaacsim.robot.schema.KinematicChain` builds and caches chains between arbitrary start and end prims. Use `compute_fk()` for forward kinematics with intermediate joint transforms and `compute_fk_and_jacobian()` for forward kinematics and the spatial Jacobian.

### Robot inverse kinematics and anchored poses

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

`IKSolverRegistry` supports pluggable `IKSolver` implementations and defaults to the Levenberg–Marquardt `IKSolverLM`, which clips to joint limits. `KinematicChain.teleport()` writes computed body transforms to USD, and `teleport_anchored()` keeps the specified link fixed while applying the joints.

### Robot named-pose schema

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Use `CreateNamedPose` to author an `IsaacNamedPose` prim. Retrieve named poses with `GetAllNamedPoses` and inspect their start link, end link, joints, values, fixed flags, and validity with the `GetNamedPose*` utilities.

### Robot site and DOF-offset migration

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Replace `ApplyReferencePointAPI` with `ApplySiteAPI`, or detect sites on link-child Xforms with `DetectAndApplySites` and register them with `AddSitesToRobotLinks`. `UpdateDeprecatedSchemas` migrates reference points to sites, and `UpdateDeprecatedJointDofOrder` replaces old per-axis DOF offset attributes with the `DofOffsetOpOrder` token array.

### Incremental robot schema repair

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

`ValidateRobotSchemaRelationships` reports valid and invalid links and joints. An incremental `RecalculateRobotSchema` preserves the order of valid existing relationships, appends newly discovered items, and removes invalid entries.

### Robot schema allowed tokens

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

Use `isaacsim.robot.schema.get_allowed_tokens(attribute)` to retrieve the `allowedTokens` declared for an attribute in the bundled `RobotSchema.usda`.

### Robot site authoring in the Property panel

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

The Property panel can apply `IsaacSiteAPI` to an Xformable prim.

### Robot Poser imports

(2026-09-nvidia-isaac-sim-release-notes)

Import Robot Poser kinematics, math, and inverse kinematics APIs from `isaacsim.robot.poser`. These APIs were removed from `isaacsim.robot.schema`.

## Controllers, policies, motion generation, and grippers

### Ackermann graphs and stop behavior

(4.5.0-update-2)

Use the new `OgnAckermannController` for the higher-fidelity four-wheel-drive model. The previous node is now `OgnAckermannControllerDeprecated`. Both `OgnROS1SubscribeAckermann` and `OgnROS2SubscribeAckermann` zero their command outputs when simulation stops.

### Policy inference and controller removal

(4.5.0-update-2)

Use `isaacsim.robot.policy.examples` for the policy controller and the Isaac Lab environment-config loader. Supply the articulation root separately when it differs from the robot root prim. The extension dropped the optimized Unitree quadruped controller and its standalone and ROS examples.

### Manipulator and gripper inputs

(5.0.0-update-2)

Supply the end-effector prim path when creating a manipulator. The `end_effector_prim_name` argument was removed, and `ParallelGripper` supports mimic-joint claws driven through a single joint.

### UR10 kinematic end effector

(5.0.0-update-2)

Use `ee_link` as the end-effector link in the UR10 robot description. The motion-generation configuration also updates its joint limits to match the USD asset.

### Surface gripper control

(5.0.0-update-2)

`isaacsim.robot.surface_gripper` provides a tensor API through the gripper view. The robot schema now includes a surface-gripper component with a corresponding property panel.

### Suction and surface gripper APIs

(5.1.0-update-2)

Suction Gripper status uses enums. The surface-gripper extension also exposes a USD-write option for simulation and a C++ interface for batched updates.

### Warp-based UR target following

(5.1.0-update-2)

`isaacsim.robot.manipulators.examples` provides Warp-based UR robot functionality and an inverse-kinematics target-following task for the UR10e.

### Surface gripper graph inputs

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`OgnSurfaceGripper` version 3 adds `Open` and `Close` execution inputs alongside `Toggle`, with precedence `Close`, `Open`, then `Toggle` when inputs fire together. Attachments without an authored `isaac:forwardAxis` use `X`.

### Surface gripper creation API

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Replace the `CreateSurfaceGripper` Kit command with `create_surface_gripper()` from `isaacsim.robot.surface_gripper`.

### cuMotion controller and robot loading

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

`CumotionWorldInterface` accepts a `device` argument recognized by `wp.get_device()`, and `RmpFlowController` accepts `maximum_substep_size` for integration substeps. `load_cumotion_robot()` normalizes URDF text in memory for urdfdom 4.0.1, so generated URDFs can load with required default fields filled in and the original file preserved.

### Task-based differential IK

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Use `isaacsim.robot_motion.pink` for task-based differential inverse kinematics and `isaacsim.robot_motion.pink.examples` for example integrations. Legacy motion-generation example dependencies under `isaacsim.robot_motion.motion_generation.tutorials` were renamed to `isaacsim.robot_motion.motion_generation.examples` and are deprecated.

### Motion planning scenes

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

The experimental motion-generation API syncs a planning scene to USD while keeping collision geometry separate and lets controllers be composed. Its cuMotion integration shares a collision-world state across collision-aware algorithms, and the property UI can edit `IsaacMotionPlanningAPI`'s `collisionEnabled`.

### Ackermann rear-wheel steering

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

Enable `invertSteering` on the Ackermann Controller OmniGraph node, or `invert_steering` in the experimental Python controller, for rear-wheel-steered robots such as forklifts.

### Differential controller graph shortcut

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

The Differential Controller shortcut now assigns joints and indices in left-wheel, right-wheel order. Joint index `0` is valid and `-1` is the unset index.

### Wheeled robot solver compatibility

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

The core archive ships `osqp==1.0.5`. For controllers ported from the earlier wheel examples, pass problem data by keyword to `OSQP.setup()`.

### Exported robot policies

(2026-09-nvidia-isaac-sim-release-notes)

Exported policies support ONNX, exported actuator configurations, and observation history, with deployment examples for PhysX and Newton. Replace `PolicyController` and the articulation-owning classes in `isaacsim.robot.policy.examples` with `PolicySpec`, `RobotPolicyRunner`, and the matching bundled policy specification because the legacy classes now raise `RuntimeError` with replacement code when constructed. [Migration guide](https://docs.isaacsim.omniverse.nvidia.com/latest/migration_guides/isaac_sim_6_1/robot_policy_examples.html)

### Virtual Gantry

(2026-09-nvidia-isaac-sim-release-notes)

Use the Virtual Gantry schema, runtime, or UI to suspend a robot during bring-up or policy testing on PhysX or Newton.

### Motion controller interface

(2026-09-nvidia-isaac-sim-release-notes)

The differential-drive, Ackermann, and holonomic controllers in `isaacsim.robot_motion.controllers` now use the `BaseController` API.

### Cortex removal

(2026-10-nvidia-isaac-sim-release-notes)

Remove Cortex imports, sample dependencies, and menu integrations from 6.2 applications. Replace requests for the removed `RMPflowCortex` policy with a supported policy such as `RMPflow` or the UR10 `RMPflowSuction`, and sequence actions in the application.

### Newton defaults in robot policy examples

(2026-10-nvidia-isaac-sim-release-notes)

The robot policy examples preserve authored MuJoCo joint-limit solver references when applying Newton defaults.

### Holonomic speed limits

(2026-10-nvidia-isaac-sim-release-notes)

`HolonomicController` now defaults to `None` for unlimited speed. Handle `None` when reading limits and use finite, non-negative limits when speed saturation is required.

## Gain tuning and system identification

### Joint gain tuning

(5.0.0-update-2)

The gain tuner can save changes directly to the physics layer and offers sequential tests plus natural-frequency and damping-ratio inputs. It selects position or velocity commands based on the gains and supports switching the joint drive between acceleration and force modes.

### Gain tuner test defaults

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

**Snap to Limits** is the default test in **Tools → Robotics → Asset Editors → Gain Tuner**, with per-joint pass, blocked, or fail results. `GainTuner` exposes a `RobotTest` registry and `get_test_result_metrics()`.

### Gain tuner drive mode values

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Code using numeric `JointDriveMode` values should treat `MIMIC` as `3`.

### Gain Tuner on Newton

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Gain Tuner reads link mass, center of mass, and inertia via `get_link_masses()`, `get_link_coms()`, and `get_link_inertias()` on experimental `Articulation`. This replaces its PhysX mass-property query dependency and lets it work with Newton.

### XRDF 2.0

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

`isaacsim.robot_setup.xrdf_editor` can load and export XRDF 2.0.

### Gain Tuner stress tests

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

The 6.0.0 GA Gain Tuner adds a **Stress Test** with **Random Walk** and **Adversarial** modes, per-mode duration controls, and toggles for self-collisions and velocity limits.

### Gain Tuner physics-layer saves

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

**Save Gains to Physics Layer** locates `physics.usda` or `_physics.usd` through the joint's prim stack and nested sublayers or the conventional `payloads/Physics/physics.usda` beside the root asset.

### XRDF export and file helpers

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

The 6.0.0 GA XRDF Editor omits mimic joints from exported XRDF. Use its `xrdf_io` module's `read_xrdf_file` and `write_xrdf_file` helpers for file operations without the UI.

### Robot system identification

(2026-09-nvidia-isaac-sim-release-notes)

The beta System Identification tools optimize robot simulation parameters in both headless and interactive runs.

### Gain Tuner drive parameters

(2026-09-nvidia-isaac-sim-release-notes)

Gain Tuner can tune Newton actuators and edit advanced joint-drive parameters. When migrating natural-frequency conversions, use the `*_position_drive` function names in place of `*_revolute_position` and pass the required `is_angular` argument according to the drive's stored-gain convention.

### Gain Tuner robot selection and test collisions

(2026-10-nvidia-isaac-sim-release-notes)

Gain Tuner discovers joints and links through `robotJoints` and `robotLinks`, including nested robots referenced there. On PhysX and Newton, Gain Tuner can disable articulation self-collision for a test run without editing the asset.

### System identification runtime

(2026-10-nvidia-isaac-sim-release-notes)

Run system identification in the Isaac Sim Python environment because the standalone pip wheel was removed. Remove uses of `runtime.CarbLogHandler` and the Carb logging installation helpers.

### System identification validation and writeback

(2026-10-nvidia-isaac-sim-release-notes)

System identification supports paired untuned and tuned validation replays and transactional USD and live PhysX writeback. Capability checks cover PhysX, Isaac-hosted Newton, standalone Newton MuJoCo, and differentiable Featherstone.

### System identification MuJoCo substeps

(2026-10-nvidia-isaac-sim-release-notes)

Set `simulation.newton.mujoco_substeps` for system-identification runs with stiff drives.

## Teleoperation and episode recording

### Teleoperation and episode recording

(6.0.0)

New extensions support teleoperation and recording or replaying episodes in HDF5.

### Teleoperation input and recording

(2026-09-nvidia-isaac-sim-release-notes)

Teleoperation supports MCAP recording and replay with typed providers for live and MCAP input. It also exposes cross-platform capability discovery and supports non-VR and debug workflows on Windows.

### Teleoperation locomotion and grippers

(2026-09-nvidia-isaac-sim-release-notes)

Teleoperation supports physics-velocity locomotion, configuration-driven floating grippers, and shared Kit OpenXR and CloudXR sessions. Convert old revolute grasp targets from radians to degrees and express prismatic grasp targets in stage linear units.

### Teleoperation grasp and asset paths

(2026-10-nvidia-isaac-sim-release-notes)

Grasp maps can be relative to the gripper definition. Gripper asset references accept asset-root fragments, URIs, absolute paths, and files relative to the definition.

### Teleoperation single-arm IK

(2026-10-nvidia-isaac-sim-release-notes)

Use the single-arm IK profile for velocity-driven base locomotion. IK resolves arm joints by name and leaves gripper DOFs to the gripper controls.

## Terrain, occupancy maps, and conveyors

### Occupancy map export defaults

(5.0.0-update-2)

The occupancy-map image window shows ROS YAML and defaults the generated image rotation to 180 degrees. Check the rotation when comparing new maps with exports from an earlier workflow.

### Conveyor creation API

(nvidia-isaac-sim-6.0.0-release-notes-part-001)

Replace the `CreateConveyorBelt` Kit command with `create_conveyor_belt()` from `isaacsim.asset.gen.conveyor`. Dynamic mesh conveyors now get the `convexHull` collision approximation.

### ROS occupancy map export

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

Use **Save YAML** in the occupancy map visualization window to export the ROS map parameters alongside **Save Image**. **Image File Name** defaults to the stage name and pre-fills the image save dialog, and **Update YAML** updates the image reference without regenerating the map.

### Remote occupancy maps

(nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001)

`OccupancyMap.from_ros_yaml` can load maps through `omni.client`, so map YAML can be supplied from an Omniverse or other supported URL.

### Heightmap terrain generation

(2026-10-nvidia-isaac-sim-release-notes)

**Generate** adds terrain to the current stage by default. Choose **Overwrite Existing** to replace terrain when the current layer can clear it, and opt into a ground plane or lighting as needed.
