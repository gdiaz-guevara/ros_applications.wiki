🏠 [Home](Home) › [7 · Outdoor Navigation](nav_sat_concepts) › **Integration & Run**

# Outdoor Navigation — Integration and Run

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

Copy it from the course repository:

```bash
cp ~/ros_applications/p3dx_gazebo/worlds/sonoma_raceway.sdf ~/ras_ws/src/p3dx_gazebo/worlds/
```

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

- Starts Gazebo Sim with `sonoma_raceway.sdf` (argument `world_name:=sonoma_raceway.sdf`).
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

Create it as `ras_navigation/launch/dual_ekf_navsat.launch.py`:

```python
# Copyright 2018 Open Source Robotics Foundation, Inc.
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

from launch import LaunchDescription
from ament_index_python.packages import get_package_share_directory
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
import launch_ros.actions
import os
import launch.actions


def generate_launch_description():
    ras_navigation_pkg = get_package_share_directory(
        "ras_navigation")
    rl_params_file = os.path.join(
        ras_navigation_pkg, "config", "dual_ekf_navsat_params.yaml")

    return LaunchDescription(
        [
            launch.actions.DeclareLaunchArgument(
                "output_final_position", default_value="false"
            ),
            launch.actions.DeclareLaunchArgument(
                "output_location", default_value="~/dual_ekf_navsat_example_debug.txt"
            ),
            launch_ros.actions.Node(
                package="robot_localization",
                executable="ekf_node",
                name="ekf_filter_node_odom",
                output="screen",
                parameters=[rl_params_file, {"use_sim_time": True}],
                remappings=[("odometry/filtered", "odometry/local")],
            ),
            launch_ros.actions.Node(
                package="robot_localization",
                executable="ekf_node",
                name="ekf_filter_node_map",
                output="screen",
                parameters=[rl_params_file, {"use_sim_time": True}],
                remappings=[("odometry/filtered", "odometry/global")],
            ),
            launch_ros.actions.Node(
                package="robot_localization",
                executable="navsat_transform_node",
                name="navsat_transform",
                output="screen",
                parameters=[rl_params_file, {"use_sim_time": True}],
                remappings=[
                    ("imu/data", "imu/data"),
                    ("gps/fix", "gps/fix"),
                    ("gps/filtered", "gps/filtered"),
                    ("odometry/gps", "odometry/gps"),
                    ("odometry/filtered", "odometry/global"),
                ],
            ),
        ]
    )
```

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

## 4. Nav2 without a map + localization — `ras_navigation/launch/gps_waypoint_follower.launch.py`

This launch file starts **both** the dual EKF (it includes `dual_ekf_navsat.launch.py`) and **Nav2** (`nav2_bringup/navigation_launch.py`, which has no map server and no AMCL) with `nav2_no_map_params.yaml`:

```python
import os

from ament_index_python.packages import get_package_share_directory

from launch import LaunchDescription
from launch.substitutions import LaunchConfiguration
from launch.actions import IncludeLaunchDescription, DeclareLaunchArgument
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.conditions import IfCondition
from nav2_common.launch import RewrittenYaml


def generate_launch_description():
    # Get the launch directory
    bringup_dir = get_package_share_directory('nav2_bringup')
    ras_navigation_pkg = get_package_share_directory(
        "ras_navigation")
    launch_dir = os.path.join(ras_navigation_pkg, 'launch')
    params_dir = os.path.join(ras_navigation_pkg, "config")
    nav2_params = os.path.join(params_dir, "nav2_no_map_params.yaml")
    configured_params = RewrittenYaml(
        source_file=nav2_params, root_key="", param_rewrites="", convert_types=True
    )

    # use_rviz = LaunchConfiguration('use_rviz')
    # use_mapviz = LaunchConfiguration('use_mapviz')

    # declare_use_rviz_cmd = DeclareLaunchArgument(
    #     'use_rviz',
    #     default_value='False',
    #     description='Whether to start RVIZ')

    # declare_use_mapviz_cmd = DeclareLaunchArgument(
    #     'use_mapviz',
    #     default_value='False',
    #     description='Whether to start mapviz')


    robot_localization_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(launch_dir, 'dual_ekf_navsat.launch.py'))
    )

    navigation2_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(bringup_dir, "launch", "navigation_launch.py")
        ),
        launch_arguments={
            "use_sim_time": "True",
            "params_file": configured_params,
            "autostart": "True",
        }.items(),
    )

    # rviz_cmd = IncludeLaunchDescription(
    #     PythonLaunchDescriptionSource(
    #         os.path.join(bringup_dir, "launch", 'rviz_launch.py')),
    #     condition=IfCondition(use_rviz)
    # )

    # mapviz_cmd = IncludeLaunchDescription(
    #     PythonLaunchDescriptionSource(
    #         os.path.join(launch_dir, 'mapviz.launch.py')),
    #     condition=IfCondition(use_mapviz)
    # )

    # Create the launch description and populate
    ld = LaunchDescription()

    # robot localization launch
    ld.add_action(robot_localization_cmd)

    # navigation2 launch
    ld.add_action(navigation2_cmd)

    # viz launch
    # ld.add_action(declare_use_rviz_cmd)
    # ld.add_action(rviz_cmd)
    # ld.add_action(declare_use_mapviz_cmd)
    # ld.add_action(mapviz_cmd)

    return ld
```

