🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **Joint Types**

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

# 9. Common Mistakes & Fixes

URDF is permissive: many mistakes do **not** produce an error, the robot just moves wrongly. Know the defaults!

| Mistake | What really happens | Fix |
|---------|---------------------|-----|
| No `<axis>` in a revolute/continuous/prismatic joint | No error: the axis **defaults to `1 0 0` (x)**. A wheel would spin like a propeller. | Always write the axis explicitly, e.g. wheels `<axis xyz="0 1 0"/>` |
| No `<limit>` in a **revolute** or **prismatic** joint | Error: `Joint [arm_joint] is of type REVOLUTE but it does not specify limits` | Add `<limit lower upper effort velocity/>` |
| `<limit>` in a **continuous** joint | Lower/upper are ignored (only effort/velocity are used) | Remove `lower`/`upper` or use `revolute` |
| No `<origin>` in a joint | No error: the child frame is placed **exactly on the parent** (0 0 0) | Add the correct `xyz`/`rpy` |
| Axis sign inverted (`0 -1 0`) | The joint turns in the opposite direction | Move the slider in `joint_state_publisher_gui` and check the direction |
| Joint and link with the same name in two places | `Error: link 'x' is not unique` / joint not unique | Every link and joint name must be unique |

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

# 11. Complete Example with Several Joint Types

Save as `rasbot_description/urdf/joint_demo.urdf.xacro`. Small visuals were added so you can **see** each link move:

```xml
<?xml version="1.0"?>
<robot name="joint_demo" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:macro name="marker" params="name size rgba">
    <link name="${name}">
      <visual>
        <geometry><box size="${size} ${size} ${size}"/></geometry>
        <material name="${name}_color"><color rgba="${rgba}"/></material>
      </visual>
    </link>
  </xacro:macro>

  <xacro:marker name="base_link" size="0.3" rgba="0.5 0.5 0.5 1"/>

  <xacro:marker name="rev_link" size="0.2" rgba="1 0 0 1"/>
  <joint name="rev_joint" type="revolute">
    <parent link="base_link"/>
    <child link="rev_link"/>
    <origin xyz="0 0 1"/>
    <axis xyz="0 0 1"/>
    <limit lower="-1" upper="1" effort="5" velocity="1"/>
  </joint>

  <xacro:marker name="cont_link" size="0.15" rgba="0 1 0 1"/>
  <joint name="cont_joint" type="continuous">
    <parent link="rev_link"/>
    <child link="cont_link"/>
    <origin xyz="0.5 0 0"/>
    <axis xyz="0 1 0"/>
  </joint>

  <xacro:marker name="pris_link" size="0.1" rgba="0 0 1 1"/>
  <joint name="pris_joint" type="prismatic">
    <parent link="cont_link"/>
    <child link="pris_link"/>
    <origin xyz="0 0 0"/>
    <axis xyz="1 0 0"/>
    <limit lower="0" upper="0.3" effort="10" velocity="1"/>
  </joint>

</robot>
```

```bash
colcon build --symlink-install --packages-select rasbot_description
ros2 launch rasbot_description display.launch.py model:=urdf/joint_demo.urdf.xacro
```

✅ **Checkpoint** — the *Joint State Publisher* window shows three sliders. `rev_joint` is limited to ±1 rad, `cont_joint` turns forever, `pris_joint` slides 0–0.3 m. Notice how moving `rev_joint` also moves the green and blue cubes: they are **children** in the chain.

> 💡 `planar` and `floating` joints are valid URDF but `joint_state_publisher` cannot move them (they have more than one degree of freedom), so they are rarely used in robot descriptions.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [P3DX: Robot Base](Building-the-Robot-Base) | [2 · URDF & Xacro](Introduction_to_URDF) | [P3DX: Wheels](Adding-Wheels) |
