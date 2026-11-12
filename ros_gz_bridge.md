🏠 [Home](Home) › **4 · ROS 2 ↔ Gazebo**

# ROS 2 ↔ Gazebo Sim Integration (P3DX)

In this module the Pioneer 3‑DX you modeled in URDF comes alive: it is spawned in Gazebo, it drives when ROS 2 publishes `cmd_vel`, and Gazebo sends back odometry, joint states and TF to ROS 2.

**By the end of this page you will:**

- create the `p3dx_gazebo` package
- add Gazebo plugins (DiffDrive, JointStatePublisher) to the robot
- configure `ros_gz_bridge` to connect Gazebo topics ↔ ROS 2 topics
- launch everything with **one** command and drive the robot with the keyboard

**Prerequisites:** the complete `rasbot_description` package ([URDF module](Introduction_to_URDF)) and the [Gazebo module](intro_gazebo_sim).

---

# 1. The big picture

Gazebo and ROS 2 are **two different middlewares** (gz‑transport and DDS). They cannot see each other's topics. `ros_gz_bridge` is a ROS 2 node that subscribes on one side and republishes on the other, converting the message types (`gz.msgs.Twist` ↔ `geometry_msgs/msg/Twist`, …).

```mermaid
flowchart LR
    subgraph ROS2["ROS 2 (DDS)"]
      TK["teleop_twist_keyboard"]
      RSP["robot_state_publisher"]
      RV["RViz2"]
    end
    subgraph BR["ros_gz_bridge"]
      direction TB
      b1["cmd_vel  ROS → GZ"]
      b2["odom, tf, joint_states, clock  GZ → ROS"]
    end
    subgraph GZ["Gazebo Sim (gz-transport)"]
      DD["DiffDrive plugin"]
      JSP["JointStatePublisher plugin"]
    end
    TK -- "/cmd_vel" --> b1 --> DD
    DD -- "odom, tf" --> b2
    JSP -- "joint_states" --> b2
    b2 -- "/odom /tf /joint_states /clock" --> RSP & RV
    RSP -- "/robot_description" --> CR["ros_gz_sim create<br/>(spawns the robot)"] --> GZ
```

Who publishes each part of the TF tree:

```mermaid
flowchart LR
    odom -- "DiffDrive (via bridge)" --> base_link
    base_link -- "robot_state_publisher<br/>(fixed joints → /tf_static)" --> top_plate
    base_link -- "robot_state_publisher<br/>(wheels, using /joint_states)" --> p3dx_left_wheel
```

---

# 2. Create the `p3dx_gazebo` package

```bash
cd ~/ras_ws/src
ros2 pkg create p3dx_gazebo --build-type ament_cmake
cd p3dx_gazebo
rm -rf include src
mkdir -p config launch urdf worlds models
```

Final structure:

```text
p3dx_gazebo/
├── CMakeLists.txt
├── package.xml
├── config/bridge_config.yaml        ← topic mappings
├── launch/p3dx_gz.launch.py         ← one command to start everything
├── urdf/p3dx_gz.urdf.xacro          ← robot + Gazebo plugins
├── urdf/robot_material_support.xacro← colors in Gazebo
├── worlds/empty.sdf                 ← simulation world
└── models/                          ← extra Gazebo models (used later)
```

## CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.8)
project(p3dx_gazebo)

find_package(ament_cmake REQUIRED)

install(
  DIRECTORY config launch urdf worlds models
  DESTINATION share/${PROJECT_NAME}/
)

ament_package()
```

> ⚠️ `install(DIRECTORY …)` fails if a folder does not exist. Keep the (empty) `models/` folder — add a `.gitkeep` file inside if you use Git.

## package.xml dependencies

Add before `<export>`:

```xml
<exec_depend>rasbot_description</exec_depend>
<exec_depend>ros_gz_sim</exec_depend>
<exec_depend>ros_gz_bridge</exec_depend>
<exec_depend>robot_state_publisher</exec_depend>
<exec_depend>xacro</exec_depend>
```

---

# 3. Gazebo colors — `robot_material_support.xacro`

Gazebo renders the materials declared inside `<gazebo reference="link">` blocks with full PBR properties (ambient, diffuse, specular, emissive). Create `urdf/robot_material_support.xacro`:

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" >
    <!-- Chassis -->
    <gazebo reference="base_link">
      <visual>
        <material>
          <ambient>0.0 0.0 1.0 1.0</ambient>
          <diffuse>0.0 0.0 1.0 1.0</diffuse>
          <specular>0.1 0.1 0.1 1.0</specular>
          <emissive>0.0 0.0 0.0 1.0</emissive>
        </material>
      </visual>
    </gazebo>
    
</robot>
```

