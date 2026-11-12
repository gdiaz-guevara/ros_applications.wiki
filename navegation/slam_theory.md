🏠 [Home](Home) › [5 · SLAM](include_lidar_robot) › **SLAM Theory**

# SLAM Theory — Simultaneous Localization and Mapping

This document provides a complete theoretical foundation for SLAM (Simultaneous Localization and Mapping).  
It is intended as a reference for students working with ROS 2, Gazebo, and SLAM Toolbox.

---

# 1. What is SLAM?

SLAM stands for **Simultaneous Localization and Mapping**.  
It is the process by which a robot:

1. **Builds a map** of an unknown environment  
2. **Localizes itself** within that map  
3. **Performs both tasks at the same time**

SLAM is essential when:

- No prior map exists  
- GPS is unavailable or unreliable  
- The robot must navigate autonomously indoors  

SLAM enables robots to operate in real-world environments without external positioning systems.

---

# 2. Why SLAM is Challenging

SLAM is fundamentally difficult because:

- Sensor data is noisy  
- Odometry drifts over time  
- The robot does not know its initial pose  
- The environment may contain dynamic objects  
- The robot must detect when it revisits a place (loop closure)  
- The map and the robot pose depend on each other  

SLAM solves a **circular dependency**:

- To build a map, the robot needs to know where it is  
- To know where it is, the robot needs a map  

SLAM algorithms maintain a **probabilistic estimate** of both simultaneously.

---

# 3. SLAM System Architecture

A modern SLAM system is composed of two major components:

## 3.1 Front-End (Perception)
Responsible for processing sensor data.

Tasks include:
- Feature extraction  
- Scan matching  
- Motion estimation  
- Data association  
- Outlier rejection  

The front-end produces **relative pose constraints** between robot positions.

## 3.2 Back-End (Optimization)
Responsible for maintaining global consistency.

Tasks include:
- Pose graph construction  
- Loop closure detection  
- Nonlinear optimization  
- Error minimization  

The back-end produces:
- A globally consistent map
- A corrected trajectory

```mermaid
flowchart LR
    S["/scan"] --> FE["Front-end<br/>scan matching"]
    O["/odom + TF"] --> FE
    FE -- "pose constraints" --> BE["Back-end<br/>pose graph + loop closure<br/>(Ceres optimizer)"]
    BE --> M["/map<br/>(occupancy grid)"]
    BE --> T["TF map → odom"]
```

---

# 4. Sensors Used in SLAM

SLAM can use various sensors depending on the environment and robot platform.

## 4.1 LiDAR
- Provides accurate range measurements  
- Robust to lighting conditions  
- Ideal for indoor mapping  
- Used in 2D SLAM Toolbox  

## 4.2 Cameras
- RGB, stereo, or depth  
- Used in visual SLAM  
- Requires feature-rich environments  

## 4.3 IMU
- Provides angular velocity and acceleration  
- Helps during fast motion  
- Reduces drift  

## 4.4 Wheel Odometry
- Provides short-term motion estimates  
- Drifts over time  
- Used as a prior for scan matching  

---

# 5. Core Concepts in SLAM

## 5.1 Odometry
Odometry provides an estimate of the robot’s motion based on wheel encoders or IMU.  
It is accurate in the short term but accumulates drift.

SLAM uses odometry as a **prediction**, not as truth.

## 5.2 Scan Matching
Aligns consecutive LiDAR scans to estimate motion.

Common techniques:
- ICP (Iterative Closest Point)  
- Correlative scan matching  

Scan matching reduces drift and improves pose estimation.

## 5.3 Loop Closure
Detects when the robot revisits a previously mapped location.

Benefits:
- Corrects accumulated drift  
- Improves global map consistency  
- Enables long-term navigation  

Loop closure is essential for high-quality maps.

## 5.4 Pose Graph Optimization
Represents the SLAM problem as a graph:

- Nodes = robot poses  
- Edges = constraints (odometry, scan matching, loop closures)  

