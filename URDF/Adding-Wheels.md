# Adding Wheels

Now that the robot base is defined and you understand how joints work, it is time to add wheels.  
Wheels introduce:

- new links  
- continuous joints  
- correct placement using origins  
- xacro macros for reuse  

This section builds two wheels and attaches them to the base.

---

# 1. Wheel Dimensions (Xacro Properties)

Define wheel parameters at the top of the file:

```
<xacro:property name="wheel_radius" value="0.05"/>
<xacro:property name="wheel_width" value="0.02"/>
<xacro:property name="wheel_offset_x" value="0.2"/>
<xacro:property name="wheel_offset_y" value="${base_width/2 + wheel_width/2}"/>
```

Meaning:

- radius → 5 cm  
- width → 2 cm  
- wheels are placed 20 cm forward  
- wheels are placed at the sides of the base  

---

# 2. Wheel Macro

Create a reusable wheel macro:

```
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
```

This creates a wheel link with:

- visual  
- collision  
- inertial properties  

---

# 3. Instantiating the Wheels

Use the macro to create left and right wheels:

```
<xacro:wheel name="left_wheel"/>
<xacro:wheel name="right_wheel"/>
```

---

# 4. Attaching Wheels with Joints

Wheels rotate, so we use **continuous** joints.

## Left wheel joint

```
<joint name="left_wheel_joint" type="continuous">
  <parent link="base_link"/>
  <child link="left_wheel"/>
  <origin xyz="${wheel_offset_x} ${wheel_offset_y} ${wheel_radius}"/>
  <axis xyz="0 1 0"/>
</joint>
```

## Right wheel joint

```
<joint name="right_wheel_joint" type="continuous">
  <parent link="base_link"/>
  <child link="right_wheel"/>
  <origin xyz="${wheel_offset_x} -${wheel_offset_y} ${wheel_radius}"/>
  <axis xyz="0 1 0"/>
</joint>
```

Notes:

- wheels rotate around the **y-axis**  
- wheels are placed at the correct height using the radius  
- left wheel uses +Y  
- right wheel uses -Y  

---

# 5. Complete Example: Base + Wheels

```
<?xml version="1.0"?>
<robot name="robot_with_wheels" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:property name="base_length" value="0.6"/>
  <xacro:property name="base_width" value="0.4"/>
  <xacro:property name="base_height" value="0.15"/>
  <xacro:property name="base_mass" value="5.0"/>

  <xacro:property name="wheel_radius" value="0.05"/>
  <xacro:property name="wheel_width" value="0.02"/>
  <xacro:property name="wheel_offset_x" value="0.2"/>
  <xacro:property name="wheel_offset_y" value="${base_width/2 + wheel_width/2}"/>

  <material name="gray">
    <color rgba="0.5 0.5 0.5 1"/>
  </material>

  <material name="blue">
    <color rgba="0 0 1 1"/>
  </material>

  <material name="black">
    <color rgba="0 0 0 1"/>
  </material>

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

  <xacro:wheel name="left_wheel"/>
  <xacro:wheel name="right_wheel"/>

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

</robot>
```

Save as:

```
rasbot_description/urdf/base_with_wheels.urdf.xacro
```

---

# 6. Launching the Robot with Wheels

```
ros2 launch rasbot_description display.launch.py model:=urdf/base_with_wheels.urdf.xacro
```

You should see:

- the base  
- two wheels  
- correct placement  
- correct rotation axes  

---

# Navigation

- [Back to Home](Home)  
- [Before: Joint Types & Movement](Joint-Types-&-Movement)  
- [Next: Adding Casters](Adding-Casters)
