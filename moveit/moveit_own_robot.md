🏠 [Home](Home) › [10 · MoveIt 2](moveit_overview) › **Connect MoveIt to Your Robot**

# Connect MoveIt to Your Own Robot (without the Setup Assistant)

The *MoveIt Setup Assistant* is a GUI that generates a configuration package. In practice it is fragile in ROS 2 and hides what it does. Here we write the configuration **by hand**: it is only **5 small files + 1 launch**, and you will understand every line. We do it for the **NAO**, and the same recipe works for any arm.

![NAO with MoveIt in RViz](images/moveit/nao_moveit_rviz.png)

---

## 0. The checklist: what your robot needs before MoveIt

| ✔ | Requirement | NAO |
|---|-------------|-----|
| 1 | A **URDF** that loads (`check_urdf`) | `nao_gz_controller/urdf/nao_gazebo.urdf.xacro` |
| 2 | **ros2_control** with a `joint_trajectory_controller` per group of joints you want to plan for | `joint_trajectory_controller_right_arm`, `_left_arm`, `_head` ([NAO example](ros2_control_nao)) |
| 3 | `/joint_states` published (`joint_state_broadcaster`) | ✅ |
| 4 | A MoveIt config package (this page) | `nao_moveit_config` |

If 1–3 work (you can move the arm with `ros2 action send_goal …`), MoveIt will work.

---

## 1. The package

```text
nao_moveit_config/
├── CMakeLists.txt / package.xml
├── config/
│   ├── nao.srdf                 ① groups, named poses, collisions
│   ├── kinematics.yaml          ② IK solver
│   ├── joint_limits.yaml        ③ velocity / acceleration limits
│   ├── moveit_controllers.yaml  ④ which ros2_control controllers execute
│   └── moveit_py.yaml           ⑤ (only for the Python API)
├── launch/
│   ├── nao_moveit.launch.py     ← Gazebo + controllers + move_group + RViz
│   └── nao_moveit_py.launch.py  ← runs the Python example
├── rviz/moveit.rviz
└── scripts/nao_moveit_py.py
```

Create it:

```bash
cd ~/ras_ws/src
ros2 pkg create nao_moveit_config --build-type ament_cmake
cd nao_moveit_config && rm -rf include src && mkdir -p config launch rviz scripts
```

(or copy it from the course repository).

---

## 2. ① The SRDF — `config/nao.srdf`

The URDF says **what** the robot is. The SRDF tells MoveIt **how to think about it**:

| Element | Meaning | NAO |
|---------|---------|-----|
| `<group>` | A **planning group**: the joints MoveIt moves together. Easiest: a `<chain>` from a base link to a tip link | `right_arm`: `Torso → RWrist` (5 joints) |
| `<group>` of groups | Plan several groups at once | `both_arms` |
| `<group_state>` | A **named pose** (joint values) you can call by name | `home`, `arm_forward`, `hand_up` |
| `<end_effector>` | The "hand" of a group | `right_hand` on `RWrist` |
| `<disable_collisions>` | Link pairs that never need collision checks (adjacent, or that can never touch) | generated automatically ↓ |

**Step 2.1 — Write the groups and poses by hand.** To find the chain links, list the joints of your URDF:

```bash
xacro src/nao_gz_controller/urdf/nao_gazebo.urdf.xacro > /tmp/nao.urdf
check_urdf /tmp/nao.urdf        # prints the tree: Torso → RShoulder → RBicep → ... → RWrist
```

**Step 2.2 — Generate the collision matrix** (this is the only thing the Setup Assistant was really needed for). The CLI tool `collisions_updater` samples thousands of random poses and adds `<disable_collisions>` for pairs that are adjacent or never collide:

```bash
/opt/ros/jazzy/lib/moveit_setup_assistant/collisions_updater \
  --urdf /tmp/nao.urdf \
  --srdf config/nao.srdf --output config/nao.srdf \
  --default --always --trials 10000
```

For the NAO it adds 49 pairs (13 *Adjacent*, 36 *Never*). Fewer pairs to check = faster planning, and no false collisions between links that touch by design.

<details>
<summary><b>📄 Complete nao.srdf (click to expand)</b></summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!--This does not replace URDF, and is not an extension of URDF.
    This is a format for representing semantic information about the robot structure.
    A URDF file must exist for this robot as well, where the joints and the links that are referenced are defined
