# Adding Sensors

Sensors allow the robot to perceive its environment.  
In URDF, sensors are modeled as:

- links (physical body of the sensor)  
- joints (how they attach to the robot)  
- optional meshes (for realistic visualization)  

This section adds a **front-mounted sensor**, typically a LiDAR or depth camera.

---

# 1. Sensor Dimensions (Xacro Properties)

Define sensor parameters:

```
<xacro:property name="sensor_width" value="0.05"/>
<xacro:property name="sensor_height" value="0.05"/>
<xacro:property name="sensor_depth" value="0.03"/>
<xacro:property name="sensor_offset_x" value="${base_length/2 + sensor_depth/2}"/>
<xacro:property name="sensor_offset_z" value="${base_height/2 + sensor_height/2}"/>
```

Meaning:

- sensor is a small box  
- placed at the front of the robot  
- height matches the top of the base  

---

# 2. Sensor Macro

Define a reusable sensor block:

```
<xacro:macro name="sensor" params="name">

  <link name="${name}">
    <visual>
      <geometry>
        <box size="${sensor_depth} ${sensor_width} ${sensor_height}"/>
      </geometry>
      <material name="blue"/>
    </visual>

    <collision>
      <geometry>
        <box size="${sensor_depth} ${sensor_width} ${sensor_height}"/>
      </geometry>
    </collision>

    <inertial>
      <mass value="0.1"/>
      <origin xyz="0 0 0"/>
      <inertia ixx="0.0001" iyy="0.0001" izz="0.0001" ixy="0" ixz="0" iyz="0"/>
    </inertial>
  </link>

</xacro:macro>
```

This creates a simple sensor body.

---

# 3. Instantiating the Sensor

```
<xacro:sensor name="front_sensor"/>
```

---

# 4. Attaching the Sensor with a Joint

Sensors are usually rigidly attached, so we use a **fixed** joint.

```
<joint name="front_sensor_joint" type="fixed">
  <parent link="base_link"/>
  <child link="front_sensor"/>
  <origin xyz="${sensor_offset_x} 0 ${sensor_offset_z}"/>
</joint>
```

Notes:

- sensor is centered on Y  
- placed at the front of the robot  
- height matches the top panel  

---

# 5. Optional: Using a Mesh Instead of a Box

If you have a sensor mesh:

```
<visual>
  <geometry>
    <mesh filename="package://rasbot_description/meshes/lidar.stl"/>
  </geometry>
</visual>
```

Replace the box geometry with the mesh.

---

# 6. Complete Example: Base + Wheels + Caster + Sensor

```
<?xml version="1.0"?>
<robot name="robot_with_sensor" xmlns:xacro="http://www.ros.org/wiki/xacro">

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
  <xacro:property name="caster_offset_x" value="-0.25"/>
  <xacro:property name="caster_offset_z" value="${caster_radius}"/>

  <!-- Sensor properties -->
  <xacro:property name="sensor_width" value="0.05"/>
  <xacro:property name="sensor_height" value="0.05"/>
  <xacro:property name="sensor_depth" value="0.03"/>
  <xacro:property name="sensor_offset_x" value="${base_length/2 + sensor_depth/2}"/>
  <xacro:property name="sensor_offset_z" value="${base_height/2 + sensor_height/2}"/>

  <!-- Materials -->
  <material name="gray"><color rgba="0.5 0.5 0.5 1"/></material>
  <material name="black"><color rgba="0 0 0 1"/></material>
  <material name="blue"><color rgba="0 0 1 1"/></material>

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

  <!-- Sensor macro -->
  <xacro:macro name="sensor" params="name">
    <link name="${name}">
      <visual>
        <geometry>
          <box size="${sensor_depth} ${sensor_width} ${sensor_height}"/>
        </geometry>
        <material name="blue"/>
      </visual>
      <collision>
        <geometry>
          <box size="${sensor_depth} ${sensor_width} ${sensor_height}"/>
        </geometry>
      </collision>
      <inertial>
        <mass value="0.1"/>
        <origin xyz="0 0 0"/>
        <inertia ixx="0.0001" iyy="0.0001" izz="0.0001" ixy="0" ixz="0" iyz="0"/>
      </inertial>
    </link>
  </xacro:macro>

  <!-- Instantiate wheels -->
  <xacro:wheel name="left_wheel"/>
  <xacro:wheel name="right_wheel"/>

  <!-- Instantiate caster -->
  <xacro:caster name="rear_caster"/>

  <!-- Instantiate sensor -->
  <xacro:sensor name="front_sensor"/>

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

  <!-- Sensor joint -->
  <joint name="front_sensor_joint" type="fixed">
    <parent link="base_link"/>
    <child link="front_sensor"/>
    <origin xyz="${sensor_offset_x} 0 ${sensor_offset_z}"/>
  </joint>

</robot>
```

Save as:

```
rasbot_description/urdf/base_with_sensor.urdf.xacro
```

---

# 7. Launching the Robot with Sensor

```
ros2 launch rasbot_description display.launch.py model:=urdf/base_with_sensor.urdf.xacro
```

You should see:

- the base  
- two wheels  
- one caster  
- a front-mounted sensor  

---

# Navigation

- [Back to Home](Home)  
- [Before: Adding Casters](Adding-Casters)  
- [Next: Tools & Plugins for URDF (2026)](Tools-&-Plugins-for-URDF-2026)
