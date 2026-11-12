🏠 [Home](Home) › **7 · Outdoor Navigation**

# Outdoor Navigation: GPS, Kalman Filters and Nav2 without a map

This document introduces the **core concepts** behind the outdoor navigation stack used with the P3DX robot, implemented across three ROS 2 packages:

- **`rasbot_description`**: robot model (URDF/Xacro), meshes and visualization.
- **`p3dx_gazebo`**: Gazebo Sim integration, world files, robot spawning.
- **`ras_navigation`**: localization (dual EKF + NavSat) and Nav2-based outdoor navigation.

Conceptually, we will cover:

- Outdoor navigation and why it is different from indoor navigation.
- Satellite-based navigation (GPS / GNSS) and how it is used in robotics.
- Coordinate frames and transformations (`map`, `odom`, `base_link`, sensor frames).
- The Kalman Filter, Extended Kalman Filter (EKF) and the `robot_localization` package.
- The dual EKF pattern (local and global filters) used in `ras_navigation`.
- How Nav2 uses these concepts to navigate without a static map in large outdoor worlds.

This is meant as a **first exposure** to these ideas, so it is intentionally detailed and explanatory.

The complete system you will run at the end of the module:

```mermaid
flowchart LR
    subgraph GZ["Gazebo — Sonoma Raceway"]
      OP["OdometryPublisher"]; IMU["IMU sensor"]; GPS["NavSat sensor"]; L["GPU LiDAR"]
    end
    OP -- "/odom" --> EL["EKF local<br/>(odom frame)"]
    IMU -- "/imu/data" --> EL
    OP -- "/odom" --> EG["EKF global<br/>(map frame)"]
    IMU -- "/imu/data" --> EG
    GPS -- "/gps/fix" --> NT["navsat_transform"]
    IMU -- "/imu/data" --> NT
    EG -- "/odometry/global" --> NT
    NT -- "/odometry/gps" --> EG
    EG -- "TF map → odom" --> N2["Nav2<br/>(rolling costmaps, MPPI)"]
    L -- "/scan" --> N2
    WP["GPS waypoints<br/>(lat, lon)"] --> N2
    N2 -- "/cmd_vel" --> GZ
```


---

## 0. Package Overview and File Tree

Before diving into theory, it is important to understand **where** each concept is implemented in the codebase.

### 0.1 Package tree

```txt
rasbot_description/
 ├── launch/
 │    └── display.launch.py
 ├── meshes/
 │    └── p3dx/...
 ├── urdf/
 │    ├── p3dx_base.urdf.xacro
 │    ├── p3dx_caster.urdf.xacro
 │    ├── p3dx_materials.urdf.xacro
 │    ├── p3dx_sonars.urdf.xacro
 │    ├── p3dx_wheels.urdf.xacro
 │    └── p3dx.urdf.xacro
 ├── package.xml
 └── setup.py
``` 

```txt
p3dx_gazebo/
 ├── config/
 │    └── bridge_config.yaml
 ├── launch/
 │    └── p3dx_gz.launch.py
 ├── model/
 │    └── turtlebot3_world/...
 ├── urdf/
 │    ├── p3dx_gz.urdf.xacro
 │    └── robot_material_support.xacro
 ├── worlds/
 │    ├── empty.sdf
 │    ├── sonoma_raceway.sdf
 │    └── turtlebot3_world.sdf
 ├── CMakeLists.txt
 └── package.xml
```

```txt
ras_navigation/
 ├── config/
 │    ├── dual_ekf_navsat_params.yaml
 │    ├── nav2_no_map_params.yaml
 │    ├── nav2.yaml
 │    └── slam.yaml
 ├── launch/
 │    ├── dual_ekf_navsat.launch.py
 │    ├── gps_waypoint_follower.launch.py
 │    ├── nav2_robot.launch.py
 │    └── slam.launch.py
 ├── CMakeLists.txt
 └── package.xml
```

### 0.2 Conceptual role of each package

- **`rasbot_description`**
  - Defines the **P3DX robot model** using Xacro/URDF.
  - Defines the **sensor frames** (`imu_link`, `gps_link`, `rplidar_link`) as links + fixed joints.
  - Provides a `display.launch.py` to visualize the robot in RViz.

- **`p3dx_gazebo`**
  - Integrates the P3DX into **Gazebo Sim**.
  - Contains the **IMU and GPS (NavSat) sensors** attached to those frames (`p3dx_gz.urdf.xacro`).
  - Provides **worlds** (e.g., `sonoma_raceway.sdf`) with **spherical coordinates** for GPS.
  - Bridges topics between Gazebo and ROS 2 (via `bridge_config.yaml`).

