# README_INTEGRATION.md

## Integration: World, Robot, EKF, NavSat and Nav2

This document explains how all the pieces fit together and how to **launch the simulation and navigation** using the three packages:

- `rasbot_description`
- `p3dx_gazebo`
- `ras_navigation`


---

## 1. World: Sonoma Raceway (SDF) – `p3dx_gazebo/worlds/sonoma_raceway.sdf`

The world file `sonoma_raceway.sdf`:

- Loads Gazebo Sim systems:
  - Physics, user commands, sensors, NavSat, IMU, scene broadcaster.
- Sets **spherical coordinates**:
  - `latitude_deg`, `longitude_deg`, `elevation`, `world_frame_orientation`.
- Includes the Sonoma Raceway model from Fuel.
- Defines lighting and a ground plane.

The key part for GPS is:

- The `<spherical_coordinates>` block:
  - Ties the simulation world to real Earth coordinates.
  - Allows the NavSat plugin in the robot URDF to compute realistic latitude/longitude.

Conceptually:

- When the robot moves in the simulated track, its position in meters is converted to latitude/longitude using these spherical coordinates.
- The GPS plugin in `rasbot_description` uses this to publish `sensor_msgs/NavSatFix` on `gps/fix`.


---

## 2. Robot Integration in Gazebo – `p3dx_gazebo/urdf/p3dx_gz.urdf.xacro`

The file `p3dx_gz.urdf.xacro`:

- Includes the base P3DX description from `rasbot_description/urdf/p3dx.urdf.xacro`.
- Adds Gazebo-specific tags (e.g., `<gazebo>` blocks) for:
  - Physics properties.
  - Sensors (IMU, GPS, LiDAR) if not already defined.
  - ROS 2 topic names and update rates.

### 2.1 Relationship with `rasbot_description`

- `rasbot_description` defines the **pure robot model** (links, joints, frames, sensors).
- `p3dx_gazebo` wraps that model into a **Gazebo-ready** version:
  - Ensures the robot is spawned in the world.
  - Connects sensors to Gazebo’s simulation engine.
  - Uses `bridge_config.yaml` to bridge topics between Gazebo and ROS 2.

When you launch `p3dx_gz.launch.py`, it:

- Starts Gazebo Sim with `sonoma_raceway.sdf`.
- Spawns the P3DX robot using `p3dx_gz.urdf.xacro`.
- Ensures topics like `/odom`, `/imu/data`, `/gps/fix`, `/scan` are available in ROS 2.


---

## 3. Localization Launch – `ras_navigation/launch/dual_ekf_navsat.launch.py`

This launch file:

- Starts two instances of `robot_localization`:
  - `ekf_filter_node_odom` (local EKF).
  - `ekf_filter_node_map` (global EKF).
- Starts `navsat_transform_node`.
- Loads parameters from `config/dual_ekf_navsat_params.yaml`.

### 3.1 What happens when you run it

1. **Local EKF** subscribes to:
   - `/odom` (from Gazebo).
   - `/imu/data` (from IMU plugin).
   - Produces `/odometry/local` (or similar, depending on remapping).

2. **Global EKF** subscribes to:
   - `/odom` (same odometry).
   - `/imu/data`.
   - `/odometry/gps` (from `navsat_transform_node`).
   - Publishes:
     - `/odometry/global`.
     - TF transform `map -> odom`.

3. **navsat_transform_node** subscribes to:
   - `/gps/fix` (from GPS plugin).
   - `/imu/data`.
   - `/odometry/global`.
   - Publishes:
     - `/gps/filtered`.
     - `/odometry/gps`.

This creates the **dual EKF + NavSat loop** described in the concepts README.


---

## 4. Nav2 Launch – `ras_navigation/launch/nav2_robot.launch.py`

This launch file:

- Starts the full Nav2 stack using `nav2_no_map_params.yaml`.
- Assumes that:
  - The robot is already running in Gazebo (from `p3dx_gazebo`).
  - The localization stack (dual EKF + NavSat) is running.

### 4.1 Components started

- `bt_navigator`
- `controller_server` (MPPI controller)
- `planner_server`
- `smoother_server`
- `behavior_server`
- `waypoint_follower`
- `velocity_smoother`
- `collision_monitor`
- `docking_server`
- Costmap servers (local and global)

Nav2 uses:

- TF tree (`map -> odom -> base_link`) from `robot_localization`.
- Laser scan (`/scan`) from the LiDAR plugin in `rasbot_description`.
- Costmaps configured in `nav2_no_map_params.yaml`.

