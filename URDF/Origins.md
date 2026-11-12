🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **Origins**

# Origins

In URDF, the **origin** tag defines the position and orientation of an element relative to its parent frame.  
Origins appear in:

- Links (visual, collision, inertial)
- Joints (position of the child link relative to the parent)
- Sensors and accessories
- Meshes and geometry

Understanding origins is essential for building correct robot models.

---

# 1. The origin Tag

An origin consists of:

- xyz → translation in meters  
- rpy → rotation in radians  

Example:

```
<origin xyz="0 0 1" rpy="0 0 1.57"/>
```

This means:

- Move 1 meter in z  
- Rotate 1.57 rad (≈ 90°) around z (yaw)

Rotations are applied as **roll (x) → pitch (y) → yaw (z)**, in radians. Useful values: π/2 = 1.5708, π = 3.1416. In xacro you can write `${pi/2}`.  

---

# 2. Link Origins vs Joint Origins

This is one of the most important concepts in URDF.

## Link origin

Affects **only the geometry inside the link**:

- visual  
- collision  
- inertial  

Example:

```
<link name="base_link">
  <visual>
    <origin xyz="0 0 0.2"/>
    <geometry>
      <box size="1 1 0.4"/>
    </geometry>
  </visual>
</link>
```

This moves the box **inside** the link frame.  
The link frame itself does not move.

---

## Joint origin

Affects **the position of the child link relative to the parent**.

Example:

```
<joint name="joint1" type="fixed">
  <parent link="base_link"/>
  <child link="link1"/>
  <origin xyz="0 0 1"/>
</joint>
```

This places `link1` **1 meter above** `base_link`.

The child link frame moves.  
The parent does not.

---

# 3. Visualizing Origins in RViz2

RViz2 shows frames as:

- Red → x  
- Green → y  
- Blue → z  

To debug origins:

1. Add TF display  
2. Add RobotModel  
3. Enable Show Axes  

This helps you see:

- Where each link frame is  
- How geometry is positioned  
- Whether joints are aligned correctly  

---

# 4. Example: Box Offset Inside a Link

```
<link name="base_link">

  <visual>
    <origin xyz="0 0 0.5"/>
    <geometry>
      <box size="1 1 1"/>
    </geometry>
  </visual>

</link>
```

The link frame stays at (0, 0, 0).  
The box appears 0.5 m above it.

---

# 5. Example: Child Link Offset Using a Joint

```
<joint name="joint1" type="fixed">
  <parent link="base_link"/>
  <child link="link1"/>
  <origin xyz="0 0 1"/>
</joint>
```

`link1` is now located at:

```
base_link + (0, 0, 1)
```

Even if `link1` has no geometry, its frame moves.

---

# 6. Combining Link and Joint Origins

Example:

```
<link name="link1">
  <visual>
    <origin xyz="0 0 0.3"/>
    <geometry>
      <cylinder radius="0.1" length="0.6"/>
    </geometry>
  </visual>
</link>

<joint name="joint1" type="fixed">
  <parent link="base_link"/>
  <child link="link1"/>
  <origin xyz="0 0 1"/>
</joint>
```

Result:

- The link1 frame is 1 meter above base_link  
- The cylinder is 0.3 meters above link1  

Total height from base_link:

```
1.0 + 0.3 = 1.3 meters
```

---

# 7. Example: Rotating Geometry

```
<visual>
  <origin rpy="0 1.57 0"/>
  <geometry>
    <box size="1 0.2 0.2"/>
  </geometry>
</visual>
```

This rotates the box 90° around the y-axis.

---

# 8. Example: Rotating a Child Link

```
<joint name="joint1" type="fixed">
  <parent link="base_link"/>
  <child link="camera_link"/>
  <origin rpy="0 0 1.57"/>
</joint>
```

This rotates the camera frame 90° around z.

---

# 9. Best Practices

- Keep link origins simple  
- Use joint origins for positioning links  
- Use link origins for positioning geometry  
- Always visualize in RViz2  
- Avoid unnecessary rotations  
- Use xacro variables for repeated offsets  

---

# 10. Complete Example

```
<?xml version="1.0"?>
<robot name="origins_demo">

  <link name="base_link"/>

  <link name="link1">
    <visual>
      <origin xyz="0 0 0.2"/>
      <geometry>
        <cylinder radius="0.1" length="0.4"/>
      </geometry>
    </visual>
  </link>

  <joint name="joint1" type="fixed">
    <parent link="base_link"/>
    <child link="link1"/>
    <origin xyz="0 0 1" rpy="0 0 1.57"/>
  </joint>

</robot>
```

Save it as `rasbot_description/urdf/origins_demo.urdf`, rebuild and launch it:

```bash
colcon build --symlink-install --packages-select rasbot_description
ros2 launch rasbot_description display.launch.py model:=urdf/origins_demo.urdf
```

✅ **Checkpoint** — the `link1` frame is 1 m above `base_link` and rotated 90° (its red x‑axis points along the green y‑axis of `base_link`). The cylinder goes from 1.0 m to 1.4 m (center at 1.2 m).

> 💡 **Experiment:** move the `xyz="0 0 0.2"` from the visual origin to the joint origin. The cylinder ends at the same place, but the `link1` frame moves. That is the whole difference between link and joint origins.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Multiple Shapes](Multiple-Shapes) | [2 · URDF & Xacro](Introduction_to_URDF) | [Materials](Materials) |
