🏠 [Home](Home) › [6 · Nav2](nav_overview) › **Nav2 Servers & Launch**

# Nav2 Servers, Configuration and Launch

This page explains each Nav2 server, gives you a **complete, tested `nav2.yaml` for the P3DX**, the launch file, and the step‑by‑step procedure to make the robot **navigate autonomously** on your map.

## High-level: NAV2 is modular
NAV2 is organized as independent servers (nodes) that work together:
- `map_saver` / `map_server`: map handling
- `amcl`: localization
- `bt_navigator`: behavior tree executor and navigation action interface
- `planner_server`: global planner (Dijkstra/Navfn or A*)
- `controller_server`: local planner (DWB)
- `local_costmap` / `global_costmap`: costmaps for local and global planning
- `smoother_server`, `behavior_server`, `waypoint_follower`, `velocity_smoother`, `collision_monitor`: extra services for smoother paths and safety

Below are the common servers students will modify most often.

## Important servers and key parameters (short)

- bt_navigator
  - Role: Executes behavior trees (BTs) for mission-level navigation and exposes `NavigateToPose` and `NavigateThroughPoses` actions to higher-level code.
  - Key params: `bt_loop_duration` (ms between BT ticks), `navigators` (enabled navigator actions). You can replace or extend built-in BTs by remapping the XML tree files.

- controller_server (DWB local planner)
  - Role: Generates velocity commands to follow a path while avoiding obstacles.
  - Key params: `controller_frequency`, `acc_lim_x`, `max_vel_x`, `vx_samples`, `sim_time`, `critics` (list of individual behavior critics to score trajectories), `xy_goal_tolerance`.
  - Notes: Tune `sim_time` and `vx_samples` for different robot speeds; critics scales change relative importance between path following and obstacle avoidance.

- local_costmap / global_costmap
  - Role: Build occupancy/collision maps used by planners. `local_costmap` is robot-centered (rolling window). `global_costmap` is map-centered.
  - Key params: `update_frequency`, `publish_frequency`, `width`, `height`, `resolution`, `plugins` (Static, Obstacle, Inflation, Voxel), observation sources (e.g., `scan` topic).
  - Notes: For limited CPU use smaller local windows and fewer beams.

- planner_server
  - Role: Compute global paths. Navfn/Nav2 planner supports A* and Dijkstra variants.
  - Key params: `expected_planner_frequency`, `use_astar`, `tolerance`.

- map_saver
  - Role: Save current map to disk; students will use `ros2 run nav2_map_server map_saver_cli -f <name>`.

- behavior_server / waypoint_follower / collision_monitor / velocity_smoother
  - Role: Utility nodes to implement behaviors, waypoint stops, collision prediction, and smoothing velocities before sending to motors.
  - Key params: plugin lists, timeouts, tolerances.

## Values tuned for the P3DX

The YAML below is a standard Jazzy configuration with these robot‑specific values:

| Parameter | Value | Why |
|-----------|-------|-----|
| `robot_base_frame` / `base_frame_id` | `base_link` | The P3DX has no `base_footprint` |
| `robot_radius` (both costmaps) | **0.26 m** | Half of the P3DX diagonal (chassis 0.43 m long, wheels at ±0.178 m) |
| `inflation_radius` | **0.45 m** | Must be **larger** than `robot_radius`; otherwise Nav2 prints *"The configured inflation radius (0.200) is smaller than the computed inscribed radius"* and plans brush the obstacles |
| `max_vel_x` (DWB) / `max_velocity` (smoother) | 0.26 m/s | Keep both equal; the velocity smoother clips anything above its limit |
| `laser_max_range` (AMCL) | 12 m | RPLIDAR range |
| `scan` topic | `/scan` | From the bridge |

## Complete `ras_navigation/config/nav2.yaml`

<details>
<summary><b>📄 nav2.yaml (click to expand — ~370 lines)</b></summary>

