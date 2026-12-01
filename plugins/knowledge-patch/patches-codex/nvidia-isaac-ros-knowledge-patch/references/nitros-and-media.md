# NITROS and media

## NITROS transport and CUDA integration

### NITROS GXF retirement and CUDA streaming (4.5.0)

NITROS retires its GXF implementation and adds CUDA streaming support for NITROS messaging.

### NITROS types and bridging

In a DDS-based ROS 2 setup, NITROS provides message transport and type adaptation for hardware-accelerated pipelines at the ROS layer. The index lists `isaac_ros_nitros_type` for message types and `isaac_ros_nitros_bridge` for bridging.

### CUDA with NITROS package and message filtering

Isaac ROS 2.0 introduces CUDA with NITROS in `isaac_ros_managed_nitros`. Isaac ROS 3.0 adds `message_filter` support for CUDA with NITROS.

### CUDA with NITROS point clouds (4.1.0)

`isaac_ros_nitros` adds point-cloud support for CUDA with NITROS.

### PyNITROS input types and installation in 3.2

PyNITROS exposes CUDA with NITROS to Python for PyTorch tensors and images. Install the `isaac_ros_pynitros` Debian package from within the Isaac ROS environment.

### NITROS perception decoders in 3.0

Isaac ROS 3.0 adds NITROS decoders for FoundationPose, SegFormer, and Segment Anything in `isaac_ros_foundationpose`, `isaac_ros_segformer`, and `isaac_ros_segment_anything`, respectively. `isaac_ros_rtdetr` adds NITROS support for SyntheticaDETR models.

## NITROS Bridge compatibility

### NITROS Bridge platform support

The 2.0 NITROS Bridge adds ROS 1 Noetic support and requires x86 with a discrete GPU. Isaac ROS 3.0 adds Jetson support for the bridge, with ROS 1 Noetic unsupported on Ubuntu 22.04. Isaac ROS 3.0.1 adds Isaac Sim support to the bridge.

### Isaac Sim NITROS Bridge and object following (4.0.0)

In 4.0.0, NITROS Bridge topics from Isaac Sim 5.1 can fail to arrive over DDS, interrupting the simulated object-following tutorial. Update 1 (`v4.0-1`) fixes the bridge communication by adding `--pid=host` to the Docker arguments.

## Graph loading

### Explicit intra-process communication in 3.0

Setting `use_intra_process_comms` explicitly to `True` in a 3.0 graph can prevent NITROS-enabled nodes from loading. [Workaround](https://nvidia-isaac-ros.github.io/troubleshooting/dev_env.html#failed-to-load-a-nitros-enabled-nodes-with-intraprocess-communication-enabled)

## H.264 codecs and shutdown

### Native V4L2 H.264 codecs (4.5.0)

`isaac_ros_compression` adds native V4L2 H.264 encoding and decoding, supports dynamic image sizes, and revises codec QoS settings.

### H.264 codec platforms in 2.0

Isaac ROS 2.0 includes H.264 decoder support on `aarch64` and encoder support on `x86_64`.

### Thor H.264 encoder shutdown (2026-11-nvidia-isaac-ros-release-notes)

When upgrading `isaac_ros_h264_encoder` to 5.1.0 on Jetson Thor, remove the `LD_PRELOAD` workaround for the VPI shutdown crash.
