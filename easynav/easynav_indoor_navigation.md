🏠 [Home](Home) › [8 · Jackal + EasyNav](jackal_description) › **Indoor 2: AMCL vs MH-AMCL**

# EasyNav Indoor Phase 2: Autonomous Navigation (AMCL vs MH‑AMCL)

With the saved map (`maps/house.yaml`), the Jackal navigates on its own and avoids obstacles. We compare two localizers: **standard AMCL** and **Multi‑Hypothesis AMCL**.

---

## 1. Localization with AMCL — quick recap

AMCL answers *"where is the robot on the map right now?"*. Odometry drifts, so the robot corrects it with what it sees.

```mermaid
flowchart LR
    I["Initialize<br/>particles around initial_pose<br/>(std_dev_xy, std_dev_yaw)"] --> P["Predict<br/>move particles with odometry<br/>+ noise_translation / noise_rotation"]
    P --> W["Weigh<br/>compare laser scan with the map<br/>from each particle"]
    W --> R["Resample<br/>keep good particles"]
    R --> E["Estimate<br/>pose + map → odom"]
    E --> P
```

> Analogy: imagine 100 copies of the robot placed on the map. Each one *looks around*. The copies whose view matches the real scan survive; the others disappear.

**How EasyNav runs it:** the odometry **prediction** runs in the real‑time cycle (`rt_freq` 50 Hz); **weighing and resampling** run in the non‑real‑time cycle (`freq` 5 Hz). Our standard config uses a fixed `num_particles: 100` (classic AMCL adapts the number with KLD sampling).

| Parameter (`AMCLLocalizer`) | Meaning | Our value |
|-----------------------------|---------|-----------|
| `num_particles` | Size of the particle cloud | 100 |
| `noise_translation` | Motion noise when moving | 0.05 |
| `noise_rotation` | Motion noise when turning | 0.1 |
| `noise_translation_to_rotation` | Rotation noise caused by translation | 0.1 |
| `initial_pose` | Start pose (x, y, yaw) and its std dev | (0.0, 0.1, 0.0) |
| `freq` / `rt_freq` | Correction rate / prediction rate | 5 Hz / 50 Hz |
| `reseed_freq` | How often particles are reseeded | 1.0 Hz |

**Use it when:** the environment is mapped, the robot has a laser and odometry, and the space is mostly static. **Limitations:** needs a prior map, can get lost after a *kidnapping*, struggles in symmetric corridors → use **MH‑AMCL**.

---

## 2. Run A — standard AMCL

```bash
ros2 launch ras_navigation easynav.launch.py \
  config_file:=costmap.rpp.params.yaml rviz_file:=easynav_costmap.rviz \
  x:=0.5 world_name:=small_house.world
```

When RViz shows the map and the robot, send a goal with **2D Goal Pose**.

> 💡 `initial_pose` must match where the robot really is in the map. The Jackal uses OdometryPublisher, so map coordinates = Gazebo world coordinates, and `x:=0.5` spawns it at **(0.5, 0.0)**. `costmap.rpp.params.yaml` says `(0.0, 0.1)`: AMCL usually converges anyway (it is close), but setting `x: 0.5, y: 0.0` — as in the MH‑AMCL file — makes the start cleaner.

### What the stack runs

| Node | Plugin | Key settings |
|------|--------|--------------|
| Maps | `CostmapMapsManager` + filters `obstacles`, `inflation` | `map_path_file: maps/house.yaml`, `inflation_radius 1.0`, `cost_scaling_factor 5.0` |
| Localizer | `easynav_costmap_localizer/AMCLLocalizer` | 100 particles, freq 5 Hz |
| Planner | `easynav_costmap_planner/CostmapPlanner` (A*) | freq 0.5 Hz, `cost_factor 10`, `continuous_replan: true` |
| Controller | Regulated Pure Pursuit, 30 Hz | max 0.6 m/s, 1.2 rad/s; goal tolerance 0.1 m / 0.105 rad |
| Recovery | `DiagnosticRecoveryManager` | collision reflex; `no_path`, `obstacle_close` (0.35 m), `controller_stuck`, `amcl_convergence`, `ros_graph`; mitigations `retreat`, `amcl_relocalize`, `advance`, `shutdown`, `human_assistance`, `cancel_mission` |
| System | `robot_geometry` | radius 0.3 m, inscribed 0.21 m (Jackal ≈ 0.42 × 0.31 m) |

