# Core Planning and Pipelines

## Build configuration and dependencies

### Exported CMake targets (2.15.0)

MoveIt packages switched from `ament_target_dependencies` to exported CMake targets. Downstream packages should link the namespaced target, for example when linking an existing target against `moveit_ros_planning`.

```cmake
find_package(moveit_ros_planning REQUIRED)
target_link_libraries(my_target PRIVATE moveit_ros_planning::moveit_ros_planning)
```

### OSQP versions for AccelerationLimitedPlugin (2.15.0)

For `AccelerationLimitedPlugin`, `moveit_core` uses OSQP 1.0 from the MoveIt `osqp_vendor` fork on Lyrical and Rolling and apt-packaged OSQP 0.6.x on Humble, Jazzy, and Kilted. The `MOVEIT_OSQP_V1` compile guard selects the revised 1.0 C API.

### Package-share paths on Rolling (2.15.0)

`moveit_core` and `moveit_ros_planning` migrated their Rolling package-share lookups to the `std::filesystem::path` form of `ament_index_cpp::get_package_share`.

### OctoMap version range (2.15.0)

The Resolute build update removes the explicit OctoMap version range from `moveit_core`'s dependency configuration.

### Boost.System build dependency (2.15.0)

The CMake configuration for `moveit_core`, `moveit_ros_move_group`, `moveit_ros_planning`, and `moveit_ros_planning_interface` drops its Boost.System dependency.

### Boost.Filesystem build dependency (2026-11-moveit-2-release-notes)

`moveit_core` 2.15.3 drops its unused Boost.Filesystem dependency from the build.

## Distribution support and source builds

### Jazzy distribution support (jazzy-release)

MoveIt 2.10 became the recommended MoveIt LTS with ROS 2 Jazzy and was also released for Rolling Ridley. Jazzy supported Linux source builds and Debian binaries on Ubuntu 24.04 (Noble), with binary availability announced for the upcoming Jazzy sync.

### Source-build branch transition (jazzy-release)

At release, Jazzy source builds tracked `main` while a stable Jazzy branch was planned. Humble and Iron users could build from their respective stable branches as support for those distributions on `main` was phased out.

## Planning pipelines and request adapters

### Parallel planning pipelines (jazzy-release)

Jazzy supports running multiple planning pipelines in parallel to produce candidate plans for the same planning problem.

### Planning request and response adapters (jazzy-release)

Jazzy's planning pipeline API separates request adapters that preprocess planning inputs from response adapters that postprocess planning results.

### Default workspace bounds

`ValidateWorkspaceBounds` fills in a 10 m cube when a planning request omits the workspace bounds.

### Object subframes in goal constraints

With `ResolveConstraintFrames` in the request adapter chain, a goal constraint can use an object subframe such as `cup/handle`. The adapter resolves the constraint into the corresponding object or robot frame.

## Python planning and scene access

### `moveit_py` request profiles

`planning_pipelines.pipeline_names` lists the configured pipeline instances to load. Top-level `plan_request_params` supplies the defaults for `plan()`, and each named profile uses `<profile>.plan_request_params` to select a pipeline and its request settings independently of the profile name.

```yaml
planning_pipelines:
  pipeline_names: [ompl, chomp]

plan_request_params:
  planning_pipeline: ompl
  planning_attempts: 1
  max_velocity_scaling_factor: 1.0
  max_acceleration_scaling_factor: 1.0

ompl_rrtc:
  plan_request_params:
    planning_pipeline: ompl
    planner_id: RRTConnectkConfigDefault
    planning_time: 0.5

chomp:
  plan_request_params:
    planning_pipeline: chomp
    planning_time: 1.5
```

With a configured `MoveItPy` instance and a planning component that has a start state and goal, pass profile names to `MultiPipelinePlanRequestParameters`. For an explicit single request, pass its parameters through `single_plan_parameters`.

```python
params = MultiPipelinePlanRequestParameters(robot, ["ompl_rrtc", "chomp"])
result = arm.plan(multi_plan_parameters=params)
```

### Joint constraints as a Python goal

Build the goal constraints from a `RobotState` with the target joint positions and the matching joint model group. Pass the resulting constraints message in the `motion_plan_constraints` list.

```python
group = robot.get_robot_model().get_joint_model_group("panda_arm")
goal = construct_joint_constraint(robot_state=goal_state, joint_model_group=group)
arm.set_goal_state(motion_plan_constraints=[goal])
```

### Python planning scene monitor parameters

Set the monitor's topics and initial-state wait in the `moveit_py` node's `planning_scene_monitor_options` mapping. The scene and attachment topics use the keys `publish_planning_scene_topic`, `monitored_planning_scene_topic`, and `attached_collision_object_topic`.

```yaml
planning_scene_monitor_options:
  joint_state_topic: /joint_states
  wait_for_initial_state_timeout: 10.0
```

### Python planning scene updates and collision checks

Use the monitor's `read_write()` context to apply a populated `CollisionObject` and update the scene's current state. To remove an object, apply a message with its ID and the `CollisionObject.REMOVE` operation, or clear all objects with `scene.remove_all_collision_objects()`.

```python
monitor = robot.get_planning_scene_monitor()
with monitor.read_write() as scene:
    collision_object.operation = CollisionObject.ADD
    scene.apply_collision_object(collision_object)
    scene.current_state.update()
```

For collision queries, update the candidate state's transforms after changing its joints or solving IK, then acquire a `read_only()` context.

```python
candidate_state.update()
with monitor.read_only() as scene:
    colliding = scene.is_state_colliding(
        robot_state=candidate_state, joint_model_group_name="panda_arm"
    )
```

## Trajectory execution and loop timing

### Multi-DOF trajectory execution (jazzy-release)

MoveIt 2.10 on Jazzy supports executing trajectories for joints with multiple degrees of freedom.

### Multi-DOF trajectory derivatives (2.15.0)

`moveit_core` now populates `velocities` and `accelerations` in multi-DOF joint trajectory points, alongside the transforms in `multi_dof_joint_trajectory.points`.

### Steady-clock loop rates (2.15.0)

Rate-controlled loops that switched to `rclcpp::WallRate` in `moveit_core`, `moveit_ros_move_group`, and `moveit_ros_planning` now pace their work using a steady clock.
