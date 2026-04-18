## DiffDrive vs OdometryPublisher — why `gz::sim::systems::DiffDrive` odometry can be poor and how to improve it

This document explains, in practical and technical terms, why odometry produced by the `gz::sim::systems::DiffDrive` plugin can sometimes be noisy and produce poor results in Gazebo / GZ‑Sim, and why using the `gz::sim::systems::OdometryPublisher` plugin usually yields much more robust odometry suitable for SLAM and control.

### Executive summary

- `gz::sim::systems::DiffDrive` computes odometry from wheel joints (wheel angular velocities). This can be useful, but when physics (friction, slippage) and contacts are simulated, direct wheel integration can produce a lot of noise and accumulated error.
- `gz::sim::systems::OdometryPublisher` publishes odometry derived from the model's pose in the simulator (or from a better filtered estimate), giving more consistent, stable readings with reliable frame references.
- For SLAM and map building it is recommended to use a reliable odometry source (e.g. `OdometryPublisher`) and keep the `DiffDrive` odometry on a separate/unused topic if the plugin is retained for wheel control.

### Why `DiffDrive` odometry can be noisy or poor

1. Low publish frequency or jitter: if `odom_publish_frequency` is very low (e.g. 1 Hz) or the simulator has step jitter, integrating velocities results in large jumps and artefacts.
2. Joint-based estimation: `DiffDrive` integrates wheel velocities. With wheel slip, variable friction, or free casters, wheel velocities do not accurately reflect chassis translation.
3. Noise from contact models: the simulator introduces micro‑adjustments, collisions, and contact noise that joints report; integrating those raw values amplifies the noise.
4. Inconsistent frames: `DiffDrive` might publish odometry using a different `frame_id` or conventions than other nodes, producing jumps when multiple sources are combined.
5. TF and latency issues: if TF between `odom` and `base_link` isn't published synchronously, SLAM and localization nodes see inconsistent readings.

Practical consequence: warped maps, pose arrows pointing inconsistently (see screenshot), and poor localization/tracking.


> Example screenshot showing noisy odometry from `DiffDrive` (user example):

![SLAM odometry comparison](Pictures/slam_odometry.png)

*Figure: SLAM result comparison — OdometryPublisher (stable) vs DiffDrive (noisy odometry vectors).* 

### Why `OdometryPublisher` improves things

- It publishes odometry based on the model pose in the simulator (or a filtered variant), so it reflects the actual chassis motion, not only wheel rotation.
- It supports higher, steady publish rates and consistent `odom`/`base_link` frames, reducing jitter and TF timing mismatches.
- It avoids errors caused by wheel slip or passive casters that don't represent the true vehicle translation.
- Result: smoother, more coherent odometry → better SLAM maps and improved control performance.

### Practical recommendation for `p3dx_gz` (example)

Instead of relying solely on `DiffDrive` for odometry, use `DiffDrive` for motion (receiving `cmd_vel` and driving the wheels) but publish authoritative odometry from `OdometryPublisher`. Common pattern:

- Keep the `DiffDrive` plugin, but point its `odom_topic` to an unused topic (e.g. `/unused/diff_drive_odometry`) so it doesn't interfere with your main `/odom`.
- Add `OdometryPublisher` to publish to `/odom`, and map that topic in the bridge to ROS 2.

