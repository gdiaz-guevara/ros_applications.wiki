# Building the Robot Base

Now that you understand URDF fundamentals — shapes, origins, materials, collision geometry, inertial models, and xacro — it is time to start building the actual robot.

We begin with the **robot base**, the root of the entire kinematic tree.  
This base will serve as the foundation for wheels, sensors, arms, and everything else that comes later.

---

# 1. Defining the Base Link

Every robot must have exactly one root link.  
We will call it:

```
base_link
```

Start with a simple box:

```
<link name="base_link">

  <visual>
    <geometry>
      <box size="0.6 0.4 0.15"/>
    </geometry>
    <material name="gray"/>
  </visual>

  <collision>
    <geometry>
      <box size="0.6 0.4 0.15"/>
    </geometry>
  </collision>

  <inertial>
    <mass value="5.0"/>
    <origin xyz="0 0 0"/>
    <inertia ixx="0.1" iyy="0.1" izz="0.1" ixy="0" ixz="0" iyz="0"/>
  </inertial>

</link>
```

This gives the robot a physical body:

- 60 cm long  
- 40 cm wide  
- 15 cm tall  
- 5 kg mass  

---

# 2. Using Xacro Properties for Dimensions

Instead of hardcoding values, define them as variables:

```
<xacro:property name="base_length" value="0.6"/>
<xacro:property name="base_width" value="0.4"/>
<xacro:property name="base_height" value="0.15"/>
<xacro:property name="base_mass" value="5.0"/>
```

Use them:

```
<box size="${base_length} ${base_width} ${base_height}"/>
```

This makes the robot scalable and easy to modify.

---

# 3. Adding a Top Panel (Multiple Shapes)

Let’s add a second shape on top of the base.

```
<visual>
  <origin xyz="0 0 ${base_height/2 + 0.02}"/>
  <geometry>
    <box size="${base_length} ${base_width} 0.04"/>
  </geometry>
  <material name="blue"/>
</visual>
```

This creates a thin blue plate above the base.

---

# 4. Adding Mounting Holes (Cylinders)

Add four cylinders to represent mounting posts:

```
<visual>
  <origin xyz="${base_length/2 - 0.05} ${base_width/2 - 0.05} ${base_height/2}"/>
  <geometry>
    <cylinder radius="0.02" length="0.1"/>
  </geometry>
  <material name="black"/>
</visual>
```

Repeat for the other corners.

---

# 5. Complete Base Link (Xacro Version)

```
<?xml version="1.0"?>
<robot name="robot_base" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:property name="base_length" value="0.6"/>
  <xacro:property name="base_width" value="0.4"/>
  <xacro:property name="base_height" value="0.15"/>
  <xacro:property name="base_mass" value="5.0"/>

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

    <visual>
      <origin xyz="0 0 ${base_height/2 + 0.02}"/>
      <geometry>
        <box size="${base_length} ${base_width} 0.04"/>
      </geometry>
      <material name="blue"/>
    </visual>

    <visual>
      <origin xyz="${base_length/2 - 0.05} ${base_width/2 - 0.05} ${base_height/2}"/>
      <geometry>
        <cylinder radius="0.02" length="0.1"/>
      </geometry>
      <material name="black"/>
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

</robot>
```

Save as:

```
rasbot_description/urdf/base.urdf.xacro
```

---

# 6. Launching the Base

```
ros2 launch rasbot_description display.launch.py model:=urdf/base.urdf.xacro
```

You should see:

- a gray rectangular base  
- a blue top panel  
- four black mounting posts  

This is the foundation for the full robot.

---

# Navigation

- [Back to Home](Home)  
- [Before: Xacro](Xacro)  
- [Next: Joint Types & Movement](Joint-Types-&-Movement)