```yaml
amcl:
  ros__parameters:
    use_sim_time: True
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    alpha5: 0.2
    base_frame_id: "base_link"
    beam_skip_distance: 0.5
    beam_skip_error_threshold: 0.9
    beam_skip_threshold: 0.3
    do_beamskip: false
    global_frame_id: "map"
    lambda_short: 0.1
    laser_likelihood_max_dist: 2.0
    laser_max_range: 12.0
    laser_min_range: -1.0
    laser_model_type: "likelihood_field"
    max_beams: 60
    max_particles: 3000
    min_particles: 500
    odom_frame_id: "odom"
    pf_err: 0.05
    pf_z: 0.99
    recovery_alpha_fast: 0.0
    recovery_alpha_slow: 0.0
    resample_interval: 1
    robot_model_type: "nav2_amcl::DifferentialMotionModel"
    save_pose_rate: 0.5
    sigma_hit: 0.2
    tf_broadcast: true
    transform_tolerance: 1.0
    update_min_a: 0.2
    update_min_d: 0.25
    z_hit: 0.5
    z_max: 0.05
    z_rand: 0.5
    z_short: 0.05
    scan_topic: scan

bt_navigator:
  ros__parameters:
    use_sim_time: True
    global_frame: map
    robot_base_frame: base_link
    odom_topic: /odom
    bt_loop_duration: 10
    default_server_timeout: 20
    wait_for_service_timeout: 1000
    action_server_result_timeout: 900.0
    navigators: ["navigate_to_pose", "navigate_through_poses"]
    navigate_to_pose:
      plugin: "nav2_bt_navigator::NavigateToPoseNavigator"
    navigate_through_poses:
      plugin: "nav2_bt_navigator::NavigateThroughPosesNavigator"
    error_code_names:
      - compute_path_error_code
      - follow_path_error_code

controller_server:
  ros__parameters:
    use_sim_time: True
    controller_frequency: 10.0
    costmap_update_timeout: 0.30
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    failure_tolerance: 0.3
    progress_checker_plugins: ["progress_checker"]
    goal_checker_plugins: ["general_goal_checker"]
    controller_plugins: ["FollowPath"]
    use_realtime_priority: false

    progress_checker:
      plugin: "nav2_controller::SimpleProgressChecker"
      required_movement_radius: 0.5
      movement_time_allowance: 10.0

    general_goal_checker:
      stateful: True
      plugin: "nav2_controller::SimpleGoalChecker"
      xy_goal_tolerance: 0.25
      yaw_goal_tolerance: 0.25

    FollowPath:
      plugin: "dwb_core::DWBLocalPlanner"
      debug_trajectory_details: True
      min_vel_x: 0.0
      min_vel_y: 0.0
      max_vel_x: 0.26
      max_vel_y: 0.0
      max_vel_theta: 1.0
      min_speed_xy: 0.0
      max_speed_xy: 0.26
      min_speed_theta: 0.0
      acc_lim_x: 2.5
      acc_lim_y: 0.0
      acc_lim_theta: 3.2
      decel_lim_x: -2.5
      decel_lim_y: 0.0
      decel_lim_theta: -3.2
      vx_samples: 20
      vy_samples: 5
      vtheta_samples: 20
      sim_time: 1.7
      linear_granularity: 0.05
      angular_granularity: 0.025
      transform_tolerance: 0.2
      xy_goal_tolerance: 0.25
      trans_stopped_velocity: 0.25
      short_circuit_trajectory_evaluation: True
      stateful: True
      critics: ["RotateToGoal", "Oscillation", "BaseObstacle", "GoalAlign", "PathAlign", "PathDist", "GoalDist"]
      BaseObstacle.scale: 0.02
      PathAlign.scale: 32.0
      PathAlign.forward_point_distance: 0.1
      GoalAlign.scale: 24.0
      GoalAlign.forward_point_distance: 0.1
      PathDist.scale: 32.0
      GoalDist.scale: 24.0
      RotateToGoal.scale: 32.0
      RotateToGoal.slowing_factor: 5.0
      RotateToGoal.lookahead_time: -1.0

local_costmap:
  local_costmap:
    ros__parameters:
      update_frequency: 5.0
      publish_frequency: 2.0
      global_frame: odom
      robot_base_frame: base_link
      use_sim_time: True
      rolling_window: true
      width: 3
      height: 3
      resolution: 0.05
      robot_radius: 0.26
      plugins: ["voxel_layer", "inflation_layer"]
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.45
      voxel_layer:
        plugin: "nav2_costmap_2d::VoxelLayer"
        enabled: True
        publish_voxel_map: True
        origin_z: 0.0
        z_resolution: 0.05
        z_voxels: 16
        max_obstacle_height: 2.0
        mark_threshold: 0
        observation_sources: scan
        scan:
          topic: /scan
          max_obstacle_height: 2.0
          clearing: True
          marking: True
          data_type: "LaserScan"
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: True
      always_send_full_costmap: True

global_costmap:
  global_costmap:
    ros__parameters:
      update_frequency: 1.0
      publish_frequency: 1.0
      global_frame: map
      robot_base_frame: base_link
      use_sim_time: True
      robot_radius: 0.26
      resolution: 0.05
      track_unknown_space: true
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        enabled: True
        observation_sources: scan
        scan:
          topic: /scan
          max_obstacle_height: 2.0
          clearing: True
          marking: True
          data_type: "LaserScan"
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: True
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.45
      always_send_full_costmap: True

map_saver:
  ros__parameters:
    use_sim_time: True
    save_map_timeout: 5.0
    free_thresh_default: 0.25
    occupied_thresh_default: 0.65
    map_subscribe_transient_local: True

planner_server:
  ros__parameters:
    expected_planner_frequency: 10.0
    use_sim_time: True
    costmap_update_timeout: 1.0
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_navfn_planner::NavfnPlanner"
      tolerance: 0.5
      use_astar: true
      allow_unknown: true

smoother_server:
  ros__parameters:
    use_sim_time: True
    smoother_plugins: ["simple_smoother"]
    simple_smoother:
      plugin: "nav2_smoother::SimpleSmoother"
      tolerance: 1.0e-10
      max_its: 1000
      do_refinement: True

behavior_server:
  ros__parameters:
    local_costmap_topic: local_costmap/costmap_raw
    global_costmap_topic: global_costmap/costmap_raw
    local_footprint_topic: local_costmap/published_footprint
    global_footprint_topic: global_costmap/published_footprint
    cycle_frequency: 10.0
    behavior_plugins: ["spin", "backup", "drive_on_heading", "assisted_teleop", "wait"]
    spin:
      plugin: "nav2_behaviors::Spin"
    backup:
      plugin: "nav2_behaviors::BackUp"
    drive_on_heading:
      plugin: "nav2_behaviors::DriveOnHeading"
    wait:
      plugin: "nav2_behaviors::Wait"
    assisted_teleop:
      plugin: "nav2_behaviors::AssistedTeleop"
    local_frame: odom
    global_frame: map
    robot_base_frame: base_link
    transform_tolerance: 0.1
    use_sim_time: true
    simulate_ahead_time: 2.0
    max_rotational_vel: 1.0
    min_rotational_vel: 0.4
    rotational_acc_lim: 3.2

robot_state_publisher:
  ros__parameters:
    use_sim_time: True

waypoint_follower:
  ros__parameters:
    use_sim_time: True
    loop_rate: 20
    stop_on_failure: false
    action_server_result_timeout: 900.0
    waypoint_task_executor_plugin: "wait_at_waypoint"
    wait_at_waypoint:
      plugin: "nav2_waypoint_follower::WaitAtWaypoint"
      enabled: True
      waypoint_pause_duration: 200

velocity_smoother:
  ros__parameters:
    use_sim_time: True
    smoothing_frequency: 20.0
    scale_velocities: False
    feedback: "OPEN_LOOP"
    max_velocity: [0.26, 0.0, 1.0]
    min_velocity: [-0.26, 0.0, -1.0]
    max_accel: [2.5, 0.0, 3.2]
    max_decel: [-2.5, 0.0, -3.2]
    odom_topic: "/odom"
    odom_duration: 0.1
    deadband_velocity: [0.0, 0.0, 0.0]
    velocity_timeout: 1.0

collision_monitor:
  ros__parameters:
    use_sim_time: True
    base_frame_id: "base_link"
    odom_frame_id: "odom"
    cmd_vel_in_topic: "cmd_vel_smoothed"
    cmd_vel_out_topic: "cmd_vel"
    state_topic: "collision_monitor_state"
    transform_tolerance: 0.2
    source_timeout: 1.0
    base_shift_correction: True
    stop_pub_timeout: 2.0
    polygons: ["FootprintApproach"]
    FootprintApproach:
      type: "polygon"
      action_type: "approach"
      footprint_topic: "/local_costmap/published_footprint"
      time_before_collision: 1.2
      simulation_time_step: 0.1
      min_points: 6
      visualize: False
      enabled: True
    observation_sources: ["scan"]
    scan:
      type: "scan"
      topic: "scan"
      min_height: 0.15
      max_height: 2.0
      enabled: True
```

