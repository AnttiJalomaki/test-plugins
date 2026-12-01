# Physics and Simulation

Use the release attribution beside each item to retain its scope. Items marked Prerelease describe Early Developer Release guidance.

## Physics engines and scene configuration

### Experimental Newton physics

**6.0.0**. Use `isaacsim.core.experimental` for engine-neutral physics data. Newton provides experimental C++ and Python tensor APIs modeled on the PhysX APIs, and tensor-backed ROS 2 and OmniGraph nodes support Newton alongside PhysX. URDF and MJCF importers can author Newton schemas, and importers and robot policies select Newton-compatible USD variants when Newton is active.

### MuJoCo friction cone

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Use the optional `MuJoCoSolverConfig.cone` override to select the MuJoCo friction cone.

### Newton contacts and robot authoring

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Newton supports hydroelastic contacts. The UI can author robots with MuJoCo and Newton schemas.

### Newton dependency versions

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). The Newton backend uses Newton 1.6.1, MuJoCo and MuJoCo Warp 3.12.0, `mujoco-usd-converter` 0.6.1, `newton-usd-schemas` 0.5.0, and Warp 1.17.0.

### Newton solver outputs

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Set `NewtonSolverOutputConfig` before physics initialization to request contact-force and articulation solver outputs.

### Newton solvers and scene configuration

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). The experimental Newton backend uses Newton 1.5.0 and adds support for Vertex Block Descent (VBD) and Extended Position-Based Dynamics (XPBD). Move solver properties backed by USD schemas from `MuJoCoSolverConfig` and `XPBDSolverConfig` to the Newton physics scene because those config fields were removed.

### Physics property extensions

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The Early Developer Release drops `omni.kit.property.physx` from the Kit dependency list and adds `omni.kit.property.physics`, `omni.physics.ui`, and `omni.physics.physx.ui`. Check custom experiences that pin the previous physics property extension.

### Physics scene and device defaults

**5.0.0** (5.0.0-update-2). PhysX scene stabilization defaults to off, and requesting a CUDA physics device automatically disables continuous collision detection (CCD). `SimulationContext.clear_instance()` restores the default physics device to `cpu`.

### Physics scene configuration and validity

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Use `PhysicsScene` from `isaacsim.core.simulation_manager` for engine-neutral scene code and `ViewportManager` from `isaacsim.core.rendering_manager` for camera view setup or render-product utilities. Switching engines through `SimulationManager` recreates scene wrappers and clears stale solver-specific scene APIs.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Use `PhysxScene`, `NewtonMjcScene`, and `NewtonXpbdScene` when code needs engine- or solver-specific scene configuration. `get_physics_scene_paths()` lists the stage's physics scenes, and `cleanup_invalid_physics_scenes()` removes tracked scenes whose USD prims have become invalid.

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** In C++, call `PhysicsScene::isValid()` to check the underlying USD prim and `ISimulationManager::cleanupInvalidPhysicsScenes()` to remove invalid scene entries after layer edits.

### Physics simulation interface migration

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Asset validation physics rules use `IPhysicsSimulation.initialize()` and `IPhysicsSimulation.close()` from `omni.physics.core` after removal of `attach_stage()` and `detach_stage()`. The simulation manager also uses `omni.physics` for simulation startup and simulation events.

### PhysicsContext initialization

**4.5.0** (4.5.0-update-2). Remove the `backend` and `device` arguments from `PhysicsContext` construction.

### Remote physics engine selection

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `SimulationManager.get_active_physics_engine()` and `switch_physics_engine()` recognize `"remotesim"`. `create_scene()` supports that engine through `PhysicsScene`, and `Articulation` supports DOF target writes with this backend.

## Simulation stepping, time, and callbacks

### Example simulation controls

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Examples in `isaacsim.examples.base` use `app_utils` for simulation control and can set `rendering_dt`. The updated interactive examples also use `SimulationEvent` for physics callbacks.

