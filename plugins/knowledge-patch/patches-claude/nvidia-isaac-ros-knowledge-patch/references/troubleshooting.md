# Troubleshooting

The 5.1.0 guidance in this file comes from batch `2026-11-nvidia-isaac-ros-release-notes`.

## Camera capture, stereo pairing, and segmentation

### ZED compatibility on Jetson AGX Thor (4.0.0)

The ZED SDK was incompatible with Jetson AGX Thor in 4.0.0, so ZED cameras were untested for this release.

### RealSense stability on JetPack 7

**Isaac ROS 4.0.0.**

The RealSense SDK on JetPack 7 can stop publishing images, interrupting camera quickstarts.

**Isaac ROS 4.1.0.**

Follow the dedicated 4.1 RealSense setup procedure on JetPack 7 to address SDK stability.

### Eagle VB1940 CoE stereo timestamps (5.1.0)

With `isaac_ros_sipl_camera`, an Eagle VB1940 CoE stereo pair can intermittently show a timestamp difference of about 18 ms even when the frames arrive together. [SIPL camera documentation](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_sipl_camera/isaac_ros_sipl_camera/index.html)

### S56C VB1940 GMSL stereo pairing (5.1.0)

In stereo mode, `isaac_ros_sipl_camera` can pair S56C VB1940 GMSL frames that arrive together even though one sensor's frame is several frame periods older than the other's. [SIPL camera documentation](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_sipl_camera/isaac_ros_sipl_camera/index.html)

### Argus stereo camera count in 2.0

The 2.0 Argus Camera package can become unstable when running more than two stereo cameras.

### SAM2 live-camera GPU memory exhaustion (4.6.0)

After an object prompt is added, live ZED or RealSense pipelines in `isaac_ros_segment_anything2` can keep consuming GPU memory until CUDA runs out of memory.

### RealSense Visual SLAM segmentation masks (4.6.0)

The RealSense segmentation-mask workflow sends `mono8` infrared frames to a DNN image encoder that expects `rgb8`. The encoder exits on a fatal assertion and Visual SLAM receives no mask. The segmentation-mask tutorial provides a workaround.

### SAM2 visualization in Virtual Environment mode (4.1.0)

A NumPy mismatch can cause the SAM2 visualization script to fail. If it does, try downgrading NumPy in the Virtual Environment.

```bash
python -m pip install numpy==1.26.4
```

## Stereo depth conversion and output

### FoundationStereo FP16 conversion (4.1.0)

FoundationStereo model conversion in FP16 can run out of memory with the TensorRT version used by Isaac ROS 4.1.

### DNN stereo output synchronization (4.5.0)

The DNN stereo decoder can intermittently fail to publish disparity or point clouds in RealSense, ZED, and Isaac Sim workflows because it fails to synchronize `CameraInfo` with disparity tensors.

### RealSense SGM on Jetson VPI (4.6.0)

In `isaac_ros_stereo_image_proc`, the RealSense SGM workflow can hit a VPI backend error on Jetson Orin or Thor. The component container exits before it can provide disparity or point-cloud output.

### Isaac Sim stereo point-cloud visualization (4.5.0)

The stereo image-processing workflow can fail to display a point cloud in RViz due to `PointCloud2` conversion or frame metadata issues.

### ESS rosbag startup in 0.10.0 DP

Start publishing the bag’s input topics before launching `isaac_ros_ess` in 0.10.0 DP. The node errors if those topics only start publishing after the node starts.

## Model conversion, inference, and detections

### MobileSAM ONNX conversion with PyTorch 2.6 (4.0.0)

PyTorch 2.6 changed the default for `weights_only`, which can break MobileSAM ONNX conversion. Set this in the shell that runs the conversion to restore the previous loading behavior.

```bash
export TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1
```

### DOPE model conversion on Jetson AGX Thor (4.1.0)

The DOPE quickstart fails to convert its ONNX model to a TensorRT Plan on Jetson AGX Thor because of unsupported layers.

### DOPE detections in manipulation workflows (4.0.0)

DOPE can fail to detect objects in the manipulation workflows.

### DetectNet duplicate detections (4.0.0)

The DetectNet decoder can publish overlapping duplicate bounding boxes.

### DetectNet Triton model repository (4.6.0)

Stale or non-Triton models in the model repository can prevent Triton from initializing and the DetectNet workflow from launching. Before starting the workflow, remove unrelated models or place the Triton models under `${ISAAC_ROS_WS}/isaac_ros_assets/models/triton`.

### PeopleNet engine setup (4.5.0)

The PeopleNet quickstart may require generating the TensorRT engine manually if `trtexec` is installed somewhere other than `/usr/src/tensorrt/bin/trtexec`.

### Non-finite DOPE poses in 4.5

The DOPE quickstart can publish non-finite bounding-box poses on `/detections`, which can crash RViz when it visualizes them.

### AprilTag detection output on DGX Spark (5.1.0)

On DGX Spark, `isaac_ros_apriltag` may fail to publish `/tag_detections` with the `cuAprilTags` CUDA backend or during rosbag playback with the CPU backend.

## Simulation, mapping, and visualization

### Isaac Sim NITROS Bridge and object following (4.0.0)