</details>

> 💡 Every block's top‑level key is a **node name** (`amcl`, `controller_server`…). Costmaps are nested (`local_costmap: local_costmap: ros__parameters`) because the costmap node lives inside a namespace with the same name.

---

## Launch file — `ras_navigation/launch/nav2_robot.launch.py`

It reuses Nav2's own `localization_launch.py` (map_server + AMCL) and starts every navigation server individually, so you can see and modify each one:

```python
import os

from ament_index_python.packages import get_package_share_directory

from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, GroupAction, IncludeLaunchDescription, SetEnvironmentVariable
from launch.conditions import IfCondition
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PythonExpression
from launch_ros.actions import LoadComposableNodes, SetParameter
from launch_ros.actions import Node
from launch_ros.descriptions import ComposableNode, ParameterFile
from nav2_common.launch import RewrittenYaml


ARGUMENTS = [
    DeclareLaunchArgument(
        'slam',
        default_value='False',
        description='Whether run a SLAM'),
    DeclareLaunchArgument(
        'map',
        description='Full path to map yaml file to load'),
    DeclareLaunchArgument(
        'namespace', default_value='', description='Top-level namespace'
    ),
    DeclareLaunchArgument(
        'use_sim_time',
        default_value='true',
        description='Use simulation (Gazebo) clock if true',
    ),
    DeclareLaunchArgument(
        'params_file',
        default_value=os.path.join(get_package_share_directory('ras_navigation'), 'config', 'nav2.yaml'),
        description='Full path to the ROS 2 parameters file to use for all launched nodes',
    ),
    DeclareLaunchArgument(
        'autostart',
        default_value='true',
        description='Automatically startup the nav2 stack',
    ),
    DeclareLaunchArgument(
        'use_composition', default_value='False',
        description='Whether to use composed bringup'
    ),
    DeclareLaunchArgument(
        'use_respawn',
        default_value='False',
        description='Whether to respawn if a node crashes. Applied when composition is disabled.',
    ),
    DeclareLaunchArgument(
        'log_level', default_value='info', description='log level'
    ),
]

def generate_launch_description():
    nav2_launch_dir = os.path.join(get_package_share_directory('nav2_bringup'), 'launch')
    
    namespace = LaunchConfiguration('namespace')
    slam = LaunchConfiguration('slam')
    map_yaml_file = LaunchConfiguration('map')
    use_sim_time = LaunchConfiguration('use_sim_time')
    autostart = LaunchConfiguration('autostart')
    params_file = LaunchConfiguration('params_file')
    params_nav_file = LaunchConfiguration('params_nav_file')
    use_respawn = LaunchConfiguration('use_respawn')
    log_level = LaunchConfiguration('log_level')
    use_composition = LaunchConfiguration('use_composition')

    # Nav2 servers managed by the lifecycle manager (no docking/route servers)
    lifecycle_nodes = [
        'controller_server',
        'smoother_server',
        'planner_server',
        'behavior_server',
        'velocity_smoother',
        'collision_monitor',
        'bt_navigator',
        'waypoint_follower',
    ]

    remappings = [('/tf', 'tf'), ('/tf_static', 'tf_static')]

    param_substitutions = {
        'use_sim_time': use_sim_time,
        'yaml_filename': map_yaml_file,
    }


    configured_params = ParameterFile(
        RewrittenYaml(
            source_file=params_file,
            root_key=namespace,
            param_rewrites=param_substitutions,
            convert_types=True,
        ),
    )

    stdout_linebuf_envvar = SetEnvironmentVariable(
        'RCUTILS_LOGGING_BUFFERED_STREAM', '1'
    )

    # Non-composed nodes
    load_nodes = GroupAction(
        actions=[
            SetParameter('use_sim_time', use_sim_time),
            IncludeLaunchDescription(
                PythonLaunchDescriptionSource(os.path.join(nav2_launch_dir, 'slam_launch.py')),
                condition=IfCondition(slam),
                launch_arguments={'namespace': namespace,
                                'use_sim_time': use_sim_time,
                                'autostart': autostart,
                                'use_respawn': use_respawn,
                                'params_file': params_file}.items()
            ),
            IncludeLaunchDescription(
                PythonLaunchDescriptionSource(os.path.join(nav2_launch_dir,'localization_launch.py')),
                condition=IfCondition(PythonExpression(['not ', slam])),
                launch_arguments={'namespace': namespace,
                                'map': map_yaml_file,
                                'use_sim_time': use_sim_time,
                                'autostart': autostart,
                                'params_file': params_file,
                                'use_respawn': use_respawn,
                                'use_composition': use_composition,
                                'container_name': 'nav2_container'}.items()
            ),
            Node(
                package='nav2_controller',
                executable='controller_server',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings + [('cmd_vel', 'cmd_vel_nav')],
            ),
            Node(
                package='nav2_smoother',
                executable='smoother_server',
                name='smoother_server',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings,
            ),
            Node(
                package='nav2_planner',
                executable='planner_server',
                name='planner_server',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings,
            ),
            Node(
                package='nav2_behaviors',
                executable='behavior_server',
                name='behavior_server',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings + [('cmd_vel', 'cmd_vel_nav')],
            ),
            Node(
                package='nav2_bt_navigator',
                executable='bt_navigator',
                name='bt_navigator',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings,
            ),
            Node(
                package='nav2_waypoint_follower',
                executable='waypoint_follower',
                name='waypoint_follower',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings,
            ),
            Node(
                package='nav2_velocity_smoother',
                executable='velocity_smoother',
                name='velocity_smoother',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings + [('cmd_vel', 'cmd_vel_nav')],
            ),
            Node(
                package='nav2_collision_monitor',
                executable='collision_monitor',
                name='collision_monitor',
                output='screen',
                respawn=use_respawn,
                respawn_delay=2.0,
                parameters=[configured_params],
                arguments=['--ros-args', '--log-level', log_level],
                remappings=remappings,
            ),
            Node(
                package='nav2_lifecycle_manager',
                executable='lifecycle_manager',
                name='lifecycle_manager_navigation',
                output='screen',
                arguments=['--ros-args', '--log-level', log_level],
                parameters=[{'autostart': autostart}, {'node_names': lifecycle_nodes}],
            ),
        ],
    )



    # Create the launch description and populate
    ld = LaunchDescription(ARGUMENTS)

    # Set environment variables
    ld.add_action(stdout_linebuf_envvar)

    ld.add_action(load_nodes)

    return ld
```

