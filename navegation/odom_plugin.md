🏠 [Home](Home) › [5 · SLAM](include_lidar_robot) › **Better Odometry**

# Better Odometry: DiffDrive vs OdometryPublisher

SLAM and Nav2 rely on **odometry** (`odom → base_link`) to predict how the robot moved between two scans. If odometry is noisy, maps get warped. This page explains why the odometry of `gz::sim::systems::DiffDrive` can be poor in simulation, and how `gz::sim::systems::OdometryPublisher` fixes it.

![SLAM odometry comparison: OdometryPublisher (stable) vs DiffDrive (noisy)](images/slam/slam_odometry.png)

*SLAM result comparison — consistent pose arrows with OdometryPublisher vs scattered ones with a badly configured DiffDrive odometry.*

---

## 1. Two ways of computing odometry

| | `DiffDrive` odometry | `OdometryPublisher` |
|---|---|---|
| Computed from | **Wheel joint velocities** (like real encoders) | The **true pose** of the model in the simulator |
| Affected by wheel slip / contacts | ✅ yes | ❌ no |
| Affected by wrong `wheel_radius` / `wheel_separation` | ✅ yes — systematic error | ❌ no |
| Realism | High (behaves like a real robot) | Low (perfect: "ground truth") |
| Best for | Testing filters / realistic experiments | Learning SLAM and Nav2 with clean data |

### Why DiffDrive odometry can be poor

1. **Wrong geometry** — a `wheel_separation` of 0.30 instead of 0.316 makes every turn 5 % wrong; the error accumulates.
2. **Low publish frequency** — with `odom_publish_frequency` = 1 Hz, SLAM receives large, jumpy increments.
3. **Slip and contact noise** — wheels and casters slip; integrated joint velocities do not match the true motion.
4. **Conflicting publishers** — two plugins publishing `odom → base_link` on the same TF topic make the robot "teleport".

---

## 2. The recommended setup for SLAM

Keep **DiffDrive for motion** (it still receives `cmd_vel` and turns the wheels), but send its odometry and TF to **unused topics**, and let **OdometryPublisher** publish `/odom` and the TF:

```mermaid
flowchart LR
    CV["/cmd_vel"] --> DD["DiffDrive"] --> W["wheel joints"]
    DD -. "odom & tf → /unused/*" .-> X["(ignored)"]
    OP["OdometryPublisher"] -- "odom" --> B["bridge"] -- "/odom" --> R["ROS 2"]
    OP -- "/model/p3dx/pose<br/>(odom → base_link)" --> B -- "/tf" --> R
```

