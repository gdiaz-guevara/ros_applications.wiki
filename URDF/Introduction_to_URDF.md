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

At the end, you will assemble a complete robot and visualize it in RViz2 using `urdf_launch`.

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

This module is divided into the following sections:

1. **Introduction to URDF**
2. **Preparing the Package**
3. **Core Concepts**
4. **Creating Basic Objects**
5. **Origins**
6. **Materials**
7. **Collision Geometry**
8. **Inertial Models**
9. **Xacro (Macros, Constants, Math)**
10. **Joints**
11. **Supported Mesh Formats**
12. **Final Robot Assembly**
13. **Summary**
14. **Activity**

Each section includes explanations, examples, and small exercises.

---

# Navigation

- [Back to Home](Home)
- [Before: Introduction to TF2](Introduction-to-TF2)
- [Next: Preparing the Package](Preparing-the-Package)
