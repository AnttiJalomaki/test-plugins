# Planning and Control

## Controller path handling and goal checking

### Controller Server path handler

In Lyrical, configure pruning and optional inversion or rotation handling on the Controller Server's path handler. For custom plugins, add the transformed and pruned `const nav_msgs::msg::Path &` argument to `GoalChecker::isGoalReached()`, replace `Controller::setPlan()` with `newPathReceived(const nav_msgs::msg::Path & raw_global_path)`, and add the processed path and final `const geometry_msgs::msg::PoseStamped & global_goal` to `computeVelocityCommands()`.

```yaml
controller_server:
  ros__parameters:
    PathHandler:
      plugin: nav2_controller::FeasiblePathHandler
      prune_distance: 2.0
      enforce_path_inversion: true
      enforce_path_rotation: false
```

Remove `transform_tolerance` from DWB, RPP, Graceful, and MPPI plugin configs. Remove `max_robot_pose_search_dist` from RPP, Graceful, and MPPI. DWB also drops `prune_plan`, `shorten_transformed_plan`, `prune_distance`, `forward_prune_distance`, `publish_global_plan`, and `publish_transformed_plan`, and adds `path_length_tolerance`. Move MPPI's `prune_distance`, `enforce_path_inversion`, `inversion_xy_tolerance`, and `inversion_yaw_tolerance` out of the controller plugin and into the handler.

### FollowPath plugin selection

Register handler IDs with `path_handler_plugins: [PathHandler]` on `controller_server`, using the same ID as the handler's parameter block. To select a loaded path handler or goal checker, set `path_handler_id` or `goal_checker_id` in the `FollowPath` action goal to the registered ID.

### Checker list migration

Humble and older use the scalar `progress_checker_plugin`, and Galactic and older use the scalar `goal_checker_plugin`. In later releases, list the IDs under `progress_checker_plugins` and `goal_checker_plugins`, respectively, and declare each checker class under its ID.

```yaml
controller_server:
  ros__parameters:
    progress_checker_plugins: [progress_checker]
    goal_checker_plugins: [goal_checker]
    progress_checker:
      plugin: nav2_controller::SimpleProgressChecker
    goal_checker:
      plugin: nav2_controller::SimpleGoalChecker
```

### Position-only goal checking and RPP statefulness

Kilted's `PositionGoalChecker` can accept a goal based on position alone. Setting the Regulated Pure Pursuit controller's `stateful: true` in Kilted latches XY convergence so it can finish aligning yaw. In Lyrical, set `stateful` on the goal checker instead, where the new `isGoalXYReached` API shares the behavior across RPP, Graceful, and Rotation Shim.

### Axis and adaptive goal checking

`AxisGoalChecker` uses the last path segment to apply independent `along_path_tolerance` and `cross_track_tolerance` (both `0.25` m by default). `path_length_tolerance` limits the remaining path length (default `1.0` m), and `is_overshoot_valid: true` allows arbitrary overshoot along the path within the cross-track tolerance.

### Adaptive tolerance goal checking

Lyrical's adaptive checker accepts immediately within its fine tolerance. Within its coarse tolerance, it also accepts after enough cycles with low linear and angular velocity or no distance improvement, or when the robot crosses the finish line through the goal.

### Symmetric goal yaw

Lyrical adds symmetric yaw tolerance for goal checking and navigation so a robot with equivalent forward and reverse orientations can accept a heading 180 degrees from the requested one.

## Server timing and execution

### Costmap update deadlines

Set `costmap_update_timeout` to bound the wait for a current costmap before computing a path or a velocity command. It defaults to `1.0` s on `planner_server` for the global costmap and `0.3` s on `controller_server` for the local costmap.

### Controller thread priority

Set `use_realtime_priority: true` on `controller_server` to run its control thread at priority `90`. Grant the account running the server permission in `/etc/security/limits.conf` by substituting its username for `robot`.

```text
robot soft rtprio 99
robot hard rtprio 99
```

### FollowPath failure tolerance

Set `failure_tolerance` on `controller_server` to the number of seconds a controller plugin may fail to compute a velocity command before `FollowPath` aborts. The default `0.0` aborts on the first such failure, and `-1.0` allows indefinite retries.

### Controller odometry buffer

Set `odom_duration` on `controller_server` to control how many seconds of odometry it buffers to estimate robot speed. The default is `0.3` s.

### Closest-point search window

The Controller Server's `search_window` limits the search for the closest point to a distance measured along the path. It defaults to `2.0` m.

### Controller Server frequency at runtime

In Kilted, configure the Controller Server's loop frequency before running the server. It can no longer be changed through a dynamic parameter update.

### Controller Server velocity on goal exit

Kilted's Controller Server defaults to `publish_zero_velocity: true`. Set it to `false` to suppress the zero-velocity command on goal exit.

## Global planning and motion primitives

### Navfn plugin class names

In Iron and earlier, set the Navfn plugin class to `nav2_navfn_planner/NavfnPlanner`. In newer releases, use `::` as shown below.

```yaml
planner_server:
  ros__parameters:
    planner_plugins: [GridBased]
    GridBased:
      plugin: nav2_navfn_planner::NavfnPlanner
```

### Planner plugin viapoints

In Lyrical, custom `BaseGlobalPlanner` implementations must add the new `std::vector<geometry_msgs::msg::PoseStamped>` viapoints argument to `createPath()` for `ComputePathToPose`. `ComputePathThroughPoses` still connects plans for consecutive poses end to end.

### Partial multi-pose planning

