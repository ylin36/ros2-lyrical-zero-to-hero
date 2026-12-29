# Lesson 01 — ROS 2 CLI & Computation Graph

**Branch:** `lesson/01-ros2-cli-and-graph`
**Phase:** 0 — Ground Zero & Toolchain
**Official References (ROS 2 Lyrical Luth):**
- [Introducing Turtlesim](https://docs.ros.org/en/lyrical/Get-Started/Introducing-Turtlesim/Introducing-Turtlesim.html)
- [Understanding Nodes](https://docs.ros.org/en/lyrical/ROS-Framework/nodes/Working-with-nodes/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html)
- [Understanding Topics](https://docs.ros.org/en/lyrical/ROS-Framework/interfaces/topics/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html)
- [Understanding Services](https://docs.ros.org/en/lyrical/ROS-Framework/interfaces/services/Working-with-services/Understanding-ROS2-Services/Understanding-ROS2-Services.html)
- [Understanding Parameters](https://docs.ros.org/en/lyrical/ROS-Framework/parameters/Working-with-parameters/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html)
- [Understanding Actions](https://docs.ros.org/en/lyrical/ROS-Framework/interfaces/actions/Working-with-actions/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html)
- [Recording and Playing Back Data (`ros2 bag`)](https://docs.ros.org/en/lyrical/ROS-Framework/interfaces/Working-with-interfaces/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html)

> Every command below was verified against the installed **ROS 2 Lyrical Luth** CLI (`turtlesim_msgs`, `ros2 service info --verbose`, multi-topic `ros2 topic bw`, multi-param `ros2 param get`/`set --atomic`, and circular `ros2 bag record`). Run every command yourself and watch what happens in `turtlesim`!

## Objective

Master the ROS 2 CLI introspection and control tools before writing a single line of robot code. By the end of this lesson, you'll be able to inspect any running ROS 2 system, drive `turtlesim` purely from the terminal, visualize its live computation graph with `rqt_graph`, and record/replay MCAP flight-recorder bags with `ros2 bag`.

---

## Mental Model: The ROS 2 Computation Graph

Think of a robot as a distributed network of small, focused programs (**nodes**) talking over named channels:

| Primitive | Pattern | Best For | Example in `turtlesim` |
| :--- | :--- | :--- | :--- |
| **Node** | Single-purpose process/unit | Modularizing sensors, planning, control, UI | `/turtlesim`, `/teleop_turtle` |
| **Topic** | One-way many-to-many stream (pub/sub) | Continuous sensor data, velocity commands, telemetry | `/turtle1/cmd_vel`, `/turtle1/pose` |
| **Service** | Request → Response (RPC) | Fast, one-shot queries or state changes | `/spawn`, `/clear` |
| **Action** | Goal → Feedback stream → Result (cancellable) | Long-running tasks that might take seconds or be aborted | `/turtle1/rotate_absolute` |
| **Parameter** | Per-node typed key/value config | Runtime tuning without recompiling or restarting | `background_r`, `background_g`, `background_b` |
| **Interface** | Strongly typed `.msg` / `.srv` / `.action` schema | Contract shared across Python & C++ nodes | `geometry_msgs/msg/Twist`, `turtlesim_msgs/srv/Spawn` |

---

## Playground Setup (Keep Open)

Open **two terminal tabs** and leave these running while you run Steps 1–6 in a **third terminal tab**:

```bash
# Terminal 1 — simulated 2D robot
ros2 run turtlesim turtlesim_node
```

```bash
# Terminal 2 — keyboard teleop publisher
ros2 run turtlesim turtle_teleop_key
```

---

## Step 1 — Inspect Nodes (`ros2 node`) & Visualize the Graph (`rqt_graph`)

In **Terminal 3**:

```bash
ros2 node list
ros2 node info /turtlesim
```

Now launch the live visual graph (you can open it in a 4th terminal tab so Terminal 3 stays free):

```bash
ros2 run rqt_graph rqt_graph
```

**Bonus experiment — Node Remapping:** Start a *second* `turtlesim` window with a different node name so it doesn't collide with `/turtlesim`, then re-run `ros2 node list` and click the refresh icon in `rqt_graph`:

```bash
ros2 run turtlesim turtlesim_node --ros-args --remap __node:=my_turtle
```

*(Press `Ctrl+C` in the extra window when you're done.)*

### What this does & why
- **`ros2 node list` / `info`:** Shows every active node on your `ROS_DOMAIN_ID`, plus all its Subscribers, Publishers, Service Servers/Clients, and Action Servers/Clients. Behind the scenes, the CLI spawns a lightweight background **`ros2 daemon`** that caches DDS discovery so repeated CLI queries return instantly instead of waiting seconds to rediscover the graph every time.
- **`ros2 run rqt_graph rqt_graph`:** Draws the live computation graph — ovals are nodes, arrows are topics. Seeing the graph makes wiring bugs (misspelled topic names, missing subscribers) jump right off the screen.
- **Why `--ros-args --remap __node:=my_turtle` matters:** Remapping lets you launch multiple instances of the *exact same binary* (e.g., two cameras or two identical robots) under distinct names and topics without editing or recompiling source code.

---

## Step 2 — Topics & Interfaces (`ros2 topic`, `ros2 interface`)

Inspect what topics exist and their message types:

```bash
ros2 topic list -t
ros2 topic info /turtle1/cmd_vel --verbose
ros2 interface show geometry_msgs/msg/Twist
```

Watch live messages, rate, and **Lyrical's multi-topic bandwidth monitor** (tap arrow keys in Terminal 2 so messages flow on `/turtle1/cmd_vel` if you want to see it too):

```bash
ros2 topic echo /turtle1/pose
# Press Ctrl+C after a moment

ros2 topic hz /turtle1/pose
# Press Ctrl+C after a moment

ros2 topic bw /turtle1/pose /turtle1/color_sensor
# Press Ctrl+C after a moment
```

Now drive the turtle **purely from the CLI** — no keyboard teleop needed:

```bash
# Publish a single command (--once)
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.8}}"

# Stream continuously at 1 Hz so the turtle drives in a circle (Ctrl+C to stop)
ros2 topic pub --rate 1 /turtle1/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.8}}"
```

### What this does & why
- **`-t` (type) and `--verbose`:** `-t` appends each topic's message type (`[geometry_msgs/msg/Twist]`). `--verbose` exposes every publisher/subscriber node, its namespace, GUID, and **QoS profile** (reliability, durability, history) — the #1 command you'll reach for when two nodes refuse to communicate in Lesson 03.
- **Why `Twist` has 6 axes (`linear.x/y/z`, `angular.x/y/z`) for a 2D turtle:** ROS standardizes velocity on a single 3D rigid-body message type (`geometry_msgs/msg/Twist`) so the same teleop, joystick, and Nav2 tools work identically on 2D ground robots, drones, and submarines. A 2D diff-drive turtle simply reads `linear.x` (forward) and `angular.z` (turn rate).
- **Multi-topic `ros2 topic bw`:** In ROS 2 Lyrical, `ros2 topic bw` accepts **multiple topic names** in one command (or `--all`) so you can spot bandwidth hogs without opening ten terminals.
- **`--once` vs. `--rate 1`:** `--once` publishes a single message and exits (great for nudging or smoke-testing); `--rate 1` loops at 1 Hz (matching real controllers that expect steady command streams).

---

## Step 3 — Services (`ros2 service`) & `turtlesim_msgs`

Inspect services and the Lyrical `--verbose` service info output:

```bash
ros2 service list -t
ros2 service info /spawn --verbose
ros2 interface show turtlesim_msgs/srv/Spawn
```

Spawn a second turtle and clear the background lines:

```bash
ros2 service call /spawn turtlesim_msgs/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.2, name: 'turtle2'}"
ros2 service call /clear std_srvs/srv/Empty
```

### What this does & why
- **Why services differ from topics:** Topics are fire-and-forget streams. Services are **Request → Response (RPC)** — ideal for rare, discrete operations where the caller needs confirmation ("did the turtle spawn? what name was assigned?").
- **Reading `.srv` files:** Notice the `---` divider in `ros2 interface show turtlesim_msgs/srv/Spawn`. Everything **above** `---` is the request; everything **below** `---` is the response.
- **Why `turtlesim_msgs` is a separate package from `turtlesim`:** In ROS 2 Lyrical, message/service/action definitions live in `turtlesim_msgs` instead of inside the `turtlesim` implementation package. Decoupling interfaces from code keeps dependency trees lightweight and lets other nodes talk to `turtlesim` without pulling in Qt/GUI dependencies — the exact pattern you'll build in Lesson 04 (`luthbot_interfaces`).
- **Lyrical's `ros2 service info --verbose`:** Prints node name, namespace, service type, type hash, GUIDs, and QoS profiles for every server and client on that service.

---

## Step 4 — Parameters (`ros2 param`) — Lyrical Multi-Param & Atomic CLI

Inspect `/turtlesim`'s parameters, including Lyrical's **multi-parameter get** and **cross-node query**:

```bash
ros2 param list
ros2 param get /turtlesim background_r background_g background_b
ros2 param get use_sim_time
```

Change the simulator's background color **atomically** in a single call:

```bash
ros2 param set /turtlesim background_r 150 background_g 50 background_b 200 --atomic
```

Dump the node's live config to YAML:

```bash
ros2 param dump /turtlesim
```

### What this does & why
- **Why parameters exist:** Hard-coding speeds, PID gains, or sensor rates forces a recompile/restart for every tweak. Parameters expose typed per-node settings editable live at runtime.
- **Lyrical multi-param `get`:** Passing multiple names after `<node_name>` fetches them all in one call. Passing **only one argument** (e.g., `ros2 param get use_sim_time`) queries that parameter across **all running nodes** — hugely useful when checking whether every node in a Gazebo simulation agrees on `use_sim_time:=true`.
- **Why `--atomic` matters:** Under the hood, `--atomic` calls the `SetParametersAtomically` service so **either all parameters apply together or none change**. That prevents half-updated, inconsistent robot states (like changing max speed without updating its matching acceleration limit).
- **`ros2 param dump`:** Exports a node's exact live state as YAML — the format you'll save into config files and load with `--params-file` in Lesson 05.

---

## Step 5 — Actions (`ros2 action`) — Long-Running Preemptable Goals

Inspect the rotation action exposed by `/turtlesim`:

```bash
ros2 action list -t
ros2 action info /turtle1/rotate_absolute
ros2 interface show turtlesim_msgs/action/RotateAbsolute
```

Send a goal with live feedback streaming:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim_msgs/action/RotateAbsolute "{theta: 1.57}" --feedback
```

**Play & cancel it!** Send a big rotation and press `Ctrl+C` halfway through to watch clean preemption/cancellation:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim_msgs/action/RotateAbsolute "{theta: -1.57}" --feedback
```

### What this does & why
- **Why actions exist:** A service blocks until done and gives zero progress updates. Actions are built on top of ROS primitives under the hood (**goal service + result service + cancel service + feedback topic + status topic**) so a client can track progress, reject bad goals, and **cancel mid-flight**. That's why Nav2 uses actions for "drive to waypoint."
- **Reading `.action` files:** Two `---` dividers split the schema into three parts: **Goal** (sent by client), **Result** (returned when finished), and **Feedback** (streamed periodically while executing).
- **Radians, not degrees:** `1.57 ≈ π/2` radians = 90° counterclockwise (ROS strictly uses SI units: meters and radians — REP-103!).

---

## Step 6 — Record, Inspect & Replay with `ros2 bag` (MCAP + Lyrical Circular Logging)

Store bags in `/tmp/ros2_bags` so large binary recordings stay out of the Git repository:

```bash
mkdir -p /tmp/ros2_bags && cd /tmp/ros2_bags
ros2 bag record -o turtle_drive --topics /turtle1/cmd_vel /turtle1/pose
```

Switch to **Terminal 2** (`turtle_teleop_key`) and drive the turtle around for ~10 seconds, then press **`Ctrl+C`** in Terminal 3 to stop recording.

Inspect the saved MCAP bag, clear the screen, and replay your exact drive:

```bash
ros2 bag info turtle_drive
ros2 service call /clear std_srvs/srv/Empty
ros2 bag play turtle_drive
```

*(Tip: while playing back, press `Spacebar` to pause/resume!)*

**Lyrical circular "dashcam" recording experiment:** Record 5-second chunks while keeping only the newest 2 files (let it run ~15 seconds, press `Ctrl+C`, then inspect the folder):

```bash
ros2 bag record -o turtle_ring --max-bag-duration 5 --max-bag-files 2 --topics /turtle1/pose
ls -la turtle_ring
```

### What this does & why
- **Robot flight recorder:** `ros2 bag` captures real topic messages with exact timestamps so you can reproduce bugs offline, replay sensor logs against new perception code, and run regression tests without needing the physical robot.
- **Why MCAP is the default:** MCAP (`.mcap`) is the modern, self-describing, high-throughput recording format used across ROS 2 Lyrical (faster, better indexed, and easier to share than legacy SQLite3 `.db3`).
- **Why Lyrical requires `--topics`:** Modern `ros2 bag record` supports recording `--topics`, `--services`, and `--actions` together in a single bag, so bare positional topic names were removed to avoid ambiguity.
- **Why `--max-bag-duration` + `--max-bag-files` matter:** Production robots run for hours or days. Circular logging acts like a car dashcam — automatically rotating files and deleting the oldest segment so onboard SSDs never fill up. *(Note: `--max-bag-files` requires either `--max-bag-duration` or `--max-bag-size`.)*

---

## Done When (Deliverable & Check-In)

1. Confirm you are on the Lesson 01 branch:
   ```bash
   cd /home/liny/git/ros2 && git branch --show-current
   # Expected: lesson/01-ros2-cli-and-graph
   ```
2. Create `notes/01-ros2-cli-and-graph.md` (or share your observations/takeaways in chat and I'll check it in via GitHub OAuth!) containing:
   - Your personal quick-reference CLI cheat sheet (the commands you'll actually reach for)
   - One interesting output you saw (e.g., `ros2 service info /spawn --verbose`, `ros2 topic bw`, or `ros2 bag info`)
   - **1 sentence each in your own words** distinguishing **Topic**, **Service**, **Action**, and **Parameter**
3. Check off Lesson 01 items in `CHECKLIST.md`.
4. Commit, push to `lesson/01-ros2-cli-and-graph`, and merge into `main` via PR (or tell me you're ready and I'll publish & merge it via GitHub OAuth).
5. Move on to **Lesson 02 — Workspaces & Packages** (`lesson/02-workspaces-and-packages`)!
