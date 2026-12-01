# MoveIt Task Constructor

## Build and node configuration

### Source branches and package dependency

Use the `humble` branch of `moveit_task_constructor` with ROS 2 Humble or the `ros2` branch when building against MoveIt 2 `main`. A C++ task node uses the `moveit_task_constructor_core` package and the headers `moveit/task_constructor/task.h`, `moveit/task_constructor/stages.h`, and `moveit/task_constructor/solvers.h`.

### Parameters for a separate task node

Pass the robot description, SRDF, and planning pipeline configuration to the task node itself so `task.loadRobotModel(node)` and the pipeline planner can use them. The tutorial constructs the node with `rclcpp::NodeOptions().automatically_declare_parameters_from_overrides(true)` and keeps its executor spinning on a separate thread during planning and execution.

```python
# In the launch description for the tutorial's task node
task_node = Node(
    package="mtc_tutorial",
    executable="mtc_node",
    parameters=[MoveItConfigsBuilder("moveit_resources_panda").to_dict()],
)
```

## Task assembly and solution execution

### Planning and executing a solution

`task.plan(5)` caps the number of successful solutions at five. Publish a selected solution to RViz through `task.introspection()` and check the MoveIt error code returned by `execute()`.

```cpp
// After assembling the task
task.init();  // Can throw mtc::InitStageException.
if (task.plan(5)) {
  const auto& solution = *task.solutions().front();
  task.introspection().publishSolution(solution);
  if (task.execute(solution).val != moveit_msgs::msg::MoveItErrorCodes::SUCCESS)
    RCLCPP_ERROR(node->get_logger(), "Task execution failed");
}
```

### Connecting independently generated states

Place a `Connect` between stage chains that produce their own states, such as a pick chain and a place chain driven by a pose generator. A single connector can specify a separate solver for each planning group.

```cpp
auto arm_planner = std::make_shared<mtc::solvers::PipelinePlanner>(node);
auto hand_planner = std::make_shared<mtc::solvers::JointInterpolationPlanner>();
auto connect = std::make_unique<mtc::stages::Connect>(
    "move to place",
    mtc::stages::Connect::GroupPlannerVector{
        {arm_group_name, arm_planner}, {hand_group_name, hand_planner}});
connect->setTimeout(5.0);
task.add(std::move(connect));
```

### Property inheritance in serial containers

Expose the task's properties on the container, then configure the container to initialize them from its parent. Child stages can select the properties they inherit from the container.

```cpp
auto pick = std::make_unique<mtc::SerialContainer>("pick object");
task.properties().exposeTo(pick->properties(), {"eef", "group", "ik_frame"});
pick->properties().configureInitFrom(mtc::Stage::PARENT, {"eef", "group", "ik_frame"});
// Add substages with pick->insert(std::move(stage)), then add pick to task.
```

## Grasp, placement, and relative motion

### Grasp sampling and IK property sources

Save a pointer to `CurrentState` before moving it into the task so `GenerateGraspPose` can monitor its snapshot of the planning scene, including collision objects. The generator samples orientations at `setAngleDelta()` intervals in radians, and `ComputeIK` takes `target_pose` from the generated interface state and `eef` and `group` from the parent.

```cpp
auto generator = std::make_unique<mtc::stages::GenerateGraspPose>("sample grasps");
generator->properties().configureInitFrom(mtc::Stage::PARENT);
generator->setObject("object");
generator->setPreGraspPose("open");
generator->setAngleDelta(M_PI / 12);
generator->setMonitoredStage(current_state_stage);

auto ik = std::make_unique<mtc::stages::ComputeIK>("grasp IK", std::move(generator));
ik->setIKFrame(grasp_offset, hand_frame);  // Eigen::Isometry3d and link name.
ik->setMaxIKSolutions(8);
ik->setMinSolutionDistance(1.0);  // Minimum separation in joint positions.
ik->properties().configureInitFrom(mtc::Stage::PARENT, {"eef", "group"});
ik->properties().configureInitFrom(mtc::Stage::INTERFACE, {"target_pose"});
pick->insert(std::move(ik));
```

### Placement IK for an attached object

