# ras_navigation — Navigation & SLAM Configuration Package

This package contains all navigation-related configuration for the P3DX robot, including:

- SLAM Toolbox configuration  
- Nav2 configuration  
- Launch files for mapping, localization, and navigation  
- Map files and costmap parameters  

The package is built using **ament_cmake** to maintain consistency with the rest of the course and avoid Python packaging overhead.

---

# 1. Package Creation

Create the package:

    ros2 pkg create ras_navigation --build-type ament_cmake

This generates:

- CMakeLists.txt  
- package.xml  
- src/ (unused)  
- include/ (unused)  

We will add our own folders.

---

# 2. Folder Structure

Inside `ras_navigation/`, create:

'''text
    ras_navigation/
    ├── CMakeLists.txt
    ├── package.xml
    ├── config/
    │   ├── slam.yaml
    ├── launch/
    │   ├── slam.launch.py
    └── maps/
        └── (generated maps go here)
'''

---

# 3. CMakeLists.txt

Replace the default file with:

'''txt
    cmake_minimum_required(VERSION 3.8)
    project(ras_navigation)

    find_package(ament_cmake REQUIRED)

    install(
      DIRECTORY launch config maps
      DESTINATION share/${PROJECT_NAME}
    )

    ament_package()
'''

This installs all launch files, configs, and maps.

---

# 4. package.xml

Ensure the following dependencies are included:
'''xml
    <package format="3">
      <name>ras_navigation</name>
      <version>0.0.1</version>
      <description>Navigation and SLAM configuration for the P3DX robot</description>

      <maintainer email="gabriel@example.com">Gabriel</maintainer>
      <license>Apache-2.0</license>

      <buildtool_depend>ament_cmake</buildtool_depend>

      <exec_depend>slam_toolbox</exec_depend>
      <exec_depend>nav2_bringup</exec_depend>
      <exec_depend>nav2_costmap_2d</exec_depend>
      <exec_depend>nav2_controller</exec_depend>
      <exec_depend>nav2_planner</exec_depend>
      <exec_depend>nav2_bt_navigator</exec_depend>
      <exec_depend>nav2_map_server</exec_depend>
      <exec_depend>nav2_lifecycle_manager</exec_depend>

    </package>
'''
---

# 5. SLAM Toolbox Configuration (slam.yaml)

Create:

    ras_navigation/config/slam.yaml

Content:
'''yaml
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

    debug_logging: false
    throttle_scans: 1
    transform_publish_period: 0 #if 0 never publishes odometry
    map_update_interval: 1.0
    resolution: 0.05
    max_laser_range: 12.0
    minimum_time_interval: 0.5
    transform_timeout: 0.2
    tf_buffer_duration: 30.
    stack_size_to_use: 40000000
    enable_interactive_mode: true

    # General Parameters
    use_scan_matching: true
    use_scan_barycenter: true
    minimum_travel_distance: 0.1
    minimum_travel_heading: 0.1
    scan_buffer_size: 10
    scan_buffer_maximum_scan_distance: 10.0
    link_match_minimum_response_fine: 0.1
    link_scan_maximum_distance: 1.5
    loop_search_maximum_distance: 3.0
    do_loop_closing: true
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
'''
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

- **do_loop_closing**: enables loop closure  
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

# 13. SLAM Launch File (slam.launch.py)

Create:

    ras_navigation/launch/slam.launch.py


Content:
'''python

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

pkg_turtlebot4_navigation = get_package_share_directory('ras_navigation')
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
                          default_value=PathJoinSubstitution([pkg_turtlebot4_navigation, 'config', 'slam.yaml']),  # noqa: E501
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
'''
---

# 14. Build the Package

Inside your workspace:

    colcon build --packages-select ras_navigation
    source install/setup.bash
---

# Navigation

- [Back to Home](Home)
- [Before: SLAM Theory](slam_theory)
- [Next: SLAM Activity](slam_activity)