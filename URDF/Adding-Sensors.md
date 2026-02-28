# Adding Sonars (Pioneer 3‑DX)

The Pioneer 3‑DX includes two ultrasonic sonar modules:

- a **front sonar** mounted on the upper front panel  
- a **rear sonar** mounted on the back panel  

These sensors are passive in URDF:  
they do not simulate ultrasonic behavior, but they provide accurate **visual representation** and **reference frames** for future plugins.

This section explains how both sonars are modeled and attached to the robot.

---

# 1. Sonar Components

Each sonar consists of:

- a **link** containing:
  - inertial properties  
  - a visual mesh  
  - a simple collision shape  
- a **fixed joint** attaching it to the base  

Meshes are located in:

```
rasbot_description/meshes/p3dx/
```

and use the material:

```
SonarYellow
```

---

# 2. Sonar Macro

Both sonars are defined inside a single macro:

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:macro name="p3dx_sonars" params="">

    <!-- ========================= -->
    <!-- FRONT SONAR               -->
    <!-- ========================= -->
    <link name="front_sonar">
      <inertial>
        <mass value="0.0001"/>
        <origin xyz="0 0 0"/>
        <inertia ixx="1" ixy="0" ixz="0"
                 iyy="1" iyz="0"
                 izz="1"/>
      </inertial>

      <visual>
        <origin xyz="0 0 0"/>
        <geometry>
          <mesh filename="package://rasbot_description/meshes/p3dx/front_sonar.stl"/>
        </geometry>
        <material name="SonarYellow"/>
      </visual>

      <collision>
        <origin xyz="0 0 0"/>
        <geometry>
          <box size="0.05 0.05 0.05"/>
        </geometry>
      </collision>
    </link>

    <joint name="base_front_sonar_joint" type="fixed">
      <origin xyz="-0.198 0 0.208"/>
      <parent link="base_link"/>
      <child link="front_sonar"/>
    </joint>

    <!-- ========================= -->
    <!-- BACK SONAR                -->
    <!-- ========================= -->
    <link name="back_sonar">
      <inertial>
        <mass value="0.0001"/>
        <origin xyz="0 0 0"/>
        <inertia ixx="1" ixy="0" ixz="0"
                 iyy="1" iyz="0"
                 izz="1"/>
      </inertial>

      <visual>
        <origin xyz="0 0 0"/>
        <geometry>
          <mesh filename="package://rasbot_description/meshes/p3dx/back_sonar.stl"/>
        </geometry>
        <material name="SonarYellow"/>
      </visual>

      <collision>
        <origin xyz="0 0 0"/>
        <geometry>
          <box size="0.5 0.25 0.05"/>
        </geometry>
      </collision>
    </link>

    <joint name="base_back_sonar_joint" type="fixed">
      <origin xyz="0.109 0 0.209"/>
      <parent link="base_link"/>
      <child link="back_sonar"/>
    </joint>

  </xacro:macro>

</robot>
```

---

# 3. Including the Sonars in the Robot

Add the macro to the main robot file:

```xml
<xacro:include filename="$(find rasbot_description)/urdf/p3dx_sonars.urdf.xacro"/>
```

Then instantiate it:

```xml
<xacro:p3dx_sonars/>
```

This attaches:

- the **front sonar** at `(-0.198, 0, 0.208)`  
- the **rear sonar** at `(0.109, 0, 0.209)`  

Both are fixed to the base.

---

# 4. Launching the Robot with Sonars

To visualize the robot:

```
ros2 launch rasbot_description display.launch.py model:=urdf/p3dx.urdf.xacro
```

You should now see:

- the chassis  
- the wheels  
- the caster  
- the front sonar  
- the rear sonar  

All correctly positioned and colored.

---

# Navigation

- [Back to Home](Home)  
- [Before: Adding Casters](Adding-Casters)  
- [Next: Tools & Plugins for URDF (2026)](Tools-Plugins-for-URDF-2026)
