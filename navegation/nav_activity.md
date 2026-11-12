🏠 [Home](Home) › [6 · Nav2](nav_overview) › **Nav2 Activity**

# 📝 Nav2 Activities — Robotics Platforms Level 2

Three graded activities. Each one builds on the previous one and prepares you for autonomous navigation of your final project robot. ⭐ items are bonus.

---

# Activity 1 — Explore Nav2 (P3DX or TurtleBot)

**Objective:** run Nav2 on a known platform, explore its behaviors and understand planner vs controller.

## 1.1 Choose a platform

**Option A — P3DX (recommended, everything already done in the course):** follow [Nav2 Servers & Launch → Run autonomous navigation](nav2_plugins).

**Option B — TurtleBot3:**

```bash
sudo apt install ros-jazzy-turtlebot3-gazebo ros-jazzy-turtlebot3-navigation2
export TURTLEBOT3_MODEL=burger
# Terminal 1
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
# Terminal 2 (the package ships a map of this world)
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True \
  map:=$(ros2 pkg prefix turtlebot3_navigation2)/share/turtlebot3_navigation2/map/map.yaml
```

**Option C — TurtleBot4 (advanced):**

```bash
sudo apt install ros-jazzy-turtlebot4-simulator
ros2 launch turtlebot4_gz_bringup turtlebot4_gz.launch.py nav2:=true slam:=false localization:=true rviz:=true
```

## 1.2 Tasks

**A — Move around:** set the initial pose (*2D Pose Estimate*) and send at least 5 goals (*2D Goal Pose*), including one behind an obstacle.

**B — Explore behaviors:**
- Send a goal while the robot is still moving to another one
- In Gazebo, insert a box (toolbar) in front of the moving robot: watch the local costmap and the replanning
- Send a goal **inside** an obstacle — what happens?
- Block the robot completely with boxes — which recovery behaviors run (spin, backup, wait)? Look at the terminal of Nav2.

**C — Measure:** use `ros2 topic hz` on `/plan`, `/cmd_vel`, `/local_costmap/costmap` and `/global_costmap/costmap` and relate them to the parameters `expected_planner_frequency`, `controller_frequency` and `update_frequency`.

## 1.3 Deliver

- RViz screenshots (global + local costmap, plan, particles)
- A one‑page explanation of **planner vs controller** using your observations
- What happened when obstacles appeared and when the robot got stuck
- The table of measured frequencies

---

# Activity 2 — Nav2 documentation + Dynamic Object Following

**Objective:** understand Behavior Trees and make the robot follow a moving target.

## 2.1 Read

| Topic | Link |
|-------|------|
| Getting started | https://docs.nav2.org/jazzy/getting_started/ |
| Concepts & architecture | https://docs.nav2.org/jazzy/getting_started/navigation_concepts/ |
| Behavior Trees | https://docs.nav2.org/jazzy/getting_started/nav2_behavior_trees/ |
| Costmaps | https://docs.nav2.org/jazzy/configuration_and_development/configuration_guide/core_servers/costmap_2d/ |
| Planner server | https://docs.nav2.org/jazzy/configuration_and_development/configuration_guide/core_servers/configuring_planner_server/ |
| Controller server | https://docs.nav2.org/jazzy/configuration_and_development/configuration_guide/core_servers/controller_server/ |

## 2.2 Dynamic point following

Follow the official tutorial: https://docs.nav2.org/jazzy/tutorials/general_tutorials/navigation2_dynamic_point_following/navigation2_dynamic_point_following/

It uses a special Behavior Tree (`follow_point.xml`) that **re‑plans continuously** toward a goal that keeps moving.

**You must:**

- Run it on your platform (TurtleBot3 or P3DX). For the P3DX, set `default_nav_to_pose_bt_xml` of `bt_navigator` in your `nav2.yaml` to the follow‑point tree.
- Publish a **moving goal**: write a small node that publishes a `geometry_msgs/PoseStamped` on `/goal_update` moving in a circle (or follow another robot's pose via TF — reuse your TF2 listener knowledge!).
- Explain:
  - how often the planner updates (look at the `RateController` in the BT XML)
  - how the controller reacts to the moving path
  - how the costmaps update with moving obstacles

## 2.3 Deliver

- Video (30–60 s) of the robot following the moving target
- Explanation of the BT used, the planner behavior and the limitations of dynamic following

---

# Activity 3 — Nav2 on your final project robot

**Objective:** your Junior 2 robot localizes, plans, avoids obstacles and reaches goals.

## Requirements

1. In `<team>_navigation`:
   - `config/nav2.yaml` adapted to **your** robot: `robot_base_frame`, `robot_radius` (or `footprint`), velocities, LiDAR topic and range
   - `launch/nav2_robot.launch.py`
   - your map + `rviz/nav2.rviz`
2. Localization with **AMCL** on a map built with SLAM (or SLAM + Nav2 with `slam:=True`)
3. A Python script with `nav2_simple_commander` that visits **3 waypoints** (`followWaypoints`) and prints the result
4. ⭐ Switch the controller from DWB to **MPPI** (`nav2_mppi_controller::MPPIController`, see `nav2_no_map_params.yaml` in the [outdoor module](nav_sat_config)) and compare the trajectories

## Deliver

- Full navigation package
- Working launch file (one command after the simulation)
- Video of the robot navigating through the 3 waypoints

---

# Evaluation

| Activity | Criterion | Points |
|----------|-----------|--------|
| 1 | Screenshots, explanation and measurements | 25 |
| 2 | Dynamic following video + BT explanation | 30 |
| 3 | Navigation package on own robot | 30 |
| 3 | Waypoint script | 15 |
| ⭐ | MPPI comparison | +10 |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Nav2 Servers & Launch](nav2_plugins) | [6 · Nav2](nav_overview) | **Next module:** [Concepts: GPS & EKF](nav_sat_concepts) |