- **`ras_navigation`**  
  - Implements the **dual EKF + NavSat** localization pipeline using `robot_localization`.
  - Configures **Nav2** for outdoor navigation **without a static map**.
  - Provides launch files to start localization, Nav2, and waypoint following.

The rest of this README explains the **theory** behind what these packages implement.


---

## 1. Outdoor Navigation

### 1.1 Indoor vs Outdoor Navigation

Most introductory navigation examples (e.g., TurtleBot in a small room) assume:

- A **pre-built 2D occupancy grid map** of the environment.
- A relatively small, bounded area.
- Localization using **AMCL** (Adaptive Monte Carlo Localization) on that map.

In contrast, **outdoor navigation** often has:

- **No pre-built static map** (roads, tracks, open fields).
- Very large environments (hundreds of meters or kilometers).
- Dynamic conditions (changing lighting, weather, moving obstacles).
- The need to relate the robot’s position to **global coordinates** (latitude, longitude).

Because of this, outdoor navigation typically relies on:

- **Global positioning** (GPS / GNSS).
- Local sensors (odometry, IMU, LiDAR) for short-term accuracy and obstacle avoidance.
- A navigation stack that can operate **without a static map**, using rolling costmaps and global frames tied to GPS.

In this project:

- The **world** (e.g., `sonoma_raceway.sdf` in `p3dx_gazebo/worlds`) is configured with **spherical coordinates** so that GPS makes sense.
- The **robot** has `imu_link` and `gps_link` frames (URDF in `rasbot_description`) and IMU/NavSat sensors on them (`p3dx_gazebo/urdf/p3dx_gz.urdf.xacro`).
- The **navigation stack** (in `ras_navigation`) fuses all of this into a global pose and uses Nav2 to move the robot.


### 1.2 Global vs Local Frames

In ROS-based navigation, several coordinate frames are commonly used:

- **`map`**: A global, world-fixed frame.  
  - For indoor navigation, it is tied to the static map.  
  - For outdoor navigation, it is tied to **Earth coordinates** via GPS.
  - In this project, `map` is the frame where **Nav2** plans paths and where the **global EKF** expresses the robot pose.

- **`odom`**: A local, continuous frame.  
  - Origin is arbitrary but fixed at startup.  
  - Represents the robot’s pose integrated from odometry (wheel encoders, IMU).  
  - It is **locally accurate** but drifts over time.
  - In this project, the **local EKF** runs in `odom` and provides smooth local motion.

- **`base_link`**: The robot’s body frame.  
  - Attached to the robot’s chassis.  
  - All sensors and actuators are defined relative to this frame.
  - Defined in `rasbot_description/urdf/p3dx.urdf.xacro`.

- **Sensor frames** (e.g., `gps_link`, `imu_link`, `rplidar_link`):  
  - Represent the physical location and orientation of each sensor on the robot.
  - Defined in the URDF/Xacro files in `rasbot_description/urdf`.

The navigation stack uses:

- `map` for **global planning** and global pose.
- `odom` for **local control** and short-term motion.
- `base_link` as the robot’s reference frame.
- TF transforms between all these frames to interpret sensor data and commands consistently.

The **dual EKF** in `ras_navigation/config/dual_ekf_navsat_params.yaml` is responsible for maintaining the relationship between `map`, `odom` and `base_link`.


---

## 2. Satellite Navigation (GPS / GNSS)

### 2.1 What is GPS in Robotics?

**GPS** (or more generally GNSS) provides:

- **Latitude**, **longitude**, and **altitude** of the robot.
- Measurements in a global Earth-fixed coordinate system (e.g., WGS84).

In simulation:

- The world (e.g., `sonoma_raceway.sdf` in `p3dx_gazebo/worlds`) is configured with **spherical coordinates** (latitude, longitude, elevation).
- A **NavSat sensor** attached to `gps_link` (in `p3dx_gz.urdf.xacro`) simulates a GPS receiver; through the bridge it becomes `sensor_msgs/NavSatFix` on `/gps/fix`.

In real robots:

- A physical GPS receiver provides similar data, often with noise and limited accuracy.

### 2.2 Limitations of GPS

GPS has several limitations:

- **Noise**: Position estimates can vary by meters.
- **Latency**: Updates are relatively slow (e.g., 1–10 Hz).
- **No orientation**: GPS does not directly provide yaw (heading).
- **Multipath and occlusion**: Buildings, trees, and other obstacles can degrade signal quality.

Because of this, GPS is rarely used alone. Instead, it is **fused** with:

- Odometry (wheel encoders, visual odometry, etc.).
- IMU (angular velocity, linear acceleration).
- Possibly other sensors.

