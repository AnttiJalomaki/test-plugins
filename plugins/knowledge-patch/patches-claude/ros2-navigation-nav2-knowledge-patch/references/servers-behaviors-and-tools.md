# Servers, behaviors, and tools

## Route Server installation, tracking, and smoothing

### Route Server installation on Jazzy

Starting with 1.3.10, installing the `navigation2` metapackage on ROS 2 Jazzy also installs the Route Server.

### Route Server binary builds on Humble

Nav2 1.1.20 fixes binary builds of Route Server on ROS 2 Humble.

### Route tracking and event operations

The Kilted migration adds graph routing through `nav2_route`. Use route tracking when clients need progress feedback or when entering or leaving a node or edge should trigger an operation such as changing the speed limit.

### Route corner smoothing

Set `smooth_corners: true` on the Lyrical Route Server and use `smoothing_radius` to size the tangent circular arc between adjacent edges. The server skips arcs for nearly straight transitions and where the arc would extend beyond either edge.

## Behavior Server and assisted teleoperation

### Behavior Server collision inputs

The Behavior Server takes separate raw costmap and footprint topics for local and global collision checks. The server-level `simulate_ahead_time` controls the collision lookahead for Spin, BackUp, and DriveOnHeading.

```yaml
behavior_server:
  ros__parameters:
    local_costmap_topic: local_costmap/costmap_raw
    local_footprint_topic: local_costmap/published_footprint
    global_costmap_topic: global_costmap/costmap_raw
    global_footprint_topic: global_costmap/published_footprint
    simulate_ahead_time: 2.0
```

### BackUp and DriveOnHeading speed limits

Set the acceleration and deceleration limits in m/s² under the corresponding behavior ID. BackUp applies these limits to the magnitude of reverse speed, so acceleration is positive, deceleration is negative, and the deadband `minimum_speed` is positive in m/s. DriveOnHeading uses the same sign convention.

```yaml
behavior_server:
  ros__parameters:
    backup:
      acceleration_limit: 2.5
      deceleration_limit: -2.5
      minimum_speed: 0.10
    drive_on_heading:
      acceleration_limit: 2.5
      deceleration_limit: -2.5
      minimum_speed: 0.10
```

### AssistedTeleop input and collision projection

Extend the server's default plugin list to expose the `assisted_teleop` action. Set the teleop input topic and collision projection parameters at server scope, with the projection horizon and step in seconds.

```yaml
behavior_server:
  ros__parameters:
    behavior_plugins: [spin, backup, drive_on_heading, wait, assisted_teleop]
    spin:
      plugin: nav2_behaviors::Spin
    backup:
      plugin: nav2_behaviors::BackUp
    drive_on_heading:
      plugin: nav2_behaviors::DriveOnHeading
    wait:
      plugin: nav2_behaviors::Wait
    assisted_teleop:
      plugin: nav2_behaviors::AssistedTeleop
    cmd_vel_teleop: cmd_vel_teleop
    projection_time: 1.0
    simulation_time_step: 0.1
```

### Recovery action collision option

In Kilted, the `Spin`, `BackUp`, and `DriveOnHeading` action goals each accept `disable_collision_checks` (default `false`). This is set per action request.

## Docking

### Non-charging docks and reverse approaches

Kilted adds `SimpleNonChargingDock` for installations such as pallets and conveyors. Replace the server's `dock_backwards` boolean with each plugin's `dock_direction: backward` or `forward` (default), and set `reverse_to_dock: true` on a simple dock plugin to detect the dock while facing forward at staging, then turn and reverse using the initial detection for dead reckoning.

### Dock external detection rotation order

Lyrical's simple dock plugins apply external-detection offsets in X, Y, Z rotation order using `setRPY()`. Recalibrate offsets that combine nonzero yaw with nonzero roll or pitch, since older releases applied Z, X, Y rotation order.

### Dock detector lifecycle hooks

Lyrical custom `ChargingDock` and `NonChargingDock` plugins must implement `startDetectionProcess` and `stopDetectionProcess`, returning `true` if no detector work is needed. The simple plugins expose `detector_service_name`, `detector_service_timeout`, and `subscribe_toggle` to limit detection to the perception phase.

## Vector objects and dynamic following

### Vector Object Server

Launch `vector_object_server.launch.py` from `nav2_map_server` to rasterize polygon, chain, and circle objects into an occupancy grid that can serve as a costmap filter mask. Manage shapes at runtime with `AddShapes`, `GetShapes`, and `RemoveShapes`.

### Dynamic object following

Lyrical's `opennav_following` package provides a Following Server that maintains a target distance from either a detection supplied by topic or a tracked reference frame.

## Simulation, tests, and RViz goals

### Loopback simulation and simulated time

Kilted's `nav2_loopback_sim` computes odometry directly from commanded velocity for tests that need a frictionless robot. In Lyrical, launch just `loopback_simulator`, which now publishes the clock itself. Set the dynamically reconfigurable `speed_factor` to change the simulated clock rate (default `1.0`), and use `publish_scan`, `odom_publish_dur`, and `scan_noise_std` to configure the simulated outputs.

### Isolated tests with Zenoh

Build Lyrical Nav2 with `colcon build --cmake-args -DUSE_ISOLATED_TESTS=ON` to run tests under `rmw_zenoh_cpp` without starting a separate Zenoh router.

### RViz navigation goals

The Lyrical Nav2 panel accepts exact X, Y, yaw, and frame values and can select a custom BT XML for `NavigateToPose` or `NavigateThroughPoses`. In multiple-goal mode, build and edit the pose list from clicks, manual input, or YAML before executing `NavigateThroughPoses` or Waypoint Following.
