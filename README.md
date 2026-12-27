# ROS 2 Lyrical Luth: Zero to Hero

A hands-on, project-based learning journey from **zero ROS 2 knowledge** to **production-grade robotics engineering**.

Instead of passive tutorials, every lesson is completed interactively on its own feature branch by incrementally building **LuthBot** — a simulated differential-drive autonomous delivery robot powered by the latest ROS 2 LTS stack.

## Target Environment

| Component | Target |
| :--- | :--- |
| **OS** | Ubuntu 26.04.1 LTS (Resolute Raccoon, ARM64 / VMware Fusion) |
| **ROS 2 Distro** | **ROS 2 Lyrical Luth** (`lyrical`, LTS May 2026 – May 2031) |
| **Simulator** | **Gazebo Jetty** (`ros_gz`) |
| **Autonomy & Control** | **Nav2**, `ros2_control`, `slam_toolbox`, `robot_localization` |
| **Middleware (RMW)** | Fast DDS & **Eclipse Zenoh** (`rmw_zenoh_cpp`) |
| **Languages** | Python (`rclpy`) first, then C++ (`rclcpp`) parity |

## Repository Layout

```text
.
├── CHECKLIST.md                 # Full 19-lesson Zero-to-Hero checklist & progress tracker
├── WORKFLOW.md                  # Feature-branch learning loop & VMware ARM64 tips
├── lessons/
│   └── 00-environment-setup.md  # Lesson briefs (new lessons added progressively)
├── notes/                       # (Created by you) Your takeaways & command logs per lesson
└── ros2_ws/                     # (Created by you in Lesson 02) Your colcon workspace
```

## Quick Start

1. Read [WORKFLOW.md](./WORKFLOW.md) to understand the coach-guided feature-branch loop.
2. Track your progress in [CHECKLIST.md](./CHECKLIST.md).
3. Start your first interactive branch:
   ```bash
   git checkout lesson/00-environment-setup
   ```
   and follow [lessons/00-environment-setup.md](./lessons/00-environment-setup.md).