The fusion is typically done with a **Kalman filter** (in ROS, via `robot_localization`), configured in `ras_navigation/config/dual_ekf_navsat_params.yaml`.


### 2.3 From GPS to Local Cartesian Frames

Nav2 and `robot_localization` do not work directly in latitude/longitude. They need:

- A **Cartesian frame** (e.g., `map`) where positions are in meters.
- A transform from GPS coordinates to this frame.

This is handled by `navsat_transform_node` (configured in `dual_ekf_navsat_params.yaml`):

- It subscribes to:
  - `gps/fix` (latitude, longitude, altitude) from the GPS sensor.
  - `imu/data` (orientation, angular velocity, linear acceleration) from the IMU plugin.
  - An odometry topic (e.g., `odometry/global`) from the global EKF.
- It uses the robot’s orientation and an initial datum to convert GPS coordinates into a local Cartesian frame.
- It publishes:
  - `gps/filtered` (filtered NavSatFix).
  - `odometry/gps` (an `nav_msgs/Odometry` message in the `map` frame).

This `odometry/gps` is then fused by the **global EKF** to anchor the robot’s pose to the Earth.


---

## 3. Kalman Filter and Extended Kalman Filter (EKF)

### 3.1 Basic Kalman Filter Idea

A **Kalman Filter** is a recursive estimator for linear systems with Gaussian noise. It maintains:

- A **state vector** $x$ (e.g., position, velocity, orientation).
- A **covariance matrix** $P$ representing uncertainty.

At each time step, it performs two phases:

1. **Prediction (Time Update)**  
   - Uses a motion model to predict the next state:

$$
x_{k|k-1} = F x_{k-1|k-1} + B u_k
$$

   - Updates the covariance:

$$
P_{k|k-1} = F P_{k-1|k-1} F^T + Q
$$

   - Here:
     - $F$ is the state transition matrix.
     - $B$ is the control input matrix.
     - $u_k$ is the control input (e.g., commanded velocities).
     - $Q$ is the process noise covariance.

2. **Correction (Measurement Update)**  
   - Incorporates sensor measurements $z_k$:
     - Innovation:

$$
y_k = z_k - H x_{k|k-1}
$$

     - Innovation covariance:

$$
S_k = H P_{k|k-1} H^T + R
$$

     - Kalman gain:

$$
K_k = P_{k|k-1} H^T S_k^{-1}
$$

     - Updated state:

$$
x_{k|k} = x_{k|k-1} + K_k y_k
$$

     - Updated covariance:

$$
P_{k|k} = (I - K_k H) P_{k|k-1}
$$

   - Here:
     - $H$ is the measurement matrix.
     - $R$ is the measurement noise covariance.

Intuitively:

- The **prediction** uses the robot’s motion model (e.g., integrate velocities).
- The **update** uses sensor measurements to correct the prediction.
- The Kalman gain decides how much to trust the prediction vs the measurement.

In this project, the **motion model** is implicitly defined by the robot’s kinematics and the process noise in `dual_ekf_navsat_params.yaml`, while the **measurements** come from odometry, IMU and GPS topics.


### 3.2 Extended Kalman Filter (EKF)

Robots are nonlinear systems (e.g., orientation, trigonometric motion models). The **Extended Kalman Filter**:

- Linearizes the nonlinear system around the current estimate.
- Uses Jacobians of the motion and measurement models instead of constant matrices.

`robot_localization` implements an EKF that:

- Handles 3D pose and velocity.
- Can fuse multiple sensor sources (odom, IMU, GPS, etc.).
- Allows configuration of which variables each sensor affects via the `*_config` arrays in `dual_ekf_navsat_params.yaml`.


### 3.3 State Vector in robot_localization

The typical state vector in `robot_localization` is:

- Position: $x, y, z$
- Orientation: roll, pitch, yaw
- Linear velocity: $v_x, v_y, v_z$
- Angular velocity: $\omega_x, \omega_y, \omega_z$
- Linear acceleration: $a_x, a_y, a_z$

In 2D mode (`two_d_mode: true`), the filter:

- Constrains motion to a plane (e.g., z = 0, roll = 0, pitch = 0).
- Focuses on $x, y, yaw$ and their velocities.

This is exactly how the filters in `dual_ekf_navsat_params.yaml` are configured: they run in 2D, which is appropriate for a ground robot like the P3DX.


### 3.4 Why Fuse Multiple Sensors?

Each sensor has strengths and weaknesses:

- **Odometry**:
  - Good short-term relative motion.
  - Drifts over time (no absolute reference).

- **IMU**:
  - Good for angular velocity and short-term orientation.
  - Integrating accelerations can drift quickly.

- **GPS**:
  - Provides absolute position in global coordinates.
  - No orientation, noisy, low rate.

