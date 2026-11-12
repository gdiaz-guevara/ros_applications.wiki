🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **Using Meshes**

# Using Real Robot Parts (Meshes)

If you have real CAD models of your robot (STL, DAE, OBJ), you can replace the primitive shapes in your URDF/Xacro with the actual geometry.  
This makes the robot look realistic in RViz2 and prepares it for simulation.

---

# 1. Where to Place Mesh Files

Place all mesh files inside:

```
rasbot_description/meshes/
```

Example structure:

```
rasbot_description/
├── urdf/
├── launch/
├── meshes/
│   ├── base.stl
│   ├── wheel.stl
│   ├── caster.stl
│   └── sensor.stl
└── rviz/
```

---

# 2. Referencing Meshes in URDF/Xacro

Replace the `<geometry>` primitive with a mesh:

```
<geometry>
  <mesh filename="package://rasbot_description/meshes/base.stl"/>
</geometry>
```

This works for:

- STL  
- DAE  
- OBJ  

---

# 3. Scaling Meshes

If your mesh is too big or too small, apply a scale:

```
<geometry>
  <mesh filename="package://rasbot_description/meshes/wheel.stl" scale="0.001 0.001 0.001"/>
</geometry>
```

Most CAD exports require scaling by **0.001** (mm → m).

---

# 4. Replacing the Base with a Mesh

Example:

```
<link name="base_link">
  <visual>
    <geometry>
      <mesh filename="package://rasbot_description/meshes/base.stl" scale="0.001 0.001 0.001"/>
    </geometry>
    <material name="gray"/>
  </visual>

  <collision>
    <geometry>
      <mesh filename="package://rasbot_description/meshes/base_collision.stl" scale="0.001 0.001 0.001"/>
    </geometry>
  </collision>
</link>
```

Best practice:

- Use **detailed mesh** for visual  
- Use **simplified mesh or primitives** for collision  

---

# 5. Replacing Wheels with Meshes

```xml
<xacro:property name="wheel_radius" value="0.09"/>
<xacro:property name="wheel_width" value="0.04"/>

<xacro:macro name="wheel" params="name">
  <link name="${name}">
    <visual>
      <geometry>
        <mesh filename="package://rasbot_description/meshes/wheel.stl" scale="0.001 0.001 0.001"/>
      </geometry>
      <material name="black"/>
    </visual>

    <collision>
      <origin rpy="${pi/2} 0 0"/>
      <geometry>
        <cylinder radius="${wheel_radius}" length="${wheel_width}"/>
      </geometry>
    </collision>
  </link>
</xacro:macro>
```

Why keep collision as a cylinder?

- faster  
- more stable  
- avoids weird collision artifacts  

---

# 6. Replacing the Sensor with a Mesh

```
<visual>
  <geometry>
    <mesh filename="package://rasbot_description/meshes/lidar.stl" scale="0.001 0.001 0.001"/>
  </geometry>
  <material name="blue"/>
</visual>
```

If the mesh already has color (DAE), RViz may ignore your material.

---

# 7. Updating setup.py to Install Meshes

Make sure your `setup.py` includes:

```
data_files.extend(package_files(['launch', 'urdf', 'meshes']))
```

This ensures meshes are installed correctly.

---

# 8. Checking a Mesh Before Using It

Before writing any URDF, find out the **size** and **origin** of the mesh. A quick Python check (works for binary STL):

```bash
pip install numpy-stl   # once
python3 -c "
from stl import mesh; m = mesh.Mesh.from_file('meshes/p3dx/left_wheel.stl')
print('min', m.min_, 'max', m.max_, 'size', m.max_ - m.min_)"
```

For the P3DX left wheel this prints a size of ≈ `0.18 × 0.04 × 0.18` m → radius 0.09 m, width 0.04 m, already in meters and centered on its origin. A size like `180 × 40 × 180` would mean the mesh is in **millimeters** and needs `scale="0.001 0.001 0.001"`.

> ⚠️ Mesh paths must use `package://` in URDF. Gazebo also accepts them when the package is installed and sourced; in the bridge module the launch file converts them to `file://` paths for maximum compatibility.

---

# 9. When to Use Meshes vs Primitives

Use **primitives** when:

- teaching URDF  
- debugging origins  
- testing collisions  
- early prototyping  

Use **meshes** when:

- robot is ready for simulation  
- you want realistic visualization  
- you have CAD files

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [P3DX: Sonars](Adding-Sensors) | [2 · URDF & Xacro](Introduction_to_URDF) | [Tools & Plugins](Tools-Plugins-for-URDF-2026) |