In 4.0.0, NITROS Bridge topics from Isaac Sim 5.1 can fail to arrive over DDS, interrupting the simulated object-following tutorial. Update 1 (`v4.0-1`) fixes the bridge communication by adding `--pid=host` to the Docker arguments.

### Loading the Nvblox sample scene (4.0.0)

If the Nvblox sample scene fails to load in Isaac Sim 5.1, open it through Content Window → Samples → NvBlox → `nvblox_sample_scene.usd`.

### Nvblox RealSense people-segmentation overlay (4.0.0)

The RealSense people-segmentation example in Nvblox can display an incorrect color overlay in RViz.

### Nvblox RealSense visualization on Thor (5.1.0)

The `isaac_ros_nvblox` RealSense D455 example on Jetson Thor may repeatedly log `Invalid topic name` with `foxglove_bridge` 3.4.3 and `rmw_fastrtps_cpp` 9.4.9. Pass `run_foxglove:=False run_rviz:=True` to visualize in RViz.

### Perceptor startup in 3.2

If dropped camera frames leave Isaac Perceptor hanging during startup, restart its launch file.

## H.264 and NITROS node startup

### RealSense H.264 startup order (5.1.0)

In the RealSense H.264 workflow, `isaac_ros_h264_decoder` can fail to subscribe with `failed to create accelerated channel topic` if the encoder is already publishing in the same process. Try starting the decoder before the encoder.

### Concurrent H.264 decoding and encoding (4.0.0)

Running `isaac_ros_h264_decoder` alongside `isaac_ros_h264_encoder` can intermittently leave the decoder with no output.

### DGX Spark V4L2 encoder in 4.5

On DGX Spark, `isaac_ros_h264_encoder` can fail to open the V4L2 encoder device during initialization.

### H.264 stream restart in 0.20.0 and 0.30.0 DP

In both developer previews, `isaac_ros_h264_encoder` can become unresponsive when a stopped stream starts again.

### Explicit intra-process communication in 3.0

Setting `use_intra_process_comms` explicitly to `True` in a 3.0 graph can prevent NITROS-enabled nodes from loading. [Workaround](https://nvidia-isaac-ros.github.io/troubleshooting/dev_env.html#failed-to-load-a-nitros-enabled-nodes-with-intraprocess-communication-enabled)

## Manipulation goals, planning, and gear assembly

### Stalled multi-object pick-and-place goals (4.6.0)

A stalled goal in the multi-object pick-and-place workflow can ignore cancellation and shutdown. The occupied action server can then reject subsequent goals.

### Simulated UR10e grasp planning (4.6.0)

Grasp planning for `mac_and_cheese` can return `TRAJECTORY_OPTIMIZATION_FAILURE` in the simulated UR10e pick-and-place workflow, causing the goal to abort or report partial success.

### RT-DETR object following (4.6.0)

The RT-DETR object-following workflow in `isaac_ros_manipulation` can produce unstable detections.

### Reach-policy checkpoint loading (4.6.0)

The reach policy in `isaac_ros_manipulation` can fail to run because its checkpoint fails to load.

### Gear Assembly pose-estimation test on Debian (4.6.0)

The Gear Assembly tutorial’s pose-estimation accuracy test can fail to launch on Debian installs because its call to `parse_joint_state_from_yaml()` omits the required `joint_names` argument. The robot then fails to move above the peg stand for the visual pose-error check.

### UR10e planning with Nvblox in 4.5

The UR10e `cumotion_moveit` workflow can fail to plan when Nvblox is enabled.

### Standalone cuMotion robot segmenter

Isaac ROS 4.4 lists standalone launch of `isaac_ros_cumotion_robot_segmenter` as unsupported. In 4.5, standalone launch can hang without output because it fails to create the composable node container. [Troubleshooting](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_cumotion/isaac_ros_cumotion_robot_segmenter/index.html#troubleshooting)

### Sensor depth for manipulation pose estimation in 4.5

If a manipulation workflow produces incorrect poses with ESS or FoundationStereo depth, switch the pose-estimation input to sensor depth from the RealSense or other camera.

### Simulated gear assembly in 4.5

Isaac Sim gear assembly can fail at large-gear insertion or during planning for the grasp of the second, smaller gear.

### Robotiq 2F-140 pick-and-place in 4.5

In Isaac Sim, pick-and-place with the Robotiq 2F-140 can fail to pick the mac-and-cheese object selected by `object_class: 22`.

### Thor object-following crash in 4.4

On Thor, object following can segfault in `component_container_mt` when Nvblox runs alongside GXF-based perception such as RT-DETR preprocessing or FoundationPose. [Troubleshooting](https://nvidia-isaac-ros.github.io/reference_workflows/isaac_for_manipulation/tutorials/tutorial_e2e.html#troubleshooting)

### Gear insertion segmentation output in 4.4

A NITROS publisher format mismatch can prevent the gear-insertion workflow from publishing its segmentation mask on the ROS topic.

## G1 hardware and robot-state communication

### Unitree G1 hand temperature limit (4.5.0)

On real hardware, the G1 hands can lower after several minutes of teleoperation when the motors reach their temperature limits.

### G1 GR00T robot-state timeout in 4.5

If `ros2_control_node` times out waiting for the first DDS robot-state message during G1 GR00T deployment, verify the host-to-robot network connection. Reboot both the host and the robot if needed, then rerun `setup_network.py` before relaunching.
