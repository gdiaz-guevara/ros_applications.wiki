🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **URDF Activity**

# 📝 URDF Activities: Sensor Integration & Custom Robot Design

These activities push you toward real robot‑engineering workflows: integrating professional sensors, making your description configurable, and designing the robot of your **Junior 2 final project**.

Activities 1–5 are **required**. ⭐ activities are **extra/bonus**.
Work on a copy of the P3DX: `rasbot_description/urdf/p3dx_activity.urdf.xacro`, and launch it with
`ros2 launch rasbot_description display.launch.py model:=urdf/p3dx_activity.urdf.xacro`.

---

# Activity 1 — Add a 2D LiDAR (Hokuyo UTM‑30LX)

Mount a **Hokuyo** 2D LiDAR on the top plate of the P3DX.

## Requirements

- New file `urdf/sensors/hokuyo.urdf.xacro` with a macro `hokuyo_lidar` that receives `parent` and an `*origin` block
- Link `hokuyo_link` with **mesh visual**, **box collision** and an inertial (m = 0.21 kg)
- Fixed joint to `top_plate`
- At least **two xacro properties**: `lidar_height` and `lidar_offset_x`
- The TF frame visible in RViz2

## Mesh

A Hokuyo mesh is included in the course repository: copy `~/ros_applications/jackal_description/meshes/hokuyo_utm30.stl` to `rasbot_description/meshes/sensors/`.

## Code hint

```xml
<xacro:property name="lidar_height" value="0.05"/>
<xacro:property name="lidar_offset_x" value="0.10"/>

<material name="SensorGrey">
  <color rgba="0.3 0.3 0.3 1"/>
</material>

<xacro:macro name="hokuyo_lidar" params="parent *origin">
  <link name="hokuyo_link">
    <visual>
      <geometry>
        <mesh filename="package://rasbot_description/meshes/sensors/hokuyo_utm30.stl"/>
      </geometry>
      <material name="SensorGrey"/>
    </visual>
    <!-- add <collision> and <inertial> here -->
  </link>

  <joint name="hokuyo_joint" type="fixed">
    <xacro:insert_block name="origin"/>
    <parent link="${parent}"/>
    <child link="hokuyo_link"/>
  </joint>
</xacro:macro>

<xacro:hokuyo_lidar parent="top_plate">
  <origin xyz="${lidar_offset_x} 0 ${lidar_height}" rpy="0 0 0"/>
</xacro:hokuyo_lidar>
```

✅ `ros2 run tf2_ros tf2_echo base_link hokuyo_link` must show z ≈ 0.234 + `lidar_height`.

---

# Activity 2 — A 3D LiDAR (Velodyne VLP‑16) selectable with a property

Add a **Velodyne VLP‑16** and make the description choose **one** LiDAR with a single property.

## Requirements

- Macro `velodyne_lidar` (link `velodyne_link`, cylinder collision r = 0.0516 m, h = 0.0717 m, m = 0.83 kg)
- Property `lidar_model` with values `hokuyo` or `velodyne`
- `xacro:if` conditionals so that **only one** sensor is created

## Mesh

```bash
sudo apt install ros-jazzy-velodyne-description
```

Use `package://velodyne_description/meshes/VLP16_base_1.dae` (and `VLP16_scan.dae`), or a cylinder primitive.

## Code hint

```xml
<xacro:property name="lidar_model" value="velodyne"/>

<xacro:if value="${lidar_model == 'hokuyo'}">
  <xacro:hokuyo_lidar parent="top_plate">
    <origin xyz="0.1 0 0.05"/>
  </xacro:hokuyo_lidar>
</xacro:if>

<xacro:if value="${lidar_model == 'velodyne'}">
  <xacro:velodyne_lidar parent="top_plate">
    <origin xyz="0.1 0 0.04"/>
  </xacro:velodyne_lidar>
</xacro:if>
```

💡 **Bonus:** make it a launch‑time argument instead of a property:

```xml
<xacro:arg name="lidar_model" default="hokuyo"/>
<xacro:property name="lidar_model" value="$(arg lidar_model)"/>
```

and test with `xacro p3dx_activity.urdf.xacro lidar_model:=velodyne`.

---

