🏠 [Home](Home) › [5 · SLAM](include_lidar_robot) › **SLAM Implementation**

# SLAM Implementation — the `ras_navigation` package

This page creates the package that will hold **all** navigation configuration of the P3DX (SLAM now, Nav2 and GPS later), configures **SLAM Toolbox**, and walks you through building and saving your first map.

```mermaid
flowchart LR
    G["Gazebo<br/>turtlebot3_world"] -- "/scan, /odom, /tf, /clock" --> ST["SLAM Toolbox<br/>(async)"]
    T["teleop_twist_keyboard"] -- "/cmd_vel" --> G
    ST -- "/map + TF map→odom" --> RV["RViz2"]
    ST -- "/map" --> MS["map_saver_cli"] --> F["my_map.pgm + my_map.yaml"]
```

---

# 1. Create the package

```bash
cd ~/ras_ws/src
ros2 pkg create ras_navigation --build-type ament_cmake
cd ras_navigation
rm -rf include src
mkdir -p config launch maps rviz
touch maps/.gitkeep
```

```text
ras_navigation/
├── CMakeLists.txt
├── package.xml
├── config/slam.yaml
├── launch/slam.launch.py
├── maps/          ← your saved maps
└── rviz/slam.rviz
```

## CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.8)
project(ras_navigation)

find_package(ament_cmake REQUIRED)

