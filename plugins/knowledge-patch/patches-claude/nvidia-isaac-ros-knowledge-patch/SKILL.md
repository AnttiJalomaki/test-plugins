---
name: nvidia-isaac-ros-knowledge-patch
description: NVIDIA Isaac ROS
version: "5.1.0"
license: MIT
metadata:
  author: Nevaberry
---


# NVIDIA Isaac ROS compatibility skill

Load this skill when configuring Isaac ROS environments, migrating package or
launch references, integrating cameras and inference, or diagnosing mapping,
manipulation, teleoperation, and robot deployment workflows.
Use the topic references for release-specific requirements and failure conditions.

## Reference index

| Reference | Topics |
| --- | --- |
| [Platforms and environments](references/platforms-and-environments.md) | Development modes, CLI, platform matrices, simulator compatibility, installation and dependencies |
| [Perception, mapping, and localization](references/perception-mapping-and-localization.md) | Cameras, stereo models, detection, segmentation, inference, visual SLAM and Nvblox |
| [Manipulation, teleoperation, and robots](references/manipulation-teleoperation-and-robots.md) | Package migration, cuMotion, UR10e, GraspGenX, XR, G1 and policy deployment |
| [NITROS, data, and compression](references/nitros-data-and-compression.md) | CUDA transport, bridging, H.264, MCAP-to-LeRobot, Nova and fleet integration |
| [Troubleshooting](references/troubleshooting.md) | Camera and inference failures, missing outputs, visualization, stalled goals and hardware issues |

## Breaking changes and deprecations

### Package and environment migration

When migrating to Isaac ROS 4.4, replace `isaac_manipulator` with
`isaac_ros_manipulation` in package references. Resolve older launch-file package
references against the index for the target release. Isaac Manipulator is called
Isaac for Manipulation as of 4.0.

Docker development container functionality moved from `isaac_ros_common` to the
Isaac ROS CLI in 4.0. The 4.4 quickstarts, tutorials, and examples assume a
CLI-managed environment, which installs the expected dependency versions.

Replace the legacy Docker image keys `humble` and `nav2` with `ros2_humble`.
Isaac ROS 3.2 deprecates the Nova Calibration Tool.

### Transport, stereo decoding, and queue behavior

Isaac ROS 4.5 retires the NITROS GXF implementation and adds CUDA streaming for
NITROS messaging. ESS and FoundationStereo workflows move to the shared DNN
stereo decoder in `isaac_ros_dnn_stereo_depth`; its package name is
`isaac_ros_dnn_stereo_decoder`.

In the 4.5 RealSense, ZED, and Isaac Sim stereo workflows, resizing uses the
requested dimensions without preserving the input aspect ratio.
`isaac_ros_tensor_rt` and `isaac_ros_triton` also change the default QoS queue size.

### Controller and G1 integration

The 4.5 cuMotion controller `PoseArray` uses the revised Isaac ROS Teleop hand
order. Update integrations that index hand poses by position.

The 4.5 `isaac_ros_robots` changes affect G1 bridge and bringup defaults, topic
and frame names, controller configuration, GR00T launch behavior, and
acknowledgement checks. Review existing launch overrides and topic remappings.
Hardware RealSense namespaces in `isaac_ros_physical_ai` now match simulation.

### Encoder and inference backend migration

When upgrading `isaac_ros_h264_encoder` to 5.1.0 on Jetson Thor, remove the
`LD_PRELOAD` workaround for the VPI shutdown crash.

Isaac ROS 4.1 excludes the Triton PyTorch backend. In 5.1.0,
`isaac_ros_triton` restores that backend in source builds on `x86_64` and `aarch64`.

## Environment and platform checks

Isaac ROS 4.1 adds Virtual Environment and Bare Metal modes for development and
deployment without Docker. Use the dependency versions and supported platform
matrix for your release when setting up either mode.

For `x86_64`, the tested 4.6 platform matrix specifies CUDA 13.2 or newer and GPU
driver 595 or newer. The 4.6 Jetson Orin matrix lists a 128 GB or larger NVMe SSD.
Isaac Sim 6.0 is tested and recommended for 4.6; Isaac Sim 5.0 and 5.1 remain supported.

In 4.6, `isaac_ros_visual_slam` builds cuVSLAM from source on `x86_64` and `aarch64`,
but cuVSLAM is unavailable on DGX Spark. WSL2 support introduced in the
April 5, 2023 `isaac_ros_common` update is experimental.

## Perception and mapping quick reference

### Stereo models and camera input

Use `isaac_ros_foundationstereo` for FoundationStereo package references.
Fast-FoundationStereo is available for research in 4.5; use FoundationStereo for
commercial applications.

`isaac_ros_sipl_camera` publishes images through NITROS with zero-copy publication.
Its 5.1.0 support includes flexible multi-camera capture and scaling `CameraInfo`
when resizing images. An Eagle VB1940 CoE stereo pair can intermittently show a
timestamp difference of about 18 ms even when the frames arrive together.
S56C VB1940 GMSL stereo pairing can match frames that arrive together despite
one sensor's frame being several frame periods older than the other's.

