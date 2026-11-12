🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **Materials**

# Materials

Materials in URDF define how a robot looks in RViz2.  
They affect **only visualization**, not physics or collision.

Materials can be:

- simple colors (RGBA)
- named materials reused across links
- textures (DAE meshes only)
- xacro-defined materials

This section explains how to use materials correctly and how they interact with visual geometry.

---

# 1. Simple Color Materials

The simplest material uses an RGBA color:

```
<material name="red">
  <color rgba="1 0 0 1"/>
</material>
```

Apply it to a visual:

```
<visual>
  <geometry>
    <box size="1 1 1"/>
  </geometry>
  <material name="red"/>
</visual>
```

---

# 2. Inline Materials (No Name)

You can define a material directly inside the visual:

```
<visual>
  <geometry>
    <sphere radius="0.2"/>
  </geometry>
  <material>
    <color rgba="0 1 0 1"/>
  </material>
</visual>
```

This material cannot be reused.

---

# 3. Reusable Materials

You can define materials at the top of the URDF and reuse them across links.

Example:

```
<material name="gray">
  <color rgba="0.5 0.5 0.5 1"/>
</material>

<material name="blue">
  <color rgba="0 0 1 1"/>
</material>
```

Use them:

```
<visual>
  <geometry>
    <cylinder radius="0.1" length="0.5"/>
  </geometry>
  <material name="blue"/>
</visual>
```

---

# 4. Materials and Meshes

Meshes can use materials too:

```
<visual>
  <geometry>
    <mesh filename="package://rasbot_description/meshes/part.stl"/>
  </geometry>
  <material name="gray"/>
</visual>
```

Notes:

- STL files do **not** contain color  
- DAE files **can** contain textures  
- OBJ files may contain materials depending on the MTL file  

If a mesh has its own texture (DAE), RViz may ignore your URDF material.

---

# 5. Example: Multiple Materials in One Link

```
<link name="base_link">

  <visual>
    <geometry>
      <box size="1 0.5 0.2"/>
    </geometry>
    <material name="gray"/>
  </visual>

  <visual>
    <origin xyz="0 0 0.4"/>
    <geometry>
      <cylinder radius="0.1" length="0.8"/>
    </geometry>
    <material name="blue"/>
  </visual>

</link>
```

This produces:

- A gray box  
- A blue cylinder above it  

---

# 6. Example: Defining Materials at the Top

```
<?xml version="1.0"?>
<robot name="materials_demo">

  <material name="gray">
    <color rgba="0.5 0.5 0.5 1"/>
  </material>

  <material name="yellow">
    <color rgba="1 1 0 1"/>
  </material>

  <link name="base_link">
    <visual>
      <geometry>
        <box size="1 1 0.2"/>
      </geometry>
      <material name="gray"/>
    </visual>
  </link>

  <link name="panel">
    <visual>
      <geometry>
        <box size="0.5 0.5 0.1"/>
      </geometry>
      <material name="yellow"/>
    </visual>
  </link>

  <joint name="panel_joint" type="fixed">
    <parent link="base_link"/>
    <child link="panel"/>
    <origin xyz="0 0 0.3"/>
  </joint>

</robot>
```

Save it as `rasbot_description/urdf/materials_demo.urdf`, rebuild and launch:

```bash
colcon build --symlink-install --packages-select rasbot_description
ros2 launch rasbot_description display.launch.py model:=urdf/materials_demo.urdf
```

✅ **Checkpoint** — a gray plate with a yellow panel 0.3 m above it.

> ⚠️ RViz uses these URDF materials. **Gazebo** uses its own `<gazebo reference="…"><visual><material>` blocks — you will see this in the [ROS 2 ↔ Gazebo](ros_gz_bridge) module.

---

# 7. Best Practices

- Define common materials at the top of the URDF  
- Use descriptive names (gray_dark, aluminum, plastic_black)  
- Use inline materials only for one-off colors  
- Keep alpha = 1 unless you want transparency  
- Avoid too many materials in large robots

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Origins](Origins) | [2 · URDF & Xacro](Introduction_to_URDF) | [Collision Geometry](Collision-Geometry) |
