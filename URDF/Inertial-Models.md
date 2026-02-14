# Inertial Models

Inertial models describe the physical properties of each link for simulation and motion planning.  
They include:

- mass  
- center of mass  
- inertia matrix  

These values are required for physics engines (Gazebo, Isaac, Webots) and for motion planning frameworks (MoveIt).

Even if you are not simulating, it is good practice to include inertial data.

---

# 1. The inertial Tag

Each link can contain one `<inertial>` element:

```
<inertial>
  <mass value="1.0"/>
  <origin xyz="0 0 0"/>
  <inertia ixx="0.1" iyy="0.1" izz="0.1" ixy="0" ixz="0" iyz="0"/>
</inertial>
```

Components:

- mass → in kilograms  
- origin → center of mass  
- inertia → inertia tensor around the center of mass  

---

# 2. Mass

Mass is defined in kilograms:

```
<mass value="2.5"/>
```

Simulation engines require realistic values.

---

# 3. Center of Mass (CoM)

The CoM is defined with an origin:

```
<origin xyz="0 0 0.1"/>
```

This moves the center of mass relative to the link frame.

If omitted, the CoM is assumed to be at the link frame.

---

# 4. Inertia Matrix

The inertia matrix describes how mass is distributed.

URDF uses:

- ixx  
- iyy  
- izz  
- ixy  
- ixz  
- iyz  

Example:

```
<inertia ixx="0.02" iyy="0.02" izz="0.01" ixy="0" ixz="0" iyz="0"/>
```

For simple shapes, these values can be computed analytically.

---

# 5. Inertia for Common Shapes

URDF does not compute inertia automatically.  
You must provide the values.

Below are standard formulas (centered at CoM):

## Box (width w, height h, depth d, mass m)

```
ixx = (1/12) * m * (h^2 + d^2)
iyy = (1/12) * m * (w^2 + d^2)
izz = (1/12) * m * (w^2 + h^2)
```

## Cylinder (radius r, length l, mass m)

```
ixx = iyy = (1/12) * m * (3r^2 + l^2)
izz = (1/2) * m * r^2
```

## Sphere (radius r, mass m)

```
ixx = iyy = izz = (2/5) * m * r^2
```

---

# 6. Example: Box with Inertial Properties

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

  <inertial>
    <mass value="2.0"/>
    <origin xyz="0 0 0"/>
    <inertia ixx="0.02" iyy="0.05" izz="0.06" ixy="0" ixz="0" iyz="0"/>
  </inertial>

</link>
```

---

# 7. Example: Cylinder with Inertial Properties

```
<link name="link1">

  <visual>
    <geometry>
      <cylinder radius="0.1" length="0.5"/>
    </geometry>
  </visual>

  <collision>
    <geometry>
      <cylinder radius="0.1" length="0.5"/>
    </geometry>
  </collision>

  <inertial>
    <mass value="1.0"/>
    <origin xyz="0 0 0"/>
    <inertia ixx="0.01" iyy="0.01" izz="0.005" ixy="0" ixz="0" iyz="0"/>
  </inertial>

</link>
```

---

# 8. Example: Full Link with Visual, Collision, and Inertia

```
<?xml version="1.0"?>
<robot name="inertia_demo">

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

    <inertial>
      <mass value="2.0"/>
      <origin xyz="0 0 0"/>
      <inertia ixx="0.02" iyy="0.05" izz="0.06" ixy="0" ixz="0" iyz="0"/>
    </inertial>

  </link>

</robot>
```

Launch:

```
ros2 launch rasbot_description display.launch.py model:=urdf/inertia_demo.urdf
```

---

# 9. Best Practices

- Always include inertial data for simulation  
- Use realistic masses  
- Keep CoM at the geometric center unless needed  
- Use simple shapes for collision and inertia  
- Use xacro to compute inertia automatically  
- Avoid zero or extremely small inertia values  

---

# Navigation

- [Back to Home](Home)  
- [Before: Collision Geometry](Collision-Geometry)  
- [Next: Xacro](Xacro)
