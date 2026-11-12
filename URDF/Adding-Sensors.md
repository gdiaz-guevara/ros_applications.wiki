🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **P3DX: Sonars**

# Adding Sonars (Pioneer 3‑DX)

The Pioneer 3‑DX includes two ultrasonic sonar modules:

- a **front sonar** mounted on the upper front panel  
- a **rear sonar** mounted on the back panel  

These sensors are passive in URDF:
they do not simulate ultrasonic behavior, but they provide accurate **visual representation** and **reference frames** for future plugins.

> 💡 In URDF a *sensor* is just a **link + fixed joint**: it gives the sensor a frame in the TF tree. The actual simulation of the measurement is added later in Gazebo (as you will do with the LiDAR in the [SLAM module](include_lidar_robot)).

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
        <inertia ixx="1e-6" ixy="0" ixz="0"
                 iyy="1e-6" iyz="0"
                 izz="1e-6"/>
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
        <inertia ixx="1e-6" ixy="0" ixz="0"
                 iyy="1e-6" iyz="0"
                 izz="1e-6"/>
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
          <box size="0.05 0.05 0.05"/>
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

Save the macro as `rasbot_description/urdf/p3dx_sonars.urdf.xacro`, then add it to the main robot file:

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

> 🔍 **Look closely:** the link called `front_sonar` is placed at **negative x** (−0.198), on the same side as the caster, and `back_sonar` at positive x. These names and offsets come from the original Pioneer model. In the activity you will check in RViz which side each ring really ends up on.

---

# 4. The complete main file

After the four components, `rasbot_description/urdf/p3dx.urdf.xacro` must look like this:

```xml
<?xml version="1.0"?>
<robot name="p3dx" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:include filename="$(find rasbot_description)/urdf/p3dx_materials.urdf.xacro"/>
  <xacro:include filename="$(find rasbot_description)/urdf/p3dx_base.urdf.xacro"/>
  <xacro:include filename="$(find rasbot_description)/urdf/p3dx_wheels.urdf.xacro"/>
  <xacro:include filename="$(find rasbot_description)/urdf/p3dx_caster.urdf.xacro"/>
  <xacro:include filename="$(find rasbot_description)/urdf/p3dx_sonars.urdf.xacro"/>

  <xacro:p3dx_base name="p3dx"/>
  <xacro:p3dx_wheel suffix="left"  reflect="1"/>
  <xacro:p3dx_wheel suffix="right" reflect="-1"/>
  <xacro:p3dx_caster/>
  <xacro:p3dx_sonars/>

</robot>
```

The resulting TF tree:

```mermaid
flowchart TD
    base_link --> top_plate
    base_link --> p3dx_left_wheel --> p3dx_left_hubcap
    base_link --> p3dx_right_wheel --> p3dx_right_hubcap
    base_link --> caster_swivel --> caster_wheel --> caster_hubcap
    base_link --> front_sonar
    base_link --> back_sonar
```

---

# 5. Launching the Complete Robot

To visualize the robot:

```
ros2 launch rasbot_description display.launch.py model:=urdf/p3dx.urdf.xacro
```

✅ **Checkpoint** — the complete Pioneer 3‑DX:

![Pioneer 3-DX in RViz2](images/urdf/p3dx_rviz.png)

Also verify:

```bash
xacro src/rasbot_description/urdf/p3dx.urdf.xacro > /tmp/p3dx.urdf && check_urdf /tmp/p3dx.urdf
ros2 run tf2_tools view_frames      # the tree above, as a PDF
```

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [P3DX: Caster](Adding-Casters) | [2 · URDF & Xacro](Introduction_to_URDF) | [Using Meshes](Include-Meshes) |