<details>
<summary><b>📄 Complete costmap.rpp.params.yaml (click to expand)</b></summary>

```yaml
controller_node:
  ros__parameters:
    use_sim_time: true
    # Robot velocity/acceleration limits: the controller plugins use them, and the velocity
    # smoother enforces them on every command published (see ControllerNode).
    robot_limits:
      max_linear_vel: 0.6
      min_linear_vel: -0.3
      max_angular_vel: 1.2
      max_linear_acc: 1.0
      max_linear_decel: 1.0
      max_angular_acc: 2.0
      max_angular_decel: 2.0
    controller_types: [rpp]
    rpp:
      rt_freq: 30.0
      plugin: easynav_regulated_pp_controller/RegulatedPurePursuitController
      # Area where obstacles regulate the velocity.
      safety_margin: 0.05
      use_dynamic_window: false
      allow_reversing: false
      # Lookahead
      lookahead_dist: 0.4
      min_lookahead_dist: 0.2
      max_lookahead_dist: 0.6
      lookahead_time: 1.2
      use_velocity_scaled_lookahead_dist: true
      # Rotate to heading
      use_rotate_to_heading: true
      rotate_to_heading_angular_vel: 1.0
      rotate_to_heading_min_angle: 0.785
      # Curvature regulation
      use_regulated_linear_velocity_scaling: true
      regulated_linear_scaling_min_radius: 0.9
      regulated_linear_scaling_min_speed: 0.15
      use_fixed_curvature_lookahead: false
      curvature_lookahead_dist: 1.0
      interpolate_curvature_after_goal: false
      # Obstacle-proximity regulation (EasyNav's point-cloud based equivalent of Nav2's cost-based term)
      use_obstacle_regulated_linear_velocity_scaling: true
      obstacle_scaling_dist: 0.4
      obstacle_scaling_gain: 0.8
      # Approach to goal
      min_approach_linear_velocity: 0.05
      approach_velocity_scaling_dist: 0.6
      # Goal tolerances (matching the serest config: 0.1 m / 6 deg)
      xy_goal_tolerance: 0.1
      yaw_goal_tolerance: 0.105

localizer_node:
  ros__parameters:
    use_sim_time: true
    localizer_types: [costmap]
    costmap:
      rt_freq: 50.0
      freq: 5.0
      reseed_freq: 1.0
      plugin: easynav_costmap_localizer/AMCLLocalizer
      num_particles: 100
      noise_translation: 0.05
      noise_rotation: 0.1
      noise_translation_to_rotation: 0.1
      initial_pose:
        x: 0.0
        y: 0.1
        yaw: 0.0
        std_dev_xy: 0.1
        std_dev_yaw: 0.01

maps_manager_node:
  ros__parameters:
    use_sim_time: true
    map_types: [costmap]
    costmap:
      freq: 10.0 
      plugin: easynav_costmap_maps_manager/CostmapMapsManager
      package: ras_navigation
      map_path_file: maps/house.yaml
      filters: [obstacles, inflation]
      obstacles:
        plugin: easynav_costmap_maps_manager/CostmapMapsManager/ObstaclesFilter
      inflation:
        plugin: easynav_costmap_maps_manager/CostmapMapsManager/InflationFilter
        inflation_radius: 1.0
        cost_scaling_factor: 5.0

planner_node:
  ros__parameters:
    use_sim_time: true
    planner_types: [simple]
    simple:
      freq: 0.5
      plugin: easynav_costmap_planner/CostmapPlanner
      cost_factor: 10.0
      continuous_replan: true

sensors_node:
  ros__parameters:
    use_sim_time: true
    forget_time: 0.5
    sensors: [laser1]
    laser1:
      topic: /front/scan
      type: sensor_msgs/msg/LaserScan

system_node:
  ros__parameters:
    # The robot's shape, shared by every component (collision checking, inflation, recovery...).
    robot_geometry:
      radius: 0.3
      inscribed_radius: 0.21  # Jackal base is roughly 0.42x0.31
      height: 0.3
    use_sim_time: true
    use_real_time: true
    position_tolerance: 0.3
    angle_tolerance: 0.15

recovery_node:
  ros__parameters:
    use_sim_time: true
    # Recovery system: a RecoveryManagerBase plugin, with its own parameters below it (for the
    # diagnostic one: safety reflexes, evaluators, mitigations and their arbitration).
    recovery_manager:
      plugin: easynav_diagnostic_recovery/DiagnosticRecoveryManager
      # Level-0 safety reflex: stops the robot on imminent collision, checked every RT cycle
      # whoever produced cmd_vel (controller or mitigation). See docs/recoveries_easynav.md.
      safety_reflex_types: [collision]
      collision:
        plugin: easynav_diagnostic_recovery/CollisionSafetyReflex
        debug_markers: true
        downsample_leaf_size: 0.05
        brake_acc: 1.0
        safety_margin: 0.05
      # Level-1 recovery (see docs/recoveries_easynav.md). Evaluators diagnose; mitigations are
      # tried in priority order (lower first) for each ERROR diagnostic they can handle:
      #   specific movement fixes (10) -> terminate EasyNav on a miswired graph (100)
      #   -> wait for a human (1000) -> cancel the mission (2000).
      evaluator_types: [no_path, obstacle_close, controller_stuck, amcl_convergence, ros_graph]
      no_path:
        plugin: easynav_diagnostic_recovery/NoPathEvaluator
      obstacle_close:
        plugin: easynav_diagnostic_recovery/ObstacleTooCloseEvaluator
        safe_distance: 0.35         # 0.30 m body radius + 0.05 m clearance
        debounce_duration: 0.5      # ...for this long (s)
      controller_stuck:
        plugin: easynav_diagnostic_recovery/ControllerStuckEvaluator
        linear_velocity_threshold: 0.02
        progress_distance_threshold: 0.05
        stuck_time_threshold: 3.0
      amcl_convergence:
        plugin: easynav_costmap_localizer/AmclConvergenceEvaluator
        covariance_threshold: 1.0   # same as amcl_relocalize
      ros_graph:
        plugin: easynav_diagnostic_recovery/RosGraphEvaluator
        freq: 1.0
        startup_grace: 15.0         # s after activation for the simulator/driver to come up
        error_debounce: 2.0
        # Optional inputs that may legitimately have no publisher.
        ignored_topics: ["goal_pose", "initialpose", "incoming_map", "incoming_occ_map", "incoming_pc2_map"]
        # Tools that only watch cmd_vel: they do not count as something driving the robot.
        ignored_consumers: ["easynav_tui_*", "_ros2cli*"]
      mitigation_types: [retreat, amcl_relocalize, advance, shutdown, human_assistance, cancel_mission]
      retreat:
        plugin: easynav_diagnostic_recovery/SafeRetreatRecovery
        priority: 10
        safe_distance: 0.5          # > obstacle_close.safe_distance, so it does not re-trigger
        retreat_speed: 0.1
      amcl_relocalize:
        plugin: easynav_costmap_localizer/AmclRelocalizeMitigation
        priority: 10
        covariance_threshold: 1.0
        rotation_speed: 0.3
        timeout: 5.0
      advance:
        plugin: easynav_diagnostic_recovery/AdvanceRecovery
        priority: 10
        advance_distance: 0.3
        advance_speed: 0.1
        escalate_after: 15.0        # s of repeated advances before giving up to the next rung
        episode_gap: 10.0
      shutdown:
        plugin: easynav_diagnostic_recovery/ShutdownRecovery
        priority: 100
        handled_hardware_ids: ["ros_graph"]
      human_assistance:
        plugin: easynav_diagnostic_recovery/HumanAssistanceRecovery
        priority: 1000
        timeout: 30.0
        ignored_hardware_ids: ["ros_graph"]
      cancel_mission:
        plugin: easynav_diagnostic_recovery/CancelMissionRecovery
        priority: 2000
```

