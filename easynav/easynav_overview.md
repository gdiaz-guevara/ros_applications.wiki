🏠 [Home](Home) › [8 · Jackal + EasyNav](jackal_description) › **EasyNav Overview**

# EasyNav — A Modern Navigation Framework for ROS 2

**EasyNav** (EasyNavigation) is an open‑source navigation system for ROS 2 developed by the **Intelligent Robotics Lab at Universidad Rey Juan Carlos (URJC)**. It favors **simplicity, modularity and deterministic, real‑time control**. It does **not** replace Nav2: it is an alternative that shines where Nav2 is harder to use — outdoor 3D terrain, heterogeneous robots, robot‑specific setups.

In this module the **Jackal** maps a house, navigates it with two localization strategies, and then drives over an **outdoor excavation with 3D terrain**.

📚 Docs: https://easynavigation.github.io/0.5.0 · 💻 Code: https://github.com/EasyNavigation/EasyNavigation

---

## 1. Why EasyNav?

| Property | What it means |
|----------|---------------|
| **Representation‑agnostic** | 2D costmaps, NavMap 3D surfaces, Bonxai voxel maps, or hybrids |
| **Real‑time capable** | Minimal latency between perception and action |
| **Modular** | Plugin architecture and reusable navigation *stacks* |
| **Lightweight** | **One binary and one YAML parameter file** |
| **Simulation‑ready** | *PlayGrounds* with robots and environments, indoor and outdoor |
| **Safe** | Safety mode, real‑time monitoring and a recovery system that can reconfigure navigation at runtime |

Project structure: **Core** (real‑time processing) + **Stacks** (Simple, Costmap, NavMap + Bonxai) + **Plugins** (localization, planning, control, maps) + **PlayGrounds** (simulation scenarios).

### Nav2 vs EasyNav in this course

| | Nav2 ([module 6](nav_overview)) | EasyNav (this module) |
|---|---|---|
| Robot used | Pioneer 3‑DX | Jackal |
| Processes | ~10 lifecycle nodes, one per server | **One process** (`system_main`) hosting 7 lifecycle nodes |
| Orchestration | Behavior Trees (XML) | Fixed pipeline + recovery manager |
| Inter‑module data | ROS 2 topics/actions | Shared in‑memory **NavState** |
| Configuration | Large YAML + BT XML + launch | **One YAML per stack** |
| Maps | 2D costmaps | 2D costmaps, 3D meshes (NavMap), voxels (Bonxai) |
| Package in the course | `ras_navigation` → `nav2.yaml`, `nav2_robot.launch.py` | `ras_navigation` → `easynav.launch.py`, `*.params.yaml` |

> 💡 Same concepts in both: a **map**, a **localizer** (AMCL), a **planner** (A*), a **controller** (RPP, MPPI…), **recoveries**. If you understood Nav2, EasyNav will feel familiar — just simpler to wire.

---

## 2. Architecture: the 7 nodes

EasyNav runs in **a single process**. A lifecycle node called **SystemNode** coordinates everything and, through composition, hosts six more lifecycle nodes. **Each node loads one plugin chosen in the YAML file.**

```mermaid
flowchart LR
    subgraph EN["easynav_system / system_main (one process)"]
      SYS["system_node<br/>goal tolerances, TF frames,<br/>robot geometry, cycle rates"]
      SEN["sensors_node<br/>scans, clouds, IMU,<br/>GNSS, odometry"]
      MAP["maps_manager_node<br/>costmap / NavMap /<br/>Bonxai / simple"]
      LOC["localizer_node<br/>robot pose in the map"]
      PLA["planner_node<br/>global path (A*)"]
      CON["controller_node<br/>follows path → cmd_vel"]
      REC["recovery_node<br/>detects problems, reacts"]
      NS[("NavState<br/>shared blackboard")]
      SEN <--> NS
      MAP <--> NS
      LOC <--> NS
      PLA <--> NS
      CON <--> NS
      REC <--> NS
      SYS --- NS
    end
    T["/front/scan, /odom,<br/>/imu/data, /gps/fix"] --> SEN
    G["/goal_pose (RViz)"] --> SYS
    CON -- "/cmd_vel" --> R["Robot"]
```

