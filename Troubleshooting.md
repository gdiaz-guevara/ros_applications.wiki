🏠 [Home](Home) › **Troubleshooting**

# 🆘 Troubleshooting & FAQ

The most common problems of the course, grouped by module. Use **Ctrl+F** with the error message you see.

> 💡 **First, always:** (1) did you `colcon build`? (2) did you `source install/setup.bash` in **this** terminal? (3) are all simulation nodes using `use_sim_time:=true`?

---

## General ROS 2

| Symptom / message | Cause | Fix |
|-------------------|-------|-----|
| `Package 'xxx' not found` | Workspace not sourced, or build failed | `colcon build` → read errors → `source install/setup.bash` |
| `No executable found` | Entry point missing in `setup.py` | Add it to `console_scripts` and rebuild |
| Launch file not found | Not listed in `data_files` (Python) / `install(DIRECTORY …)` (CMake) | Add it and rebuild |
| Edits to a Python node have no effect | Built without `--symlink-install` | Rebuild, or build with `--symlink-install` |
| Nodes of a classmate appear in my `ros2 topic list` | Same `ROS_DOMAIN_ID` on the same network | `export ROS_DOMAIN_ID=<unique number>` |
| `process has died [... exit code 1]` | The node crashed | Scroll up: the Python traceback is above that line |

## TF2

| Symptom | Fix |
|---------|-----|
| `"frame" passed to lookupTransform argument target_frame does not exist` | The broadcaster is not running yet or the name is wrong → `ros2 run tf2_tools view_frames` |
| Node publishes once and freezes | `while ...: rate.sleep()` without spinning → use `create_timer` ([Dynamic Frame](Dynamic-Frame)) |
| Static broadcaster dies when launched | Missing `arguments=[...]` in the launch file ([Static Broadcaster](Static-Transform-Broadcaster)) |
| RViz: `Frame [world] does not exist` | Set Fixed Frame to a frame that is published |

## URDF / Xacro

| Symptom | Fix |
|---------|-----|
| `Failed to find root link: Two root links found` | A link is not connected by any joint |
| `XML or text declaration not at start of entity` | Spaces/blank lines before `<?xml ...?>` |
| `Joint [x] is of type REVOLUTE but it does not specify limits` | Add `<limit lower upper effort velocity/>` |
| Robot invisible, `Could not load resource [package://...]` | Mesh missing in `meshes/` or package not rebuilt |
| Wheel spins like a propeller | Wrong/missing `<axis>` (default is `1 0 0`) |
| `KDL does not support a root link with an inertia` | Harmless warning; add an empty `base_footprint` root to remove it |
| Check any file | `xacro file.urdf.xacro > /tmp/r.urdf && check_urdf /tmp/r.urdf` |

## Gazebo Sim

| Symptom | Fix |
|---------|-----|
| Sensor topic never appears (no error!) | The world lacks the sensor's **system** (`Sensors`, `Imu`, `NavSat`…) — see [Sensors § 2](sensors_in_gazebo_sim) |
| After adding a plugin, nothing moves / GUI empty | Declaring a plugin disables the defaults → add Physics, UserCommands, SceneBroadcaster |
| Noise has no effect | `<noise>` in the wrong place → `gz sdf -k` shows *"not defined in SDF"* ([Noise](sensors_noise_in_gazebo_sim)) |
| `Unable to find uri[model://...]` | Folder not in `GZ_SIM_RESOURCE_PATH` ([Fuel](fuel_models)) |
| Gazebo frozen at start | Downloading a Fuel model; wait or `gz fuel download` first |
| Contact sensor silent | Topic must be inside `<contact>`, and `<collision>` must be the collision **name** |
| GPS sensor silent | Use type `navsat` + `gz-sim-navsat-system` + `<spherical_coordinates>` |
| Black screen / OGRE errors on a VM | `export LIBGL_ALWAYS_SOFTWARE=1` (slow) or use a machine with a GPU |
| Two Gazebo instances interfere | Kill old `gz sim` processes, or set different `GZ_PARTITION` values |

## ROS 2 ↔ Gazebo bridge

| Symptom | Fix |
|---------|-----|
| Robot does not move with `cmd_vel` | Bridge type must be `geometry_msgs/msg/Twist`; simulation paused? `ros2 topic info /cmd_vel -v` |
| Robot keeps moving after Ctrl+C | DiffDrive keeps the last command → publish a zero Twist |
| No `odom → base_link` | `tf` bridge entry missing, or the gz topic is wrong (`/model/p3dx/pose` with OdometryPublisher) |
| RViz model frozen, TF warnings about time | RViz/nodes not using sim time → `--ros-args -p use_sim_time:=true` |
| Robot spawns but falls through the floor / explodes | Bad inertias (zero or huge) or overlapping collisions |

## SLAM

