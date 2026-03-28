# ROS 2 + Gazebo Sim Integration (P3DX)

This module teaches how to integrate the Pioneer 3‑DX robot with Gazebo Sim using ROS 2 and the official ros_gz_bridge.  
By the end of this lesson, you will be able to:

- load a robot into Gazebo Sim  
- connect Gazebo topics to ROS 2 topics  
- publish velocity commands from ROS 2  
- receive odometry, joint states, and TF from Gazebo  
- launch a complete simulation using a single launch file  

------------------------------------------------------------

# 1. What is ros_gz_bridge?

ros_gz_bridge is the communication layer between:

- Gazebo Sim (GZ Transport)  
- ROS 2 (rclcpp / rclpy)  

It translates messages between:

- gz.msgs.*  
- ros_msgs/*  

This allows ROS 2 nodes to:

- receive /odom  
- receive /joint_states  
- receive /tf  
- send /cmd_vel  
- read sensor data  

Official repository:  
https://github.com/gazebosim/ros_gz

------------------------------------------------------------

# 2. The P3DX Robot Description

The robot description already exists in your workspace:

rasbot_description/

It contains the following xacro files:

- p3dx_base.urdf.xacro  
- p3dx_wheels.urdf.xacro  
- p3dx_sonars.urdf.xacro  
- p3dx_caster.urdf.xacro  
- p3dx_materials.urdf.xacro  
- p3dx.urdf.xacro  

These files define:

- links  
- joints  
- sensors  
- geometry  
- materials  

This is the real robot description.  
Now we will create the simulation version.

------------------------------------------------------------

# 3. Creating the p3dx_gazebo Package

Create a new package:

```bash
ros2 pkg create p3dx_gazebo --build-type ament_cmake
```

Folder structure:

```text
p3dx_gazebo
    └──config
        └──bridge_config.yaml
    └──launch
        └──p3dx_gz.launch.py
    └──urdf
        └──p3dx_gz.urdf.xacro
        └──robot_material_support.xacro
    └──worlds
        └──empty.sdf
    └──CMakeLists.txt
```

CMakeLists.txt:

```text
cmake_minimum_required(VERSION 3.8)
project(p3dx_gazebo)

find_package(ament_cmake REQUIRED)
find_package(gz-cmake3 REQUIRED)

gz_find_package(gz-plugin2 REQUIRED COMPONENTS register)
set(GZ_PLUGIN_VER ${gz-plugin2_VERSION_MAJOR})

gz_find_package(gz-sim8 REQUIRED)
set(GZ_SIM_VER ${gz-sim8_VERSION_MAJOR})

install(
  DIRECTORY
    config
    launch
    urdf
    worlds
  DESTINATION
    share/${PROJECT_NAME}/
)

ament_package()
```
------------------------------------------------------------

# 4. Creating robot_material_support.xacro

This file defines the materials and colors for each link of the P3DX.

You must assign:

- base color  
- wheel color  
- sonar color  
- caster color  

This ensures the robot looks correct in Gazebo.

You must complete the color, this is an example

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

------------------------------------------------------------

# 5. Creating p3dx_gz.urdf.xacro

This is the simulation URDF.  
It includes:

- the real robot  
- Gazebo plugins  
- DiffDrive  
- JointStatePublisher  
- materials  

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="p3dx">

    <xacro:include filename="$(find rasbot_description)/urdf/p3dx.urdf.xacro"/>

    <gazebo>
        <plugin filename="gz-sim-diff-drive-system"
                name="gz::sim::systems::DiffDrive">

            <left_joint>p3dx_left_wheel_joint</left_joint>
            <right_joint>p3dx_right_wheel_joint</right_joint>

            <wheel_separation>0.3</wheel_separation>
            <wheel_radius>0.09</wheel_radius>

            <topic>cmd_vel</topic>

            <odom_topic>odom</odom_topic>
            <frame_id>odom</frame_id>
            <child_frame_id>base_link</child_frame_id>
            <odom_publish_frequency>30</odom_publish_frequency>

            <tf_topic>/tf</tf_topic>
        </plugin>
    </gazebo>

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

    <xacro:include filename="$(find p3dx_gazebo)/urdf/robot_material_support.xacro"/>

</robot>
```
------------------------------------------------------------

# 6. Creating the Empty World

Inside worlds/empty.sdf, paste the world you provided (the full GUI world).

This world includes:

- physics  
- sensors system  
- GUI  
- ground plane  
- sun  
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
------------------------------------------------------------

# 7. Creating bridge_config.yaml

This file defines the ROS ↔ GZ topic mappings.

```yaml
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
  ros_type_name: "geometry_msgs/msg/TwistStamped"
  gz_type_name: "gz.msgs.Twist"
  direction: ROS_TO_GZ
```
------------------------------------------------------------

# 8. Creating the Launch File p3dx_gz.launch.py

This launch file:

- loads arguments  
- loads the world  
- loads the robot description  
- spawns the robot  
- starts the bridge  
- starts robot_state_publisher  

imports:
```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import (AppendEnvironmentVariable, DeclareLaunchArgument, SetEnvironmentVariable,
                            IncludeLaunchDescription, SetLaunchConfiguration)
from launch.conditions import IfCondition
from launch.substitutions import PathJoinSubstitution, LaunchConfiguration, TextSubstitution
from launch_ros.actions import Node
from launch.launch_description_sources import PythonLaunchDescriptionSource
from xacro import process_file
from nav2_common.launch import ReplaceString
```

------------------------------------------------------------

## 8.1 Launch Arguments

```python
ARGUMENTS = [
    DeclareLaunchArgument('world_name', default_value='empty.sdf'),
    DeclareLaunchArgument('ros_bridge', default_value='True'),
    DeclareLaunchArgument('initial_pose_x', default_value='0.5'),
    DeclareLaunchArgument('initial_pose_y', default_value='0.0'),
    DeclareLaunchArgument('initial_pose_z', default_value='0.1'),
    DeclareLaunchArgument('initial_pose_yaw', default_value='0.0'),
    DeclareLaunchArgument('robot_description_topic', default_value='robot_description'),
    DeclareLaunchArgument('rsp_frequency', default_value='30.0'),
    DeclareLaunchArgument('use_sim_time', default_value='true'),
    DeclareLaunchArgument('entity', default_value='rasbot'),
]
```
------------------------------------------------------------

## 8.2 Loading the Robot Description

```python
def get_robot_description():
    pkg_p3dx_gazebo = get_package_share_directory('p3dx_gazebo')
    pkg_p3dx_description = get_package_share_directory('rasbot_description')
    robot_description_path = os.path.join(pkg_p3dx_gazebo, 'urdf', 'p3dx_gz.urdf.xacro')
    mappings = {}
    robot_description_config = process_file(robot_description_path, mappings=mappings)
    robot_desc = robot_description_config.toprettyxml(indent='  ')
    robot_desc = robot_desc.replace(
        'package://rasbot_description/', f'file://{pkg_p3dx_description}/'
    )
    return robot_desc
```
------------------------------------------------------------

## 8.3 Launching Gazebo
```python
ld.add_action(
    IncludeLaunchDescription(
        PythonLaunchDescriptionSource(gz_launch_path),
        launch_arguments={
            'gz_args': [world_path],
            'on_exit_shutdown': 'True'
        }.items(),
    ),
)
```
------------------------------------------------------------

## 8.4 Clock Bridge

```python
ld.add_action(
    Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        arguments=['/clock@rosgraph_msgs/msg/Clock[ignition.msgs.Clock'],
        output='screen',
        namespace='p3dx_gz_sim',
        condition=IfCondition(ros_bridge),
    ),
)
```
------------------------------------------------------------

## 8.5 Robot State Publisher

```python
ld.add_action(
    Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        name='robot_state_publisher',
        output='both',
        parameters=[
            {
                'use_sim_time': use_sim_time,
                'publish_frequency':  rsp_frequency,
                'robot_description': get_robot_description(),
            }
        ],
        remappings=[
            ('/tf', 'tf'),
            ('/tf_static', 'tf_static'),
        ],
    ),
)
```
------------------------------------------------------------

## 8.6 Spawning the Robot

```
entity = LaunchConfiguration('entity')
initial_pose_x = LaunchConfiguration('initial_pose_x')
initial_pose_y = LaunchConfiguration('initial_pose_y')
initial_pose_z = LaunchConfiguration('initial_pose_z')
initial_pose_yaw = LaunchConfiguration('initial_pose_yaw')
robot_description_topic = LaunchConfiguration('robot_description_topic')

ld.add_action(
    Node(
        package='ros_gz_sim',
        executable='create',
        arguments=[
            '-name', entity,
            '-topic', robot_description_topic,
            '-x', initial_pose_x,
            '-y', initial_pose_y,
            '-z', initial_pose_z,
            '-R', '0',
            '-P', '0',
            '-Y', initial_pose_yaw,
        ],
        output='screen',
    )
)
```
------------------------------------------------------------

## 8.7 Full Bridge

```python
bridge_config = ReplaceString(
    source_file=bridge_config_file_path,
    replacements={'<entity>': entity},
)

ld.add_action(
    Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        output='screen',
        parameters=[{
            'config_file': bridge_config
        }],
    )
)

return ld
```
## 8.8 Launch File
```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import (AppendEnvironmentVariable, DeclareLaunchArgument, SetEnvironmentVariable,
                            IncludeLaunchDescription, SetLaunchConfiguration)
from launch.conditions import IfCondition
from launch.substitutions import PathJoinSubstitution, LaunchConfiguration, TextSubstitution
from launch_ros.actions import Node
from launch.launch_description_sources import PythonLaunchDescriptionSource
from xacro import process_file
from nav2_common.launch import ReplaceString

ARGUMENTS = [
    DeclareLaunchArgument('world_name', default_value='empty.sdf'),
    DeclareLaunchArgument('ros_bridge', default_value='True'),
    DeclareLaunchArgument('initial_pose_x', default_value='0.5'),
    DeclareLaunchArgument('initial_pose_y', default_value='0.0'),
    DeclareLaunchArgument('initial_pose_z', default_value='0.1'),
    DeclareLaunchArgument('initial_pose_yaw', default_value='0.0'),
    DeclareLaunchArgument('robot_description_topic', default_value='robot_description'),
    DeclareLaunchArgument('rsp_frequency', default_value='30.0'),
    DeclareLaunchArgument('use_sim_time', default_value='true'),
    DeclareLaunchArgument('entity', default_value='rasbot'),
]


def get_robot_description():
    pkg_p3dx_gazebo = get_package_share_directory('p3dx_gazebo')
    pkg_p3dx_description = get_package_share_directory('rasbot_description')
    robot_description_path = os.path.join(pkg_p3dx_gazebo, 'urdf', 'p3dx_gz.urdf.xacro')
    mappings = {}
    robot_description_config = process_file(robot_description_path, mappings=mappings)
    robot_desc = robot_description_config.toprettyxml(indent='  ')
    robot_desc = robot_desc.replace(
        'package://rasbot_description/', f'file://{pkg_p3dx_description}/'
    )
    return robot_desc


def generate_launch_description():
    ld = LaunchDescription(ARGUMENTS)
    pkg_ros_gz_sim = get_package_share_directory('ros_gz_sim')
    pkg_p3dx_gazebo = get_package_share_directory('p3dx_gazebo')
    gz_launch_path = PathJoinSubstitution([pkg_ros_gz_sim, 'launch', 'gz_sim.launch.py'])
    world_name = LaunchConfiguration('world_name')
    ros_bridge = LaunchConfiguration('ros_bridge')
    world_path = PathJoinSubstitution([pkg_p3dx_gazebo,'worlds',world_name])
    bridge_config_file_path = os.path.join(pkg_p3dx_gazebo, 'config', 'bridge_config.yaml')

    ld.add_action(
        IncludeLaunchDescription(
            PythonLaunchDescriptionSource(gz_launch_path),
            launch_arguments={
                'gz_args': [world_path],
                'on_exit_shutdown': 'True'
            }.items(),
        ),
    )

    ld.add_action(
        Node(
            package='ros_gz_bridge',
            executable='parameter_bridge',
            arguments=['/clock@rosgraph_msgs/msg/Clock[ignition.msgs.Clock'],
            output='screen',
            namespace='p3dx_gz_sim',
            condition=IfCondition(ros_bridge),
        ),
    )

    use_sim_time = LaunchConfiguration('use_sim_time')
    rsp_frequency = LaunchConfiguration('rsp_frequency')

    ld.add_action(
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            name='robot_state_publisher',
            output='both',
            parameters=[
                {
                    'use_sim_time': use_sim_time,
                    'publish_frequency':  rsp_frequency,
                    'robot_description': get_robot_description(),
                }
            ],
            remappings=[
                ('/tf', 'tf'),
                ('/tf_static', 'tf_static'),
            ],
        ),
    )


    entity = LaunchConfiguration('entity')
    initial_pose_x = LaunchConfiguration('initial_pose_x')
    initial_pose_y = LaunchConfiguration('initial_pose_y')
    initial_pose_z = LaunchConfiguration('initial_pose_z')
    initial_pose_yaw = LaunchConfiguration('initial_pose_yaw')
    robot_description_topic = LaunchConfiguration('robot_description_topic')

    ld.add_action(
        Node(
            package='ros_gz_sim',
            executable='create',
            arguments=[
                '-name', entity,
                '-topic', robot_description_topic,
                '-x', initial_pose_x,
                '-y', initial_pose_y,
                '-z', initial_pose_z,
                '-R', '0',
                '-P', '0',
                '-Y', initial_pose_yaw,
            ],
            output='screen',
        )
    )

    bridge_config = ReplaceString(
        source_file=bridge_config_file_path,
        replacements={'<entity>': entity},
    )

    ld.add_action(
        Node(
            package='ros_gz_bridge',
            executable='parameter_bridge',
            output='screen',
            parameters=[{
                'config_file': bridge_config
            }],
        )
    )

    return ld
```
------------------------------------------------------------

# 9. Running the Simulation
```bash
colcon build  
source install/setup.bash  
ros2 launch p3dx_gazebo p3dx_gz.launch.py  
```

You should now see:

- the P3DX robot in Gazebo  
- /joint_states being published  
- /odom being published  
- /tf being published  
- /cmd_vel controlling the robot  

------------------------------------------------------------
## Navigation

- [Back to Home](Home)  
- [Next: Activity](gz-activity)