### Explicit physics initialization

**5.0.0** (5.0.0-update-2). Call `SimulationManager.initialize_physics()` to control when initialization occurs and account for the two physics steps it executes. `SimulationContext.reset()` and `reset_async()` initialize physics if play has yet to do so, and `/app/player/playSimulations=False` suppresses initialization and warmup on play.

### Fabric updates on physics-only steps

**5.1.0** (5.1.0-update-2). The core API can force a Fabric update during a physics-only step. Toggling Fabric also preserves the configured value of `/physics/outputVelocitiesLocalSpace`.

### Physics callback timing

**5.0.0** (5.0.0-update-2). Replace `IsaacEvents.PHYSICS_STEP` with `IsaacEvents.PRE_PHYSICS_STEP` or `IsaacEvents.POST_PHYSICS_STEP`, depending on when the callback needs to run. `SimulationManager.register_callback()` accepts `order` and `name`, and default callbacks can be enabled or disabled individually.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `SimulationContext.add_physics_callback()` now registers callbacks before the physics step. Move callbacks that consume results of the completed step to the simulation manager's `SimulationEvent.PHYSICS_POST_STEP` event.

### Physics-step graphs on Newton

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). The 6.0.0 GA `OnPhysicsStep` node uses the active backend's `IPhysicsSimulation` events. Graphs using it can execute on Newton as well as PhysX.

### Rendering rate and manual loop mode

**5.0.0** (5.0.0-update-2). Set `/app/runLoops/main/rateLimitEnabled` to `true` for the specified render rate to update `/app/runLoops/main/rateLimitFrequency` and the timeline target framerate. An explicit rendering rate activates manual loop mode independently of the rate limiter, and with `set_defaults=False` the fallback render timestep comes from the stage’s time codes per second.

### Simulation Gate step zero

**4.5.0** (4.5.0-update-2). Set the simulation gate's step input to `0` to suppress downstream execution.

### Simulation time and multitick inputs

**5.0.0** (5.0.0-update-2). Use `isaacsim.core.simulation_manager` for simulation time, step counts, and state. Remove uses of the deleted `IsaacReadTimes` node and the old `*_at_swh_frame` time bindings.

**5.0.0** (5.0.0-update-2). `IsaacReadSimulationTime` and `IsaacReadSystemTime` take `referenceTimeNumerator` and `referenceTimeDenominator` directly. Use `IsaacReadSimulationTimeAnnotator` or `IsaacReadSystemTimeAnnotator` for annotator graphs.

**5.1.0** (5.1.0-update-2). `SimulationManager` returns the current time when its time storage has no samples, which can occur before the first simulation run.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Multitick reads simulation time from the `/ExternalSimulationTime` Fabric prim. The old `set_next_simulation_time` API and `SWHExternalSimulationTime` event parameter were removed.

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** In this developer build, `omni.kit.loop-isaac` exposes the Python binding `set_next_simulation_time()`. When `/rtx/hydra/supportMultiTickRate` is enabled, the run loop receives `SWHExternalSimulationTime`.

### SimulationContext play and pause

**4.5.0** (4.5.0-update-2). `play()`, `play_async()`, `pause()`, and `pause_async()` call the application update loop to apply the timeline change.

### World reset and physics results

**4.5.0** (4.5.0-update-2). `world.reset()` now preserves the configured default state of rigid prim and articulation objects. GPU many-to-one articulation and rigid-body interactions now conserve momentum, articulations no longer miss collisions in the reported self-collision case, and CPU and GPU contact handling agree for mechanisms joined by D6 joints in the corrected case.

## Articulation dynamics and tensor views

### Articulation centroidal queries

**4.5.0**. PhysX adds APIs to compute an articulation’s center of mass and centroidal momentum matrix.

### Articulation reaction forces by joint name

