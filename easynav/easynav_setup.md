🏠 [Home](Home) › [8 · Jackal + EasyNav](jackal_description) › **Setup & ras_navigation**

# EasyNav Setup and the `ras_navigation` Package

This page installs EasyNav on ROS 2 Jazzy and explains how our `ras_navigation` package launches **the simulator + EasyNav with a single command**, where **the YAML file you pass decides the whole behavior**.

---

## 1. Install EasyNav (ROS 2 Jazzy, Ubuntu 24.04)

We build the **tagged** source versions (the ones used in class) and install the binaries for the 3D map managers:

```bash
# 1. Workspace and tagged repositories
mkdir -p ~/easynav_ws/src && cd ~/easynav_ws/src
git clone -b 0.5.0 https://github.com/EasyNavigation/EasyNavigation.git
git clone -b 0.5.0 https://github.com/EasyNavigation/easynav_plugins.git
git clone -b 0.6.0 https://github.com/EasyNavigation/NavMap.git
git clone -b 1.2.0 https://github.com/fmrico/yaets.git

# 2. System binaries for 3D maps
sudo apt install ros-jazzy-easynav ros-jazzy-easynav-bonxai-maps-manager \
  ros-jazzy-easynav-navmap-maps-manager

# 3. Dependencies (first time: sudo rosdep init && rosdep update)
cd ~/easynav_ws
rosdep install --from-paths src --ignore-src -y -r

# 4. Build in Release mode
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

Source it in **every** terminal, **before** your course workspace (add the lines to `~/.bashrc`):

```bash
source /opt/ros/jazzy/setup.bash
source ~/easynav_ws/install/setup.bash
source ~/ras_ws/install/setup.bash
```

✅ **Checkpoint**

```bash
ros2 pkg prefix easynav_system
ros2 easynav plugins        # lists every installed planner, controller, localizer, maps manager
```

> ⚠️ **Frames (`base_footprint`):** EasyNav uses `base_footprint` as its default `robot_footprint_frame`. The original Clearpath Jackal description did **not** have that frame, which caused severe TF errors — so the course's `jackal_description` adds it as a fixed child of `base_link` (`base.urdf.xacro`). If you use another robot, check with `ros2 run tf2_tools view_frames` that every frame named in your YAMLs exists (e.g. `base_frame: base_link` in `slam.yaml`), and add `base_footprint` to the URDF if it is missing.

---

## 2. Packages you need in `~/ras_ws/src`

| Package | Content |
|---------|---------|
| `jackal_description` | Jackal URDF/Xacro + meshes ([page](jackal_description)) |
| `jackal_gazebo` | Worlds, models, modular launch files, bridge ([page](jackal_gazebo)) |
| `ras_navigation` | SLAM + EasyNav launch files, YAML stacks, maps, RViz configs |

Copy them from the course repository and build:

```bash
cd ~/ras_ws && colcon build --symlink-install && source install/setup.bash
```

---

## 3. One package, two navigation frameworks — who is who

`ras_navigation` holds the configuration of **both** navigation modules of the course. They do **not** depend on each other; use this table to know which files belong to which:

| Used by | Robot | Launch | Config |
|---------|-------|--------|--------|
| **SLAM** (both) | P3DX: `/scan` · Jackal: `/front/scan` | `slam.launch.py` | `slam.yaml` |
| **Nav2** ([module 6](nav_overview)) | P3DX | `nav2_robot.launch.py` | `nav2.yaml` |
| **Nav2 outdoor** ([module 7](nav_sat_concepts)) | P3DX | `dual_ekf_navsat.launch.py`, `gps_waypoint_follower.launch.py` | `dual_ekf_navsat_params.yaml`, `nav2_no_map_params.yaml` |
| **EasyNav** (this module) | Jackal | `easynav.launch.py` → `easynav_core.launch.py` | `*.params.yaml` (below) |

> 💡 **Rule of thumb:** files ending in **`.params.yaml`** are EasyNav stacks; `nav2*.yaml` / `dual_ekf*` are Nav2. The scan topic in `slam.yaml` must match your robot (`/scan` for the P3DX, `/front/scan` for the Jackal).

---

## 4. Launch files

```mermaid
flowchart LR
    U["ros2 launch ras_navigation easynav.launch.py<br/>config_file:=... rviz_file:=... world_name:=..."]
    U --> P["playground<br/>jackal_gazebo/jackal_gazebo.launch.py<br/>(world + robot + bridge)"]
    U --> C["easynav_core.launch.py"]
    C -- "after 20 s" --> E["easynav_system/system_main<br/>--params-file config/&lt;config_file&gt;"]
    C --> R["rviz2 -d rviz/&lt;rviz_file&gt;"]
