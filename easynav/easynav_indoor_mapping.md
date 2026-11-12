🏠 [Home](Home) › [8 · Jackal + EasyNav](jackal_description) › **Indoor 1: Mapping**

# EasyNav Indoor Phase 1: 2D Mapping

First we build a **2D occupancy grid** of the simulated house (`small_house.world`) by driving the Jackal around with its front laser. EasyNav runs in **mapping mode**: only the costmap maps manager and the laser are real; controller, planner and localizer are **Dummy** plugins (you drive with the keyboard, and SLAM Toolbox does the localization while mapping).

```mermaid
flowchart LR
    G["Gazebo<br/>small_house.world + Jackal"] -- "/front/scan, /odom, /tf" --> ST["SLAM Toolbox"]
    G -- "/front/scan" --> EN["EasyNav<br/>costmap.mapping.params.yaml"]
    ST -- "/map + map→odom" --> EN
    T["teleop_twist_keyboard"] -- "/cmd_vel" --> G
    ST -- "/map" --> MS["map_saver_cli → maps/house.yaml"]
```

---

## 1. The config: `costmap.mapping.params.yaml`

```yaml
controller_node:
  ros__parameters:
    use_sim_time: true
    controller_types: [dummy]
    dummy:
      rt_freq: 30.0 
      plugin: easynav_controller/DummyController
      cycle_time_nort: 0.01
      cycle_time_rt: 0.001

localizer_node:
  ros__parameters:
    use_sim_time: true
    localizer_types: [dummy]
    dummy:
      rt_freq: 50.0
      freq: 5.0
      reseed_freq: 0.1
      plugin: easynav_localizer/DummyLocalizer
      cycle_time_nort: 0.01
      cycle_time_rt: 0.001

maps_manager_node:
  ros__parameters:
    use_sim_time: true
    map_types: [costmap]
    costmap:
      freq: 10.0 
      plugin: easynav_costmap_maps_manager/CostmapMapsManager

planner_node:
  ros__parameters:
    use_sim_time: true
    planner_types: [dummy]
    dummy:
      freq: 1.0
      plugin: easynav_planner/DummyPlanner
      cycle_time_nort: 0.2
      cycle_time_rt: 0.001

sensors_node:
  ros__parameters:
    use_sim_time: true
    forget_time: 0.5
    sensors: [laser1]
    perception_default_frame: odom
    laser1:
      topic: /front/scan
      type: sensor_msgs/msg/LaserScan

system_node:
  ros__parameters:
    use_sim_time: true
    position_tolerance: 0.1
    angle_tolerance: 0.05
```

What to notice:

| Line | Why |
|------|-----|
| `controller_types: [dummy]`, `planner_types: [dummy]`, `localizer_types: [dummy]` | The robot is driven by teleoperation: no control, planning or localization needed |
| `map_types: [costmap]` **without** `map_path_file` | The costmap starts empty; SLAM Toolbox builds the map |
| `forget_time: 0.5` | Laser data older than 0.5 s is discarded |
| `perception_default_frame: odom` | Laser points are stored in the `odom` frame |
| `laser1.topic: /front/scan` | The Jackal's front Hokuyo |

## 2. SLAM Toolbox config for the Jackal

The same `slam.launch.py` of the [SLAM module](slam_implementation), with the Jackal's topic and frame:

```yaml
slam_toolbox:
  ros__parameters:

    # Plugin params
    solver_plugin: solver_plugins::CeresSolver
    ceres_linear_solver: SPARSE_NORMAL_CHOLESKY
    ceres_preconditioner: SCHUR_JACOBI
    ceres_trust_strategy: LEVENBERG_MARQUARDT
    ceres_dogleg_type: TRADITIONAL_DOGLEG
    ceres_loss_function: None

    # ROS Parameters
    odom_frame: odom
    map_frame: map
    map_name: /map
    base_frame: base_link
    scan_topic: /front/scan
    use_map_saver: true
    mode: mapping

    debug_logging: true
    throttle_scans: 2
    transform_publish_period: 0.1
    map_update_interval: 1.0
    resolution: 0.05
    max_laser_range: 7.0
    minimum_time_interval: 0.5
    transform_timeout: 0.5
    tf_buffer_duration: 60.0
    stack_size_to_use: 40000000
    enable_interactive_mode: true

    # General Parameters
    use_scan_matching: true
    use_scan_barycenter: false
    minimum_travel_distance: 0.2
    minimum_travel_heading: 0.2
    scan_buffer_size: 5
    scan_buffer_maximum_scan_distance: 12.0
    link_match_minimum_response_fine: 0.1
    link_scan_maximum_distance: 1.5
    loop_search_maximum_distance: 3.0
    do_loop_closing: false
    loop_match_minimum_chain_size: 10
    loop_match_maximum_variance_coarse: 3.0
    loop_match_minimum_response_coarse: 0.35
    loop_match_minimum_response_fine: 0.45

    # Correlation Parameters - Correlation Parameters
    correlation_search_space_dimension: 0.5
    correlation_search_space_resolution: 0.01
    correlation_search_space_smear_deviation: 0.1

    # Correlation Parameters - Loop Closure Parameters
    loop_search_space_dimension: 8.0
    loop_search_space_resolution: 0.05
    loop_search_space_smear_deviation: 0.03

    # Scan Matcher Parameters
    distance_variance_penalty: 0.5
    angle_variance_penalty: 1.0

    fine_search_angle_offset: 0.00349
    coarse_search_angle_offset: 0.349
    coarse_angle_resolution: 0.0349
    minimum_angle_penalty: 0.9
    minimum_distance_penalty: 0.5
    use_response_expansion: true
```

> ⚠️ The two important lines: `scan_topic: /front/scan` and `base_frame: base_link`. (In `slam.launch.py` the `RewrittenYaml` also rewrites `scan_topic` to `<namespace>/front/scan`.)

---

## 3. Run it (each command in its own terminal)

**Terminal 1 — simulation + EasyNav in mapping mode + RViz**

```bash
ros2 launch ras_navigation easynav.launch.py \
  config_file:=costmap.mapping.params.yaml rviz_file:=slam.rviz \
  x:=0.5 world_name:=small_house.world
```

(EasyNav starts 20 s after Gazebo.)

**Terminal 2 — SLAM Toolbox**

```bash
ros2 launch ras_navigation slam.launch.py use_sim_time:=true
```

**Terminal 3 — drive**

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Explore every room slowly and come back to the start.

**Terminal 4 — save the map** when it looks complete in RViz:

```bash
cd ~/ras_ws/src/ras_navigation/maps
ros2 run nav2_map_server map_saver_cli -f house --ros-args -p use_sim_time:=true
```

This writes `house.pgm` + `house.yaml` — the map used by `costmap.rpp.params.yaml`. Rebuild (`colcon build`) so it is installed.

✅ **Checkpoint** — `maps/house.yaml` looks like:

```yaml
image: house.pgm
mode: trinary
resolution: 0.050
origin: [-9.309, -5.681, 0]
negate: 0
occupied_thresh: 0.65
free_thresh: 0.196
```

> 💡 Why EasyNav if SLAM Toolbox builds the map? In mapping mode EasyNav already processes the laser into its costmap (you can see it in RViz) and checks that your sensor/TF setup is right before you add localization and control in Phase 2.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Setup & ras_navigation](easynav_setup) | [8 · Jackal + EasyNav](jackal_description) | [Indoor 2: AMCL vs MH-AMCL](easynav_indoor_navigation) |
