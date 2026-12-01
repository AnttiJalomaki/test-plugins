---
name: nvidia-isaac-ros-knowledge-patch
description: NVIDIA Isaac ROS
version: "5.1.0"
license: MIT
metadata:
  author: Nevaberry
---


# NVIDIA Isaac ROS compatibility

Load this skill when configuring Isaac ROS environments, migrating packages or
launch files, integrating perception and robot workflows, or troubleshooting
release-specific failures. The references contain platform constraints, package
names, behavior changes, and documented workarounds.

## Reference index

| Reference | Topics |
| --- | --- |
| [Platforms and environments](references/platforms-and-environments.md) | Tested platforms, simulator compatibility, CLI, Docker-optional modes, dependencies, legacy migrations, Jetson telemetry |
| [Manipulation and teleoperation](references/manipulation-and-teleoperation.md) | Package and planner migrations, gear assembly, grasp generation, XR controllers, G1 bringup, policy deployment |
| [Mapping, cloud, and data](references/mapping-cloud-and-data.md) | Visual and lidar mapping, localization, Nvblox, fleet missions, recording, dataset conversion |
| [NITROS and media](references/nitros-and-media.md) | GXF retirement, CUDA, PyNITROS, message types, bridge compatibility, H.264 codecs |
| [Perception and cameras](references/perception-and-cameras.md) | Stereo depth, detection, segmentation, inference, pose estimation, SIPL, RealSense, ZED, AprilTag, calibration deprecation |
| [Troubleshooting](references/troubleshooting.md) | Camera and model failures, missing output, visualization, manipulation, G1 hardware, media and input startup |

## Breaking changes and deprecations

- When migrating to 4.4, replace `isaac_manipulator` with
  `isaac_ros_manipulation` in package references. Resolve older launch-file
  package references against the target release's index.
- In 4.5, ESS and FoundationStereo workflows move to the new DNN stereo
  decoder. RealSense, ZED, and Isaac Sim workflows resize to the requested
  dimensions without preserving the input aspect ratio.
- NITROS retires its GXF implementation in 4.5 and adds CUDA streaming for
  NITROS messaging.
- The 4.5 cuMotion controller `PoseArray` uses Isaac ROS Teleop's revised hand
  order. Update integrations that index hand poses by position.
- In 4.5, G1 bridge and bringup changes affect defaults, topic and frame names,
  controller configuration, GR00T launch behavior, and acknowledgement checks.
  Review existing launch overrides and topic remappings when upgrading.
- `isaac_ros_tensor_rt` and `isaac_ros_triton` change their default QoS queue
  size in 4.5.
- When upgrading `isaac_ros_h264_encoder` to 5.1.0 on Jetson Thor, remove the
  `LD_PRELOAD` workaround for the VPI shutdown crash.
- Isaac ROS 3.2 deprecates the Nova Calibration Tool.
- For legacy Docker image-key configurations, replace `humble` or `nav2`
  with `ros2_humble`.

See the platform, manipulation, NITROS, and perception references for the
corresponding migration details and historical compatibility constraints.

## Environment setup and support boundaries

Docker development container functionality moved from `isaac_ros_common` to
the Isaac ROS CLI in 4.0. All 4.4 quickstarts, tutorials, and examples assume
a CLI-managed environment, which installs the expected dependency versions.

Isaac ROS 4.1 adds Virtual Environment and Bare Metal modes for development
and deployment without Docker. Use the dependency versions and supported
platform matrix for the selected release when setting up either mode.

The tested 4.6 `x86_64` platform matrix specifies CUDA 13.2 or newer and GPU
driver 595 or newer. The 4.6 Jetson Orin matrix lists a 128 GB or larger
NVMe SSD. Isaac Sim 6.0 is tested and recommended for 4.6; Isaac Sim 5.0 and
5.1 remain supported.

DGX Spark support is release- and component-specific: 4.1 excludes the
platform, and 4.2 does not support Mission Dispatch or Mission Database
containers or RealSense cameras on it. In 4.6, cuVSLAM is unavailable on
DGX Spark. See the platform and mapping references for the full details.

## Stereo depth and inference

Use `isaac_ros_foundationstereo` for FoundationStereo and
`isaac_ros_dnn_stereo_decoder` for the shared decoder in launch files and
dependencies. Fast-FoundationStereo is available for research in 4.5;
use FoundationStereo for commercial applications.

In 5.1.0, `isaac_ros_stereo_image_proc` accepts RGB8 and BGR8 input with
`backend:=JETSON`, fixing `VPI_ERROR_INVALID_OPERATION` for those inputs.

| Task | Package or behavior |
| --- | --- |
| Text-prompted detection | GroundingDINO in `isaac_ros_grounding_dino` |
| YOLOv8 detection | `isaac_ros_yolov8` |
| SegFormer segmentation | `isaac_ros_segformer` |
| Tensor processing | `isaac_ros_tensor_proc`, alongside TensorRT and Triton on Jetson and x86_64 |
| Third-party RT-DETR models | Supported in `isaac_ros_rtdetr` by `v4.0-1` |

Isaac ROS 4.1 excludes the Triton PyTorch backend. In 5.1.0,
`isaac_ros_triton` restores it in source builds on `x86_64` and `aarch64`.

FoundationPose can reload meshes at runtime; 3.2 Update 14 extends that
support. Its 3.2 Update 10 options include `symmetry_axes`,
`fixed_axis_angles`, and `fixed_translations`, plus saving intermediate
results to disk for debugging.

