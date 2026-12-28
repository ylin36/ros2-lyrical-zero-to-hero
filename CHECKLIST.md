# ROS 2 Lyrical Luth — Zero to Hero Checklist

Building **LuthBot**, a simulated differential-drive autonomous delivery robot on **Ubuntu 26.04 LTS (ARM64)** with **ROS 2 Lyrical Luth**, **Gazebo Jetty**, **Nav2**, and **Eclipse Zenoh**.

## Progress Overview

| Phase | Focus | Lessons | Status |
| :--- | :--- | :--- | :--- |
| **Phase 0** | Ground Zero & Toolchain | `00` – `01` | In Progress |
| **Phase 1** | Core ROS 2 Programming (Python → C++) | `02` – `07` | Not Started |
| **Phase 2** | Robot Modeling, Transforms & Simulation | `08` – `10` | Not Started |
| **Phase 3** | Control, Perception, SLAM & Autonomy | `11` – `14` | Not Started |
| **Phase 4** | Production Engineering ("Hero" Level) | `15` – `18` | Not Started |

---

## Phase 0: Ground Zero & Toolchain

### Lesson 00 — Environment Setup (`lesson/00-environment-setup`)
- [x] Verify UTF-8 locale and enable Ubuntu `universe` repository
- [x] Register official ROS 2 apt repository using `ros-apt-source`
- [x] Install `ros-lyrical-desktop` and `ros-dev-tools`
- [x] Configure `~/.bashrc` to source `/opt/ros/lyrical/setup.bash`
- [x] Verify installation with `ros2 doctor` and `ros2 doctor --report` (Lyrical adds Actions, Services, and Environment checks)
- [x] Run `demo_nodes_cpp talker` and `demo_nodes_py listener` across two terminals
- [x] Launch and drive `turtlesim` (`turtlesim_node` + `turtle_teleop_key`)
- [ ] Experiment with `ROS_DOMAIN_ID` isolation (mismatch vs. match)
- [x] Configure GitHub check-in workflow (via GitHub OAuth / `gh`)
- [x] Deliverable: commit `notes/00-environment-setup.md` with environment outputs and 3 takeaways