</details>

---

## 3. Run B — Multi‑Hypothesis AMCL

```bash
ros2 launch ras_navigation easynav.launch.py \
  config_file:=costmap.rpp.mhamcl.params.yaml rviz_file:=easynav_costmap.rviz \
  x:=0.5 world_name:=small_house.world
```

Same stack; the main change is the `localizer_node` block:

```yaml
localizer_node:
  ros__parameters:
    use_sim_time: true
    localizer_types: [mhamcl]
    mhamcl:
      rt_freq: 50.0
      freq: 10.0
      plugin: easynav_mhamcl_localizer/MHAMCLLocalizer
      initial_pose: {x: 0.5, y: 0.0, yaw: 0.0, std_dev_xy: 0.1, std_dev_yaw: 0.01}
      max_particles: 200
      min_particles: 30
      noise_translation: 0.05
      noise_rotation: 0.1
      noise_translation_to_rotation: 0.1
      distance_perception_error: 0.05
      reseed_freq: 0.33
      multihypothesis: true
      max_hypotheses: 5
      hypotheses_freq: 0.33
      min_candidate_weight: 0.5
      good_hypo_threshold: 0.6
```

| Line | Meaning |
|------|---------|
| `min_particles` / `max_particles` | The cloud grows when unsure and shrinks when confident |
| `multihypothesis` + `max_hypotheses` | Tracks up to 5 possible poses at the same time |
| `hypotheses_freq: 0.33` | New hypotheses are created by map matching about every 3 s |
| `min_candidate_weight` / `good_hypo_threshold` | Minimum score to keep a candidate / to accept a hypothesis as good |
| `initial_pose` | Known start pose — start elsewhere to test global localization |

