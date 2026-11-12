🏠 [Home](Home) › [9 · ros2_control](ros2_control_overview) › **Example: P3DX Diff Drive**

# Example 2: Differential Drive with `diff_drive_controller` (P3DX)

In the [bridge module](ros_gz_bridge) the P3DX was driven by Gazebo's `DiffDrive` plugin. Now we replace it with ros2_control's **`diff_drive_controller`** — the controller you would use on a real mobile base — and run the **same controller** in two ways: in Gazebo and on a **mock robot** without any simulator.

![P3DX driven by diff_drive_controller](images/ros2_control/p3dx_diff_drive.png)

```mermaid
flowchart LR
    T["teleop / your node<br/>TwistStamped"] -- "/diff_drive_controller/cmd_vel" --> DD["diff_drive_controller"]
    DD -- "left/right wheel<br/>velocity commands" --> HW["hardware plugin<br/>Gazebo · mock · real"]
    HW -- "wheel position/velocity<br/>states" --> DD
    HW --> JSB["joint_state_broadcaster"] -- "/joint_states" --> RSP["robot_state_publisher"]
    DD -- "/diff_drive_controller/odom<br/>+ TF odom → base_link" --> OUT["RViz, SLAM, Nav2"]
```

---

## 1. What changes compared with `p3dx_gazebo`

| | `p3dx_gazebo` (Gazebo plugins) | `p3dx_ros2_control` (this page) |
|---|---|---|
| Wheels moved by | `gz-sim-diff-drive-system` | `diff_drive_controller` |
| Joint states by | `gz-sim-joint-state-publisher-system` | `joint_state_broadcaster` |
| Velocity input | `/cmd_vel` (`Twist`) through the bridge | `/diff_drive_controller/cmd_vel` (**`TwistStamped`**), native ROS 2 |
| Odometry | `/odom` through the bridge | `/diff_drive_controller/odom` + TF, native ROS 2 |
| Bridge needed for | clock, odom, tf, joint_states, cmd_vel, scan | **only** clock and scan |
| Safety timeout | no (keeps the last command forever) | `cmd_vel_timeout` stops the robot |
| Runs on the real robot | no | yes (change the hardware plugin) |

The robot description (`rasbot_description`) is **not modified**.

---

## 2. Package `p3dx_ros2_control`

```text
p3dx_ros2_control/
├── config/
│   ├── p3dx_controllers.yaml     ← controller_manager + diff_drive_controller
│   └── p3dx_odom.rviz
├── launch/
│   ├── p3dx_ros2_control.launch.py   ← Gazebo
│   └── p3dx_mock.launch.py           ← no simulator (mock hardware)
├── scripts/square_drive.py           ← drives a 1 m square with TwistStamped
└── urdf/p3dx_ros2_control.urdf.xacro
```

Get it from the course repository; it depends on `rasbot_description` and `p3dx_gazebo` (worlds + colors):

```bash
cd ~/ras_ws && colcon build --symlink-install --packages-select p3dx_ros2_control
source install/setup.bash
```

---

