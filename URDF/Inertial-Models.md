🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **Inertial Models**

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

## Box — `<box size="x y z"/>`, mass m

Each moment uses the **two dimensions perpendicular** to its axis:

```text
ixx = (1/12) * m * (y² + z²)
iyy = (1/12) * m * (x² + z²)
izz = (1/12) * m * (x² + y²)
```

## Cylinder — `<cylinder radius="r" length="l"/>` (axis along z), mass m

```text
ixx = iyy = (1/12) * m * (3r² + l²)
izz = (1/2) * m * r²
```

## Sphere — `<sphere radius="r"/>`, mass m

```text
ixx = iyy = izz = (2/5) * m * r²
```

The products of inertia (`ixy`, `ixz`, `iyz`) are **0** for these symmetric shapes when the frame is at the center of mass.

### Worked example

Box `size="1 0.5 0.2"` (x = 1, y = 0.5, z = 0.2) with m = 2 kg:

```text
ixx = 2/12 · (0.5² + 0.2²) = 0.1667 · 0.29 = 0.0483
iyy = 2/12 · (1.0² + 0.2²) = 0.1667 · 1.04 = 0.1733
izz = 2/12 · (1.0² + 0.5²) = 0.1667 · 1.25 = 0.2083
```

> 💡 **Sanity check:** for any real body, each moment must be smaller than the sum of the other two (*triangle inequality*: `ixx + iyy ≥ izz`, etc.). Gazebo rejects or behaves strangely with values that break it.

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
    <inertia ixx="0.0483" iyy="0.1733" izz="0.2083" ixy="0" ixz="0" iyz="0"/>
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
    <!-- r = 0.1, l = 0.5, m = 1: ixx = iyy = (3·0.01 + 0.25)/12 = 0.0233, izz = 0.5·0.01 = 0.005 -->
    <inertia ixx="0.0233" iyy="0.0233" izz="0.005" ixy="0" ixz="0" iyz="0"/>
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
      <inertia ixx="0.0483" iyy="0.1733" izz="0.2083" ixy="0" ixz="0" iyz="0"/>
    </inertial>

  </link>

</robot>
```

Save it as `rasbot_description/urdf/inertia_demo.urdf`, rebuild and launch:

```bash
colcon build --symlink-install --packages-select rasbot_description
ros2 launch rasbot_description display.launch.py model:=urdf/inertia_demo.urdf
```

> ⚠️ You will see this warning: *"The root link base_link has an inertia specified in the URDF, but KDL does not support a root link with an inertia."* It is harmless for RViz. Many robots avoid it by adding an empty root link called `base_footprint` with a fixed joint to `base_link`.

---

# 9. Let Xacro compute the inertia for you

Writing numbers by hand is error‑prone. After the [Xacro](Xacro) page you can use macros like these (put them in `urdf/inertial_macros.xacro`):

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:macro name="box_inertia" params="m x y z">
    <inertial>
      <mass value="${m}"/>
      <inertia ixx="${m*(y*y+z*z)/12}" ixy="0" ixz="0"
               iyy="${m*(x*x+z*z)/12}" iyz="0"
               izz="${m*(x*x+y*y)/12}"/>
    </inertial>
  </xacro:macro>

  <xacro:macro name="cylinder_inertia" params="m r l">
    <inertial>
      <mass value="${m}"/>
      <inertia ixx="${m*(3*r*r+l*l)/12}" ixy="0" ixz="0"
               iyy="${m*(3*r*r+l*l)/12}" iyz="0"
               izz="${m*r*r/2}"/>
    </inertial>
  </xacro:macro>

  <xacro:macro name="sphere_inertia" params="m r">
    <inertial>
      <mass value="${m}"/>
      <inertia ixx="${2*m*r*r/5}" ixy="0" ixz="0"
               iyy="${2*m*r*r/5}" iyz="0"
               izz="${2*m*r*r/5}"/>
    </inertial>
  </xacro:macro>

</robot>
```

Usage inside a link: `<xacro:box_inertia m="2.0" x="1" y="0.5" z="0.2"/>`

---

# 10. Best Practices

- Always include inertial data for simulation  
- Use realistic masses  
- Keep CoM at the geometric center unless needed  
- Use simple shapes for collision and inertia  
- Use xacro to compute inertia automatically  
- Avoid zero or extremely small inertia values

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Collision Geometry](Collision-Geometry) | [2 · URDF & Xacro](Introduction_to_URDF) | [Xacro](Xacro) |
