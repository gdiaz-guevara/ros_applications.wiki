# SDFormat In Depth (Hands‑On)

This chapter teaches SDFormat by building real `.sdf` files step‑by‑step.  
No theory.  
Every section produces a working file that can be launched directly in Gazebo Sim (Harmonic).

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

You should see an empty world with an invisible static model.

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

Run:

```bash
gz sim 04_inertial.sdf
```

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

Run:

```bash
gz sim 07_imu.sdf
```

Open Topic Viewer → `/imu/data`.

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

This plugin will not load unless compiled, but students learn the structure.

---

## 10. Activity 9 — Complete Model

Create `09_complete_model.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="complete_model">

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
gz sim 09_complete_model.sdf
```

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

Students must launch it and verify all components.

---

# Navigation

- [Back to Home](Home)
- [Before: Intro Gazebo](intro_gazebo_sim)
- [Next: Fuel Models](fuel_models)