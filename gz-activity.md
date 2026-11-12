🏠 [Home](Home) › [4 · ROS 2 ↔ Gazebo](ros_gz_bridge) › **Bridge Activity**

# 📝 Activity — Gazebo Integration (Junior 2)

You know how to model robots in URDF/Xacro and how to bring the P3DX into Gazebo. Now you will integrate **your own robots** from the URDF activities:

1. The **6‑DOF arm** of [URDF Activity 4](Activity-urdf), mounted on the P3DX
2. Your **Junior 2 robot** of [URDF Activity 5](Activity-urdf)

The goal is integration — the robots must appear, publish their state, and (for mobile robots) drive. Perfect dynamics are **not** required.

---

# Part 1 — The 6‑DOF arm on the P3DX in Gazebo

## Objective

- The arm appears in Gazebo attached to the P3DX
- All arm joints are published on `/joint_states` and the TF tree contains all arm links
- The P3DX still drives with `cmd_vel`

## Tasks

1. Include your arm in a simulation xacro, e.g. `p3dx_gazebo/urdf/p3dx_arm_gz.urdf.xacro` (copy of `p3dx_gz.urdf.xacro` + your arm include).
2. Add every **non‑fixed** arm joint to the JointStatePublisher (replace with your real joint names):

```xml
<gazebo>
  <plugin filename="gz-sim-joint-state-publisher-system"
          name="gz::sim::systems::JointStatePublisher">
    <topic>joint_states</topic>
    <joint_name>p3dx_left_wheel_joint</joint_name>
    <joint_name>p3dx_right_wheel_joint</joint_name>
    <joint_name>arm_joint_1</joint_name>
    <joint_name>arm_joint_2</joint_name>
    <joint_name>arm_joint_3</joint_name>
    <joint_name>arm_joint_4</joint_name>
    <joint_name>arm_joint_5</joint_name>
    <joint_name>arm_joint_6</joint_name>
  </plugin>
</gazebo>
```

> 💡 If you list **no** `<joint_name>` at all, the plugin publishes **every** joint of the model.

3. Add a launch argument (or a copy of the launch file) to load the new xacro.
4. Launch and check:
   - in Gazebo: robot + arm visible; the arm **falls by gravity** (normal: nothing holds the joints yet)
   - in ROS 2: `ros2 topic echo /joint_states --once` lists the arm joints; `ros2 run tf2_tools view_frames` shows the arm links

## ⭐ Bonus: hold the arm in position

Add one `JointPositionController` per joint so the arm stays up, and command it from ROS 2 through the bridge:

```xml
<gazebo>
  <plugin filename="gz-sim-joint-position-controller-system"
          name="gz::sim::systems::JointPositionController">
    <joint_name>arm_joint_2</joint_name>
    <topic>arm_joint_2/cmd</topic>
    <p_gain>50</p_gain>
    <i_gain>0.1</i_gain>
    <d_gain>5</d_gain>
  </plugin>
</gazebo>
```

```yaml
- ros_topic_name: "arm_joint_2/cmd"
  gz_topic_name: "arm_joint_2/cmd"
  ros_type_name: "std_msgs/msg/Float64"
  gz_type_name: "gz.msgs.Double"
  direction: ROS_TO_GZ
```

```bash
ros2 topic pub --once /arm_joint_2/cmd std_msgs/msg/Float64 "{data: 0.8}"
```

---

# Part 2 — Your Junior 2 robot in Gazebo

Create a package `<team>_gazebo` (same structure as `p3dx_gazebo`).

## Option A — Mobile robot

1. Simulation xacro that includes your description and adds:
   - **DiffDrive** with *your* joint names, wheel separation and radius (taken from your URDF!)
   - **JointStatePublisher** with all non‑fixed joints
   - Gazebo colors
2. `bridge_config.yaml` with at least `clock`, `cmd_vel`, `odom`, `tf`, `joint_states`
3. A launch file that starts Gazebo, `robot_state_publisher`, spawns the robot and starts the bridge
4. Test:

```bash
ros2 topic echo /odom --once
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

The robot must drive forward when you press `i`, and `/odom` must agree with what you see (drive 1 m and compare).

## Option B — Robotic arm

1. Fix the base to the world so the arm does not fall over:

```xml
<link name="world"/>
<joint name="world_to_base" type="fixed">
  <parent link="world"/>
  <child link="base_link"/>
</joint>
```

2. JointStatePublisher (+ ⭐ JointPositionController for each joint)
3. Launch file + bridge as in Option A
4. Verify `/joint_states` and the TF tree

---

# Deliverables

- Simulation xacro(s), `bridge_config.yaml`, launch file(s)
- Screenshots: robot in Gazebo, RViz with RobotModel + TF, `rqt_graph`
- `ros2 topic echo /joint_states --once` output
- 1–2 paragraphs: what you built, what worked, what you would improve

# Evaluation

| Criterion | Points |
|-----------|--------|
| Part 1 — arm visible, joints in `/joint_states` and TF | 35 |
| Part 2 — robot spawns with a single launch command | 25 |
| Part 2 — DiffDrive (A) or joint publishing (B) working | 25 |
| Report and screenshots | 15 |
| ⭐ JointPositionController controlled from ROS 2 | +10 |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [ros_gz_bridge + P3DX](ros_gz_bridge) | [4 · ROS 2 ↔ Gazebo](ros_gz_bridge) | **Next module:** [Adding a LiDAR](include_lidar_robot) |
