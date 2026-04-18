# AMCL — Adaptive Monte Carlo Localization (README)

This document explains AMCL (Adaptive Monte Carlo Localization), why it is used, and the key parameters to include when configuring NAV2.

## Quick: how to save a map (command)
To save the current map produced by a running map server in ROS 2 (Nav2), you can use the `map_saver_cli` tool. For example:

```bash
ros2 run nav2_map_server map_saver_cli -f my_map
```

This will write `my_map.pgm` and `my_map.yaml` to the current working directory (or the directory you run the command from).

## What is AMCL?
AMCL is a particle filter based localization algorithm. It estimates the robot's pose (x, y, yaw) in a known 2D occupancy grid map by maintaining a set of weighted particles. Particles are propagated by odometry and reweighted using sensor measurements (typically a 2D LIDAR).

## High-level workflow
1. Initialization: particles are spread across the map or near a provided initial pose.
2. Prediction: odometry updates move particles with motion noise.
3. Correction: sensor measurements score each particle by comparing expected scan to actual scan.
4. Resampling: low-weight particles are replaced by copies of high-weight particles.
5. Estimation: the robot pose is estimated (e.g., weighted mean) from the surviving particles.

## When to use AMCL
- You have a pre-built 2D occupancy map (PGM + YAML).
- You have a 2D LIDAR or equivalent reliable range sensor.
- You need robust pose tracking for NAV2 (localization for path planning and obstacle avoidance).

AMCL does not build maps — use SLAM Toolbox, Cartographer, or RTAB‑Map for mapping.

## Key parameters (guidance)
Below are the most relevant parameters to include in `ras_navigation/config/nav2.yaml` under the `amcl` node. Explanations follow the sample block.

- `use_sim_time`: Set to `True` when running in simulation (Gazebo) so all nodes use simulation clock.
- `alpha1..alpha5`: Motion model noise parameters. Increase them if odometry is noisy. They determine how much uncertainty to add during prediction.
- `base_frame_id`, `odom_frame_id`, `global_frame_id`: Must match your robot TF frames. `global_frame_id` is usually `map`.
- `laser_model_type`: Sensor likelihood model. `likelihood_field` is a common, robust choice.
- `z_hit, z_rand, z_short, z_max`: Weights for measurement model components (hit, random, short-range, max). Tuning these changes how aggressively scans are matched to the map.
- `sigma_hit`: Standard deviation for the Gaussian sensor noise model. Increase for noisy sensors.
- `max_beams`: Number of laser beams used per update. Reduce to save CPU.
- `min_particles` / `max_particles`: Bounds for adaptive particle filter size. Larger values improve robustness at a CPU cost.
- `resample_interval`: How often to resample.
- `update_min_d` / `update_min_a`: Minimum linear/angle movement to trigger a filter update (reduces useless updates when stationary).
- `transform_tolerance`: How long to wait for TF lookups. Increase if you get TF lookup errors.
- `scan_topic`: Topic name for laser scans (e.g., `/scan`).

## Practical tuning tips
- Start conservative: `min_particles: 500`, `max_particles: 2000` for classroom robots.
- On limited CPU, reduce `max_beams` to 30–60.
- If localization never converges, check TF frames and publish a correct initial pose in RViz.
- If localization jumps, increase `sigma_hit` or reduce `max_beams`.
- If CPU usage is high, lower `max_particles` first, then `max_beams`.

## Example AMCL block (paste into `ras_navigation/config/nav2.yaml`)
```yaml
amcl:
  ros__parameters:
    use_sim_time: True
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    alpha5: 0.2
    base_frame_id: "base_footprint"
    beam_skip_distance: 0.5
    beam_skip_error_threshold: 0.9
    beam_skip_threshold: 0.3
    do_beamskip: false
    global_frame_id: "map"
    lambda_short: 0.1
    laser_likelihood_max_dist: 2.0
    laser_max_range: 100.0
    laser_min_range: -1.0
    laser_model_type: "likelihood_field"
    max_beams: 60
    max_particles: 3000
    min_particles: 500
    odom_frame_id: "odom"
    pf_err: 0.05
    pf_z: 0.99
    recovery_alpha_fast: 0.0
    recovery_alpha_slow: 0.0
    resample_interval: 1
    robot_model_type: "nav2_amcl::DifferentialMotionModel"
    save_pose_rate: 0.5
    sigma_hit: 0.2
    tf_broadcast: true
    transform_tolerance: 1.0
    update_min_a: 0.2
    update_min_d: 0.25
    z_hit: 0.5
    z_max: 0.05
    z_rand: 0.5
    z_short: 0.05
    scan_topic: scan
```
(Place the YAML block exactly as shown into `ras_navigation/config/nav2.yaml` under the top-level `amcl` key, or merge into an existing file.)

## Common failure modes & fixes
- AMCL never converges: check TF tree, correct `base_frame_id` and `odom_frame_id`, set an initial pose in RViz.
- Localization jumps: reduce `max_beams` or increase `sigma_hit`.
- High CPU: lower `max_particles` and `max_beams`.
- Beamskip issues: enable `do_beamskip` for very dynamic environments.

# Navigation

- [Back to Home](Home)
- [Before Nav Overview](nav_overview)
- [Next: Nav plugins](nav2_plugins)