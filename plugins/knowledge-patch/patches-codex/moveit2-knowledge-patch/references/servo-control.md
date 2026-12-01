# MoveIt Servo Control

## Kinematics and realtime scheduling

### IK plugin parameters

Servo can use inverse-Jacobian calculations or the planning group's IK plugin from `kinematics.yaml`. Pass `moveit_config.robot_description_kinematics` in the Servo node's launch parameters to load keys such as `robot_description_kinematics.panda_arm.kinematics_solver`. The plugin must declare any custom solver parameters on the Servo node before using them.

### Realtime thread priority

With a realtime kernel, the main `ServoNode` thread automatically attempts to use `SCHED_FIFO` at priority 40.

## C++ and ROS command interfaces

### Direct C++ commands

Construct `Servo` with a parameter listener in the `moveit_servo` namespace and a planning-scene monitor. Select `CommandType::JOINT_JOG`, `TWIST`, or `POSE` to match the command passed to `getNextJointState()`, which returns a `KinematicState` with names, positions, velocities, and accelerations. Read the status of the latest command with `getStatus()`.

```cpp
#include <moveit_servo/servo.hpp>
#include <moveit_servo/utils/common.hpp>

// node has the robot and Servo parameters loaded.
auto listener = std::make_shared<const servo::ParamListener>(node, "moveit_servo");
auto scene = moveit_servo::createPlanningSceneMonitor(node, listener->get_params());
moveit_servo::Servo controller(node, listener, scene);

controller.setCommandType(moveit_servo::CommandType::POSE);
moveit_servo::PoseCommand command{planning_frame, target_pose};  // Eigen::Isometry3d
auto next = controller.getNextJointState(command);  // Repeat in the control loop.
auto status = controller.getStatus();
```

### ROS command topics and frames

Publish `control_msgs/msg/JointJog` on `joint_command_in_topic`, `geometry_msgs/msg/TwistStamped` on `cartesian_command_in_topic`, or `geometry_msgs/msg/PoseStamped` on `pose_command_in_topic`. Set `header.frame_id` for both Cartesian message types and use the robot's planning frame for twist commands. Set `command_out_type` to `trajectory_msgs/JointTrajectory` or `std_msgs/Float64MultiArray` to choose the message sent on `command_out_topic`.

### ROS command switching and status

Call `/<node_name>/switch_command_type` to select the active input, and use the boolean `/<node_name>/pause_servo` service to pause servoing. The node publishes `moveit_msgs/msg/ServoStatus` on `/<node_name>/status`.

```sh
ros2 service call /servo_node/switch_command_type moveit_msgs/srv/ServoCommandType '{command_type: 1}'
```

This selects twist input, named `TWIST` in the service request.

## Smoothing filters and dependencies

### Smoothing filter selection

Set `use_smoothing` to enable or disable smoothing and `smoothing_filter_plugin_name` to select a filter. Filter choice affects joint limits, overshoot, and how closely motions follow their commanded Cartesian direction.

- `online_signal_smoothing::ButterworthFilterPlugin` avoids overshoot in joint space. It can deviate from straight Cartesian motion and leaves jerk and acceleration unconstrained by the filter.
- `online_signal_smoothing::AccelerationLimitedPlugin` respects joint acceleration limits when feasible and preserves the requested direction when kinematics permit it. It can overshoot and leaves jerk unconstrained by the filter.
- `online_signal_smoothing::RuckigFilterPlugin` obeys joint and acceleration limits. It can overshoot or produce a swirling path at sharp corners. Preventing the swirl requires shaping the incoming commands outside Servo.

### OSQP versions for AccelerationLimitedPlugin

Source batch: `2.15.0`.

For `AccelerationLimitedPlugin`, `moveit_core` uses OSQP 1.0 from the MoveIt `osqp_vendor` fork on Lyrical and Rolling and apt-packaged OSQP 0.6.x on Humble, Jazzy, and Kilted. The `MOVEIT_OSQP_V1` compile guard selects the revised 1.0 C API.

## Demos

### Servo demos

Launch the ROS demo, then run the keyboard input node in a second terminal. The `moveit_servo` package also ships the C++ demos `demo_joint_jog.launch.py`, `demo_twist.launch.py`, and `demo_pose.launch.py`.

```sh
ros2 launch moveit_servo demo_ros_api.launch.py
ros2 run moveit_servo servo_keyboard_input
```
