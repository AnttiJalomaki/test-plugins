# Migrations and interfaces

## Distribution context

### Nav2 distribution support

The July 2026 overview lists Jazzy and Kilted under active support and Humble under maintenance. Rolling is the development distribution, and Iron and Galactic are end of life.

### Initial ROS 2 Lyrical release

Nav2 1.5.0 is the first release for ROS 2 Lyrical.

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

### Service introspection in Kilted

Set `service_introspection_mode` to `metadata` or `contents` to inspect Nav2 services. It defaults to `disabled`.

### Intra-process communication

Pass `use_intra_process_comms: true` when launching Lyrical Nav2 nodes to enable intra-process communication. The option defaults to disabled.

## Custom costmap and planner interfaces

### Costmap2DROS constructor

Update Kilted callers to `Costmap2DROS(name, parent_namespace, use_sim_time)`. The local namespace comes from `name`, and omitting the remaining arguments selects `"/"` and `false`.

### Planner plugin viapoints

In Lyrical, custom `BaseGlobalPlanner` implementations must add the new `std::vector<geometry_msgs::msg::PoseStamped>` viapoints argument to `createPath()` for `ComputePathToPose`. `ComputePathThroughPoses` still connects plans for consecutive poses end to end.

## Namespaced bringup

### Namespaced bringup

Remove `use_namespace` from Kilted bringup calls and pass `namespace` directly (default `/`). Use relative topic names in the shared Nav2 and RViz configs for per-robot topics, such as a local costmap source's `topic: scan` resolving to `/tb4/scan` under `namespace:=tb4`.

### TurtleBot 3 cloned bringup argument

Kilted's `cloned_multi_tb3_simulation_launch.py` now accepts `robots` through an enclosing Python launch file's `launch_arguments`, for example `{"robots": "{name: 'robot1', pose: {x: 0.5, y: 0.5, yaw: 1.5707}}"}.items()` on `IncludeLaunchDescription`.