**5.1.0** (5.1.0-update-2). The articulation view resolves joint names to indices when querying measured joint reaction forces and torques. Callers supplying joint names can rely on the view to resolve the indices.

### Drive performance envelope queries

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Experimental articulation drive-model property queries return values only for DOFs that have `PhysxDrivePerformanceEnvelopeAPI` applied. Account for that subset when matching results to joints.

### Floating-base inverse dynamics

**4.5.0**. PhysX extends inverse-dynamics support for floating-base articulations to gravity and Coriolis compensation and mass-matrix computation.

### GPU inverse-dynamics acceleration reports

**4.5.0**. Acceleration reports after GPU inverse-dynamics computations now reflect the computed acceleration in cases that previously reported zero.

### Joint friction and motor torque limits

**5.0.0**. Use `PhysxJointAxisAPI` for Stribeck-like joint friction and `PhysxDrivePerformanceEnvelopeAPI` for electric-motor torque limits that vary with speed.

### Native articulation DOF metadata

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `IArticulationDataView.getDofNames()` and `getDofTypes()` return metadata in articulation order. For Newton, Python supplies this metadata through `IPrimDataReader.setArticulationDofMetadata()`.

### Newton articulation and contact queries

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Newton articulation views support reading and setting joint friction, querying incoming joint wrenches and projected DOF forces, and computing gravity and Coriolis compensation forces on CPU and GPU. Newton rigid-contact queries now convert body-local contact points to world space correctly.

### Newton direct-actuator control

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). For imported `mujoco:actuator` prims in `CTRL_DIRECT` mode, Newton's tensor API maps `set_dof_stiffnesses()`, `set_dof_dampings()`, and `set_dof_position_targets()` to MuJoCo PD actuator parameters.

### Newton drive classes and actuator order

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). The actuator API supports Newton 1.6 drive classes and batches compatible USD-authored actuators. `ArticulationActuators.from_actuators` now preserves the supplied group order, so sort the inputs explicitly if downstream code requires DOF order.

### Newton state and tensor writes

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). `NewtonStage.state_temp` is always `None` in 6.2. Even substep counts now preserve all substeps and tensor-view writes, including during CUDA graph capture.

### Newton tensor setter inputs

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Articulation and rigid-body setters accept boolean masks, and coordinate-layout position targets work with floating-base robots.

### Newton tensor views and lifecycle

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Pass `backend="newton"` to `omni.physics.tensors.create_simulation_view()`. `Articulation` exposes link, joint, and DOF names and indices before physics initialization, in the same order used after initialization.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). After Newton rebuilds its model, rigid-body, articulation, and rigid-contact views return `False` from `check()`. Recreate an invalid view before using it again.

## Contacts, deformables, and physics debugging

### Articulation contact solve order

**5.1.0**. Enable the option to solve articulation collision contacts last to reduce gripper penetration when joint parameters are poorly tuned.

### Beta deformable schema

**5.0.0**. The beta schema replaces separate particle-cloth and deformable-body workflows with support for surface and volume deformables. Enable it in Physics preferences and restart Isaac Sim.

### Compliant mimic joints

**4.5.0**. Articulation mimic joints can use compliant constraints, which can improve stability in manipulation scenarios.

### CPU SDF colliders

**4.5.0**. Signed-distance-field triangle-mesh colliders now work with CPU simulation.

### Experimental rigid-body contact tracking

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `isaacsim.core.experimental.prims.RigidPrim` exposes `set_enabled_contact_tracking()` and `get_enabled_contact_tracking()`. Read aggregate forces with `get_net_contact_forces()` or `get_contact_force_matrix()`, and retrieve detailed contact and friction data with `get_contact_force_data()` and `get_friction_data()`.

### Legacy particle and cloth APIs

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `ParticleMaterial` lift and drag arguments and accessors are deprecated no-ops after the corresponding PhysX attributes were removed. The legacy cloth and deformable implementations in `isaacsim.core.api` and `isaacsim.core.prims` are error stubs.

