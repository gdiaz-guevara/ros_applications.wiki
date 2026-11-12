🏠 [Home](Home) › [7 · Outdoor Navigation](nav_sat_concepts) › **Outdoor Activity**

# 📝 Activity — Outdoor Navigation with GPS

Put together everything of the module: sensor fusion with a dual EKF, GPS waypoints, and Nav2 without a static map. ⭐ items are bonus.

**Before you start:** complete [Integration & Run](nav_sat_integration) — the P3DX must reach the two example GPS waypoints with `RESULT: SUCCEEDED`.

---

# Part 1 — Understand the filters (EKF experiments)

Run only the simulation and the localization (`dual_ekf_navsat.launch.py`). Drive a **closed loop** of ~20 m with `teleop_twist_keyboard` and record:

```bash
ros2 bag record /odom /odometry/local /odometry/global /odometry/gps /gps/fix /imu/data
```

1. Plot the x‑y trajectory of `/odom`, `/odometry/local`, `/odometry/global` and `/odometry/gps` on the same figure (Python + matplotlib reading the bag, or PlotJuggler: `sudo apt install ros-jazzy-plotjuggler-ros`).
2. Switch the robot back to **DiffDrive odometry** ([Better Odometry](odom_plugin)) and repeat. Which estimate drifts? Which one is corrected by the GPS?
3. Add GPS noise (horizontal `stddev = 0.00002` ≈ 2.2 m) and repeat. How does the process noise of the global EKF (`process_noise_covariance`, first two diagonal values) change the result? Try 1.0 vs 0.01.

**Answer:** explain with your plots why the **local** filter never jumps and the **global** one does.

---

# Part 2 — A GPS mission around the track

Write `gps_mission.py` that:

1. Reads a list of **at least 5** (latitude, longitude) waypoints from a YAML file:

```yaml
waypoints:
  - {lat: 38.161479, lon: -122.454555}
  - {lat: 38.161530, lon: -122.454480}
  # ...
```

2. Sends them with `followGpsWaypoints()` and prints the progress (`current_waypoint`)
3. Logs the final `/gps/fix` and the distance (in meters) to every target
4. Returns to the starting point at the end

💡 Choose the coordinates on the asphalt with Google Maps (Sonoma Raceway, California), or convert offsets in meters with the `offset()` function of the example script.

---

# Part 3 — Obstacles on the road

Insert three boxes or Fuel models (e.g., *Construction Cone*) on the path between two waypoints (GUI toolbar or the Resource Spawner) and run the mission again.

- Show in RViz how the rolling costmaps mark the obstacles
- Does the MPPI controller avoid them? Does the robot still reach the waypoint?

---

# ⭐ Bonus

- **Your robot outdoors** — run the whole pipeline with your Junior 2 robot (IMU + GPS frames, sensors, bridge, EKF configs adapted to your frames).
- **Your campus** — create a world with `<spherical_coordinates>` at your university and plan a mission between two real buildings (flat ground plane is fine).
- **Mapviz** — visualize the GPS track on satellite imagery: https://github.com/swri-robotics/mapviz

---

# Deliverables

- Plots and answers of Part 1
- `gps_mission.py` + the waypoint YAML
- Video (1–3 min) of the mission with obstacles (Gazebo + RViz side by side)
- Short report with the distance‑to‑target table

# Evaluation

| Criterion | Points |
|-----------|--------|
| Part 1 — experiments, plots and explanation | 35 |
| Part 2 — mission script working (≥ 5 waypoints) | 35 |
| Part 3 — obstacle avoidance analysis | 20 |
| Video and report | 10 |
| ⭐ Each bonus | +10 |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Integration & Run](nav_sat_integration) | [7 · Outdoor Navigation](nav_sat_concepts) | **Next module:** [Jackal Description](jackal_description) |