-->
<robot name="naoH25V40">
    <!--GROUPS: Representation of a set of joints and links. This can be useful for specifying DOF to plan for, defining arms, end effectors, etc-->
    <!--LINKS: When a link is specified, the parent joint of that link (if it exists) is automatically included-->
    <!--JOINTS: When a joint is specified, the child link of that joint (which will always exist) is automatically included-->
    <!--CHAINS: When a chain is specified, all the links along the chain (including endpoints) are included in the group. Additionally, all the joints that are parents to included links are also included. This means that joints along the chain and the parent joint of the base link are included in the group-->
    <!--SUBGROUPS: Groups can also be formed by referencing to already defined group names-->
    <group name="right_arm">
        <chain base_link="Torso" tip_link="RWrist"/>
    </group>
    <group name="left_arm">
        <chain base_link="Torso" tip_link="LWrist"/>
    </group>
    <group name="head">
        <chain base_link="Torso" tip_link="Head"/>
    </group>
    <group name="both_arms">
        <group name="right_arm"/>
        <group name="left_arm"/>
    </group>
    <!--GROUP STATES: Purpose: Define a named state for a particular group, in terms of joint values. This is useful to define states like 'folded arms'-->
    <group_state name="home" group="right_arm">
        <joint name="RElbowRoll" value="0.3"/>
        <joint name="RElbowYaw" value="1.2"/>
        <joint name="RShoulderPitch" value="1.5"/>
        <joint name="RShoulderRoll" value="-0.1"/>
        <joint name="RWristYaw" value="0"/>
    </group_state>
    <group_state name="arm_forward" group="right_arm">
        <joint name="RElbowRoll" value="0.05"/>
        <joint name="RElbowYaw" value="0"/>
        <joint name="RShoulderPitch" value="0"/>
        <joint name="RShoulderRoll" value="0"/>
        <joint name="RWristYaw" value="0"/>
    </group_state>
    <group_state name="hand_up" group="right_arm">
        <joint name="RElbowRoll" value="0.8"/>
        <joint name="RElbowYaw" value="1.2"/>
        <joint name="RShoulderPitch" value="-1.2"/>
        <joint name="RShoulderRoll" value="-0.3"/>
        <joint name="RWristYaw" value="0"/>
    </group_state>
    <group_state name="home" group="left_arm">
        <joint name="LElbowRoll" value="-0.3"/>
        <joint name="LElbowYaw" value="-1.2"/>
        <joint name="LShoulderPitch" value="1.5"/>
        <joint name="LShoulderRoll" value="0.1"/>
        <joint name="LWristYaw" value="0"/>
    </group_state>
    <group_state name="arm_forward" group="left_arm">
        <joint name="LElbowRoll" value="-0.05"/>
        <joint name="LElbowYaw" value="0"/>
        <joint name="LShoulderPitch" value="0"/>
        <joint name="LShoulderRoll" value="0"/>
        <joint name="LWristYaw" value="0"/>
    </group_state>
    <group_state name="center" group="head">
        <joint name="HeadPitch" value="0"/>
        <joint name="HeadYaw" value="0"/>
    </group_state>
    <group_state name="look_left" group="head">
        <joint name="HeadPitch" value="0"/>
        <joint name="HeadYaw" value="0.8"/>
    </group_state>
    <!--END EFFECTOR: Purpose: Represent information about an end effector.-->
    <end_effector name="right_hand" parent_link="RWrist" group="right_arm"/>
    <end_effector name="left_hand" parent_link="LWrist" group="left_arm"/>
    <!--DISABLE COLLISIONS: By default it is assumed that any link of the robot could potentially come into collision with any other link in the robot. This tag disables collision checking between a specified pair of links. -->
    <disable_collisions link1="Head" link2="LSole" reason="Never"/>
    <disable_collisions link1="Head" link2="LThigh" reason="Never"/>
    <disable_collisions link1="Head" link2="LTibia" reason="Never"/>
    <disable_collisions link1="Head" link2="RPelvis" reason="Never"/>
    <disable_collisions link1="Head" link2="RSole" reason="Never"/>
    <disable_collisions link1="Head" link2="RTibia" reason="Never"/>
    <disable_collisions link1="Head" link2="Torso" reason="Adjacent"/>
    <disable_collisions link1="LBicep" link2="LForeArm" reason="Adjacent"/>
    <disable_collisions link1="LBicep" link2="LThigh" reason="Never"/>
    <disable_collisions link1="LBicep" link2="LWrist" reason="Never"/>
    <disable_collisions link1="LBicep" link2="RBicep" reason="Never"/>
    <disable_collisions link1="LBicep" link2="RForeArm" reason="Never"/>
    <disable_collisions link1="LBicep" link2="RPelvis" reason="Never"/>
    <disable_collisions link1="LBicep" link2="RSole" reason="Never"/>
    <disable_collisions link1="LBicep" link2="RTibia" reason="Never"/>
    <disable_collisions link1="LBicep" link2="RWrist" reason="Never"/>
    <disable_collisions link1="LBicep" link2="Torso" reason="Adjacent"/>
    <disable_collisions link1="LForeArm" link2="LWrist" reason="Adjacent"/>
    <disable_collisions link1="LForeArm" link2="RBicep" reason="Never"/>
    <disable_collisions link1="LForeArm" link2="RForeArm" reason="Never"/>
    <disable_collisions link1="LForeArm" link2="RPelvis" reason="Never"/>
    <disable_collisions link1="LForeArm" link2="RSole" reason="Never"/>
    <disable_collisions link1="LForeArm" link2="RTibia" reason="Never"/>
    <disable_collisions link1="LForeArm" link2="RWrist" reason="Never"/>
    <disable_collisions link1="LSole" link2="LTibia" reason="Adjacent"/>
    <disable_collisions link1="LSole" link2="RBicep" reason="Never"/>
    <disable_collisions link1="LSole" link2="RForeArm" reason="Never"/>
    <disable_collisions link1="LSole" link2="RWrist" reason="Never"/>
    <disable_collisions link1="LThigh" link2="LTibia" reason="Adjacent"/>
    <disable_collisions link1="LThigh" link2="RBicep" reason="Never"/>
    <disable_collisions link1="LThigh" link2="RForeArm" reason="Never"/>
    <disable_collisions link1="LThigh" link2="Torso" reason="Adjacent"/>
    <disable_collisions link1="LTibia" link2="RBicep" reason="Never"/>
    <disable_collisions link1="LTibia" link2="RForeArm" reason="Never"/>
    <disable_collisions link1="LTibia" link2="RWrist" reason="Never"/>
    <disable_collisions link1="LWrist" link2="RBicep" reason="Never"/>
    <disable_collisions link1="LWrist" link2="RForeArm" reason="Never"/>
    <disable_collisions link1="LWrist" link2="RSole" reason="Never"/>
    <disable_collisions link1="LWrist" link2="RTibia" reason="Never"/>
    <disable_collisions link1="RBicep" link2="RForeArm" reason="Adjacent"/>
    <disable_collisions link1="RBicep" link2="RPelvis" reason="Never"/>
    <disable_collisions link1="RBicep" link2="RTibia" reason="Never"/>
    <disable_collisions link1="RBicep" link2="RWrist" reason="Never"/>
    <disable_collisions link1="RBicep" link2="Torso" reason="Adjacent"/>
    <disable_collisions link1="RForeArm" link2="RPelvis" reason="Never"/>
    <disable_collisions link1="RForeArm" link2="RWrist" reason="Adjacent"/>
    <disable_collisions link1="RPelvis" link2="RTibia" reason="Adjacent"/>
    <disable_collisions link1="RPelvis" link2="Torso" reason="Adjacent"/>
    <disable_collisions link1="RSole" link2="RTibia" reason="Adjacent"/>
