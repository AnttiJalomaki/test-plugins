# Manipulation, teleoperation, and robots

The 5.1.0 guidance in this file comes from batch `2026-11-nvidia-isaac-ros-release-notes`.

## Workflow naming and robot integration

### Isaac for Manipulation naming and package migration

**Isaac ROS 4.0.0.**

Isaac Manipulator is now called Isaac for Manipulation. The `isaac_manipulator` reference workflows add gear assembly with a contact-rich insertion policy and multi-object pick-and-place orchestrated by behavior trees.

**Manipulation package rename in 4.4.**

Replace `isaac_manipulator` with `isaac_ros_manipulation` in package references when migrating to 4.4.

### Manipulation robot integration (4.5.0)

`isaac_ros_manipulation` adds Flexiv Rizon support and a Bring Your Own Robot integration guide. The release updates the Flexiv, Universal Robots, static planning scene, and cloud pick-and-place workflows.

### Forked manipulation dependencies (4.0.0)

The release uses `topic_based_ros2_control` from a forked pull request. Its `ur` package comes from forks of the upstream ROS 2 driver and client library.

### Isaac Manipulator simulation in 3.2

The 3.2 pose-to-pose, object-following, and pick-and-place reference workflows can run in Isaac Sim.

## cuMotion planning and MoveIt integration

### cuMotion planner backend in 4.4

The 4.4 manipulation refactor switches the `isaac_ros_cumotion` planner backend to the upstream cuMotion project. [cuMotion](https://github.com/nvidia-isaac/cumotion)

### cuMotion drop-pose planning (4.5.0)

`isaac_ros_cumotion` uses cuMotion 1.1.0 and adds axis-aligned bounding box (AABB) clearing for drop-pose planning.

### MoveIt planning scene obstacles in 3.2 Update 7

The Isaac Manipulator pick-and-place workflow takes obstacles added manually to the MoveIt planning scene into account when cuMotion plans.

### MoveIt 2.5.8 compatibility in 3.2 Update 5

Use 3.2 Update 5 or later if MoveIt 2.5.8 cannot select cuMotion or reports a `dlopen` error loading its plugin. Update 5 fixes planner selection and rebuilds the cuMotion Debian packages against MoveIt 2.5.8.

## UR10e gear-assembly policies

### UR10e gear-assembly reach policy (4.1.0)

The `isaac_manipulator` sim-to-real gear-assembly tutorial shows how to use a reach policy with a UR10e.

### UR10e insertion policy in 4.2

The `isaac_manipulator` sim-to-real gear-assembly tutorials add deployment of the insertion policy on a UR10e.

## Grasp generation

### GraspGenX grasp generation (5.1.0)

The new `isaac_ros_grasping` package uses GraspGenX to generate grasps from segmented point clouds. It supports single-object and batch inference.

## XR controller integration

### XR controller hand order (4.5.0)

The cuMotion controller `PoseArray` uses the revised hand order from Isaac ROS Teleop. Update integrations that index the hand poses by position.

### CloudXR runtime and controller input (4.5.0)

`isaac_ros_teleop` supports running CloudXR without Docker and adds Meta Quest 3 support. It can publish raw controller data, apply configurable XR pose transforms, and visualize poses in RViz.

## Unitree G1 bringup, recording, and deployment

### Unitree G1 recording and deployment (4.5.0)

`isaac_ros_physical_ai` adds Unitree G1 data recording, GR00T deployment, and teleoperation for simulation and real hardware, including acknowledgement handling for firmware 1.5.1. Hardware RealSense namespaces now match simulation.

### Unitree G1 bridge and bringup compatibility (4.5.0)

`isaac_ros_robots` changes the G1 bridge and bringup defaults, topic and frame names, controller configuration, GR00T launch behavior, and acknowledgement checks. Review existing launch overrides and topic remappings when upgrading.

### Unitree G1 teleoperation bringup

The Physical AI package set includes `isaac_ros_unitree_g1_teleop_bringup` for bringing up whole-body control and teleoperation on the G1.

### Unitree G1 GR00T on ROS 2 Lyrical Luth (5.1.0)

`isaac_ros_physical_ai` restores the GR00T reference architecture for the Unitree G1 on ROS 2 Lyrical Luth. The workflow covers teleoperation, data collection, policy fine-tuning, and deployment. [Reference workflow](https://nvidia-isaac-ros.github.io/reference_workflows/isaac_for_physical_ai/index.html)

### G1 AGILE locomotion in Isaac Sim 6.0 (4.6.0)

`isaac_ros_deploy` supports deploying G1 AGILE locomotion policies in Isaac Sim 6.0.

## Policy deployment packages and timing

### Policy deployment packages

The `isaac_ros_deploy` repository supports deployment of PyTorch reinforcement-learning and imitation-learning policies on real and simulated robots. It contains `isaac_deploy_core`, `isaac_ros_deploy_ros2_control`, `isaac_ros_deploy_converters`, and `isaac_ros_deploy_bringup`. [Deploy repository](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_deploy/index.html)

### LEAPP bundle timing (5.1.0)

`isaac_ros_deploy` can set input publish rates and output trajectory timing from LEAPP bundle metadata.
