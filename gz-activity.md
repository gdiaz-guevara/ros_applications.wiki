# Activity — Gazebo Integration (Junior 2)

This activity extends your previous URDF work. Now that you know how to model robots in URDF/Xacro, you will bring them into Gazebo Sim using ROS 2 and the ros_gz_bridge.

You will complete two tasks:

1. Integrate the 6‑DOF robotic arm from Activity 4 into Gazebo.  
2. Integrate your custom robot from Activity 5 (Junior 2 Project) into Gazebo.

The goal is to make your URDF robots appear and function inside Gazebo Sim.

------------------------------------------------------------

# 1. Activity 4 — 6‑DOF Robotic Arm in Gazebo

In Activity 4 (URDF module), you modeled a 6‑DOF robotic arm and attached it to the Pioneer robot.

Original requirements:

- At least 6 revolute joints  
- At least 6 links  
- Use macros for repeated patterns  
- Use properties for link lengths, joint limits, and mounting height  
- Attach the arm to the Pioneer using a fixed joint

Example:
```xml
<joint name="arm_mount" type="fixed">
  <origin xyz="0 0 0.25"/>
  <parent link="top_plate"/>
  <child link="arm_base_link"/>
</joint>
```
Now you will integrate this arm into Gazebo.

## 1.1 Objective

- Your 6‑DOF arm must appear in Gazebo attached to the Pioneer.  
- All arm joints must be published in joint_states.  
- The TF tree must include all arm links.  
- The robot must load without errors in Gazebo.

## 1.2 Tasks

1. Ensure your arm is included in the simulation xacro (for example p3dx_gz.urdf.xacro or your equivalent simulation file).

2. Verify that the arm is attached to the Pioneer using a fixed joint and that all links and joints are correctly defined.

3. Add all non‑fixed arm joints to the JointStatePublisher plugin inside your simulation xacro.  
   Example pattern (replace with your real joint names):
```xml
   <gazebo>
     <plugin filename="gz-sim-joint-state-publisher-system"
             name="gz::sim::systems::JointStatePublisher">
       <topic>joint_states</topic>
       <joint_name>arm_joint_1</joint_name>
       <joint_name>arm_joint_2</joint_name>
       <joint_name>arm_joint_3</joint_name>
       <joint_name>arm_joint_4</joint_name>
       <joint_name>arm_joint_5</joint_name>
       <joint_name>arm_joint_6</joint_name>
     </plugin>
   </gazebo>
```
4. Rebuild your workspace and launch your Gazebo integration launch file.

5. Check in Gazebo:
   - the Pioneer appears  
   - the arm is attached and visible  
   - the arm does not explode or behave unexpectedly (falling due to gravity is normal)

6. Check in ROS 2:
   - joint_states includes the arm joints  
   - TF tree includes all arm links  

## 1.3 Deliverables

- Updated simulation xacro including the arm and the JointStatePublisher plugin.  
- Screenshot of the robot + arm in Gazebo.  
- Output of:
  ros2 topic echo /joint_states
  showing the arm joints.

------------------------------------------------------------

# 2. Activity 5 — Junior 2 Project in Gazebo

This extends the original Activity 5 — Junior 2 Project: Design Your Own Robot.

Original options:

Option A — Mobile Robot  
Your robot must include:
- at least 2 wheels (continuous joints)
- at least 1 caster
- at least 1 sensor (2D LiDAR, 3D LiDAR, or RealSense)
- at least one mesh replacing a primitive
- at least one macro you created
- at least three xacro properties
- clean TF tree

Option B — Robotic Arm  
Your robot must include:
- 4–5 DOF minimum
- revolute joints only
- at least one mesh (e.g., gripper)
- at least one macro
- at least three properties
- correct joint origins

Now we add the Gazebo requirement.

## 2.1 New Goal

Your final project robot must:

- be visible in Gazebo Sim  
- be integrated with ROS 2  
- publish joint_states  
- and, depending on the type of robot:

  Mobile robot → must have a working DiffDrive plugin  
  Robotic arm → must have a working JointStatePublisher plugin  

It is normal if the robot falls or behaves physically unstable at first.  
The focus of this activity is the integration, not perfect dynamics.

------------------------------------------------------------

# 2.2 Option A — Mobile Robot in Gazebo (DiffDrive)

If you chose a mobile robot:

1. Create a simulation xacro for your robot (similar to p3dx_gz.urdf.xacro).

2. Add a DiffDrive plugin:
```xml
   <gazebo>
     <plugin filename="gz-sim-diff-drive-system"
             name="gz::sim::systems::DiffDrive">
       <left_joint>LEFT_WHEEL_JOINT</left_joint>
       <right_joint>RIGHT_WHEEL_JOINT</right_joint>
       <wheel_separation>VALUE</wheel_separation>
       <wheel_radius>VALUE</wheel_radius>
       <topic>cmd_vel</topic>
       <odom_topic>odom</odom_topic>
       <frame_id>odom</frame_id>
       <child_frame_id>base_link</child_frame_id>
       <odom_publish_frequency>30</odom_publish_frequency>
       <tf_topic>/tf</tf_topic>
     </plugin>
   </gazebo>
```
3. Add a JointStatePublisher plugin listing all non‑fixed joints (wheels, casters, etc.).

4. Integrate your robot into a Gazebo world using a launch file similar to p3dx_gz.launch.py:
   - load the world  
   - load the robot_description  
   - spawn the robot  
   - start ros_gz_bridge  

5. Test:
   - ros2 topic echo /joint_states  
   - ros2 topic echo /odom  
   - ros2 topic pub /cmd_vel ...
   and verify that the robot moves in Gazebo.

------------------------------------------------------------

# 2.3 Option B — Robotic Arm in Gazebo (JointStatePublisher)

If you chose a robotic arm:

1. Create a simulation xacro for your arm robot (or reuse the same URDF if it already works).

2. Add a JointStatePublisher plugin:

```xml
   <gazebo>
     <plugin filename="gz-sim-joint-state-publisher-system"
             name="gz::sim::systems::JointStatePublisher">
       <topic>joint_states</topic>
       <joint_name>arm_joint_1</joint_name>
       <joint_name>arm_joint_2</joint_name>
       <joint_name>arm_joint_3</joint_name>
       <joint_name>arm_joint_4</joint_name>
       <joint_name>arm_joint_5</joint_name>
       <joint_name>arm_joint_6</joint_name>
     </plugin>
   </gazebo>
```
3. Integrate your arm into a Gazebo world using a launch file:
   - load the world  
   - load the robot_description  
   - spawn the robot  
   - start ros_gz_bridge  

4. Test:
   - ros2 topic echo /joint_states  
   - check TF tree  
   - verify that the arm appears correctly in Gazebo  

It is normal if the arm falls or moves due to gravity if you did not fix it to the world or a base.

------------------------------------------------------------

# 2.4 Deliverables

For both options (mobile robot or arm):

- Simulation xacro file(s) with Gazebo plugins  
- bridge_config.yaml (if needed)  
- Launch file that:
  - starts Gazebo  
  - spawns your robot  
  - starts the bridge  
  - starts robot_state_publisher  

- Screenshots:
  - robot in Gazebo  
  - rqt_graph or TF tree  
  - joint_states output  

- A short written explanation (1–2 paragraphs) describing:
  - what type of robot you designed  
  - how you integrated it with Gazebo  
  - what works and what you would improve next  

------------------------------------------------------------
## Navigation

- [Back to Home](Home)