🏠 [Home](Home) › [3 · Gazebo Sim](intro_gazebo_sim) › **SDFormat**

# SDFormat In Depth (Hands‑On)

This chapter teaches SDFormat by building real `.sdf` files step‑by‑step.
Every section produces a working file that can be launched directly in Gazebo Sim (Harmonic).

## The SDF hierarchy

```mermaid
flowchart TD
    sdf["sdf (version 1.9)"] --> world["world"]
    world --> light["light"]
    world --> plugin["plugin (systems)"]
    world --> model["model"]
    model --> link["link"]
    model --> joint["joint"]
    model --> mplugin["plugin"]
    link --> visual["visual"]
    link --> collision["collision"]
    link --> inertial["inertial"]
    link --> sensor["sensor"]
```

**Poses** in SDF are written as `<pose>x y z roll pitch yaw</pose>` (meters, radians), relative to the parent element.

| Concept | URDF | SDF |
|---------|------|-----|
| Position of a link | joint `<origin>` | `<pose>` inside the link |
| Joint parent/child | `<parent link="a"/>` | `<parent>a</parent>` |
| Colors | `<material><color rgba>` | `<material><ambient>/<diffuse>/<specular>` |
| Whole scene | ❌ | `<world>` |

All exercises use **zero external models** to avoid dependency issues.

---

## 1. Workspace Setup

Create a folder for all SDFormat exercises:

```bash
mkdir -p ~/gz_ws/sdformat
cd ~/gz_ws/sdformat
```

Each activity will create its own `.sdf` file inside this directory.

---

## 2. Activity 1 — Minimal Model

Create `01_minimal_model.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <model name="minimal_model">
    <static>true</static>
    <link name="base_link"/>
  </model>
</sdf>
```

Run:

```bash
gz sim 01_minimal_model.sdf
```

Gazebo wraps a model‑only file in an empty default world. You see nothing (no light, no ground, no geometry), but the model exists: open the **Entity Tree** (⋮ menu → Entity tree) and you will find `minimal_model`.

---

## 3. Activity 2 — Add Visual Geometry

Create `02_visual_box.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <model name="visual_box">
    <static>true</static>

    <link name="link">
      <visual name="box_visual">
        <geometry>
          <box>
            <size>1 1 1</size>
          </box>
        </geometry>
        <material>
          <ambient>0.2 0.2 0.8 1</ambient>
          <diffuse>0.2 0.2 0.8 1</diffuse>
        </material>
      </visual>
    </link>

  </model>
</sdf>
```

Run:

```bash
gz sim 02_visual_box.sdf
```

A blue cube floating in a dark world (there is no light yet). It is `static`, so it does not fall.

---

## 4. Activity 3 — Add Collision Geometry

Create `03_visual_collision.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <model name="visual_collision_box">
    <static>true</static>

    <link name="link">

      <collision name="box_collision">
        <geometry>
          <box>
            <size>1 1 1</size>
          </box>
        </geometry>
      </collision>

      <visual name="box_visual">
        <geometry>
          <box>
            <size>1 1 1</size>
          </box>
        </geometry>
        <material>
          <ambient>0.8 0.2 0.2 1</ambient>
        </material>
      </visual>

    </link>

  </model>
</sdf>
```

Run:

```bash
gz sim 03_visual_collision.sdf
```

It looks the same as before — **collisions are invisible**. Right‑click the model → *View* → *Collisions* to see them.

---

## 5. Activity 4 — Add Inertial Properties

Create `04_inertial.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="empty">

    <light type="directional" name="sun">
      <direction>-0.5 0.5 -1</direction>
      <diffuse>1 1 1 1</diffuse>
      <specular>0.1 0.1 0.1 1</specular>
    </light>

    <model name="ground_plane">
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
            <ambient>0.8 0.8 0.8 1</ambient>
            <diffuse>0.8 0.8 0.8 1</diffuse>
            <specular>0.8 0.8 0.8 1</specular>
          </material>
        </visual>
      </link>
    </model>

    <model name="inertial_box">
      <link name="link">

        <inertial>
          <mass>1.0</mass>
          <inertia>
            <ixx>0.1</ixx>
            <iyy>0.1</iyy>
            <izz>0.1</izz>
          </inertia>
        </inertial>

        <collision name="collision">
          <geometry>
            <box><size>1 1 1</size></box>
          </geometry>
        </collision>

        <visual name="visual">
          <geometry>
            <box><size>1 1 1</size></box>
          </geometry>
        </visual>

      </link>
    </model>

  </world>
</sdf>
```

