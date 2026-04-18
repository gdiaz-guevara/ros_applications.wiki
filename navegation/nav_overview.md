# NAV2 Course — Overview and Module Context

This repository contains the course material for **NAV2 — Robotics Platforms Level 2**.
It complements the slide deck and provides context, learning objectives, and practical guidance for each module.

## Purpose
Provide students with a complete, hands‑on introduction to autonomous navigation using ROS 2 (Jazzy) and NAV2. The course covers:
- Navigation fundamentals and occupancy grids
- Path planning algorithms (Dijkstra, A*, D*, RRT)
- NAV2 architecture and components
- Behavior Trees (BTs) for mission orchestration
- Localization (AMCL) and SLAM integration
- Parameter tuning and launch patterns
- Simulation with Gazebo and TurtleBot3 examples

## Structure
The course is organized into modules. Each module contains:
- Learning objectives
- Core content
- Practical notes
- Video slots (placeholders)
- Lab exercises

Modules (high level):
1. What is Robotic Navigation?
2. NAV2 Concept & Architecture
3. Map Representation (occupancy grids)
4. Path Planning (Dijkstra, A*, D*, RRT)
5. Historical Algorithms & ROS1 (Bug family)
6. NAV2 Components & Algorithms
7. Behavior Trees (theory and practice)
8. Why BTs for Navigation
9. Localization (AMCL)
10. NAV2 Parameterization (nav2_params.yaml)
11. Launch Patterns (RewrittenYaml, namespaces)
12. Simulation & TurtleBot3
13. Labs & Assignments
14. Community & Continued Learning

## How to use this repo
- Slides: use the provided PDF/slide deck for lecture material.
- Examples: copy the YAML and launch templates into `ras_navigation/params` or `ras_navigation/config` and `ras_navigation/launch`.
- Labs: follow the lab exercises in Module 11. Submit URDF updates, navigation package, RViz config, and a short demo video.

## Deliverables (student teams)
- Updated URDF(s) with sensors (LIDAR, RGB‑D if required)
- `<robot>_navigation` package with:
  - `launch/slam.launch.py`
  - `launch/<chosen_slam>.launch.py`
  - `config/slam.config` and `config/nav2.yaml`
- RViz2 configuration showing scans, point clouds, map, and TF tree
- Short demo video (2–4 minutes)

## Instructor notes
- Each module is designed for a 90–120 minute session (lecture + lab).
- Replace video placeholders with recorded demos or curated public videos.
- Provide a starter workspace with `ras_navigation` package, URDFs, and example maps.

## References
- NAV2 documentation: https://navigation.ros.org
- PythonRobotics: https://github.com/AtsushiSakai/PythonRobotics
- Cartographer (TurtleBot3 Jazzy example): https://github.com/ROBOTIS-GIT/turtlebot3/tree/jazzy/turtlebot3_cartographer
- ORB‑SLAM3 (ROS2 port): https://github.com/Mechazo11/ros2_orb_slam3
- RTAB‑Map ROS: https://github.com/introlab/rtabmap_ros

---

This overview is intended to be a companion to the course slides and labs. Students should copy the example configs and launches into their `ras_navigation` package and adapt robot-specific frames, topics, and limits as needed.

# Navigation

- [Back to Home](Home)
- [Next: Localization ACML](nav_amcl)
