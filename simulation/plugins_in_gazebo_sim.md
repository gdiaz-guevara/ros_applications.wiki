🏠 [Home](Home) › [3 · Gazebo Sim](intro_gazebo_sim) › **Plugins & Summary**

# Plugins in Gazebo Sim (Harmonic) + Module Summary

Plugins are the mechanism that makes Gazebo modular: **almost everything you used in this module is a plugin** — physics, sensors, the 3D view, the play button. This chapter explains the types of plugins, how they are loaded and which ones you will use with the P3DX. No C++ required.

---

# 1. What is a plugin?

A plugin is a **shared library (`.so`) loaded at runtime** when it is referenced in an SDF file. It can:

- step the physics, update sensors, publish the scene (world systems)
- drive a robot or move joints (model systems)
- add panels and tools to the interface (GUI plugins)

In Gazebo Sim the server‑side plugins are called **systems**.

---

# 2. Where a plugin goes defines what it controls

```mermaid
flowchart TD
    W["world"] --> WP["world systems<br/>Physics, Sensors, Imu, NavSat,<br/>UserCommands, SceneBroadcaster, Contact"]
    W --> M["model"]
    M --> MP["model systems<br/>DiffDrive, JointStatePublisher,<br/>OdometryPublisher, JointPositionController"]
    M --> L["link"] --> S["sensor<br/>(configured in SDF, updated by a world system)"]
    W --> G["gui"]
    G --> GP["GUI plugins<br/>MinimalScene, WorldControl,<br/>ImageDisplay, VisualizeLidar"]
```

| Placed inside | Type | Examples |
|---------------|------|----------|
| `<world>` | World system | `Physics`, `Sensors`, `Imu`, `NavSat`, `Contact`, `UserCommands`, `SceneBroadcaster` |
| `<model>` (or `<gazebo>` in URDF) | Model system | `DiffDrive`, `JointStatePublisher`, `OdometryPublisher`, `JointPositionController` |
| `<gui>` | GUI plugin | `MinimalScene`, `WorldControl`, `WorldStats`, `ImageDisplay`, `VisualizeLidar`, `Teleop` |

---

# 3. Syntax

```xml
<plugin filename="LIBRARY" name="CLASS">
  <!-- optional configuration -->
</plugin>
```

| Attribute | Server systems | GUI plugins |
|-----------|----------------|-------------|
| `filename` | Library name, e.g. `gz-sim-diff-drive-system` | Plugin name, e.g. `ImageDisplay` |
| `name` | C++ class, e.g. `gz::sim::systems::DiffDrive` | Any title, e.g. `"Image Display"` |

> ⚠️ A typo in `filename` or `name` prints `Failed to load system plugin` in the terminal — but the simulation **keeps running** without that functionality. Always read the terminal output when something "does nothing".

---

# 4. A model plugin in action: DiffDrive

This is the plugin that will move the P3DX in the next module. It converts velocity commands into wheel speeds and publishes odometry:

```xml
<plugin filename="gz-sim-diff-drive-system" name="gz::sim::systems::DiffDrive">
  <left_joint>p3dx_left_wheel_joint</left_joint>
  <right_joint>p3dx_right_wheel_joint</right_joint>
  <wheel_separation>0.316</wheel_separation>
  <wheel_radius>0.09</wheel_radius>
  <topic>cmd_vel</topic>            <!-- input:  gz.msgs.Twist -->
  <odom_topic>odom</odom_topic>     <!-- output: gz.msgs.Odometry -->
</plugin>
```

Try it **now**, without ROS, with the demo world shipped with Gazebo:

```bash
gz sim -r diff_drive.sdf
# in another terminal: make the blue vehicle drive in a circle
gz topic -t /model/vehicle_blue/cmd_vel -m gz.msgs.Twist -p "linear: {x: 0.5}, angular: {z: 0.3}"
```

---

# 5. Lifecycle of a system (conceptual)

```text
Configure  → read the SDF parameters, find joints/links       (once)
PreUpdate  → apply commands before the physics step            (every step)
Update     → the physics engine advances
PostUpdate → read the new state, publish sensor data / odometry (every step)
```

Writing your own system means implementing these functions in C++ and compiling a `.so` with CMake — out of the scope of this course, but now you know what happens inside.

---

# 6. Plugins you will use with the P3DX

| Plugin | Where | Purpose | Module |
|--------|-------|---------|--------|
| `DiffDrive` | robot | `cmd_vel` → wheels, odometry | ROS 2 ↔ Gazebo |
| `JointStatePublisher` | robot | wheel angles → `joint_states` | ROS 2 ↔ Gazebo |
| `OdometryPublisher` | robot | ground‑truth odometry for SLAM | SLAM |
| `Sensors` + `gpu_lidar` | world + robot | LiDAR scans | SLAM |
| `Imu`, `NavSat` | world + robot | IMU and GPS | Outdoor navigation |

---

# 7. Module summary

## What you learned

- How a world is structured: systems, lights, models, links, joints, sensors
- That **sensors need world systems**, and that declaring any plugin disables the defaults
- How to reuse **Fuel** models (URL or `model://` + `GZ_SIM_RESOURCE_PATH`)
- How to simulate IMU, cameras, depth, RGB‑D, LiDAR, contact, magnetometer, GPS and thermal sensors
- How to add **realistic noise** — and to validate it with `gz sdf -k`
- How to build a complete **GUI layout** inside the SDF
- The three families of plugins and how they are loaded

## Cheat sheet

```bash
gz sim -r world.sdf          # run          | gz sim -s -r world.sdf   # server only
gz sdf -k world.sdf          # validate     | gz topic -l / -e -t /x   # topics
gz model --list              # models       | gz service -l            # services
```

## What comes next

In the next module, **[ROS 2 ↔ Gazebo Bridge](ros_gz_bridge)**, you will spawn the **Pioneer 3‑DX** you modeled in URDF inside Gazebo, add `DiffDrive` and `JointStatePublisher`, and connect everything to ROS 2 with `ros_gz_bridge` so you can drive it with `cmd_vel` and see it in RViz2.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [GUI from Scratch](gui_from_scratch) | [3 · Gazebo Sim](intro_gazebo_sim) | [📝 Gazebo Activity](gazebo_activity) |
