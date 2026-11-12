🏠 [Home](Home) › [5 · SLAM](include_lidar_robot) › **SLAM Activity**

# 📝 Activity — LiDAR Integration & Multi‑SLAM (ROS 2 Jazzy)

This activity extends your URDF/Gazebo work: you will put LiDARs on **your own robots**, compare SLAM configurations on the P3DX, and integrate a **second SLAM algorithm** in your navigation package.

Parts 1–3 are **required**; ⭐ parts are bonus.

---

# Part 1 — Tune SLAM Toolbox on the P3DX (warm‑up)

Using the setup of [SLAM Implementation](slam_implementation), build **three maps** of `turtlebot3_world` and compare them:

| Map | Configuration |
|-----|---------------|
| A | `slam.yaml` as given (`do_loop_closing: false`), DiffDrive odometry |
| B | Same, but with **OdometryPublisher** ([Better Odometry](odom_plugin)) |
| C | B + `do_loop_closing: true` |

For each map: drive the **same route** (two laps around the arena), save it with `map_saver_cli`, and include the `.pgm` in your report.

**Answer:** Which map has the straightest walls? Did loop closure visibly correct anything? What happens to the TF `map → odom` (`ros2 run tf2_ros tf2_echo map odom`) when a loop closes?

---

# Part 2 — LiDAR on the 6‑DOF arm (Activity 4 extension)

Add a LiDAR to the arm you modeled in [URDF Activity 4](Activity-urdf):

1. Mount a 2D LiDAR (RPLIDAR, Hokuyo) **or** a 3D LiDAR (VLP‑16: `vertical/samples` = 16, ±15°) on the wrist, end‑effector or arm base.
2. Simulate it in Gazebo (`gpu_lidar`) and bridge it:
   - 2D → `/arm/scan` (`sensor_msgs/LaserScan`)
   - 3D → `/arm/points` (`sensor_msgs/PointCloud2`, gz type `gz.msgs.PointCloudPacked`)
3. Visualize the data in RViz2 while you move the arm joints.

This LiDAR is **not used for SLAM** — it is for workspace perception and practice with sensor integration.

---

# Part 3 — Junior 2 project: navigation package with two SLAM algorithms

## Option A — Mobile robot

Create `<team>_navigation` (same structure as `ras_navigation`) with:

### SLAM 1 (mandatory): SLAM Toolbox

- `config/slam.yaml` adapted to your frames and topics
- `launch/slam.launch.py`
- working `/scan` and TF tree `map → odom → base_link → <lidar>_link`
- a saved map of a world **you** built (e.g., the room of [Worlds & Terrain](create_world_and_terrain))

### SLAM 2 (mandatory): choose ONE

| Option | Algorithm | Sensors needed | Reference |
|--------|-----------|----------------|-----------|
| A | **Cartographer** (Google, 2D/3D) | 2D LiDAR (+ IMU optional) | https://github.com/ROBOTIS-GIT/turtlebot3/tree/jazzy/turtlebot3_cartographer · `sudo apt install ros-jazzy-cartographer-ros` |
| B | **RTAB‑Map** (RGB‑D / LiDAR) | RGB‑D camera **or** 3D LiDAR | https://github.com/introlab/rtabmap_ros · `sudo apt install ros-jazzy-rtabmap-ros` |
| C | **ORB‑SLAM3** (visual) | RGB‑D camera | https://github.com/Mechazo11/ros2_orb_slam3 (build from source, advanced) |

Requirements for SLAM 2: its configuration file (`cartographer.lua`, RTAB‑Map params…), its launch file, a generated map (2D or 3D) and an RViz configuration.

> 💡 Cameras for options B/C: add a `rgbd_camera` sensor to your robot ([Sensors § 6](sensors_in_gazebo_sim)) and bridge `/camera/image`, `/camera/depth_image` and `/camera/camera_info`.

## Option B — Robotic arm (workspace mapping)

The arm does not navigate; it **moves the sensors** and the algorithm reconstructs the workspace (used in object scanning, bin picking, inspection).

1. Sensor configuration — choose one:
   - ✔ **2D LiDAR + RGB‑D camera** (recommended) → RTAB‑Map RGB‑D
   - ✔ **3D LiDAR + color camera** → RTAB‑Map LiDAR mode
2. Mount the sensors on the wrist or end‑effector.
3. Program a **scanning trajectory** (arc, grid sweep or circle) with JointPositionControllers.
4. Reconstruct the workspace and show it in RViz2 together with the arm motion and TF.

---

# ⭐ Bonus

- **Sync vs async** — map the same route with `sync:=true` and `sync:=false`; compare CPU usage (`top`) and map quality.
- **Localization mode** — use SLAM Toolbox in `mode: localization` with a serialized map (`/slam_toolbox/serialize_map` service) and report how well the robot relocalizes.
- **Multi‑robot** — spawn two P3DX with different `entity` names and namespaces and map with both (hint: the `namespace` argument of `slam.launch.py`).

---

# Deliverables

1. URDF/xacro updates (arm LiDAR, mobile robot LiDAR, cameras if used)
2. Navigation package:
   - `launch/slam.launch.py` + `config/slam.yaml`
   - launch + config of your second SLAM
   - saved maps
3. RViz2 configuration files
4. Report: Part 1 table and answers, screenshots of every map
5. **Demo video (2–4 min):** robot moving, SLAM running, map growing

# Evaluation

| Criterion | Points |
|-----------|--------|
| Part 1 — three maps + analysis | 20 |
| Part 2 — LiDAR on the arm, visualized | 15 |
| Part 3 — SLAM Toolbox on your robot | 25 |
| Part 3 — second SLAM algorithm working | 30 |
| Video and report | 10 |
| ⭐ Each bonus | +5 |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Better Odometry](odom_plugin) | [5 · SLAM](include_lidar_robot) | **Next module:** [Nav2 Overview](nav_overview) |
