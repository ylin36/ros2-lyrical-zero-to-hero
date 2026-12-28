# Lesson 00 — Environment Setup (ROS 2 Lyrical Luth)

**Branch:** `lesson/00-environment-setup`
**Phase:** 0 — Ground Zero & Toolchain
**Official Reference:** [Installing on Ubuntu (deb packages) — ROS 2 Lyrical](https://docs.ros.org/en/lyrical/Get-Started/Installation/Ubuntu-Install-Debs.html)

> Run every command yourself in your Ubuntu terminal. Commands below follow the official ROS 2 Lyrical Luth documentation as closely as possible. Take your time to understand *what* each command does and *why* it matters — paste outputs or ask questions whenever something surprises you.

## Objective

Install **ROS 2 Lyrical Luth** (`lyrical`, the May 2026 LTS release) on your Ubuntu 26.04.1 LTS (ARM64) VM, verify cross-language pub/sub and GUI rendering, test `ROS_DOMAIN_ID` network isolation, and make sure Git push works smoothly from your terminal.

## Key Concepts

- **ROS 2 Distribution (`lyrical`):** Every ROS 2 release targets a specific Ubuntu release so binaries match system libraries. Ubuntu 26.04 (`resolute`) pairs natively with **ROS 2 Lyrical Luth** (5-year LTS until May 2031).
- **Underlay (`/opt/ros/lyrical/setup.bash`):** Sourcing this script populates your shell environment (`PATH`, `LD_LIBRARY_PATH`, `PYTHONPATH`, `ROS_DISTRO`, `AMENT_PREFIX_PATH`) with ROS 2 tools and core packages.
- **`ROS_DOMAIN_ID`:** An integer (`0`–`101` recommended on Linux) that partitions ROS 2 discovery traffic into isolated virtual networks using distinct UDP ports.
- **`ros2 doctor` / `ros2 doctor --report`:** Built-in diagnostic tool that inspects your OS, network multicast support, middleware, and installed ROS packages (in Lyrical, `--report` also inspects Actions, Services, and Environment variables).

---

## Step 1 — Set Up Your System: Locale & Ubuntu Universe

First, configure a UTF-8 locale:

```bash
locale  # check for UTF-8
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
locale  # verify settings
```

Then ensure the Ubuntu `universe` repository is enabled:

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

### What this does & why
- **Why UTF-8 matters:** ROS 2's CLI tools, Python client library (`rclpy`), C++ logging, and DDS message code generators all assume UTF-8 text encoding. Minimal VMs and containers sometimes default to `C` or `POSIX` (ASCII-only), which leads to cryptic encoding errors during builds or when running `ros2` commands.
- **Why the `universe` repository:** Ubuntu splits packages into `main` (Canonical-supported core) and `universe` (community-maintained). ROS 2 relies heavily on scientific, math, vision, and networking libraries — such as Eigen, OpenCV, Boost, and DDS/Zenoh dependencies — that live in `universe`.
- **Command breakdown:**
  - `locale`: Prints your current character encoding settings (run before and after to confirm UTF-8 is active).
  - `locales`: Installs the tools needed to generate and configure language/encoding locales.
  - `locale-gen en_US en_US.UTF-8`: Compiles the `en_US.UTF-8` locale definition on your system.
  - `update-locale ...`: Persists `LC_ALL` and `LANG` in `/etc/default/locale` for future login sessions.
  - `export LANG=en_US.UTF-8`: Applies the change immediately in your *current* terminal tab without logging out.
  - `software-properties-common`: Provides the `add-apt-repository` helper command.
  - `add-apt-repository universe`: Enables Ubuntu's `universe` package channel in apt.

---

## Step 2 — Install the Official `ros2-apt-source` Package

Follow the exact official ROS 2 Lyrical snippet to register the ROS repositories and signing key:

```bash
sudo apt update && sudo apt install curl -y
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
echo "Latest ros-apt-source version: ${ROS_APT_SOURCE_VERSION}"
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```

### What this does & why
- **Why we need an external apt source:** ROS 2 releases ship on their own cadence and live on `packages.ros.org`, not in Ubuntu's default repositories. Historically, you had to manually download GPG signing keys and write `/etc/apt/sources.list.d/` entries (and manually fix them whenever keys rotated).
- **Why `ros2-apt-source` is the modern way:** Installing this tiny `.deb` package configures both the repository URL and the cryptographic GPG signing key, *and* lets `apt upgrade` keep the repo key/config up to date automatically.
- **Line-by-line & flag breakdown:**
  - `curl -fsSL -o /dev/null -w '%{url_effective}' ...`: Uses GitHub's HTTP redirect instead of the JSON API (which avoids GitHub's 60 req/hr unauthenticated API rate limit!):
    - `-f` — fail on HTTP errors instead of returning an error page silently.
    - `-s` — silent mode (hides progress meter).
    - `-S` — still print an error message if `-f` fails.
    - `-L` — follow HTTP redirects (`.../releases/latest` redirects to `.../releases/tag/X.Y.Z`).
    - `-o /dev/null` — discard the HTML response body because we only want the final redirected URL.
    - `-w '%{url_effective}'` — print the final effective URL after redirects.
  - `| awk -F/ '{print $NF}'`: Splits that URL by `/` and prints the last field (`$NF`) — the exact latest release tag version.
  - `echo "Latest ros-apt-source version: ..."`: Sanity check! Always confirm the version string isn't empty before downloading.
  - `curl -L -o /tmp/ros2-apt-source.deb ...`: Downloads the `.deb` package (`-L` follows GitHub's download redirects). Notice `$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})` — it sources `/etc/os-release` in a subshell to plug in `resolute` (Ubuntu 26.04) so apt fetches Lyrical binaries compiled specifically for Ubuntu 26.04's `libc`, Python, and Boost versions.
  - `sudo dpkg -i /tmp/ros2-apt-source.deb`: Installs the local Debian package, registering `packages.ros.org` and its signing key with apt.

---

## Step 3 — Install Development Tools & ROS 2 Lyrical Desktop

Follow the official Lyrical sequence:

```bash
sudo apt update && sudo apt install ros-dev-tools
sudo apt update
sudo apt upgrade
sudo apt install ros-lyrical-desktop
```

### What this does & why
- **`ros-dev-tools`:** Installs the build and workspace toolchain you'll use starting in Lesson 02: `colcon` (meta-build tool across Python + C++ packages), `rosdep` (system dependency resolver), CMake/compilers, and `vcstool`.
- **Why `sudo apt update` then `sudo apt upgrade`:** `update` refreshes apt's package index so it sees every `ros-lyrical-*` package from `packages.ros.org`. `upgrade` brings your base Ubuntu system libraries up to date — ROS packages are built against frequently updated Ubuntu systems, so skipping `upgrade` can cause shared-library ABI mismatches.
- **`ros-lyrical-desktop` vs. `ros-lyrical-ros-base`:** On a headless robot (e.g., Raspberry Pi or Jetson), you typically install `ros-lyrical-ros-base` to save space — just core comms libraries, `tf2`, `urdf`, and CLI tools. On your dev machine, `ros-lyrical-desktop` (recommended) adds developer visualization and learning tools: `rviz2` (3D visualizer), `rqt` (graph/inspection GUI), `turtlesim`, and demo packages.

*(Optional note from the official docs: Fast DDS is the default RMW middleware, and you can install alternatives like Eclipse Zenoh later — we'll do that in Lesson 16.)*

---

## Step 4 — Set Up Your Environment (Source the Underlay)

Try running `ros2` **before** sourcing — notice `command not found`? Now source it as shown in the official guide:

```bash
source /opt/ros/lyrical/setup.bash
```

To avoid typing that in every new terminal tab, append it to `~/.bashrc`:

```bash
echo "source /opt/ros/lyrical/setup.bash" >> ~/.bashrc
```

Verify in a **brand-new** terminal tab:

```bash
printenv | grep -i ROS
```

You should see `ROS_DISTRO=lyrical`, `ROS_VERSION=2`, and `AMENT_PREFIX_PATH=/opt/ros/lyrical`.

### What this does & why
- **Why ROS 2 lives in `/opt/ros/lyrical/` instead of `/usr/bin`:** Keeping each distribution self-contained inside `/opt/ros/<distro>/` lets multiple ROS 2 versions coexist cleanly on the same machine without colliding. Nothing is on your `PATH` until you explicitly opt in via `source`.
- **What `setup.bash` actually modifies:** It prepends `/opt/ros/lyrical/bin` to `PATH`, C++ shared library folders to `LD_LIBRARY_PATH`, Python packages (`rclpy`, message modules) to `PYTHONPATH`, and exports ROS-specific variables (`ROS_DISTRO`, `ROS_VERSION`, `AMENT_PREFIX_PATH`). *(Other shells use `setup.sh` or `setup.zsh`.)*
- **Why we call this the *underlay*:** In Lesson 02, you'll build your own workspace (`ros2_ws`). Sourcing its `install/setup.bash` layers your custom packages on top as an **overlay**, extending or overriding the system underlay without ever modifying `/opt/ros/lyrical`.
- **Why append to `~/.bashrc`:** `source` only affects the current shell process. Appending it to `~/.bashrc` ensures every new interactive bash terminal starts with ROS 2 Lyrical already activated.

---

## Step 5 — Test the Installation & Run `ros2 doctor --report`

Open **two terminals** and run the official cross-language **C++ talker** ↔ **Python listener** test:

```bash
# Terminal 1 (C++)
source /opt/ros/lyrical/setup.bash
ros2 run demo_nodes_cpp talker
```

```bash
# Terminal 2 (Python)
source /opt/ros/lyrical/setup.bash
ros2 run demo_nodes_py listener
```

Watch the `"Hello World: N"` messages cross language boundaries seamlessly. Press `Ctrl+C` in both when satisfied.

Then run the built-in diagnostic check:

```bash
ros2 doctor
ros2 doctor --report
```

*(Minor warnings about `rosdistro` or network interfaces are common — read them and share them, because interpreting diagnostics is a core ROS skill.)*

### What this does & why
- **Why `talker` (C++) ↔ `listener` (Python) is a big deal:** Unlike ROS 1 (which required a central `roscore` master) or Kafka/RabbitMQ (which require a broker), **there is no central server running**. Both processes discover each other peer-to-peer over DDS (UDP multicast by default), agree on the `/chatter` topic name and `std_msgs/msg/String` schema, and stream serialized binary payloads directly between C++ and Python.
- **What `ros2 doctor` checks:** Audits your platform details, network interfaces (especially UDP multicast support, which DDS discovery relies on), active RMW middleware, ROS distro metadata, and installed package versions. In **ROS 2 Lyrical**, `ros2 doctor --report` also expands its report to inspect **Actions, Services, and Environment variables**.

---

## Step 6 — Verify GUI Rendering with `turtlesim`

In two terminals:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node
```

```bash
# Terminal 2 (keep this terminal focused and use arrow keys!)
ros2 run turtlesim turtle_teleop_key
```

*VMware Fusion ARM64 tip:* If the `turtlesim` window flickers, renders blank, or crashes, stop it and retry with:

```bash
export LIBGL_ALWAYS_SOFTWARE=1
ros2 run turtlesim turtlesim_node
```

### What this does & why
- **Why `turtlesim`:** It's the canonical minimal robot simulator. `turtlesim_node` subscribes to velocity commands on `/turtle1/cmd_vel` (`geometry_msgs/msg/Twist`) and publishes live pose on `/turtle1/pose`, while `turtle_teleop_key` translates your arrow keys into `Twist` messages — the exact same pub/sub pattern you'll use to drive a real or Gazebo robot. It also smoke-tests your VM's GUI/OpenGL stack before we move to heavier 3D tools (RViz2, Gazebo Jetty).
- **Why `LIBGL_ALWAYS_SOFTWARE=1` helps:** Virtualized 3D drivers (like VMware Fusion's SVGA adapter on ARM64) occasionally hit OpenGL quirks. This environment variable tells Mesa to fall back to reliable CPU software rendering instead of hardware-accelerated passthrough.

---

## Step 7 — Play & Break It: `ROS_DOMAIN_ID` Isolation

Intentionally break discovery so you understand how ROS 2 nodes find each other:

1. In **Terminal 1**:
   ```bash
   ROS_DOMAIN_ID=42 ros2 run demo_nodes_cpp talker
   ```
2. In **Terminal 2**:
   ```bash
   ROS_DOMAIN_ID=7 ros2 run demo_nodes_py listener
   ```
   Observe: **silence.**
3. Stop Terminal 2 and restart it with `ROS_DOMAIN_ID=42`:
   ```bash
   ROS_DOMAIN_ID=42 ros2 run demo_nodes_py listener
   ```
   Messages flow immediately.

### What this does & why
- **What happens at the network layer:** DDS uses the `ROS_DOMAIN_ID` integer (default `0`) to calculate specific UDP port numbers for multicast discovery and data transport. Setting different domain IDs puts nodes on completely separate port ranges — creating isolated virtual ROS networks on the same machine or LAN.
- **Why `0`–`101` is the safe range:** Linux reserves higher port ranges for ephemeral outbound sockets. Keeping `ROS_DOMAIN_ID` between `0` and `101` avoids random port collisions.
- **Why you'll care in real life:** Whenever multiple robots, simulators, or teammates share the same Wi-Fi network, matching `ROS_DOMAIN_ID` prevents one person's teleop node from accidentally driving another person's robot.

---

## Step 8 — Git Push Readiness (One-Time)

Set up an SSH key and add it to GitHub so `git push` works cleanly from your terminal across all 19 lesson branches:

```bash
ssh-keygen -t ed25519 -C "ylin36@hotmail.com"
cat ~/.ssh/id_ed25519.pub
```

1. Copy the printed public key and add it at GitHub → **Settings → SSH and GPG keys → New SSH key**.
2. Switch this repo's remote to SSH and verify authentication:
   ```bash
   git remote set-url origin git@github.com:ylin36/ros2-lyrical-zero-to-hero.git
   ssh -T git@github.com
   ```

### What this does & why
- **Why SSH (`ed25519`):** Avoids typing personal access tokens or passwords every time you push a lesson branch. `ed25519` is modern, fast, compact, and GitHub's recommended key type.
- **What the two commands do:** `ssh-keygen` creates a private key (`~/.ssh/id_ed25519`, **never share this**) and a public key (`~/.ssh/id_ed25519.pub`, safe to upload to GitHub). `git remote set-url` updates your `origin` shortcut from HTTPS to SSH, and `ssh -T git@github.com` confirms GitHub recognizes you.

*(Alternatively, you can stay on HTTPS and configure a GitHub credential helper or PAT.)*

---

## Done When (Deliverable & Check-In)

1. Confirm you are on the right branch:
   ```bash
   git branch --show-current
   # Should print: lesson/00-environment-setup
   ```
2. Create `notes/00-environment-setup.md` containing:
   - Your `printenv | grep -i ROS` output
   - Your `ros2 doctor` / `ros2 doctor --report` summary (and any warnings you investigated)
   - What happened in Step 7 when `ROS_DOMAIN_ID` mismatched vs. matched
   - **3 takeaways in your own words**
3. Edit `CHECKLIST.md` and check off the completed Lesson 00 items (`[x]`).
4. Commit and push your branch:
   ```bash
   git add -A
   git commit -m "lesson 00: complete ROS 2 Lyrical environment setup"
   git push -u origin lesson/00-environment-setup
   ```
5. Merge `lesson/00-environment-setup` into `main` (via a GitHub PR or locally with `git checkout main && git merge --no-ff lesson/00-environment-setup && git push`).
6. Come back and say you're ready for **Lesson 01 — ROS 2 CLI & Computation Graph**!
