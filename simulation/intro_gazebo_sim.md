🏠 [Home](Home) › **3 · Gazebo Sim**

# Introduction to Gazebo Sim (Harmonic)

**Gazebo Sim** (version *Harmonic*, the one paired with ROS 2 Jazzy) is a modern, modular, physics‑based robot simulator. It lets you test robots, sensors and algorithms **safely and repeatably** before touching real hardware.

**In this module you will:** write worlds in SDFormat, use online models, simulate 9 types of sensors (with and without noise), and build your own GUI — all **without ROS**. In the next module you will connect it to ROS 2.

---

## 1. Installation and first check

Gazebo Harmonic is installed together with the ROS integration packages (already done in [Environment Setup](Environment-Setup)):

```bash
sudo apt install ros-jazzy-ros-gz
```

```bash
gz sim --version                                   # → Gazebo Sim, version 8.x.x
ros2 run ros_gz_bridge parameter_bridge --help     # the ROS 2 ↔ Gazebo bridge
```

> 💡 Older tutorials say **Ignition** (`ign gazebo`, `ignition.msgs.*`). That is the old name of the same project; in Harmonic everything is `gz` (`gz sim`, `gz.msgs.*`).

---

## 2. Architecture: server, GUI and systems

```mermaid
flowchart LR
    subgraph server["gz sim server"]
      direction TB
      P["Physics system"] --- S["Sensors system"]
      S --- U["UserCommands"] --- B["SceneBroadcaster"]
    end
    server <-- "gz-transport topics" --> GUI["gz sim GUI<br/>(GUI plugins)"]
    server <-- "gz-transport topics" --> T["your tools:<br/>gz topic, ros_gz_bridge"]
```

- The **server** runs the simulation. Everything it does is implemented by **systems** (plugins): physics, sensors, user commands…
- The **GUI** is a separate process made of **GUI plugins** (3D view, play/pause, image viewer…).
- They talk through **gz‑transport** (Gazebo's own publish/subscribe middleware, similar to ROS topics but **not** ROS).

> ⚠️ **The most important rule of this module:** if your world file does **not** declare any `<plugin>`, Gazebo loads three default systems: **Physics, UserCommands, SceneBroadcaster**. Sensors are **not** included! As soon as you need sensors you must declare the systems yourself — and then you must also declare those three, because the defaults are no longer loaded. You will see this in practice in the [Sensors](sensors_in_gazebo_sim) page.

| Engine type | Options in Harmonic |
|-------------|---------------------|
| Physics | **DART** (default), **Bullet‑Featherstone**, **TPE** (trivial physics, very fast, no dynamics) |
| Rendering | **OGRE 2** (default, PBR materials, GPU sensors), OGRE 1 |

---

## 3. Your first world

Create a folder for the module and the file `minimal_world.sdf`:

```bash
mkdir -p ~/gz_ws/sdformat && cd ~/gz_ws/sdformat
```

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="minimal_world">
    <light type="directional" name="sun">
      <direction>-0.5 0.5 -1</direction>
      <diffuse>1 1 1 1</diffuse>
      <specular>0.1 0.1 0.1 1</specular>
    </light>

    <model name="ground">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
          <material>
            <ambient>0.3 0.3 0.3 1</ambient>
          </material>
        </visual>
      </link>
    </model>
  </world>
</sdf>
```

```bash
gz sim minimal_world.sdf        # opens paused: press ▶ (bottom left) to start
gz sim -r minimal_world.sdf     # -r = start running immediately
```

✅ **Checkpoint** — the GUI opens with a gray floor. This world **always works** because it uses no external models.

### Useful command‑line options

| Command | Meaning |
|---------|---------|
| `gz sim -r world.sdf` | Run immediately |
| `gz sim -s -r world.sdf` | **Server only** (no GUI) — faster, ideal for testing |
| `gz sim -g` | GUI only (connect to a running server) |
| `gz sim shapes.sdf` | Load one of the worlds shipped with Gazebo (`shapes.sdf`, `sensors.sdf`, `diff_drive.sdf`…) |
| `gz topic -l` | List gz topics |
| `gz topic -e -t /topic` | Print the messages of a topic |
| `gz service -l` | List services |
| `gz sdf -k file.sdf` | **Check** an SDF file for errors |

---

## 4. The GUI at a glance

![Gazebo Sim GUI](images/gazebo/custom_gui_world.png)

| Area | Content |
|------|---------|
| Top‑left toolbar | Insert shapes and lights; select / translate / rotate; grid, screenshot, copy/paste |
| Bottom‑left | Play/pause, step, reset |
| Bottom‑right | Real‑time factor (RTF): 100 % = simulation as fast as real time |
| Right panel | Entity tree, component inspector, and any GUI plugin you add (⋮ menu, top right) |

Mouse: **left‑drag** rotate · **right‑drag / wheel** zoom · **middle‑drag** pan.

---

## 5. Supported sensors

GPU LiDAR, CPU LiDAR, RGB camera, depth camera, RGB‑D camera, thermal camera, segmentation camera, IMU, magnetometer, GPS (NavSat), altimeter, air pressure, contact, force‑torque… All of them publish through gz‑transport and can be bridged to ROS 2.

---

## 6. SDFormat in one paragraph

**SDFormat (`.sdf`)** describes **worlds** (lights, physics, plugins, models) and **models** (links, joints, sensors, plugins). It is more expressive than URDF: URDF only describes one robot, SDF describes a whole scene. Gazebo converts URDF to SDF automatically when you spawn a robot.

---

## 7. Where Gazebo looks for files

| Path | Content |
|------|---------|
| `~/.gz/fuel/` | Cache of models downloaded from **Gazebo Fuel** (the online model library) |
| `GZ_SIM_RESOURCE_PATH` | Environment variable with extra folders where `model://name` is searched |
| `~/.gz/sim/8/` | Your GUI and server default configuration |

---

## 8. What's next

| Page | Topic |
|------|-------|
| [SDFormat in depth](sdformat_in_depth) | Models, links, joints, sensors, plugins — file by file |
| [Fuel models](fuel_models) | Reuse thousands of online models |
| [Worlds & terrain](create_world_and_terrain) | Build complete scenes |
| [Sensors](sensors_in_gazebo_sim) / [Noise](sensors_noise_in_gazebo_sim) | Simulate every sensor and make it realistic |
| [GUI from scratch](gui_from_scratch) | A custom interface defined in SDF |
| [Plugins](plugins_in_gazebo_sim) | How Gazebo is extended |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 URDF Activity](Activity-urdf) | [3 · Gazebo Sim](intro_gazebo_sim) | [SDFormat](sdformat_in_depth) |