```

### `easynav.launch.py` — the entry point

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.substitutions import FindPackageShare

def generate_launch_description():
    pkg_ras_navigation = FindPackageShare('ras_navigation')

    config_file_arg = DeclareLaunchArgument(
        'config_file',
        default_value='costmap.rpp.params.yaml',
        description='Archivo de parámetros de EasyNav (indoor: costmap.rpp.params.yaml, outdoor: gps.params.yaml / mpc.params.yaml)'
    )

    playground_pkg_arg = DeclareLaunchArgument(
        'playground_pkg',
        default_value='jackal_gazebo',
        description='Package to use for the playground (e.g., jackal_gazebo, easynav_gazebo_sim)'
    )

    playground_launch_arg = DeclareLaunchArgument(
        'playground_launch',
        default_value='jackal_gazebo.launch.py',
        description='Launch file for the playground (e.g., jackal_gazebo.launch.py, easynav_gazebo_sim.launch.yaml)'
    )

    world_name_arg = DeclareLaunchArgument(
        'world_name',
        default_value='turtlebot3_world.sdf',
        description='World file to load (indoor: turtlebot3_world.sdf, outdoor: urjc_excavation.world)'
    )

    entity_arg = DeclareLaunchArgument('entity', default_value='jackal')
    x_arg = DeclareLaunchArgument('x', default_value='0.0')
    y_arg = DeclareLaunchArgument('y', default_value='0.0')
    z_arg = DeclareLaunchArgument('z', default_value='0.1')
    yaw_arg = DeclareLaunchArgument('yaw', default_value='0.0')

    params_file_path = PathJoinSubstitution([
        pkg_ras_navigation, 
        'config', 
        LaunchConfiguration('config_file')
    ])

    playground_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(PathJoinSubstitution([
            FindPackageShare(LaunchConfiguration('playground_pkg')), 
            'launch', 
            LaunchConfiguration('playground_launch')
        ])),
        launch_arguments={
            'world_name': LaunchConfiguration('world_name'),
            'entity': LaunchConfiguration('entity'),
            'x': LaunchConfiguration('x'),
            'y': LaunchConfiguration('y'),
            'z': LaunchConfiguration('z'),
            'yaw': LaunchConfiguration('yaw')
        }.items()
    )

    easynav_cmd = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(PathJoinSubstitution([pkg_ras_navigation, 'launch', 'easynav_core.launch.py'])),
        launch_arguments={
            'params_file': params_file_path,
            'use_rviz': 'true'
        }.items()
    )

    return LaunchDescription([
        config_file_arg,
        playground_pkg_arg,
        playground_launch_arg,
        world_name_arg,
        entity_arg,
        x_arg,
        y_arg,
        z_arg,
        yaw_arg,
        playground_cmd,
        easynav_cmd
    ])
```

| Argument | Default | Meaning |
|----------|---------|---------|
| `config_file` | `costmap.rpp.params.yaml` | Which EasyNav stack (file in `config/`) |
| `rviz_file` | `slam.rviz` | RViz config (file in `rviz/`) — read by `easynav_core.launch.py` |
| `world_name` | `turtlebot3_world.sdf` | World of `jackal_gazebo/worlds` |
| `playground_pkg` / `playground_launch` | `jackal_gazebo` / `jackal_gazebo.launch.py` | Which simulator launch to include — change these to use another robot |
| `entity`, `x`, `y`, `z`, `yaw` | `jackal`, 0, 0, 0.1, 0 | Robot name and spawn pose |

### `easynav_core.launch.py` — EasyNav + RViz

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, TimerAction, EmitEvent
from launch.events import Shutdown
from launch.conditions import IfCondition
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.actions import Node
from launch_ros.substitutions import FindPackageShare

def generate_launch_description():
    pkg_ras_navigation = FindPackageShare('ras_navigation')

    params_file_arg = DeclareLaunchArgument(
        'params_file',
        default_value=PathJoinSubstitution([pkg_ras_navigation, 'config', 'costmap.rpp.params.yaml']),
        description='EasyNav ROS 2 parameters file for costmap and mapping'
    )

    rviz_file_arg = DeclareLaunchArgument(
        'rviz_file',
        default_value='slam.rviz',
        description='Archivo de parámetros de EasyNav (indoor: costmap.rpp.params.yaml, outdoor: gps.params.yaml / mpc.params.yaml)'
    )
    
    use_rviz_arg = DeclareLaunchArgument('use_rviz', default_value='true')

    rviz_config_arg = DeclareLaunchArgument(
        'rviz_config',
        default_value=PathJoinSubstitution([pkg_ras_navigation, 'rviz', LaunchConfiguration('rviz_file')]), 
        description='Rviz configuration file to use'
    )

    easynav_node = Node(
        package='easynav_system',
        executable='system_main',
        output='screen',
        parameters=[LaunchConfiguration('params_file')],
        on_exit=EmitEvent(event=Shutdown())
    )

    timer_easynav = TimerAction(
        period=20.0,
        actions=[easynav_node]
    )

    rviz_node = Node(
        condition=IfCondition(LaunchConfiguration('use_rviz')),
        package='rviz2',
        executable='rviz2',
        output='screen',
        arguments=['-d', LaunchConfiguration('rviz_config')],
        parameters=[{'use_sim_time': True}]
    )

    return LaunchDescription([
        params_file_arg,
        use_rviz_arg,
        rviz_file_arg,
        rviz_config_arg,
        timer_easynav,
        rviz_node
    ])
