🏠 [Home](Home) › **5 · SLAM**

# Integrating an RPLIDAR into the P3DX (URDF + Gazebo + Bridge)

SLAM needs a range sensor. In this page you mount a **2D LiDAR (RPLIDAR A2)** on the P3DX in three layers:

```mermaid
flowchart LR
    A["1 · URDF<br/>rplidar_link + fixed joint<br/>(rasbot_description)"] --> B["2 · Gazebo<br/>gpu_lidar sensor on rplidar_link<br/>(p3dx_gazebo)"]
    B --> C["3 · Bridge<br/>/scan → ROS 2<br/>(bridge_config.yaml)"]
    C --> D["RViz2 / SLAM Toolbox"]
```

> 💡 Same pattern for any sensor: **URDF** gives it a frame, **Gazebo** simulates the measurement, the **bridge** brings it to ROS 2.

---

# 1. The RPLIDAR Xacro macro (URDF)

The mesh `rplidar.dae` is in the course repository; you already copied it with the other P3DX meshes (`rasbot_description/meshes/p3dx/rplidar.dae`). If not:

```bash
cp ~/ros_applications/rasbot_description/meshes/p3dx/rplidar.dae \
   ~/ras_ws/src/rasbot_description/meshes/p3dx/
```

Create `rasbot_description/urdf/rplidar_macro.urdf.xacro`:

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

  <!-- Inertia of a solid cylinder (axis along z) -->
  <xacro:macro name="inertial_cylinder" params="mass r height">
    <inertial>
      <mass value="${mass}"/>
      <inertia ixx="${(1/12)*mass*(3*r*r + height*height)}" ixy="0.0" ixz="0.0"
               iyy="${(1/12)*mass*(3*r*r + height*height)}" iyz="0.0"
               izz="${(1/2)*mass*r*r}"/>
    </inertial>
  </xacro:macro>

  <!-- RPLIDAR: a fixed joint + a link with mesh, collision and inertia -->
  <xacro:macro name="rplidar" params="name parent_link mass radius length *origin">
    <joint name="${name}_joint" type="fixed">
      <parent link="${parent_link}"/>
      <child link="${name}_link"/>
      <xacro:insert_block name="origin"/>
    </joint>

    <link name="${name}_link">
      <visual>
        <geometry>
          <mesh filename="package://rasbot_description/meshes/p3dx/rplidar.dae" scale="1 1 1"/>
        </geometry>
      </visual>

      <collision>
        <origin xyz="0 0 0"/>
        <geometry>
          <cylinder radius="${radius}" length="${length}"/>
        </geometry>
      </collision>

      <xacro:inertial_cylinder mass="${mass}" r="${radius}" height="${length}"/>
    </link>
  </xacro:macro>

</robot>
```

| Parameter | Meaning |
|-----------|---------|
| `name` | Prefix → creates `<name>_link` and `<name>_joint` |
| `parent_link` | Where the LiDAR is mounted |
| `mass`, `radius`, `length` | Used for collision and inertia |
| `*origin` | A **block parameter**: the `<origin>` you write inside the macro call is inserted with `xacro:insert_block` |

> ⚠️ The `<?xml ...?>` declaration must be the **very first characters** of the file (no spaces or blank lines before it), otherwise xacro fails with *"XML or text declaration not at start of entity"*.

---

# 2. Mount it on the P3DX

Edit `rasbot_description/urdf/p3dx.urdf.xacro`: add the include with the others and instantiate the LiDAR at the end:

```xml
  <xacro:include filename="$(find rasbot_description)/urdf/rplidar_macro.urdf.xacro"/>
```

```xml
  <xacro:rplidar
      name="rplidar"
      parent_link="top_plate"
      mass="0.17"
      radius="0.038"
      length="0.04">
    <origin xyz="0.15 0.0 0.047" rpy="0 0 ${pi}"/>
  </xacro:rplidar>
```

### Why this position?

- `parent_link = top_plate` → the LiDAR sits **on top** of the robot, above the chassis, so nothing of the robot blocks the beams
- `x = 0.15` → towards the front of the plate
- `z = 0.047` → height of the mesh base above the plate
- `yaw = π` → the RPLIDAR mesh is modeled looking backwards; rotating it makes its front face the robot's front. The **scan** is expressed in `rplidar_link`, so TF takes care of this rotation automatically

✅ **Checkpoint**

```bash
colcon build --symlink-install --packages-select rasbot_description
ros2 launch rasbot_description display.launch.py
ros2 run tf2_ros tf2_echo base_link rplidar_link     # ≈ [0.105, 0, 0.281]
```

The LiDAR appears on top of the robot.

---

# 3. Simulate it in Gazebo

Open `p3dx_gazebo/urdf/p3dx_gz.urdf.xacro` and add, **before** the colors include:

```xml
  <!-- GPU LiDAR attached to rplidar_link -->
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
```

| Parameter | Value | Why |
|-----------|-------|-----|
| `gz_frame_id` | `rplidar_link` | The `frame_id` written in the scan messages — must exist in TF |
| `samples` | 360 | 1° resolution |
| `min/max_angle` | −π … π | Full 360° scan |
| `update_rate` | 10 Hz | Typical of an RPLIDAR A2 |
| `range` | 0.20–12 m | RPLIDAR A2 datasheet |
| `noise` | σ = 1 cm | Realistic range noise (inside `<lidar>`, see [Noise](sensors_noise_in_gazebo_sim)) |

> ⚠️ A `gpu_lidar` only publishes if the **world** declares the `gz-sim-sensors-system` (our `empty.sdf` does). See [Sensors § 2](sensors_in_gazebo_sim).

---

# 4. Bridge the scan to ROS 2

Append to `p3dx_gazebo/config/bridge_config.yaml`:

```yaml
- ros_topic_name: "scan"
  gz_topic_name: "scan"
  ros_type_name: "sensor_msgs/msg/LaserScan"
  gz_type_name: "gz.msgs.LaserScan"
  direction: GZ_TO_ROS

- ros_topic_name: "scan/points"
  gz_topic_name: "scan/points"
  ros_type_name: "sensor_msgs/msg/PointCloud2"
  gz_type_name: "gz.msgs.PointCloudPacked"
  direction: GZ_TO_ROS
```

---

# 5. Test

```bash
cd ~/ras_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch p3dx_gazebo p3dx_gz.launch.py
```

✅ **Checkpoint**

```bash
ros2 topic hz /scan          # average rate: ~10
ros2 topic echo /scan --once --field header.frame_id    # rplidar_link
```

In RViz2 (`rviz2 --ros-args -p use_sim_time:=true`): Fixed Frame `odom`, add **LaserScan** → topic `/scan` (if nothing appears, set *Topic → Reliability Policy* to **Best Effort**), and **PointCloud2** → `/scan/points`. Insert a box in Gazebo (toolbar, top left) next to the robot: it appears in the scan.

> 💡 In an empty world every beam returns `inf` (nothing to hit) and RViz shows nothing. That is correct! Add obstacles or use the `turtlebot3_world` of the next pages.

---

# 6. Summary

Your robot now publishes:

| Topic | Type | Frame |
|-------|------|-------|
| `/scan` | `sensor_msgs/LaserScan` | `rplidar_link` |
| `/scan/points` | `sensor_msgs/PointCloud2` | `rplidar_link` |

and the TF chain `odom → base_link → top_plate → rplidar_link` connects the scan to the robot. Everything SLAM needs.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 Bridge Activity](gz-activity) | [5 · SLAM](include_lidar_robot) | [SLAM Theory](slam_theory) |
