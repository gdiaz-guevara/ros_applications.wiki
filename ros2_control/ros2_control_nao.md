🏠 [Home](Home) › [9 · ros2_control](ros2_control_overview) › **Example: NAO Humanoid**

# Example 1: The NAO Humanoid with Joint Trajectory Controllers

The **NAO** (SoftBank/Aldebaran) is a 58 cm humanoid with **24 controllable joints**. Controlling it is the same problem as controlling an industrial arm — many joints that must move **together, smoothly and in time** — so it is a perfect first ros2_control example.

![NAO waving in Gazebo, controlled by ros2_control](images/ros2_control/nao_wave.png)

**What you will do:** launch the NAO in Gazebo with `gz_ros2_control`, inspect its controllers, send trajectories from the terminal and from Python, and **switch** the head between two different controllers at runtime.

---

## 1. Where the robot comes from

The NAO model is on **Gazebo Fuel** (with Ignition position controllers). To use it with ROS 2 it was:

1. **Downloaded** from Fuel (`model.sdf` + `meshes/`).
2. **Cleaned**: removed the `world_joint` that fixes the robot to the world, and the initial pose of the model:
   ```xml
   <joint name="world_joint" type="fixed">
     <parent>world</parent>
     <child>base_link</child>
   </joint>
   ```
