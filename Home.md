# 🤖 ROS 2 Applications — Course Wiki

Welcome! This wiki contains **all the material of the ROS Applications course**: theory, step‑by‑step tutorials, complete code, and graded activities.
Every example was written for and **tested on ROS 2 Jazzy + Gazebo Harmonic (Ubuntu 24.04)**.

By the end of the course you will take a mobile robot (the **Pioneer 3‑DX**) from an empty package to a robot that **maps its environment, localizes itself, and navigates autonomously — indoors and outdoors with GPS**. Then you will apply everything to a second, research‑grade robot (the **Clearpath Jackal**) with a second navigation framework, **EasyNav**, including 3D outdoor terrain.

> 🚀 **New here? Start with [Environment Setup](Environment-Setup)** — it installs everything you need for the whole semester in one go.

---

## 🗺️ Learning path

The modules are designed to be followed **in order**: each one uses what you built in the previous one.

```mermaid
flowchart LR
    A["0. Setup"] --> B["1. TF2"]
    B --> C["2. URDF & Xacro"]
    C --> D["3. Gazebo Sim"]
    D --> E["4. ROS 2 ↔ Gazebo Bridge"]
    E --> F["5. SLAM"]
    F --> G["6. Nav2 (P3DX)"]
    G --> H["7. Outdoor Nav (GPS)"]
    H --> I["8. Jackal + EasyNav"]
    I --> J["9. ros2_control"]
    J --> K["10. MoveIt 2"]
```

| Robot | Navigation framework | Modules |
|-------|----------------------|---------|
| 🤖 Pioneer 3‑DX | **Nav2** | 2 → 7 |
| 🚙 Clearpath Jackal | **EasyNav** | 8 |
| 🤖 NAO humanoid, P3DX, Jackal | **ros2_control** (industrial control) | 9 |
| 🤖 NAO arms, your own arm | **MoveIt 2** (motion planning) | 10 |

---

## 📚 Course modules

| # | Module | What you will build | Start here | Activity |
|---|--------|---------------------|------------|----------|
| 0 | **Environment Setup** | A working ROS 2 Jazzy + Gazebo workspace | [Setup](Environment-Setup) | — |
| 1 | **TF2 — Coordinate frames** | Broadcasters and listeners; a turtle that chases another turtle | [Introduction to TF2](Introduction-to-TF2) | [TF2 Activity](TF2-Activity) |
| 2 | **URDF & Xacro** | A complete Pioneer 3‑DX model (wheels, caster, sonars, meshes) | [Introduction to URDF](Introduction_to_URDF) | [URDF Activity](Activity-urdf) |
| 3 | **Gazebo Sim (Harmonic)** | Worlds, sensors, noise models and a custom GUI written in SDF | [Intro to Gazebo](intro_gazebo_sim) | [Gazebo Activity](gazebo_activity) |
| 4 | **ROS 2 ↔ Gazebo Bridge** | The P3DX driving in Gazebo, controlled from ROS 2 | [ros_gz_bridge](ros_gz_bridge) | [Bridge Activity](gz-activity) |
| 5 | **SLAM** | A LiDAR on the robot and a map built with SLAM Toolbox | [Add a LiDAR](include_lidar_robot) | [SLAM Activity](slam_activity) |
| 6 | **Nav2** | Autonomous navigation on your map with AMCL + Nav2 | [Nav2 Overview](nav_overview) | [Nav2 Activity](nav_activity) |
| 7 | **Outdoor Navigation** | GPS + IMU fusion with a dual EKF and GPS waypoint following | [NavSat Concepts](nav_sat_concepts) | [Outdoor Activity](nav_sat_activity) |
| 8 | **Jackal + EasyNav** | A modular robot description and launch design; EasyNav indoor (AMCL / MH‑AMCL) and outdoor 3D navigation | [Jackal Description](jackal_description) · [EasyNav Overview](easynav_overview) | [EasyNav Activity](easynav_activity) |
| 9 | **ros2_control (Industrial robotics)** | Controller manager, hardware interfaces, NAO humanoid with trajectory controllers, `diff_drive_controller`, a C++ hardware plugin | [ros2_control Overview](ros2_control_overview) | [ros2_control Activity](ros2_control_activity) |
| 10 | **MoveIt 2** | Install MoveIt, plan with the Panda demo, connect MoveIt to the NAO **without the Setup Assistant**, plan from Python | [MoveIt Overview](moveit_overview) | [MoveIt Activity](moveit_activity) |

> 🆘 Stuck? Check the **[Troubleshooting & FAQ](Troubleshooting)** page — it collects the most common errors of the course and how to fix them.

---

## 🧭 How to use this wiki

- Use the **sidebar** (right side) to jump to any page. Every page also has **⬅️ Previous / Next ➡️** links at the bottom.
- Code blocks are **complete and copy‑paste ready**. When a block shows only a fragment, the text says exactly where it goes.
- Commands are meant to be run from the **root of your workspace** (`~/ras_ws`) unless stated otherwise.
- Boxes like these highlight important information:

> 💡 **Tip** — a shortcut or good practice.

> ⚠️ **Warning** — a common mistake that will break your build or simulation.

> ✅ **Checkpoint** — what you should see if everything works. If you don't, stop and fix it before continuing.

---

## 🧩 Course repository

All the reference code lives in **[gdiaz-guevara/ros_applications](https://github.com/gdiaz-guevara/ros_applications)**:

```text
ros_applications/
├── learning_tf2_py/       # Module 1 — TF2 broadcasters and listeners
├── rasbot_description/    # Module 2 — P3DX URDF/Xacro + meshes
├── p3dx_gazebo/           # Modules 4–5 — Gazebo worlds, bridge, launch files
├── jackal_description/    # Module 8 — Jackal URDF/Xacro + meshes
├── jackal_gazebo/         # Module 8 — modular launch, worlds (house, excavation...), models
├── ras_navigation/        # Modules 5–8 — SLAM, Nav2 (P3DX) and EasyNav (Jackal) configs
├── nao_gz_controller/     # Module 9 — NAO humanoid with ros2_control
├── p3dx_ros2_control/     # Module 9 — P3DX with diff_drive_controller (Gazebo + mock)
├── my_robot_hardware/     # Module 9 — minimal C++ hardware interface plugin
└── nao_moveit_config/     # Module 10 — MoveIt 2 configuration for the NAO
```

> 💡 You are expected to **build these packages yourself** following the wiki. Use the repository to compare your work, and to download assets you cannot create by hand (the **meshes** of the robot and the **turtlebot3_world** model).

---

## 🎓 Who is this wiki for?

- Students learning ROS 2 for the first time
- Engineers moving from ROS 1 to ROS 2
- Educators looking for a modular, hands‑on robotics curriculum
- Anyone who wants to understand ROS 2 through **real applications**
