# Costmaps, Localization, and Mapping

## AMCL configuration

### Repeatable AMCL particle-filter runs

Set AMCL `random_seed` to a nonnegative integer for repeatable particle-filter sampling. Negative values seed from the clock, including the default `-1`.

### AMCL initial pose after reset

By default, AMCL can reuse its last known pose on reset. Set `always_reset_initial_pose: true` to require an initial pose on reset, supplied on the `initial_pose` topic or through the `initial_pose` parameters with `set_initial_pose: true`.

```yaml
amcl:
  ros__parameters:
    always_reset_initial_pose: true
    set_initial_pose: true
    initial_pose:
      x: 1.0
      y: 2.0
      z: 0.0
      yaw: 0.0
```

### AMCL map replacement

Keep `first_map_only: false` (the default) for AMCL to accept replacement maps on `map_topic` when Map Server's `LoadMap` service is used. On distributions before Humble, the parameter is `first_map_only_`.

### AMCL motion model plugin names

From Humble onward, set `robot_model_type` to a fully qualified plugin type such as `nav2_amcl::OmniMotionModel` or the default `nav2_amcl::DifferentialMotionModel`. Galactic and earlier use the keys `omnidirectional` and `differential`.

### AMCL lifecycle bond heartbeat

AMCL publishes its lifecycle bond heartbeat on `/bond` every `0.25` s by default. Set `bond_heartbeat_period` to `0.0` or a negative value to disable it.

## Costmap geometry, startup, and visualization

### Timestamped costmap footprint updates

Set `subscribe_to_stamped_footprint: true` on the costmap to send `geometry_msgs/msg/PolygonStamped` on its `~/footprint` topic. The default `false` uses `geometry_msgs/msg/Polygon`.

### Path validation footprint geometry

A polygon set through `footprint` makes `isPathValid` check collisions with the full footprint. With no polygon configured, `robot_radius` supplies the circle for collision checking.

### Costmap startup transform deadline

`initial_transform_timeout` sets how many seconds the costmap waits for the transform from `robot_base_frame` to `global_frame` during configuration. If it is still missing at the deadline, configuration aborts. The default is `60.0` s.

### Costmap visualization height

`map_vis_z` sets the visualization height and defaults to `0.0`. A small offset such as `map_vis_z: -0.008` can reduce flicker where layers overlap in RViz.

### Inscribed obstacle value in occupancy grids

`inscribed_obstacle_cost_value` sets the `OccupancyGrid` value representing `INSCRIBED_INFLATED_OBSTACLE` during costmap conversion. It defaults to `99`.

## Layer configuration and map inputs

### Static Layer map topic

In Kilted, set `map_topic` under the Static Layer's plugin ID in the costmap YAML. The costmap node's own `map_topic` key was removed.

```yaml
global_costmap:
  global_costmap:
    ros__parameters:
      static_layer:
        plugin: nav2_costmap_2d::StaticLayer
        map_topic: my_map
```

### Costmap2DROS constructor

Update Kilted callers to `Costmap2DROS(name, parent_namespace, use_sim_time)`. The local namespace comes from `name`, and omitting the remaining arguments selects `"/"` and `false`.

### Costmap layer groups

Kilted's Plugin Container Layer groups multiple costmap plugins into a single layer. Use separate containers when different sets of layers need to combine independently before contributing to the parent costmap.

### Costmap filter placement

The costmap applies `filters` after combining the ordinary `plugins` layers. Put each filter ID in `filters` and declare its class under that ID's `plugin` parameter.

```yaml
local_costmap:
  local_costmap:
    ros__parameters:
      filters: [keepout_filter]
      keepout_filter:
        plugin: nav2_costmap_2d::KeepoutFilter
```

### Voxel layer point-cloud transport

Set `transport_type` under the point-cloud observation source ID in a `VoxelLayer`. Supported values are `raw`, `zlib`, `draco`, and `zstd`.

### Obstacle Layer point-cloud transport

Lyrical also supports `transport_type` under each `PointCloud2` observation source in an Obstacle Layer. Configure `draco`, `zlib`, or `zstd` to match a compressed source, or use the default `raw`.

### Vector Object Server

Launch `vector_object_server.launch.py` from `nav2_map_server` to rasterize polygon, chain, and circle objects into an occupancy grid that can serve as a costmap filter mask. Manage shapes at runtime with `AddShapes`, `GetShapes`, and `RemoveShapes`.

## Cost inspection and clearing

### Cost inspection in RViz and services

In Kilted, use the RViz costmap inspection tool to display the cost at a clicked cell. Use `nav2_msgs/srv/GetCosts` for programmatic queries at a footprint pose.

### Selective costmap clearing

In Lyrical, requests for `ClearEntireCostmap`, `ClearCostmapAroundRobot`, `ClearCostmapAroundPose`, and `ClearCostmapExceptRegion` accept `plugins: [obstacle_layer]` to clear specific loaded layer IDs. An empty list clears all eligible layers, and any unknown or non-clearable ID fails the whole request.

## Inflation and speed limits

### Asymmetric inflation

Lyrical's asymmetric inflation field shifts the costmap's low-cost corridor according to the global path, allowing a keep-right or keep-left bias.

### Custom inscribed radius

Lyrical's Inflation Layer accepts `custom_inscribed_radius` for controllers designed around a custom cost distribution. The default `-1.0` uses the footprint-derived radius, and `0.0` starts the cost decay immediately outside lethal cells. Keep the footprint-derived setting for global planners and footprint-dependent configurations.

### SpeedFilter path lookahead

Set `enable_path_lookahead: true` on the Lyrical SpeedFilter to apply the strictest speed limit inside a velocity-dependent window along the path. By default, the filter applies the limit at the robot's current pose.