This example paints `base_link` blue. **Complete it**: add one `<gazebo reference="…">` block per link (`top_plate`, `p3dx_left_wheel`, `p3dx_right_wheel`, `p3dx_left_hubcap`, `caster_swivel`, `front_sonar`…) with the colors you prefer.

---

# 4. The simulation robot — `p3dx_gz.urdf.xacro`

We **do not copy** the robot: we include the real description and add only what Gazebo needs.

Create `urdf/p3dx_gz.urdf.xacro`:

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="p3dx">

  <!-- 1. The real robot description (links, joints, meshes) -->
  <xacro:include filename="$(find rasbot_description)/urdf/p3dx.urdf.xacro"/>

  <!-- 2. DiffDrive: listens to cmd_vel, turns the wheels, publishes odometry + TF -->
  <gazebo>
    <plugin filename="gz-sim-diff-drive-system"
            name="gz::sim::systems::DiffDrive">
      <left_joint>p3dx_left_wheel_joint</left_joint>
      <right_joint>p3dx_right_wheel_joint</right_joint>

      <!-- distance between the two wheels: 2 x 0.158 m -->
      <wheel_separation>0.316</wheel_separation>
      <!-- must match the wheel collision cylinder radius -->
      <wheel_radius>0.09</wheel_radius>

      <topic>cmd_vel</topic>

      <odom_topic>odom</odom_topic>
      <frame_id>odom</frame_id>
      <child_frame_id>base_link</child_frame_id>
      <odom_publish_frequency>30</odom_publish_frequency>
      <tf_topic>tf</tf_topic>
    </plugin>
  </gazebo>

  <!-- 3. JointStatePublisher: publishes the angle of every moving joint -->
  <gazebo>
    <plugin filename="gz-sim-joint-state-publisher-system"
            name="gz::sim::systems::JointStatePublisher">
      <topic>joint_states</topic>
      <joint_name>p3dx_left_wheel_joint</joint_name>
      <joint_name>p3dx_right_wheel_joint</joint_name>
      <joint_name>base_caster_swivel_joint</joint_name>
      <joint_name>caster_swivel_wheel_joint</joint_name>
    </plugin>
  </gazebo>

  <!-- 4. Gazebo colors -->
  <xacro:include filename="$(find p3dx_gazebo)/urdf/robot_material_support.xacro"/>