Set the dynamic Planner Server parameter `allow_partial_planning: true` in Lyrical to accept a path that stops at the last reachable input pose. Read `last_reached_index` in the `ComputePathThroughPoses` result to identify that pose.

### Smac State Lattice control sets

Smac State Lattice supports differential, omnidirectional, and Ackermann motion through control sets. Use a set of motion primitives that matches the base's kinematics.

### Smac goal heading search

In Kilted, Smac Hybrid and State Lattice can search alternative goal orientations in one planning request via `goal_heading_mode`, including a bidirectional search or a search across all approach headings. State Lattice also exposes `coarse_search_resolution` for the heading search.

### SMAC planner switching

Lyrical allows multiple Smac planner instances to coexist, so load different Smac plugins together when selecting a planner at runtime.

### Smac State Lattice omnidirectional expansion

Use a primitives file with `motion_model: "omni"` in its metadata. Lyrical detects it automatically, uses holonomic analytic expansion and smoothing, and disables `allow_reverse_expansion`.

## Controller selection and tuning

### DWB for curvature-constrained bases

DWB can support Ackermann and legged bases with a trajectory generator plugin that enforces their minimum turning radius when producing candidates for the critics.

### DWB trajectory velocity limits

Set `limit_vel_cmd_in_traj: true` on a Kilted DWB controller to limit the velocity used in trajectory generation based on the robot's current velocity. It defaults to `false`.

### Dynamic Window Pure Pursuit and RPP speed limit

Lyrical RPP can use Dynamic Window Pure Pursuit to apply velocity and acceleration constraints when computing commands. Rename `desired_linear_vel` to `max_linear_vel` (default `0.5` m/s) and align the velocity smoother's `max_velocity`, `min_velocity`, `max_accel`, and `max_decel` with the controller limits.

### RPP collision lookahead at low speeds and near goals

With velocity-scaled lookahead in Lyrical, collision checking can extend to `min_distance_to_obstacle` even when the lookahead point is closer, up to `max_lookahead_dist`. Set `allow_obstacle_checking_beyond_goal: true` to check past the goal as well, with `use_velocity_scaled_lookahead_dist: true` and a positive `min_distance_to_obstacle`.

### Graceful Controller target selection

In Kilted, replace `motion_target_dist` with `min_lookahead` and `max_lookahead` for iterative target selection. Migrate `final_rotation` to `prefer_final_rotation`, and use `v_angular_min_in_place` for an in-place turn speed floor.

### Rotation Shim heading and velocity estimation

In Kilted, `angular_dist_threshold` triggers rotation, `angular_disengage_threshold` sets the handoff threshold, and `max_angular_accel` controls deceleration toward the target heading. Set `closed_loop: false` to estimate velocity from the previous command instead of odometry, and `use_path_orientations: true` to read headings directly from feasible path poses.

### Rotation Shim primary controller configuration

In Lyrical, make `primary_controller` a map containing the underlying controller's `plugin` and its parameters.

```yaml
FollowPath:
  plugin: nav2_rotation_shim_controller::RotationShimController
  primary_controller:
    plugin: nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController
    max_linear_vel: 1.0
```

### Vector Pursuit Controller

Vector Pursuit is an external controller plugin for high-speed tracking and sharp turns on differential, Ackermann, and legged bases. [Vector Pursuit Controller](https://github.com/blackcoffeerobotics/vector_pursuit_controller)

## MPPI configuration and trajectory inspection

### MPPI motion-model configuration

Lyrical replaces MPPI's built-in `DiffDrive`, `Omni`, and `Ackermann` names with a plugin ID and a nested plugin declaration. Declare the class even when using the default ID `diff_drive`. The other built-in classes are `mppi::OmniMotionModel` and `mppi::AckermannMotionModel`.

```yaml
MPPIController:
  plugin: nav2_mppi_controller::MPPIController
  motion_model: diff_drive
  diff_drive:
    plugin: mppi::DiffDriveMotionModel
```

### MPPI trajectory validation plugin

Lyrical validates the winning MPPI trajectory through an `OptimalTrajectoryValidator` plugin before execution. The default `DefaultOptimalTrajectoryValidator` checks for collisions.

### MPPI near-collision penalty

Kilted's MPPI cost critic applies the critical cost above `near_collision_cost` even for cells that do not constitute a collision. The threshold defaults to `253`.

### MPPI optimal trajectory output

Set `publish_optimal_trajectory: true` in Kilted to publish the chosen MPPI trajectory as `nav2_msgs/msg/Trajectory`, including velocities and timestamps for its points.

### MPPI open loop and actuator delays

Set `open_loop: true` in Lyrical to initialize MPPI velocity from the last command, and set `model_delay_vx`, `model_delay_vy` (holonomic only), or `model_delay_wz` to an axis's command delay in seconds. Each delay defaults to `0.0` and replays command history for the first `round(delay / model_dt)` steps on that axis when enabled.

### MPPI per-critic visualization

In Lyrical, `visualize: true` automatically publishes `~/critics_stats`, replacing `publish_critics_stats`. Set `critic_index_to_visualize` to `0` for total trajectory cost or `1..N` for the corresponding critic's cost.

## Path smoothing

### Savitzky-Golay smoother settings

Lyrical makes the Savitzky-Golay window width and polynomial order configurable as `window_size` (default `7`) and `poly_order` (default `3`).

### Constrained Smoother weight retuning

Retune Constrained Smoother weights in Lyrical. The objective now uses each weight times the squared cost, replacing the squared weight times the fourth power of the cost.
