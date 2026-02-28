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

---

## 7. Final Exercise

Create a world that includes:

- a directional light  
- a ground plane  
- at least 3 objects  
- different poses  
- different sizes  
- a meaningful arrangement (e.g., a small scene)  

Save it as:

```
04_custom_world.sdf
```

Launch it and verify that all objects appear correctly.
---

# Navigation

- [Back to Home](Home)
- [Before: Fuel Model](fuel_models)
- [Next: Sensors](sensors_in_gazebo_sim)
