# Joint Types & Movement

Joints define how two links move relative to each other.  
They are the backbone of robot kinematics and determine:

- rotation  
- translation  
- constraints  
- degrees of freedom  
- axes of motion  

This section explains every joint type in URDF, how they move, and how to use them correctly.

---

# 1. Joint Structure

Every joint has:

```
<joint name="..." type="...">
  <parent link="..."/>
  <child link="..."/>
  <origin xyz="..." rpy="..."/>
  <axis xyz="..."/>
</joint>
```

Key points:

- parent → fixed reference  
- child → moves relative to parent  
- origin → where the child link frame is placed  
- axis → direction of motion (if applicable)  

---

# 2. Joint Types Overview

URDF supports six joint types:

| Joint Type   | DOF | Movement |
|--------------|-----|----------|
| fixed        | 0   | no motion |
| revolute     | 1   | rotation with limits |
| continuous   | 1   | unlimited rotation |
| prismatic    | 1   | linear motion |
| planar       | 3   | x, y, yaw |
| floating     | 6   | full 3D motion |

---

# 3. Fixed Joint

No movement.  
Used for rigid attachments.

```
<joint name="j" type="fixed">
  <parent link="base_link"/>
  <child link="sensor_link"/>
</joint>
```

---

# 4. Revolute Joint (Rotational, Limited)

Rotates around an axis **within limits**.

```
<joint name="arm_joint" type="revolute">
  <parent link="link1"/>
  <child link="link2"/>
  <origin xyz="0 0 1"/>
  <axis xyz="0 0 1"/>
  <limit lower="-1.57" upper="1.57" effort="10" velocity="2"/>
</joint>
```

Movement:

- rotates around Z  
- from -90° to +90°  

---

# 5. Continuous Joint (Rotational, Unlimited)

Rotates freely without limits.  
Perfect for wheels.

```
<joint name="wheel_joint" type="continuous">
  <parent link="base_link"/>
  <child link="wheel"/>
  <origin xyz="0.2 0.2 0.05"/>
  <axis xyz="0 1 0"/>
</joint>
```

Movement:

- infinite rotation  
- around Y  

---

# 6. Prismatic Joint (Linear Motion)

Slides along an axis.

```
<joint name="slider" type="prismatic">
  <parent link="base_link"/>
  <child link="lift"/>
  <origin xyz="0 0 0"/>
  <axis xyz="0 0 1"/>
  <limit lower="0" upper="0.3" effort="20" velocity="1"/>
</joint>
```

Movement:

- moves up/down  
- from 0 to 30 cm  

---

# 7. Planar Joint (2D Motion)

Allows:

- translation in X  
- translation in Y  
- rotation in Z  

```
<joint name="planar_joint" type="planar">
  <parent link="base_link"/>
  <child link="panel"/>
  <origin xyz="0 0 0"/>
  <axis xyz="0 0 1"/>
</joint>
```

---

# 8. Floating Joint (6 DOF)

Allows full 3D motion:

- x, y, z  
- roll, pitch, yaw  

```
<joint name="floating_joint" type="floating">
  <parent link="world"/>
  <child link="drone"/>
</joint>
```

Used for drones, free bodies, or objects not fixed to the world.

---

# 9. Common Errors & Fixes

## Error 1: Missing axis

```
[ERROR] Joint has no axis specified
```

Fix:

```
<axis xyz="0 0 1"/>
```

Required for:

- revolute  
- continuous  
- prismatic  

---

## Error 2: Limits on continuous joints

```
[ERROR] Continuous joints cannot have limits
```

Fix:

- remove the limit tag  

---

## Error 3: Child link floating in space

If you forget the joint origin, the child link may appear inside the parent.

Always define:

```
<origin xyz="0 0 0"/>
```

---

## Error 4: Wrong axis direction

If a wheel rotates incorrectly, the axis is wrong.

Correct wheel axis:

```
<axis xyz="0 1 0"/>
```

---

# 10. Visualizing Joint Motion in RViz2

To debug:

1. Add TF  
2. Add RobotModel  
3. Enable Show Axes  
4. Move joints using joint_state_publisher_gui  

This helps verify:

- rotation direction  
- translation direction  
- joint placement  
- frame alignment  

---

# 11. Complete Example with All Joint Types

```
<?xml version="1.0"?>
<robot name="joint_demo" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <link name="base_link"/>

  <link name="rev_link"/>
  <joint name="rev_joint" type="revolute">
    <parent link="base_link"/>
    <child link="rev_link"/>
    <origin xyz="0 0 1"/>
    <axis xyz="0 0 1"/>
    <limit lower="-1" upper="1" effort="5" velocity="1"/>
  </joint>

  <link name="cont_link"/>
  <joint name="cont_joint" type="continuous">
    <parent link="rev_link"/>
    <child link="cont_link"/>
    <origin xyz="0.5 0 0"/>
    <axis xyz="0 1 0"/>
  </joint>

  <link name="pris_link"/>
  <joint name="pris_joint" type="prismatic">
    <parent link="cont_link"/>
    <child link="pris_link"/>
    <origin xyz="0 0 0"/>
    <axis xyz="1 0 0"/>
    <limit lower="0" upper="0.3" effort="10" velocity="1"/>
  </joint>

</robot>
```

---

# Navigation

- [Back to Home](Home)  
- [Before: Building the Robot Base](Building-the-Robot-Base)  
- [Next: Adding Wheels](Adding-Wheels)
