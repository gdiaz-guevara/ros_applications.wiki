🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **Tools & Plugins**

# Tools & Plugins for URDF (2026)

Writing a URDF by hand is perfect for learning — but real robots start in a **CAD tool**. This page lists the tools roboticists use to go from CAD to URDF, clean meshes, and debug descriptions.

```mermaid
flowchart LR
    CAD["CAD design<br/>(SolidWorks, Onshape,<br/>Fusion 360, FreeCAD)"] -->|exporter| U["URDF + meshes"]
    U --> M["Mesh cleanup<br/>(Blender, MeshLab)"]
    M --> X["Xacro refactor<br/>(by hand)"]
    X --> V["Validate<br/>(check_urdf, RViz, Gazebo)"]
```

---

## 1. CAD → URDF exporters

| Tool | Exporter | What you get | Link |
|------|----------|--------------|------|
| **SolidWorks** | `sw_urdf_exporter` (official ROS exporter) | Full URDF tree with joints, masses, inertias and STL meshes | http://wiki.ros.org/sw_urdf_exporter |
| **Onshape** (cloud, free for students) | `onshape-to-robot` | URDF/SDF/MuJoCo from an assembly with mates | https://github.com/Rhoban/onshape-to-robot |
| **Fusion 360** | `fusion2urdf` / ACDC4Robot | URDF + meshes from a Fusion design | https://github.com/syuntoku14/fusion2urdf · https://github.com/bionicdl-sustech/ACDC4Robot |
| **FreeCAD** (open source) | CROSS / RobotCAD workbench | Build links/joints in FreeCAD and export URDF/Xacro | https://github.com/drfenixion/freecad.cross |
| **Blender** | Phobos | Model, edit and export URDF/SDF robots | https://github.com/dfki-ric/phobos |
| **URDF Kitchen** | — | GUI to assemble STL parts into a URDF and compute inertias | https://github.com/Ninagawa123/URDF_kitchen |

> ⚠️ Exporters are a **starting point**. Always review the result: frame names, axes, inertias and mesh scale are frequently wrong.

## 2. Mesh tools

| Tool | Use it to | Link |
|------|-----------|------|
| **MeshLab** | Reduce polygons (*Quadric Edge Collapse Decimation*), fix normals, convert formats | https://www.meshlab.net |
| **Blender** | Re‑center the origin of a part, scale (mm → m), merge/split parts, export DAE with colors | https://www.blender.org |

Rules of thumb:

- Units in **meters**: CAD exports are often in millimeters → `scale="0.001 0.001 0.001"`
- Visual meshes: < 50k triangles per part. Collision: use **primitives** or a decimated convex mesh.
- Put each part's **origin at its joint**: it makes the joint origins in your URDF trivial.

## 3. Validation and debugging

| Tool | Command / Link |
|------|----------------|
| `check_urdf` | `check_urdf robot.urdf` — validates the tree |
| `urdf_to_graphviz` | `urdf_to_graphviz robot.urdf` — PDF of links and joints |
| RViz2 + `urdf_launch` | `ros2 launch rasbot_description display.launch.py model:=...` |
| Gazebo Sim | Loads the URDF (converted to SDF) and simulates the physics: https://gazebosim.org |

## 4. Where the URDF goes next

| Framework | Uses the URDF for | Link |
|-----------|-------------------|------|
| **Gazebo Sim** (Harmonic) | Physics, sensors, plugins | https://gazebosim.org/docs/harmonic |
| **ros2_control** | Hardware interfaces and controllers declared inside the URDF | https://control.ros.org |
| **MoveIt 2** | Kinematics, collision checking, motion planning (adds an SRDF) | https://moveit.ai |
| **Nav2** | Robot footprint and sensor frames (via TF) | https://docs.nav2.org |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Using Meshes](Include-Meshes) | [2 · URDF & Xacro](Introduction_to_URDF) | [URDF Summary](Summary) |