Save a pointer to the attachment stage before inserting it so `GeneratePlacePose` can monitor how the object is attached. Set the wrapper's IK frame to the object ID to solve for the object's target pose, shown here 0.5 m along the object's own Y axis.

```cpp
auto generator = std::make_unique<mtc::stages::GeneratePlacePose>("sample placements");
generator->properties().configureInitFrom(mtc::Stage::PARENT);
generator->setObject("object");
generator->setMonitoredStage(attach_object_stage);

geometry_msgs::msg::PoseStamped target;
target.header.frame_id = "object";
target.pose.position.y = 0.5;
target.pose.orientation.w = 1.0;
generator->setPose(target);

auto ik = std::make_unique<mtc::stages::ComputeIK>("place IK", std::move(generator));
ik->setIKFrame("object");
ik->properties().configureInitFrom(mtc::Stage::PARENT, {"eef", "group"});
ik->properties().configureInitFrom(mtc::Stage::INTERFACE, {"target_pose"});
place->insert(std::move(ik));
```

### Frames for relative Cartesian moves

In `MoveRelative`, set the IK frame to the link that should move and use the stamped direction's frame to choose its axes. For example, use the hand frame for an approach along the tool axis or `world` for a vertical lift, with travel bounded by `setMinMaxDistance()`.

```cpp
auto lift = std::make_unique<mtc::stages::MoveRelative>("lift object", cartesian_planner);
lift->properties().configureInitFrom(mtc::Stage::PARENT, {"group"});
lift->setIKFrame(hand_frame);
lift->setMinMaxDistance(0.1, 0.3);
geometry_msgs::msg::Vector3Stamped up;
up.header.frame_id = "world";
up.vector.z = 1.0;
lift->setDirection(up);
pick->insert(std::move(lift));
```

## Collision permissions and object attachment

### Collision changes and attachment stages

In the forward pick sequence, permit hand contact before closing the gripper and use a later `ModifyPlanningScene` stage to `attachObject("object", hand_frame)` before lifting. After opening the gripper at placement, restore collision checking with `allowCollisions(..., false)` before using a later stage to `detachObject("object", hand_frame)`.

```cpp
auto contact = std::make_unique<mtc::stages::ModifyPlanningScene>("allow hand contact");
const auto* hand = task.getRobotModel()->getJointModelGroup(hand_group_name);
contact->allowCollisions("object", hand->getLinkModelNamesWithCollisionGeometry(), true);
pick->insert(std::move(contact));
```

### Backward collision changes

`ModifyPlanningScene` reverses the collision change when it propagates backward. Pass `false` to `allowCollisions()` to permit the specified contact in that direction.

## Demos, visualization, and diagnostics

### Demo launch entry points

Start the shared environment from `moveit_task_constructor_demo` in one terminal, then launch an example in a second terminal. The `exe` argument accepts `cartesian`, `modular`, or `pick_place_demo`.

```sh
ros2 launch moveit_task_constructor_demo demo.launch.py
# In a second terminal
ros2 launch moveit_task_constructor_demo run.launch.py exe:=pick_place_demo
```

The `moveit2_tutorials` package has a separate launch pair, `mtc_demo.launch.py` for the environment and `pick_place_demo.launch.py` for the complete task.

### RViz task solutions

Add **Motion Planning Tasks** from `moveit_task_constructor_visualization`, set **Task Solution Topic** to `/solution`, and use `panda_link0` as the fixed frame for the Panda demo. Select a stage to see its successful and failed solutions and their costs, click a solution cost to animate it, or use **Exec** to execute a solution.

### Stage propagation diagnostics

The arrows in the task display or terminal diagram indicate propagation direction, and the number between the terminal arrows counts solutions generated by the stage. In the example, `initial_state` generates one solution and `move_to_home` generates zero, pointing to the home stage for investigation.

```text
1  - ←   1 →   -  0 / initial_state
-  0 →   0 →   -  0 / move_to_home
```

### Stage introspection IDs

Look up a named child through the task's stage container, then read its introspection ID.

```cpp
if (auto* stage = task.stages()->findChild(stage_name)) {
  const uint32_t stage_id = stage->introspectionId();
}
```
