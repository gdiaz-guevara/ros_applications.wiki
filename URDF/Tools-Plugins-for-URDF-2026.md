# Tools & Plugins for URDF (2026)

Modern robot design requires a combination of CAD tools, mesh processing utilities, and URDF‑aware plugins.  
This chapter presents the most relevant tools used in robotics today, all compatible with URDF/Xacro and ROS2.

Each tool includes:

- what it does  
- why it matters for URDF  
- plugin or exporter  
- reference link (inside code blocks)  

---

# 1. Blender (with URDF Add‑ons)

Blender is one of the most powerful tools for mesh editing, cleanup, and visualization.

## Why it matters
- clean and repair meshes  
- reduce polygon count  
- scale CAD models  
- preview robot articulation  
- import/export URDF  

## Plugins

### URDF Importer 
```
https://github.com/HoangGiang93/urdf_importer
```

---

# 2. FreeCAD (URDF Workbench)

FreeCAD is a free, parametric CAD tool with native URDF support.

## Why it matters
- design mechanical parts  
- assign joints  
- export URDF directly  
- generate collision meshes  

## Plugin
```
https://wiki.freecad.org/Robot_Workbench
```

---

# 3. SolidWorks (Official URDF Exporter)

SolidWorks is widely used in industry and robotics labs.

## Why it matters
- exports full URDF trees  
- includes joints, inertia, masses  
- generates meshes automatically  

## Plugin (Official ROS Exporter)
```
https://wiki.ros.org/sw_urdf_exporter
```

---

# 4. Onshape (Cloud CAD + URDF Exporter)

Onshape is a cloud‑based CAD tool with real‑time collaboration.

## Why it matters
- no installation  
- collaborative design  
- URDF export app available  

## URDF Exporter App
```
https://www.onshape.com
```

---

# 5. Fusion 360 (Community URDF Exporters)

Fusion 360 is extremely popular among students and makers.

## Why it matters
- easy to learn  
- exports STEP, STL, OBJ  
- community URDF exporters  

## Plugins

### Fusion2URDF
```
https://github.com/syuntoku14/fusion2urdf
```

---

# 6. URDF Kitchen (2024–2026)

URDF Kitchen is the modern pipeline for converting CAD → URDF.

## Why it matters
- convert STEP → URDF  
- auto‑generate collision meshes  
- repair broken STL/DAE  
- compute inertia from geometry  
- auto‑scale CAD  
- export to Gazebo/Ignition/Unity  

## Reference
```
https://github.com/Ninagawa123/URDF_kitchen/tree/beta2
```

---

# 7. MeshLab

MeshLab is essential for mesh cleanup.

## Why it matters
- reduce polygon count  
- repair holes  
- fix normals  
- convert OBJ/STL/DAE  

## Link
```
https://www.meshlab.net
```

---

# 8. Ignition Gazebo (Harmonic / Fortress / Garden)

Ignition is the modern simulator for ROS2.

## Why it matters
- URDF + SDF auto‑conversion  
- GPU LiDAR and cameras  
- ROS2 Control integration  
- realistic physics  

## Link
```
https://gazebosim.org
```

---

# 9. MoveIt 2 Setup Assistant

MoveIt 2 uses URDF as the base for manipulators.

## Why it matters
- generate SRDF  
- configure kinematics  
- collision checking  
- planning pipelines  

## Link
```
https://moveit.ros.org
```

---

# 10. ROS2 Control Plugins

URDF integrates with ROS2 Control to actuate robots.

## Why it matters
- differential drive  
- joint trajectory control  
- effort/velocity/position controllers  

## Link
```
https://control.ros.org
```

---

# 11. Additional Useful Tools

### CAD → Mesh Converters
```
https://www.freecad.org
https://www.blender.org
```

### Mesh Validators
```
https://www.meshlab.net
https://github.com/urdf-kitchen/urdf-kitchen
```

### URDF Debuggers
```
https://gazebosim.org
```

---

# Navigation

- [Back to Home](Home)  
- [Next: Summary](Summary)
