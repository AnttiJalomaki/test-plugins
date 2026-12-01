# Migration and Integration

## Distribution context

### Initial ROS 2 Lyrical release

Nav2 1.5.0 is the first release for ROS 2 Lyrical.

### Nav2 distribution support

The July 2026 overview lists Jazzy and Kilted under active support and Humble under maintenance. Rolling is the development distribution, and Iron and Galactic are end of life.

## Launch, simulation, and operator interfaces

### Namespaced bringup

Remove `use_namespace` from Kilted bringup calls and pass `namespace` directly (default `/`). Use relative topic names in the shared Nav2 and RViz configs for per-robot topics, such as a local costmap source's `topic: scan` resolving to `/tb4/scan` under `namespace:=tb4`.

### Loopback simulation and simulated time

Kilted's `nav2_loopback_sim` computes odometry directly from commanded velocity for tests that need a frictionless robot. In Lyrical, launch just `loopback_simulator`, which now publishes the clock itself. Set the dynamically reconfigurable `speed_factor` to change the simulated clock rate (default `1.0`), and use `publish_scan`, `odom_publish_dur`, and `scan_noise_std` to configure the simulated outputs.

### TurtleBot 3 cloned bringup argument

Kilted's `cloned_multi_tb3_simulation_launch.py` now accepts `robots` through an enclosing Python launch file's `launch_arguments`, for example `{"robots": "{name: 'robot1', pose: {x: 0.5, y: 0.5, yaw: 1.5707}}"}.items()` on `IncludeLaunchDescription`.

### RViz navigation goals

The Lyrical Nav2 panel accepts exact X, Y, yaw, and frame values and can select a custom BT XML for `NavigateToPose` or `NavigateThroughPoses`. In multiple-goal mode, build and edit the pose list from clicks, manual input, or YAML before executing `NavigateThroughPoses` or Waypoint Following.

## Lifecycle nodes and ROS interfaces

### Lifecycle node and ROS interfaces in Lyrical

Depend on `nav2_ros_common` and change custom Nav2 plugins and servers to `nav2::LifecycleNode`. Create interfaces through its factories to get publisher and subscription QoS overrides via `allow_parameter_qos_overrides` and service and action introspection via `introspection_mode`. The subscription call takes the callback before optional QoS, and topics default to reliable, volatile QoS with depth 10.

```cpp
auto client = node->create_client<SrvT>(service_name, false);
auto subscription = node->create_subscription<MsgT>(
  topic_name, callback, nav2::qos::SensorDataQoS());
```

For service clients, the boolean controls the internal executor and `async_call()` replaces `async_send_request()`. Service callbacks now take an `rmw_request_id_t` header before the request and response. Use `node->create_action_client<ActionT>(action_name, callback_group)` and drop the explicit node argument when migrating to `node->create_action_server<ActionT>()`.

### Action result timeout removal

Remove `action_server_result_timeout` from Nav2 action-server configurations when migrating to Lyrical.

### Lifecycle bond heartbeat default

Lyrical raises `bond_heartbeat_period` from `0.1` to `0.25` seconds for Nav2 lifecycle nodes, including the lifecycle manager. Update explicit overrides in both places when adopting the new period.

### Intra-process communication

Pass `use_intra_process_comms: true` when launching Lyrical Nav2 nodes to enable intra-process communication. The option defaults to disabled.

### Service introspection in Kilted

Set `service_introspection_mode` to `metadata` or `contents` to inspect Nav2 services. It defaults to `disabled`.

## Test integration

### Isolated tests with Zenoh

Build Lyrical Nav2 with `colcon build --cmake-args -DUSE_ISOLATED_TESTS=ON` to run tests under `rmw_zenoh_cpp` without starting a separate Zenoh router.
