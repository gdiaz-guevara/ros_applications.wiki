🏠 [Home](Home) › **6 · Nav2**

# Nav2 — Overview

**Nav2** is the ROS 2 navigation stack: given a map, a robot pose and a goal, it **plans** a path, **follows** it while avoiding obstacles, and **recovers** when it gets stuck. In this module you will make the P3DX navigate autonomously on the map you built with SLAM.

> 💡 This module uses **Nav2** with the **P3DX**. Later, in [module 8](easynav_overview), the Jackal uses **EasyNav**, an alternative framework with the same concepts (map, AMCL, A*, controller, recoveries) configured in a single YAML.

Background topics: navigation theory, occupancy grids, path planning (Dijkstra, A*, D*, RRT), Behavior Trees and the Nav2 architecture.

---

## 1. Navigation in one picture

```mermaid
flowchart LR
    MAP["map_server<br/>(your saved map)"] --> GC["global costmap"]
    AMCL["AMCL<br/>(localization)"] -- "TF map→odom" --> GC
    SCAN["/scan"] --> AMCL & GC & LC["local costmap"]
    GOAL["Goal<br/>(RViz / code)"] --> BT["bt_navigator<br/>(Behavior Tree)"]
    BT --> PL["planner_server<br/>global path"]
    GC --> PL
    PL --> CT["controller_server<br/>local control"]
    LC --> CT
    CT -- "cmd_vel_nav" --> VS["velocity_smoother"] --> CM["collision_monitor"] -- "/cmd_vel" --> ROBOT["Robot (Gazebo)"]
    BT -. "stuck?" .-> BH["behavior_server<br/>spin / backup / wait"]
```

| Question | Answered by |
|----------|-------------|
| *Where am I?* | **AMCL** (with a known map) — or SLAM / an EKF |
| *What does the world look like?* | **Costmaps** (static map + live obstacles from the LiDAR, inflated by the robot size) |
| *How do I get there?* | **Planner server** (global path, e.g. A*) |
| *How do I move right now?* | **Controller server** (velocity commands, e.g. DWB, MPPI) |
| *What do I do next / if something fails?* | **BT navigator** (Behavior Tree) + **behavior server** (recoveries) |

---

## 2. Course pages of this module

| Page | Content |
|------|---------|
| [Localization (AMCL)](nav_amcl) | How a particle filter localizes the robot on a map; key parameters |
| [Nav2 Servers & Launch](nav2_plugins) | Every Nav2 server, the complete `nav2.yaml`, the launch file, and **running autonomous navigation on the P3DX** |
| [📝 Activity](nav_activity) | TurtleBot3 exploration, dynamic object following, Nav2 on your robot |

**Prerequisites:** a saved map from [SLAM Implementation](slam_implementation) and the P3DX with LiDAR + OdometryPublisher ([Better Odometry](odom_plugin)).

---

## 3. The files you will create in `ras_navigation`

```text
ras_navigation/
├── config/
│   ├── slam.yaml          ← (SLAM module)
│   └── nav2.yaml          ← AMCL + all Nav2 servers
├── launch/
│   ├── slam.launch.py     ← (SLAM module)
│   └── nav2_robot.launch.py
├── maps/my_map.yaml/.pgm  ← your map
└── rviz/nav2.rviz
```

---

## 4. Key concepts

- **Occupancy grid** — the map as a grid of cells: free (0), occupied (100), unknown (−1).
- **Costmap** — an occupancy grid where cells near obstacles get high cost (**inflation**), so plans keep a safe distance.
- **Global vs local planning** — the planner computes a full path on the global costmap (slow, ~1 Hz); the controller follows it on a small rolling local costmap (fast, 10–20 Hz) reacting to new obstacles.
- **Behavior Trees** — XML trees that orchestrate *plan → follow → recover* logic; easier to extend than a state machine.
- **Lifecycle nodes** — Nav2 servers start *unconfigured* and are activated in order by a **lifecycle manager**. Until it prints `Managed nodes are active`, Nav2 is not ready.

---

## References

- Nav2 documentation: https://docs.nav2.org
- Nav2 tuning guide: https://docs.nav2.org/jazzy/configuration_and_development/tuning_guide/
- PythonRobotics (planning algorithms in Python): https://github.com/AtsushiSakai/PythonRobotics

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 SLAM Activity](slam_activity) | [6 · Nav2](nav_overview) | [Localization (AMCL)](nav_amcl) |