### Newton contact defaults

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Newton's collision pipeline is the default when using the MuJoCo solver. Static colliders use a default `shape_gap` of `0.0`.

### OmniPVD state and error capture

**4.5.0**. OmniPVD can capture state before and after simulation, display it on a dedicated state timeline, and capture the error stream.

### Removed PhysX residual queries

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Remove `enable_residual_reporting()`, `get_solver_velocity_residual()`, and `get_solver_position_residual()` calls on `PhysicsContext`. Experimental `Articulation` drops `enable_residual_reports()` and `get_solver_residual_reports()`, and legacy `Articulation` and `SingleArticulation` drop `enable_residual_reports()`, `get_position_residuals()`, and `get_velocity_residuals()`.

### Spline-driven surface velocity

**5.0.0**. Use `PhysxSplinesSurfaceVelocityAPI` to make surface velocity follow a path authored as `UsdGeomBasisCurves`.

### Unfiltered contact reports

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `IPrimDataReader` provides `enableContactReporting()` and `getContactReport()` for capturing all contacts for prims, with result structs defined in `IPrimDataReader.h`. The provider implementation moved to `isaacsim.core.experimental.primdata`.

### Volume deformable queries

**5.1.0** (5.1.0-update-2). `isaacsim.core.experimental.prims` can compute rotations, stresses, and gradients for volume deformable bodies.

### Warp matrices from row vectors

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The deformable prim implementation uses `wp.matrix_from_rows()` to construct a matrix from row vectors under Warp 1.12. Apply the same change to custom code using the old row-vector form of `wp.mat33()`.

```python
import warp as wp

@wp.func
def deformation_gradient(row0: wp.vec3, row1: wp.vec3, row2: wp.vec3):
    return wp.matrix_from_rows(row0, row1, row2)
```

## Robot controllers, policies, and kinematics

### Ackermann steering and stop behavior

**4.5.0** (4.5.0-update-2). Use the new `OgnAckermannController` for the higher-fidelity four-wheel-drive model. The previous node is now `OgnAckermannControllerDeprecated`. Both `OgnROS1SubscribeAckermann` and `OgnROS2SubscribeAckermann` zero their command outputs when simulation stops.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). Enable `invertSteering` on the Ackermann Controller OmniGraph node, or `invert_steering` in the experimental Python controller, for rear-wheel-steered robots such as forklifts.

### Articulation Controller command validation

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). In 6.0.0 GA, `IsaacArticulationController` checks all three command arrays before applying any of them and rejects lengths that differ from an explicit joint selection. It skips `NaN` entries, so use those entries for joints that should receive no new command.

### Cortex removal

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Remove Cortex imports, sample dependencies, and menu integrations from 6.2 applications. Replace requests for the removed `RMPflowCortex` policy with a supported policy such as `RMPflow` or the UR10 `RMPflowSuction`, and sequence actions in the application.

### cuMotion controller and robot loading

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `CumotionWorldInterface` accepts a `device` argument recognized by `wp.get_device()`, and `RmpFlowController` accepts `maximum_substep_size` for integration substeps. `load_cumotion_robot()` normalizes URDF text in memory for urdfdom 4.0.1, so generated URDFs can load with required default fields filled in and the original file preserved.

### Differential controller graph shortcut

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). The Differential Controller shortcut now assigns joints and indices in left-wheel, right-wheel order. Joint index `0` is valid and `-1` is the unset index.

### Holonomic speed limits

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). `HolonomicController` now defaults to `None` for unlimited speed. Handle `None` when reading limits and use finite, non-negative limits when speed saturation is required.

### Manipulator and gripper inputs

**5.0.0** (5.0.0-update-2). Supply the end-effector prim path when creating a manipulator. The `end_effector_prim_name` argument was removed, and `ParallelGripper` supports mimic-joint claws driven through a single joint.

