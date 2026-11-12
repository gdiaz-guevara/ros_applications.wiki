🏠 [Home](Home) › **0 · Setup**

# ⚙️ Environment Setup

This page prepares your computer for **the whole course**. Do it once at the beginning of the semester and you will not have to install anything else later.

**Target platform**

| Component | Version |
|-----------|---------|
| Operating system | Ubuntu 24.04 (Noble) |
| ROS 2 | **Jazzy Jalisco** |
| Simulator | **Gazebo Harmonic** (installed through `ros-jazzy-ros-gz`) |

> ⚠️ Other combinations (Humble + Fortress, Kilted, etc.) use different package names and message types. If you use a different version, expect small differences.

---

## 1. Install ROS 2 Jazzy

Follow the official guide: **https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html** (install `ros-jazzy-desktop`).

Then add ROS to every new terminal:

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

✅ **Checkpoint**

```bash
echo $ROS_DISTRO          # → jazzy
ros2 run demo_nodes_cpp talker   # Ctrl+C to stop
```

---

## 2. Install all the course packages

One command installs every tool used in the course:

```bash
sudo apt update
sudo apt install -y \
  python3-colcon-common-extensions python3-rosdep \
  ros-jazzy-turtlesim ros-jazzy-tf2-tools ros-jazzy-tf2-ros \
  ros-jazzy-xacro ros-jazzy-urdf-launch ros-jazzy-joint-state-publisher-gui \
  ros-jazzy-ros-gz \
  ros-jazzy-teleop-twist-keyboard \
  ros-jazzy-slam-toolbox \
  ros-jazzy-navigation2 ros-jazzy-nav2-bringup \
  ros-jazzy-robot-localization \
  ros-jazzy-ros2-control ros-jazzy-ros2-controllers ros-jazzy-gz-ros2-control \
  ros-jazzy-ros2-controllers-test-nodes \
  ros-jazzy-moveit ros-jazzy-moveit-resources-panda-moveit-config ros-jazzy-moveit-py
sudo apt upgrade     # keep every ROS package at the same version (MoveIt needs it)
```

| Package | Used in |
|---------|---------|
| `turtlesim`, `tf2_tools` | Module 1 — TF2 |
| `xacro`, `urdf_launch`, `joint_state_publisher_gui` | Module 2 — URDF |
| `ros_gz` (Gazebo Harmonic + `ros_gz_sim` + `ros_gz_bridge`) | Modules 3–7 |
| `teleop_twist_keyboard` | Driving the robot with the keyboard |
| `slam_toolbox` | Module 5 — SLAM |
| `navigation2`, `nav2_bringup` | Modules 6–7 — Nav2 |
| `robot_localization` | Module 7 — EKF + GPS |
| `ros2_control`, `ros2_controllers`, `gz_ros2_control`, `ros2_controllers_test_nodes` | Module 9 — ros2_control |
| `moveit`, `moveit_resources_panda_moveit_config`, `moveit_py` | Module 10 — MoveIt 2 |

✅ **Checkpoint**

```bash
gz sim --version                      # → Gazebo Sim, version 8.x.x (Harmonic)
ros2 pkg prefix slam_toolbox nav2_bringup robot_localization
```

---

## 3. Create the course workspace

All the packages of the course live in **one** workspace called `ras_ws`:

```bash
mkdir -p ~/ras_ws/src
cd ~/ras_ws
colcon build
echo "source ~/ras_ws/install/setup.bash" >> ~/.bashrc
```

Your workspace will grow like this during the semester:

```text
~/ras_ws/
└── src/
    ├── learning_tf2_py/      # Module 1
    ├── rasbot_description/   # Module 2
    ├── p3dx_gazebo/          # Modules 4–5
    └── ras_navigation/       # Modules 5–7
```

---

## 4. Get the course assets (meshes and models)

Some files cannot be written by hand: the **3D meshes** of the Pioneer 3‑DX and the **turtlebot3_world** model. Clone the course repository **outside** your workspace and copy them when a page asks you to:

```bash
cd ~
git clone https://github.com/gdiaz-guevara/ros_applications.git
```

| Asset | Location in the repository | Needed in |
|-------|----------------------------|-----------|
| P3DX meshes (`.stl`) + RPLIDAR mesh (`.dae`) | `rasbot_description/meshes/p3dx/` | [Building the Robot Base](Building-the-Robot-Base) |
| `turtlebot3_world` Gazebo model | `p3dx_gazebo/models/turtlebot3_world/` | [SLAM Implementation](slam_implementation) |

---

## 5. The 3 commands you will use every day

```bash
cd ~/ras_ws
colcon build --symlink-install    # build (symlink: Python/launch edits apply without rebuilding)
source install/setup.bash         # make the new packages visible in THIS terminal
```

> ⚠️ **"Package not found"** right after creating a package almost always means you forgot `source install/setup.bash` in that terminal. Every new terminal needs it (the `.bashrc` line above does it automatically).

> 💡 Running several simulations on the same network (e.g., a classroom)? Give every student a different domain so your robots do not mix: `export ROS_DOMAIN_ID=<your number 1-100>` (add it to `~/.bashrc`).

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [🏠 Home](Home) | [0 · Setup](Environment-Setup) | **Next module:** [Introduction to TF2](Introduction-to-TF2) |