install(
  DIRECTORY launch config maps rviz
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
```

## package.xml

Add before `<export>`:

```xml
<exec_depend>slam_toolbox</exec_depend>
<exec_depend>nav2_common</exec_depend>
<exec_depend>nav2_bringup</exec_depend>
<exec_depend>nav2_map_server</exec_depend>
<exec_depend>robot_localization</exec_depend>
<exec_depend>rviz2</exec_depend>
```

---

# 2. The mapping world: `turtlebot3_world`

An empty world produces an empty map. We use the classic **TurtleBot3 world** (hexagonal arena with pillars). Copy the model and the world from the course repository into `p3dx_gazebo`:

```bash
cp -r ~/ros_applications/p3dx_gazebo/models/turtlebot3_world ~/ras_ws/src/p3dx_gazebo/models/
cp ~/ros_applications/p3dx_gazebo/worlds/turtlebot3_world.sdf ~/ras_ws/src/p3dx_gazebo/worlds/
```

The world includes the arena with `<uri>model://turtlebot3_world</uri>`; our launch file already adds `p3dx_gazebo/models` to `GZ_SIM_RESOURCE_PATH`, so Gazebo finds it.

![P3DX in the turtlebot3_world](images/slam/turtlebot3_world_gazebo.png)

---

# 3. SLAM Toolbox configuration — `config/slam.yaml`

```yaml
slam_toolbox:
  ros__parameters:

    # Plugin params
    solver_plugin: solver_plugins::CeresSolver
    ceres_linear_solver: SPARSE_NORMAL_CHOLESKY
    ceres_preconditioner: SCHUR_JACOBI
    ceres_trust_strategy: LEVENBERG_MARQUARDT
    ceres_dogleg_type: TRADITIONAL_DOGLEG
    ceres_loss_function: None

    # ROS Parameters
    odom_frame: odom
    map_frame: map
    map_name: /map
    base_frame: base_link
    scan_topic: /scan
    use_map_saver: true
    mode: mapping

    debug_logging: true
    throttle_scans: 2
    transform_publish_period: 0.1
    map_update_interval: 1.0
    resolution: 0.05
    max_laser_range: 7.0
    minimum_time_interval: 0.5
    transform_timeout: 0.5
    tf_buffer_duration: 60.0
    stack_size_to_use: 40000000
    enable_interactive_mode: true

    # General Parameters
    use_scan_matching: true
    use_scan_barycenter: false
    minimum_travel_distance: 0.2
    minimum_travel_heading: 0.2
    scan_buffer_size: 5
    scan_buffer_maximum_scan_distance: 12.0
    link_match_minimum_response_fine: 0.1
    link_scan_maximum_distance: 1.5
    loop_search_maximum_distance: 3.0
    do_loop_closing: false
    loop_match_minimum_chain_size: 10
    loop_match_maximum_variance_coarse: 3.0
    loop_match_minimum_response_coarse: 0.35
    loop_match_minimum_response_fine: 0.45

    # Correlation Parameters - Correlation Parameters
    correlation_search_space_dimension: 0.5
    correlation_search_space_resolution: 0.01
    correlation_search_space_smear_deviation: 0.1

    # Correlation Parameters - Loop Closure Parameters
    loop_search_space_dimension: 8.0
    loop_search_space_resolution: 0.05
    loop_search_space_smear_deviation: 0.03

    # Scan Matcher Parameters
    distance_variance_penalty: 0.5
    angle_variance_penalty: 1.0

    fine_search_angle_offset: 0.00349
    coarse_search_angle_offset: 0.349
    coarse_angle_resolution: 0.0349
    minimum_angle_penalty: 0.9
    minimum_distance_penalty: 0.5
    use_response_expansion: true
```

> ⚠️ The top‑level key `slam_toolbox:` must match the **node name**. SLAM Toolbox's launch files start a node called `slam_toolbox`.

---

# 6. Solver Plugin (Ceres)

SLAM Toolbox uses **Ceres Solver** to optimize the pose graph during loop closures.

- **solver_plugin**: selects the backend optimizer  
- **ceres_linear_solver**: method used to solve linear systems  
- **ceres_preconditioner**: improves convergence speed  
- **ceres_trust_strategy**: strategy for nonlinear optimization  
- **ceres_dogleg_type**: alternative optimization step method  
- **ceres_loss_function**: robust loss to reduce outlier influence  

These parameters control the *mathematical engine* that corrects the robot’s trajectory when loop closures occur.

---

# 7. ROS Frames & Topics

- **odom_frame**: frame where odometry is accumulated  
- **map_frame**: global frame corrected by SLAM  
- **base_frame**: robot’s physical reference frame  
- **scan_topic**: LiDAR topic  
- **mode**: `"mapping"` enables real-time SLAM  

These define how SLAM Toolbox integrates into the TF tree and ROS topics.

---

# 8. General Behavior

- **debug_logging**: enables verbose debugging  
- **throttle_scans**: process every N scans  
- **transform_publish_period**: how often SLAM publishes map→odom  
- **map_update_interval**: how often the map is updated  
- **resolution**: map resolution in meters per cell  
- **max_laser_range**: max usable LiDAR range  
- **minimum_time_interval**: minimum time between processed scans  
- **transform_timeout**: TF lookup timeout  
- **tf_buffer_duration**: TF buffer length  
- **stack_size_to_use**: required for large map serialization  
- **enable_interactive_mode**: allows manual loop closure tools  

These parameters control the *frequency*, *resolution*, and *robustness* of the SLAM process.

---

# 9. Scan Matching Parameters

These control how the front-end aligns consecutive scans.

- **use_scan_matching**: enables scan-to-scan matching  
- **use_scan_barycenter**: improves stability in feature-poor areas  
- **minimum_travel_distance**: minimum movement before processing  
- **minimum_travel_heading**: minimum rotation before processing  
- **scan_buffer_size**: number of scans stored for matching  
- **scan_buffer_maximum_scan_distance**: max distance between scans  
- **link_match_minimum_response_fine**: quality threshold  
- **link_scan_maximum_distance**: max distance for scan linking  

These parameters affect how well the robot tracks its motion between scans.

---

# 10. Loop Closure Parameters

Loop closure detects when the robot revisits a known place.

- **do_loop_closing**: enables loop closure (it is `false` in this file to keep the first maps simple — set it to `true` once mapping works and compare!)  
- **loop_search_maximum_distance**: search radius for candidates  
- **loop_match_minimum_chain_size**: minimum number of scans to match  
- **loop_match_maximum_variance_coarse**: coarse match threshold  
- **loop_match_minimum_response_coarse**: coarse correlation threshold  
- **loop_match_minimum_response_fine**: fine correlation threshold  

These parameters determine how aggressively SLAM Toolbox attempts to close loops.

---

# 11. Correlative Scan Matching

Used for both scan matching and loop closure.

### Front-End Correlation
- **correlation_search_space_dimension**: search window size  
- **correlation_search_space_resolution**: grid resolution  
- **correlation_search_space_smear_deviation**: smoothing factor  

### Loop Closure Correlation
- **loop_search_space_dimension**: search window for loop closure  
- **loop_search_space_resolution**: resolution of loop closure grid  
- **loop_search_space_smear_deviation**: smoothing factor  

These parameters define the *search space* used to align scans.

---

# 12. Scan Matcher Penalties

These parameters penalize unlikely transformations.

- **distance_variance_penalty**: penalizes large translations  
- **angle_variance_penalty**: penalizes large rotations  
- **fine_search_angle_offset**: fine angular search window  
- **coarse_search_angle_offset**: coarse angular search window  
- **coarse_angle_resolution**: resolution of coarse search  
- **minimum_angle_penalty**: minimum rotation penalty  
- **minimum_distance_penalty**: minimum translation penalty  
- **use_response_expansion**: improves matching robustness  

These parameters help SLAM Toolbox avoid incorrect scan alignments.

---

# 13. SLAM launch file — `launch/slam.launch.py`

This launch file wraps the official SLAM Toolbox launch files and adds two features: **synchronous / asynchronous** mode (`sync:=true|false`) and **namespaces** (for multi‑robot setups, used later).

```python
from ament_index_python.packages import get_package_share_directory

from launch import LaunchDescription
from launch.actions import (
    DeclareLaunchArgument,
    GroupAction,
    IncludeLaunchDescription,
    OpaqueFunction
)
from launch.conditions import IfCondition, UnlessCondition
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.actions import PushRosNamespace, SetRemap

from nav2_common.launch import RewrittenYaml

pkg_ras_navigation = get_package_share_directory('ras_navigation')
pkg_slam_toolbox = get_package_share_directory('slam_toolbox')

ARGUMENTS = [
    DeclareLaunchArgument('use_sim_time', default_value='true',
                          choices=['true', 'false'],
                          description='Use sim time'),
    DeclareLaunchArgument('sync', default_value='false',
                          choices=['true', 'false'],
                          description='Use synchronous SLAM'),
    DeclareLaunchArgument('namespace', default_value='',
                          description='Robot namespace'),
    DeclareLaunchArgument('autostart', default_value='true',
                          choices=['true', 'false'],
                          description='Automatically startup the slamtoolbox. Ignored when use_lifecycle_manager is true.'),  # noqa: E501
    DeclareLaunchArgument('use_lifecycle_manager', default_value='false',
                          choices=['true', 'false'],
                          description='Enable bond connection during node activation'),
    DeclareLaunchArgument('params',
                          default_value=PathJoinSubstitution([pkg_ras_navigation, 'config', 'slam.yaml']),  # noqa: E501
                          description='Path to the SLAM Toolbox configuration file')
]


def launch_setup(context, *args, **kwargs):
    namespace = LaunchConfiguration('namespace')
    sync = LaunchConfiguration('sync')
    use_sim_time = LaunchConfiguration('use_sim_time')
    autostart = LaunchConfiguration('autostart')
    use_lifecycle_manager = LaunchConfiguration('use_lifecycle_manager')
    slam_params = LaunchConfiguration('params')

    namespace_str = namespace.perform(context)
    if (namespace_str and not namespace_str.startswith('/')):
        namespace_str = '/' + namespace_str

    launch_slam_sync = PathJoinSubstitution(
        [pkg_slam_toolbox, 'launch', 'online_sync_launch.py'])

    launch_slam_async = PathJoinSubstitution(
        [pkg_slam_toolbox, 'launch', 'online_async_launch.py'])

    rewritten_slam_params = RewrittenYaml(
        source_file=slam_params,
        root_key=namespace_str,
        param_rewrites={
            'map_name': namespace_str + '/map',
            'scan_topic': namespace_str + '/scan',
        },
        convert_types=True,
    )

    slam = GroupAction([
        PushRosNamespace(namespace),

        SetRemap('/tf', namespace_str + '/tf'),
        SetRemap('/tf_static', namespace_str + '/tf_static'),

        IncludeLaunchDescription(
            PythonLaunchDescriptionSource(launch_slam_sync),
            launch_arguments=[
                ('use_sim_time', use_sim_time),
                ('autostart', autostart),
                ('use_lifecycle_manager', use_lifecycle_manager),
                ('slam_params_file', rewritten_slam_params)
            ],
            condition=IfCondition(sync)
        ),

        IncludeLaunchDescription(
            PythonLaunchDescriptionSource(launch_slam_async),
            launch_arguments=[
                ('use_sim_time', use_sim_time),
                ('autostart', autostart),
                ('use_lifecycle_manager', use_lifecycle_manager),
                ('slam_params_file', rewritten_slam_params)
            ],
            condition=UnlessCondition(sync)
        )
    ])

    return [slam]


def generate_launch_description():
    ld = LaunchDescription(ARGUMENTS)
    ld.add_action(OpaqueFunction(function=launch_setup))
    return ld
```

| Argument | Default | Meaning |
|----------|---------|---------|
| `use_sim_time` | `true` | Use Gazebo's clock |
| `sync` | `false` | `false` = async (processes the latest scan, never falls behind — recommended); `true` = sync (processes every scan, can lag) |
| `params` | `config/slam.yaml` | Parameter file |
| `namespace` | `''` | Robot namespace |

`RewrittenYaml` (from `nav2_common`) rewrites the YAML on the fly to add the namespace to `map_name` and `scan_topic`.

---

# 14. RViz configuration — `rviz/slam.rviz`

Save this file so you don't have to configure RViz by hand every time (Map, RobotModel, LaserScan, TF; top‑down view):

<details>
<summary><b>📄 slam.rviz (click to expand)</b></summary>

```yaml
Panels:
  - Class: rviz_common/Displays
    Name: Displays
  - Class: rviz_common/Tool Properties
    Name: Tool Properties
Visualization Manager:
  Class: ""
  Displays:
    - Class: rviz_default_plugins/Grid
      Enabled: true
      Name: Grid
      Reference Frame: <Fixed Frame>
    - Class: rviz_default_plugins/Map
      Enabled: true
      Name: Map
      Alpha: 0.8
      Color Scheme: map
      Topic:
        Depth: 1
        Durability Policy: Transient Local
        Reliability Policy: Reliable
        Value: /map
    - Class: rviz_default_plugins/RobotModel
      Enabled: true
      Name: RobotModel
      Description Source: Topic
      Description Topic:
        Depth: 1
        Durability Policy: Transient Local
        Reliability Policy: Reliable
        Value: /robot_description
    - Class: rviz_default_plugins/LaserScan
      Enabled: true
      Name: LaserScan
      Color Transformer: FlatColor
      Color: 255; 0; 0
      Size (m): 0.05
      Style: Flat Squares
      Topic:
        Depth: 5
        Durability Policy: Volatile
        Reliability Policy: Best Effort
        Value: /scan
    - Class: rviz_default_plugins/TF
      Enabled: true
      Name: TF
      Marker Scale: 0.4
      Show Names: false
  Enabled: true
  Global Options:
    Background Color: 48; 48; 48
    Fixed Frame: map
    Frame Rate: 30
  Name: root
  Tools:
    - Class: rviz_default_plugins/Interact
    - Class: rviz_default_plugins/MoveCamera
    - Class: rviz_default_plugins/Select
    - Class: rviz_default_plugins/SetInitialPose
      Topic:
        Value: /initialpose
    - Class: rviz_default_plugins/SetGoal
      Topic:
        Value: /goal_pose
  Value: true
  Views:
    Current:
      Class: rviz_default_plugins/TopDownOrtho
      Name: Current View
      Scale: 80
      X: 0
      Y: 0
    Saved: ~
Window Geometry:
  Height: 800
  Width: 1200
```

</details>

---

# 15. Build

```bash
cd ~/ras_ws
colcon build --symlink-install
source install/setup.bash
```

---

# 16. 🗺️ Build your first map (step by step)

**Terminal 1 — simulation** (robot spawned inside the arena):

```bash
ros2 launch p3dx_gazebo p3dx_gz.launch.py world_name:=turtlebot3_world.sdf initial_pose_x:=-2.0 initial_pose_y:=-0.5
```

**Terminal 2 — SLAM**:

```bash
ros2 launch ras_navigation slam.launch.py
```

**Terminal 3 — RViz**:

```bash
rviz2 -d ~/ras_ws/install/ras_navigation/share/ras_navigation/rviz/slam.rviz --ros-args -p use_sim_time:=true
```

**Terminal 4 — drive** (keep this terminal focused; use low speed: press `z` a few times):

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

✅ **Checkpoint** — after a few seconds a gray/black map appears in RViz around the robot. Drive slowly through the whole arena, around the pillars. The result should look like this:

![Map built with SLAM Toolbox](images/slam/slam_map_rviz.png)

> 💡 Mapping tips: drive **slowly** (≤ 0.25 m/s), avoid spinning in place quickly, pass close to the walls, and **return to the starting area** at the end so the map closes on itself.

**Terminal 5 — save the map** (while SLAM is still running):

```bash
cd ~/ras_ws/src/ras_navigation/maps
ros2 run nav2_map_server map_saver_cli -f my_map --ros-args -p use_sim_time:=true
```

You get two files:

| File | Content |
|------|---------|
| `my_map.pgm` | The image: white = free, black = occupied, gray = unknown |
| `my_map.yaml` | Metadata: resolution (m/pixel), origin, thresholds |

```yaml
image: my_map.pgm
mode: trinary
resolution: 0.050
origin: [-0.955, -2.176, 0]
negate: 0
occupied_thresh: 0.65
free_thresh: 0.196
```

Rebuild (`colcon build`) so the map is installed — you will use it with Nav2.

---

# 17. Troubleshooting

| Symptom | Fix |
|---------|-----|
| No map in RViz | Fixed Frame must be `map`; check `ros2 topic echo /map --once --field info` |
| `Message Filter dropping message: frame 'rplidar_link'` | TF missing: check `ros2 run tf2_ros tf2_echo odom rplidar_link` |
| Map is smeared / walls doubled | Odometry is poor → see [Better Odometry](odom_plugin); drive slower |
| SLAM node does not start | Is `slam_toolbox` installed? Is the YAML key `slam_toolbox:`? |
| Nothing happens when driving | `use_sim_time` mismatch: all nodes must use sim time |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [SLAM Theory](slam_theory) | [5 · SLAM](include_lidar_robot) | [Better Odometry](odom_plugin) |
