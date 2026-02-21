# Advanced Activities: Sensor Integration & Custom Robot Design

These activities build on everything learned in this module and push you toward real robotic‑engineering workflows.  
You will integrate professional‑grade sensors, design custom components, and prepare the foundation for your Junior 2 final project.

Each activity increases in complexity and mirrors real tasks performed by roboticists in industry.

---

# Activity 1 — Add a 2D LiDAR (Hokuyo)

Integrate a **Hokuyo 2D LiDAR** into your Pioneer 3‑DX robot.

## Requirements

- Add a new link named `hokuyo_lidar`
- Use a mesh (recommended) or a box primitive
- Attach it to the top plate using a **fixed joint**
- Add at least **two xacro properties**:
  - lidar height  
  - lidar offset  
- Visualize the TF frame in RViz2

## Code Hint

```xml
<link name="hokuyo_lidar">
  <visual>
    <geometry>
      <mesh filename="package://rasbot_description/meshes/sensors/hokuyo.stl"/>
    </geometry>
    <material name="SensorGrey"/>
  </visual>
</link>

<joint name="lidar_joint" type="fixed">
  <origin xyz="0 0 ${lidar_height}"/>
  <parent link="top_plate"/>
  <child link="hokuyo_lidar"/>
</joint>
```

---

# Activity 2 — Replace the 2D LiDAR with a 3D LiDAR (Velodyne)

Upgrade your robot by swapping the Hokuyo for a **Velodyne 3D LiDAR**.

## Requirements

- Remove or comment out the Hokuyo
- Add a new link named `velodyne_lidar`
- Use the correct mesh (e.g., VLP‑16)
- Add a macro that selects the sensor model:
  - `"hokuyo"`  
  - `"velodyne"`  
- Use a property to choose which sensor to load

## Code Hint

```xml
<xacro:property name="lidar_model" value="velodyne"/>

<xacro:macro name="p3dx_lidar" params="model">
  <xacro:if value="${model == 'hokuyo'}">
    <xacro:hokuyo_lidar/>
  </xacro:if>

  <xacro:if value="${model == 'velodyne'}">
    <xacro:velodyne_lidar/>
  </xacro:if>
</xacro:macro>

<xacro:p3dx_lidar model="${lidar_model}"/>
```

---

# Activity 3 — Design a RealSense Camera

Create a **RealSense‑style depth camera** and allow the robot to choose between:

- Hokuyo 2D LiDAR  
- Velodyne 3D LiDAR  
- RealSense depth camera  

## Requirements

- Create a new macro: `p3dx_realsense`
- Use at least **three links**:
  - camera body  
  - left IR sensor  
  - right IR sensor  
- Add a property `sensor_type` with values:
  - `"2d_lidar"`  
  - `"3d_lidar"`  
  - `"realsense"`  
- Use xacro conditionals to load the correct sensor

## Code Hint

```xml
<xacro:property name="sensor_type" value="realsense"/>

<xacro:if value="${sensor_type == 'realsense'}">
  <xacro:p3dx_realsense/>
</xacro:if>
```

---

# Activity 4 — Model a 6‑DOF Robotic Arm

Add a **6‑degree‑of‑freedom robotic arm** to your robot.

You may:

- design your own arm from scratch  
- OR choose an existing industrial robot supported in ROS  

## Examples of real ROS‑supported arms

- UR5 / UR10 (Universal Robots)  
- Kinova Gen3  
- Franka Emika Panda  
- KUKA iiwa  
- ABB IRB‑120  
- Niryo One  

## Requirements

- At least **6 revolute joints**
- At least **6 links**
- Use macros for repeated patterns (e.g., link shapes)
- Use properties for:
  - link lengths  
  - joint limits  
  - base mounting height  
- Attach the arm to the Pioneer using a **fixed joint**

## Code Hint

```xml
<joint name="arm_mount" type="fixed">
  <origin xyz="0 0 0.25"/>
  <parent link="top_plate"/>
  <child link="arm_base_link"/>
</joint>
```

---

# Activity 5 — Junior 2 Project: Design Your Own Robot

This is the **first step** toward your Junior 2 final project.

You must design a **complete robot** from scratch.

## Option A — Mobile Robot

Your robot must include:

- at least **2 wheels** (continuous joints)
- at least **1 caster**
- at least **1 sensor** (2D LiDAR, 3D LiDAR, or RealSense)
- at least **one mesh** replacing a primitive
- at least **one macro you created**
- at least **three xacro properties**
- clean TF tree

## Option B — Robotic Arm

Your robot must include:

- **4–5 DOF minimum**
- revolute joints only
- at least one mesh (e.g., gripper)
- at least one macro
- at least three properties
- correct joint origins


# Navigation

- [Back to Home](Home)  
- [Before: Summary](Summary)
