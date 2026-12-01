# Behavior trees and navigation

## Navigator parameters and tree loading

### BT Navigator error prefixes in Kilted

Replace `error_code_names` with `error_code_name_prefixes` in `bt_navigator` parameters, since the old key causes a startup exception. For each configured prefix, bind the action node's `error_code_id` and `error_msg` outputs to the matching `<prefix>_error_code` and `<prefix>_error_msg` blackboard keys so the navigator can populate the action result.

```yaml
bt_navigator:
  ros__parameters:
    error_code_name_prefixes: [compute_path, follow_path]
```

```xml
<ComputePathToPose goal="{goal}" path="{path}" error_code_id="{compute_path_error_code}" error_msg="{compute_path_error_msg}"/>
```

### Navigator-specific blackboard IDs

In Lyrical, move blackboard-ID parameters into their navigator plugin namespace within `bt_navigator`. Put `goal_blackboard_id` under `navigate_to_pose`, `goals_blackboard_id` and `waypoint_statuses_blackboard_id` under `navigate_through_poses`, and `path_blackboard_id` under each applicable navigator. Coverage uses the same scoping for `field_file_blackboard_id`, `field_polygon_blackboard_id`, and `polygon_frame_blackboard_id`.

```yaml
bt_navigator:
  ros__parameters:
    navigate_through_poses:
      plugin: nav2_bt_navigator::NavigateThroughPosesNavigator
      goals_blackboard_id: goals
      path_blackboard_id: path
      waypoint_statuses_blackboard_id: waypoint_statuses
```

### Behavior-tree loading by ID

In Lyrical, put XML files in `bt_search_directories` to load subtrees from multiple files and request a tree by ID or filepath. Assign each tree a unique ID when using ID-based selection or multi-file subtrees.

### BT action cancellation timeout

Lyrical's `bt_navigator.default_cancel_timeout` sets the action cancellation wait during BT halts and defaults to `50` ms.

### BT idle transition logging

Set `bt_log_idle_transitions: false` on Lyrical's BT Navigator to emit only state changes to `/behavior_tree_log` and the console. The default `true` includes idle ticks.

### Groot 2 monitoring

Kilted's `navigate_to_pose` and `navigate_through_poses` navigators support live monitoring and blackboard inspection in Groot 2. Monitoring is disabled by default.

## BT node and port migrations

### BT condition-to-action migration

Replace `IsStopped`, `IsPathValid`, and `IsPoseOccupied` with the Lyrical BT actions `CheckStopStatus`, `ValidatePath`, and `CheckPoseOccupancy`, respectively. These nodes can return `RUNNING`.

### ValidatePath stopping and lookahead

For the Lyrical `ValidatePath` BT node and `IsPathValid` service, replace `check_full_path` with its inverse, `stop_at_first_collision` (default `true`). A positive `max_lookahead_distance` limits validation to that distance ahead of the robot. The default is `-1.0`.

### TruncatePathLocal robot frame port

In Lyrical, rename the `TruncatePathLocal` XML input `robot_frame` to `robot_base_frame`. Omitting the port uses `bt_navigator`'s `robot_base_frame` parameter.

## Plugin selection, planning, and recovery

### Runtime plugin selectors

The default navigation tree declares topic-based selectors with a default plugin ID and a blackboard output for each selection. Pass the planner output to `ComputePathToPose.planner_id` and the controller output to `FollowPath.controller_id`.

```xml
<ProgressCheckerSelector selected_progress_checker="{selected_progress_checker}" default_progress_checker="progress_checker" topic_name="progress_checker_selector"/>
<GoalCheckerSelector selected_goal_checker="{selected_goal_checker}" default_goal_checker="general_goal_checker" topic_name="goal_checker_selector"/>
<PathHandlerSelector selected_path_handler="{selected_path_handler}" default_path_handler="PathHandler" topic_name="path_handler_selector"/>
<ControllerSelector selected_controller="{selected_controller}" default_controller="FollowPath" topic_name="controller_selector"/>
<PlannerSelector selected_planner="{selected_planner}" default_planner="GridBased" topic_name="planner_selector"/>
```

### Near-goal path reuse

The default `NavigateToPose` tree puts this planning fallback under `<RateController hz="1.0">`. It keeps the existing path when the goal is unchanged, `IsGoalNearby` succeeds, and validation succeeds on the forward remainder of the path.

