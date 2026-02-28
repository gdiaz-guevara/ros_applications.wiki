## Noise Models in Gazebo Sim (Harmonic)

Gazebo Sim supports noise injection for most sensors.  
Noise is defined inside a `<noise>` block and can be applied to:

- IMU  
- Camera  
- Depth camera  
- RGBD camera  
- LiDAR  
- Magnetometer  
- GPS  

Noise is essential for realistic simulation and for testing filtering algorithms.

General structure:

```xml
<noise type="gaussian">
  <mean>0.0</mean>
  <stddev>0.01</stddev>
</noise>
```

Supported noise types:

- `gaussian`
- `gaussian_quantized`

---

# IMU Noise

IMU supports noise on:

- angular velocity  
- linear acceleration  

### Clean IMU (already in chapter)

```xml
<sensor name="imu_sensor" type="imu">
  <update_rate>100</update_rate>
  <topic>imu/data</topic>
</sensor>
```

### IMU with Noise

```xml
<sensor name="imu_sensor" type="imu">
  <update_rate>100</update_rate>
  <topic>imu/data</topic>

  <imu>
    <angular_velocity>
      <noise type="gaussian">
        <mean>0.0</mean>
        <stddev>0.002</stddev>
      </noise>
    </angular_velocity>

    <linear_acceleration>
      <noise type="gaussian">
        <mean>0.0</mean>
        <stddev>0.01</stddev>
      </noise>
    </linear_acceleration>
  </imu>
</sensor>
```

---

# Camera Noise

Camera noise applies to pixel intensity.

### Clean Camera

```xml
<sensor name="camera_sensor" type="camera">
  <update_rate>30</update_rate>
  <topic>camera/image</topic>
</sensor>
```

### Camera with Noise

```xml
<sensor name="camera_sensor" type="camera">
  <update_rate>30</update_rate>
  <topic>camera/image</topic>

  <camera>
    <image>
      <noise type="gaussian">
        <mean>0.0</mean>
        <stddev>0.02</stddev>
      </noise>
    </image>
  </camera>
</sensor>
```

---

# Depth Camera Noise

Depth noise simulates sensor uncertainty.

### Clean Depth Camera

```xml
<sensor name="depth_camera" type="depth_camera">
  <update_rate>20</update_rate>
  <topic>camera/depth</topic>
</sensor>
```

### Depth Camera with Noise

```xml
<sensor name="depth_camera" type="depth_camera">
  <update_rate>20</update_rate>
  <topic>camera/depth</topic>

  <camera>
    <image>
      <noise type="gaussian">
        <mean>0.0</mean>
        <stddev>0.01</stddev>
      </noise>
    </image>
  </camera>
</sensor>
```

---

# RGBD Camera Noise

RGBD combines RGB noise + depth noise.

```xml
<sensor name="rgbd" type="rgbd_camera">
  <update_rate>20</update_rate>
  <topic>rgbd</topic>

  <camera>
    <image>
      <noise type="gaussian">
        <mean>0.0</mean>
        <stddev>0.02</stddev>
      </noise>
    </image>
  </camera>
</sensor>
```

---

# GPU LiDAR Noise

LiDAR noise applies to range measurements.

### Clean LiDAR

```xml
<sensor name="gpu_lidar" type="gpu_lidar">
  <update_rate>20</update_rate>
  <topic>lidar/scan</topic>
</sensor>
```

### LiDAR with Noise

```xml
<sensor name="gpu_lidar" type="gpu_lidar">
  <update_rate>20</update_rate>
  <topic>lidar/scan</topic>

  <lidar>
    <range>
      <noise type="gaussian">
        <mean>0.0</mean>
        <stddev>0.01</stddev>
      </noise>
    </range>
  </lidar>
</sensor>
```

---

# Magnetometer Noise

```xml
<sensor name="magnetometer" type="magnetometer">
  <update_rate>50</update_rate>
  <topic>mag/data</topic>

  <magnetometer>
    <noise type="gaussian">
      <mean>0.0</mean>
      <stddev>0.005</stddev>
    </noise>
  </magnetometer>
</sensor>
```

---

# GPS Noise

GPS noise simulates drift and jitter.

```xml
<sensor name="gps" type="gps">
  <update_rate>10</update_rate>
  <topic>gps/data</topic>

  <gps>
    <position_sensing>
      <noise type="gaussian">
        <mean>0.0</mean>
        <stddev>0.5</stddev>
      </noise>
    </position_sensing>
  </gps>
</sensor>
```

---

# Final Noise Activity

Students must create two versions of the same sensor suite:

### Version A — Clean Sensors  
### Version B — Sensors with Noise

Compare:

- IMU drift  
- Camera grain  
- Depth uncertainty  
- LiDAR jitter  
- GPS drift  

Save as:

```
sensor_suite_clean.sdf
sensor_suite_noisy.sdf
```

Launch both and compare the data streams in the GUI.
---
# Navigation

- [Back to Home](Home)
- [Before: Sensor in Gazebo](sensors_in_gazebo_sim)
- [Next: GUi From Scratch](gui_from_scratch)