```

- `system_main` is **the** EasyNav executable: one process, all 7 nodes, configured by the params file.
- The **20 s `TimerAction`** gives Gazebo time to start (clock, TF, sensors) before EasyNav configures. On a slow computer increase it.
- `on_exit=EmitEvent(Shutdown())`: if EasyNav exits (e.g., the recovery system requests a shutdown), everything closes.

---

## 5. Configuration files (`config/`)

### The ones used in class

| File | Phase | Stack |
|------|-------|-------|
| `costmap.mapping.params.yaml` | [Indoor 1 — mapping](easynav_indoor_mapping) | Costmap manager + Dummy controller/planner/localizer |
| `costmap.rpp.params.yaml` | [Indoor 2 — navigation](easynav_indoor_navigation) | AMCL + A* + Regulated Pure Pursuit |
| `costmap.rpp.mhamcl.params.yaml` | [Indoor 2 — navigation](easynav_indoor_navigation) | Same with Multi‑Hypothesis AMCL |
| `simple.mapping.params.yaml` | [Outdoor 1 — NavMap baking](easynav_outdoor) | NavMap manager + Dummy plugins |
| `bonxai.amcl.params.yaml` | [Outdoor 2 — 3D navigation](easynav_outdoor) | Bonxai + NavMap + 3D AMCL + slope‑aware A* + RPP |

### Extra stacks to explore (activities)

| File | What changes |
|------|--------------|
| `costmap.mppi.params.yaml`, `costmap.mpc.params.yaml`, `costmap.serest.params.yaml` | Other controllers on the indoor costmap stack |
| `costmap.rpp.safe.params.yaml`, `costmap.rpp.reflex.params.yaml` | Safety‑mode / reflex variants |
| `routes.params.yaml`, `costmap.*.routed.params.yaml` | Routes maps manager (paths constrained to routes) |
| `costmap_multirobot.params.yaml` | Two robots with `tf_prefix` r1 / r2 |
| `mppi.params.yaml`, `mpc.params.yaml`, `gps.params.yaml` | Outdoor variants |
| `warehouse.amcl.params.yaml`, `parking_garage.amcl.params.yaml` | 3D stacks for the warehouse and parking‑garage worlds |
| `simple.params.yaml`, `simple.serest.params.yaml`, `navmap.*.params.yaml` | Simple stack / NavMap experiments |

> ⚠️ Some extra stacks reference maps that are **not** in `maps/` yet (`routes_1.yaml`, `home.map`, `warehouse.pcd`, `warehouse_20cm.navmap`, `parking_garage*.pcd/.navmap`, `excavation_urjc_2.navmap`). Creating them is part of the activities; until then those stacks fail at configure time with a *file not found* error.

### Maps (`maps/`) and RViz (`rviz/`)

| File | Used by |
|------|---------|
| `house.yaml/.pgm` | Indoor navigation (map of `small_house.world` built in Phase 1) |
| `home.yaml`, `home2.yaml` | Earlier house maps (used by some extra stacks) |
| `excavation_urjc.pcd` → `excavation_urjc.navmap` | Outdoor: point cloud and baked 3D mesh |
| `excavation_urjc_world.pcd` | Outdoor: Bonxai voxel map |
| `slam.rviz` | Mapping |
| `easynav_costmap.rviz` | Indoor navigation |
| `easynav_navmap_bonxai.rviz` | Outdoor navigation |

---

## 6. Sending goals

In every navigation phase, give goals with RViz's **2D Goal Pose** tool (topic `/goal_pose`). EasyNav plans, drives, and reports through its diagnostics; the recovery system takes over if something goes wrong.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [EasyNav Overview](easynav_overview) | [8 · Jackal + EasyNav](jackal_description) | [Indoor 1: Mapping](easynav_indoor_mapping) |