Nav2 uses:

- the TF tree `map → odom → base_link` from `robot_localization`
- the laser scan `/scan` for the rolling costmaps
- the MPPI controller configured in `nav2_no_map_params.yaml`

### 4.1 Components started

| From `dual_ekf_navsat.launch.py` | From `navigation_launch.py` |
|---|---|
| `ekf_filter_node_odom`, `ekf_filter_node_map`, `navsat_transform` | `controller_server` (MPPI), `planner_server`, `smoother_server`, `behavior_server`, `bt_navigator`, `waypoint_follower`, `velocity_smoother`, `collision_monitor`, `docking_server`, rolling costmaps |

Remember to add the new files to `ras_navigation` and rebuild:

```text
ras_navigation/
├── config/dual_ekf_navsat_params.yaml
├── config/nav2_no_map_params.yaml
├── launch/dual_ekf_navsat.launch.py
└── launch/gps_waypoint_follower.launch.py
```

---

## 5. How to run everything (step by step)

### 5.1 Step 1 — Gazebo with the P3DX in Sonoma Raceway

**Terminal 1:**

```bash
ros2 launch p3dx_gazebo p3dx_gz.launch.py world_name:=sonoma_raceway.sdf
```

> ⚠️ The first launch downloads the *Sonoma Raceway* model from Fuel (~100 MB): Gazebo may look frozen for a few minutes. Pre‑download it with
> `gz fuel download -u "https://fuel.gazebosim.org/1.0/OpenRobotics/models/Sonoma Raceway"`.
> The world is heavy: a real‑time factor of 50–100 % is normal.

✅ **Checkpoint**

```bash
ros2 topic hz /imu/data      # ~200 Hz (less if RTF < 100 %)
ros2 topic hz /gps/fix       # ~1 Hz
ros2 topic echo /gps/fix --once | grep -E "latitude|longitude"   # ≈ 38.1614, -122.4546
```

### 5.2 Step 2 — Localization + Nav2

**Terminal 2:**

```bash
ros2 launch ras_navigation gps_waypoint_follower.launch.py
```

Wait for `[lifecycle_manager_navigation]: Managed nodes are active`.

✅ **Checkpoint**

```bash
ros2 topic echo /odometry/gps --once --field pose.pose.position   # GPS converted to meters
ros2 run tf2_ros tf2_echo map base_link                           # full chain works
ros2 service list | grep -i LL                                    # /fromLL /toLL
```

> 💡 To study only the filters (without Nav2) run `ros2 launch ras_navigation dual_ekf_navsat.launch.py` **instead** of step 2.

### 5.3 Step 3 — Visualize

```bash
rviz2 -d ~/ras_ws/install/ras_navigation/share/ras_navigation/rviz/nav2.rviz --ros-args -p use_sim_time:=true
```

- Fixed Frame `map` (or `odom` to compare)
- Add **Odometry** displays for `/odometry/global` (red) and `/odometry/local` (green)
- The **Map** display stays empty (no static map) — the rolling **global/local costmaps** show the obstacles around the robot

> ⚠️ Do **not** launch `rasbot_description display.launch.py` here: it would start a second `robot_state_publisher` + `joint_state_publisher` that conflict with the simulation. Plain `rviz2` is enough.

### 5.4 Step 4 — Send GPS waypoints 🛰️