3. **Converted** SDF → URDF with [sdf_to_urdf](https://github.com/andreasBihlmaier/sdf_to_urdf):
   ```bash
   ros2 run sdf_to_urdf sdf_to_urdf model.sdf nao_description.urdf
   ```
4. **Validated**: `check_urdf nao_description.urdf`, visualized in RViz, inertias reviewed (wrong inertias make the robot fall or explode).

The result is `urdf/nao_description.urdf` (root link `Torso`, 24 revolute joints).

> 💡 The same pipeline works for any robot you find only as SDF.

---

## 2. Package structure

```text
nao_gz_controller/
├── CMakeLists.txt / package.xml
├── config/
│   ├── nao_controllers.yaml        ← controller_manager + 6 controllers
│   └── head_goals_publisher.yaml   ← goals for the ros2_controllers test node
├── launch/nao_gz.launch.py         ← Gazebo + robot + controllers
├── scripts/
│   ├── nao_wave.py                 ← action client: wave + nod
│   └── head_sweep.py               ← topic publisher for head_position_controller
├── urdf/
│   ├── nao_description.urdf        ← the robot (links, joints, meshes)
│   ├── nao_gazebo.urdf.xacro       ← robot + <ros2_control> + gz_ros2_control plugin
│   └── nao_gz_native.urdf.xacro    ← same robot with Gazebo-native controllers (comparison)
├── meshes/V40/*.dae, materials/
└── worlds/empty.sdf
```

Get it from the course repository (`nao_gz_controller/`) into your workspace and build:

```bash
cd ~/ras_ws && colcon build --symlink-install --packages-select nao_gz_controller
source install/setup.bash
```

---

## 3. The `<ros2_control>` block (`nao_gazebo.urdf.xacro`)

The xacro includes the robot and declares **every joint** with its interfaces. One joint, as an example:

```xml
<ros2_control name="GazeboSimSystem" type="system">
  <hardware>
    <plugin>gz_ros2_control/GazeboSimSystem</plugin>
  </hardware>

    <joint name="HeadYaw">
        <command_interface name="position">
        <param name="min">-2.08567</param>
        <param name="max">2.08567</param>
        </command_interface>
        <state_interface name="position">
        <param name="initial_value">0.0</param>
        </state_interface>
        <state_interface name="velocity"/>
    </joint>
  <!-- ... the other 23 joints, same structure ... -->
</ros2_control>
```

| Element | Meaning |
|---------|---------|
| `command_interface position` + `min`/`max` | Controllers command **joint angles**; the hardware clamps them to the joint limits |
| `state_interface position` + `initial_value` | Feedback, and the angle the joint starts at (legs start slightly bent so the NAO stands) |
| `state_interface velocity` / `effort` | Extra feedback used by the trajectory controller / available for monitoring |

And the plugin that creates the **controller_manager inside Gazebo**, loading our YAML:

```xml
<gazebo>
    <plugin filename="gz_ros2_control-system" name="gz_ros2_control::GazeboSimROS2ControlPlugin">
        <parameters>$(find nao_gz_controller)/config/nao_controllers.yaml</parameters>
    </plugin>
</gazebo>

```

> ⚠️ With Gazebo you do **not** start `ros2_control_node`: the `gz_ros2_control-system` plugin *is* the controller manager. Starting both gives two controller managers fighting for the same robot.

---

## 4. Controllers (`config/nao_controllers.yaml`)

The NAO is split into **5 subsystems**, each with its own `JointTrajectoryController`, so each body part can move independently:

| Controller | Joints |
|-----------|--------|
| `joint_trajectory_controller_head` | HeadYaw, HeadPitch |
| `joint_trajectory_controller_left_arm` / `_right_arm` | ShoulderPitch, ShoulderRoll, ElbowYaw, ElbowRoll, WristYaw |
| `joint_trajectory_controller_left_leg` / `_right_leg` | HipYawPitch, HipRoll, HipPitch, KneePitch, AnklePitch, AnkleRoll |
| `joint_state_broadcaster` | all (publishes `/joint_states`) |
| `head_position_controller` (**inactive**) | HeadYaw, HeadPitch — direct position commands by topic |

<details>
<summary><b>📄 nao_controllers.yaml (click to expand)</b></summary>

```yaml
# =============================================================================
# NAO controllers for ros2_control (loaded by gz_ros2_control inside Gazebo)
# =============================================================================
# 1. controller_manager: update rate + the list of controller TYPES it can load
# 2. one block per controller with its parameters
# Every joint used here must exist in the <ros2_control> block of the URDF with
# the same command/state interfaces.

controller_manager:
  ros__parameters:
    update_rate: 1000  # Hz: how often read() -> update() -> write() runs

    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster

    joint_trajectory_controller_head:
      type: joint_trajectory_controller/JointTrajectoryController
    joint_trajectory_controller_left_arm:
      type: joint_trajectory_controller/JointTrajectoryController
    joint_trajectory_controller_right_arm:
      type: joint_trajectory_controller/JointTrajectoryController
    joint_trajectory_controller_left_leg:
      type: joint_trajectory_controller/JointTrajectoryController
    joint_trajectory_controller_right_leg:
      type: joint_trajectory_controller/JointTrajectoryController

    # Alternative head controller: direct position commands on a topic.
    # It claims the SAME joints as joint_trajectory_controller_head, so only
    # one of the two can be active at a time (see "switch_controllers").
    head_position_controller:
      type: position_controllers/JointGroupPositionController


# ---------------------------------------------------------------- HEAD (2 DOF)
joint_trajectory_controller_head:
  ros__parameters:
    joints:
      - HeadYaw
      - HeadPitch
    command_interfaces:
      - position
    state_interfaces:
      - position
      - velocity
    action_monitor_rate: 20.0          # Hz, feedback of the action
    allow_partial_joints_goal: false   # goals must contain ALL joints
    interpolate_from_desired_state: true
    allow_integration_in_goal_trajectories: true
    constraints:
      stopped_velocity_tolerance: 0.01
      goal_time: 0.0                   # 0 = no time limit to reach the goal

head_position_controller:
  ros__parameters:
    joints:
      - HeadYaw
      - HeadPitch

# ------------------------------------------------------------ LEFT ARM (5 DOF)
joint_trajectory_controller_left_arm:
  ros__parameters:
    joints:
      - LShoulderPitch
      - LShoulderRoll
      - LElbowYaw
      - LElbowRoll
      - LWristYaw
    command_interfaces:
      - position
    state_interfaces:
      - position
      - velocity
    action_monitor_rate: 20.0
    allow_partial_joints_goal: false
    interpolate_from_desired_state: true
    allow_integration_in_goal_trajectories: true
    constraints:
      stopped_velocity_tolerance: 0.01
      goal_time: 0.0

# ----------------------------------------------------------- RIGHT ARM (5 DOF)
joint_trajectory_controller_right_arm:
  ros__parameters:
    joints:
      - RShoulderPitch
      - RShoulderRoll
      - RElbowYaw
      - RElbowRoll
      - RWristYaw
    command_interfaces:
      - position
    state_interfaces:
      - position
      - velocity
    action_monitor_rate: 20.0
    allow_partial_joints_goal: false
    interpolate_from_desired_state: true
    allow_integration_in_goal_trajectories: true
    constraints:
      stopped_velocity_tolerance: 0.01
      goal_time: 0.0

# ------------------------------------------------------------ LEFT LEG (6 DOF)
joint_trajectory_controller_left_leg:
  ros__parameters:
    joints:
      - LHipYawPitch
      - LHipRoll
      - LHipPitch
      - LKneePitch
      - LAnklePitch
      - LAnkleRoll
    command_interfaces:
      - position
    state_interfaces:
      - position
      - velocity
    action_monitor_rate: 20.0
    allow_partial_joints_goal: false
    interpolate_from_desired_state: true
    allow_integration_in_goal_trajectories: true
    constraints:
      stopped_velocity_tolerance: 0.01
      goal_time: 0.0

# ----------------------------------------------------------- RIGHT LEG (6 DOF)
joint_trajectory_controller_right_leg:
  ros__parameters:
    joints:
      - RHipYawPitch
      - RHipRoll
      - RHipPitch
      - RKneePitch
      - RAnklePitch
      - RAnkleRoll
    command_interfaces:
      - position
    state_interfaces:
      - position
      - velocity
    action_monitor_rate: 20.0
    allow_partial_joints_goal: false
    interpolate_from_desired_state: true
    allow_integration_in_goal_trajectories: true
    constraints:
      stopped_velocity_tolerance: 0.01
      goal_time: 0.0
```

</details>

Key `JointTrajectoryController` parameters:

| Parameter | Meaning |
|-----------|---------|
| `joints` | Joints this controller owns (order matters for commands) |
| `command_interfaces: [position]` | It sends positions to the hardware |
| `state_interfaces: [position, velocity]` | Feedback it needs |
| `allow_partial_joints_goal: false` | Every goal must include all its joints |
| `interpolate_from_desired_state` | Start new trajectories from the last commanded point (smooth replanning) |
| `constraints.goal_time` | Max extra time to reach the goal (0 = no limit) |
| `constraints.stopped_velocity_tolerance` | Velocity under which the joint is considered stopped |

---

## 5. Launch file (`launch/nao_gz.launch.py`)

<details>
<summary><b>📄 nao_gz.launch.py (click to expand)</b></summary>

```python
"""NAO humanoid in Gazebo Harmonic controlled with ros2_control.

    ros2 launch nao_gz_controller nao_gz.launch.py                          # ros2_control (default)
    ros2 launch nao_gz_controller nao_gz.launch.py use_ros2_control:=false  # Gazebo-native controllers

Startup order (ros2_control mode):
    Gazebo + robot_state_publisher + spawn
      -> (spawn finished)       joint_state_broadcaster
      -> (broadcaster active)   5 joint_trajectory_controllers (head, arms, legs)
                                + head_position_controller loaded INACTIVE
"""
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import (AppendEnvironmentVariable, DeclareLaunchArgument,
                            IncludeLaunchDescription, OpaqueFunction, RegisterEventHandler)
from launch.event_handlers import OnProcessExit
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.actions import Node
from xacro import process_file

PKG = 'nao_gz_controller'

ARGUMENTS = [
    DeclareLaunchArgument('world_name', default_value='empty.sdf',
                          description='World file inside nao_gz_controller/worlds'),
    DeclareLaunchArgument('use_ros2_control', default_value='true',
                          choices=['true', 'false'],
                          description='true: gz_ros2_control + ROS 2 controllers, '
                                      'false: Gazebo-native position controllers'),
    DeclareLaunchArgument('entity', default_value='nao'),
    DeclareLaunchArgument('x', default_value='0.0'),
    DeclareLaunchArgument('y', default_value='0.0'),
    DeclareLaunchArgument('z', default_value='0.35'),
    DeclareLaunchArgument('yaw', default_value='0.0'),
]

TRAJECTORY_CONTROLLERS = [
    'joint_trajectory_controller_head',
    'joint_trajectory_controller_left_arm',
    'joint_trajectory_controller_right_arm',
    'joint_trajectory_controller_left_leg',
    'joint_trajectory_controller_right_leg',
]


def robot_description(use_ros2_control):
    """Run xacro and make the mesh paths absolute so Gazebo can find them."""
    pkg = get_package_share_directory(PKG)
    xacro_file = 'nao_gazebo.urdf.xacro' if use_ros2_control else 'nao_gz_native.urdf.xacro'
    urdf = process_file(os.path.join(pkg, 'urdf', xacro_file)).toprettyxml(indent='  ')
    return urdf.replace(f'package://{PKG}/', f'file://{pkg}/')


def launch_setup(context):
    use_ros2_control = LaunchConfiguration('use_ros2_control').perform(context) == 'true'
    pkg = get_package_share_directory(PKG)
    controllers_yaml = os.path.join(pkg, 'config', 'nao_controllers.yaml')

    # 1. Gazebo (-r: start RUNNING; a paused simulation never activates controllers)
    gazebo = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(os.path.join(
            get_package_share_directory('ros_gz_sim'), 'launch', 'gz_sim.launch.py')),
        launch_arguments={
            'gz_args': ['-r ', PathJoinSubstitution([pkg, 'worlds', LaunchConfiguration('world_name')])],
            'on_exit_shutdown': 'true',
        }.items(),
    )

    # 2. Simulation clock -> ROS 2
    clock_bridge = Node(
        package='ros_gz_bridge', executable='parameter_bridge', name='clock_bridge',
        arguments=['/clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock'],
        output='screen',
    )

    # 3. robot_state_publisher: /robot_description + TF from /joint_states
    rsp = Node(
        package='robot_state_publisher', executable='robot_state_publisher',
        output='screen',
        parameters=[{'use_sim_time': True,
                     'robot_description': robot_description(use_ros2_control)}],
    )

    # 4. Spawn the robot from /robot_description
    spawn = Node(
        package='ros_gz_sim', executable='create', output='screen',
        arguments=['-name', LaunchConfiguration('entity'), '-topic', 'robot_description',
                   '-x', LaunchConfiguration('x'), '-y', LaunchConfiguration('y'),
                   '-z', LaunchConfiguration('z'), '-Y', LaunchConfiguration('yaw')],
    )

    actions = [gazebo, clock_bridge, rsp, spawn]

    if use_ros2_control:
        # 5. Controllers, started in order with event handlers
        jsb_spawner = Node(
            package='controller_manager', executable='spawner',
            arguments=['joint_state_broadcaster'],
            output='screen',
        )
        jtc_spawner = Node(
            package='controller_manager', executable='spawner',
            arguments=TRAJECTORY_CONTROLLERS + ['--param-file', controllers_yaml],
            output='screen',
        )
        head_position_spawner = Node(
            package='controller_manager', executable='spawner',
            arguments=['head_position_controller', '--inactive',
                       '--param-file', controllers_yaml],
            output='screen',
        )
        actions += [
            RegisterEventHandler(OnProcessExit(target_action=spawn, on_exit=[jsb_spawner])),
            RegisterEventHandler(OnProcessExit(target_action=jsb_spawner,
                                               on_exit=[jtc_spawner, head_position_spawner])),
        ]
    else:
        # Gazebo-native controllers listen on gz topics; bridge the joint states only
        actions.append(Node(
            package='ros_gz_bridge', executable='parameter_bridge', name='joint_state_bridge',
            arguments=['/world/nao_world/model/nao/joint_state@sensor_msgs/msg/JointState[gz.msgs.Model'],
            remappings=[('/world/nao_world/model/nao/joint_state', '/joint_states')],
            output='screen',
        ))

    return actions


def generate_launch_description():
    ld = LaunchDescription(ARGUMENTS)
    # Let Gazebo find the meshes/materials of this package
    ld.add_action(AppendEnvironmentVariable(
        'GZ_SIM_RESOURCE_PATH', os.path.dirname(get_package_share_directory(PKG))))
    ld.add_action(OpaqueFunction(function=launch_setup))
    return ld
```

</details>

```mermaid
flowchart LR
    G["Gazebo -r<br/>(gz_ros2_control →<br/>controller_manager)"] --- R["robot_state_publisher"]
    R --> S["create<br/>(spawn NAO)"]
    S -- "on exit" --> J["spawner<br/>joint_state_broadcaster"]
    J -- "on exit" --> T["spawner<br/>5 × trajectory controllers"]
    J -- "on exit" --> H["spawner --inactive<br/>head_position_controller"]
```

> ⚠️ **`-r` is essential.** Without it Gazebo starts paused, simulation time does not advance, and every spawner dies with *"Switch controller timed out after 5 seconds"*.

---

## 6. Run it

```bash
ros2 launch nao_gz_controller nao_gz.launch.py
```

After ~10 s:

```bash
ros2 control list_controllers
```

✅ **Checkpoint**

```text
joint_trajectory_controller_head      joint_trajectory_controller/JointTrajectoryController  active
joint_trajectory_controller_left_arm  joint_trajectory_controller/JointTrajectoryController  active
joint_trajectory_controller_right_arm joint_trajectory_controller/JointTrajectoryController  active
joint_trajectory_controller_left_leg  joint_trajectory_controller/JointTrajectoryController  active
joint_trajectory_controller_right_leg joint_trajectory_controller/JointTrajectoryController  active
head_position_controller              position_controllers/JointGroupPositionController      inactive
joint_state_broadcaster               joint_state_broadcaster/JointStateBroadcaster          active
```

The NAO stands on its own (torso ≈ 0.32 m high) — its leg controllers are holding the initial pose.

---

## 7. Move it

### 7.1 From the terminal: a trajectory action

```bash
ros2 action send_goal /joint_trajectory_controller_head/follow_joint_trajectory \
  control_msgs/action/FollowJointTrajectory \
  '{trajectory: {joint_names: ["HeadYaw", "HeadPitch"],
    points: [{positions: [0.5, 0.2], time_from_start: {sec: 2}}]}}'
```

The head turns to yaw = 0.5 rad, pitch = 0.2 rad **in 2 s**, interpolating smoothly. The result shows `error_code: 0` (SUCCESSFUL).

A trajectory with several points (look left, right, center):

```bash
ros2 action send_goal /joint_trajectory_controller_head/follow_joint_trajectory \
  control_msgs/action/FollowJointTrajectory \
  '{trajectory: {joint_names: ["HeadYaw", "HeadPitch"],
    points: [{positions: [0.8, 0.0], time_from_start: {sec: 1}},
             {positions: [-0.8, 0.0], time_from_start: {sec: 3}},
             {positions: [0.0, 0.0], time_from_start: {sec: 4}}]}}'
```

### 7.2 From Python: wave and nod (`scripts/nao_wave.py`)

```bash
ros2 run nao_gz_controller nao_wave.py
```

```text
[nao_wave]: Waving and nodding...
[nao_wave]: right arm: error_code=0 (0 = SUCCESSFUL)
[nao_wave]: head: error_code=0 (0 = SUCCESSFUL)
```

<details>
<summary><b>📄 nao_wave.py (click to expand)</b></summary>

```python
#!/usr/bin/env python3
"""Make the NAO wave with its right arm and nod with its head.

Sends FollowJointTrajectory goals to two joint_trajectory_controllers and
waits for the result.

    ros2 run nao_gz_controller nao_wave.py
"""
import rclpy
from builtin_interfaces.msg import Duration
from control_msgs.action import FollowJointTrajectory
from rclpy.action import ActionClient
from rclpy.node import Node
from trajectory_msgs.msg import JointTrajectory, JointTrajectoryPoint

RIGHT_ARM = ['RShoulderPitch', 'RShoulderRoll', 'RElbowYaw', 'RElbowRoll', 'RWristYaw']
HEAD = ['HeadYaw', 'HeadPitch']


def make_trajectory(joint_names, waypoints):
    """waypoints = [(seconds_from_start, [positions...]), ...]"""
    traj = JointTrajectory()
    traj.joint_names = joint_names
    for t, positions in waypoints:
        point = JointTrajectoryPoint()
        point.positions = [float(p) for p in positions]
        point.time_from_start = Duration(sec=int(t), nanosec=int((t % 1) * 1e9))
        traj.points.append(point)
    return traj


class NaoWave(Node):

    def __init__(self):
        super().__init__('nao_wave')
        self.arm = ActionClient(self, FollowJointTrajectory,
                                '/joint_trajectory_controller_right_arm/follow_joint_trajectory')
        self.head = ActionClient(self, FollowJointTrajectory,
                                 '/joint_trajectory_controller_head/follow_joint_trajectory')

    def send(self, client, trajectory):
        client.wait_for_server()
        goal = FollowJointTrajectory.Goal(trajectory=trajectory)
        future = client.send_goal_async(goal)
        rclpy.spin_until_future_complete(self, future)
        handle = future.result()
        if not handle.accepted:
            self.get_logger().error('Goal rejected')
            return None
        return handle.get_result_async()

    def run(self):
        # Arm up (shoulder pitch negative = forward/up), then wave the elbow 3 times
        wave = [(1.5, [-1.2, -0.3, 1.2, 0.5, 0.0])]
        t = 1.5
        for _ in range(3):
            t += 0.6
            wave.append((t, [-1.2, -0.3, 1.2, 1.4, 0.0]))
            t += 0.6
            wave.append((t, [-1.2, -0.3, 1.2, 0.5, 0.0]))
        wave.append((t + 1.5, [1.5, -0.1, 1.2, 0.3, 0.0]))   # arm down

        nod = [(1.0, [0.0, 0.3]), (2.0, [0.0, -0.3]), (3.0, [0.6, 0.0]),
               (4.0, [-0.6, 0.0]), (5.0, [0.0, 0.0])]

        self.get_logger().info('Waving and nodding...')
        arm_result = self.send(self.arm, make_trajectory(RIGHT_ARM, wave))
        head_result = self.send(self.head, make_trajectory(HEAD, nod))
        for name, res in (('right arm', arm_result), ('head', head_result)):
            if res is not None:
                rclpy.spin_until_future_complete(self, res)
                code = res.result().result.error_code
                self.get_logger().info(f'{name}: error_code={code} (0 = SUCCESSFUL)')


def main():
    rclpy.init()
    node = NaoWave()
    node.run()
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

</details>

How it works: a `JointTrajectory` is a list of **waypoints** (`positions` + `time_from_start`); the controller interpolates between them and reports when it finishes through the action result.

### 7.3 With the ros2_controllers test node

`ros2_controllers_test_nodes` cycles through a list of goals defined in a YAML:

```bash
ros2 run ros2_controllers_test_nodes publisher_joint_trajectory_controller --ros-args \
  --params-file $(ros2 pkg prefix nao_gz_controller)/share/nao_gz_controller/config/head_goals_publisher.yaml
```

### 7.4 Switching controllers: direct position control of the head

Both head controllers want the same command interfaces (`HeadYaw/position`, `HeadPitch/position`), so only one can be active:

```bash
ros2 control switch_controllers --deactivate joint_trajectory_controller_head \
                                --activate   head_position_controller
ros2 run nao_gz_controller head_sweep.py        # publishes /head_position_controller/commands at 50 Hz
```

or a single command by hand:

```bash
ros2 topic pub --once /head_position_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.6, -0.2]}"
```

| | JointTrajectoryController | JointGroupPositionController |
|---|---|---|
| Input | action / trajectory topic | `Float64MultiArray` topic |
| Motion | Interpolated, timed, with feedback & result | Jumps to the position (the joint's PID/physics decide how fast) |
| Use | Arms, choreographies, MoveIt 2 | Teleoperation, streaming setpoints from your own controller |

Switch back with `--deactivate head_position_controller --activate joint_trajectory_controller_head`.

---

## 8. Comparison: Gazebo‑native controllers

The package also contains the NAO with **Gazebo plugins** instead of ros2_control (`nao_gz_native.urdf.xacro`: `gz-sim-joint-trajectory-controller-system` for head and arms, `gz-sim-joint-position-controller-system` for the legs):

```bash
ros2 launch nao_gz_controller nao_gz.launch.py use_ros2_control:=false
gz topic -t /model/nao/joint_trajectory -m gz.msgs.JointTrajectory \
  -p 'joint_names: "HeadYaw" points { positions: 0.8 time_from_start { sec: 1 } }'
```

It moves, but notice what you lose: commands go through **gz topics** (not ROS 2), there is no controller manager, no `ros2 control` tools, no switching, and it can never run on the real NAO.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [CLI & Tools](ros2_control_cli) | [9 · ros2_control](ros2_control_overview) | [Example: P3DX Diff Drive](ros2_control_diff_drive) |