| Argument | Meaning |
|----------|---------|
| `map` | **Required.** Full path to your map `.yaml` |
| `params_file` | Defaults to `config/nav2.yaml` |
| `use_sim_time` | `true` in simulation |
| `slam` | `True` = run Nav2 with SLAM instead of AMCL (map while navigating) |

Note the remappings: the controller publishes `cmd_vel_nav` → `velocity_smoother` publishes `cmd_vel_smoothed` → `collision_monitor` publishes the final `/cmd_vel` that goes to the robot.

## RViz configuration — `ras_navigation/rviz/nav2.rviz`

Same as `slam.rviz` plus global/local costmaps, the global plan and the AMCL particles:

<details>
<summary><b>📄 nav2.rviz (click to expand)</b></summary>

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
    - Class: rviz_default_plugins/Map
      Enabled: true
      Name: Global Costmap
      Alpha: 0.4
      Color Scheme: costmap
      Topic:
        Depth: 1
        Durability Policy: Transient Local
        Reliability Policy: Reliable
        Value: /global_costmap/costmap
    - Class: rviz_default_plugins/Map
      Enabled: true
      Name: Local Costmap
      Alpha: 0.6
      Color Scheme: costmap
      Topic:
        Depth: 1
        Durability Policy: Volatile
        Reliability Policy: Reliable
        Value: /local_costmap/costmap
    - Class: rviz_default_plugins/Path
      Enabled: true
      Name: Global Plan
      Color: 0; 120; 255
      Line Style: Billboards
      Line Width: 0.04
      Topic:
        Depth: 5
        Durability Policy: Volatile
        Reliability Policy: Reliable
        Value: /plan
    - Class: nav2_rviz_plugins/ParticleCloud
      Enabled: true
      Name: AMCL Particles
      Topic:
        Depth: 5
        Durability Policy: Volatile
        Reliability Policy: Best Effort
        Value: /particle_cloud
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