Other differences from the standard file: `inflation_radius 1.3`, `cost_scaling_factor 3.0`, `obstacle_close.safe_distance 0.4`, odometry and IMU added to `sensors`, `use_real_time: false`, and the `amcl_convergence` evaluator / `amcl_relocalize` mitigation removed (MH‑AMCL relocalizes by itself).

---

## 4. AMCL vs MH‑AMCL

| Feature | Standard AMCL | MH‑AMCL |
|---------|---------------|---------|
| Plugin | `AMCLLocalizer` (easynav_costmap_localizer) | `MHAMCLLocalizer` (easynav_mhamcl_localizer) |
| Particles | Fixed: 100 | Dynamic: 30 → 200 |
| Hypotheses | One cloud | Up to 5 tracked at once |
| New hypotheses | None | Injected at 0.33 Hz by map matching |
| Update rates | freq 5 Hz, reseed 1.0 Hz | freq 10 Hz, reseed 0.33 Hz |
| Kidnapping | Can fail if the robot is moved abruptly | Relocalizes automatically |
| Cost | Lightweight | Heavier, but more robust |

### 🧪 Test it: kidnap the robot

1. Start the robot somewhere **other** than `initial_pose` (e.g., `x:=3.0 y:=1.0`), or
2. while running, publish a wrong pose with RViz's **2D Pose Estimate**, or
3. in Gazebo, move the robot with the *Translate* tool.

MH‑AMCL creates new hypotheses by map matching and recovers; standard AMCL stays lost (and its `amcl_convergence` evaluator + `amcl_relocalize` mitigation try to rotate the robot to recover).

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Indoor 1: Mapping](easynav_indoor_mapping) | [8 · Jackal + EasyNav](jackal_description) | [Outdoor: 3D NavMap](easynav_outdoor) |
