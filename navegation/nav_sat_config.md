🏠 [Home](Home) › [7 · Outdoor Navigation](nav_sat_concepts) › **Configuration**

# Outdoor Navigation — Configuration Files (EKF, NavSat, Nav2, Sensors)

This document explains the **configuration files** used in the outdoor navigation stack:

- `rasbot_description` + `p3dx_gazebo`:
  - the `imu_link` / `gps_link` frames (URDF) and the IMU and NavSat sensors (Gazebo).
- `ras_navigation/config/dual_ekf_navsat_params.yaml`:
  - `robot_localization` dual EKF + NavSat configuration.
- `ras_navigation/config/nav2_no_map_params.yaml`:
  - Nav2 configuration for GPS-based navigation without a static map.

For each file, we will:

- Show the configuration (or representative snippets).
- Explain what each major parameter block does.
- Connect it back to the concepts from the first README.


---

## 1. Robot Frames and Sensors

The **P3DX robot model** is defined in `rasbot_description/urdf`:

- `p3dx_base.urdf.xacro`: base chassis, main links and joints.
- `p3dx_wheels.urdf.xacro`: wheel joints and drive configuration.
- `p3dx_sonars.urdf.xacro`: sonar sensors (if used).
- `p3dx_materials.urdf.xacro`: visual materials.
- `p3dx_caster.urdf.xacro`: caster wheels.
- `p3dx.urdf.xacro`: top-level file that includes all the above and adds the sensor frames (LiDAR, IMU, GPS).

### 1.1 Sensor frames (URDF — `rasbot_description/urdf/p3dx.urdf.xacro`)

Add two empty links (they only need a frame) at the end of the main file:

```xml
  <link name="gps_link"/>
  <joint name="gps_joint" type="fixed">
    <origin xyz="-0.05 0 0.05" rpy="0 0 0"/>
    <parent link="base_link"/>
    <child link="gps_link"/>
  </joint>

  <link name="imu_link"/>
  <joint name="imu_joint" type="fixed">
    <origin xyz="0.0 0 0.068" rpy="0 0 0"/>
    <parent link="base_link"/>
    <child link="imu_link"/>
  </joint>
```

### 1.2 IMU sensor (Gazebo — `p3dx_gazebo/urdf/p3dx_gz.urdf.xacro`)

```xml
  <gazebo reference="imu_link">
    <sensor name="p3dx_imu" type="imu">
      <always_on>true</always_on>
      <update_rate>200</update_rate>
      <topic>imu/data</topic>
      <gz_frame_id>imu_link</gz_frame_id>
      <imu>
        <angular_velocity>
          <x><noise type="gaussian"><mean>0.0</mean><stddev>2e-4</stddev></noise></x>
          <y><noise type="gaussian"><mean>0.0</mean><stddev>2e-4</stddev></noise></y>
          <z><noise type="gaussian"><mean>0.0</mean><stddev>2e-4</stddev></noise></z>
        </angular_velocity>
        <linear_acceleration>
          <x><noise type="gaussian"><mean>0.0</mean><stddev>1.7e-2</stddev></noise></x>
          <y><noise type="gaussian"><mean>0.0</mean><stddev>1.7e-2</stddev></noise></y>
          <z><noise type="gaussian"><mean>0.0</mean><stddev>1.7e-2</stddev></noise></z>
        </linear_acceleration>
      </imu>
    </sensor>
  </gazebo>
```

**What this does:**

- **`imu_link`** is a physical frame on the robot, defined relative to `base_link`.
- The **fixed joint** ensures the IMU moves rigidly with the robot.
- The **Gazebo IMU sensor** publishes:
  - Orientation (as a quaternion).
  - Angular velocity.
  - Linear acceleration.
- The topic name (`imu/data`) matches what `robot_localization` expects in `dual_ekf_navsat_params.yaml`.
- The world must declare the `gz-sim-imu-system` (Sonoma Raceway does).

This IMU data is then fused by both the local and global EKF filters.


### 1.3 GPS sensor (Gazebo — `p3dx_gazebo/urdf/p3dx_gz.urdf.xacro`)