```xml
<Fallback>
  <ReactiveSequence>
    <Inverter><GlobalUpdatedGoal/></Inverter>
    <IsGoalNearby path="{path}" proximity_threshold="4.0" max_robot_pose_search_dist="1.5"/>
    <TruncatePathLocal input_path="{path}" output_path="{remaining_path}" distance_forward="-1" distance_backward="0.0"/>
    <ValidatePath path="{remaining_path}"/>
  </ReactiveSequence>
  <ComputePathToPose goal="{goal}" path="{path}" planner_id="{selected_planner}"/>
</Fallback>
```

### Error-gated contextual recovery

Wire the action's `error_code_id` output to the matching recovery condition's `error_code` input. The default tree uses `WouldAPlannerRecoveryHelp` to gate a global costmap clear after planning fails and `WouldAControllerRecoveryHelp` to gate a local costmap clear after path following fails, with one retry each.

```xml
<RecoveryNode number_of_retries="1">
  <FollowPath path="{path}" controller_id="{selected_controller}" error_code_id="{follow_path_error_code}" error_msg="{follow_path_error_msg}" tracking_feedback="{tracking_feedback}"/>
  <Sequence>
    <WouldAControllerRecoveryHelp error_code="{follow_path_error_code}"/>
    <ClearEntireCostmap service_name="local_costmap/clear_entirely_local_costmap"/>
  </Sequence>
</RecoveryNode>
```

### System recovery and goal preemption

The default tree allows up to six navigation retries and enters system recovery only if either recovery-help condition succeeds. It puts `GoalUpdated` first in the recovery `ReactiveFallback`, so a new goal halts the active recovery and returns control to navigation.

## Control flow and pause/resume

### PipelineSequence completion

Once `PipelineSequence` has reached a later child, an earlier child returning `RUNNING` still lets the later child tick. Success of the last child completes the sequence and halts any earlier children still running.

### RoundRobin continuation and wrap behavior

`RoundRobin` stays on the current child while it is `RUNNING` and advances immediately on `FAILURE`. A successful child ends the current attempt and the next invocation starts at its successor, wrapping at the end of the list. A pass in which every child fails returns `FAILURE`.

In Lyrical, `RoundRobin` defaults to `wrap_around="false"` and returns failure when its last child fails. Set `wrap_around="true"` to preserve wrapping to the first child.

### NonblockingSequence re-ticks

`NonblockingSequence` ticks past a running child and re-ticks previously successful children, which can restart their actions. It succeeds when all children succeed on the same tick and halts them on any failure.

### PersistentSequence blackboard index

`PersistentSequence` preserves its running-child index across halts through the `current_child_idx` port. Initialize the mapped blackboard key to zero when starting fresh, for example with `<Script code="current_child_idx := 0"/>`, and preserve the key on resume.

```xml
<PersistentSequence current_child_idx="{current_child_idx}">
  <Wait wait_duration="1.0"/>
  <Wait wait_duration="2.0"/>
</PersistentSequence>
```

### PauseResumeController service hooks

`PauseResumeController` starts with its required resumed child. Provide optional children for the paused state, on-pause transition, and on-resume transition in that order. A service call runs the corresponding transition child to completion before switching state. Only the resumed child can complete the controller successfully. Any child failure fails the controller, and a failed transition resets it to resumed.

```xml
<PauseResumeController pause_service_name="/pause" resume_service_name="/resume">
  <FollowPath path="{path}" controller_id="FollowPath"/>
</PauseResumeController>
```

## Multi-pose navigation and waypoint status

### Multi-pose action payloads

In Kilted, the action goal arrays become `nav_msgs/msg/Goals` messages with a header. Populate `goal.poses.goals` for `NavigateThroughPoses` and `goal.goals.goals` for `ComputePathThroughPoses`.

### NavigateThroughPoses waypoint status

In Kilted, `NavigateThroughPoses` reports a `WaypointStatus` array in feedback and results, with one entry per original goal even as the active list shrinks. Connect both status ports on `RemovePassedGoals` and `RemoveInCollisionGoals` to the key selected by `waypoint_statuses_blackboard_id`. At completion, the navigator marks remaining pending entries complete on success or failed otherwise. Waypoint Follower also uses `WaypointStatus` in place of `MissedWaypoint`.

```xml
<RemovePassedGoals input_goals="{goals}" output_goals="{goals}" radius="0.7" input_waypoint_statuses="{waypoint_statuses}" output_waypoint_statuses="{waypoint_statuses}"/>
```