Replace the DiffDrive block of `p3dx_gazebo/urdf/p3dx_gz.urdf.xacro` and add the OdometryPublisher. The complete file (with the LiDAR from [Adding a LiDAR](include_lidar_robot)):

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="p3dx">

  <xacro:include filename="$(find rasbot_description)/urdf/p3dx.urdf.xacro"/>

  <!-- DiffDrive: only for MOTION. Its odometry goes to unused topics. -->
  <gazebo>
    <plugin filename="gz-sim-diff-drive-system"
            name="gz::sim::systems::DiffDrive">
      <left_joint>p3dx_left_wheel_joint</left_joint>
      <right_joint>p3dx_right_wheel_joint</right_joint>
      <wheel_separation>0.316</wheel_separation>
      <wheel_radius>0.09</wheel_radius>
      <topic>cmd_vel</topic>

      <odom_topic>/unused/diff_drive_odometry</odom_topic>
      <tf_topic>/unused/diff_drive_tf</tf_topic>
      <frame_id>odom_diff_drive</frame_id>
      <child_frame_id>base_link</child_frame_id>
      <odom_publish_frequency>1</odom_publish_frequency>
    </plugin>
  </gazebo>

  <!-- OdometryPublisher: odometry from the true model pose -->
  <gazebo>
    <plugin filename="gz-sim-odometry-publisher-system"
            name="gz::sim::systems::OdometryPublisher">
      <odom_publish_frequency>20</odom_publish_frequency>
      <robot_base_frame>base_link</robot_base_frame>
      <odom_frame>odom</odom_frame>
      <odom_topic>odom</odom_topic>
      <!-- TF is published on /model/<model name>/pose by default -->
    </plugin>
  </gazebo>

  <gazebo>
    <plugin filename="gz-sim-joint-state-publisher-system"
            name="gz::sim::systems::JointStatePublisher">
      <topic>joint_states</topic>
      <joint_name>p3dx_left_wheel_joint</joint_name>
      <joint_name>p3dx_right_wheel_joint</joint_name>
      <joint_name>base_caster_swivel_joint</joint_name>
      <joint_name>caster_swivel_wheel_joint</joint_name>
    </plugin>
  </gazebo>

  <!-- GPU LiDAR: same block as in "Adding a LiDAR" -->
  <gazebo reference="rplidar_link">
    <sensor name="rplidar_sensor" type="gpu_lidar">
      <gz_frame_id>rplidar_link</gz_frame_id>
      <always_on>true</always_on>
      <visualize>true</visualize>
      <update_rate>10</update_rate>
      <topic>scan</topic>
      <lidar>
        <scan>
          <horizontal>
            <samples>360</samples>
            <resolution>1</resolution>
            <min_angle>-3.14159</min_angle>
            <max_angle>3.14159</max_angle>
          </horizontal>
        </scan>
        <range>
          <min>0.20</min>
          <max>12.0</max>
          <resolution>0.01</resolution>
        </range>
        <noise>
          <type>gaussian</type>
          <mean>0.0</mean>
          <stddev>0.01</stddev>
        </noise>
      </lidar>
    </sensor>
  </gazebo>

  <xacro:include filename="$(find p3dx_gazebo)/urdf/robot_material_support.xacro"/>

</robot>
```

---

## 3. Bridge changes

Only the **tf** entry changes: OdometryPublisher publishes `odom → base_link` on `/model/<model name>/pose`. Our robot is spawned with the name **`p3dx`** (launch argument `entity`), so:

```yaml
# OdometryPublisher sends odom -> base_link on /model/<robot name>/pose
- ros_topic_name: "tf"
  gz_topic_name: "/model/p3dx/pose"
  ros_type_name: "tf2_msgs/msg/TFMessage"
  gz_type_name: "gz.msgs.Pose_V"
  direction: GZ_TO_ROS
```

The `odom`, `cmd_vel`, `joint_states`, `clock`, `scan` and `scan/points` entries stay the same.

> ⚠️ If you spawn the robot with another name (`entity:=robot1`), change `/model/p3dx/pose` accordingly — otherwise there is **no** `odom → base_link` and nothing works.

---

## 4. Test

```bash
colcon build --symlink-install && source install/setup.bash
ros2 launch p3dx_gazebo p3dx_gz.launch.py world_name:=turtlebot3_world.sdf initial_pose_x:=-2.0 initial_pose_y:=-0.5
```

```bash
ros2 topic hz /odom                         # ~20 Hz (OdometryPublisher)
ros2 run tf2_ros tf2_echo odom base_link    # changes when you drive
ros2 topic list | grep unused               # (nothing: unused topics are not bridged)
```

> ⚠️ Notice that `odom → base_link` starts at **(−2.0, −0.5)**, not at (0, 0): OdometryPublisher measures the pose in Gazebo's **world** frame, so `odom` = world origin. DiffDrive instead starts `odom` where the robot is spawned. Keep this in mind when you set the initial pose in Nav2.

Then repeat the mapping of [SLAM Implementation § 16](slam_implementation) and compare with your first map.

---

## 5. Tips

- For realistic experiments (EKF, testing robustness) use the **DiffDrive** odometry with correct geometry and `odom_publish_frequency` ≥ 20 Hz, and add noise to the sensors.
- Never have **two** publishers of `odom → base_link` at the same time.
- In the [outdoor module](nav_sat_concepts), `robot_localization` fuses `/odom` with IMU and GPS — there the odometry source matters even more.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [SLAM Implementation](slam_implementation) | [5 · SLAM](include_lidar_robot) | [📝 SLAM Activity](slam_activity) |