## 3. The URDF: `p3dx_ros2_control.urdf.xacro`

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="p3dx">

  <!-- true: fake hardware without simulator (mock_components), false: Gazebo -->
  <xacro:arg name="use_mock_hardware" default="false"/>

  <!-- 1. The robot itself (links, joints, meshes): unchanged -->
  <xacro:include filename="$(find rasbot_description)/urdf/p3dx.urdf.xacro"/>

  <!-- 2. ros2_control: which joints the hardware exposes and how -->
  <ros2_control name="P3DXSystem" type="system">
    <hardware>
      <!-- The ONLY line that changes between simulation, mock and the real robot:
           it names the hardware plugin (on a real P3DX: the driver of its motor board). -->
      <xacro:if value="$(arg use_mock_hardware)">
        <plugin>mock_components/GenericSystem</plugin>
        <param name="calculate_dynamics">true</param>  <!-- integrate velocity -> position -->
      </xacro:if>
      <xacro:unless value="$(arg use_mock_hardware)">
        <plugin>gz_ros2_control/GazeboSimSystem</plugin>
      </xacro:unless>
    </hardware>

    <!-- Drive wheels: we COMMAND velocity and READ position + velocity -->
    <joint name="p3dx_left_wheel_joint">
      <command_interface name="velocity">
        <param name="min">-10</param>
        <param name="max">10</param>
      </command_interface>
      <state_interface name="position"/>
      <state_interface name="velocity"/>
    </joint>
    <joint name="p3dx_right_wheel_joint">
      <command_interface name="velocity">
        <param name="min">-10</param>
        <param name="max">10</param>
      </command_interface>
      <state_interface name="position"/>
      <state_interface name="velocity"/>
    </joint>

    <!-- Passive caster joints: state only (so joint_state_broadcaster publishes
         them and robot_state_publisher can compute their TF) -->
    <joint name="base_caster_swivel_joint">
      <state_interface name="position"/>
      <state_interface name="velocity"/>
    </joint>
    <joint name="caster_swivel_wheel_joint">
      <state_interface name="position"/>
      <state_interface name="velocity"/>
    </joint>
  </ros2_control>

  <!-- 3. The Gazebo plugin that runs the controller_manager INSIDE the simulator -->
  <gazebo>
    <plugin filename="gz_ros2_control-system" name="gz_ros2_control::GazeboSimROS2ControlPlugin">
      <parameters>$(find p3dx_ros2_control)/config/p3dx_controllers.yaml</parameters>
    </plugin>
  </gazebo>

  <!-- 4. LiDAR (same as the SLAM module) so the robot can map/navigate -->
  <gazebo reference="rplidar_link">
    <sensor name="rplidar_sensor" type="gpu_lidar">
      <gz_frame_id>rplidar_link</gz_frame_id>
      <always_on>true</always_on>
      <visualize>true</visualize>
      <update_rate>10</update_rate>
      <topic>scan</topic>
      <lidar>
        <scan>
          <horizontal>
            <samples>360</samples>
            <resolution>1</resolution>
            <min_angle>-3.14159</min_angle>
            <max_angle>3.14159</max_angle>
          </horizontal>
        </scan>
        <range>
          <min>0.20</min>
          <max>12.0</max>
          <resolution>0.01</resolution>
        </range>
      </lidar>
    </sensor>
  </gazebo>

  <!-- 5. Gazebo colors -->
  <xacro:include filename="$(find p3dx_gazebo)/urdf/robot_material_support.xacro"/>

</robot>
```

| Part | Why |
|------|-----|
| `use_mock_hardware` arg | One file for simulation and mock: only the `<plugin>` line changes |
| Wheels: `command velocity` + `state position, velocity` | Exactly what `diff_drive_controller` needs |
| Casters: state only | Not commanded, but `joint_state_broadcaster` publishes them so their TF exists |
| `gz_ros2_control-system` | Creates the controller_manager inside Gazebo with our YAML |

> ⚠️ A joint that is **not** in the `<ros2_control>` block is not in `/joint_states` → `robot_state_publisher` cannot publish its TF → RViz shows errors for those links. Passive joints still need state interfaces.

---

## 4. Controllers: `config/p3dx_controllers.yaml`

```yaml
# =============================================================================
# P3DX controllers for ros2_control
# =============================================================================
controller_manager:
  ros__parameters:
    update_rate: 100  # Hz

    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster

    diff_drive_controller:
      type: diff_drive_controller/DiffDriveController


diff_drive_controller:
  ros__parameters:
    # --- Kinematics: the same numbers as the URDF -----------------------------
    left_wheel_names: ["p3dx_left_wheel_joint"]
    right_wheel_names: ["p3dx_right_wheel_joint"]
    wheel_separation: 0.316       # 2 x 0.158 m
    wheel_radius: 0.09            # wheel collision radius

    # --- Odometry ---------------------------------------------------------------
    odom_frame_id: odom
    base_frame_id: base_link
    enable_odom_tf: true          # publish odom -> base_link on /tf
    publish_rate: 50.0            # Hz
    open_loop: false              # compute odometry from wheel feedback
    position_feedback: false      # use the wheel VELOCITY state for odometry
    pose_covariance_diagonal: [0.001, 0.001, 0.001, 0.001, 0.001, 0.01]
    twist_covariance_diagonal: [0.001, 0.001, 0.001, 0.001, 0.001, 0.01]

    # --- Command ----------------------------------------------------------------
    cmd_vel_timeout: 0.5          # s: stop if no command arrives (safety!)

    # --- Limits applied to the incoming command ---------------------------------
    linear.x.max_velocity: 0.8
    linear.x.min_velocity: -0.8
    linear.x.max_acceleration: 1.0
    linear.x.min_acceleration: -1.0
    angular.z.max_velocity: 2.0
    angular.z.min_velocity: -2.0
    angular.z.max_acceleration: 3.0
    angular.z.min_acceleration: -3.0
