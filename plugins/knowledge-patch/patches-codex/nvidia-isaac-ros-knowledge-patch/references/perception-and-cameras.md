# Perception and cameras

## Stereo depth packages, models, and resizing

### DNN stereo decoder migration (4.5.0)

The ESS and FoundationStereo workflows move to the new DNN stereo-decoder package in `isaac_ros_dnn_stereo_depth`. In the RealSense, ZED, and Isaac Sim workflows, resizing now uses the requested dimensions without preserving the input aspect ratio.

### FoundationStereo and shared decoder package names

Use `isaac_ros_foundationstereo` for FoundationStereo and `isaac_ros_dnn_stereo_decoder` for the shared decoder when referencing these packages in launch files or dependencies. [DNN Stereo Depth repository](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_dnn_stereo_depth/index.html)

### FoundationStereo stereo depth (4.0.0)

`isaac_ros_dnn_stereo_depth` adds FoundationStereo as an option for stereo depth estimation.

### FoundationStereo v2 in 4.2

`isaac_ros_dnn_stereo_depth` 4.2 supports the FoundationStereo `deployable_v2.0` model. [Model download](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/tao/models/foundationstereo?version=deployable_v2.0)

### Fast-FoundationStereo availability (4.5.0)

`isaac_ros_dnn_stereo_depth` adds Fast-FoundationStereo for research. Use FoundationStereo for commercial applications.

### ESS model compatibility in 2.0 and 3.0

`isaac_ros_ess` uses ESS 3.0 with confidence thresholding at multiple resolutions in Isaac ROS 2.0. Isaac ROS 3.0 updates it to ESS 4.0 for workcell manipulation.

### VPI stereo disparity confidence thresholding (4.0.0)

The VPI SGM disparity implementation in `isaac_ros_image_pipeline` applies confidence thresholding to disparity results.

### Jetson VPI stereo color input (2026-11-nvidia-isaac-ros-release-notes)

In 5.1.0, `isaac_ros_stereo_image_proc` accepts RGB8 and BGR8 input with `backend:=JETSON`, fixing the `VPI_ERROR_INVALID_OPERATION` failure for those inputs.

## Object detection and image segmentation

### GroundingDINO object detection (4.0.0)

`isaac_ros_object_detection` adds GroundingDINO for text-prompted object detection.

### Grounding DINO and YOLOv8 package names

The `isaac_ros_object_detection` repository lists Grounding DINO as `isaac_ros_grounding_dino` and YOLOv8 as `isaac_ros_yolov8`. [Object Detection repository](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_object_detection/index.html)

### Third-party RT-DETR models in Update 1 (4.0.0)

Update 1 (`v4.0-1`) adds support for third-party RT-DETR models in `isaac_ros_rtdetr`.

### Segment Anything 2 segmentation (4.0.0)

`isaac_ros_image_segmentation` adds Segment Anything 2 support.

### SegFormer package

The image segmentation repository provides SegFormer in the `isaac_ros_segformer` package. [Package documentation](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_image_segmentation/isaac_ros_segformer/index.html)

### U-Net color order in 2.1

`isaac_ros_unet` 2.1 converts images to BGR for segmentation.

### SAM2 quickstart dependencies outside Docker (4.5.0)

The SAM2 quickstart dependency fixes cover both Virtual Environment and Bare Metal modes.

## Inference and pose estimation

### Tensor processing in inference pipelines

The DNN inference suite includes `isaac_ros_tensor_proc` for tensor processing alongside the TensorRT and Triton inference packages on Jetson and x86_64.

### Triton PyTorch backend (4.1.0)

Isaac ROS 4.1 excludes the PyTorch backend for Triton Inference Server.

### Triton PyTorch backend in source builds (2026-11-nvidia-isaac-ros-release-notes)

`isaac_ros_triton` 5.1.0 restores the PyTorch backend in source builds on `x86_64` and `aarch64`.