</robot>
```

| DiffDrive parameter | Value | Where it comes from |
|---------------------|-------|---------------------|
| `left_joint` / `right_joint` | `p3dx_left_wheel_joint`… | Joint names in `p3dx_wheels.urdf.xacro` |
| `wheel_separation` | 0.316 m | Wheels at y = ±0.158 |
| `wheel_radius` | 0.09 m | Radius of the wheel collision cylinder |
| `topic` | `cmd_vel` | Velocity input (`gz.msgs.Twist`) |
| `odom_topic`, `tf_topic` | `odom`, `tf` | Odometry output and `odom → base_link` TF |

> ⚠️ Wrong `wheel_radius` / `wheel_separation` = wrong odometry: the robot in Gazebo moves differently from what `/odom` says, and SLAM/Nav2 will suffer. Always take them from the URDF.

---

# 5. The world — `worlds/empty.sdf`

Use the custom‑GUI world of [GUI from Scratch](gui_from_scratch) — it already declares the **Physics, Sensors, UserCommands, SceneBroadcaster, Contact and Imu** systems, which we will need when we add a LiDAR and an IMU later:

```bash
cp ~/gz_ws/sdformat/custom_gui_world.sdf ~/ras_ws/src/p3dx_gazebo/worlds/empty.sdf
```

<details>
<summary><b>📄 Or copy the complete <code>empty.sdf</code> (click to expand)</b></summary>

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="custom_gui_world">

    <physics name="fast" type="ignored">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1.0</real_time_factor>
    </physics>

    <plugin name="gz::sim::systems::Sensors" filename="gz-sim-sensors-system">
      <render_engine>ogre2</render_engine>
    </plugin>

    <plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
    <plugin filename="gz-sim-user-commands-system" name="gz::sim::systems::UserCommands"/>
    <plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>
    <plugin filename="gz-sim-contact-system" name="gz::sim::systems::Contact"/>
    <plugin name="gz::sim::systems::Imu" filename="gz-sim-imu-system"/>

    <scene>
      <ambient>1 1 1 1</ambient>
      <background>0.3 0.7 0.9 1</background>
      <shadows>1</shadows>
      <grid>0</grid>
    </scene>

    <gui fullscreen="0">
      <!-- GUI plugins -->

      <!-- 3D scene -->
      <plugin filename="MinimalScene" name="3D View">
        <gz-gui>
          <title>3D View</title>
          <property type="bool" key="showTitleBar">false</property>
          <property type="string" key="state">docked</property>
        </gz-gui>

        <engine>ogre2</engine>
        <scene>scene</scene>
        <ambient_light>0.4 0.4 0.4</ambient_light>
        <background_color>0.8 0.8 0.8</background_color>
        <camera_pose>-2 0 3 0 0.6 0</camera_pose>
        <horizontal_fov>80</horizontal_fov>
        <view_controller>orbit</view_controller>
      </plugin>

      <!-- Plugins that add functionality to the scene -->
      <plugin filename="EntityContextMenuPlugin" name="Entity context menu">
        <gz-gui>
          <property key="state" type="string">floating</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>
      <plugin filename="GzSceneManager" name="Scene Manager">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>
      <plugin filename="InteractiveViewControl" name="Interactive view control">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>
      <plugin filename="CameraTracking" name="Camera Tracking">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>
      <plugin filename="MarkerManager" name="Marker manager">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>
      <plugin filename="SelectEntities" name="Select Entities">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>

      <plugin filename="Spawn" name="Spawn Entities">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>

      <plugin filename="VisualizationCapabilities" name="Visualization Capabilities">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>

      <!-- World control -->
      <plugin filename="WorldControl" name="World control">
        <gz-gui>
          <title>World control</title>
          <property type="bool" key="showTitleBar">false</property>
          <property type="bool" key="resizable">false</property>
          <property type="double" key="height">72</property>
          <property type="double" key="z">1</property>

          <property type="string" key="state">floating</property>
          <anchors target="3D View">
            <line own="left" target="left"/>
            <line own="bottom" target="bottom"/>
          </anchors>
        </gz-gui>

        <play_pause>true</play_pause>
        <step>true</step>
        <start_paused>true</start_paused>
        <use_event>true</use_event>

      </plugin>

      <!-- World statistics -->
      <plugin filename="WorldStats" name="World stats">
        <gz-gui>
          <title>World stats</title>
          <property type="bool" key="showTitleBar">false</property>
          <property type="bool" key="resizable">false</property>
          <property type="double" key="height">110</property>
          <property type="double" key="width">290</property>
          <property type="double" key="z">1</property>

          <property type="string" key="state">floating</property>
          <anchors target="3D View">
            <line own="right" target="right"/>
            <line own="bottom" target="bottom"/>
          </anchors>
        </gz-gui>

        <sim_time>true</sim_time>
        <real_time>true</real_time>
        <real_time_factor>true</real_time_factor>
        <iterations>true</iterations>
      </plugin>

      <!-- Insert simple shapes -->
      <plugin filename="Shapes" name="Shapes">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="x" type="double">0</property>
          <property key="y" type="double">0</property>
          <property key="width" type="double">250</property>
          <property key="height" type="double">50</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
          <property key="cardBackground" type="string">#666666</property>
        </gz-gui>
      </plugin>

      <!-- Insert lights -->
      <plugin filename="Lights" name="Lights">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="x" type="double">250</property>
          <property key="y" type="double">0</property>
          <property key="width" type="double">150</property>
          <property key="height" type="double">50</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
          <property key="cardBackground" type="string">#666666</property>
        </gz-gui>
      </plugin>

      <!-- Translate / rotate -->
      <plugin filename="TransformControl" name="Transform control">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="x" type="double">0</property>
          <property key="y" type="double">50</property>
          <property key="width" type="double">250</property>
          <property key="height" type="double">50</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
          <property key="cardBackground" type="string">#777777</property>
        </gz-gui>
      </plugin>

      <!-- Screenshot -->
      <plugin filename="Screenshot" name="Screenshot">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="x" type="double">250</property>
          <property key="y" type="double">50</property>
          <property key="width" type="double">50</property>
          <property key="height" type="double">50</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
          <property key="cardBackground" type="string">#777777</property>
        </gz-gui>
      </plugin>

      <!-- Copy/Paste -->
      <plugin filename="CopyPaste" name="CopyPaste">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="x" type="double">300</property>
          <property key="y" type="double">50</property>
          <property key="width" type="double">100</property>
          <property key="height" type="double">50</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
          <property key="cardBackground" type="string">#777777</property>
        </gz-gui>
      </plugin>

      <!-- Entity tree -->
      <plugin filename="EntityTree" name="Entity tree">
        <gz-gui>
          <property type="string" key="state">docked_collapsed</property>
        </gz-gui>
      </plugin>

      <!-- Inspector -->
      <plugin filename="ComponentInspector" name="Component inspector">
        <gz-gui>
          <property type="string" key="state">docked_collapsed</property>
        </gz-gui>
      </plugin>

    </gui>

    <light type="directional" name="sun">
            <cast_shadows>true</cast_shadows>
            <pose>0 0 10 0 0 0</pose>
            <diffuse>0.8 0.8 0.8 1</diffuse>
            <specular>0.2 0.2 0.2 1</specular>
            <attenuation>
                <range>1000</range>
                <constant>0.9</constant>
                <linear>0.01</linear>
                <quadratic>0.001</quadratic>
            </attenuation>
            <direction>-0.5 0.1 -0.9</direction>
        </light>

        <model name="ground_plane">
            <static>true</static>
            <link name="link">
                <collision name="collision">
                <geometry>
                    <plane>
                    <normal>0 0 1</normal>
                    <size>100 100</size>
                    </plane>
                </geometry>
                </collision>
                <visual name="visual">
                <geometry>
                    <plane>
                    <normal>0 0 1</normal>
                    <size>100 100</size>
                    </plane>
                </geometry>
                <material>
                    <ambient>0.8 0.8 0.8 1</ambient>
                    <diffuse>0.8 0.8 0.8 1</diffuse>
                    <specular>0.8 0.8 0.8 1</specular>
                </material>
                </visual>
            </link>
        </model>
  </world>
</sdf>
```

