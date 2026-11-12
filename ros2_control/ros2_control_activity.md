🏠 [Home](Home) › [9 · ros2_control](ros2_control_overview) › **ros2_control Activity**

# 📝 ros2_control Activities

Four parts, from the NAO to the Jackal. Parts 1–3 are **required**; ⭐ parts are bonus.

**Before you start**

- Read the whole module: [Overview](ros2_control_overview), [CLI](ros2_control_cli), [NAO](ros2_control_nao), [Diff drive](ros2_control_diff_drive), [Hardware interface](ros2_control_hardware).
- Make sure the two examples run on your computer: the NAO waves (`nao_wave.py` → `error_code=0`) and the P3DX drives the square (`square_drive.py`).
- Keep **one** simulation open at a time, and close Gazebo (Ctrl+C in the launch terminal) before starting the next one.

---

# Part 1 — NAO choreography (Joint Trajectory Controllers)

Write `nao_choreography.py` (in your own package, or copy `nao_wave.py` as a starting point) that performs a **choreography of at least 15 s** using **at least 3 controllers at the same time** (head + both arms; legs are optional).

**Requirements**

1. Send the goals of the different controllers **without waiting** for each other, so the body parts move simultaneously (send all goals first, then wait for all results — look at how `nao_wave.py` does it).
2. Each arm trajectory has **at least 6 waypoints**.
3. Respect the joint limits: read them from the `<ros2_control>` block of `nao_gazebo.urdf.xacro` (`<param name="min/max">`).
4. Print the `error_code` of every result. All must be `0`.
5. The NAO must **not fall** during the choreography.

**Questions**

- What happens if two waypoints have the same `time_from_start`? And if a goal is sent while the previous one is still executing?
- Send a goal with a position **outside** the joint limits. What does the hardware do?
- ⭐ Bend both knees (squat) slowly and stand up again without falling. Which joints must move together?

---

# Part 2 — The Jackal with `diff_drive_controller`

Until now the Jackal was moved by Gazebo's `DiffDrive` plugin ([Jackal in Gazebo](jackal_gazebo)). Replace it with ros2_control, following the P3DX example step by step.

## 2.1 Create the package `jackal_ros2_control`

```text
jackal_ros2_control/
├── CMakeLists.txt / package.xml        ← depend on jackal_description, jackal_gazebo, gz_ros2_control, ...
├── config/jackal_controllers.yaml
├── launch/jackal_ros2_control.launch.py
└── urdf/jackal_ros2_control.urdf.xacro
```

## 2.2 URDF

- Include `$(find jackal_description)/urdf/jackal.urdf.xacro` — **do not** include `jackal_gz.urdf.xacro` (it contains the `DiffDrive` plugin; two systems driving the same wheels fight each other).
- Add a `<ros2_control>` block with the **four** wheel joints (`front_left_wheel`, `rear_left_wheel`, `front_right_wheel`, `rear_right_wheel`): command `velocity`, states `position` and `velocity`.
  💡 Write a small xacro macro for one wheel and call it 4 times.
- Add the `gz_ros2_control-system` plugin pointing to your YAML.

## 2.3 Controllers YAML

- `joint_state_broadcaster` + `diff_drive_controller`.
- The Jackal is **skid‑steer**: two wheels per side → `left_wheel_names` and `right_wheel_names` are lists of 2.
- `wheel_separation` and `wheel_radius`: take them from the properties of `jackal.urdf.xacro` (`track`, `wheel_radius`). Do not invent them.

## 2.4 Launch

Start from `p3dx_ros2_control.launch.py`: change the packages, the xacro, the entity name (`jackal`) and the worlds package (`jackal_gazebo`). Bridge only `/clock` and the front LiDAR (`/front/scan`, if you keep the sensor block).

## 2.5 Test

```bash
ros2 launch jackal_ros2_control jackal_ros2_control.launch.py
ros2 control list_controllers        # both active
ros2 control list_hardware_interfaces  # 4 velocity command interfaces [claimed]
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args \
  -p stamped:=true -r cmd_vel:=/diff_drive_controller/cmd_vel
```

## 2.6 Calibrate the odometry (the interesting part)

1. Drive **straight 2 m** and compare `/diff_drive_controller/odom` with Gazebo's real pose (`gz model -m jackal -p`). Do they agree?
2. Now **turn in place 360°** (publish `angular.z` for a fixed time, or use the teleop) and compare the **yaw** of the odometry with the real yaw from Gazebo.
3. You will find that the odometry over‑estimates the rotation. Explain **why** for a skid‑steer robot (hint: what do the wheels do on the ground when the robot turns in place?).
4. Compute a correction and set `wheel_separation_multiplier` in the YAML. Repeat the test and report the error before and after.

**Deliver** a table: *test, odometry, Gazebo ground truth, error* — before and after calibration.

---

# Part 3 — Switching controllers on the Jackal

Add a second controller to the Jackal: `velocity_controllers/JointGroupVelocityController` named `wheels_velocity_controller` with the four wheels, **loaded inactive**.

1. Switch: deactivate `diff_drive_controller`, activate `wheels_velocity_controller`.
2. Publish on `/wheels_velocity_controller/commands` (`std_msgs/msg/Float64MultiArray`, one value per wheel, rad/s) to:
   - drive straight,
   - spin in place,
   - spin **only the left side** — what does the robot do?
3. Try to activate both controllers at the same time. Copy the error message and explain it with the words *command interface* and *claimed*.
4. Switch back to `diff_drive_controller`. Does its odometry still make sense? Why?

---

# ⭐ Part 4 — Bonus challenges

| Challenge | Description |
|-----------|-------------|
| **Mock Jackal** | Add a `use_mock_hardware` argument and a mock launch file (like `p3dx_mock.launch.py`). Show the odometry square in RViz without Gazebo |
| **Your own hardware** | Adapt `my_robot_hardware` ([Hardware interface](ros2_control_hardware)) to the Jackal's 4 wheels and run the controllers on it |
| **SLAM with ros2_control** | Map `small_house.world` with the Jackal driven by `diff_drive_controller` (the odometry now comes from the controller) |
| **EasyNav with ros2_control** | EasyNav can publish `TwistStamped`: make it command `/diff_drive_controller/cmd_vel` and navigate the house |
| **Gripper / arm** | Mount the 6‑DOF arm of [URDF Activity 4](Activity-urdf) on the P3DX and control it with a `JointTrajectoryController` |

---

# Deliverables

- Your packages (Git link or zip): choreography script, `jackal_ros2_control`
- Video (1–2 min): NAO choreography + Jackal driven with `diff_drive_controller`
- PDF report:
  - answers to the questions of Parts 1 and 3
  - calibration table and explanation of Part 2
  - screenshots of `ros2 control list_controllers` and `list_hardware_interfaces` for the Jackal

# Evaluation

| Criterion | Points |
|-----------|--------|
| Part 1 — choreography (≥ 15 s, 3 controllers, all `error_code` 0, NAO standing) | 25 |
| Part 2 — Jackal driven by `diff_drive_controller` | 30 |
| Part 2 — odometry calibration with before/after table and explanation | 20 |
| Part 3 — controller switching + answers | 15 |
| Report and video | 10 |
| ⭐ Each bonus challenge | +10 |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Writing a Hardware Interface](ros2_control_hardware) | [9 · ros2_control](ros2_control_overview) | **Next module:** [MoveIt Overview & Install](moveit_overview) |