## Camera integration

`isaac_ros_sipl_camera` publishes images through NITROS with zero-copy
publication. Its Hawk GMSL2 stereo support in 4.6 publishes paired images
with aligned timestamps.

The SIPL camera updates provide flexible multi-camera capture and scale
`CameraInfo` when resizing images, with setup guidance for Sensing S56C
stereo and SHF3L YUV422 cameras on a Jetson Thor adapted for GMSL.

Camera pairing has specific limitations: Eagle VB1940 CoE stereo frames
can intermittently differ in timestamp by about 18 ms even when arriving together. S56C
VB1940 GMSL stereo frames arriving together can be paired even when one
sensor's frame is several frame periods older than the other's.

For JetPack 7, follow the dedicated 4.1 RealSense setup procedure to address
SDK stability. Camera support and setup changes for other releases are in
the perception reference.

## Manipulation, teleoperation, and policies

Isaac Manipulator is now called Isaac for Manipulation. Its reference
workflows add contact-rich gear insertion and behavior-tree orchestration
for multi-object pick-and-place.

`isaac_ros_grasping` uses GraspGenX to generate grasps from segmented point
clouds, with single-object and batch inference.

In 4.5, `isaac_ros_teleop` supports CloudXR without Docker and Meta Quest 3,
raw controller data, configurable XR pose transforms, and RViz pose
visualization. G1 data recording, GR00T deployment, and teleoperation cover
simulation and real hardware, including firmware 1.5.1 acknowledgement
handling; hardware RealSense namespaces match simulation.

The G1 GR00T reference architecture on ROS 2 Lyrical Luth covers
teleoperation, data collection, policy fine-tuning, and deployment.
`isaac_ros_unitree_g1_teleop_bringup` brings up whole-body control and
teleoperation on the G1.

`isaac_ros_deploy` deploys PyTorch reinforcement-learning and
imitation-learning policies on real and simulated robots. It can set input
publish rates and output trajectory timing from LEAPP bundle metadata.

## Mapping, cloud control, and datasets

Use `isaac_mapping_ros` and `isaac_ros_visual_mapping` for mapping,
`isaac_ros_visual_global_localization` for visual localization, and
`isaac_ros_occupancy_grid_localizer` for occupancy-grid localization.
Point-cloud utilities are in `isaac_ros_pointcloud_utils`.

`isaac_ros_visual_slam` accepts RGB-D input in 4.1. In 4.6 it builds the
cuVSLAM library from source on `x86_64` and `aarch64`.
Nvblox supports dynamic lidar mapping and lidar motion compensation in 4.1.

G1 cloud control in 4.6 uses `isaac_ros_cloud_control` for navigation and
GR00T manipulation missions on real hardware. Isaac Sim supports navigation
missions only for this workflow.

The MCAP-to-LeRobot converter is `isaac_ros_mcap_lerobot_converter` in
`isaac_ros_data_tools`. Its 4.5 features include multi-session input,
frame-rate resampling, and `action.effort` export.

## NITROS and H.264 integration

In DDS-based ROS 2 setups, NITROS provides message transport and type
adaptation for hardware-accelerated pipelines at the ROS layer.
`isaac_ros_nitros_type` provides message types and
`isaac_ros_nitros_bridge` provides bridging.

CUDA with NITROS supports point clouds in 4.1. PyNITROS exposes CUDA with
NITROS to Python for PyTorch tensors and images in 3.2; install the
`isaac_ros_pynitros` Debian package from within the Isaac ROS environment.

`isaac_ros_compression` adds native V4L2 H.264 encoding and decoding in 4.5,
supports dynamic image sizes, and revises codec QoS settings.

## Frequent troubleshooting actions

PyTorch 2.6's changed `weights_only` default can break MobileSAM ONNX
conversion. Restore the previous loading behavior in the shell that runs
the conversion:

```bash
export TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1
```

If the SAM2 visualization script fails from a NumPy mismatch in Virtual
Environment mode with 4.1, try downgrading NumPy:

```bash
python -m pip install numpy==1.26.4
```

- In 4.6, stale or non-Triton models can prevent Triton initialization and
  DetectNet launch. Remove unrelated models or put Triton models under
  `${ISAAC_ROS_WS}/isaac_ros_assets/models/triton` before starting.
- If a 4.5 manipulation workflow produces incorrect poses with ESS or
  FoundationStereo depth, switch pose-estimation input to sensor depth from
  the RealSense or other camera.
- If G1 GR00T deployment in 4.5 times out in `ros2_control_node` while
  waiting for the first DDS robot-state message, verify host-to-robot
  networking. Reboot both host and robot if needed, then rerun
  `setup_network.py` before relaunching.
- The Nvblox RealSense D455 example on Thor may repeatedly log
  `Invalid topic name` with `foxglove_bridge` 3.4.3 and `rmw_fastrtps_cpp`
  9.4.9. Pass `run_foxglove:=False run_rviz:=True` to visualize in RViz.
- In the RealSense H.264 workflow, the decoder can fail to subscribe with
  `failed to create accelerated channel topic` when the encoder is already
  publishing in the same process. Try starting the decoder first.

The troubleshooting reference retains the release-specific failure
conditions for missing stereo output, live SAM2 GPU memory exhaustion,
pose estimation, stalled manipulation goals, and camera and codec startup.
