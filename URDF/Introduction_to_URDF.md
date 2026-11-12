🏠 [Home](Home) › **2 · URDF & Xacro**

# Introduction to URDF

URDF (Unified Robot Description Format) is the XML-based format used in ROS 2 to describe the physical structure of a robot. It defines:

- the robot’s rigid bodies (*links*)
- the joints connecting them
- their geometry and appearance
- their inertial and collision properties
- and the coordinate frames that form the robot’s kinematic tree

URDF is the foundation for visualization, simulation, motion planning, and many higher‑level robotics tools in ROS 2.

This module introduces URDF step by step, starting from simple objects and gradually building toward a complete robot model using xacro, inertial models, collision geometry, and multiple joint types.

---

## Learning Objectives

By the end of this module, you will be able to:

- Describe robots using URDF and xacro
- Understand the difference between link origins and joint origins
- Define materials, collisions, and inertial properties
- Build multi‑link robots with different joint types
- Visualize robot models in RViz2
- Prepare robot descriptions for simulation and manipulation frameworks

---

## What We Will Build

Throughout this module, you will progressively construct a robot model that includes:

- a base
- multiple links
- fixed joints
- revolute joints
- prismatic joints
- materials and colors
- collision geometry
- inertial models
- xacro macros and constants
- sensor frames

At the end, you will assemble a complete **Pioneer 3‑DX** and visualize it in RViz2 using `urdf_launch`.

---

## Prerequisites

Before starting this module, you should be familiar with:

- ROS 2 workspaces and packages
- RViz2 basics
- TF2 concepts (frames, transforms, kinematic trees)
- Launch files

If you completed the **TF2 module**, you are fully prepared.

---

## Module Structure

| # | Page | You will learn |
|---|------|----------------|
| 1 | [Preparing the Package](Preparing-the-Package) | Create `rasbot_description` and a launch file to view any URDF |
| 2 | [Core Concepts](Core-Concepts) | Links, joints, origins, the kinematic tree |
| 3 | [Creating Basic Objects](Creating-Basic-Objects) | Boxes, cylinders, spheres, meshes |
| 4 | [Multiple Shapes](Multiple-Shapes) | Several shapes per link, joints between links |
| 5 | [Origins](Origins) | Link origin vs joint origin |
| 6 | [Materials](Materials) | Colors |
| 7 | [Collision Geometry](Collision-Geometry) | What the physics engine "touches" |
| 8 | [Inertial Models](Inertial-Models) | Mass and inertia (needed by Gazebo) |
| 9 | [Xacro](Xacro) | Properties, math, macros, includes |
| 10 | [P3DX: Robot Base](Building-the-Robot-Base) | The real Pioneer 3‑DX chassis with meshes |
| 11 | [Joint Types](Joint-Types-Movement) | fixed, revolute, continuous, prismatic… |
| 12 | [P3DX: Wheels](Adding-Wheels) / [Caster](Adding-Casters) / [Sonars](Adding-Sensors) | The complete robot |
| 13 | [Using Meshes](Include-Meshes) | Importing your own CAD parts |
| 14 | [Tools & Plugins](Tools-Plugins-for-URDF-2026) | CAD → URDF workflows |
| 15 | [Summary](Summary) and [📝 Activity](Activity-urdf) | |

The final result of the module — the Pioneer 3‑DX in RViz2:

![Pioneer 3-DX URDF in RViz2](images/urdf/p3dx_rviz.png)

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 TF2 Activity](TF2-Activity) | [2 · URDF & Xacro](Introduction_to_URDF) | [Preparing the Package](Preparing-the-Package) |
