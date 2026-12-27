# Lesson 00 — Environment Setup (ROS 2 Lyrical Luth)

**Branch:** `lesson/00-environment-setup`
**Phase:** 0 — Ground Zero & Toolchain

> Run every command yourself in your Ubuntu terminal. Do not rush — understand *why* each step exists, and paste outputs or ask questions whenever something surprises you.

## Objective

Install **ROS 2 Lyrical Luth** (`lyrical`, the May 2026 LTS release) on your Ubuntu 26.04.1 LTS (ARM64) VM, verify cross-language pub/sub and GUI rendering, test `ROS_DOMAIN_ID` network isolation, and make sure Git push works smoothly from your terminal.

## Key Concepts

- **ROS 2 Distribution (`lyrical`):** Ubuntu 26.04 (`resolute`) pairs natively with **ROS 2 Lyrical Luth** (supported until May 2031).
- **Underlay (`/opt/ros/lyrical/setup.bash`):** Sourcing this file puts `ros2`, built-in packages, and environment variables (`ROS_DISTRO`, `AMENT_PREFIX_PATH`, `PYTHONPATH`) into your shell.
- **`ROS_DOMAIN_ID`:** Integer (`0`–`101` recommended) that isolates ROS 2 discovery traffic on a shared network. Two nodes only see each other if they share the same domain ID.
- **`ros2 doctor`:** Built-in diagnostic tool that checks your network, middleware, platform, and installed packages.

---

## Step 1 — Verify UTF-8 Locale & Enable Ubuntu Universe

ROS 2 requires a UTF-8 locale and packages from Ubuntu's `universe` repository.

```bash
locale  # Check current locale; look for UTF-8
sudo apt update && sudo apt install -y locales software-properties-common
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
sudo add-apt-repository -y universe
```

## Step 2 — Register the Official ROS 2 Apt Repository

Use the official `ros-apt-source` package so apt stays up to date automatically (it binds to your `UBUNTU_CODENAME`, which is `resolute`):

```bash
ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')
echo "Latest ros-apt-source version: ${ROS_APT_SOURCE_VERSION}"

curl -L -o /tmp/ros2-apt-source.deb \
  "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"

sudo dpkg -i /tmp/ros2-apt-source.deb
```

*Pause & check:* Confirm `echo $ROS_APT_SOURCE_VERSION` printed a real version tag before running `dpkg -i`.

## Step 3 — Install ROS 2 Lyrical Desktop & Dev Tools

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ros-lyrical-desktop ros-dev-tools
```

- `ros-lyrical-desktop` gives you core ROS 2 libraries, demos, RViz2, and `turtlesim`.
- `ros-dev-tools` installs `colcon`, `rosdep`, `vcstool`, compilers, and build helpers you'll use starting in Lesson 02.

## Step 4 — Source the ROS 2 Underlay in `~/.bashrc`

Try running `ros2` **before** sourcing — notice `command not found`? Now source it and persist it for future terminals:

```bash
source /opt/ros/lyrical/setup.bash
echo "source /opt/ros/lyrical/setup.bash" >> ~/.bashrc
```

Verify in a **brand-new** terminal tab:

```bash
printenv | grep -i ros
```

You should see `ROS_DISTRO=lyrical` and `AMENT_PREFIX_PATH=/opt/ros/lyrical` (plus `ROS_VERSION=2`).

## Step 5 — Health Check & Cross-Language Pub/Sub

First run the built-in doctor check:

```bash
ros2 doctor
```

(If you see minor warnings about `rosdistro` or network interfaces, read them and share them — that's great practice.)

Now open **two terminals** and run a **C++ publisher** talking to a **Python subscriber**:

```bash
# Terminal 1 (C++)
ros2 run demo_nodes_cpp talker
```

```bash
# Terminal 2 (Python)
ros2 run demo_nodes_py listener
```

Watch the `"Hello World: N"` messages cross language boundaries seamlessly. Press `Ctrl+C` in both when satisfied.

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

*VMware Fusion ARM64 tip:* If the turtlesim window flickers or fails to render, stop it and retry with:

```bash
export LIBGL_ALWAYS_SOFTWARE=1
ros2 run turtlesim turtlesim_node
```

## Step 7 — Play & Break It: `ROS_DOMAIN_ID` Isolation

Let's intentionally break discovery so you understand how ROS 2 nodes find each other:

1. In **Terminal 1**:
   ```bash
   ROS_DOMAIN_ID=42 ros2 run demo_nodes_cpp talker
   ```
2. In **Terminal 2**:
   ```bash
   ROS_DOMAIN_ID=7 ros2 run demo_nodes_py listener
   ```
   Observe: **silence.** Why? Different DDS domains!
3. Stop Terminal 2 and restart it with `ROS_DOMAIN_ID=42`:
   ```bash
   ROS_DOMAIN_ID=42 ros2 run demo_nodes_py listener
   ```
   Messages flow immediately.

## Step 8 — Git Push Readiness (One-Time)

So `git push` works smoothly from your own terminal on every lesson, set up an SSH key (recommended) and add it to GitHub:

```bash
ssh-keygen -t ed25519 -C "ylin36@hotmail.com"
cat ~/.ssh/id_ed25519.pub
```

1. Copy the printed public key and add it at GitHub → **Settings → SSH and GPG keys → New SSH key**.
2. Switch this repo's remote to SSH and test:
   ```bash
   git remote set-url origin git@github.com:ylin36/ros2-lyrical-zero-to-hero.git
   ssh -T git@github.com
   ```

*(Alternatively, you can stay on HTTPS and configure a GitHub credential helper or PAT.)*

---

## Done When (Deliverable & Check-In)

1. Confirm you are on the right branch:
   ```bash
   git branch --show-current
   # Should print: lesson/00-environment-setup
   ```
2. Create `notes/00-environment-setup.md` containing:
   - Your `printenv | grep -i ros` output
   - Your `ros2 doctor` summary (and any warnings you investigated)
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