</robot>
```

</details>

> 💡 Named poses are the easiest goals for beginners: `home`, `arm_forward`, `hand_up` appear in RViz's *Goal State* list and in Python as `configuration_name="hand_up"`.

---

## 3. ② Kinematics — `config/kinematics.yaml`

```yaml
# Inverse kinematics (IK) solver per planning group.
# The NAO arms have only 5 joints, so they cannot reach an arbitrary 6D pose
# (position + orientation). position_only_ik asks KDL to match the POSITION
# of the hand and ignore its orientation.
right_arm:
  kinematics_solver: kdl_kinematics_plugin/KDLKinematicsPlugin
  kinematics_solver_search_resolution: 0.005
  kinematics_solver_timeout: 0.05
  position_only_ik: true
left_arm:
  kinematics_solver: kdl_kinematics_plugin/KDLKinematicsPlugin
  kinematics_solver_search_resolution: 0.005
  kinematics_solver_timeout: 0.05
  position_only_ik: true
```

**Why `position_only_ik`?** A pose in 3D has **6** values (x, y, z + 3 rotations). The NAO arm has only **5** joints, so it generally cannot reach a position **and** an orientation at the same time. With `position_only_ik: true` the solver matches the hand **position** and ignores the orientation. A 6‑ or 7‑joint industrial arm does not need it.

| Parameter | Meaning |
|-----------|---------|
| `kinematics_solver` | IK plugin. `kdl_kinematics_plugin/KDLKinematicsPlugin` is generic and always installed |
| `kinematics_solver_timeout` | Max time per IK attempt |
| `kinematics_solver_search_resolution` | Step used when searching redundant joints |

---

## 4. ③ Joint limits — `config/joint_limits.yaml`

MoveIt turns a geometric path into a **timed trajectory**; for that it needs **velocity and acceleration limits**. URDFs usually contain velocities but **no accelerations**, so we add them:

```yaml
# Velocity / acceleration limits used by MoveIt to time-parameterize trajectories.
# Velocities come from the URDF <limit>; the URDF has no acceleration limits,
# so we add them here (MoveIt needs them). Scaled down for a smooth, safe robot.
default_velocity_scaling_factor: 0.5
default_acceleration_scaling_factor: 0.5