| Symptom | Fix |
|---------|-----|
| No `/map` | `/scan` missing or TF `odom → rplidar_link` broken; check `ros2 topic hz /scan` |
| Map warped / doubled walls | Poor odometry ([Better Odometry](odom_plugin)), driving too fast |
| `Message Filter dropping message` | Timestamps vs TF: check sim time and the `odom → base_link` publisher |

## Nav2

| Symptom | Fix |
|---------|-----|
| `Timed out waiting for transform from base_link to map` | Set the initial pose with **2D Pose Estimate** |
| `inflation radius ... is smaller than the computed inscribed radius` | `inflation_radius` must be > `robot_radius` |
| `Failed to create plan` | Goal inside an obstacle/inflation, or wrong initial pose |
| Robot jumps between two positions | SLAM and AMCL running at the same time (two `map → odom`) |
| Navigation nodes never become active | Check the first `[ERROR]` lines of the launch output (usually a frame name or a missing topic) |

## Outdoor navigation

| Symptom | Fix |
|---------|-----|
| `/odometry/gps` missing | `navsat_transform` needs `/gps/fix`, `/imu/data` and `/odometry/global` |
| Robot heads the wrong way | IMU missing or wrong yaw convention (`yaw_offset`, `use_odometry_yaw`) |
| GPS waypoints never finish | `ros2 action list` must show `/follow_gps_waypoints`; Nav2 active? |

## EasyNav (Jackal)

| Symptom | Fix |
|---------|-----|
| `Package 'easynav_system' not found` | Source `~/easynav_ws/install/setup.bash` before `~/ras_ws` |
| EasyNav fails to configure: frequency error | A plugin `rt_freq`/`freq` is higher than its system cycle (`system_node.rt_freq`) |
| EasyNav fails to configure: file not found | `map_path_file` / `navmap_path_file` points to a map not in `ras_navigation/maps` (rebuild after adding maps) |
| TF errors with `base_footprint` | Point frame parameters to `base_link` and check `view_frames` |
| EasyNav starts before Gazebo is ready | Increase the 20 s `TimerAction` in `easynav_core.launch.py` |
| A Dummy plugin uses 100 % of a CPU core | Set its `cycle_time_rt` / `cycle_time_nort` to `0.0` |
| `.navmap` fails to load (Boost) | Re‑bake it from the `.pcd` ([Outdoor](easynav_outdoor)) |
| Robot stops near obstacles and does not move | `obstacle_close` / collision reflex acting: check `safe_distance` and `robot_geometry` |
| Everything shuts down suddenly | The recovery `shutdown` mitigation (e.g., `ros_graph` found a miswired topic) — read the diagnostics |

## ros2_control

See the full table in [ros2_control CLI § 6](ros2_control_cli). The most common ones:

| Symptom | Fix |
|---------|-----|
| Spawners die with `Switch controller timed out` | Gazebo started paused: use `-r` in `gz_args` |
| Robot ignores `/diff_drive_controller/cmd_vel` | It needs `TwistStamped` (teleop: `-p stamped:=true`) |
| `Resource conflict for controller` | Two controllers want the same command interface → `ros2 control switch_controllers` |
| Gazebo crashes when loading `gz_ros2_control` | Another workspace in your environment provides `controller_manager`; `ros2 pkg prefix controller_manager` must be `/opt/ros/jazzy` |

## MoveIt 2

| Symptom | Fix |
|---------|-----|
| `move_group` / RViz die with `symbol lookup error ... libfastcdr ... undefined symbol` | ROS packages at different versions: `sudo apt update && sudo apt upgrade` (if interrupted: `sudo dpkg --configure -a`) |
| RViz: `class moveit_rviz_plugin/MotionPlanning ... does not exist` (as a Panel) | Add MotionPlanning as a **Display** (Add → MotionPlanning), not as a panel |
| Plan works, Execute fails: `Action client not connected` / `Unable to identify any set of controllers` | Controller names/joints in `moveit_controllers.yaml` ≠ ros2_control controllers; or the controllers are not active (`ros2 control list_controllers`) |
| Goal marker red / `No IK solution` | Pose out of reach or in collision. For arms with < 6 joints use `position_only_ik: true` and *Approx IK Solutions* |
| `moveit_py` script: `exit code -11` after it finished | Known crash at shutdown; harmless if the motions succeeded |
| `MoveItPy` cannot find the robot | Run the script with its launch file (it passes all MoveIt parameters), not with `ros2 run` |
| `No 3D sensor plugin(s) defined for octomap updates` | Informational: no depth camera configured |

---

Didn't find your problem? Search the error on https://robotics.stackexchange.com (tag `ros2`) or the Nav2 / Gazebo GitHub issues — and tell your instructor so it can be added here.

---

⬅️ Back to [🏠 Home](Home)

---

⬅️ Back to [🏠 Home](Home)

---

⬅️ Back to [🏠 Home](Home)

---

⬅️ Back to [🏠 Home](Home)

---

⬅️ Back to [🏠 Home](Home)
