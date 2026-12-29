# Lesson 01 — ROS 2 CLI & Computation Graph Notes

- **Date:** 2026-12-28
- **Branch:** `lesson/01-ros2-cli-and-graph`

## Verified Hands-On Experiments

- **`rqt_graph`:** Populated cleanly after clicking Refresh (~2s after launch so Fast DDS finishes discovery); switching to `Nodes/Topics (active)` / `(all)` showed `/teleop_turtle` → `/turtle1/cmd_vel` → `/turtlesim` plus action feedback/status topics.
- **Topics & CLI driving:** Inspected topics, schemas, rates, and multi-topic bandwidth; drove `turtle1` in a continuous circle purely via `ros2 topic pub --rate 1`.
- **Services (`turtlesim_msgs`):** Spawned `turtle2` via `turtlesim_msgs/srv/Spawn` and cleared the canvas via `std_srvs/srv/Empty`.
- **Parameters (Lyrical multi-param & `--atomic`):** Updated `/turtlesim` RGB background color atomically in a single `ros2 param set ... --atomic` call and dumped live YAML config.
- **Actions:** Sent `/turtle1/rotate_absolute` goal with `--feedback` and confirmed clean mid-turn cancellation with `Ctrl+C`.
- **`ros2 bag` (MCAP + circular logging):** Recorded and replayed `turtle_drive` (`.mcap`), and verified circular logging (`--max-bag-duration 5 --max-bag-files 2`) capped at 2 split files.

## Lyrical Luth Gotchas Caught Firsthand

1. **`ros2 bag record` requires `--topics`:** Passing bare positional topic names fails with an unrecognized-arguments error because Lyrical supports recording `--topics`, `--services`, and `--actions` together in the same bag.
2. **Separated interface packages:** `turtlesim`'s messages, services, and actions live in `turtlesim_msgs` rather than `turtlesim`.
3. **`rqt_graph` startup snapshot:** Snapshots ~0.04s after startup (before DDS discovery finishes) and doesn't auto-refresh — click Refresh after ~2s.

## Quick-Reference CLI Cheat Sheet

```bash
ros2 node list | ros2 node info /<node>
ros2 run rqt_graph rqt_graph
ros2 topic list -t | ros2 topic info /<topic> --verbose | ros2 topic echo /<topic>
ros2 topic hz /<topic> | ros2 topic bw /<topic1> /<topic2>
ros2 topic pub --once|--rate 1 /<topic> <msg_type> "{...}"
ros2 interface show <pkg>/<msg|srv|action>/<Name>
ros2 service list -t | ros2 service info /<srv> --verbose | ros2 service call /<srv> <srv_type> "{...}"
ros2 param list | ros2 param get /<node> <p1> <p2> | ros2 param get <param_across_all_nodes>
ros2 param set /<node> <p1> <v1> <p2> <v2> --atomic | ros2 param dump /<node>
ros2 action list -t | ros2 action info /<act> | ros2 action send_goal /<act> <act_type> "{...}" --feedback
ros2 bag record -o <name> --topics <t1> <t2>
ros2 bag record -o <ring> --max-bag-duration 5 --max-bag-files 2 --topics <t1>
ros2 bag info <name> | ros2 bag play <name>
```

## Mental Model: The 4 Core Primitives

- **Topic:** One-way, many-to-many continuous pub/sub data stream (like a Kafka topic or radio broadcast) — independent of services/actions.
- **Service:** One-shot Request → Response (RPC) for quick discrete operations.
- **Action:** Long-running, cancellable Goal → periodic Feedback → final Result.
- **Parameter:** Typed per-node runtime config editable live without rebooting (supports atomic multi-param updates in Lyrical).
