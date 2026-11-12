🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **P3DX: Wheels**

# Adding Wheels (Pioneer 3‑DX)

With the robot base fully defined, the next step is to add the wheels.  
The Pioneer 3‑DX uses two differential‑drive wheels, each with:

- its own link  
- a hubcap link  
- a fixed joint between wheel and hubcap  
- a continuous joint connecting the wheel to the base  
- correct placement using origins  
- a reusable xacro macro  

This section explains how the wheel macro works and how to attach the wheels to the robot.

---

# 1. Wheel Macro (p3dx_wheel)

We define a reusable macro that creates:

- the wheel link  
- the hubcap link  
- the fixed joint between them  
- the continuous joint that attaches the wheel to the base  

The macro receives:

- `suffix` → `"left"` or `"right"` (selects the mesh and builds unique link/joint names)
- `reflect` → `+1` for the **left** wheel, `-1` for the **right** wheel (ROS convention: **+y is left**)

```xml
<xacro:macro name="p3dx_wheel" params="suffix reflect">

  <!-- Wheel -->
  <link name="p3dx_${suffix}_wheel">
    <inertial>
      <mass value="0.5"/>
      <origin xyz="0 0 0"/>
      <inertia ixx="0.0124" ixy="0" ixz="0"
               iyy="0.0152" iyz="0"
               izz="0.0117"/>
    </inertial>

    <visual>
      <origin xyz="0 0 0"/>
      <geometry>
        <mesh filename="package://rasbot_description/meshes/p3dx/${suffix}_wheel.stl"/>
      </geometry>
      <material name="WheelBlack"/>
    </visual>

    <collision>
      <!-- cylinder along z -> rotate 90° around x so it rolls like a wheel -->
      <origin xyz="0 0 0" rpy="${-pi/2} 0 0"/>
      <geometry>
        <cylinder radius="0.09" length="0.02"/>
      </geometry>
    </collision>
  </link>

  <!-- Hubcap -->
  <link name="p3dx_${suffix}_hubcap">
    <inertial>
      <mass value="0.01"/>
      <origin xyz="0 0 0"/>
      <inertia ixx="0.001" ixy="0" ixz="0"
               iyy="0.001" iyz="0"
               izz="0.001"/>
    </inertial>

    <visual>
      <origin xyz="0 0 0"/>
      <geometry>
        <mesh filename="package://rasbot_description/meshes/p3dx/${suffix}_hubcap.stl"/>
      </geometry>
      <material name="HubcapYellow"/>
    </visual>

    <collision>
      <origin xyz="0 0 0"/>
      <geometry>
        <box size="0.001 0.001 0.001"/>
      </geometry>
    </collision>
  </link>

  <!-- Hubcap → Wheel (fixed) -->
  <joint name="p3dx_${suffix}_hubcap_joint" type="fixed">
    <origin xyz="0 0 0"/>
    <parent link="p3dx_${suffix}_wheel"/>
    <child link="p3dx_${suffix}_hubcap"/>
  </joint>

  <!-- Wheel → Base (continuous) -->
  <joint name="p3dx_${suffix}_wheel_joint" type="continuous">
    <origin xyz="0 ${reflect * 0.158} 0.091"/>
    <parent link="base_link"/>
    <child link="p3dx_${suffix}_wheel"/>
    <axis xyz="0 1 0"/>
  </joint>

</xacro:macro>
```

---

# 2. Instantiating the Wheels

Save the macro in `rasbot_description/urdf/p3dx_wheels.urdf.xacro`, wrapped in a `<robot>` tag:

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">
  <!-- paste the <xacro:macro name="p3dx_wheel" ...> ... </xacro:macro> here -->
</robot>
```

Then create the left and right wheels:

```xml
<xacro:p3dx_wheel suffix="left"  reflect="1"/>
<xacro:p3dx_wheel suffix="right" reflect="-1"/>
```

Meaning:

- **left wheel** → `y = +0.158` (ROS: +y is the left side of the robot)
- **right wheel** → `y = −0.158`
- both rotate around the **y‑axis** (`<axis xyz="0 1 0"/>`) so that a positive velocity drives the robot **forward**
- both centers are at **z = 0.091 m**: the wheel radius is ≈ 0.09 m, so the wheels touch the ground exactly where `base_link` is

These numbers will be reused in Gazebo: **wheel separation = 2 × 0.158 = 0.316 m** and **wheel radius = 0.09 m**.

```text
        top view
   +y ▲   ┌───────────┐
      │ ██│           │██   ← left wheel  (y = +0.158)
      │   │  base_link│──▶ +x (forward)
      │ ██│           │██   ← right wheel (y = −0.158)
          └───────────┘
```

---

# 3. Including the Wheel Macro in the Robot

Add this line to your main robot file:

```xml
<xacro:include filename="$(find rasbot_description)/urdf/p3dx_wheels.urdf.xacro"/>
```

Then instantiate the wheels after the base:

```xml
<xacro:p3dx_base name="p3dx"/>
<xacro:p3dx_wheel suffix="left"  reflect="1"/>
<xacro:p3dx_wheel suffix="right" reflect="-1"/>
```

---

# 4. Launching the Robot with Wheels

To visualize the robot with wheels:

```
ros2 launch rasbot_description display.launch.py model:=urdf/p3dx.urdf.xacro
```

✅ **Checkpoint**

- red chassis, black top plate, two black wheels with yellow hubcaps
- the *Joint State Publisher* window has **2 sliders** (`p3dx_left_wheel_joint`, `p3dx_right_wheel_joint`)
- `ros2 run tf2_ros tf2_echo base_link p3dx_left_wheel` → `Translation: [0.000, 0.158, 0.091]` (positive y!)

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Joint Types](Joint-Types-Movement) | [2 · URDF & Xacro](Introduction_to_URDF) | [P3DX: Caster](Adding-Casters) |
