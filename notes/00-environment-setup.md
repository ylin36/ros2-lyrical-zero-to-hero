# Lesson 00 — Environment Setup Notes

- **Date:** 2026-12-27
- **Branch:** `lesson/00-environment-setup`
- **System:** Ubuntu 26.04.1 LTS (`resolute`, ARM64 / VMware Fusion)

## Installation Summary

- Verified UTF-8 locale and enabled Ubuntu `universe` repository
- Installed official `ros2-apt-source (1.3.0~resolute)` using the redirect-based `curl` lookup from the official ROS 2 Lyrical Luth guide
- Installed `ros-dev-tools` and `ros-lyrical-desktop`
- Added `source /opt/ros/lyrical/setup.bash` to `~/.bashrc`

## Environment Verification (`printenv | grep -i ROS`)

```text
ROS_VERSION=2
ROS_PYTHON_VERSION=3
AMENT_PREFIX_PATH=/opt/ros/lyrical
CMAKE_PREFIX_PATH=/opt/ros/lyrical/opt/gz_math_vendor:/opt/ros/lyrical/opt/gz_utils_vendor:/opt/ros/lyrical/opt/gz_cmake_vendor
ROS_AUTOMATIC_DISCOVERY_RANGE=SUBNET
PYTHONPATH=/opt/ros/lyrical/opt/gz_math_vendor/lib/python:/opt/ros/lyrical/lib/python3.14/site-packages
ROS_APT_SOURCE_VERSION=1.3.0
LD_LIBRARY_PATH=/opt/ros/lyrical/opt/gz_math_vendor/lib:/opt/ros/lyrical/opt/gz_utils_vendor/lib:/opt/ros/lyrical/opt/rviz_ogre_vendor/lib:/opt/ros/lyrical/lib/aarch64-linux-gnu:/opt/ros/lyrical/opt/gz_cmake_vendor/lib:/opt/ros/lyrical/lib
PATH=/opt/ros/lyrical/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
ROS_DISTRO=lyrical
```

## Diagnostics & Smoke Tests

- **`ros2 doctor`:** All 5 checks passed
- **Cross-language pub/sub:** `demo_nodes_cpp talker` ↔ `demo_nodes_py listener` communicated smoothly (peer-to-peer DDS discovery without a central broker)
- **GUI rendering:** `turtlesim_node` + `turtle_teleop_key` ran smoothly natively on VMware Fusion ARM64 **without** needing `LIBGL_ALWAYS_SOFTWARE=1`

## Key Takeaways

1. ROS 2 Lyrical Luth installs under `/opt/ros/lyrical` (the **underlay**); sourcing `setup.bash` wires `PATH`, `LD_LIBRARY_PATH`, `PYTHONPATH` (Python 3.14), and `AMENT_PREFIX_PATH`.
2. Nodes discover each other peer-to-peer over DDS (`ROS_AUTOMATIC_DISCOVERY_RANGE=SUBNET` by default) with zero central broker, seamlessly bridging C++ and Python.
3. `ROS_DOMAIN_ID` isolates ROS 2 networks by offsetting DDS UDP ports (useful when sharing a network or running multiple isolated stacks).