```xml
  <gazebo reference="gps_link">
    <sensor name="navsat" type="navsat">
      <always_on>true</always_on>
      <update_rate>1</update_rate>
      <topic>gps/fix</topic>
      <gz_frame_id>gps_link</gz_frame_id>
      <navsat>
        <position_sensing>
          <horizontal>
            <!-- Units are DEGREES, not meters (sdformat issue #1572) -->
            <noise type="gaussian"><mean>0.0</mean><stddev>0.0</stddev></noise>
          </horizontal>
          <vertical>
            <noise type="gaussian"><mean>0.0</mean><stddev>0.0</stddev></noise>
          </vertical>
        </position_sensing>
      </navsat>
    </sensor>
  </gazebo>
```

### 1.4 Bridge entries (`p3dx_gazebo/config/bridge_config.yaml`)

```yaml
- ros_topic_name: "imu/data"
  gz_topic_name: "imu/data"
  ros_type_name: "sensor_msgs/msg/Imu"
  gz_type_name: "gz.msgs.IMU"
  direction: GZ_TO_ROS

- ros_topic_name: "gps/fix"
  gz_topic_name: "gps/fix"
  ros_type_name: "sensor_msgs/msg/NavSatFix"
  gz_type_name: "gz.msgs.NavSat"
  direction: GZ_TO_ROS
```

Use the **OdometryPublisher** setup of [Better Odometry](odom_plugin) for `/odom` and `/tf`.

**What this does:**

