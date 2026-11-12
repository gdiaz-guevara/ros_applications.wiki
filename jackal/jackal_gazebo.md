🏠 [Home](Home) › [8 · Jackal + EasyNav](jackal_description) › **Jackal in Gazebo**

# Jackal in Gazebo: a Modular Launch Design

In the [ROS 2 ↔ Gazebo](ros_gz_bridge) module the P3DX was started by **one big launch file** that did everything. The Jackal package splits that work into **small launch files that each do one thing**, and a third one that composes them. This is how real projects (and EasyNav's *playgrounds*) are organized.

```mermaid
flowchart TD
    JG["jackal_gazebo.launch.py<br/>(composition: declares world_name, entity, x, y, z, yaw)"]
    JG --> SW["spawn_world.launch.py<br/>Gazebo + world + GZ_SIM_RESOURCE_PATH"]
    JG --> SR["spawn_robot.launch.py<br/>robot_state_publisher + create + bridges"]
    NAV["ras_navigation/easynav.launch.py"] -. "includes as 'playground'" .-> JG
```

**Why split it?**

| Benefit | Example |
|---------|---------|
| Reuse | Start an empty world once, then spawn **several robots** calling `spawn_robot.launch.py` with different `entity`/`x`/`y` |
| Clarity | Each file is ~50 lines and has a single responsibility |
| Composition | The navigation package includes `jackal_gazebo.launch.py` as a *playground*: change the robot by changing **one argument** |
| Testing | Debug the world without a robot, or the robot in another simulator |

---

## 1. Package structure

```text
jackal_gazebo/
├── CMakeLists.txt
├── package.xml
├── config/bridge_config.yaml
├── launch/
│   ├── jackal_gazebo.launch.py    ← use this one
│   ├── spawn_world.launch.py
│   ├── spawn_robot.launch.py
│   └── jackal_gz.launch.py        ← old monolithic version (same style as p3dx_gz), kept for reference
├── urdf/
│   ├── jackal_gz.urdf.xacro       ← Jackal + Gazebo plugins and sensors
│   └── robot_material_support.xacro
├── worlds/   empty.sdf, turtlebot3_world.sdf, small_house.world, small_warehouse.world,
│             parking_garage*.world/.sdf, urjc_excavation.world
└── models/   AWS RoboMaker residential + warehouse models, parking_garage, urjc_excavation, ...
```

> 💡 The `models/` folder is large (~70 MB): it contains every asset used by the indoor (house, warehouse) and outdoor (excavation) worlds, so the simulation works **offline**.

---

## 2. `spawn_world.launch.py` — only the world

```python
import os
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, IncludeLaunchDescription, AppendEnvironmentVariable
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.substitutions import FindPackageShare

def generate_launch_description():
    pkg_jackal_gazebo = FindPackageShare('jackal_gazebo')
    pkg_ros_gz_sim = FindPackageShare('ros_gz_sim')

    # Argumentos
    world_name_arg = DeclareLaunchArgument(
        'world_name', 
        default_value='empty.sdf',
        description='Name of the world file to load from the jackal_gazebo/worlds directory'
    )

    world_path = PathJoinSubstitution([pkg_jackal_gazebo, 'worlds', LaunchConfiguration('world_name')])

    set_env_vars_resources = AppendEnvironmentVariable(
        'GZ_SIM_RESOURCE_PATH',
        PathJoinSubstitution([pkg_jackal_gazebo, 'models'])
    )

    gazebo_sim = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(PathJoinSubstitution([pkg_ros_gz_sim, 'launch', 'gz_sim.launch.py'])),
        launch_arguments={
            'gz_args': ['-r ', world_path],
            'on_exit_shutdown': 'True'
        }.items(),
    )

    return LaunchDescription([
        world_name_arg,
        set_env_vars_resources,
        gazebo_sim
    ])
```

It adds `jackal_gazebo/models` to `GZ_SIM_RESOURCE_PATH` (so `model://...` URIs inside the worlds resolve) and starts Gazebo running (`-r`).

---

## 3. `spawn_robot.launch.py` — only the robot

```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node
from xacro import process_file
from nav2_common.launch import ReplaceString

def get_robot_description():
    pkg_jackal_gazebo = get_package_share_directory('jackal_gazebo')
    pkg_jackal_description = get_package_share_directory('jackal_description')
    robot_description_path = os.path.join(pkg_jackal_gazebo, 'urdf', 'jackal_gz.urdf.xacro')
    
    mappings = {}
    robot_description_config = process_file(robot_description_path, mappings=mappings)
    robot_desc = robot_description_config.toprettyxml(indent='  ')
    robot_desc = robot_desc.replace(
        'package://jackal_description/', f'file://{pkg_jackal_description}/'
    )
    return robot_desc

def generate_launch_description():
    pkg_jackal_gazebo = get_package_share_directory('jackal_gazebo')

    use_sim_time = LaunchConfiguration('use_sim_time')
    entity = LaunchConfiguration('entity')
    x = LaunchConfiguration('x')
    y = LaunchConfiguration('y')
    z = LaunchConfiguration('z')
    yaw = LaunchConfiguration('yaw')

    rsp_node = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        name='robot_state_publisher',
        output='both',
        parameters=[{
            'use_sim_time': use_sim_time,
            'publish_frequency': 30.0,
            'robot_description': get_robot_description(),
        }],
        remappings=[
            ('/tf', 'tf'),
            ('/tf_static', 'tf_static'),
        ]
    )

    spawn_node = Node(
        package='ros_gz_sim',
        executable='create',
        arguments=[
            '-name', entity,
            '-topic', 'robot_description',
            '-x', x,
            '-y', y,
            '-z', z,
            '-R', '0',
            '-P', '0',
            '-Y', yaw,
        ],
        output='screen',
    )

    bridge_config_file_path = os.path.join(pkg_jackal_gazebo, 'config', 'bridge_config.yaml')
    bridge_config = ReplaceString(
        source_file=bridge_config_file_path,
        replacements={'<entity>': entity},
    )

    parameter_bridge_node = Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        output='screen',
        parameters=[{'config_file': bridge_config}]
    )

    clock_bridge_node = Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        arguments=['/clock@rosgraph_msgs/msg/Clock[ignition.msgs.Clock'],
        output='screen',
        name='clock_bridge'
    )

    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='true'),
        DeclareLaunchArgument('entity', default_value='jackal'),
        DeclareLaunchArgument('x', default_value='0.0'),
        DeclareLaunchArgument('y', default_value='0.0'),
        DeclareLaunchArgument('z', default_value='0.1'),
        DeclareLaunchArgument('yaw', default_value='0.0'),
        rsp_node,
        spawn_node,
        parameter_bridge_node,
        clock_bridge_node
    ])
```

| Block | What it does |
|-------|--------------|
| `get_robot_description()` | Runs xacro on `jackal_gz.urdf.xacro` and converts `package://jackal_description/` to `file://` paths |
| `robot_state_publisher` | Publishes `/robot_description` and the robot TF |
| `create` | Spawns the robot as `entity` at `x, y, z, yaw` |
| `ReplaceString` | Replaces `<entity>` inside `bridge_config.yaml` by the real robot name (see below) |
| two `parameter_bridge` nodes | The topic bridge (YAML) and a dedicated `/clock` bridge |

### Why `ReplaceString`?

The OdometryPublisher publishes the `odom → base_link` TF on `/model/<robot name>/pose`. Instead of hardcoding `jackal`, the YAML contains a placeholder that the launch file fills in:

```yaml
- ros_topic_name: "tf"
  gz_topic_name: "/model/<entity>/pose"
  ros_type_name: "tf2_msgs/msg/TFMessage"
  gz_type_name: "gz.msgs.Pose_V"
  direction: GZ_TO_ROS
```

Spawn the robot with `entity:=jackal2` and the bridge automatically listens to `/model/jackal2/pose`. (`ReplaceString` comes from `nav2_common`, installed with Nav2.)

---

## 4. `jackal_gazebo.launch.py` — the composition

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.substitutions import FindPackageShare

def generate_launch_description():
    pkg_jackal_gazebo = FindPackageShare('jackal_gazebo')

    world_name_arg = DeclareLaunchArgument('world_name', default_value='empty.sdf')
    entity_arg = DeclareLaunchArgument('entity', default_value='jackal')
    x_arg = DeclareLaunchArgument('x', default_value='0.5')
    y_arg = DeclareLaunchArgument('y', default_value='0.0')
    z_arg = DeclareLaunchArgument('z', default_value='0.1')
    yaw_arg = DeclareLaunchArgument('yaw', default_value='0.0')

    spawn_world_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(PathJoinSubstitution([pkg_jackal_gazebo, 'launch', 'spawn_world.launch.py'])),
        launch_arguments={
            'world_name': LaunchConfiguration('world_name')
        }.items()
    )

    spawn_robot_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(PathJoinSubstitution([pkg_jackal_gazebo, 'launch', 'spawn_robot.launch.py'])),
        launch_arguments={
            'use_sim_time': 'true',
            'entity': LaunchConfiguration('entity'),
            'x': LaunchConfiguration('x'),
            'y': LaunchConfiguration('y'),
            'z': LaunchConfiguration('z'),
            'yaw': LaunchConfiguration('yaw')
        }.items()
    )

    return LaunchDescription([
        world_name_arg,
        entity_arg,
        x_arg,
        y_arg,
        z_arg,
        yaw_arg,
        spawn_world_cmd,
        spawn_robot_cmd
    ])
