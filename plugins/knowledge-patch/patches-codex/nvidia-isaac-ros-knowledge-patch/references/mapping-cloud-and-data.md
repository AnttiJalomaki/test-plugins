# Mapping, cloud, and data

## Mapping and localization packages

### Mapping and localization packages

Use `isaac_mapping_ros` and `isaac_ros_visual_mapping` for mapping, `isaac_ros_visual_global_localization` for visual localization, and `isaac_ros_occupancy_grid_localizer` for occupancy-grid localization. Point-cloud utilities are in `isaac_ros_pointcloud_utils`.

### RGB-D visual SLAM (4.1.0)

`isaac_ros_visual_slam` accepts RGB-D camera input.

### cuVSLAM source builds and DGX Spark availability (4.6.0)

`isaac_ros_visual_slam` now builds the cuVSLAM library from source on `x86_64` and `aarch64`. cuVSLAM is unavailable on DGX Spark.

### Visual odometry migration in 0.9.3 EA3

Use `isaac_ros_visual_slam` in place of SVIO as the visual odometry source for Nav2. It supports saving and loading feature maps.

### Lidar localization package in 0.30.0 DP

`isaac_ros_map_localization` can determine the robot’s pose from lidar for Nav2 as of 0.30.0 DP.

## Visual maps and multi-camera localization

### Offline visual map creation in 3.2

`isaac_mapping_ros` can create visual maps offline in 3.2.

### Hand-held mapping and localization in 4.2

`isaac_mapping_ros` supports creating visual maps and localizing with a hand-held camera. The map-creation tutorial’s r2b sample is for map validation only and provides no localization example.

### Multi-camera localization in 3.2

`isaac_ros_visual_global_localization` supports multi-camera visual global localization in 3.2. `isaac_ros_visual_slam` supports multi-camera localization in SLAM mode, following multi-camera visual odometry support in 3.0.

## Nvblox reconstruction and map persistence

### Nvblox workcell and dynamic mapping

Nvblox adds multi-camera reconstruction, NITROS transport, and a Foxglove visualization plugin in 3.0. Isaac ROS 3.2 supports bounded workspaces and roughly 1 cm voxels for workcells and adds dynamic mode on Nova Carter and the Nova Developer Kit.

### Nvblox lidar dynamics and motion compensation (4.1.0)

`isaac_ros_nvblox` supports dynamic mapping with lidar and adds lidar motion compensation.

### Nvblox semantic-label JSON compatibility (4.5.0)

`isaac_ros_nvblox` accepts both supported Isaac Sim semantic-label JSON formats.

### Loading Nvblox maps in dynamic mode

Isaac ROS 3.2 Update 13 fixes loading a saved Nvblox map while dynamic object detection is enabled.

### Nvblox map persistence and 3D lidar in 0.11.0 DP

Nvblox 0.11.0 DP supports 3D lidar input and saving and loading map files.

## Fleet and mission control

### VDA 5050 fleet integration

The Cloud Control repository includes `isaac_ros_vda5050_client` and `vda5050_action_handler` for receiving fleet tasks and actions and reporting progress, state, and errors. The repository also includes `isaac_ros_scene_recorder`.

### Mission Client cancellation and docking

`isaac_ros_mission_client` adds mission cancellation in 2.0 and Nav2 docking in 3.0.

### G1 cloud-control missions (4.6.0)

G1 cloud control in `isaac_ros_physical_ai` uses `isaac_ros_cloud_control` for navigation and GR00T manipulation missions on real hardware. In Isaac Sim, cloud control supports navigation missions only.

## Recording and dataset conversion

### MCAP-to-LeRobot conversion (4.5.0)

`isaac_ros_data_tools` adds MCAP-to-LeRobot conversion with multi-session input, frame-rate resampling, and `action.effort` export.

### MCAP-to-LeRobot converter package

The ROS package for the converter in `isaac_ros_data_tools` is `isaac_ros_mcap_lerobot_converter`. [Package documentation](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_data_tools/isaac_ros_mcap_lerobot_converter/index.html)

### Camera topics in the rosbag converter

As of 3.2 Update 13, the `isaac_ros_mapping_and_localization` rosbag converter accepts user-configured camera topic names.

### Nova recording and validation in 3.2

The Nova Event Data Recorder captures data during live operation. Nova also provides live sensor diagnostics and offline data validation. Dark or occluded scenes can cause substantial frame drops during recording.