```

| Parameter | Value | Comes from |
|-----------|-------|------------|
| `left_wheel_names` / `right_wheel_names` | lists | Joint names in the URDF. **Lists**: a skid‑steer robot puts 2 wheels per side |
| `wheel_separation` | 0.316 | Distance between wheels (2 × 0.158) |
| `wheel_radius` | 0.09 | Wheel collision radius |
| `enable_odom_tf` | true | The controller publishes `odom → base_link` |
| `cmd_vel_timeout` | 0.5 s | If no command arrives for 0.5 s the robot stops |
| `linear.x.*`, `angular.z.*` | limits | Velocity/acceleration limits applied to every command |
| `wheel_separation_multiplier`, `left/right_wheel_radius_multiplier` | (default 1.0) | Calibration factors to correct odometry |

---

## 5. Run it in Gazebo

```bash
ros2 launch p3dx_ros2_control p3dx_ros2_control.launch.py
# or inside the arena of the SLAM module:
ros2 launch p3dx_ros2_control p3dx_ros2_control.launch.py world_name:=turtlebot3_world.sdf x:=-2.0 y:=-0.5
```

<details>
<summary><b>📄 p3dx_ros2_control.launch.py (click to expand)</b></summary>

```python
"""Pioneer 3-DX in Gazebo driven by ros2_control's diff_drive_controller.

    ros2 launch p3dx_ros2_control p3dx_ros2_control.launch.py
    ros2 launch p3dx_ros2_control p3dx_ros2_control.launch.py world_name:=turtlebot3_world.sdf x:=-2.0 y:=-0.5

Compared with p3dx_gazebo/p3dx_gz.launch.py:
  - there is NO DiffDrive / JointStatePublisher Gazebo plugin and no odom/tf/cmd_vel bridge:
    gz_ros2_control runs a controller_manager inside Gazebo and the controllers talk ROS 2 directly.
  - only /clock and /scan still go through ros_gz_bridge (sensors are not part of ros2_control here).
"""
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import (AppendEnvironmentVariable, DeclareLaunchArgument,
                            IncludeLaunchDescription, RegisterEventHandler)
from launch.event_handlers import OnProcessExit
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.actions import Node
from xacro import process_file

ARGUMENTS = [
    DeclareLaunchArgument('world_name', default_value='empty.sdf',
                          description='World file inside p3dx_gazebo/worlds'),
    DeclareLaunchArgument('entity', default_value='p3dx'),
    DeclareLaunchArgument('x', default_value='0.0'),
    DeclareLaunchArgument('y', default_value='0.0'),
    DeclareLaunchArgument('z', default_value='0.1'),
    DeclareLaunchArgument('yaw', default_value='0.0'),
]


def robot_description():
    pkg_description = get_package_share_directory('rasbot_description')
    xacro_file = os.path.join(get_package_share_directory('p3dx_ros2_control'),
                              'urdf', 'p3dx_ros2_control.urdf.xacro')
    urdf = process_file(xacro_file).toprettyxml(indent='  ')
    return urdf.replace('package://rasbot_description/', f'file://{pkg_description}/')


def generate_launch_description():
    pkg_p3dx_gazebo = get_package_share_directory('p3dx_gazebo')

    # 1. Gazebo, RUNNING (-r): the controller_manager only updates while the simulation runs
    gazebo = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(os.path.join(
            get_package_share_directory('ros_gz_sim'), 'launch', 'gz_sim.launch.py')),
        launch_arguments={
            'gz_args': ['-r ', PathJoinSubstitution(
                [pkg_p3dx_gazebo, 'worlds', LaunchConfiguration('world_name')])],
            'on_exit_shutdown': 'true',
        }.items(),
    )

    # 2. Only the clock and the LiDAR need the bridge now
    bridge = Node(
        package='ros_gz_bridge', executable='parameter_bridge', name='ros_gz_bridge',
        arguments=['/clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock',
                   '/scan@sensor_msgs/msg/LaserScan[gz.msgs.LaserScan'],
        output='screen',
    )

    # 3. robot_state_publisher
    rsp = Node(
        package='robot_state_publisher', executable='robot_state_publisher', output='screen',
        parameters=[{'use_sim_time': True, 'robot_description': robot_description()}],
    )

    # 4. Spawn
    spawn = Node(
        package='ros_gz_sim', executable='create', output='screen',
        arguments=['-name', LaunchConfiguration('entity'), '-topic', 'robot_description',
                   '-x', LaunchConfiguration('x'), '-y', LaunchConfiguration('y'),
                   '-z', LaunchConfiguration('z'), '-Y', LaunchConfiguration('yaw')],
    )

    # 5. Controllers: broadcaster first, then the diff drive controller
    jsb_spawner = Node(package='controller_manager', executable='spawner',
                       arguments=['joint_state_broadcaster'], output='screen')
    diff_spawner = Node(package='controller_manager', executable='spawner',
                        arguments=['diff_drive_controller'], output='screen')

    return LaunchDescription(ARGUMENTS + [
        AppendEnvironmentVariable('GZ_SIM_RESOURCE_PATH', os.path.join(pkg_p3dx_gazebo, 'models')),
        gazebo, bridge, rsp, spawn,
        RegisterEventHandler(OnProcessExit(target_action=spawn, on_exit=[jsb_spawner])),
        RegisterEventHandler(OnProcessExit(target_action=jsb_spawner, on_exit=[diff_spawner])),
    ])
