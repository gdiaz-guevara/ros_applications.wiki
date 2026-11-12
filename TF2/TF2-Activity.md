🏠 [Home](Home) › [1 · TF2](Introduction-to-TF2) › **TF2 Activity**

# 📝 TF2 Activities

Practice creating, extending and debugging TF trees. Activities 1–5 are **required**; ⭐ activities are **extra/bonus**.

**Before you start:** finish every page of the TF2 module. All activities extend the `learning_tf2_py` package.

---

## Helpful hint: what is a "sensor frame"?

A sensor frame is just a TF frame with a meaningful name that marks **where a sensor is and how it is oriented**. Standard names used in real robots:

| Sensor | Typical transform |
|--------|-------------------|
| Camera | `base_link → camera_link → camera_optical_frame` |
| 2D/3D LiDAR | `base_link → lidar_link` |
| IMU | `base_link → imu_link` |
| GPS | `base_link → gps_link` |
| Radar | `base_link → radar_link` |

In turtlesim, use `turtle1` as if it were `base_link`.

---

## Activity 1 — Add a static `lidar_link`

Create a new node `lidar_link_broadcaster.py` that publishes a **static** transform:

```text
turtle1 → lidar_link     translation (−0.2, 0.0, 0.3), rotation yaw = π (looking backward)
```

**Requirements**
- New executable registered in `setup.py`
- A launch file `lidar_link.launch.py` that starts turtlesim, the turtle broadcaster and your node

**Verify**: `ros2 run tf2_ros tf2_echo turtle1 lidar_link` prints your values; in RViz the red x‑axis of `lidar_link` points **backward**.

---

## Activity 2 — A dynamic `lidar_beam`

Create `lidar_beam_broadcaster.py` publishing `lidar_link → lidar_beam` **with a 30 Hz timer** (see [Dynamic Frame](Dynamic-Frame)). Implement **two motion patterns**, selected with a ROS parameter `mode`:

| `mode` | Motion |
|--------|--------|
| `rotate` | Constant rotation around z (like a spinning LiDAR) |
| `sweep` | Oscillation `yaw = 0.8·sin(t)` (like a sweeping scanner) |

```bash
ros2 run learning_tf2_py lidar_beam_broadcaster --ros-args -p mode:=sweep
```

💡 Hint: `t = node.get_clock().now().nanoseconds * 1e-9` gives the time in seconds.

---

## Activity 3 — Make turtle2 chase a different frame

The listener already accepts the parameter `target_frame`. Run:

```bash
# Terminal 1 — simulator, broadcasters and listener chasing camera_link
ros2 launch learning_tf2_py turtle_listener.launch.py target_frame:=camera_link
# Terminal 2 — publish camera_link on top of turtle1
ros2 run learning_tf2_py camera_link_broadcaster
# Terminal 3 — drive turtle1
ros2 run turtlesim turtle_teleop_key
```

Repeat with `lidar_link` (Activity 1) and `camera_optical_frame`.

**Answer in your report:** Where does turtle2 stop in each case? Why does chasing `lidar_link` make turtle2 stop **behind** turtle1? What happens with `camera_optical_frame` and why?

---

## Activity 4 — Your own TF tree (≥ 5 frames)

Design a tree that mixes static, dynamic and sensor frames, for example:

```mermaid
flowchart TD
    world --> turtle1 --> base_link
    base_link --> imu_link
    base_link --> camera_link --> camera_optical_frame
    base_link --> lidar_link --> lidar_beam
```

Generate the diagram with `ros2 run tf2_tools view_frames` and include the PDF/PNG in your report.

---

## Activity 5 — Debug a broken tree

1. Start `camera_optical.launch.py`.
2. Edit `camera_optical_broadcaster.py` and change the parent to `'camera_lnk'` (typo). Rebuild and relaunch.
3. Diagnose the problem **only** with these tools:

```bash
ros2 run tf2_ros tf2_echo world camera_optical_frame
ros2 run tf2_ros tf2_monitor
ros2 run tf2_tools view_frames
```

**Answer:** what error message did each tool give? How does the tree look in `view_frames`? (Hint: you now have **two** trees.)

---

## ⭐ Extra Activity 6 — Multi‑robot TF

Spawn a third turtle (service `/spawn`) and give each turtle its own sensor frames with a **prefix**:

```text
turtle1 → turtle1/camera_link → turtle1/camera_optical_frame
turtle2 → turtle2/lidar_link  → turtle2/lidar_beam
```

Why do multi‑robot systems need prefixes (or namespaces) in frame names?

## ⭐ Extra Activity 7 — Transform a point

Write a node that, every second, takes the point **(1, 0, 0) expressed in `camera_link`** and prints its coordinates in `world`, using:

```python
from geometry_msgs.msg import PointStamped
import tf2_geometry_msgs  # registers the PointStamped transform
p_world = tf_buffer.transform(p_camera, 'world')
```

Verify by hand: when turtle1 looks along +x at (5.54, 5.54), the result must be (6.84, 5.54, 0).

## ⭐ Extra Activity 8 — Time travel

Modify the listener so turtle2 chases **where turtle1 was 5 seconds ago**. Look up the transform at a past time:

```python
when = node.get_clock().now() - rclpy.duration.Duration(seconds=5.0)
t = tf_buffer.lookup_transform_full(
    target_frame='turtle2', target_time=node.get_clock().now(),
    source_frame='turtle1', source_time=when,
    fixed_frame='world')
```

---

## Deliverables

- Your `learning_tf2_py` package (zip or Git link)
- A short report (PDF) with: RViz screenshots for Activities 1, 2 and 4, the `view_frames` diagram, and the answers to Activities 3 and 5

## Evaluation

| Criterion | Points |
|-----------|--------|
| Activities 1–2 work (static + dynamic with both modes) | 30 |
| Activity 3 — correct execution and explanation | 20 |
| Activity 4 — tree with ≥ 5 frames + diagram | 20 |
| Activity 5 — correct diagnosis | 20 |
| Code quality (clear names, comments, `setup.py` correct) | 10 |
| ⭐ Extra activities | +10 each |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [TF2 Summary](TF2-Summary) | [1 · TF2](Introduction-to-TF2) | **Next module:** [Introduction to URDF](Introduction_to_URDF) |
