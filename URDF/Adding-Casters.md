🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **P3DX: Caster**

# Adding the Rear Caster (Pioneer 3‑DX)

The Pioneer 3‑DX uses a **rear caster assembly** (behind the drive wheels, at negative x) to stabilize the robot while allowing smooth rotation.  
Unlike the main wheels, the caster is **passive**: it does not contribute to locomotion, but it supports the robot and allows free swiveling.

The caster assembly consists of:

- a **swivel** (rotates freely around the vertical axis)  
- a **center wheel** (small rolling wheel)  
- a **hubcap** (decorative cover)  

This section explains how the caster is modeled and how it is attached to the robot.

---

# 1. Caster Components

The caster is composed of three links:

### ✔️ `caster_swivel`  
The top part that rotates freely around the Z‑axis.

### ✔️ `caster_wheel`  
The small wheel that rolls on the ground.

### ✔️ `caster_hubcap`  
A decorative cover attached to the wheel.

Each component has:

- a visual mesh  
- a collision shape  
- inertial properties  

All meshes come from:

```
rasbot_description/meshes/p3dx/
```

---

# 2. Caster Macro

The caster is defined as a reusable xacro macro:

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:macro name="p3dx_caster" params="">

    <!-- Swivel -->
    <link name="caster_swivel">
      <inertial>
        <mass value="0.1"/>
        <origin xyz="0 0 0"/>
        <inertia ixx="1e-4" ixy="0" ixz="0"
                 iyy="1e-4" iyz="0"
                 izz="1e-4"/>
      </inertial>
      <visual>
        <origin xyz="0 0 0"/>
        <geometry>
          <mesh filename="package://rasbot_description/meshes/p3dx/caster_swivel.stl"/>
        </geometry>
        <material name="CasterGrey"/>
      </visual>
      <collision>
        <origin xyz="0 0 0"/>
        <geometry>
          <cylinder radius="0.03" length="0.02"/>
        </geometry>
      </collision>
    </link>

    <joint name="base_caster_swivel_joint" type="continuous">
      <origin xyz="-0.185 0 0.055"/>
      <parent link="base_link"/>
      <child link="caster_swivel"/>
      <axis xyz="0 0 1"/>
    </joint>

    <!-- Center wheel -->
    <link name="caster_wheel">
      <inertial>
        <mass value="0.1"/>
        <origin xyz="0 0 0"/>
        <inertia ixx="1e-4" ixy="0" ixz="0"
                 iyy="1e-4" iyz="0"
                 izz="1e-4"/>
      </inertial>
      <visual>
        <origin xyz="0 0 0"/>
        <geometry>
          <mesh filename="package://rasbot_description/meshes/p3dx/caster_wheel.stl"/>
        </geometry>
        <material name="WheelBlack"/>
      </visual>
      <collision>
        <origin xyz="0 0 0" rpy="${-pi/2} 0 0"/>
        <geometry>
          <cylinder radius="0.0375" length="0.01"/>
        </geometry>
      </collision>
    </link>

    <joint name="caster_swivel_wheel_joint" type="continuous">
      <origin xyz="-0.026 0 -0.016"/>
      <parent link="caster_swivel"/>
      <child link="caster_wheel"/>
      <axis xyz="0 1 0"/>
    </joint>

    <!-- Center hubcap -->
    <link name="caster_hubcap">
      <inertial>
        <mass value="0.01"/>
        <origin xyz="0 0 0"/>
        <inertia ixx="1e-5" ixy="0" ixz="0"
                 iyy="1e-5" iyz="0"
                 izz="1e-5"/>
      </inertial>
      <visual>
        <origin xyz="0 0 0"/>
        <geometry>
          <mesh filename="package://rasbot_description/meshes/p3dx/caster_hubcap.stl"/>
        </geometry>
        <material name="CasterGrey"/>
      </visual>
      <collision>
        <origin xyz="0 0 0"/>
        <geometry>
          <box size="0.001 0.001 0.001"/>
        </geometry>
      </collision>
    </link>

    <joint name="caster_wheel_hubcap_joint" type="fixed">
      <origin xyz="-0.0035 0 -0.001"/>
      <parent link="caster_wheel"/>
      <child link="caster_hubcap"/>
    </joint>

  </xacro:macro>

</robot>
```

---

# 3. Including the Caster in the Robot

Save the macro as `rasbot_description/urdf/p3dx_caster.urdf.xacro`, then add it to the main robot file:

```xml
<xacro:include filename="$(find rasbot_description)/urdf/p3dx_caster.urdf.xacro"/>
```

Then instantiate it:

```xml
<xacro:p3dx_caster/>
```

This attaches the caster to the base at:

```
x = -0.185  
y = 0  
z = 0.055
```

---

# 4. Launching the Robot with Caster

To visualize the robot:

```
ros2 launch rasbot_description display.launch.py model:=urdf/p3dx.urdf.xacro
```

✅ **Checkpoint**

- the caster appears **behind** the drive wheels (negative x)
- the *Joint State Publisher* now has **4 sliders**: the two wheels, `base_caster_swivel_joint` (the caster turns around z) and `caster_swivel_wheel_joint` (the small wheel rolls)
- the bottom of the caster wheel touches the ground: swivel at z = 0.055, wheel 0.016 lower, radius 0.0375 → ≈ 0.0015 m

> 💡 Two joints in a chain (`base → swivel → wheel`) is how every passive caster is modeled: one joint to orient, one to roll.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [P3DX: Wheels](Adding-Wheels) | [2 · URDF & Xacro](Introduction_to_URDF) | [P3DX: Sonars](Adding-Sensors) |