# Activity 3 — Design a RealSense‑style depth camera

Model a depth camera **from primitives** (no mesh needed) and add it as a third option.

## Requirements

- Macro `p3dx_realsense` with **at least three links**:
  - `camera_link` — body: box 0.025 × 0.09 × 0.025 m
  - `camera_left_ir_frame` and `camera_right_ir_frame` — 0.05 m apart along y
  - `camera_color_optical_frame` — rotated `rpy="${-pi/2} 0 ${-pi/2}"` (optical convention: z forward)
- Property `sensor_type` with values `2d_lidar`, `3d_lidar`, `realsense`

```xml
<xacro:property name="sensor_type" value="realsense"/>

<xacro:if value="${sensor_type == 'realsense'}">
  <xacro:p3dx_realsense parent="top_plate"/>
</xacro:if>
```

✅ In RViz the optical frame's **blue (z) axis must point forward**.

---

# Activity 4 — Model a 6‑DOF robotic arm on the P3DX

Add a **6‑degree‑of‑freedom arm** mounted on the top plate. You may design your own or model an existing one (UR5, Kinova Gen3, Franka Panda, KUKA iiwa, ABB IRB‑120, Niryo One…).

## Requirements

- ≥ **6 revolute joints** with realistic `<limit>` values
- ≥ **6 links** with visual, collision **and** inertial
- **Macros** for repeated patterns (e.g., one macro `arm_segment` used several times)
- **Properties** for link lengths, joint limits and mounting height
- A **fixed joint** to the robot:

```xml
<joint name="arm_mount" type="fixed">
  <origin xyz="0 0 0.01"/>
  <parent link="top_plate"/>
  <child link="arm_base_link"/>
</joint>
```

✅ With `joint_state_publisher_gui` every slider moves the expected segment and nothing goes through the robot body at 0 rad.

---

# Activity 5 — Junior 2 Project: design your own robot

First step of your final project: a **complete robot designed by your team**, in its own package `<team>_description`.

## Option A — Mobile robot

- ≥ **2 wheels** (continuous joints) and ≥ **1 caster**
- ≥ **1 sensor** (2D LiDAR, 3D LiDAR or depth camera)
- ≥ **1 mesh** replacing a primitive
- ≥ **1 macro** you created and ≥ **3 xacro properties**
- Realistic inertias (use the [inertia macros](Inertial-Models))
- Clean TF tree (`view_frames`)

## Option B — Robotic arm

- **4–5 DOF minimum**, revolute joints only
- ≥ 1 mesh (e.g., gripper), ≥ 1 macro, ≥ 3 properties
- Correct joint origins (each joint at the real rotation center)

> 💡 Keep this robot clean: in the next modules you will put it in Gazebo, add SLAM and make it navigate.

---

# ⭐ Extra Activity 6 — Fix the warnings

1. Add a `base_footprint` root link (no inertia) with a fixed joint to `base_link`, and check that the KDL warning disappears.
2. In RViz, find out on which side the `front_sonar` and `back_sonar` really are (enable **TF → Show Names**). Is the naming consistent with the caster position? Propose a fix.

# ⭐ Extra Activity 7 — Inertia by macro

Replace **every** hand‑written `<inertial>` of the P3DX by the `box_inertia` / `cylinder_inertia` macros of [Inertial Models](Inertial-Models). Compare the numbers with the original ones.

---

# Deliverables

- `rasbot_description` with the activity files and `<team>_description` (Git link or zip)
- PDF report with RViz screenshots of Activities 1–5, the `view_frames` tree of Activity 5 and the `xacro` commands you used

# Evaluation

| Criterion | Points |
|-----------|--------|
| Activity 1 — Hokuyo with properties | 15 |
| Activity 2 — Velodyne + working conditional | 15 |
| Activity 3 — RealSense with correct optical frame | 15 |
| Activity 4 — 6‑DOF arm with macros | 25 |
| Activity 5 — Own robot design | 25 |
| Report and code quality | 5 |
| ⭐ Extras | +5 each |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [URDF Summary](Summary) | [2 · URDF & Xacro](Introduction_to_URDF) | **Next module:** [Intro to Gazebo](intro_gazebo_sim) |
