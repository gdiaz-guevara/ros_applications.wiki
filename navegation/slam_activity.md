# Activity — LIDAR Integration & Multi‑SLAM Navigation (ROS 2 Jazzy)

This activity extends the URDF modeling exercises from Activity 4 and Activity 5.  
Students will integrate LIDAR sensors into their robots, generate point clouds, and implement multiple SLAM algorithms inside a navigation package.

The goal is to practice:
- URDF sensor integration  
- Point cloud and scan visualization  
- SLAM algorithms in ROS 2 Jazzy  
- Navigation package creation  
- Multi‑SLAM evaluation  

---

# Part 1 — Activity 4 Extension: Add a LIDAR to the 6‑DOF Robotic Arm

In Activity 4, you modeled a 6‑DOF robotic arm.  
Now you must **add a LIDAR sensor** to the arm to generate a point cloud of the robot’s workspace.

## Requirements

1. Add a LIDAR to the URDF of the arm.
   - You may use a 2D LIDAR (RPLIDAR A2/A3, Hokuyo) or a 3D LIDAR (Velodyne, Ouster).
   - The sensor may be mounted on:
     - the wrist  
     - the end‑effector  
     - or the base of the arm  

2. The LIDAR must publish:
   - `/scan` for 2D LIDAR  
   - `/points` or `/points_raw` for 3D LIDAR  

3. Visualize the sensor data in RViz2.

4. The LIDAR in this part is **not used for SLAM**.  
   It is only for:
   - workspace perception  
   - point cloud visualization  
   - sensor integration practice  

---
# Part 2a — Activity 5 Extension: Junior‑2 Mobile Robot (Option A)

Create a new package:

    ros2 pkg create <your_robot>_navigation --build-type ament_cmake

This package must include:

- SLAM configuration  
- Navigation launch files  
- Map files  
- Parameter files  
- TF and topic remapping if needed  

You must include **two SLAM algorithms**:

---

## SLAM Algorithm 1 (Mandatory): SLAM Toolbox

You must include the SLAM Toolbox configuration and launch file developed in class.

Requirements:

- `slam.config`  
- `slam.launch.py`  
- Working `/scan` topic  
- Working TF tree (`map → odom → base_link → laser`)  
- Ability to generate a map  

---

## SLAM Algorithm 2 (Mandatory): Choose ONE Additional SLAM System

You must integrate **one** of the following SLAM algorithms into your navigation package.

Each option includes the official repository link.

---

### Option A — Cartographer (2D/3D SLAM)

Cartographer is a real‑time SLAM system developed by Google.

Repository (ROS 2 Jazzy, TurtleBot3 example):  
https://github.com/ROBOTIS-GIT/turtlebot3/tree/jazzy/turtlebot3_cartographer

Requirements:
- Use your robot’s `/scan` topic  
- Provide a `cartographer.lua` configuration  
- Provide a `cartographer.launch.py` file  
- Generate a 2D map  

---

### Option B — ORB‑SLAM3 (Visual SLAM)

ORB‑SLAM3 requires a **RGB‑D camera**.  
You must add a camera to your robot URDF.

Repository:  
https://github.com/Mechazo11/ros2_orb_slam3

Requirements:
- Add a RGB‑D camera to your robot  
- Publish `/camera/color/image_raw` and `/camera/depth/image_raw`  
- Run ORB‑SLAM3 in RGB‑D mode  
- Visualize the pose graph in RViz2  

---

### Option C — RTAB‑Map (RGB‑D / LiDAR SLAM)

RTAB‑Map supports:
- RGB‑D SLAM  
- LiDAR SLAM  
- Multi‑modal fusion  

Repository:  
https://github.com/introlab/rtabmap_ros

Requirements:
- Add either a RGB‑D camera or a 3D LIDAR  
- Launch `rtabmap.launch.py`  
- Generate a 3D map or 2D projection  
- Visualize the graph and map in RViz2  

---

# Part 2B — Activity 5 Option B: Robotic Arm (Workspace SLAM)

If you chose **Option B — Robotic Arm** in Activity 5, you must perform **workspace SLAM**.

The arm does not navigate; instead, it **moves the sensors**, and the SLAM algorithm reconstructs the environment around the arm.

This technique is commonly used in:
- workspace calibration  
- object scanning  
- bin‑picking perception  
- industrial inspection  

---

## Valid Sensor Configurations

You must select ONE of the following:

### ✔ Configuration A — 2D LIDAR + RGB‑D Camera (Recommended)
Supports:
- SLAM Toolbox  
- Cartographer 2D  
- ORB‑SLAM3 (RGB‑D)  
- RTAB‑Map (RGB‑D)  

### ✔ Configuration B — 3D LIDAR + Color Camera
Supports:
- Cartographer 3D  
- RTAB‑Map (LiDAR mode)  

### ❌ Not allowed:
- Only 2D LIDAR  
- Only RGB camera  
- Only 3D LIDAR  

---

## Requirements for Option B

1. Add the chosen sensor configuration to the URDF.
2. Mount the sensors on the **wrist** or **end‑effector**.
3. Create a **scanning trajectory** for the arm:
   - Arc motion  
   - Grid sweep  
   - Circular scan  
4. Run SLAM to reconstruct the workspace.
5. Visualize in RViz2:
   - LIDAR scans  
   - RGB‑D images (if applicable)  
   - SLAM map  
   - TF tree  
   - Arm motion  

---


# Part 3 — Deliverables

Each team must submit:

1. Updated URDF with:
   - LIDAR for the arm  
   - LIDAR for the mobile robot (you can have 2 Lidar's for 3D SLAM) 
   - RGB‑D camera (if using ORB‑SLAM3 or RTAB‑Map)  

2. Navigation package:
   - `<robot>_navigation/launch/slam.launch.py`
   - `<robot>_navigation/launch/cartographer.launch.py` or equivalent  
   - `<robot>_navigation/config/slam.config`
   - `<robot>_navigation/config/cartographer.lua` or equivalent  

3. RViz2 configuration showing:
   - LIDAR scans  
   - Point clouds  
   - SLAM map  
   - TF tree  

4. A short demo video showing:
   - Robot moving  
   - SLAM running  
   - Map being generated  
---

# Navigation

- [Back to Home](Home)
- [Before: SLAM Implementation](slam_implementation)