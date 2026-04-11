# Integrating an RPLIDAR A2 into the P3DX Robot (URDF + Gazebo + ROS 2 Bridge)

This document explains how to fully integrate a 2D LiDAR (RPLIDAR A2) into the P3DX robot.  
The process includes:

1. Creating the LiDAR Xacro macro  
2. Instantiating the macro inside the P3DX URDF  
3. Adding the Gazebo GPU LiDAR plugin  
4. Configuring the ROS ↔ Gazebo bridge  
---

# 1. Creating the RPLIDAR Xacro Macro

We begin by defining a reusable macro that creates:

- A fixed joint  
- A LiDAR link  
- Visual and collision geometry  
- Inertial properties  

The macro expects:

- `name`: prefix for link and joint  
- `parent_link`: where the LiDAR attaches  
- `mass`, `radius`, `length`: inertial parameters  
- `origin`: pose of the LiDAR relative to the parent  

Place this macro inside your robot description package:

`rasbot_description/urdf/sensors/rplidar_macro.xacro`

Content:
```xml
    <?xml version="1.0"?>
    <robot xmlns:xacro="http://ros.org/wiki/xacro">

      <xacro:macro name="rplidar" params="name parent_link mass radius length *origin">
        <joint name="${name}_joint" type="fixed">
          <parent link="${parent_link}"/>
          <child link="${name}_link"/>
          <xacro:insert_block name="origin"/>
        </joint>

        <link name="${name}_link">
          <visual>
            <geometry>
              <mesh filename="package://rasbot_description/meshes/rplidar.dae" scale="1 1 1"/>
            </geometry>
          </visual>

          <collision>
            <origin xyz="0.0 0.0 0.0"/>
            <geometry>
              <mesh filename="package://rasbot_description/meshes/rplidar.dae" scale="1 1 1"/>
            </geometry>
          </collision>

          <xacro:inertial_cylinder
            mass="${mass}"
            r="${radius}"
            height="${length}"/>
        </link>
      </xacro:macro>

    </robot>
```
---

# 2. Instantiating the LiDAR in the P3DX URDF

Open:

`rasbot_description/urdf/p3dx.urdf.xacro`

At the bottom (or inside the sensors section), include the macro:

```xml
    <xacro:include filename="$(find rasbot_description)/urdf/sensors/rplidar_macro.xacro"/>
```

Now instantiate the LiDAR with **final, fixed values**:
```xml
    <xacro:rplidar
        name="rplidar"
        parent_link="base_link"
        mass="0.01"
        radius="0.015"
        length="0.01">

        <origin xyz="0.0 0.0 0.047" rpy="0 0 ${pi}"/>
    </xacro:rplidar>
```

### Why this position?

- `base_link` is the main reference frame of the robot  
- `z = 0.047` places the LiDAR slightly above the top plate  
- `rpy = (0, 0, pi)` rotates the mesh so the front aligns with the robot’s forward direction  

This creates:

- `rplidar_link`  
- `rplidar_joint`  

These frames will be used by Gazebo and SLAM Toolbox.

---

# 3. Adding the Gazebo GPU LiDAR Plugin

Open:

`p3dx_gazebo/urdf/p3dx_gz.urdf.xacro`

Inside the `<gazebo>` section, add:
```xml
    <gazebo reference="rplidar_link">
      <sensor name="sensor_ray_front" type="gpu_lidar">
        <gz_frame_id>rplidar_link</gz_frame_id>

        <always_on>true</always_on>
        <visualize>true</visualize>
        <update_rate>5.0</update_rate>
        <topic>scan</topic>

        <lidar>
          <scan>
            <horizontal>
              <samples>360</samples>
              <resolution>1.000000</resolution>
              <min_angle>0.000000</min_angle>
              <max_angle>6.280000</max_angle>
            </horizontal>
          </scan>

          <range>
            <min>0.120000</min>
            <max>3.5</max>
            <resolution>0.015000</resolution>
          </range>

          <noise>
            <type>gaussian</type>
            <mean>0.0</mean>
            <stddev>0.01</stddev>
          </noise>
        </lidar>
      </sensor>
    </gazebo>
```

### Notes

- `samples = 360` → 1° resolution  
- `max_angle = 2π` → full 360° scan  
- `update_rate = 5 Hz` → realistic for RPLIDAR A2  
- `topic = scan` → will be bridged to ROS 2  

---

# 4. ROS ↔ Gazebo Bridge Configuration

Open:

`p3dx_gazebo/config/bridge_config.yaml`

Add the following entry:
```xml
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

This enables:

- GPU LiDAR → Gazebo → ROS 2  
- PointCloud2 output for visualization and debugging  

---

# 5. Summary

After completing this README, you now have:

- A fully defined RPLIDAR macro  
- A correct instantiation inside the P3DX robot  
- A GPU LiDAR plugin in Gazebo  
- A ROS ↔ Gazebo bridge for LiDAR data  

Your robot now publishes:

- `/scan` (LaserScan)  
- `/scan/points` (PointCloud2)  

# Navigation

- [Back to Home](Home)
- [Next: SLAM Theory](slam_theory)