### TensorRT and Triton queue defaults (4.5.0)

`isaac_ros_tensor_rt` and `isaac_ros_triton` change the default QoS queue size.

### CenterPose and DOPE inference compatibility (4.5.0)

`isaac_ros_pose_estimation` corrects tensor names for CenterPose and DOPE and fixes CenterPose NITROS synchronization. It also fixes failures caused by stale TensorRT engines on Jetson AGX Thor.

### FoundationPose dynamic mesh reloading

FoundationPose in `isaac_ros_pose_estimation` can reload meshes at runtime. Isaac ROS 3.2 Update 14 extends that support.

### FoundationPose symmetry and debugging in 3.2 Update 10

FoundationPose accepts `symmetry_axes`, `fixed_axis_angles`, and `fixed_translations`. It can also save intermediate results to disk for debugging.

### CenterPose on Jetson in 0.10.0 DP

Isaac ROS 0.10.0 DP removes CenterPose support on Jetson.

### CV-CUDA DNN Image Encoder in 2.1

The CV-CUDA DNN Image Encoder example in 2.1 requires an x86 system with a discrete GPU.

## Camera integration and interfaces

### Early SIPL camera support (4.4.0)

The March 23, 2026 update introduced early support for the SIPL camera framework and the LI Eagle stereo CoE/HSB camera with ROS.

### Eagle VB1940 camera setup in 4.3

For the Eagle VB1940 stereo camera, use `isaac_ros_sipl_camera` with the Camera-over-Ethernet setup. [Eagle setup](https://nvidia-isaac-ros.github.io/getting_started/sensors/eagle_setup.html)

### Hawk GMSL2 stereo over SIPL (4.6.0)

`isaac_ros_sipl_camera` supports the Hawk GMSL2 stereo camera and publishes paired stereo images with aligned timestamps.

### Zero-copy SIPL camera output

`isaac_ros_sipl_camera` publishes images through NITROS with zero-copy publication.

### SIPL multi-camera capture and resizing (2026-11-nvidia-isaac-ros-release-notes)

`isaac_ros_sipl_camera` supports flexible multi-camera capture and scales `CameraInfo` when resizing images. It also provides setup guidance for Sensing S56C stereo and SHF3L YUV422 cameras on a Jetson Thor adapted for GMSL. [SIPL camera documentation](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_sipl_camera/isaac_ros_sipl_camera/index.html)

### Jetson AGX Thor RealSense rig (4.1.0)

`sensor_mounting_rig` adds support for the Jetson AGX Thor RealSense Rig.

### Nova interfaces restored in Update 1 (4.0.0)

Update 1 (`v4.0-1`) restores the `isaac_ros_nova_interfaces` package.

### ZED support on JetPack 6 and Humble

Isaac ROS 3.0 drops ZED support because the SDK was unavailable for JetPack 6. Isaac ROS 3.1 restores support, and 3.2 Update 10 pins the ZED driver dependency on ROS 2 Humble.

### RealSense compatibility in 3.0.1

RealSense firmware `5.16.0.1` and `librealsense` `2.55.1` introduced breaking changes. The 3.0.1 setup builds supported RealSense versions from source.

### RealSense SDK setup on JetPack 7 (4.1.0)

Follow the dedicated 4.1 RealSense setup procedure on JetPack 7 to address SDK stability.

## AprilTag transforms and launch defaults

### AprilTag TF broadcasting (4.0.0)

`isaac_ros_apriltag` fixes TF broadcasting for detected AprilTags.

### AprilTag launch default in 0.10.1 DP

The `isaac_ros_apriltag` launch file defaults `max_tags` to `64` in 0.10.1 DP.

## Nova calibration deprecation

### Nova Calibration Tool deprecation

Isaac ROS 3.2 deprecates the Nova Calibration Tool. [Tool listing](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/isaac/containers/nova_extrinsics_sensor_calibration_tool)