### Motion controller interface

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). The differential-drive, Ackermann, and holonomic controllers in `isaacsim.robot_motion.controllers` now use the `BaseController` API.

### Motion planning scenes

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The experimental motion-generation API syncs a planning scene to USD while keeping collision geometry separate and lets controllers be composed. Its cuMotion integration shares a collision-world state across collision-aware algorithms, and the property UI can edit `IsaacMotionPlanningAPI`'s `collisionEnabled`.

### Named articulation actions

**4.5.0** (4.5.0-update-2). `ArticulationActions` accepts a `joint_names` argument.

### Robot and motion-generation extension migration

**6.0.0**. Use `isaacsim.robot.experimental.wheeled_robots` and its companion nodes extension in place of `isaacsim.robot.wheeled_robots`. Migrate legacy Cortex and manipulator dependencies to their experimental framework and manipulator replacements. Migrate legacy Lula and motion-generation dependencies to the experimental motion-generation, cuMotion, and Pink extensions.

### Robot policy migration and deployment

**4.5.0** (4.5.0-update-2). Use `isaacsim.robot.policy.examples` for the policy controller and the Isaac Lab environment-config loader. Supply the articulation root separately when it differs from the robot root prim. The extension dropped the optimized Unitree quadruped controller and its standalone and ROS examples.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Exported policies support ONNX, exported actuator configurations, and observation history, with deployment examples for PhysX and Newton. Replace `PolicyController` and the articulation-owning classes in `isaacsim.robot.policy.examples` with `PolicySpec`, `RobotPolicyRunner`, and the matching bundled policy specification because the legacy classes now raise `RuntimeError` with replacement code when constructed. [Migration guide](https://docs.isaacsim.omniverse.nvidia.com/latest/migration_guides/isaac_sim_6_1/robot_policy_examples.html)

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). The robot policy examples preserve authored MuJoCo joint-limit solver references when applying Newton defaults.

### Robot Poser kinematics and IK

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `RobotPoser.apply_pose()` accepts a `PoseResult` as well as a joint-name-to-position dictionary. Pass the result directly to skip pose application automatically when `success=False`.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `isaacsim.robot.schema.KinematicChain` builds and caches chains between arbitrary start and end prims. Use `compute_fk()` for forward kinematics with intermediate joint transforms and `compute_fk_and_jacobian()` for forward kinematics and the spatial Jacobian.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** `IKSolverRegistry` supports pluggable `IKSolver` implementations and defaults to the Levenberg–Marquardt `IKSolverLM`, which clips to joint limits. `KinematicChain.teleport()` writes computed body transforms to USD, and `teleport_anchored()` keeps the specified link fixed while applying the joints.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Import Robot Poser kinematics, math, and inverse kinematics APIs from `isaacsim.robot.poser`. These APIs were removed from `isaacsim.robot.schema`.

### Surface and suction gripper control

**5.0.0** (5.0.0-update-2). `isaacsim.robot.surface_gripper` provides a tensor API through the gripper view. The robot schema now includes a surface-gripper component with a corresponding property panel.

**5.1.0** (5.1.0-update-2). Suction Gripper status uses enums. The surface-gripper extension also exposes a USD-write option for simulation and a C++ interface for batched updates.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). `OgnSurfaceGripper` version 3 adds `Open` and `Close` execution inputs alongside `Toggle`, with precedence `Close`, `Open`, then `Toggle` when inputs fire together. Attachments without an authored `isaac:forwardAxis` use `X`.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Replace the `CreateSurfaceGripper` Kit command with `create_surface_gripper()` from `isaacsim.robot.surface_gripper`.

### Task-based differential IK

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Use `isaacsim.robot_motion.pink` for task-based differential inverse kinematics and `isaacsim.robot_motion.pink.examples` for example integrations. Legacy motion-generation example dependencies under `isaacsim.robot_motion.motion_generation.tutorials` were renamed to `isaacsim.robot_motion.motion_generation.examples` and are deprecated.