In 5.1.0, `isaac_ros_stereo_image_proc` accepts RGB8 and BGR8 input with
`backend:=JETSON`, fixing `VPI_ERROR_INVALID_OPERATION` for those inputs.

### Detection and segmentation packages

GroundingDINO provides text-prompted detection; the package is
`isaac_ros_grounding_dino`. YOLOv8 is `isaac_ros_yolov8`, and SegFormer is
`isaac_ros_segformer`. `isaac_ros_image_segmentation` adds Segment Anything 2
support in 4.0. The 4.5 SAM2 quickstart dependency fixes cover Virtual Environment
and Bare Metal modes.

### Mapping and localization packages

Use `isaac_mapping_ros` and `isaac_ros_visual_mapping` for mapping,
`isaac_ros_visual_global_localization` for visual localization, and
`isaac_ros_occupancy_grid_localizer` for occupancy-grid localization.
Point-cloud utilities are in `isaac_ros_pointcloud_utils`.

`isaac_ros_visual_slam` accepts RGB-D input in 4.1. `isaac_ros_nvblox` adds dynamic
lidar mapping and lidar motion compensation in 4.1, and accepts both supported
Isaac Sim semantic-label JSON formats in 4.5.

## Manipulation, policy, and data quick reference

The 4.5 `isaac_ros_cumotion` uses cuMotion 1.1.0 and adds axis-aligned bounding box
clearing for drop-pose planning. `isaac_ros_manipulation` adds Flexiv Rizon support
and a Bring Your Own Robot integration guide.

In 5.1.0, `isaac_ros_grasping` uses GraspGenX to generate grasps from segmented
point clouds with single-object and batch inference. `isaac_ros_deploy` can set
input publish rates and output trajectory timing from LEAPP bundle metadata.

The 5.1.0 `isaac_ros_physical_ai` restores the Unitree G1 GR00T reference
architecture on ROS 2 Lyrical Luth, covering teleoperation, data collection,
policy fine-tuning, and deployment. G1 cloud control in 4.6 supports navigation
and GR00T manipulation missions on real hardware; in Isaac Sim it supports
navigation missions only.

`isaac_ros_mcap_lerobot_converter` is the MCAP-to-LeRobot converter package in
`isaac_ros_data_tools`. The conversion added in 4.5 supports multi-session input,
frame-rate resampling, and `action.effort` export.

The Cloud Control repository includes `isaac_ros_vda5050_client` and
`vda5050_action_handler` for receiving fleet tasks and actions and reporting
progress, state, and errors. It also includes `isaac_ros_scene_recorder`.

## Common failures and supported responses

### Model conversion and visualization dependencies

PyTorch 2.6 changed the `weights_only` default, which can break MobileSAM ONNX
conversion. Set this in the shell that runs conversion to restore prior loading:

```bash
export TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1
```

In 4.1 Virtual Environment mode, a NumPy mismatch can break SAM2 visualization.
If it does, try downgrading NumPy in that environment:

```bash
python -m pip install numpy==1.26.4
```

The 4.5 PeopleNet quickstart may require generating the TensorRT engine manually
if `trtexec` is installed somewhere other than `/usr/src/tensorrt/bin/trtexec`.

### Missing stereo, mask, or detection output

The 4.5 DNN stereo decoder can intermittently publish no disparity or point
clouds because it fails to synchronize `CameraInfo` with disparity tensors in
RealSense, ZED, and Isaac Sim workflows.

In the 4.6 RealSense segmentation-mask workflow, `mono8` infrared input reaches a
DNN image encoder expecting `rgb8`. The encoder exits on a fatal assertion and
Visual SLAM receives no mask; the segmentation-mask tutorial provides a workaround.

Stale or non-Triton models can prevent Triton initialization and DetectNet launch
in 4.6. Before starting, remove unrelated models or place Triton models under
`${ISAAC_ROS_WS}/isaac_ros_assets/models/triton`.

After an object prompt is added, 4.6 live ZED or RealSense SAM2 pipelines can
continue consuming GPU memory until CUDA runs out of memory.

### H.264 startup and Nvblox visualization

In the 5.1.0 RealSense H.264 workflow, the decoder can fail to subscribe with
`failed to create accelerated channel topic` if the encoder is already
publishing in the same process. Try starting the decoder before the encoder.

The 5.1.0 Nvblox RealSense D455 example on Jetson Thor may repeatedly log
`Invalid topic name` with `foxglove_bridge` 3.4.3 and `rmw_fastrtps_cpp` 9.4.9.
Pass `run_foxglove:=False run_rviz:=True` to visualize in RViz.

### Manipulation and G1 deployment

For incorrect manipulation poses with ESS or FoundationStereo depth in 4.5,
switch pose-estimation input to sensor depth from RealSense or another camera.

In 4.6, a stalled multi-object pick-and-place goal can ignore cancellation and
shutdown; the occupied action server can then reject subsequent goals.

If `ros2_control_node` times out waiting for the first DDS robot-state message
during G1 GR00T deployment in 4.5, verify the host-to-robot network connection.
Reboot the host and robot if needed, then rerun `setup_network.py` before relaunching.