</details>

---

# 6. The bridge configuration — `config/bridge_config.yaml`

Each entry maps **one topic** between the two worlds:

```yaml
# ROS 2 <-> Gazebo topic bridge for the P3DX
# GZ_TO_ROS : Gazebo publishes, ROS 2 subscribes
# ROS_TO_GZ : ROS 2 publishes, Gazebo subscribes

- ros_topic_name: "clock"
  gz_topic_name: "clock"
  ros_type_name: "rosgraph_msgs/msg/Clock"
  gz_type_name: "gz.msgs.Clock"
  direction: GZ_TO_ROS

- ros_topic_name: "joint_states"
  gz_topic_name: "joint_states"
  ros_type_name: "sensor_msgs/msg/JointState"
  gz_type_name: "gz.msgs.Model"
  direction: GZ_TO_ROS

- ros_topic_name: "odom"
  gz_topic_name: "odom"
  ros_type_name: "nav_msgs/msg/Odometry"
  gz_type_name: "gz.msgs.Odometry"
  direction: GZ_TO_ROS

- ros_topic_name: "tf"
  gz_topic_name: "tf"
  ros_type_name: "tf2_msgs/msg/TFMessage"
  gz_type_name: "gz.msgs.Pose_V"
  direction: GZ_TO_ROS

- ros_topic_name: "cmd_vel"
  gz_topic_name: "cmd_vel"
  ros_type_name: "geometry_msgs/msg/Twist"
  gz_type_name: "gz.msgs.Twist"
  direction: ROS_TO_GZ
```