joint_limits:
  HeadYaw:
    has_velocity_limits: true
    max_velocity: 3.00
    has_acceleration_limits: true
    max_acceleration: 3.0
  HeadPitch:
    has_velocity_limits: true
    max_velocity: 3.00
    has_acceleration_limits: true
    max_acceleration: 3.0
  # ... same block for every arm and head joint
```

`default_velocity_scaling_factor: 0.5` = MoveIt uses 50 % of the maximum by default (safer and smoother).

---

## 5. ④ Controllers — `config/moveit_controllers.yaml`

Tells MoveIt **which action servers execute** its trajectories. They must be exactly the `joint_trajectory_controller`s of your ros2_control YAML, with the same joints:

```yaml
# How MoveIt EXECUTES a planned trajectory: it sends it to these
# FollowJointTrajectory action servers. They are the joint_trajectory_controllers
# started by nao_gz_controller (ros2_control). Names must match exactly.
moveit_controller_manager: moveit_simple_controller_manager/MoveItSimpleControllerManager

moveit_simple_controller_manager:
  controller_names:
    - joint_trajectory_controller_right_arm
    - joint_trajectory_controller_left_arm
    - joint_trajectory_controller_head

  joint_trajectory_controller_right_arm:
    type: FollowJointTrajectory
    action_ns: follow_joint_trajectory
    default: true
    joints: [RShoulderPitch, RShoulderRoll, RElbowYaw, RElbowRoll, RWristYaw]

  joint_trajectory_controller_left_arm:
    type: FollowJointTrajectory
    action_ns: follow_joint_trajectory
    default: true
    joints: [LShoulderPitch, LShoulderRoll, LElbowYaw, LElbowRoll, LWristYaw]

  joint_trajectory_controller_head:
    type: FollowJointTrajectory
    action_ns: follow_joint_trajectory
    default: true
    joints: [HeadYaw, HeadPitch]
```

The action MoveIt calls is `/<controller name>/<action_ns>` → `/joint_trajectory_controller_right_arm/follow_joint_trajectory` — the same one you used with `ros2 action send_goal` in the ros2_control module.

> ⚠️ This is the #1 integration bug: a controller or joint name that does not match. Symptom: planning works but **Execute** fails with *"Action client not connected"* or *"Unable to identify any set of controllers"*.

---

## 6. Planners: nothing to write

We use **OMPL** (sampling‑based planners like RRTConnect). If the package has no `config/ompl_planning.yaml`, `MoveItConfigsBuilder` uses MoveIt's default OMPL settings automatically. Copy that file into `config/` only if you want to tune planners.

---

## 7. The launch file — `launch/nao_moveit.launch.py`

```python
"""NAO + MoveIt 2 in Gazebo.

    ros2 launch nao_moveit_config nao_moveit.launch.py

It starts three things:
  1. the NAO in Gazebo with its ros2_control controllers (nao_gz_controller)
  2. move_group: the MoveIt "brain" (planning, IK, collision checking, execution)
  3. RViz with the MotionPlanning panel
"""
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription, TimerAction
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch_ros.actions import Node
from moveit_configs_utils import MoveItConfigsBuilder