By fusing them:

- Odometry and IMU provide smooth, high-rate local motion.
- GPS provides global corrections to limit drift.
- The EKF combines them into a single, consistent estimate.

In this project:

- Odometry comes from Gazebo (via `p3dx_gazebo` and the robot’s wheel joints).
- IMU and GPS come from the sensors defined in `p3dx_gazebo/urdf/p3dx_gz.urdf.xacro`.
- The fusion is configured in `ras_navigation/config/dual_ekf_navsat_params.yaml`.


---

## 4. Dual EKF Pattern (Local and Global Filters)

### 4.1 Local EKF (odom frame)

The **local EKF**:

- Runs in the `odom` frame.
- Fuses:
  - Odometry (`odom`).
  - IMU (`imu/data`).
- Produces:
  - `odometry/local` (filtered odometry in `odom` frame).
- Typically does **not publish TF** (or publishes only `odom -> base_link` if configured).

This filter is:

- Smooth and continuous.
- Free from large jumps (no GPS corrections).
- Ideal for local control and short-term motion.

In `dual_ekf_navsat_params.yaml`, this is the `ekf_filter_node_odom` section.


### 4.2 Global EKF (map frame)

The **global EKF**:

- Runs in the `map` frame.
- Fuses:
  - Odometry (`odom`).
  - GPS-based odometry (`odometry/gps`).
  - IMU (`imu/data`).
- Produces:
  - `odometry/global` (filtered odometry in `map` frame).
- Typically **publishes TF** from `map` to `odom`.

This filter:

- Anchors the robot to global coordinates.
- Corrects long-term drift using GPS.
- Provides the global pose used by Nav2 for planning.

In `dual_ekf_navsat_params.yaml`, this is the `ekf_filter_node_map` section.


### 4.3 navsat_transform_node

`navsat_transform_node` is the bridge between GPS and the global EKF:

- Inputs:
  - `gps/fix` (raw GPS).
  - `imu/data` (orientation).
  - `odometry/global` (global EKF output).
- Outputs:
  - `gps/filtered` (filtered NavSatFix).
  - `odometry/gps` (odometry in `map` frame derived from GPS).

The global EKF then fuses `odometry/gps` with other sources.

This creates a loop:

1. Global EKF produces `odometry/global`.
2. `navsat_transform_node` uses `odometry/global` + `gps/fix` + `imu/data` to produce `odometry/gps`.
3. Global EKF fuses `odometry/gps` to refine `odometry/global`.

This loop is stable when configured correctly and allows the robot to maintain a consistent global pose.


---

## 5. Nav2 Without a Static Map

### 5.1 Why No Static Map?

In large outdoor environments:

- A static 2D occupancy grid is often not available or practical.
- The environment may be too large or dynamic.

Instead, Nav2 can:

- Use **rolling costmaps**:
  - Local costmap in `odom` frame for nearby obstacles.
  - Global costmap in `map` frame that moves with the robot.
- Use LiDAR (or other sensors) to populate obstacle layers on the fly.
- Use GPS-based global pose for planning between waypoints.

### 5.2 Role of Nav2 in This Setup

Nav2 uses:

- `map` frame as the global planning frame.
- `odom` frame as the local control frame.
- `base_link` as the robot base frame.
- Costmaps built from LiDAR (`/scan`) to avoid obstacles.
- The global EKF’s `map -> odom` transform to know where the robot is globally.

The result is:

- The robot can navigate between GPS-based waypoints in a large outdoor environment.
- It avoids obstacles using local sensing.
- It maintains a globally consistent pose via GPS and EKF.

All of this is configured in `ras_navigation/config/nav2_no_map_params.yaml` and launched via `gps_waypoint_follower.launch.py` (see [Integration](nav_sat_integration)).

### 5.3 From GPS coordinates to a Nav2 goal

How does a waypoint given as *(latitude, longitude)* become a goal Nav2 understands?

```mermaid
sequenceDiagram
    participant U as Your script
    participant W as waypoint_follower
    participant N as navsat_transform
    participant B as bt_navigator
    U->>W: FollowGPSWaypoints [(lat, lon), ...]
    W->>N: service /fromLL (lat, lon)
    N-->>W: (x, y) in the map frame
    W->>B: NavigateToPose (x, y) — one per waypoint
    B-->>W: succeeded
    W-->>U: result
```

`navsat_transform` knows the **datum** (the lat/lon of the map origin, fixed at start‑up) and converts in both directions (`/fromLL`, `/toLL` services).

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 Nav2 Activity](nav_activity) | [7 · Outdoor Navigation](nav_sat_concepts) | [Configuration](nav_sat_config) |