Run it and press ▶:

```bash
gz sim 04_inertial.sdf
```

The box is **not static** and starts at z = 0, so half of it is inside the ground: the physics engine pushes it out. Change its pose to `<pose>0 0 3 0 0 0</pose>` (inside `<model>`) and watch it **fall**. Without `<inertial>` Gazebo uses mass = 1 kg and inertia = 1 kg·m².

---

## 6. Activity 5 — Multi‑Link Model (No Joints)

Create `05_multi_link.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <model name="multi_link">
    <static>true</static>

    <link name="link1">
      <visual name="v1">
        <geometry><box><size>1 1 1</size></box></geometry>
      </visual>
    </link>

    <link name="link2">
      <pose>2 0 0 0 0 0</pose>
      <visual name="v2">
        <geometry><box><size>1 1 1</size></box></geometry>
      </visual>
    </link>

  </model>
</sdf>
```

Run:

```bash
gz sim 05_multi_link.sdf
```

---

## 7. Activity 6 — Add a Joint

Create `06_joint_revolute.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="joint_example">

    <light type="directional" name="sun">
      <direction>-0.5 0.5 -1</direction>
      <diffuse>1 1 1 1</diffuse>
      <specular>0.1 0.1 0.1 1</specular>
    </light>

    <model name="ground_plane">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <plane><normal>0 0 1</normal><size>100 100</size></plane>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <plane><normal>0 0 1</normal><size>100 100</size></plane>
          </geometry>
          <material>
            <ambient>0.8 0.8 0.8 1</ambient>
            <diffuse>0.8 0.8 0.8 1</diffuse>
            <specular>0.8 0.8 0.8 1</specular>
          </material>
        </visual>
      </link>
    </model>

    <model name="joint_example">
      <link name="base">
        <visual name="v1">
          <geometry><box><size>1 1 0.2</size></box></geometry>
        </visual>
      </link>

      <link name="arm">
        <pose>0 0 1 0 0 0</pose>
        <visual name="v2">
          <geometry><box><size>0.2 0.2 2</size></box></geometry>
        </visual>
      </link>

      <joint name="joint1" type="revolute">
        <parent>base</parent>
        <child>arm</child>
        <axis><xyz>0 0 1</xyz></axis>
      </joint>

    </model>

  </world>
</sdf>
```

Run:

```bash
gz sim 06_joint_revolute.sdf
```

Press ▶: the model is dynamic, so the base falls on the ground. To **see the joint move**, select the `arm` link and apply a torque: ⋮ menu → **Apply Force Torque** → choose `arm` → torque z = 10 → *Apply*. The arm spins around the z‑axis of `joint1`.

> 💡 Right‑click the model → *View* → *Joints* draws the joint axes.

---

## 8. Activity 7 — Add a Sensor (IMU)

Create `07_imu.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="imu_example">

    <light type="directional" name="sun">
      <direction>-0.5 0.5 -1</direction>
      <diffuse>1 1 1 1</diffuse>
      <specular>0.1 0.1 0.1 1</specular>
    </light>

    <model name="ground_plane">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <plane><normal>0 0 1</normal><size>100 100</size></plane>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <plane><normal>0 0 1</normal><size>100 100</size></plane>
          </geometry>
          <material>
            <ambient>0.8 0.8 0.8 1</ambient>
            <diffuse>0.8 0.8 0.8 1</diffuse>
            <specular>0.8 0.8 0.8 1</specular>
          </material>
        </visual>
      </link>
    </model>

    <model name="imu_example">
      <pose>0 0 0.5 0 0 0</pose>

      <link name="link">

        <sensor name="imu_sensor" type="imu">
          <always_on>true</always_on>
          <update_rate>100</update_rate>
          <topic>imu/data</topic>
        </sensor>

        <visual name="v">
          <geometry><box><size>1 1 1</size></box></geometry>
        </visual>

      </link>

    </model>

  </world>
</sdf>
```

⚠️ This world will run, but **the IMU publishes nothing**. Try it:

```bash
gz sim -r 07_imu.sdf
gz topic -l | grep imu        # (another terminal) → nothing!
```

Sensors need a **system** that updates them. Add these lines right after `<world name="imu_example">`:

```xml
    <!-- Declaring ANY plugin disables the defaults, so list them too -->
    <plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
    <plugin filename="gz-sim-user-commands-system" name="gz::sim::systems::UserCommands"/>
    <plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>
    <!-- The system that computes IMU measurements -->
    <plugin filename="gz-sim-imu-system" name="gz::sim::systems::Imu"/>
```

Run it again:

```bash
gz sim -r 07_imu.sdf
gz topic -e -t /imu/data      # (another terminal)
```

✅ **Checkpoint** — messages with `linear_acceleration { z: 9.8 }` (gravity!) appear 100 times per second. In the GUI you can also add ⋮ → **Topic Viewer**.

---

## 9. Activity 8 — Add a Plugin Block (Empty)

Create `08_plugin_empty.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <model name="plugin_example">

    <link name="link">
      <visual name="v">
        <geometry><box><size>1 1 1</size></box></geometry>
      </visual>
    </link>

    <plugin name="empty_plugin" filename="libEmptyPlugin.so"/>

  </model>
</sdf>
```

Run it: Gazebo prints `Failed to load system plugin [libEmptyPlugin.so] : Could not find shared library.` — and keeps running. This is the error you will see whenever a plugin name or `filename` is wrong.

A plugin always has:

- `filename` — the shared library to load (e.g., `gz-sim-imu-system`)
- `name` — the class inside the library (e.g., `gz::sim::systems::Imu`)
- optional child elements — its configuration

---

## 10. Activity 9 — Complete Model

Create `09_complete_model.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="complete_model">

    <plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
    <plugin filename="gz-sim-user-commands-system" name="gz::sim::systems::UserCommands"/>
    <plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>
    <plugin filename="gz-sim-imu-system" name="gz::sim::systems::Imu"/>

    <light type="directional" name="sun">
      <direction>-0.5 0.5 -1</direction>
      <diffuse>1 1 1 1</diffuse>
      <specular>0.1 0.1 0.1 1</specular>
    </light>

    <model name="ground_plane">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <plane><normal>0 0 1</normal><size>100 100</size></plane>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <plane><normal>0 0 1</normal><size>100 100</size></plane>
          </geometry>
          <material>
            <ambient>0.8 0.8 0.8 1</ambient>
            <diffuse>0.8 0.8 0.8 1</diffuse>
            <specular>0.8 0.8 0.8 1</specular>
          </material>
        </visual>
      </link>
    </model>

    <model name="complete_model">

      <link name="base">
        <visual name="v1">
          <geometry><box><size>1 1 0.2</size></box></geometry>
        </visual>
      </link>

      <link name="arm">
        <pose>0 0 1 0 0 0</pose>
        <visual name="v2">
          <geometry><box><size>0.2 0.2 2</size></box></geometry>
        </visual>

        <sensor name="imu" type="imu">
          <always_on>true</always_on>
          <update_rate>100</update_rate>
          <topic>imu/data</topic>
        </sensor>
      </link>

      <joint name="joint1" type="revolute">
        <parent>base</parent>
        <child>arm</child>
        <axis><xyz>0 0 1</xyz></axis>
      </joint>

    </model>

  </world>
</sdf>
```

Run:

```bash
gz sim -r 09_complete_model.sdf
gz topic -e -t /imu/data
```

Apply a torque to `arm` (as in Activity 6) and watch `angular_velocity.z` change in the IMU messages.

---

## 11. Final Exercise

Create a model with:

- 3 links  
- 2 joints  
- 1 IMU  
- 1 camera  
- custom inertial values  
- custom poses  

Save it as:

```
10_final_exercise.sdf
```

Students must launch it and verify all components:

- `gz topic -l` lists the IMU and camera topics
- the camera image is visible in the GUI (⋮ → **Image Display**)

💡 A camera needs the **Sensors** system with a render engine — see [Sensors in Gazebo Sim](sensors_in_gazebo_sim).

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Intro to Gazebo](intro_gazebo_sim) | [3 · Gazebo Sim](intro_gazebo_sim) | [Fuel Models](fuel_models) |
