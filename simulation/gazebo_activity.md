🏠 [Home](Home) › [3 · Gazebo Sim](intro_gazebo_sim) › **Gazebo Activity**

# 📝 Activity: Sensor World + Visualization GUI in Gazebo Sim (Harmonic)

Design a complete simulation world **from scratch**: six sensor‑equipped boxes and a custom GUI that shows all their data. You will combine everything from this module: SDF worlds, systems, sensors and GUI plugins.

---

# 1. Objectives

- Write a world file with the right **systems** for each sensor
- Configure six different sensors with unique topics
- Build a custom `<gui>` layout
- Visualize every sensor in the GUI and verify it from the terminal

---

# 2. Requirements

## World `sensor_world.sdf`

- `<physics>` block, `<scene>` block, a directional light and a ground plane
- **All the systems** needed by your sensors (see the [table in Sensors § 2](sensors_in_gazebo_sim))
- `<spherical_coordinates>` with the location of your university (for the GPS)
- Some **target objects** (walls, cylinders, a Fuel model…) so cameras and the LiDAR see something

## Six boxes, one sensor each

| Box | Sensor `type` | Topic (suggested) | Shown in the GUI with |
|-----|---------------|-------------------|-----------------------|
| 1 | `imu` | `/box1/imu` | `TopicEcho` or `Plotting` (plot `angular_velocity.z`) |
| 2 | `gpu_lidar` (2D, 360°) | `/box2/scan` | `VisualizeLidar` |
| 3 | `camera` | `/box3/image` | `ImageDisplay` |
| 4 | `depth_camera` | `/box4/depth` | `ImageDisplay` |
| 5 | `rgbd_camera` | `/box5/rgbd` | `ImageDisplay` (`/box5/rgbd/image`) |
| 6 | `navsat` | `/box6/gps` | `TopicEcho` |

Each sensor must have a **unique name and topic**, `always_on` enabled and a sensible `update_rate`. Place the boxes at z = 1.0 m.

## Custom GUI

Inside `<gui>` include at least:

- `MinimalScene` (3D view, docked) + `GzSceneManager` + `InteractiveViewControl`
- `WorldControl` and `WorldStats`
- `ImageDisplay` (one instance per image you want to see — you can add several)
- `VisualizeLidar`
- `TopicEcho` (or `TopicViewer`)
- `CameraTracking`, `SelectEntities`, `EntityTree`, `ComponentInspector`
- `VisualizationCapabilities` (lets you view collisions, joints, inertia, frames)

💡 Start from the GUI of [GUI from Scratch](gui_from_scratch) and the optional GUI block in [Sensors § 12](sensors_in_gazebo_sim).

---

# 3. Step by step

1. **World base** — systems, light, ground. Run `gz sdf -k sensor_world.sdf` → `Valid.`
2. **Add the boxes one by one.** After each box run the world and check its topic with `gz topic -e -t <topic> -n 1`. Do not add the next box until the current one publishes.
3. **GUI** — add the plugins; arrange them docked/floating.
4. **Visualization** — select each topic in its panel (press the refresh ↻ button first).
5. **Validation** — see the checklist below.

---

# 4. Validation checklist

- [ ] `gz sdf -k sensor_world.sdf` prints `Valid.` with no warnings
- [ ] All six boxes appear in the scene and in the Entity Tree
- [ ] `gz topic -l` lists the six topics and each one publishes data
- [ ] Camera, depth and RGB‑D images are visible in `ImageDisplay`
- [ ] The LiDAR rays are drawn by `VisualizeLidar`
- [ ] IMU and GPS messages are readable in the GUI
- [ ] `CameraTracking` can follow any box (right‑click → *Follow*)
- [ ] The real‑time factor stays close to 100 %

---

# 5. ⭐ Extra challenges

1. **Noise on everything** — add realistic noise to all six sensors (validate with `gz sdf -k`) and show the difference in the GUI.
2. **Moving sensors** — make box 2 a dynamic model with a `JointPositionController` or apply a torque with `ApplyForceTorque` so the LiDAR rotates while scanning.
3. **Contact bumper** — add a seventh box with a contact sensor and drop a ball on it; display the contacts with `TopicEcho`.

---

# 6. Deliverables

- `sensor_world.sdf`
- A screenshot of the GUI showing **all** sensors at the same time
- The output of `gz topic -e -t <topic> -n 1` for each sensor (text file)
- 1 page: which system each sensor needed and one problem you had to debug

# 7. Evaluation

| Criterion | Points |
|-----------|--------|
| World valid, correct systems and spherical coordinates | 20 |
| Six sensors publishing with unique topics | 40 |
| Custom GUI with the required plugins | 20 |
| All data visible in the GUI (screenshot) | 15 |
| Report | 5 |
| ⭐ Each extra challenge | +5 |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Plugins & Summary](plugins_in_gazebo_sim) | [3 · Gazebo Sim](intro_gazebo_sim) | **Next module:** [ros_gz_bridge + P3DX](ros_gz_bridge) |