| Topic | Why we need it |
|-------|----------------|
| `clock` | Simulation time. All nodes run with `use_sim_time: true` so their clocks follow Gazebo (pause the simulation → time stops) |
| `joint_states` | Wheel angles → `robot_state_publisher` → wheel TF |
| `odom` | Odometry from DiffDrive |
| `tf` | `odom → base_link` from DiffDrive |
| `cmd_vel` | Velocity commands from ROS 2 to DiffDrive |

> ⚠️ In ROS 2 Jazzy, `teleop_twist_keyboard` and Nav2 publish **`geometry_msgs/msg/Twist`** by default. If you bridge `cmd_vel` as `TwistStamped`, the types do not match and the robot will not move.

The complete list of supported type pairs: https://github.com/gazebosim/ros_gz/tree/jazzy/ros_gz_bridge

---

# 7. The launch file — `launch/p3dx_gz.launch.py`

```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import (AppendEnvironmentVariable, DeclareLaunchArgument,
                            IncludeLaunchDescription)
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.actions import Node
from xacro import process_file

ARGUMENTS = [
    DeclareLaunchArgument('world_name', default_value='empty.sdf',
                          description='World file inside p3dx_gazebo/worlds'),
    DeclareLaunchArgument('initial_pose_x', default_value='0.0'),
    DeclareLaunchArgument('initial_pose_y', default_value='0.0'),
    DeclareLaunchArgument('initial_pose_z', default_value='0.1'),
    DeclareLaunchArgument('initial_pose_yaw', default_value='0.0'),
    DeclareLaunchArgument('use_sim_time', default_value='true'),
    DeclareLaunchArgument('entity', default_value='p3dx',
                          description='Name of the robot inside Gazebo'),
]


def get_robot_description():
    """Run xacro and return the URDF as a string."""
    pkg_p3dx_gazebo = get_package_share_directory('p3dx_gazebo')
    pkg_description = get_package_share_directory('rasbot_description')
    xacro_file = os.path.join(pkg_p3dx_gazebo, 'urdf', 'p3dx_gz.urdf.xacro')
    robot_desc = process_file(xacro_file).toprettyxml(indent='  ')
    # Gazebo does not understand package:// URIs -> use absolute file:// paths
    return robot_desc.replace('package://rasbot_description/',
                              f'file://{pkg_description}/')


def generate_launch_description():
    pkg_ros_gz_sim = get_package_share_directory('ros_gz_sim')
    pkg_p3dx_gazebo = get_package_share_directory('p3dx_gazebo')

    world_path = PathJoinSubstitution(
        [pkg_p3dx_gazebo, 'worlds', LaunchConfiguration('world_name')])
    bridge_config = os.path.join(pkg_p3dx_gazebo, 'config', 'bridge_config.yaml')
    use_sim_time = LaunchConfiguration('use_sim_time')

    ld = LaunchDescription(ARGUMENTS)

    # 1. Let Gazebo find the models stored in p3dx_gazebo/models (model://...)
    ld.add_action(AppendEnvironmentVariable(
        'GZ_SIM_RESOURCE_PATH', os.path.join(pkg_p3dx_gazebo, 'models')))

    # 2. Start Gazebo Sim with the selected world (-r = run immediately)
    ld.add_action(IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(pkg_ros_gz_sim, 'launch', 'gz_sim.launch.py')),
        launch_arguments={
            'gz_args': ['-r ', world_path],
            'on_exit_shutdown': 'True',
        }.items(),
    ))

    # 3. robot_state_publisher: publishes /robot_description and the TF of
    #    every joint (fixed joints + wheels using /joint_states)
    ld.add_action(Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        name='robot_state_publisher',
        output='screen',
        parameters=[{
            'use_sim_time': use_sim_time,
            'robot_description': get_robot_description(),
        }],
    ))

    # 4. Spawn the robot in Gazebo reading /robot_description
    ld.add_action(Node(
        package='ros_gz_sim',
        executable='create',
        output='screen',
        arguments=[
            '-name', LaunchConfiguration('entity'),
            '-topic', 'robot_description',
            '-x', LaunchConfiguration('initial_pose_x'),
            '-y', LaunchConfiguration('initial_pose_y'),
            '-z', LaunchConfiguration('initial_pose_z'),
            '-Y', LaunchConfiguration('initial_pose_yaw'),
        ],
    ))

    # 5. ros_gz_bridge: connects Gazebo topics <-> ROS 2 topics
    ld.add_action(Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        name='ros_gz_bridge',
        output='screen',
        parameters=[{'config_file': bridge_config,
                     'use_sim_time': use_sim_time}],
    ))

    return ld
```