- **`gps_link`** is a frame on the robot where the GPS antenna is located.
- The **NavSat sensor** (type `navsat`, updated by the world's `gz-sim-navsat-system`) uses the world’s **spherical coordinates** (from `sonoma_raceway.sdf`) to compute:
  - Latitude, longitude, altitude.
- It publishes `sensor_msgs/NavSatFix` on `gps/fix`.
- This topic is consumed by `navsat_transform_node` in `ras_navigation`.

Together, the IMU and GPS sensors provide the raw data that the EKF and Nav2 need.

> 💡 The GPS publishes at only **1 Hz** — like many real receivers. The EKF fills the gaps with odometry and IMU at 30 Hz.


---

## 2. dual_ekf_navsat_params.yaml (`ras_navigation/config`)

This file configures:

- `ekf_filter_node_odom` (local EKF).
- `ekf_filter_node_map` (global EKF).
- `navsat_transform` (GPS to odometry conversion).

### 2.1 Full File — `ras_navigation/config/dual_ekf_navsat_params.yaml`
```yaml
ekf_filter_node_odom:
  ros__parameters:
    frequency: 30.0
    two_d_mode: true
    print_diagnostics: true
    debug: false
    publish_tf: false

    map_frame: map
    odom_frame: odom
    base_link_frame: base_link
    world_frame: odom

    odom0: odom
    odom0_config: [false, false, false,
                  false, false, false,
                  true,  true,  true,
                  false, false, true,
                  false, false, false]
    odom0_queue_size: 10
    odom0_differential: false
    odom0_relative: false

    imu0: imu/data
    imu0_config: [false, false, false,
                  false,  false,  true,
                  false, false, false,
                  false,  false,  false,
                  false,  false,  false]
    imu0_differential: false
    imu0_relative: false
    imu0_queue_size: 10
    imu0_remove_gravitational_acceleration: true

    use_control: false

    process_noise_covariance: [1e-3, 0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    1e-3,  0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    1e-3,  0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.3,   0.0,    0.0,     0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.3,   0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.01,  0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.5,    0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.5,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.1,   0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.3,   0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.3,   0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.3,   0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.3,   0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.3,   0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.3]

ekf_filter_node_map:
  ros__parameters:
    frequency: 30.0
    two_d_mode: true
    print_diagnostics: true
    debug: false
    publish_tf: true

    map_frame: map
    odom_frame: odom
    base_link_frame: base_link
    world_frame: map

    odom0: odom
    odom0_config: [false, false, false,
                  false, false, false,
                  true,  true,  true,
                  false, false, true,
                  false, false, false]
    odom0_queue_size: 10
    odom0_differential: false
    odom0_relative: false

    odom1: odometry/gps
    odom1_config: [true,  true,  false,
                  false, false, false,
                  false, false, false,
                  false, false, false,
                  false, false, false]
    odom1_queue_size: 10
    odom1_differential: false
    odom1_relative: false

    imu0: imu/data
    imu0_config: [false, false, false,
                  false,  false,  true,
                  false, false, false,
                  false,  false,  false,
                  false,  false,  false]
    imu0_differential: false
    imu0_relative: false
    imu0_queue_size: 10
    imu0_remove_gravitational_acceleration: true

    use_control: false

    process_noise_covariance: [1.0,   0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    1.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    1e-3,   0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.3,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.3,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.01,   0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.5,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.5,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.1,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.3,    0.0,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.3,    0.0,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.3,    0.0,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.3,    0.0,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.3,    0.0,
                              0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.3]

navsat_transform:
  ros__parameters:
    frequency: 30.0
    delay: 3.0
    magnetic_declination_radians: 0.0
    yaw_offset: 0.0
    zero_altitude: true
    broadcast_cartesian_transform: true
    publish_filtered_gps: true
    use_odometry_yaw: true
    wait_for_datum: false
```


### 2.2 ekf_filter_node_odom (Local EKF)

Key parameters:

- `frequency: 30.0`  
  - The filter runs at 30 Hz.

- `two_d_mode: true`  
  - Constrains motion to a plane (z, roll, pitch are effectively ignored).

- `publish_tf: false`  
  - This filter does not publish TF transforms.  
  - It only publishes `odometry/local` (via remapping in the launch file).

- Frames:
  - `map_frame: map`
  - `odom_frame: odom`
  - `base_link_frame: base_link`
  - `world_frame: odom`  
  - `world_frame` is the frame in which the filter’s state is expressed. For the local filter, this is `odom`.

#### 2.2.1 Odometry input (odom0)

- `odom0: odom`  
  - The filter subscribes to the `odom` topic (from Gazebo’s OdometryPublisher in `p3dx_gazebo`).

- `odom0_config` is a 15-element boolean array indicating which state variables this sensor affects. The order is:

  1. x  
  2. y  
  3. z  
  4. roll  
  5. pitch  
  6. yaw  
  7. vx  
  8. vy  
  9. vz  
  10. vroll  
  11. vpitch  
  12. vyaw  
  13. ax  
  14. ay  
  15. az  

  For `odom0_config`:

  - `[false, false, false,  false, false, false,  true, true, true,  false, false, true,  false, false, false]`

  This means:

  - Odometry does **not** directly measure position or orientation (x, y, z, roll, pitch, yaw all false).
  - It **does** measure linear velocities `vx`, `vy`, `vz` (true, true, true).
  - It **does** measure yaw rate `vyaw` (true).
  - It does **not** measure accelerations.

  In practice, this configuration treats odometry as a source of velocities and yaw rate, which the filter integrates to estimate pose.

- `odom0_differential: false`  
  - The measurements are absolute in their respective variables (not differences).

- `odom0_relative: false`  
  - Not using relative mode.

#### 2.2.2 IMU input (imu0)

- `imu0: imu/data`  
  - The filter subscribes to IMU data from the IMU plugin in `rasbot_description`.

- `imu0_config`:

  - `[false, false, false,  false, false, true,  false, false, false,  false, false, false,  false, false, false]`

  This means:

  - IMU does **not** directly measure position or roll/pitch.
  - It **does** measure yaw (orientation around z).
  - It does not contribute velocities or accelerations in this configuration (only yaw).

- `imu0_remove_gravitational_acceleration: true`  
  - The filter removes gravity from the IMU’s linear acceleration, which is important when using acceleration data.  
  - Even if accelerations are not used here, this is a good default.

#### 2.2.3 Process noise covariance

- `process_noise_covariance` is a 15x15 matrix flattened into a list.
- It encodes how much the filter expects the state to change due to unmodeled dynamics.
- Larger values mean the filter trusts the model less and the measurements more.
- Here:
  - Position and orientation have moderate noise (e.g., 0.3).
  - Velocities and accelerations have different noise levels.
- Tuning this matrix affects how quickly the filter adapts to changes and how smooth the output is.


### 2.3 ekf_filter_node_map (Global EKF)

This filter is similar but:

- `publish_tf: true`  
  - It publishes the `map -> odom` transform.

- `world_frame: map`  
  - The state is expressed in the `map` frame.

#### 2.3.1 Odometry input (odom0)

Same as local filter:

- `odom0: odom`
- `odom0_config` identical to the local filter.
- This provides velocities and yaw rate to the global filter.

#### 2.3.2 GPS-based odometry input (odom1)

- `odom1: odometry/gps`  
  - This is the odometry produced by `navsat_transform_node`.

- `odom1_config: [true, true, false,  false, false, false,  false, false, false,  false, false, false,  false, false, false]`

  This means:

  - GPS-based odometry provides **x** and **y** position in the `map` frame.
  - It does not provide z, orientation, velocities, or accelerations.

- `odom1_differential: false`  
  - GPS odometry is treated as absolute position.

This is the key: the global EKF uses GPS to correct its x, y position in the `map` frame.

#### 2.3.3 IMU input (imu0)

Same as local filter:

- `imu0: imu/data`
- `imu0_config` uses yaw from the IMU.
- This helps the global filter maintain a consistent orientation.

#### 2.3.4 Process noise covariance

- Similar structure to the local filter but with different values.
- Position noise is larger (1.0) to allow GPS corrections to have more influence.
- Other entries are tuned for stability and responsiveness.


### 2.4 navsat_transform

The `navsat_transform` block configures `navsat_transform_node`:

- `frequency: 30.0`  
  - Node runs at 30 Hz.

- `delay: 3.0`  
  - Accounts for delays between GPS, IMU, and odometry.

- `magnetic_declination_radians: 0.0`  
  - Magnetic declination (difference between magnetic north and true north).  
  - Set to 0.0 here; in real deployments, this should be set appropriately.

- `yaw_offset: 0.0`  
  - Offset between IMU yaw and robot’s forward direction.

- `zero_altitude: true`  
  - Forces altitude to zero, effectively flattening the environment.

- `broadcast_cartesian_transform: true`  
  - Broadcasts a transform from the GPS frame to the local Cartesian frame.

- `publish_filtered_gps: true`  
  - Publishes `gps/filtered`.

- `use_odometry_yaw: true`  
  - Uses yaw from odometry instead of IMU for some operations.

- `wait_for_datum: false`  
  - Does not wait for a specific datum; uses the first valid GPS fix as reference.

Together, these parameters control how GPS data is converted into `odometry/gps` and how it is aligned with the robot’s frames.


---

## 3. nav2_no_map_params.yaml (`ras_navigation/config`)

This file configures Nav2 for:

- No AMCL (global localization from EKF).
- No static map layer.
- Rolling costmaps.
- MPPI controller.
- Waypoint follower, collision monitor, docking, etc.

### 3.1 Key parts of `nav2_no_map_params.yaml`

The complete file is long (~400 lines, it includes the MPPI controller). Download it from the course repository:

```bash
cd ~/ras_ws/src/ras_navigation/config
wget https://raw.githubusercontent.com/gdiaz-guevara/ros_applications/main/ras_navigation/config/nav2_no_map_params.yaml
```

(or copy it from your clone: `cp ~/ros_applications/ras_navigation/config/nav2_no_map_params.yaml .`). These are the parts that matter for outdoor navigation:
```yaml
bt_navigator:
  ros__parameters:
    global_frame: map
    robot_base_frame: base_link
    odom_topic: /odom
    bt_loop_duration: 10
    default_server_timeout: 20
    wait_for_service_timeout: 1000
    navigators: ["navigate_to_pose", "navigate_through_poses"]
    navigate_to_pose:
      plugin: "nav2_bt_navigator::NavigateToPoseNavigator"
    navigate_through_poses:
      plugin: "nav2_bt_navigator::NavigateThroughPosesNavigator"
    error_code_name_prefixes:
      - compute_path
      - follow_path

controller_server:
  ros__parameters:
    controller_frequency: 20.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    failure_tolerance: 0.3
    progress_checker_plugins: ["progress_checker"]
    goal_checker_plugins: ["general_goal_checker"]
    controller_plugins: ["FollowPath"]
    FollowPath:
      plugin: "nav2_mppi_controller::MPPIController"
      motion_model: "DiffDrive"
      # ... time_steps, model_dt, batch_size, vx_max, wz_max, critics (see the full file)

local_costmap:
  local_costmap:
    ros__parameters:
      update_frequency: 5.0
      publish_frequency: 2.0
      global_frame: odom
      robot_base_frame: base_link
      rolling_window: true
      width: 3
      height: 3
      resolution: 0.05
      robot_radius: 0.22
      plugins: ["voxel_layer", "inflation_layer"]
      # voxel_layer and inflation_layer configs...

global_costmap:
  global_costmap:
    ros__parameters:
      update_frequency: 1.0
      publish_frequency: 1.0
      global_frame: map
      robot_base_frame: base_link
      robot_radius: 0.22
      resolution: 0.1
      rolling_window: True
      width: 50
      height: 50
      track_unknown_space: true
      plugins: ["obstacle_layer", "inflation_layer"]
      # obstacle_layer and inflation_layer configs...

# Other sections: map_saver, planner_server, smoother_server, behavior_server,
# waypoint_follower, velocity_smoother, collision_monitor, docking_server, loopback_simulator
```


### 3.2 bt_navigator

- `global_frame: map`  
  - Nav2’s behavior trees operate in the `map` frame, which is provided by the global EKF.

- `robot_base_frame: base_link`  
  - The robot’s base frame, defined in `rasbot_description`.

- `odom_topic: /odom`  
  - Topic used for odometry in some behaviors (e.g., progress checking).

- `navigators`:  
  - `navigate_to_pose` and `navigate_through_poses` are enabled.

This section configures the high-level behavior tree navigator that orchestrates planning, control, and recovery behaviors.


### 3.3 controller_server (MPPI controller)

- `controller_frequency: 20.0`  
  - Controller runs at 20 Hz.

- `controller_plugins: ["FollowPath"]`  
  - Uses the MPPI controller plugin.

- `FollowPath` block (in the full file):
  - `plugin: "nav2_mppi_controller::MPPIController"`
  - Parameters like `time_steps`, `model_dt`, `batch_size`, `vx_max`, `wz_max`, etc.
  - These control the sampling-based model predictive controller that generates velocity commands.

This controller uses the robot’s kinematic model (`motion_model: "DiffDrive"`) and cost functions (critics) to follow the planned path while avoiding obstacles.


### 3.4 local_costmap

- `global_frame: odom`  
  - Local costmap is in the `odom` frame (local, drift-minimized).

- `rolling_window: true`  
  - The costmap moves with the robot.

- `width: 3`, `height: 3`, `resolution: 0.05`  
  - 3x3 meters around the robot, 5 cm resolution.

- `plugins: ["voxel_layer", "inflation_layer"]`  
  - `voxel_layer`:
    - Uses LiDAR (`scan` topic) to detect obstacles in 3D.
  - `inflation_layer`:
    - Inflates obstacles to create safety margins.

This costmap is used by the local controller to avoid nearby obstacles.


### 3.5 global_costmap

- `global_frame: map`  
  - Global costmap is in the `map` frame (global, GPS-anchored).

- `rolling_window: True`  
  - The costmap moves with the robot, covering a 50x50 meter area.

- `plugins: ["obstacle_layer", "inflation_layer"]`  
  - `obstacle_layer`:
    - Uses LiDAR (`scan` topic) to mark obstacles.
    - `inf_is_valid: true` to handle infinite range readings outdoors.
  - `inflation_layer`:
    - Inflates obstacles for safe planning.

This costmap is used by the global planner to compute paths between waypoints in a large environment.


### 3.6 Other Components

- `planner_server`:
  - Uses `nav2_navfn_planner::NavfnPlanner` for global path planning.

- `smoother_server`:
  - Smooths paths using `nav2_smoother::SimpleSmoother`.

- `behavior_server`:
  - Provides behaviors like spin, backup, drive_on_heading, wait, assisted_teleop.

- `waypoint_follower`:
  - Executes sequences of waypoints with optional wait times.

- `velocity_smoother`:
  - Smooths velocity commands to avoid abrupt changes.

- `collision_monitor`:
  - Monitors potential collisions using the local costmap footprint and LiDAR.

- `docking_server`:
  - Provides docking behaviors (not strictly required for GPS navigation but included).

- `loopback_simulator`:
  - Simulates sensor data in some setups (here configured but not central to GPS navigation).

All these components together form the full Nav2 stack for outdoor navigation.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Concepts: GPS & EKF](nav_sat_concepts) | [7 · Outdoor Navigation](nav_sat_concepts) | [Integration & Run](nav_sat_integration) |
