# Creating Basic Objects

Before building full robot models, it is important to learn how to create basic shapes in URDF.  
These shapes form the foundation for links, collision geometry, and visual elements throughout the robot.

In this section, you will learn how to create:

- Boxes  
- Cylinders  
- Spheres  
- Meshes  

Each example will be placed inside a minimal URDF structure so you can visualize it immediately in RViz2.

---

# 1. Minimal URDF Structure

Every URDF file must begin with a `<robot>` tag and contain at least one link.

Example:

```
<?xml version="1.0"?>
<robot name="basic_shapes">

  <link name="base_link">
  </link>

</robot>
```

This is the smallest valid URDF.

---

# 2. Adding a Box

A box is defined by its size in meters:

```
<visual>
  <geometry>
    <box size="1 0.5 0.2"/>
  </geometry>
</visual>
```

To test it, place it inside a link:

```
<link name="base_link">
  <visual>
    <geometry>
      <box size="1 0.5 0.2"/>
    </geometry>
  </visual>
</link>
```

---

# 3. Adding a Cylinder

A cylinder is defined by:

- radius  
- length  

Example:

```
<link name="base_link">
  <visual>
    <geometry>
      <cylinder radius="0.1" length="0.5"/>
    </geometry>
  </visual>
</link>
```

---

# 4. Adding a Sphere

A sphere only needs a radius:

```
<link name="base_link">
  <visual>
    <geometry>
      <sphere radius="0.2"/>
    </geometry>
  </visual>
</link>
```

---

# 5. Adding a Mesh

Meshes allow you to use STL, DAE, or OBJ files.

Example:

```
<link name="base_link">
  <visual>
    <geometry>
      <mesh filename="package://rasbot_description/meshes/example.stl"/>
    </geometry>
  </visual>
</link>
```

Notes:

- Meshes must be placed inside the `meshes/` folder of your package.
- Use `package://` to ensure ROS can find the file.

---

# 6. Adding Colors and Materials

You can define simple colors using RGBA values:

```
<material name="blue">
  <color rgba="0 0 1 1"/>
</material>
```

Apply it to a visual:

```
<visual>
  <geometry>
    <box size="0.5 0.5 0.5"/>
  </geometry>
  <material name="blue"/>
</visual>
```

---

# 7. Adding Collision Geometry

Collision geometry is defined the same way as visual geometry, but inside a `<collision>` tag.

Example:

```
<link name="base_link">

  <visual>
    <geometry>
      <box size="1 0.5 0.2"/>
    </geometry>
  </visual>

  <collision>
    <geometry>
      <box size="1 0.5 0.2"/>
    </geometry>
  </collision>

</link>
```

Best practice:

- Use simple shapes for collision  
- Use detailed meshes for visualization  

---

# 8. Complete Example: Box Link

```
<?xml version="1.0"?>
<robot name="basic_box">

  <link name="base_link">

    <visual>
      <geometry>
        <box size="1 0.5 0.2"/>
      </geometry>
      <material name="gray">
        <color rgba="0.5 0.5 0.5 1"/>
      </material>
    </visual>

    <collision>
      <geometry>
        <box size="1 0.5 0.2"/>
      </geometry>
    </collision>

  </link>

</robot>
```

Save this as:

```
rasbot_description/urdf/basic_box.urdf
```

Launch it:

```
ros2 launch rasbot_description display.launch.py model:=urdf/basic_box.urdf
```

You should see a gray box in RViz2.

---

# Navigation

- [Back to Home](Home)  
- [Before: Core Concepts](Core-Concepts)  
- [Next: Multiple Shapes](Multiple-Shapes)
