# Learning Workflow

## Coach-Guided Philosophy

- **You drive the keyboard.** You run every install command, write every line of node/URDF/YAML/launch code, experiment, break things, and fix them.
- **Coach helps you think, not copy-paste.** Explanations, mental models, structured challenges, debugging hints, and code reviews — minimal pre-written solutions.
- **Progress lives in Git.** Every lesson gets its own feature branch, its own notes, and a clean merge into `main`.

## Feature-Branch-Per-Lesson Loop

1. **Sync `main`**
   ```bash
   git checkout main && git pull
   ```
2. **Create or switch to the lesson branch**
   ```bash
   git checkout -b lesson/XX-<slug>
   # (or git checkout lesson/XX-<slug> if the branch already exists)
   ```
3. **Learn interactively**
   Follow `lessons/XX-<slug>.md`. Experiment beyond the happy path — break things intentionally to see how ROS 2 reports errors.
4. **Verify every "Done When" check locally**
   Confirm all commands, nodes, topics, tests, and simulations actually behave as expected.
5. **Document & check off progress**
   - Write your takeaways and key command outputs in `notes/XX-<slug>.md`.
   - Tick off completed items in `CHECKLIST.md`.
6. **Commit, push, and merge**
   ```bash
   git add -A
   git commit -m "lesson XX: <short summary>"
   git push -u origin lesson/XX-<slug>
   ```
   Then merge `lesson/XX-<slug>` into `main` (via a GitHub Pull Request or `git checkout main && git merge --no-ff lesson/XX-<slug> && git push`).

## ARM64 VMware Fusion Tips

This repo targets a **2 vCPU, 5.3 GiB RAM (+ 3 GiB swap)** Ubuntu 26.04 ARM64 VM running on VMware Fusion:

- **Colcon builds:** Keep memory pressure under control when building C++ packages:
  ```bash
  colcon build --symlink-install --parallel-workers 2
  ```
  If a heavy C++ build runs low on memory, fall back to:
  ```bash
  colcon build --symlink-install --executor sequential
  ```
- **3D rendering (RViz2 / Gazebo / turtlesim):** If a GUI window renders black, flickers, or crashes under VMware SVGA, try software rendering:
  ```bash
  export LIBGL_ALWAYS_SOFTWARE=1
  ```
  And if Wayland causes Qt windowing issues:
  ```bash
  export QT_QPA_PLATFORM=xcb
  ```
- **Do not commit build artifacts:** `.gitignore` already excludes `build/`, `install/`, `log/`, and `*.mcap`/`*.db3` bags. Always inspect `git status` before committing.