```

Run it:

```bash
ros2 launch jackal_gazebo jackal_gazebo.launch.py                                  # empty world
ros2 launch jackal_gazebo jackal_gazebo.launch.py world_name:=small_house.world x:=0.5
ros2 launch jackal_gazebo jackal_gazebo.launch.py world_name:=urjc_excavation.world
```

---

## 5. The simulated robot — `jackal_gz.urdf.xacro`

Same recipe as the P3DX ([Better Odometry](odom_plugin)), adapted to 4 wheels:

```xml
<plugin filename="gz-sim-diff-drive-system" name="gz::sim::systems::DiffDrive">
  <left_joint>front_left_wheel</left_joint>
  <left_joint>rear_left_wheel</left_joint>       <!-- two joints per side: skid steer -->
  <right_joint>front_right_wheel</right_joint>
  <right_joint>rear_right_wheel</right_joint>
  <wheel_separation>0.37559</wheel_separation>   <!-- = track property of the URDF -->
  <wheel_radius>0.098</wheel_radius>
  <topic>cmd_vel</topic>
  <odom_topic>/unused/diff_drive_odometry</odom_topic>
  <tf_topic>/unused/diff_drive_tf</tf_topic>
  ...
</plugin>
```

plus `OdometryPublisher` (`/odom` + TF), `JointStatePublisher` (4 wheels), and sensors:

| Sensor | Link | gz topic | Notes |
|--------|------|----------|-------|
| GPU LiDAR (Hokuyo UTM‑30) | `front_laser` | `front/scan` | 1440 samples, ±130°, 30 m, 50 Hz |
| NavSat (GPS) | `navsat_link` | `gps/fix` | 1 Hz, `gz_frame_id: navsat_link` |
| IMU | `imu_link` | `imu/data` | 200 Hz with noise |
| Rear LiDAR, Novatel GPS, Flea3 camera | — | — | **TODO** in the file → [student activity](easynav_activity) |

## 6. Bridge — `config/bridge_config.yaml`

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

- topic_name: "imu/data"
  ros_type_name: "sensor_msgs/msg/Imu"
  gz_type_name: "gz.msgs.IMU"
  direction: GZ_TO_ROS

- topic_name: "gps/fix"
  ros_type_name: "sensor_msgs/msg/NavSatFix"
  gz_type_name: "gz.msgs.NavSat"
  direction: GZ_TO_ROS

- ros_topic_name: "front/scan"
  gz_topic_name: "/front/scan"
  ros_type_name: "sensor_msgs/msg/LaserScan"
  gz_type_name: "gz.msgs.LaserScan"
  direction: GZ_TO_ROS

- ros_topic_name: "front/scan/points"
  gz_topic_name: "/front/scan/points"
  ros_type_name: "sensor_msgs/msg/PointCloud2"
  gz_type_name: "gz.msgs.PointCloudPacked"
  direction: GZ_TO_ROS

# TODO: Add the missing sensor topics: rear/scan, rear/scan/points, navsat (for the other gps), camera
```

> 💡 Two syntaxes appear: `ros_topic_name` + `gz_topic_name` (different names on each side) or a single `topic_name` (same name on both sides).

---

## 7. Checkpoint

```bash
ros2 launch jackal_gazebo jackal_gazebo.launch.py world_name:=small_house.world x:=0.5
```

```bash
ros2 topic hz /front/scan        # ~50 Hz
ros2 topic hz /odom              # ~20 Hz
ros2 run tf2_ros tf2_echo odom front_laser
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Jackal Description](jackal_description) | [8 · Jackal + EasyNav](jackal_description) | [EasyNav Overview](easynav_overview) |