## 🚀 Run autonomous navigation (step by step)

Build first so the map, YAML and RViz files are installed:

```bash
cd ~/ras_ws && colcon build --symlink-install && source install/setup.bash
```

**Terminal 1 — simulation** (same pose you used for mapping, so the map matches):

```bash
ros2 launch p3dx_gazebo p3dx_gz.launch.py world_name:=turtlebot3_world.sdf initial_pose_x:=-2.0 initial_pose_y:=-0.5
```

**Terminal 2 — Nav2** (⚠️ SLAM must **not** be running: both SLAM and AMCL publish `map → odom`):

```bash
ros2 launch ras_navigation nav2_robot.launch.py \
  map:=$HOME/ras_ws/install/ras_navigation/share/ras_navigation/maps/my_map.yaml
```

Wait for: `[lifecycle_manager_localization]: Managed nodes are active`.

**Terminal 3 — RViz**:

```bash
rviz2 -d ~/ras_ws/install/ras_navigation/share/ras_navigation/rviz/nav2.rviz --ros-args -p use_sim_time:=true
```

**In RViz:**

1. Click **2D Pose Estimate** and drag an arrow where the robot is (and the direction it faces). The easiest way: put it where the **red scan points overlap the black walls** of the map.

   > 💡 Where is the robot in map coordinates? SLAM creates the `map` frame on top of `odom` at the moment it starts. With **DiffDrive** odometry `odom` starts at the spawn point → the robot is at **(0, 0)** of the map. With **OdometryPublisher** `odom` is Gazebo's world frame → the robot is at its **spawn coordinates** (here **(−2.0, −0.5)**). Check while mapping with `ros2 run tf2_ros tf2_echo map base_link`.