```

</details>

✅ **Checkpoint**

```bash
ros2 control list_controllers
#   diff_drive_controller   diff_drive_controller/DiffDriveController      active
#   joint_state_broadcaster joint_state_broadcaster/JointStateBroadcaster  active
ros2 topic type /diff_drive_controller/cmd_vel      # geometry_msgs/msg/TwistStamped
ros2 run tf2_ros tf2_echo odom base_link
```

### Drive with the keyboard

`teleop_twist_keyboard` publishes `Twist` on `/cmd_vel` by default. Make it publish **stamped** messages on the controller topic:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args \
  -p stamped:=true -r cmd_vel:=/diff_drive_controller/cmd_vel
```

> ⚠️ **The #1 mistake with `diff_drive_controller` in Jazzy:** publishing `Twist` instead of `TwistStamped`, or on `/cmd_vel` instead of `/diff_drive_controller/cmd_vel`. The robot simply does not move — check with `ros2 topic info /diff_drive_controller/cmd_vel -v`.

### Drive a square from Python

```bash
ros2 run p3dx_ros2_control square_drive.py
```

<details>
<summary><b>📄 square_drive.py (click to expand)</b></summary>

```python
#!/usr/bin/env python3
"""Drive a 1 m square (open loop) by publishing TwistStamped to the diff_drive_controller.

    ros2 run p3dx_ros2_control square_drive.py
    ros2 run p3dx_ros2_control square_drive.py --ros-args -p side:=2.0 -p speed:=0.3

At the end it prints where the controller's odometry thinks the robot is.
"""
import math

import rclpy
from geometry_msgs.msg import TwistStamped
from nav_msgs.msg import Odometry
from rclpy.node import Node


class SquareDrive(Node):

    def __init__(self):
        super().__init__('square_drive')
        self.side = self.declare_parameter('side', 1.0).value
        self.speed = self.declare_parameter('speed', 0.25).value
        self.turn_speed = self.declare_parameter('turn_speed', 0.5).value
        # In ROS 2 Jazzy the diff_drive_controller listens to TwistStamped on ~/cmd_vel
        self.pub = self.create_publisher(TwistStamped, '/diff_drive_controller/cmd_vel', 10)
        self.odom = None
        self.create_subscription(Odometry, '/diff_drive_controller/odom',
                                 lambda m: setattr(self, 'odom', m), 10)

        # Plan: (linear, angular, duration) segments
        self.plan = []
        for _ in range(4):
            self.plan.append((self.speed, 0.0, self.side / self.speed))
            self.plan.append((0.0, self.turn_speed, (math.pi / 2) / self.turn_speed))
        self.plan.append((0.0, 0.0, 0.5))
        self.segment = 0
        self.segment_start = self.get_clock().now()
        self.timer = self.create_timer(0.05, self.step)   # 20 Hz (> 1 / cmd_vel_timeout)

    def step(self):
        if self.segment >= len(self.plan):
            self.timer.cancel()
            if self.odom:
                p = self.odom.pose.pose.position
                self.get_logger().info(f'Done. Odometry says x={p.x:.3f} y={p.y:.3f}')
            raise SystemExit
        lin, ang, duration = self.plan[self.segment]
        elapsed = (self.get_clock().now() - self.segment_start).nanoseconds * 1e-9
        if elapsed >= duration:
            self.segment += 1
            self.segment_start = self.get_clock().now()
            return
        msg = TwistStamped()
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.header.frame_id = 'base_link'
        msg.twist.linear.x = lin
        msg.twist.angular.z = ang
        self.pub.publish(msg)


def main():
    rclpy.init()
    node = SquareDrive()
    try:
        rclpy.spin(node)
    except SystemExit:
        pass
    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

</details>

Notice the timer at **20 Hz**: commands must arrive faster than `cmd_vel_timeout`, otherwise the controller stops the robot between messages.

---

## 6. Same controllers, no simulator: mock hardware

```bash
ros2 launch p3dx_ros2_control p3dx_mock.launch.py
ros2 run p3dx_ros2_control square_drive.py
```

RViz opens with the fixed frame `odom` and draws the odometry arrows of the square. `ros2 control list_hardware_components` now says `plugin name: mock_components/GenericSystem`.

<details>
<summary><b>📄 p3dx_mock.launch.py (click to expand)</b></summary>

```python
"""Same robot, same controllers, NO simulator: mock hardware.

    ros2 launch p3dx_ros2_control p3dx_mock.launch.py

mock_components/GenericSystem copies every command to the matching state
(velocity command -> velocity state, integrated into position). It is how you
test controllers and launch files before connecting the real robot.
Here the controller_manager runs in its own process: ros2_control_node.
"""
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, RegisterEventHandler
from launch.conditions import IfCondition
from launch.event_handlers import OnProcessStart
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node
from xacro import process_file


