# Defining Materials and Building the Pioneer 3‑DX Base

Before constructing the robot base, we must define all the materials that will be used across the Pioneer 3‑DX model.  
This keeps the URDF clean, reusable, and consistent.

---

# 1. Creating the Material Library

We start by defining a **xacro macro** that contains all the colors used by the Pioneer 3‑DX:

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:macro name="p3dx_materials" params="">

    <material name="ChassisRed">
      <color rgba="0.851 0.000 0.000 1.0"/>
    </material>

    <material name="TopBlack">
      <color rgba="0.038 0.038 0.038 1.0"/>
    </material>

    <material name="WheelBlack">
      <color rgba="0.117 0.117 0.117 1.0"/>
    </material>

    <material name="CasterGrey">
      <color rgba="0.500 0.500 0.500 1.0"/>
    </material>

    <material name="HubcapYellow">
      <color rgba="1.000 0.811 0.151 1.0"/>
    </material>

    <material name="SonarYellow">
      <color rgba="0.715 0.583 0.210 1.0"/>
    </material>

  </xacro:macro>

</robot>
```

Save as:

```
rasbot_description/urdf/p3dx_materials.urdf.xacro
```

---

# 2. Building the Base of the Pioneer 3‑DX

Now we define the **base of the robot**, using the real STL meshes for the chassis and top plate.

We include the materials and then create a macro that builds only the base:

```xml
<?xml version="1.0"?>
<robot name="p3dx_base" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <!-- Incluir materiales -->
  <xacro:include filename="$(find rasbot_description)/urdf/p3dx_materials.urdf.xacro"/>
  <xacro:p3dx_materials/>

  <!-- ========================================================= -->
  <!-- MACRO: SOLO LA BASE DEL PIONEER 3-DX                      -->
  <!-- ========================================================= -->
  <xacro:macro name="p3dx_base" params="name">

    <!-- ========================= -->
    <!-- BASE LINK (CHASSIS)       -->
    <!-- ========================= -->
    <link name="base_link">
      <inertial>
        <mass value="3.5"/>
        <origin xyz="0 0 0"/>
        <inertia ixx="1" ixy="0" ixz="0"
                 iyy="1" iyz="0"
                 izz="1"/>
      </inertial>

      <visual>
        <origin xyz="-0.045 0 0.148" rpy="0 0 0"/>
        <geometry>
          <mesh filename="package://rasbot_description/meshes/p3dx/chassis.stl"/>
        </geometry>
        <material name="ChassisRed"/>
      </visual>

      <collision>
        <origin xyz="0 0 0"/>
        <geometry>
          <box size="0.01 0.01 0.01"/>
        </geometry>
      </collision>
    </link>

    <!-- ========================= -->
    <!-- TOP PLATE                 -->
    <!-- ========================= -->
    <link name="top_plate">
      <inertial>
        <mass value="0.01"/>
        <origin xyz="0 0 0"/>
        <inertia ixx="1" ixy="0" ixz="0"
                 iyy="1" iyz="0"
                 izz="1"/>
      </inertial>

      <visual>
        <origin xyz="0 0 0"/>
        <geometry>
          <mesh filename="package://rasbot_description/meshes/p3dx/top.stl"/>
        </geometry>
        <material name="TopBlack"/>
      </visual>
    </link>

    <joint name="base_top_joint" type="fixed">
      <origin xyz="-0.045 0 0.234" rpy="0 0 0"/>
      <parent link="base_link"/>
      <child link="top_plate"/>
    </joint>

  </xacro:macro>

</robot>
```

Save as:

```
rasbot_description/urdf/p3dx_base.urdf.xacro
```

---

# 3. Assembling the Full Robot (Base Only)

Now we create the main robot file that includes:

- the material library  
- the base macro  
- and instantiates the base  

```xml
<?xml version="1.0"?>
<robot name="p3dx" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:include filename="$(find rasbot_description)/urdf/p3dx_materials.urdf.xacro"/>
  <xacro:include filename="$(find rasbot_description)/urdf/p3dx_base.urdf.xacro"/>

  <xacro:p3dx_base name="p3dx"/>

</robot>
```

Save as:

```
rasbot_description/urdf/p3dx.urdf.xacro
```

---

# 4. Launching the Robot

To visualize the robot in RViz:

```
ros2 launch rasbot_description display.launch.py model:=urdf/p3dx.urdf.xacro
```

You should see:

- the red chassis  
- the black top plate  
- both correctly aligned  
- with the correct materials applied  

---

# Navigation

- [Back to Home](Home)  
- [Before: Xacro](Xacro)  
- [Next: Joint Types Movement](Joint-Types-Movement)
