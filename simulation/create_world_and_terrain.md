🏠 [Home](Home) › [3 · Gazebo Sim](intro_gazebo_sim) › **Worlds & Terrain**

# Creating Worlds and Terrain in Gazebo Sim (Hands‑On)

This chapter teaches how to build complete worlds in Gazebo Sim (Harmonic) using SDFormat.  
All examples are fully self‑contained and do not rely on external models or system paths.

Students will learn how to:

- create a world from scratch  
- add terrain (ground plane)  
- add directional light  
- place objects  
- control poses  
- build scenes step by step  

---

## 1. World Structure Overview

A world in Gazebo Sim is defined inside:

```xml
<sdf version="1.9">
  <world name="my_world">
    <!-- content -->
  </world>
</sdf>
```

Inside the world you can add:

- lights  
- terrain  
- models  
- sensors  
- plugins  
- physics settings  

This chapter focuses on terrain, lighting, and basic objects.

---

## 2. Adding a Directional Light (Sun)

Every world should include at least one light.  
A directional light simulates sunlight:

```xml
<light type="directional" name="sun">
  <direction>-0.5 0.5 -1</direction>
  <diffuse>1 1 1 1</diffuse>
  <specular>0.1 0.1 0.1 1</specular>
</light>
```

This light illuminates the entire scene.

| Element | Meaning |
|---------|---------|
| `type` | `directional` (sun, parallel rays), `point` (bulb), `spot` (flashlight) |
| `direction` | Vector the light points to — here down and slightly sideways |
| `diffuse` / `specular` | Color of the light (RGBA 0–1) and of the highlights |
| `<cast_shadows>true</cast_shadows>` | Optional: enable shadows |

---

## 3. Creating a Ground Plane (Terrain)

Gazebo Sim does not include a default ground plane.  
You must create your own terrain using a plane geometry.

This is the official ground plane used throughout the course:

```xml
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
```

This creates a large, flat terrain suitable for most simulations.

---

## 4. Complete Minimal World with Terrain

Create `01_basic_world.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="basic_world">

    <!-- Sun -->
    <light type="directional" name="sun">
      <direction>-0.5 0.5 -1</direction>
      <diffuse>1 1 1 1</diffuse>
      <specular>0.1 0.1 0.1 1</specular>
    </light>

    <!-- Ground Plane -->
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

  </world>
</sdf>
```

Run:

```bash
gz sim 01_basic_world.sdf
```

---

## 5. Adding Objects to the World

You can add any model directly inside the world.

Example: a simple box.

Create `02_world_with_box.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="world_with_box">

    <light type="directional" name="sun">
      <direction>-0.5 0.5 -1</direction>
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
        </visual>
      </link>
    </model>

    <!-- Box -->
    <model name="box">
      <pose>0 0 0.5 0 0 0</pose>
      <link name="link">
        <collision name="collision">
          <geometry><box><size>1 1 1</size></box></geometry>
        </collision>
        <visual name="visual">
          <geometry><box><size>1 1 1</size></box></geometry>
          <material>
            <ambient>0.2 0.2 0.8 1</ambient>
          </material>
        </visual>
      </link>
    </model>

  </world>
</sdf>
```

Run:

```bash
gz sim 02_world_with_box.sdf
```

The box has no `<static>` tag and no `<inertial>`, so it is a **dynamic** body with the default mass (1 kg). It starts at z = 0.5 (half its height), so it rests exactly on the ground. Change the pose to `0 0 3 0 0 0.5`, press ▶, and watch it fall and rotate.

> 💡 `<static>true</static>` = the model never moves (walls, furniture you don't want to push). Static models are also cheaper to simulate.

---

## 6. Adding Multiple Objects

Create `03_world_multiple_objects.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="multi_objects">

    <light type="directional" name="sun">
      <direction>-0.5 0.5 -1</direction>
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
        </visual>
      </link>
    </model>

    <!-- Box 1 -->
    <model name="box1">
      <pose>0 0 0.5 0 0 0</pose>
      <link name="link">
        <visual name="v"><geometry><box><size>1 1 1</size></box></geometry></visual>
        <collision name="c"><geometry><box><size>1 1 1</size></box></geometry></collision>
      </link>
    </model>

    <!-- Box 2 -->
    <model name="box2">
      <pose>2 0 0.5 0 0 0</pose>
      <link name="link">
        <visual name="v"><geometry><box><size>1 1 1</size></box></geometry></visual>
        <collision name="c"><geometry><box><size>1 1 1</size></box></geometry></collision>
      </link>
    </model>

  </world>
</sdf>
```

```bash
gz sim 03_world_multiple_objects.sdf
```

> ⚠️ Every `<model>` in a world needs a **unique name**. Two models called `box` → the second one is not loaded.

---

## 6.1 Walls: a simple room

Robots need obstacles to map and navigate. A wall is just a long, thin, static box. Example — one wall of a 6 × 6 m room:

```xml
<model name="wall_north">
  <static>true</static>
  <pose>0 3 0.5 0 0 0</pose>
  <link name="link">
    <collision name="c"><geometry><box><size>6 0.1 1</size></box></geometry></collision>
    <visual name="v">
      <geometry><box><size>6 0.1 1</size></box></geometry>
      <material><ambient>0.6 0.6 0.6 1</ambient><diffuse>0.6 0.6 0.6 1</diffuse></material>
    </visual>
  </link>
</model>
```

Copy it three times (`wall_south` at y = −3, `wall_east`/`wall_west` at x = ±3 with yaw = 1.5708) to close the room.

## 6.2 Real terrain from Fuel

For outdoor scenes you don't need to model terrain by hand: Fuel has complete environments. In the outdoor‑navigation module you will use **Sonoma Raceway**, a real race track:

```xml
<include>
  <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Sonoma Raceway</uri>
  <pose>-287.5 143.5 -7 0 0 0</pose>
</include>
```

(≈100 MB, the first download takes a while.)

---

## 7. Final Exercise

Create a world that includes:

- a directional light
- a ground plane
- a **closed room** (4 walls) of at least 6 × 6 m
- at least 5 obstacles inside, with different sizes and orientations (yaw)
- at least one **dynamic** object that falls when the simulation starts

💡 Keep this world: in the SLAM module you can map it with the P3DX.

Save it as:

```
04_custom_world.sdf
```

Launch it and verify that all objects appear correctly.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Fuel Models](fuel_models) | [3 · Gazebo Sim](intro_gazebo_sim) | [Sensors](sensors_in_gazebo_sim) |
