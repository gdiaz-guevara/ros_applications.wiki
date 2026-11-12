🏠 [Home](Home) › [10 · MoveIt 2](moveit_overview) › **MoveIt from Python**

# MoveIt from Python (`moveit_py`)

Clicking in RViz is great for testing; real applications send goals **from code**. `moveit_py` is MoveIt 2's official Python API.

**Three kinds of goals** — all in one example:

| Goal | Example | When to use |
|------|---------|-------------|
| **Named pose** | `configuration_name="arm_forward"` | Fixed positions you defined in the SRDF (home, ready…) |
| **Joint goal** | `[-0.5, -0.6, 1.0, 1.0, 0.0]` rad | You know the joint angles |
| **Cartesian goal** | hand at `(x, y, z)` in the `Torso` frame | You know **where** the hand must go, not the angles → IK |

---

## 1. Run it

**Terminal 1** — robot + MoveIt (from the previous page):

```bash
ros2 launch nao_moveit_config nao_moveit.launch.py
```

**Terminal 2** — when you see `You can start planning now!`:

```bash
ros2 launch nao_moveit_config nao_moveit_py.launch.py
```

✅ **Checkpoint** — the right arm moves in Gazebo and RViz, and the terminal prints:

```text
MoveItPy ready
Planning: named pose "arm_forward"
  plan found, executing...
Planning: joint goal
  plan found, executing...
Planning: hand to (0.15, -0.10, 0.10)
  plan found, executing...
Planning: named pose "home"
  plan found, executing...
Done
```

(In our test the arm ended exactly at `home`: `RShoulderPitch = 1.5`.)

> 💡 After `Done` you may see `process has died [... exit code -11]`. It is a known `moveit_py` crash **while shutting down**; everything before it worked. Ignore it.

---

## 2. The script — `scripts/nao_moveit_py.py`

```python
#!/usr/bin/env python3
"""Plan and execute NAO arm motions with the MoveIt 2 Python API (moveit_py).

Start the simulation + MoveIt first:
    ros2 launch nao_moveit_config nao_moveit.launch.py
Then:
    ros2 launch nao_moveit_config nao_moveit_py.launch.py
"""
import time

import rclpy
from geometry_msgs.msg import Pose
from moveit.core.robot_state import RobotState
from moveit.planning import MoveItPy
from rclpy.logging import get_logger

log = get_logger('nao_moveit_py')


def plan_and_execute(robot, arm, label):
    """Plan from the current state to the goal already set in `arm` and execute it."""
    log.info(f'Planning: {label}')
    result = arm.plan()
    if not result:
        log.error(f'  planning FAILED: {label}')
        return False
    log.info('  plan found, executing...')
    robot.execute(result.trajectory, controllers=[])
    return True


def main():
    rclpy.init()
    # MoveItPy reads all MoveIt parameters given by the launch file
    nao = MoveItPy(node_name='nao_moveit_py')
    right_arm = nao.get_planning_component('right_arm')
    robot_model = nao.get_robot_model()
    log.info('MoveItPy ready')
    time.sleep(3.0)   # let the action clients connect to the trajectory controllers

    # 1) Go to a NAMED pose defined in the SRDF
    right_arm.set_start_state_to_current_state()
    right_arm.set_goal_state(configuration_name='arm_forward')
    plan_and_execute(nao, right_arm, 'named pose "arm_forward"')
    time.sleep(1.0)

    # 2) Go to a JOINT goal (radians)
    goal = RobotState(robot_model)
    goal.set_joint_group_positions('right_arm', [-0.5, -0.6, 1.0, 1.0, 0.0])
    right_arm.set_start_state_to_current_state()
    right_arm.set_goal_state(robot_state=goal)
    plan_and_execute(nao, right_arm, 'joint goal')
    time.sleep(1.0)

    # 3) Go to a CARTESIAN goal: put the hand at a point (x, y, z) in the Torso frame.
    #    The arm has 5 joints, so we ask inverse kinematics for the POSITION only
    #    (position_only_ik in kinematics.yaml) and then plan to that joint solution.
    target = Pose()
    target.position.x, target.position.y, target.position.z = 0.15, -0.10, 0.10
    target.orientation.w = 1.0
    ik_state = RobotState(robot_model)
    ik_state.set_to_default_values()
    if ik_state.set_from_ik('right_arm', target, 'RWrist', 1.0):
        right_arm.set_start_state_to_current_state()
        right_arm.set_goal_state(robot_state=ik_state)
        plan_and_execute(nao, right_arm, 'hand to (0.15, -0.10, 0.10)')
    else:
        log.error('No IK solution: the point is out of reach')
    time.sleep(1.0)

    # 4) Back home
    right_arm.set_start_state_to_current_state()
    right_arm.set_goal_state(configuration_name='home')
    plan_and_execute(nao, right_arm, 'named pose "home"')

    log.info('Done')
    nao.shutdown()     # stop MoveItPy cleanly BEFORE rclpy (avoids a crash at exit)
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

### Line by line

| Code | Meaning |
|------|---------|
| `MoveItPy(node_name=...)` | Starts MoveIt *inside your node* (its own planning scene and trajectory execution). It reads the parameters given by the launch file |
| `get_planning_component('right_arm')` | Handle for one planning group of the SRDF |
| `set_start_state_to_current_state()` | Plan from where the robot is now (read from `/joint_states`) |
| `set_goal_state(configuration_name=...)` | Goal = named pose |
| `set_goal_state(robot_state=...)` | Goal = a full `RobotState` (joint values) |
| `RobotState.set_from_ik(group, pose, tip_link, timeout)` | **Inverse kinematics**: computes the joint values that put `tip_link` at `pose`. Returns `False` if unreachable |
| `plan()` | Runs the planner (OMPL RRTConnect) → `result.trajectory` |
| `execute(trajectory, controllers=[])` | Sends it to the controllers of `moveit_controllers.yaml` (`[]` = choose automatically) |
| `time.sleep(3.0)` after start | Lets the action clients connect to the controllers; without it the first execution fails with *"Action client not connected"* |

---

## 3. The launch file and the extra parameters

`moveit_py` needs a few extra parameters (which planning pipeline to use, planning time, scaling) in `config/moveit_py.yaml`:

```yaml
# Parameters for the Python API (moveit_py). Used by launch/nao_moveit_py.launch.py
planning_scene_monitor_options:
  name: "planning_scene_monitor"
  robot_description: "robot_description"
  joint_state_topic: "/joint_states"
  attached_collision_object_topic: "/moveit_cpp/planning_scene_monitor"
  publish_planning_scene_topic: "/moveit_cpp/publish_planning_scene"
  monitored_planning_scene_topic: "/moveit_cpp/monitored_planning_scene"
  wait_for_initial_state_timeout: 10.0