def generate_launch_description():
    nao_urdf = os.path.join(get_package_share_directory('nao_gz_controller'),
                            'urdf', 'nao_gazebo.urdf.xacro')

    # Collect every MoveIt parameter from this package
    moveit_config = (
        MoveItConfigsBuilder('nao', package_name='nao_moveit_config')
        .robot_description(file_path=nao_urdf)                  # URDF: the robot
        .robot_description_semantic(file_path='config/nao.srdf')  # SRDF: groups, poses, collisions
        .robot_description_kinematics(file_path='config/kinematics.yaml')
        .joint_limits(file_path='config/joint_limits.yaml')
        .trajectory_execution(file_path='config/moveit_controllers.yaml')
        .planning_pipelines(pipelines=['ompl'])                 # default OMPL settings
        .planning_scene_monitor(publish_robot_description=True,
                                publish_robot_description_semantic=True)
        .to_moveit_configs()
    )

    # 1. Robot in Gazebo + controllers (from the ros2_control module)
    gazebo = IncludeLaunchDescription(PythonLaunchDescriptionSource(os.path.join(
        get_package_share_directory('nao_gz_controller'), 'launch', 'nao_gz.launch.py')))

    # 2. move_group
    move_group = Node(
        package='moveit_ros_move_group', executable='move_group', output='screen',
        parameters=[moveit_config.to_dict(), {'use_sim_time': True}],
    )

    # 3. RViz with MoveIt's MotionPlanning panel
    rviz = Node(
        package='rviz2', executable='rviz2', output='log',
        arguments=['-d', os.path.join(get_package_share_directory('nao_moveit_config'),
                                      'rviz', 'moveit.rviz')],
        parameters=[moveit_config.robot_description,
                    moveit_config.robot_description_semantic,
                    moveit_config.robot_description_kinematics,
                    moveit_config.planning_pipelines,
                    moveit_config.joint_limits,
                    {'use_sim_time': True}],
    )

    # Give Gazebo and the controllers a few seconds before MoveIt starts
    return LaunchDescription([gazebo, TimerAction(period=8.0, actions=[move_group, rviz])])
```

| Piece | Role |
|-------|------|
| `MoveItConfigsBuilder` | Loads URDF + SRDF + the YAMLs and builds all the parameters MoveIt needs |
| `nao_gz.launch.py` | Our robot from the ros2_control module: Gazebo + controllers |
| `move_group` | The MoveIt node, with `use_sim_time` (Gazebo clock) |
| `rviz2` | With the MotionPlanning display (`rviz/moveit.rviz`, planning group `right_arm`, fixed frame `Torso`) |
| `TimerAction(8 s)` | Starts MoveIt after Gazebo and the controllers are up |

### CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.8)
project(nao_moveit_config)

find_package(ament_cmake REQUIRED)

install(DIRECTORY config launch rviz DESTINATION share/${PROJECT_NAME}/)
install(PROGRAMS scripts/nao_moveit_py.py DESTINATION lib/${PROJECT_NAME})

ament_package()
```

---

## 8. Run it

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select nao_gz_controller nao_moveit_config
source install/setup.bash
ros2 launch nao_moveit_config nao_moveit.launch.py
```

✅ **Checkpoint** — after ~15 s:

- Gazebo shows the NAO standing
- the terminal prints `You can start planning now!`
- RViz shows the NAO with the right arm in **orange** (the planning group) and an interactive marker at the hand

### Move the arm from RViz

![MotionPlanning panel with the NAO, numbered](images/moveit/rviz_planning_tab.png)

1. Tab **Planning** (①). *Planning Group* (②): `right_arm`.
2. *Goal State* (③): open the list and choose `hand_up` → **Plan & Execute** (④). The arm rises in RViz **and in Gazebo**; ⑤ shows `Time: …`.
3. *Goal State* (③): `home` → **Plan & Execute**.
4. Drag the interactive marker at the hand (⑨, position only — remember, 5 joints) → **Plan & Execute**.
5. Change *Planning Group* (②) to `head` or `left_arm` and repeat (`look_left`, `arm_forward`…).

> 💡 Keep **Approx IK Solutions** (⑧) checked (it is in our RViz config): with 5 joints, dragging the marker usually needs approximate IK.

The **Joints** and **Scene Objects** tabs are explained with pictures in [the overview § 4.2](moveit_overview#42-things-to-try).

### Messages you can ignore

| Message | Why it is OK |
|---------|--------------|
| `No 3D sensor plugin(s) defined for octomap updates` | We have no depth camera configured for obstacle detection |
| `Action server: /recognize_objects not available` | Optional object‑recognition feature of RViz |
| `KDL does not support a root link with an inertia` | The NAO root (`Torso`) has mass; only affects KDL's dynamics, not planning |

---

## 9. The same recipe for any robot

| Step | Your robot |
|------|------------|
| 1 | ros2_control with one `JointTrajectoryController` per arm/group, working with `ros2 action send_goal` |
| 2 | SRDF: groups (`<chain base_link tip_link>`), named poses, end effector |
| 3 | `collisions_updater` to fill `<disable_collisions>` |
| 4 | `kinematics.yaml` (KDL; `position_only_ik` if the arm has < 6 joints) |
| 5 | `joint_limits.yaml` with accelerations |
| 6 | `moveit_controllers.yaml` with your controller names and joints |
| 7 | Launch: your simulation + `move_group` + RViz with `MoveItConfigsBuilder` |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [MoveIt Overview & Install](moveit_overview) | [10 · MoveIt 2](moveit_overview) | [MoveIt from Python](moveit_python) |
