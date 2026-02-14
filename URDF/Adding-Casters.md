# Adding Casters

Most differential-drive robots use **two powered wheels** and **one or two passive casters** to maintain stability.  
Casters:

- support the robot’s weight  
- allow free rotation  
- do not contribute to locomotion  
- prevent tipping during turns  

In URDF, casters are modeled as **links** attached with **continuous** or **fixed** joints depending on the design.

This section adds a rear caster to the robot.

---

# 1. Caster Dimensions (Xacro Properties)

Add caster parameters:

```
<xacro:property name="caster_radius" value="0.03"/>
<xacro:property name="caster_width" value="0.02"/>
<xacro:property name="caster_offset_x" value="-0.25"/>
<xacro:property name="caster_offset_z" value="${caster_radius}"/>
```

Meaning:

- radius → 3 cm  
- width → 2 cm  
- placed 25 cm behind the center  
- height matches the wheel radius  

---

# 2. Caster Macro

Define a simple caster wheel:

```
<xacro:macro name="caster" params="name">

  <link name="${name}">
    <visual>
      <geometry>
        <sphere radius="${caster_radius}"/>
      </geometry>
      <material name="black"/>
    </visual>

    <collision>
      <geometry>
        <sphere radius="${caster_radius}"/>
      </geometry>
    </collision>

    <inertial>
      <mass value="0.1"/>
      <origin xyz="0 0 0"/>
      <inertia ixx="0.0002" iyy="0.0002" izz="0.0002" ixy="0" ixz="0" iyz="0"/>
    </inertial>
  </link>

</xacro:macro>
```

Why a sphere?

- Casters rotate freely in all directions  
- A sphere approximates this behavior  
- Simple, stable, and visually clear  

---

# 3. Instantiating the Caster

```
<xacro:caster name="rear_caster"/>
```

---

# 4. Attaching the Caster with a Joint

Casters rotate freely, so we use a **continuous** joint.

```
<joint name="rear_caster_joint" type="continuous">
  <parent link="base_link"/>
  <child link="rear_caster"/>
  <origin xyz="${caster_offset_x} 0 ${caster_offset_z}"/>
  <axis xyz="0 0 1"/>
</joint>
```

Notes:

- axis is Z because the caster swivels around the vertical axis  
- caster is centered on Y  
- height matches the radius  

---

# 5. Complete Example: Base + Wheels + Caster

```
<?xml version="1.0"?>
<robot name="robot_with_caster" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <!-- Base properties -->
  <xacro:property name="base_length" value="0.6"/>
  <xacro:property name="base_width" value="0.4"/>
  <xacro:property name="base_height" value="0.15"/>
  <xacro:property name="base_mass" value="5.0"/>

  <!-- Wheel properties -->
  <xacro:property name="wheel_radius" value="0.05"/>
  <xacro:property name="wheel_width" value="0.02"/>
  <xacro:property name="wheel_offset_x" value="0.2"/>
  <xacro:property name="wheel_offset_y" value="${base_width/2 + wheel_width/2}"/>

  <!-- Caster properties -->
  <xacro:property name="caster_radius" value="0.03"/>
  <xacro:property name="caster_width" value="0.02"/>
  <xacro:property name="caster_offset_x" value="-0.25"/>
  <xacro:property name="caster_offset_z" value="${caster_radius}"/>

  <!-- Materials -->
  <material name="gray"><color rgba="0.5 0.5 0.5 1"/></material>
  <material name="black"><color rgba="0 0 0 1"/></material>

  <!-- Base link -->
  <link name="base_link">
    <visual>
      <geometry>
        <box size="${base_length} ${base_width} ${base_height}"/>
      </geometry>
      <material name="gray"/>
    </visual>
    <collision>
      <geometry>
        <box size="${base_length} ${base_width} ${base_height}"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="${base_mass}"/>
      <origin xyz="0 0 0"/>
      <inertia ixx="0.1" iyy="0.1" izz="0.1" ixy="0" ixz="0" iyz="0"/>
    </inertial>
  </link>

  <!-- Wheel macro -->
  <xacro:macro name="wheel" params="name">
    <link name="${name}">
      <visual>
        <geometry>
          <cylinder radius="${wheel_radius}" length="${wheel_width}"/>
        </geometry>
        <material name="black"/>
      </visual>
      <collision>
        <geometry>
          <cylinder radius="${wheel_radius}" length="${wheel_width}"/>
        </geometry>
      </collision>
      <inertial>
        <mass value="0.2"/>
        <origin xyz="0 0 0"/>
        <inertia ixx="0.001" iyy="0.001" izz="0.0005" ixy="0" ixz="0" iyz="0"/>
      </inertial>
    </link>
  </xacro:macro>

  <!-- Caster macro -->
  <xacro:macro name="caster" params="name">
    <link name="${name}">
      <visual>
        <geometry>
          <sphere radius="${caster_radius}"/>
        </geometry>
        <material name="black"/>
      </visual>
      <collision>
        <geometry>
          <sphere radius="${caster_radius}"/>
        </geometry>
      </collision>
      <inertial>
        <mass value="0.1"/>
        <origin xyz="0 0 0"/>
        <inertia ixx="0.0002" iyy="0.0002" izz="0.0002" ixy="0" ixz="0" iyz="0"/>
      </inertial>
    </link>
  </xacro:macro>

  <!-- Instantiate wheels -->
  <xacro:wheel name="left_wheel"/>
  <xacro:wheel name="right_wheel"/>

  <!-- Instantiate caster -->
  <xacro:caster name="rear_caster"/>

  <!-- Wheel joints -->
  <joint name="left_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="left_wheel"/>
    <origin xyz="${wheel_offset_x} ${wheel_offset_y} ${wheel_radius}"/>
    <axis xyz="0 1 0"/>
  </joint>

  <joint name="right_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="right_wheel"/>
    <origin xyz="${wheel_offset_x} -${wheel_offset_y} ${wheel_radius}"/>
    <axis xyz="0 1 0"/>
  </joint>

  <!-- Caster joint -->
  <joint name="rear_caster_joint" type="continuous">
    <parent link="base_link"/>
    <child link="rear_caster"/>
    <origin xyz="${caster_offset_x} 0 ${caster_offset_z}"/>
    <axis xyz="0 0 1"/>
  </joint>

</robot>
```

Save as:

```
rasbot_description/urdf/base_with_caster.urdf.xacro
```

---

# 6. Launching the Robot with Caster

```
ros2 launch rasbot_description display.launch.py model:=urdf/base_with_caster.urdf.xacro
```

You should see:

- the base  
- two wheels  
- one rear caster  
- correct placement  
- correct rotation axis  

---

# Navigation

- [Back to Home](Home)  
- [Before: Adding Wheels](Adding-Wheels)  
- [Next: Adding Sensors](Adding-Sensors)