With this, the robot can:

- Receive goals in the `map` frame.
- Plan paths using the global costmap.
- Follow paths using the MPPI controller and local costmap.
- Avoid obstacles detected by the LiDAR.


---

## 5. Waypoint Navigation – `ras_navigation/launch/gps_waypoint_follower.launch.py`

This launch file:

- Starts a node or behavior tree that:
  - Reads a list of waypoints (often in the `map` frame or GPS coordinates converted to `map`).
  - Sends them to Nav2 as sequential goals.

### 5.1 Typical flow

1. You define a set of waypoints (e.g., around the track).
2. The waypoint follower:
   - Converts them to `geometry_msgs/PoseStamped` in the `map` frame.
   - Calls Nav2’s `NavigateThroughPoses` action.
3. Nav2:
   - Plans and executes a path through all waypoints.
   - Uses the dual EKF + NavSat localization to know where the robot is globally.

This is where the **outdoor navigation** capability becomes visible: the robot can follow a long trajectory in a large environment without a static map.


---

## 6. How to Run Everything (Step-by-Step)

### 6.1 Step 1 – Launch Gazebo with P3DX (`p3dx_gazebo`)

# Terminal 1: start Gazebo with Sonoma Raceway and P3DX
```bash
ros2 launch p3dx_gazebo p3dx_gz.launch.py
```

This:

- Opens Gazebo Sim with `sonoma_raceway.sdf`.
- Spawns the P3DX robot with IMU, GPS and LiDAR.
- Starts publishing `/odom`, `/imu/data`, `/gps/fix`, `/scan`, etc.


### 6.2 Step 2 – Start Localization (`ras_navigation`) (OPTIONAL)

# Terminal 2: start dual EKF + NavSat
```bash
ros2 launch ras_navigation dual_ekf_navsat.launch.py
```

This:

- Starts `ekf_filter_node_odom`, `ekf_filter_node_map` and `navsat_transform_node`.
- Builds the TF tree `map -> odom -> base_link`.
- Publishes `/odometry/global` and `/odometry/gps`.


### 6.3 Step 3 – Start Waypoint Follower

# Terminal 3: start GPS waypoint follower (close the process on terminal 2)
```bash
ros2 launch ras_navigation gps_waypoint_follower.launch.py
```

This:

- Starts `ekf_filter_node_odom`, `ekf_filter_node_map` and `navsat_transform_node`.
- Builds the TF tree `map -> odom -> base_link`.
- Publishes `/odometry/global` and `/odometry/gps`.
- Starts Nav2 with `nav2_no_map_params.yaml`.
- Creates local and global costmaps.
- Exposes actions like `NavigateToPose` and `NavigateThroughPoses`.


---

## 7. Visualizing the System

### 7.1 RViz with `rasbot_description`

You can use `rasbot_description/launch/display.launch.py` to visualize the robot and TF tree in RViz:
```bash
ros2 launch rasbot_description display.launch.py
```
In RViz, you can:

- Set the fixed frame to `map` or `odom`.
- Add:
  - TF display to see `map -> odom -> base_link -> sensor frames`.
  - Laser scan display for `/scan`.
  - Odometry display for `/odometry/global` and `/odometry/local`.
  - Pose display for Nav2 goals and robot pose.

This helps you verify that:

- The dual EKF is working (smooth pose, no jumps).
- GPS corrections are applied (global pose follows the track).
- Nav2 is planning and executing paths correctly.


---

## 8. Summary of Responsibilities

- **`rasbot_description`**  
  - Defines the P3DX robot model, frames and sensor plugins (IMU, GPS, LiDAR).
  - Provides RViz visualization.

- **`p3dx_gazebo`**  
  - Provides worlds with spherical coordinates (e.g., Sonoma Raceway).
  - Spawns the P3DX robot in Gazebo Sim.
  - Bridges simulation topics to ROS 2.

- **`ras_navigation`**  
  - Configures and launches dual EKF + NavSat localization.
  - Configures and launches Nav2 for outdoor navigation without a static map.
  - Provides waypoint following and other navigation behaviors.

Together, these three packages implement a **complete outdoor navigation stack** for the P3DX robot, from simulation world and robot model, through sensor fusion and global localization, to high-level waypoint navigation using Nav2.

# Navigation

- [Back to Home](Home)
- [Before: Nav Sat Config](nav_sat_config)