2. The particles converge and the scan (red) aligns with the black walls. Then `[lifecycle_manager_navigation]: Managed nodes are active` appears in terminal 2.
3. Click **2D Goal Pose** and drag an arrow somewhere free on the map.

✅ **Checkpoint** — a blue global path appears and the robot drives around the pillars to the goal:

![Nav2 navigating the P3DX: costmaps and global plan](images/nav2/nav2_costmaps_plan.png)

*Light blue/purple: inflated costmap around walls and pillars. Blue line: global plan. In our test the P3DX reached goals 3–4 m away through the pillars with `TaskResult.SUCCEEDED`.*

---

## Sending goals from Python

RViz is great for testing, but real applications send goals from code. Save as `send_goal.py` and run it with `python3 send_goal.py 1.5 0.5` while Nav2 is active:

```python
import sys

import rclpy
from geometry_msgs.msg import PoseStamped
from nav2_simple_commander.robot_navigator import BasicNavigator, TaskResult


def main():
    rclpy.init()
    nav = BasicNavigator()
    nav.waitUntilNav2Active()            # waits for AMCL + navigation servers

    goal = PoseStamped()
    goal.header.frame_id = 'map'
    goal.header.stamp = nav.get_clock().now().to_msg()
    goal.pose.position.x = float(sys.argv[1])
    goal.pose.position.y = float(sys.argv[2])
    goal.pose.orientation.w = 1.0       # facing +x

    nav.goToPose(goal)
    while not nav.isTaskComplete():
        fb = nav.getFeedback()
        if fb:
            print(f'Distance remaining: {fb.distance_remaining:.2f} m', end='\r')

    print('\nResult:', nav.getResult())   # TaskResult.SUCCEEDED
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

> 💡 `nav.setInitialPose(pose)` sets the AMCL initial pose from code, and `nav.followWaypoints([p1, p2, p3])` visits several poses in order.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `Timed out waiting for transform from base_link to map` | Set the initial pose (2D Pose Estimate) |
| Robot does not move, planner OK | Check `/cmd_vel` with `ros2 topic echo /cmd_vel`; is `collision_monitor` active? |
| Robot oscillates / spins near the goal | Reduce `max_vel_theta`, increase `xy_goal_tolerance` |
| *"Failed to create plan"* | Goal inside an obstacle or inflated area; or wrong initial pose |
| Map and scan don't overlap | Wrong initial pose, or the map was built with the robot at another start position |
| Two `map → odom` publishers (jumping robot) | SLAM still running together with AMCL |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Localization (AMCL)](nav_amcl) | [6 · Nav2](nav_overview) | [📝 Nav2 Activity](nav_activity) |
