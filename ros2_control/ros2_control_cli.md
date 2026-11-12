🏠 [Home](Home) › [9 · ros2_control](ros2_control_overview) › **CLI & Tools**

# ros2_control: CLI and Tools

Everything in ros2_control can be inspected and changed **at runtime** from the terminal. Learn these commands first: you will use them in every example and they are your main debugging tool.

> 💡 Start any robot of this module (e.g. `ros2 launch nao_gz_controller nao_gz.launch.py`) and try each command while you read.

---

## 1. Inspecting the system

| Command | Shows |
|---------|-------|
| `ros2 control list_controllers` | Loaded controllers, their type and state (`active` / `inactive` / `unconfigured`) |
| `ros2 control list_hardware_components` | Hardware plugins (e.g. `gz_ros2_control/GazeboSimSystem`) and their lifecycle state |
| `ros2 control list_hardware_interfaces` | Every command/state interface, and whether a command interface is **claimed** |
| `ros2 control list_controller_types` | All controller plugins installed on the computer |
| `ros2 control view_controller_chains` | PDF diagram of chained controllers (`/tmp/controller_diagram.gv.pdf`) |

Example output on the P3DX:

```text
$ ros2 control list_controllers
diff_drive_controller   diff_drive_controller/DiffDriveController      active
joint_state_broadcaster joint_state_broadcaster/JointStateBroadcaster  active

$ ros2 control list_hardware_interfaces
command interfaces
	diff_drive_controller/angular/velocity [available] [unclaimed]
	diff_drive_controller/linear/velocity [available] [unclaimed]
	p3dx_left_wheel_joint/velocity [available] [claimed]
	p3dx_right_wheel_joint/velocity [available] [claimed]
state interfaces
	base_caster_swivel_joint/position
	...
	p3dx_left_wheel_joint/position
	p3dx_left_wheel_joint/velocity
```

`[claimed]` = an active controller owns it. `diff_drive_controller/linear/velocity` are **reference interfaces** that another controller could chain to.

---

## 2. Starting controllers: the `spawner`

The `spawner` (package `controller_manager`) waits for the controller manager, then **loads → configures → activates** one or more controllers. It is what you put in launch files:

```bash
ros2 run controller_manager spawner joint_state_broadcaster
ros2 run controller_manager spawner diff_drive_controller --param-file config/p3dx_controllers.yaml
ros2 run controller_manager spawner ctrl_a ctrl_b ctrl_c          # several at once
ros2 run controller_manager spawner head_position_controller --inactive   # load + configure only
```

| Option | Effect |
|--------|--------|
| `-p, --param-file FILE` | Load the controller parameters from a YAML |
| `--inactive` | Leave it configured but not active |
| `--load-only` | Leave it unconfigured |
| `-c NAME` | Other controller manager (e.g. namespaced robots) |
| `-u, --unload-on-kill` | Unload the controller when the spawner is stopped (Ctrl+C) |

In a launch file, start them **in order** with event handlers — the broadcaster first:

```python
RegisterEventHandler(OnProcessExit(target_action=spawn_entity, on_exit=[jsb_spawner])),
RegisterEventHandler(OnProcessExit(target_action=jsb_spawner, on_exit=[other_spawners])),
```

---

## 3. Changing controllers at runtime

```bash
# Load (and optionally activate) a controller declared in the controller_manager YAML
ros2 control load_controller head_position_controller --set-state inactive

# Change the state of one controller
ros2 control set_controller_state head_position_controller active
ros2 control set_controller_state head_position_controller inactive

# Swap two controllers that use the SAME joints in one atomic step
ros2 control switch_controllers --deactivate joint_trajectory_controller_head \
                                --activate   head_position_controller

# Remove it completely
ros2 control unload_controller head_position_controller
```

> ⚠️ Activating a controller whose command interfaces are already **claimed** fails with *"Resource conflict for controller …"*. Always deactivate the owner in the same `switch_controllers` call.

---

## 4. Talking to the controllers

Each controller exposes its API under its own name:

| Controller | Interface |
|-----------|-----------|
| `joint_state_broadcaster` | publishes `/joint_states`, `/dynamic_joint_states` |
| `joint_trajectory_controller_*` | action `~/follow_joint_trajectory`, topic `~/joint_trajectory`, state `~/controller_state` |
| `*_position_controller` (group) | topic `~/commands` (`std_msgs/Float64MultiArray`, one value per joint in YAML order) |
| `diff_drive_controller` | subscribes `~/cmd_vel` (**`geometry_msgs/TwistStamped`** in Jazzy), publishes `~/odom` and TF |

(`~` = the controller name, e.g. `/diff_drive_controller/cmd_vel`.)

```bash
ros2 action list            # → /joint_trajectory_controller_head/follow_joint_trajectory ...
ros2 topic list | grep diff_drive
ros2 topic info /diff_drive_controller/cmd_vel -v
```

---

## 5. Graphical tools

```bash
sudo apt install ros-jazzy-rqt-joint-trajectory-controller ros-jazzy-rqt-controller-manager
ros2 run rqt_joint_trajectory_controller rqt_joint_trajectory_controller   # sliders for any JTC
ros2 run rqt_controller_manager rqt_controller_manager                     # start/stop controllers
```

---

## 6. Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| Spawner dies with `Switch controller timed out` | The simulation is **paused** (Gazebo started without `-r`): the controller manager only updates while time advances |
| `waiting for service /controller_manager/list_controllers` forever | No controller manager: the `gz_ros2_control-system` plugin is missing in the URDF, or (without Gazebo) `ros2_control_node` is not running |
| `Loader for controller 'x' not found` / `type not declared` | The controller is not listed with its `type:` under `controller_manager: ros__parameters:` |
| `Resource conflict for controller` | Another active controller claims the same command interface → `switch_controllers` |
| `Joint 'x' not found` / interface missing | Joint names in the controller YAML ≠ joints in the `<ros2_control>` block, or interface type missing (e.g. controller wants `velocity` state) |
| Robot does not move with `cmd_vel` | `diff_drive_controller` needs **TwistStamped** on `/diff_drive_controller/cmd_vel` |
| No TF for some joints | Joint not in the `<ros2_control>` block → not in `/joint_states` → add it with state interfaces only |
| Gazebo crashes when the controller manager loads | Mixed installations: another workspace in your environment provides its own `controller_manager`. Check `ros2 pkg prefix controller_manager` → must be `/opt/ros/jazzy` |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [ros2_control Overview](ros2_control_overview) | [9 · ros2_control](ros2_control_overview) | [Example: NAO Humanoid](ros2_control_nao) |