Optimization solves for the configuration of poses that best satisfies all constraints.

```mermaid
flowchart LR
    x0((x0)) -- odom --> x1((x1)) -- odom --> x2((x2)) -- odom --> x3((x3)) -- odom --> x4((x4))
    x4 -. "loop closure<br/>(same place as x0)" .-> x0
```

Each circle is a robot pose (a *node*); each arrow is a measured relative motion (an *edge*). Odometry edges accumulate error; when the robot recognizes a place it saw before, a **loop‑closure** edge is added and the optimizer bends the whole trajectory to satisfy it, removing the accumulated drift.

---

# 6. Types of SLAM

## 6.1 2D SLAM
- Uses 2D LiDAR  
- Produces occupancy grid maps  
- Ideal for indoor mobile robots  
- Implemented by SLAM Toolbox  

## 6.2 3D SLAM
- Uses 3D LiDAR or depth cameras  
- Produces point clouds or voxel maps  
- Used in drones, autonomous cars, and outdoor robots  

## 6.3 Visual SLAM
- Uses cameras  
- Requires feature-rich environments  
- Sensitive to lighting changes  

## 6.4 Multi-Robot SLAM
- Multiple robots share maps and constraints  
- Enables large-scale exploration  

---

# 7. Maps in SLAM

## 7.1 Occupancy Grid Maps
A 2D grid where each cell is:
- Free  
- Occupied  
- Unknown  

Used for:
- Navigation  
- Path planning  
- Obstacle avoidance  

## 7.2 Point Cloud Maps
A 3D representation of the environment.

Used for:
- High-resolution mapping  
- Reconstruction  
- Outdoor navigation  

---

# 8. SLAM Failure Modes

SLAM can fail due to:

- Poor odometry  
- Fast rotations  
- Featureless environments  
- Dynamic obstacles  
- Incorrect sensor mounting  
- TF inconsistencies  
- Low LiDAR update rate  
- Missing loop closures  

Students must learn to diagnose:
- TF tree errors  
- Sensor noise  
- Incorrect frame alignment  
- Poor scan matching  

---

# 9. SLAM in ROS 2

A functional SLAM system in ROS 2 requires:

## 9.1 Essential Topics
- `/scan` — LiDAR data  
- `/tf` and `/tf_static` — transforms  
- `/odom` — odometry  

## 9.2 Essential Frames — and who publishes them

```mermaid
flowchart LR
    map -- "SLAM Toolbox" --> odom -- "Gazebo DiffDrive / OdometryPublisher<br/>(real robot: wheel encoders)" --> base_link -- "robot_state_publisher (URDF)" --> rplidar_link
```

| Transform | Publisher | Behavior |
|-----------|-----------|----------|
| `map → odom` | SLAM Toolbox | Jumps when the map is corrected (loop closure) |
| `odom → base_link` | Odometry | Smooth and continuous, but drifts |
| `base_link → rplidar_link` | robot_state_publisher | Fixed (from the URDF) |

> 💡 Why not `map → base_link` directly? Because `base_link` would then have two parents (odometry *and* SLAM). REP‑105 solves it with this chain: SLAM corrects the **drift** by moving `odom` inside `map`, while odometry keeps the robot motion smooth.

## 9.3 Essential Tools
- RViz2  
- SLAM Toolbox  
- Nav2  

---

# 10. Summary

SLAM is the process of building a map while simultaneously estimating the robot’s pose.  
It combines:

- Sensor fusion  
- Scan matching  
- Loop closure  
- Pose graph optimization  

SLAM Toolbox provides a robust 2D SLAM solution for ROS 2 and is ideal for teaching, simulation, and real robots.

This theoretical foundation prepares students to implement SLAM on the P3DX robot using ROS 2 and Gazebo.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Adding a LiDAR](include_lidar_robot) | [5 · SLAM](include_lidar_robot) | [SLAM Implementation](slam_implementation) |