### UR10 kinematic end effector

**5.0.0** (5.0.0-update-2). Use `ee_link` as the end-effector link in the UR10 robot description. The motion-generation configuration also updates its joint limits to match the USD asset.

### Virtual Gantry

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Use the Virtual Gantry schema, runtime, or UI to suspend a robot during bring-up or policy testing on PhysX or Newton.

### Warp-based UR target following

**5.1.0** (5.1.0-update-2). `isaacsim.robot.manipulators.examples` provides Warp-based UR robot functionality and an inverse-kinematics target-following task for the UR10e.

### Wheeled robot solver compatibility

> **Prerelease (`nvidia-isaac-sim-6.0.1-release-notes-6.0-part-002`):** This guidance may change before stable release.

**Early Developer Release.** The core archive ships `osqp==1.0.5`. For controllers ported from the earlier wheel examples, pass problem data by keyword to `OSQP.setup()`.

## Gain tuning and system identification

### Gain Tuner drives and physics-layer saves

**5.0.0** (5.0.0-update-2). The gain tuner can save changes directly to the physics layer and offers sequential tests plus natural-frequency and damping-ratio inputs. It selects position or velocity commands based on the gains and supports switching the joint drive between acceleration and force modes.

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). Code using numeric `JointDriveMode` values should treat `MIMIC` as `3`.

> **Prerelease (`nvidia-isaac-sim-6.0.0-release-notes-part-002`):** This guidance may change before stable release.

**Early Developer Release.** Gain Tuner reads link mass, center of mass, and inertia via `get_link_masses()`, `get_link_coms()`, and `get_link_inertias()` on experimental `Articulation`. This replaces its PhysX mass-property query dependency and lets it work with Newton.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). **Save Gains to Physics Layer** locates `physics.usda` or `_physics.usd` through the joint's prim stack and nested sublayers or the conventional `payloads/Physics/physics.usda` beside the root asset.

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). Gain Tuner can tune Newton actuators and edit advanced joint-drive parameters. When migrating natural-frequency conversions, use the `*_position_drive` function names in place of `*_revolute_position` and pass the required `is_angular` argument according to the drive's stored-gain convention.

### Gain Tuner tests and robot selection

**6.0.0 release notes** (nvidia-isaac-sim-6.0.0-release-notes-part-001). **Snap to Limits** is the default test in **Tools → Robotics → Asset Editors → Gain Tuner**, with per-joint pass, blocked, or fail results. `GainTuner` exposes a `RobotTest` registry and `get_test_result_metrics()`.

**6.0.1 release notes, including explicitly scoped 6.0.0 GA guidance** (nvidia-isaac-sim-6.0.1-release-notes-6.0-part-001). The 6.0.0 GA Gain Tuner adds a **Stress Test** with **Random Walk** and **Adversarial** modes, per-mode duration controls, and toggles for self-collisions and velocity limits.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Gain Tuner discovers joints and links through `robotJoints` and `robotLinks`, including nested robots referenced there. On PhysX and Newton, Gain Tuner can disable articulation self-collision for a test run without editing the asset.

### System identification

**6.1.0** (2026-09-nvidia-isaac-sim-release-notes). The beta System Identification tools optimize robot simulation parameters in both headless and interactive runs.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Run system identification in the Isaac Sim Python environment because the standalone pip wheel was removed. Remove uses of `runtime.CarbLogHandler` and the Carb logging installation helpers.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). System identification supports paired untuned and tuned validation replays and transactional USD and live PhysX writeback. Capability checks cover PhysX, Isaac-hosted Newton, standalone Newton MuJoCo, and differentiable Featherstone.

**6.2.0** (2026-10-nvidia-isaac-sim-release-notes). Set `simulation.newton.mujoco_substeps` for system-identification runs with stiff drives.