planning_pipelines:
  pipeline_names: ["ompl"]

plan_request_params:
  planning_attempts: 3
  planning_pipeline: ompl
  planner_id: "RRTConnectkConfigDefault"
  planning_time: 5.0
  max_velocity_scaling_factor: 0.5
  max_acceleration_scaling_factor: 0.5
```

`launch/nao_moveit_py.launch.py` builds the same configuration as `nao_moveit.launch.py` plus `.moveit_cpp(file_path='config/moveit_py.yaml')`, and passes everything to the script as parameters:

```python
"""Run scripts/nao_moveit_py.py with all the MoveIt parameters it needs.
(nao_moveit.launch.py must be running.)"""
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node
from moveit_configs_utils import MoveItConfigsBuilder


def generate_launch_description():
    nao_urdf = os.path.join(get_package_share_directory('nao_gz_controller'),
                            'urdf', 'nao_gazebo.urdf.xacro')
    moveit_config = (
        MoveItConfigsBuilder('nao', package_name='nao_moveit_config')
        .robot_description(file_path=nao_urdf)
        .robot_description_semantic(file_path='config/nao.srdf')
        .robot_description_kinematics(file_path='config/kinematics.yaml')
        .joint_limits(file_path='config/joint_limits.yaml')
        .trajectory_execution(file_path='config/moveit_controllers.yaml')
        .planning_pipelines(pipelines=['ompl'])
        .moveit_cpp(file_path='config/moveit_py.yaml')   # extra params for moveit_py
        .to_moveit_configs()
    )
    return LaunchDescription([
        Node(package='nao_moveit_config', executable='nao_moveit_py.py', output='screen',
             parameters=[moveit_config.to_dict(), {'use_sim_time': True}]),
    ])
```

> ⚠️ Running the script with `ros2 run` does **not** work: without the parameters from the launch file, `MoveItPy` does not know the robot. Always start it with its launch file.

---

## 4. Cartesian goals and the workspace

With `set_from_ik` you think in **meters** instead of angles. The pose is expressed in the planning frame (`Torso`: x forward, y left, z up). Some points are **out of reach** — `set_from_ik` returns `False`. Try:

| Target (x, y, z) | Expected |
|------------------|----------|
| (0.15, −0.10, 0.10) | ✅ reachable (right side, in front of the chest) |
| (0.10, −0.20, 0.00) | try it |
| (0.50, 0.00, 0.00) | ❌ too far: the NAO arm is ~0.22 m long |

To know where the hand is now, use TF: `ros2 run tf2_ros tf2_echo Torso RWrist`.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Connect MoveIt to Your Robot](moveit_own_robot) | [10 · MoveIt 2](moveit_overview) | [📝 MoveIt Activity](moveit_activity) |
