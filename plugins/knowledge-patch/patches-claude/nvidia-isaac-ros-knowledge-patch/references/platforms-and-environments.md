# Platforms and environments

The 5.1.0 guidance in this file comes from batch `2026-11-nvidia-isaac-ros-release-notes`.

## Development modes and configuration migration

### Docker-optional development and dependencies

**Isaac ROS 4.1.0.**

Isaac ROS 4.1 adds Virtual Environment and Bare Metal modes for development and deployment without Docker.

**Dependency requirements for Docker-optional modes.**

Use the dependency versions and supported platform matrix for your Isaac ROS release when setting up Virtual Environment or Bare Metal mode.

### CLI-managed development environment (4.4.0)

Docker development container functionality moved from `isaac_ros_common` to the Isaac ROS CLI in 4.0. All 4.4 quickstarts, tutorials, and examples assume a CLI-managed environment, which installs the expected dependency versions. [Getting started](https://nvidia-isaac-ros.github.io/v/release-4.4/getting_started/index.html) · [Environment customization](https://nvidia-isaac-ros.github.io/v/release-4.4/concepts/dev_env/index.html)

### Legacy Docker image keys

The April 5, 2023 update consolidated the `humble` and `nav2` Docker image keys into `ros2_humble`. Use `ros2_humble` when updating configurations that select either legacy key.

### Experimental WSL2 support

The April 5, 2023 `isaac_ros_common` update introduced experimental WSL2 support.

### Package names in older launch files

Isaac ROS 4.4 renamed packages. When migrating older launch files, resolve their package references against the index for the target release.

### Package migrations in 2.0

Isaac ROS DNN Stereo Disparity becomes Isaac ROS DNN Stereo Depth, and Isaac ROS Proximity Segmentation becomes Isaac ROS Depth Segmentation. The former Isaac ROS IMU repository is removed and `isaac_ros_imu_bmi088` moves to Isaac ROS Nova.

### Legacy nvengine package removal

The June 16, 2022 update removed `isaac_ros_nvengine` from `isaac_ros_common`.

## Tested hardware, operating systems, and runtimes

### JetPack 7.2.1 and DeepStream 9.1 (5.1.0)

Isaac ROS 5.1.0 adds support for JetPack 7.2.1 and DeepStream 9.1.

### Jetson Orin, JetPack 7.2, and Isaac Sim 6.0 (4.6.0)

Isaac ROS 4.6 adds support for Jetson Orin and JetPack 7.2. Isaac Sim 6.0 is the tested and recommended simulator version. Isaac Sim 5.0 and 5.1 remain supported.

### x86_64 CUDA and driver requirements (4.6.0-update-2)

The tested `isaac_ros_common` 4.6 platform matrix for `x86_64` specifies CUDA 13.2 or newer and GPU driver 595 or newer. [Supported platforms](https://nvidia-isaac-ros.github.io/v/release-4.6/repositories_and_packages/isaac_ros_common/index.html#supported-platforms)

### Jetson Orin storage

The `isaac_ros_common` 4.6 platform matrix lists a 128 GB or larger NVMe SSD for Jetson Orin.

### Tested ROS 2 Jazzy platforms (4.4.0)

`isaac_ros_common` 4.4 was tested with ROS 2 Jazzy on the platforms below. Other GB10 systems are outside the test matrix.

- Jetson Thor T5000 or T4000 with JetPack 7.1 and at least 128 GB of NVMe SSD storage.
- x86_64 with Ubuntu 24.04, an Ampere-or-newer GPU with at least 8 GB of GPU memory, CUDA 13.0 or newer, driver 580 or newer, and at least 32 GB of available disk space.
- DGX Spark with DGX OS 7.2.3 and at least 32 GB of available disk space.

### Jetson AGX Thor and JetPack 7 support (4.0.0)

Isaac ROS 4.0 adds Jetson AGX Thor support and supports JetPack 7.0 and Ubuntu 24.04 with CUDA 13.0. It was tested with Isaac Sim 5.1.

### JetPack 6.2 and Jetson Orin Nano Super support (3.2-1)

Isaac ROS 3.2 Update 1 (`v3.2-1`) adds support for JetPack 6.2 and Jetson Orin Nano Super.

### Isaac ROS 3.2 runtime and simulator

Base 3.2 supports JetPack 6.1 and Ubuntu 22.04 with CUDA 12.6 only, and was tested with Isaac Sim 4.2. Update 3 adds Isaac Sim 4.5 support.

### Isaac ROS 3.0 runtime migration

Isaac ROS 3.0.0 supports JetPack 6.0 and Ubuntu 22.04 with CUDA 12.2 only. It drops JetPack 5.1.2, Ubuntu 20.04, and Jetson Xavier support.

### Isaac ROS 2.0 runtime and build requirements

Isaac ROS 2.0 supports JetPack 5.1.2 and Isaac Sim 2023.1.0. Its JetPack 5 workflow uses ROS 2 Humble Debian packages. Ubuntu 22.04’s CMake 3.22.1 meets the 2.0 build requirement.

### Early developer-preview platform changes

Isaac ROS 0.10.0 DP moves to ROS 2 Humble on JetPack 5.0.1 DP with Jetson Orin support and deprecates Foxy. Isaac Sim 2022.1 has Humble software-in-the-loop incompatibilities in that release. Isaac ROS 0.11.0 DP supports JetPack 5.0.2 and Isaac Sim 2022.1.1. Isaac ROS 0.20.0 DP adds Jetson Orin Nano 8 GB and 0.30.0 DP adds JetPack 5.1.1, Jetson Orin NX, and RTX 40-series GPUs on `x86_64` with CUDA 11.8.

## DGX Spark support boundaries

### DGX Spark platform support (4.1.0)

DGX Spark falls outside the supported platform set for Isaac ROS 4.1.

### DGX Spark and JetPack 7.1 support

The February 19, 2026 `isaac_ros_common` update added support for DGX Spark and JetPack 7.1.

### Platform boundaries in 4.2

Isaac ROS 4.2 adds Jetson Thor T4000 support. On DGX Spark, the Mission Dispatch and Mission Database containers and RealSense cameras are unsupported in this release.

## Simulator compatibility

### Simulator compatibility in 3.0 and 3.1

Isaac ROS 3.0.0 was tested with Isaac Sim 2023.1.1 and 3.0.1 with Isaac Sim 4.0. The 3.1 release was tested with Isaac Sim 4.1, with Isaac Perceptor workflows limited to Isaac Sim 4.0. Isaac Sim 4.2 is unsupported in 3.1.

## Package installation, dependencies, and telemetry

### Debian asset installation path in Update 1 (4.0.0)

Update 1 (`v4.0-1`) corrects the asset installation path used by the `isaac_ros_common` Debian packages.

### Inference dependencies in 3.2 updates

`isaac_ros_common` pins the CUDA 12 `libcudnn9` dependency in Update 13 and pins `tensorrt` to `10.3.0` in Update 14. Update 15 ships Perceptor asset tarballs updated for TensorRT 10.3.

### Perceptor dependency discovery in 3.2 Update 15

Perceptor’s `rosdep install` step scans the entire workspace as of Update 15 so it can resolve dependencies across packages.

### ROS apt signing key in 3.2 Update 9

Use 3.2 Update 9 or later for the `isaac_ros_common` setup with the refreshed ROS apt signing key. [ROS signing key migration](https://discourse.openrobotics.org/t/ros-signing-key-migration-guide/43937)

### Debian package coverage in 2.1

Isaac ROS 2.1 provides prebuilt Debian packages for x86 and Jetson. Build Nvblox from source for this release. Isaac ROS 3.2 Update 10 removes the Isaac ROS 2.1 buildfarm for Ubuntu 20.04 Focal.

### Jetson telemetry packages

Jetson telemetry and utilities are grouped under `isaac_ros_jetson_stats` and `isaac_ros_jetson_stats_services`.