Below is the `p3dx_gz.urdf.xacro` example you provided, adapted to isolate the DiffDrive odom and add `OdometryPublisher`:

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="p3dx">

    <xacro:include filename="$(find rasbot_description)/urdf/p3dx.urdf.xacro"/>

    <gazebo>
        <plugin filename="gz-sim-diff-drive-system"
                name="gz::sim::systems::DiffDrive">

            <left_joint>p3dx_left_wheel_joint</left_joint>
            <right_joint>p3dx_right_wheel_joint</right_joint>

            <wheel_separation>0.31</wheel_separation>
            <wheel_radius>0.0868</wheel_radius>
            <topic>cmd_vel</topic>

            <odom_topic>/unused/diff_drive_odometry</odom_topic>
            <tf_topic>/unused/diff_drive_tf</tf_topic>
            <frame_id>odom_diff_drive</frame_id>
            <child_frame_id>base_link</child_frame_id>
            <odom_publish_frequency>1</odom_publish_frequency>
        </plugin>
    </gazebo>

    <gazebo>
      <plugin
        filename="gz-sim-odometry-publisher-system"
        name="gz::sim::systems::OdometryPublisher">
        <odom_publish_frequency>20</odom_publish_frequency>
        <robot_base_frame>base_link</robot_base_frame>
        <odom_frame>odom</odom_frame>
        <odom_topic>odom</odom_topic>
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

    ... (sensors and materials)

    <xacro:include filename="$(find p3dx_gazebo)/urdf/robot_material_support.xacro"/>

</robot>
```

Note: the idea is to publish the main odometry on `/odom` from `OdometryPublisher` at 20 Hz, while leaving `DiffDrive` running but with its odometry isolated on `/unused/*`. This prevents conflicts in the bridge and with nodes subscribing to `/odom`.

### Recommended `bridge_config.yaml` changes

Example ROS↔GZ mappings to use the odometry from `OdometryPublisher` and receive TF from the model pose:

```yaml
- ros_topic_name: "odom"
  gz_topic_name: "odom"
  ros_type_name: "nav_msgs/msg/Odometry"
  gz_type_name: "gz.msgs.Odometry"
  direction: GZ_TO_ROS

- ros_topic_name: "tf"
  gz_topic_name: "/model/<entity>/pose"
  ros_type_name: "tf2_msgs/msg/TFMessage"
  gz_type_name: "gz.msgs.Pose_V"
  direction: GZ_TO_ROS

- ros_topic_name: "joint_states"
  gz_topic_name: "joint_states"
  ros_type_name: "sensor_msgs/msg/JointState"
  gz_type_name: "gz.msgs.Model"
  direction: GZ_TO_ROS

- ros_topic_name: "cmd_vel"
  gz_topic_name: "cmd_vel"
  ros_type_name: "geometry_msgs/msg/Twist"
  gz_type_name: "gz.msgs.Twist"
  direction: ROS_TO_GZ

- ros_topic_name: "scan"
  gz_topic_name: "/scan"
  ros_type_name: "sensor_msgs/msg/LaserScan"
  gz_type_name: "gz.msgs.LaserScan"
  direction: GZ_TO_ROS

- ros_topic_name: "scan/points"
  gz_topic_name: "/scan/points"
  ros_type_name: "sensor_msgs/msg/PointCloud2"
  gz_type_name: "gz.msgs.PointCloudPacked"
  direction: GZ_TO_ROS

```

### How to test (minimal steps)

1. Launch your world/robot with your existing `p3dx_gz` launch. Make sure the `robot_description` and plugins load.

2. Verify `/odom` comes from `OdometryPublisher`:

```bash
ros2 topic echo /odom --once
ros2 topic echo /tf --once
ros2 topic echo /joint_states -n 1
```

3. Run a SLAM node (e.g. `slam_toolbox` or `gmapping`) and inspect the map in RViz. With stable odometry (OdometryPublisher) you should get coherent maps; with noisy DiffDrive odometry you'll see distortions and jumps.

4. Visual comparison: the noisy vectored poses produced by DiffDrive at low frequency typically show misaligned vectors on the map (see screenshot). With OdometryPublisher the pose vectors are consistent and the map is produced correctly.

### Extra tips and tuning

- If you need encoder-style odometry for a node that expects it, publish both: encoder-based odom and pose-based odom, but keep topics clearly named and use the one required by your navigation/SLAM stack.
- Set `odom_publish_frequency` of `OdometryPublisher` to 10–50 Hz if the sim and network allow; avoid 1 Hz for main odometry.
- Consider using a filter (e.g. a Kalman filter or `robot_localization`) when combining IMU and odom sources for extra robustness.


# Navigation

- [Back to Home](Home)
- [Before: SLAM Implementation](slam_implementation)
- [Next: SLAM Activity](slam_activity)