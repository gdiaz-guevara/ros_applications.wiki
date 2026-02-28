# Sensors in Gazebo Sim (Harmonic) — In Depth

This chapter provides a complete, practical, and parameter‑focused guide to sensors in Gazebo Sim (Harmonic).  
It is designed as a reference chapter: every sensor includes a full SDF block, parameter explanations, and a working example.

All examples are self‑contained and do not require ROS.  
ROS integration will be covered in a later chapter.

---

# 1. Sensor Fundamentals

Sensors in Gazebo Sim:

- must be placed inside a `<link>`
- publish data through Gazebo Transport
- require an `<update_rate>`
- require a `<topic>`
- may include sensor‑specific configuration blocks

General structure:

```xml
<sensor name="sensor_name" type="sensor_type">
  <update_rate>frequency_hz</update_rate>
  <topic>topic_name</topic>
  <!-- sensor-specific configuration -->
</sensor>
```

---

# 2. Base World Template (Used in All Examples)

Every example in this chapter uses the same world:

```xml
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
```

---

# 3. IMU Sensor (Inertial Measurement Unit)

## 3.1 Full SDF Block

```xml
<sensor name="imu_sensor" type="imu">
  <update_rate>100</update_rate>
  <topic>imu/data</topic>
  <always_on>true</always_on>
  <imu>
    <angular_velocity>
      <x>0</x>
      <y>0</y>
      <z>0</z>
    </angular_velocity>
    <linear_acceleration>
      <x>0</x>
      <y>0</y>
      <z>0</z>
    </linear_acceleration>
  </imu>
</sensor>
```

## 3.2 Parameter Explanation

- **update_rate** — frequency in Hz  
- **topic** — Gazebo Transport topic  
- **always_on** — forces continuous publishing  
- **imu/angular_velocity** — initial bias  
- **imu/linear_acceleration** — initial bias  

## 3.3 Complete Example

`01_imu.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="imu_world">

    <!-- Sun + Ground -->
    ... (base world template)

    <model name="imu_box">
      <pose>0 0 1 0 0 0</pose>

      <link name="link">

        <sensor name="imu_sensor" type="imu">
          <update_rate>100</update_rate>
          <topic>imu/data</topic>
          <always_on>true</always_on>
        </sensor>

        <visual name="visual">
          <geometry><box><size>1 1 1</size></box></geometry>
        </visual>

      </link>
    </model>

  </world>
</sdf>
```

---

# 4. Camera Sensor

## 4.1 Full SDF Block

```xml
<sensor name="camera_sensor" type="camera">
  <update_rate>30</update_rate>
  <topic>camera/image</topic>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image>
      <width>640</width>
      <height>480</height>
      <format>R8G8B8</format>
    </image>
    <clip>
      <near>0.1</near>
      <far>100</far>
    </clip>
  </camera>
</sensor>
```

## 4.2 Parameter Explanation

- **horizontal_fov** — radians  
- **image/format** — R8G8B8, B8G8R8, L8, etc.  
- **clip** — near/far clipping planes  

## 4.3 Complete Example

`02_camera.sdf` (same structure as IMU example).

---

# 5. Depth Camera

## 5.1 Full SDF Block

```xml
<sensor name="depth_camera" type="depth_camera">
  <update_rate>20</update_rate>
  <topic>camera/depth</topic>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image>
      <width>640</width>
      <height>480</height>
      <format>R_FLOAT32</format>
    </image>
    <clip>
      <near>0.1</near>
      <far>20</far>
    </clip>
  </camera>
</sensor>
```

---

# 6. RGBD Camera

## 6.1 Full SDF Block

```xml
<sensor name="rgbd" type="rgbd_camera">
  <update_rate>20</update_rate>
  <topic>rgbd</topic>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image>
      <width>640</width>
      <height>480</height>
    </image>
  </camera>
</sensor>
```

---

# 7. GPU LiDAR

## 7.1 Full SDF Block

```xml
<sensor name="gpu_lidar" type="gpu_lidar">
  <update_rate>20</update_rate>
  <topic>lidar/scan</topic>
  <lidar>
    <horizontal>
      <samples>360</samples>
      <resolution>1</resolution>
      <min_angle>-3.14</min_angle>
      <max_angle>3.14</max_angle>
    </horizontal>
    <vertical>
      <samples>1</samples>
      <resolution>1</resolution>
      <min_angle>0</min_angle>
      <max_angle>0</max_angle>
    </vertical>
    <range>
      <min>0.1</min>
      <max>20.0</max>
    </range>
  </lidar>
</sensor>
```

---

# 8. Contact Sensor

## 8.1 Full SDF Block

```xml
<sensor name="contact_sensor" type="contact">
  <update_rate>50</update_rate>
  <topic>contact/data</topic>
  <contact>
    <collision>collision</collision>
  </contact>
</sensor>
```

---

# 9. Magnetometer

## 9.1 Full SDF Block

```xml
<sensor name="magnetometer" type="magnetometer">
  <update_rate>50</update_rate>
  <topic>mag/data</topic>
</sensor>
```

---

# 10. GPS

## 10.1 Full SDF Block

```xml
<sensor name="gps" type="gps">
  <update_rate>10</update_rate>
  <topic>gps/data</topic>
</sensor>
```

---

# 11. Thermal Camera

## 11.1 Full SDF Block

```xml
<sensor name="thermal" type="thermal_camera">
  <update_rate>10</update_rate>
  <topic>thermal/image</topic>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image>
      <width>320</width>
      <height>240</height>
      <format>L16</format>
    </image>
  </camera>
</sensor>
```

---

# 12. Final Activity Set

Students must create:

### Activity 1  
A model with:

- IMU  
- Camera  
- GPU LiDAR  

### Activity 2  
A model with:

- RGBD camera  
- Contact sensor  
- Magnetometer  

### Activity 3  
A complete sensor suite:

- IMU  
- Camera  
- Depth camera  
- LiDAR  
- GPS  
- Thermal camera  

Each activity must:

- include terrain  
- include light  
- use custom update rates  
- use custom topics  
- use meaningful poses  

Save as:

```
sensor_suite_X.sdf
```

---
# Navigation

- [Back to Home](Home)
- [Before: Create a World](create_world_and_terrain)
- [Next: Sensors Noise](sensors_noise_in_gazebo_sim)