### Lesson 01 — ROS 2 CLI & Computation Graph (`lesson/01-ros2-cli-and-graph`)
- [ ] Master `ros2 node`, `topic` (incl. multi-topic `ros2 topic bw`), `service` (incl. `ros2 service info --verbose`), `action`, `param`, and `interface`
- [ ] Drive `turtlesim` purely via CLI (`topic pub`, `service call`, `action send_goal`, `param set`)
- [ ] Inspect live computation graph with `rqt_graph`
- [ ] Record, inspect, and replay MCAP bags using `ros2 bag` (incl. Lyrical's circular recording and service-controlled recording)
- [ ] Deliverable: commit `notes/01-ros2-cli-and-graph.md` with CLI cheat sheet & observations

---

## Phase 1: Core ROS 2 Programming (Python First, Then C++ Parity)

### Lesson 02 — Workspaces & Packages (`lesson/02-workspaces-and-packages`)
- [ ] Understand underlay (`/opt/ros/lyrical`) vs. overlay (`ros2_ws`) sourcing order
- [ ] Create `ros2_ws/src`
- [ ] Scaffold `ament_python` package `luthbot_core`
- [ ] Inspect `package.xml`, `setup.py`, and `setup.cfg`
- [ ] Build with `colcon build --symlink-install`
- [ ] Understand `rosdep` dependency checking and sourcing `install/setup.bash`
- [ ] Deliverable: working `luthbot_core` package built cleanly in `ros2_ws`

### Lesson 03 — Nodes, Topics, Pub/Sub & QoS (`lesson/03-nodes-topics-pubsub`)
- [ ] Write OOP `rclpy.node.Node` classes in `luthbot_core`
- [ ] Build a simulated battery/odometry publisher and a telemetry subscriber
- [ ] Use timers and structured ROS 2 logging (`get_logger()`)
- [ ] Explore **QoS profiles** (Reliability, Durability, History, Depth — `SensorDataQoS` vs. transient-local latched state)
- [ ] Intentionally trigger a QoS incompatibility mismatch, observe it, and fix it
- [ ] Deliverable: verified pub/sub pair with explicit QoS profiles & notes

### Lesson 04 — Custom Interfaces (`lesson/04-custom-interfaces`)
- [ ] Create dedicated `ament_cmake` package `luthbot_interfaces`
- [ ] Author `RobotStatus.msg`, `SetMode.srv`, and `NavigateDistance.action`
- [ ] Configure `rosidl_generate_interfaces` in `CMakeLists.txt` and `package.xml`
- [ ] Verify generated types with `ros2 interface show`
- [ ] Use custom interfaces inside `luthbot_core`
- [ ] Deliverable: `luthbot_interfaces` compiled and imported cleanly

### Lesson 05 — Services & Parameters (`lesson/05-services-and-parameters`)
- [ ] Build synchronous/async Service server and client (`SetMode` / emergency stop)
- [ ] Declare typed Parameters with `ParameterDescriptor` and numeric/array range bounds (ROS 2 Lyrical adds array bounds checking in `rclcpp`)
- [ ] Handle live reconfiguration via `add_on_set_parameters_callback`
- [ ] Load configuration from YAML parameter files using Lyrical's typed YAML annotations (`--ros-args --params-file`) and practice multi-parameter `ros2 param` CLI commands (`get` across nodes / multi-get-set)
- [ ] Deliverable: configurable node with service interface and YAML parameter file

### Lesson 06 — Actions, Executors & Callback Groups (`lesson/06-actions-and-executors`)
- [ ] Implement Action server and client (`NavigateDistance`) with goal validation, feedback, cancellation, and result
- [ ] Compare `SingleThreadedExecutor`, `MultiThreadedExecutor`, and Lyrical's `EventsCBGExecutor` (`rclcpp`)
- [ ] Use `MutuallyExclusiveCallbackGroup` vs. `ReentrantCallbackGroup` to avoid deadlocks
- [ ] Explore ROS 2 Lyrical's `AsyncNode` (`rclpy`) for native Python `asyncio` support
- [ ] Deliverable: cancellable action workflow with documented concurrency behavior

### Lesson 07 — Launch Files, C++ Nodes & Composition (`lesson/07-launch-and-cpp-nodes`)
- [ ] Author Python and YAML Launch files (multi-node bringup, namespaces, remappings, launch arguments, YAML params, event handlers)
- [ ] Create C++ (`ament_cmake` / `rclcpp`) package `luthbot_cpp`
- [ ] Port a core node to C++ and build with `--parallel-workers 2`
- [ ] Build a composable node using `rclcpp_components` (intra-process zero-copy comms), explore `EventsCBGExecutor`, and inspect Lyrical's zero-copy `rosidl::Buffer<uint8_t>` publishing API using `--parallel-workers 2`
- [ ] Deliverable: single launch file bringing up Python + C++ composable nodes

---

## Phase 2: Robot Modeling, Transforms & Simulation

### Lesson 08 — `tf2` Coordinate Frames (`lesson/08-tf2-coordinate-frames`)
- [ ] Learn REP-103 (right-handed ENU, meters/radians) and REP-105 (`map` → `odom` → `base_link`)
- [ ] Write static and dynamic `tf2` broadcasters (`StaticTransformBroadcaster`, `TransformBroadcaster`)
- [ ] Query transforms using `Buffer` and `TransformListener`
- [ ] Inspect TF trees with `tf2_tools view_frames` and `tf2_echo`
- [ ] Deliverable: verified TF chain with frame math validated via CLI

### Lesson 09 — URDF, Xacro & RViz2 (`lesson/09-urdf-xacro-rviz2`)
- [ ] Create `luthbot_description` package
- [ ] Model **LuthBot** in modular URDF/Xacro (chassis, driven wheels, caster, 2D LiDAR, RGB camera, IMU)
- [ ] Define visual, collision, and inertial tags properly
- [ ] Run `robot_state_publisher` (supports robot description via parameter or topic in Lyrical) and `joint_state_publisher_gui`
- [ ] Visualize in RViz2 and save a reusable `.rviz` configuration
- [ ] Deliverable: clean, articulated LuthBot model in RViz2 with zero TF errors

### Lesson 10 — Gazebo Jetty Simulation (`lesson/10-gazebo-jetty-simulation`)
- [ ] Install `ros-lyrical-ros-gz` (**Gazebo Jetty**)
- [ ] Create `luthbot_sim` package with a custom SDF world
- [ ] Spawn LuthBot into Gazebo Jetty
- [ ] Configure `ros_gz_bridge` YAML (`/clock`, `/cmd_vel`, `/odom`, `/scan`, `/camera/image`, `/imu`)
- [ ] Enforce `use_sim_time:=true` across ROS nodes
- [ ] Teleoperate with `teleop_twist_keyboard` and inspect live sensors in RViz2
- [ ] Deliverable: drivable simulated LuthBot streaming all sensor topics to ROS 2

---

## Phase 3: Control, Perception, SLAM & Autonomous Navigation

### Lesson 11 — `ros2_control` (`lesson/11-ros2-control`)
- [ ] Add `<ros2_control>` tags and `gz_ros2_control` hardware plugin to LuthBot
- [ ] Configure `controller_manager` YAML (`joint_state_broadcaster`, `diff_drive_controller`)
- [ ] Inspect controller states via `ros2 control` CLI
- [ ] Drive LuthBot through `ros2_control`
- [ ] Deliverable: `diff_drive_controller` active and publishing `/odom` + TF

### Lesson 12 — Perception & Sensor Fusion (`lesson/12-perception-and-sensor-fusion`)
- [ ] Create `luthbot_perception` package
- [ ] Process `sensor_msgs/LaserScan` for reactive obstacle detection and safety stop
- [ ] Process camera images with `cv_bridge` and `image_transport` (marker/color detection)
- [ ] Fuse wheel odometry and IMU into `/odometry/filtered` with `robot_localization` (`ekf_node`)
- [ ] Deliverable: live obstacle detector, vision node, and EKF odometry fusion

### Lesson 13 — SLAM Mapping (`lesson/13-slam-mapping`)
- [ ] Install and configure `slam_toolbox` (online async mode)
- [ ] Drive LuthBot around your Gazebo world to build a 2D occupancy grid map
- [ ] Tune key SLAM parameters (resolution, loop closure, scan matching)
- [ ] Save `.yaml` and `.pgm` map files using `map_saver_cli`
- [ ] Deliverable: clean saved map ready for Nav2 localization

### Lesson 14 — Nav2 Autonomous Navigation (`lesson/14-nav2-autonomous-navigation`)
- [ ] Install `ros-lyrical-navigation2` and `ros-lyrical-nav2-bringup`
- [ ] Create `luthbot_navigation` package (AMCL, global/local costmaps, planners, controllers, recovery behaviors)
- [ ] Send 2D Nav Goals from RViz2 and observe path planning & obstacle avoidance
- [ ] Build a Python waypoint patrol node using the **Nav2 Simple Commander API** (`BasicNavigator`)
- [ ] Deliverable: LuthBot autonomously navigating multi-waypoint routes in Gazebo

---

## Phase 4: Production Engineering ("Hero" Level)

### Lesson 15 — Lifecycle Nodes & Diagnostics (`lesson/15-lifecycle-and-diagnostics`)
- [ ] Convert core safety/mission nodes into Managed Lifecycle Nodes (`configure` / `activate` / `deactivate` / `cleanup`)
- [ ] Orchestrate state transitions via `launch_ros` lifecycle events
- [ ] Publish node health telemetry using `diagnostic_updater`
- [ ] Implement a `cmd_vel` watchdog safety stop
- [ ] Deliverable: lifecycle-managed safety layer with live diagnostics

### Lesson 16 — Middleware Deep Dive: Fast DDS vs. Eclipse Zenoh (`lesson/16-middleware-zenoh-and-networking`)
- [ ] Install `ros-lyrical-rmw-zenoh-cpp`
- [ ] Run the Zenoh router (`ros2 run rmw_zenoh_cpp rmw_zenohd`)
- [ ] Benchmark and compare Fast DDS vs. **Eclipse Zenoh** (`RMW_IMPLEMENTATION=rmw_zenoh_cpp`)
- [ ] Configure discovery range, domain ID, and multi-machine routing concepts
- [ ] Deliverable: middleware comparison report in `notes/16-middleware-zenoh-and-networking.md`

### Lesson 17 — Testing, CI & Debugging (`lesson/17-testing-ci-and-debugging`)
- [ ] Add `pytest` unit tests in `luthbot_core`
- [ ] Add `gtest` unit tests in `luthbot_cpp`
- [ ] Add a `launch_testing` integration test
- [ ] Run `colcon test`, `colcon test-result --verbose`, and `ament_lint`
- [ ] Debug a recorded issue from an MCAP bag file
- [ ] Add `.github/workflows/ci.yml` for GitHub Actions CI
- [ ] Deliverable: green local tests and passing GitHub Actions workflow

### Lesson 18 — Capstone: Autonomous Multi-Stop Delivery (`lesson/18-capstone-autonomous-delivery`)
- [ ] Create `luthbot_bringup` for single-command full-stack launch (Gazebo Jetty + `ros2_control` + EKF + Nav2 + perception + lifecycle + diagnostics)
- [ ] Implement autonomous multi-stop delivery mission (behavior tree / state machine) with obstacle and cancel recovery
- [ ] Document final architecture diagram and demo instructions in `README.md`
- [ ] Deliverable: end-to-end LuthBot autonomous delivery demo running from one launch command