def generate_launch_description():
    pkg = get_package_share_directory('p3dx_ros2_control')
    xacro_file = os.path.join(pkg, 'urdf', 'p3dx_ros2_control.urdf.xacro')
    robot_description = process_file(
        xacro_file, mappings={'use_mock_hardware': 'true'}).toprettyxml(indent='  ')
    controllers_yaml = os.path.join(pkg, 'config', 'p3dx_controllers.yaml')

    # Without Gazebo there is no gz_ros2_control plugin: the controller_manager
    # is started explicitly with ros2_control_node and the controllers YAML.
    control_node = Node(
        package='controller_manager', executable='ros2_control_node',
        parameters=[controllers_yaml],
        remappings=[('~/robot_description', '/robot_description')],
        output='screen',
    )
    rsp = Node(package='robot_state_publisher', executable='robot_state_publisher',
               parameters=[{'robot_description': robot_description}], output='screen')
    spawner = Node(package='controller_manager', executable='spawner',
                   arguments=['joint_state_broadcaster', 'diff_drive_controller'],
                   output='screen')
    rviz = Node(package='rviz2', executable='rviz2', output='screen',
                condition=IfCondition(LaunchConfiguration('rviz')),
                arguments=['-d', os.path.join(pkg, 'config', 'p3dx_odom.rviz')])

    return LaunchDescription([
        DeclareLaunchArgument('rviz', default_value='true'),
        control_node, rsp, rviz,
        RegisterEventHandler(OnProcessStart(target_action=control_node, on_start=[spawner])),
    ])
```

</details>

Differences with the Gazebo launch:

- the controller manager runs in **`ros2_control_node`** (there is no Gazebo plugin to host it), with the controllers YAML as parameters;
- `robot_description` is processed with `use_mock_hardware:=true`;
- **nothing else changes**: same controllers, same topics, same script.

### What the square tells you

Running `square_drive.py` (open loop: drive 1 m, turn 90°, × 4) we measured where the robot ended:

| Hardware | Final odometry (x, y) | Why |
|----------|----------------------|-----|
| Mock | (−0.02, −0.01) — almost back at the start | Ideal wheels: every command is executed instantly and exactly |
| Gazebo | (−0.37, 0.02) — and Gazebo's ground truth agrees: (−0.39, −0.02) | Physics: acceleration limits, wheel slip and inertia make each 90° turn a bit shorter |

The odometry and the simulator **agree** (the controller measures the real wheel motion), but an **open‑loop** plan does not survive real physics. That is exactly why robots use **closed‑loop** controllers (e.g. Nav2, or a position controller that reads the odometry).

---

## 7. Going further

- Run SLAM with this robot: the controller publishes `odom → base_link`, the bridge publishes `/scan` — `slam.launch.py` from the [SLAM module](slam_implementation) works unchanged.
- Nav2 in Jazzy publishes `Twist` on `/cmd_vel`. To feed `diff_drive_controller`, convert it with `twist_stamper`:
  ```bash
  sudo apt install ros-jazzy-twist-stamper
  ros2 run twist_stamper twist_stamper --ros-args \
    -r cmd_vel_in:=/cmd_vel -r cmd_vel_out:=/diff_drive_controller/cmd_vel -p frame_id:=base_link
  ```

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Example: NAO Humanoid](ros2_control_nao) | [9 · ros2_control](ros2_control_overview) | [Writing a Hardware Interface](ros2_control_hardware) |