Now the interesting part: give Nav2 goals as **latitude/longitude**. Save the following script as `gps_waypoints.py` (e.g., in `ras_navigation/scripts/`) and run it **while steps 1–2 are running**:

```bash
python3 gps_waypoints.py
```

```python
"""Send a list of GPS (latitude, longitude) waypoints to Nav2."""
import math

import rclpy
from geographic_msgs.msg import GeoPose
from nav2_simple_commander.robot_navigator import BasicNavigator, TaskResult
from sensor_msgs.msg import NavSatFix


def offset(lat, lon, east_m, north_m):
    """Return the (lat, lon) located east_m / north_m meters away from (lat, lon)."""
    dlat = north_m / 111_320.0
    dlon = east_m / (111_320.0 * math.cos(math.radians(lat)))
    return lat + dlat, lon + dlon


def make_geopose(lat, lon):
    g = GeoPose()
    g.position.latitude = lat
    g.position.longitude = lon
    g.orientation.w = 1.0
    return g


def main():
    rclpy.init()
    nav = BasicNavigator()

    # 1. Read the current GPS fix to build waypoints around the robot
    fix = {'msg': None}
    nav.create_subscription(NavSatFix, 'gps/fix',
                            lambda m: fix.__setitem__('msg', m), 10)
    while fix['msg'] is None:
        rclpy.spin_once(nav, timeout_sec=0.5)
    lat0, lon0 = fix['msg'].latitude, fix['msg'].longitude
    nav.get_logger().info(f'Start position: lat={lat0:.7f} lon={lon0:.7f}')

    # 2. Waypoints: 6 m east, then 6 m east + 4 m north
    waypoints = [make_geopose(*offset(lat0, lon0, 6.0, 0.0)),
                 make_geopose(*offset(lat0, lon0, 6.0, 4.0))]

    # 3. Nav2 must be active (localizer = robot_localization, not AMCL)
    nav.waitUntilNav2Active(localizer='robot_localization')
    nav.followGpsWaypoints(waypoints)

    while not nav.isTaskComplete():
        feedback = nav.getFeedback()
        if feedback:
            nav.get_logger().info(
                f'Waypoint {feedback.current_waypoint + 1}/{len(waypoints)}',
                throttle_duration_sec=2.0)

    result = nav.getResult()
    print('RESULT:', 'SUCCEEDED' if result == TaskResult.SUCCEEDED else result)
    nav.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

How it works:

1. Reads the current `/gps/fix` and computes two waypoints **6 m east** and **6 m east + 4 m north** of the robot (1° of latitude ≈ 111 320 m).
2. `followGpsWaypoints()` sends them to the `follow_gps_waypoints` action of the waypoint follower, which converts each (lat, lon) to the `map` frame using `navsat_transform`'s `/fromLL` service and navigates to it.

✅ **Checkpoint** — in our test the robot drove to both waypoints and the script printed `RESULT: SUCCEEDED`; `/odometry/global` ended at ≈ (5.97, 3.76) m, i.e. within the goal tolerance of (6, 4).

> 💡 Real coordinates: open the track in Google Maps, right‑click a point → copy *lat, lon*, and use `make_geopose(lat, lon)` directly instead of `offset(...)`. The world origin of Sonoma Raceway is **lat 38.161479, lon −122.454630**. Keep the waypoints on the asphalt and within ~50 m (the size of the rolling global costmap).

---

## 6. Troubleshooting

| Symptom | Fix |
|---------|-----|
| `/gps/fix` missing | World lacks `gz-sim-navsat-system` or `<spherical_coordinates>`; or the bridge entry is missing |
| `/odometry/gps` missing | `navsat_transform` needs `/gps/fix`, `/imu/data` **and** `/odometry/global` |
| Robot drives in the wrong direction to a waypoint | Heading error: check that the IMU is bridged and `use_odometry_yaw`/`yaw_offset` are correct |
| `followGpsWaypoints` waits forever | Nav2 not active, or the `follow_gps_waypoints` action is missing (`ros2 action list`) |
| Very slow simulation | Sonoma is heavy; close other programs, lower the LiDAR rate |

---

## 7. Summary of Responsibilities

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

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Configuration](nav_sat_config) | [7 · Outdoor Navigation](nav_sat_concepts) | [📝 Outdoor Activity](nav_sat_activity) |
