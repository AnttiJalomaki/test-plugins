# NITROS, data, compression, and cloud control

The 5.1.0 guidance in this file comes from batch `2026-11-nvidia-isaac-ros-release-notes`.

## NITROS messaging, CUDA, and bridging

### NITROS types and bridging

In a DDS-based ROS 2 setup, NITROS provides message transport and type adaptation for hardware-accelerated pipelines at the ROS layer. The index lists `isaac_ros_nitros_type` for message types and `isaac_ros_nitros_bridge` for bridging.

### NITROS GXF retirement and CUDA streaming (4.5.0)

NITROS retires its GXF implementation and adds CUDA streaming support for NITROS messaging.

### CUDA with NITROS package and message filtering

Isaac ROS 2.0 introduces CUDA with NITROS in `isaac_ros_managed_nitros`. Isaac ROS 3.0 adds `message_filter` support for CUDA with NITROS.

### CUDA with NITROS point clouds (4.1.0)

`isaac_ros_nitros` adds point-cloud support for CUDA with NITROS.

### PyNITROS input types and installation in 3.2

PyNITROS exposes CUDA with NITROS to Python for PyTorch tensors and images. Install the `isaac_ros_pynitros` Debian package from within the Isaac ROS environment.

### NITROS Bridge platform support

The 2.0 NITROS Bridge adds ROS 1 Noetic support and requires x86 with a discrete GPU. Isaac ROS 3.0 adds Jetson support for the bridge, with ROS 1 Noetic unsupported on Ubuntu 22.04. Isaac ROS 3.0.1 adds Isaac Sim support to the bridge.

### NITROS perception decoders in 3.0

Isaac ROS 3.0 adds NITROS decoders for FoundationPose, SegFormer, and Segment Anything in `isaac_ros_foundationpose`, `isaac_ros_segformer`, and `isaac_ros_segment_anything`, respectively. `isaac_ros_rtdetr` adds NITROS support for SyntheticaDETR models.

## H.264 codecs and migration

### Native V4L2 H.264 codecs (4.5.0)

`isaac_ros_compression` adds native V4L2 H.264 encoding and decoding, supports dynamic image sizes, and revises codec QoS settings.

### Thor H.264 encoder shutdown (5.1.0)

When upgrading `isaac_ros_h264_encoder` to 5.1.0 on Jetson Thor, remove the `LD_PRELOAD` workaround for the VPI shutdown crash.

### H.264 codec platforms in 2.0

Isaac ROS 2.0 includes H.264 decoder support on `aarch64` and encoder support on `x86_64`.

## Data conversion

### MCAP-to-LeRobot conversion and package name

**Isaac ROS 4.5.0.**

`isaac_ros_data_tools` adds MCAP-to-LeRobot conversion with multi-session input, frame-rate resampling, and `action.effort` export.

**MCAP-to-LeRobot converter package.**

The ROS package for the converter in `isaac_ros_data_tools` is `isaac_ros_mcap_lerobot_converter`. [Package documentation](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_data_tools/isaac_ros_mcap_lerobot_converter/index.html)

### Camera topics in the rosbag converter

As of 3.2 Update 13, the `isaac_ros_mapping_and_localization` rosbag converter accepts user-configured camera topic names.

## Nova recording, validation, and interfaces

### Nova recording and validation in 3.2

The Nova Event Data Recorder captures data during live operation. Nova also provides live sensor diagnostics and offline data validation. Dark or occluded scenes can cause substantial frame drops during recording.

### Nova Calibration Tool deprecation

Isaac ROS 3.2 deprecates the Nova Calibration Tool. [Tool listing](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/isaac/containers/nova_extrinsics_sensor_calibration_tool)

### Nova interfaces restored in Update 1 (4.0.0)

Update 1 (`v4.0-1`) restores the `isaac_ros_nova_interfaces` package.

## Fleet tasks and cloud-control missions

### VDA 5050 fleet integration

The Cloud Control repository includes `isaac_ros_vda5050_client` and `vda5050_action_handler` for receiving fleet tasks and actions and reporting progress, state, and errors. The repository also includes `isaac_ros_scene_recorder`.

### Mission Client cancellation and docking

`isaac_ros_mission_client` adds mission cancellation in 2.0 and Nav2 docking in 3.0.

### G1 cloud-control missions (4.6.0)

G1 cloud control in `isaac_ros_physical_ai` uses `isaac_ros_cloud_control` for navigation and GR00T manipulation missions on real hardware. In Isaac Sim, cloud control supports navigation missions only.
