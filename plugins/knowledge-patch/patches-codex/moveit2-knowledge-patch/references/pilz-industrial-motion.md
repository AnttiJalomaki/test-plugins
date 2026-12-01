# Pilz Industrial Motion

## Pipeline setup and limits

### Pilz pipeline and Cartesian limits

Before starting `move_group`, set the pipeline's `planning_plugins` list and load the limits from `pilz_cartesian_limits.yaml` under `<robot_description_parameter>_planning.cartesian_limits`. Pilz derives rotational acceleration as `max_trans_acc / max_trans_vel * max_rot_vel` and uses `max_trans_dec` in the same formula for rotational deceleration.

```yaml
# ROS parameters for move_group with the URDF in robot_description
pilz_industrial_motion_planner:
  planning_plugins: [pilz_industrial_motion_planner/CommandPlanner]
robot_description_planning:
  cartesian_limits:
    max_trans_vel: 1.0
    max_trans_acc: 2.25
    max_trans_dec: -5.0
    max_rot_vel: 1.57
```

### Pilz joint-limit aggregation

Pilz uses the strictest combination of joint limits as common limits for all joints. Node parameters must be at least as strict as the URDF, and `joint_limits.yaml` supplies acceleration limits and supports `has_deceleration: true` with a negative `max_deceleration`.

## Motion requests and circular paths

### Pilz request scaling and start states

Select `PTP`, `LIN`, or `CIRC` with `MotionPlanRequest.planner_id` and supply either a joint goal or a Cartesian goal. The request's velocity and acceleration scaling factors apply to joint limits for `PTP` and to Cartesian limits for `LIN` and `CIRC`, which require zero start velocity and may need lower scaling factors when the resulting joint trajectory exceeds joint limits.

### Pilz circular-path constraints

For `CIRC`, name the path constraint `center` to select the shorter arc, which must be less than a half-circle. Use `interim` to require passage through the supplied point on an arc shorter than a full circle.

```cpp
// req has its CIRC goal set, and via_point is expressed in planning_frame.
req.path_constraints.name = "interim";
auto& via = req.path_constraints.position_constraints.emplace_back();
via.header.frame_id = planning_frame;
via.link_name = tool_link;
auto& pose = via.constraint_region.primitive_poses.emplace_back();
pose.position = via_point;
pose.orientation.w = 1.0;
```

## Sequences, blending, and execution

### Pilz motion sequence and blending

A `MotionSequenceRequest` holds ordered `MotionSequenceItem` entries, each with a motion request in `req` and a `blend_radius` in meters. A positive radius lets the tool start transitioning to the next goal before reaching the current one, and adjacent radii must sum to less than the distance between their goals.

Reserve an explicit start state for the first goal and let later segments chain from their preceding goals. A sequence can include several planning groups, and execution starts only after all items plan successfully.

### Pilz sequence service and action

Load the sequence capabilities through `move_group`'s space-separated `capabilities` parameter. The `moveit_msgs/srv/GetMotionSequence` service at `/plan_sequence_path` accepts the sequence in `request.items` and returns `response.planned_trajectories` for plan-only use.

```yaml
capabilities: >-
  pilz_industrial_motion_planner/MoveGroupSequenceAction
  pilz_industrial_motion_planner/MoveGroupSequenceService
```

The `moveit_msgs/action/MoveGroupSequence` action at `/sequence_move_group` takes the sequence in the goal's `request` and executes the planned path by default, even when the robot already satisfies the goal. Set `planning_options.plan_only = true` to return the plan without execution.