| Node | Responsibility |
|------|----------------|
| `system_node` | Main coordinator: goal tolerances, TF frames, robot geometry, cycle frequencies, real‑time mode |
| `sensors_node` | Collects and preprocesses perception. `forget_time` discards old data |
| `maps_manager_node` | Environment representation + filters (obstacles, inflation) |
| `localizer_node` | Continuously estimates the robot pose. **Must match the map type** |
| `planner_node` | Global path to the goal (e.g., A*); on 3D terrain it can limit slope (`max_slope_deg`) |
| `controller_node` | Follows the path; it is the **single** `cmd_vel` output |
| `recovery_node` | Detects problems (lost, stuck, obstacle ahead) and reacts: drive, stop, hold, abort, reconfigure |

> ⚠️ **Compatibility rule:** localizer and planner are tightly coupled to the map type (a costmap localizer cannot work on a NavMap); the controller is mostly independent. Every node also has a **Dummy** plugin for setups that do not need that function.

---

## 3. NavState and the real‑time execution model

**NavState** is a shared blackboard: all modules read their inputs from it and write their outputs back. It replaces internal ROS 2 topics → less overhead, more deterministic timing, easier debugging (pose, goal, path, commands and diagnostics live in one place).

Two control loops:

| Real‑Time (RT) cycle — fast | Non‑Real‑Time cycle — slower |
|---|---|
| Perception input, odometry pose prediction, controller command, fast recovery reflexes (braking), velocity mux + smoother + publish. Triggered as soon as new perception arrives | Map updates, localization corrections (particle resampling), path planning, recovery diagnosis |
| Plugin parameter: `rt_freq` | Plugin parameter: `freq` |

**Frequency rules**

- Component frequencies (`rt_freq`, `freq` of each plugin) are what matter; `system_node.rt_freq` (default 200 Hz) is only the scheduler resolution.
- A plugin frequency can **never exceed** its system cycle — otherwise EasyNav fails to configure.
- Slow components only raise a WARN diagnostic; the schedule does not drift. With `use_real_time: true` the RT thread uses `SCHED_FIFO` priority 80.

---

## 4. Velocity output, TF frames and robot geometry

Configured **once** in `system_node`/`controller_node` and shared by all plugins:

```mermaid
flowchart LR
    C["controller proposes<br/>(CONTROLLER)"] --> MUX{"VelocityMux<br/>OVERRIDE > TAKEOVER<br/>> pause > CONTROLLER"}
    R["recovery proposes<br/>(TAKEOVER / OVERRIDE)"] --> MUX
    MUX --> S["VelocitySmoother<br/>(robot_limits)"] --> V["/cmd_vel"]
```

| Group | Parameters |
|-------|------------|
| Velocity output | Only `controller_node` publishes `cmd_vel` (Twist or TwistStamped). NaN/inf commands are discarded; on deactivation the robot brakes to an exact zero. Limits in `robot_limits` |
| TF frames (REP‑105) | `map_frame` (map), `odom_frame` (odom), `robot_frame` (base_link), `robot_footprint_frame` (base_footprint), `world_frame` (earth), `tf_prefix` (e.g., `r1` for multi‑robot) |
| Robot geometry | `robot_geometry.radius` (circumscribed, default 0.3 m), `inscribed_radius`, `height` — used by inflation, planners, safety reflexes and recovery |

**Runtime reconfiguration:** EasyNav can go *active → inactive → unconfigured → active* in the middle of a mission to change parameters or plugins; the goal is kept and localizers resume from the last pose.

---

## 5. Recovery and safety

The `recovery_node` hosts one recovery plugin — in our configs the **DiagnosticRecoveryManager**. It never overwrites velocity: it *proposes* commands to the VelocityMux.

| Level | Components |
|-------|-----------|
| **Level 0 — safety reflexes** | `CollisionSafetyReflex`: stops the robot on imminent collision, checked every RT cycle for **any** velocity source (`brake_acc`, `safety_margin`, `downsample_leaf_size`) |
| **Evaluators** (diagnose) | `no_path`, `obstacle_close` (`safe_distance`, `debounce_duration`), `controller_stuck` (3 s), `amcl_convergence` (`covariance_threshold`), `ros_graph` (miswired topics) |
| **Level 1 — mitigations** (react, lower priority first) | `retreat` / `amcl_relocalize` / `advance` (10) → `shutdown` (100) → `human_assistance` (1000) → `cancel_mission` (2000) |
| System actions | `abort_mission`, `hold_mission_progress`, `request_shutdown`, `request_reconfigure`, `request_restore_parameters` |

Other recovery plugins: `SimpleRecoveryManager` (tutorial) and `DummyRecoveryManager` (default, does nothing). In safety mode, recovery cannot reconfigure the system.

---

## 6. Plugins

Plugins live in the `easynav_plugins` repository; each one is a ROS 2 package registered with **pluginlib** and loaded from the YAML. List the installed ones with:

```bash
ros2 easynav plugins
```

| Type | Plugin (package) | Description |
|------|------------------|-------------|
| Planner | `easynav_costmap_planner` (CostmapPlanner) | A* over Costmap2D |
| Planner | `easynav_navmap_planner` (AStarPlanner) | A* over a NavMap mesh, slope‑aware |
| Planner | `easynav_simple_planner` (SimplePlanner) | A* for SimpleMap |
| Controller | `easynav_regulated_pp_controller` (RPP) | Regulated Pure Pursuit (port of Nav2's), optional Dynamic Window — **recommended for differential robots** |
| Controller | `easynav_mppi_controller` | Model Predictive Path Integral |
| Controller | `easynav_mpc_controller` | Model Predictive Controller |
| Controller | `easynav_serest_controller` | SeReST: smooth error‑responsive speed and turning |
| Controller | `easynav_vff_controller` | VFF reactive obstacle avoidance |
| Controller | `easynav_simple_controller` | Simple PID follower (testing) |
| Maps manager | `easynav_costmap_maps_manager` | Costmap2D from YAML + image (like Nav2) with obstacle and inflation filters |
| Maps manager | `easynav_navmap_maps_manager` | NavMap triangulated 3D surfaces with filters |
| Maps manager | `easynav_bonxai_maps_manager` | Bonxai probabilistic 3D voxels |
| Maps manager | `easynav_routes_maps_manager` | Routes editable in RViz2 that keep paths on them |
| Maps manager | `easynav_simple_maps_manager` | Minimal binary occupancy |
| Localizer | `easynav_costmap_localizer` (AMCLLocalizer) | AMCL over Costmap2D (+ `AmclConvergenceEvaluator`, `AmclRelocalizeMitigation`) |
| Localizer | `easynav_mhamcl_localizer` (MHAMCLLocalizer) | Multi‑Hypothesis AMCL: global localization and kidnapping recovery |
| Localizer | `easynav_navmap_localizer` (AMCLLocalizer) | AMCL for NavMap stacks, scoring 3D clouds against a Bonxai map |
| Localizer | `easynav_fusion_localizer` | UKF multi‑sensor fusion (GPS, odometry, IMU) |
| Localizer | `easynav_simple_localizer` | AMCL over SimpleMap |

Plugins are grouped in **stacks** by map representation: *Simple*, *Costmap*, *NavMap + Bonxai*.

---

## 7. One YAML file defines the whole stack

Each node has a block in **one** parameter file. Each block lists its plugins in a `*_types` array and each plugin has its own parameter block:

```yaml
controller_node:
  ros__parameters:
    controller_types: [rpp]          # ← which plugin(s)
    rpp:                             # ← parameters of that plugin
      rt_freq: 30.0
      plugin: easynav_regulated_pp_controller/RegulatedPurePursuitController

planner_node:
  ros__parameters:
    planner_types: [simple]
    simple:
      freq: 0.5
      plugin: easynav_costmap_planner/CostmapPlanner
```

| Key | Meaning |
|-----|---------|
| `*_types` | Selects the plugin instance(s), e.g. `controller_types: [rpp]` |
| `plugin` | Registered pluginlib name — must match exactly |
| `rt_freq` / `freq` | Real‑time / non‑real‑time rates in Hz |
| Dummy plugins | Placeholders for unused functions (e.g., mapping with no controller) |

> ⚠️ Dummy plugins' `cycle_time_rt` / `cycle_time_nort` use a busy‑wait that pins a CPU core. Leave them at `0.0` unless you want to simulate a slow plugin.

**Swap a controller = change two lines.** No code, no launch file changes.

---

## Module roadmap

| Page | Content |
|------|---------|
| [Setup & `ras_navigation`](easynav_setup) | Install EasyNav, the package, the launch files and which config is used for what |
| [Indoor 1: 2D Mapping](easynav_indoor_mapping) | Map the house with SLAM Toolbox while EasyNav runs in mapping mode |
| [Indoor 2: AMCL vs MH‑AMCL](easynav_indoor_navigation) | Autonomous navigation on the saved map, two localizers |
| [Outdoor: 3D NavMap navigation](easynav_outdoor) | Bake a NavMap and navigate the excavation |
| [📝 Activity](easynav_activity) | RGB‑D camera on the Jackal + extensions |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Jackal in Gazebo](jackal_gazebo) | [8 · Jackal + EasyNav](jackal_description) | [Setup & ras_navigation](easynav_setup) |
