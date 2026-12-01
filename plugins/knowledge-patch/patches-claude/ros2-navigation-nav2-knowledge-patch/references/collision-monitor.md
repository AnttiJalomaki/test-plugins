# Collision Monitor

## Command wiring and runtime controls

### Velocity command wiring

Collision Monitor reads desired velocity from `cmd_vel_in_topic`, which defaults to `cmd_vel_smoothed` from Jazzy onward and `cmd_vel_raw` before Jazzy, and publishes filtered commands on `cmd_vel_out_topic` (default `cmd_vel`). Match the message type across the command chain with `enable_stamped_cmd_vel`, which defaults to `true` (`TwistStamped`) from Kilted onward and `false` (`Twist`) in Jazzy and older releases.

From Kilted, update the base driver and simulator for `geometry_msgs/msg/TwistStamped` on the existing velocity-command topics. To retain `Twist`, set `enable_stamped_cmd_vel: false` on every participating Nav2 publisher and subscriber.

### Source freshness and stopping

`source_timeout` stops the robot if an enabled source goes stale for 2.0 s by default. Override it under a source ID or set it to `0.0` to skip freshness checks at that scope. `stop_pub_timeout` governs how long zero-velocity commands continue to publish after stopping and defaults to 1.0 s.

### Runtime controls and action state

Node-level `enabled` sets the startup state and defaults to `true`. Use the `/toggle` service or the `ToggleCollisionMonitor` BT action to change it at runtime, and set `<zone>.enabled` or `<source>.enabled` dynamically to control individual zones or sources. Set `state_topic` to publish the active zone name and action type. An empty value disables the publisher.

### Motion compensation for observations

`base_shift_correction` defaults to `true` and compensates for base motion between the latest source measurement and command processing. The correction uses odometry, so keep odometry updates frequent when the base moves appreciably between sensor readings.

## Zone thresholds and geometry

### Zone trigger and release thresholds

`min_points` is an inclusive threshold and defaults to `4`. When migrating a Humble configuration that uses `max_points`, set `min_points` to the old value plus one. Set `trigger_consecutive_points` and `release_consecutive_points` to require consecutive processing cycles at or above the threshold and below the threshold, respectively. Both default to one cycle.

### Subscribed zone geometry

For `stop`, `slowdown`, or `limit`, set `polygon_sub_topic` to supply polygon vertices or a circle radius dynamically. For a polygon with `action_type: approach`, use `footprint_topic` (default `local_costmap/published_footprint`). Static `points` or `radius` take precedence when set. Enable `polygon_subscribe_transient_local` for transient-local durability on either subscription.

### Velocity-dependent polygons

Set `type: velocity_polygon` and list the sub-polygons in match order under `velocity_polygons`. The first match wins, so put a sub-polygon covering the full command range last as a fallback. With `holonomic: false`, the linear bounds match signed x velocity. With `holonomic: true`, they match nonnegative planar speed and `direction_start_angle` and `direction_end_angle` constrain movement direction in radians (default `-π` to `π`). The `theta_min` and `theta_max` bounds match angular velocity in both modes.

```yaml
collision_monitor:
  ros__parameters:
    observation_sources: [scan]
    scan:
      type: scan
      topic: scan
    polygons: [VelocityStop]
    VelocityStop:
      type: velocity_polygon
      action_type: stop
      holonomic: false
      velocity_polygons: [forward, fallback]
      forward:
        points: "[[0.8, 0.3], [0.8, -0.3], [-0.3, -0.3], [-0.3, 0.3]]"
        linear_min: 0.1
        linear_max: 1.0
        theta_min: -1.0
        theta_max: 1.0
      fallback:
        points: "[[0.3, 0.3], [0.3, -0.3], [-0.3, -0.3], [-0.3, 0.3]]"
        linear_min: -1.0
        linear_max: 1.0
        theta_min: -1.0
        theta_max: 1.0
```

## Observation sources

### Point-cloud filtering and transport

For a `pointcloud` source, `min_range` rejects points by Euclidean distance from the sensor origin and defaults to `0.0` m. The `min_height` and `max_height` bounds default to `0.05` and `0.5` m. Set `use_global_height: true` for clouds carrying a ground-relative `height` field, which is used as supplied for those checks. Set per-source `transport_type` to `raw` (default), `draco`, `zlib`, or `zstd`.

### Range and polygon source sampling

A `range` source generates obstacle points along the field-of-view arc at `obstacles_angle` increments in radians (default one degree), with both endpoints always included. A `polygon` source uses `sampling_distance` (default `0.1` m) to set the spacing between sampled obstacle points.

### Costmap obstacle sources

Add a `type: costmap` entry under an ID listed in `observation_sources` and subscribe to a topic carrying `nav2_msgs/msg/Costmap`. `cost_threshold` defaults to `253`, including inscribed and lethal cells. Set it to `254` to keep only lethal cells among known costs. Unknown cells (cost `255`) are controlled separately by `treat_unknown_as_obstacle`, which defaults to `true`.

## Collision Detector

### Collision Detector costmap and debounce options

In Lyrical, Collision Detector also accepts `nav2_msgs/msg/Costmap` observations via its costmap source. Its polygons support `trigger_consecutive_points` and `release_consecutive_points`, both defaulting to one processing cycle.