What each block does:

| Step | Action |
|------|--------|
| 1 | Adds `p3dx_gazebo/models` to `GZ_SIM_RESOURCE_PATH` so worlds can use `model://` (needed in the SLAM module) |
| 2 | Starts Gazebo (`ros_gz_sim/gz_sim.launch.py`) with the chosen world; `-r` = run immediately |
| 3 | `robot_state_publisher` publishes `/robot_description` and the TF of all joints |
| 4 | `ros_gz_sim create` reads `/robot_description` and **spawns** the robot at the initial pose |
| 5 | `parameter_bridge` loads `bridge_config.yaml` |

`get_robot_description()` runs xacro in Python and replaces `package://rasbot_description/` by an absolute `file://` path, so Gazebo can always find the meshes.

---

# 8. Build and run

```bash
cd ~/ras_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch p3dx_gazebo p3dx_gz.launch.py
```

Useful launch arguments:

```bash
ros2 launch p3dx_gazebo p3dx_gz.launch.py initial_pose_x:=1.0 initial_pose_yaw:=1.57
ros2 launch p3dx_gazebo p3dx_gz.launch.py world_name:=my_world.sdf   # any file in worlds/
```

## 8.1 Check the topics

```bash
ros2 topic list
```

✅ **Checkpoint** — you must see at least:

```text
/clock  /cmd_vel  /joint_states  /odom  /robot_description  /tf  /tf_static
```

## 8.2 Drive it

**Option A — keyboard** (new terminal, keep it focused):

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

`i` forward, `,` backward, `j`/`l` turn, `k` stop, `q`/`z` change speed.

**Option B — one command**:

```bash
ros2 topic pub -r 10 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.3}, angular: {z: 0.3}}"
```

> ⚠️ DiffDrive keeps applying the **last command it received**. When you stop `ros2 topic pub` (Ctrl+C) the robot keeps moving! Send a zero command to stop it: `ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{}"`.

✅ **Checkpoint**

```bash
ros2 topic echo /odom --field pose.pose.position     # x grows while driving forward
ros2 run tf2_ros tf2_echo odom base_link             # same information as TF
```

(We measured: 0.3 m/s for ~4 s → `/odom` x ≈ 1.2 m.)

## 8.3 See it in RViz2

```bash
rviz2 --ros-args -p use_sim_time:=true
```

- **Fixed Frame**: `odom`
- Add **RobotModel** → *Description Topic* = `/robot_description`
- Add **TF**
- Add **Odometry** → topic `/odom` (draws arrows along the path)

Drive the robot: the RViz model moves exactly like the Gazebo one, wheels included.

---

# 9. Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| Robot does not appear in Gazebo | Look for `create` errors in the terminal; check `ros2 topic echo /robot_description --once` is not empty |
| Robot is white / has no meshes | Meshes missing in `rasbot_description/meshes/p3dx` or package not rebuilt |
| Robot does not move | `ros2 topic info /cmd_vel` must show the bridge as subscriber; check the type is `Twist`; is the simulation paused? |
| RViz: "No transform from … to odom" | `/tf` not bridged, or RViz not using sim time |
| Wheels not shown moving in RViz | `/joint_states` missing → check JointStatePublisher joint names |
| Warnings about time jumping back | Some node without `use_sim_time:=true` |

More in [Troubleshooting](Troubleshooting).

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 Gazebo Activity](gazebo_activity) | [4 · ROS 2 ↔ Gazebo](ros_gz_bridge) | [📝 Bridge Activity](gz-activity) |
