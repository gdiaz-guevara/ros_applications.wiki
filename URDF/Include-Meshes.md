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

```
<xacro:macro name="wheel" params="name">
  <link name="${name}">
    <visual>
      <geometry>
        <mesh filename="package://rasbot_description/meshes/wheel.stl" scale="0.001 0.001 0.001"/>
      </geometry>
      <material name="black"/>
    </visual>

    <collision>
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

# 8. When to Use Meshes vs Primitives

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

# Navigation

- [Back to Home](Home)  
- [Before: Adding Sensors](Adding-Sensors)  
- [Next: Summary](Summary)
