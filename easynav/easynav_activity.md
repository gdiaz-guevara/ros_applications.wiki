🏠 [Home](Home) › [8 · Jackal + EasyNav](jackal_description) › **EasyNav Activity**

# 📝 EasyNav Activities — Jackal

Part 1 is the **student task of the lecture** (required). Parts 2–3 are required for the final project; ⭐ parts are bonus.

---

# Part 1 — Add an RGB‑D camera to the Jackal (required)

In `bonxai.amcl.params.yaml` the camera input is commented out. Mount an RGB‑D camera on the Jackal and feed its point cloud to EasyNav, so **obstacles above the ground are also seen in 3D**.

## Steps

**1. Add the camera to the robot (URDF/Xacro)**
Add a `front_depth_camera` link (+ optical frame) on `front_mount` or on the existing `front_camera` beam in `jackal_description/urdf/accessories.urdf.xacro`.

**2. Add the Gazebo sensor** in `jackal_gazebo/urdf/jackal_gz.urdf.xacro` (see [Sensors § 6](sensors_in_gazebo_sim)):

```xml
<gazebo reference="front_depth_camera">
  <sensor name="front_rgbd" type="rgbd_camera">
    <gz_frame_id>front_depth_camera</gz_frame_id>
    <always_on>true</always_on>
    <update_rate>15</update_rate>
    <topic>front_camera/depth/color</topic>
    <camera>
      <horizontal_fov>1.5</horizontal_fov>
      <image><width>640</width><height>480</height></image>
      <clip><near>0.2</near><far>8.0</far></clip>
    </camera>
  </sensor>
</gazebo>
```

**3. Publish the point cloud in ROS 2** — add it to `jackal_gazebo/config/bridge_config.yaml`:

```yaml
- ros_topic_name: "front_camera/depth/color/points"
  gz_topic_name: "front_camera/depth/color/points"
  ros_type_name: "sensor_msgs/msg/PointCloud2"
  gz_type_name: "gz.msgs.PointCloudPacked"
  direction: GZ_TO_ROS
```

Check: `ros2 topic hz /front_camera/depth/color/points` and display it in RViz (PointCloud2).

**4. Enable it in EasyNav** — in `sensors_node` of `bonxai.amcl.params.yaml`:

```yaml
sensors_node:
  ros__parameters:
    sensors: [laser, imu, gps, camera]
    camera:
      topic: front_camera/depth/color/points
      type: sensor_msgs/msg/PointCloud2
```

The cloud's `frame_id` must exist in TF (`ros2 run tf2_ros tf2_echo base_link front_depth_camera`).

**5. Tune and test** — adjust `z_min_filter` (0.3) so the ground is ignored, then drive toward an obstacle that the laser cannot see (e.g., something low or overhanging) and show the obstacle filter and the collision reflex reacting.

**Deliverable:** a short video or screenshots showing the camera cloud in RViz2 and the Jackal avoiding an obstacle outdoors.

---

# Part 2 — Complete the Jackal simulation

`jackal_gz.urdf.xacro` and `bridge_config.yaml` contain **TODOs**. Complete them:

| TODO | What to add |
|------|-------------|
| Rear laser | `gpu_lidar` on `rear_laser` (same params as the front one), topics `rear/scan`, `rear/scan/points` + bridge entries |
| Novatel GPS | `navsat` sensor on `rear_navsat`, its own topic + bridge entry |
| Flea3 camera | `camera` on `front_camera`: hfov 1.0471975512, 60 fps, 640×512, `R8G8B8`, near 0.5, far 300 + bridge |

> 💡 Remember: `gz_frame_id` must be a frame that **exists** in the robot (e.g. the built‑in GPS uses `navsat_link`). A wrong frame does not break Gazebo, but every ROS node that needs the TF of that sensor fails.

Then add the **rear** laser to `sensors_node` of `costmap.rpp.params.yaml` and show in RViz that obstacles **behind** the robot are now in the costmap.

---

# Part 3 — Compare controllers (same map, same goals)

With the indoor stack, run the **same 3 goals** in `small_house.world` with:

| Config | Controller |
|--------|------------|
| `costmap.rpp.params.yaml` | Regulated Pure Pursuit |
| `costmap.mppi.params.yaml` | MPPI |
| `costmap.serest.params.yaml` | SeReST |

(Some of these files point to `maps/home2.yaml`; change `map_path_file` to `maps/house.yaml` for a fair comparison.)

Measure for each: time to goal, path length (`ros2 bag record /odom`), minimum distance to obstacles, and whether any recovery was triggered. Present a table and recommend one controller for the Jackal.

---

# ⭐ Bonus

- **Kidnapping study** — reproduce the AMCL vs MH‑AMCL test of [Indoor Phase 2](easynav_indoor_navigation) 5 times each and report the success rate.
- **Nav2 vs EasyNav** — run the P3DX with Nav2 and the Jackal with EasyNav in the **same** world (`turtlebot3_world.sdf` exists in both packages) and compare setup effort (files, lines of YAML), CPU usage (`top`) and behavior.
- **Multi‑robot** — explore `costmap_multirobot.params.yaml` (`tf_prefix: r1 / r2`) and spawn two Jackals with `spawn_robot.launch.py` (different `entity`, `x`, `y`).
- **Your robot** — run EasyNav on your Junior 2 robot by changing `playground_pkg` / `playground_launch` in `easynav.launch.py`.

---

# Evaluation

| Criterion | Points |
|-----------|--------|
| Part 1 — camera cloud in RViz + obstacle avoidance video | 40 |
| Part 2 — rear laser, Novatel, Flea3 | 30 |
| Part 3 — controller comparison table + recommendation | 30 |
| ⭐ Each bonus | +10 |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Outdoor: 3D NavMap](easynav_outdoor) | [8 · Jackal + EasyNav](jackal_description) | **Next module:** [ros2_control Overview](ros2_control_overview) |
