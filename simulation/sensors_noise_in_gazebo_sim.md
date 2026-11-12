🏠 [Home](Home) › [3 · Gazebo Sim](intro_gazebo_sim) › **Sensor Noise**

# Noise Models in Gazebo Sim (Harmonic)

Simulated sensors are **perfect** by default: an IMU at rest reads exactly 0 rad/s, a LiDAR measures distances with infinite precision. Real sensors are not. Adding noise is essential to:

- test filters (Kalman, EKF) and SLAM in realistic conditions
- avoid algorithms that "only work in simulation"
- reproduce the datasheet specs of a real sensor

---

## 1. The noise block

```xml
<noise type="gaussian">
  <mean>0.0</mean>        <!-- bias: constant offset -->
  <stddev>0.01</stddev>   <!-- standard deviation: random jitter -->
</noise>
```

| Type | Effect |
|------|--------|
| `gaussian` | value + N(mean, stddev²) — the usual choice |
| `gaussian_quantized` | the same, then rounded to a `<precision>` step (like an ADC) |

Some sensors also accept `<bias_mean>`, `<bias_stddev>` (random constant bias per run) and `<dynamic_bias_stddev>` (slowly drifting bias, typical of IMU gyros).

> ⚠️ **Where you put `<noise>` matters — and Gazebo does not complain if it is wrong**: an unknown element is silently ignored and your sensor stays perfect. Always validate with:
>
> ```bash
> gz sdf -k my_world.sdf     # must print "Valid." with NO warnings
> ```
>
> A warning like `XML Element[noise], child of element[range], not defined in SDF` means the noise is being ignored.

| Sensor | Where `<noise>` goes |
|--------|----------------------|
| IMU | `<imu><angular_velocity><x>` (and `y`, `z`), `<imu><linear_acceleration><x>`… — **one per axis** |
| Camera / depth / RGB‑D | `<camera><noise>` (**not** inside `<image>`) |
| GPU LiDAR | `<lidar><noise>` (**not** inside `<range>`) |
| Magnetometer | `<magnetometer><x>`, `<y>`, `<z>` |
| NavSat (GPS) | `<navsat><position_sensing><horizontal>` / `<vertical>` (and `<velocity_sensing>`) |

Camera and LiDAR use the **child‑element** syntax `<noise><type>gaussian</type>…</noise>`; the others use the **attribute** syntax `<noise type="gaussian">`. Both are shown below exactly as validated.

---

## 2. IMU with noise

```xml
<sensor name="imu_sensor" type="imu">
  <always_on>true</always_on>
  <update_rate>100</update_rate>
  <topic>imu/data</topic>
  <imu>
    <angular_velocity>
      <x><noise type="gaussian"><mean>0.0</mean><stddev>0.002</stddev></noise></x>
      <y><noise type="gaussian"><mean>0.0</mean><stddev>0.002</stddev></noise></y>
      <z><noise type="gaussian"><mean>0.0</mean><stddev>0.002</stddev></noise></z>
    </angular_velocity>
    <linear_acceleration>
      <x><noise type="gaussian"><mean>0.0</mean><stddev>0.01</stddev></noise></x>
      <y><noise type="gaussian"><mean>0.0</mean><stddev>0.01</stddev></noise></y>
      <z><noise type="gaussian"><mean>0.0</mean><stddev>0.01</stddev></noise></z>
    </linear_acceleration>
  </imu>
</sensor>
```

Gyro noise in rad/s, accelerometer noise in m/s².

## 3. Camera with noise

```xml
<sensor name="camera_sensor" type="camera">
  <always_on>true</always_on>
  <update_rate>30</update_rate>
  <topic>camera/image</topic>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image><width>640</width><height>480</height><format>R8G8B8</format></image>
    <clip><near>0.1</near><far>100</far></clip>
    <noise><type>gaussian</type><mean>0.0</mean><stddev>0.02</stddev></noise>
  </camera>
</sensor>
```

The noise is applied to each pixel value (0–1 scale): 0.02 ≈ 2 % grain.

## 4. Depth camera with noise

```xml
<sensor name="depth_camera" type="depth_camera">
  <always_on>true</always_on>
  <update_rate>20</update_rate>
  <topic>camera/depth</topic>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image><width>320</width><height>240</height><format>R_FLOAT32</format></image>
    <clip><near>0.1</near><far>20</far></clip>
    <noise><type>gaussian</type><mean>0.0</mean><stddev>0.01</stddev></noise>
  </camera>
</sensor>
```

## 5. RGB‑D camera with noise

```xml
<sensor name="rgbd" type="rgbd_camera">
  <always_on>true</always_on>
  <update_rate>20</update_rate>
  <topic>rgbd</topic>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image><width>320</width><height>240</height></image>
    <clip><near>0.1</near><far>20</far></clip>
    <noise><type>gaussian</type><mean>0.0</mean><stddev>0.02</stddev></noise>
  </camera>
</sensor>
```

## 6. GPU LiDAR with noise

```xml
<sensor name="gpu_lidar" type="gpu_lidar">
  <always_on>true</always_on>
  <update_rate>10</update_rate>
  <topic>lidar/scan</topic>
  <lidar>
    <scan><horizontal><samples>360</samples><resolution>1</resolution><min_angle>-3.14159</min_angle><max_angle>3.14159</max_angle></horizontal></scan>
    <range><min>0.1</min><max>20.0</max><resolution>0.01</resolution></range>
    <noise><type>gaussian</type><mean>0.0</mean><stddev>0.01</stddev></noise>
  </lidar>
</sensor>
```

`stddev` in meters: 0.01 = ±1 cm, typical of a 2D LiDAR like the RPLIDAR.

## 7. Magnetometer with noise

```xml
<sensor name="magnetometer" type="magnetometer">
  <always_on>true</always_on>
  <update_rate>50</update_rate>
  <topic>mag/data</topic>
  <magnetometer>
    <x><noise type="gaussian"><mean>0.0</mean><stddev>0.005</stddev></noise></x>
    <y><noise type="gaussian"><mean>0.0</mean><stddev>0.005</stddev></noise></y>
    <z><noise type="gaussian"><mean>0.0</mean><stddev>0.005</stddev></noise></z>
  </magnetometer>
</sensor>
```

## 8. GPS (NavSat) with noise

```xml
<sensor name="gps" type="navsat">
  <always_on>true</always_on>
  <update_rate>10</update_rate>
  <topic>gps/fix</topic>
  <navsat>
    <position_sensing>
      <horizontal><noise type="gaussian"><mean>0.0</mean><stddev>0.00001</stddev></noise></horizontal>
      <vertical><noise type="gaussian"><mean>0.0</mean><stddev>0.5</stddev></noise></vertical>
    </position_sensing>
  </navsat>
</sensor>
```

> ⚠️ For the NavSat sensor, the **horizontal** noise is expressed in **degrees** of latitude/longitude, not meters ([sdformat#1572](https://github.com/gazebosim/sdformat/issues/1572)). `0.00001°` ≈ **1.1 m**. Vertical noise is in meters.

---

## 9. See the difference

Replace the IMU and GPS of your `sensors_world.sdf` from the [previous chapter](sensors_in_gazebo_sim) by the noisy versions and compare:

```bash
gz topic -e -t /imu/data -n 5 | grep -A3 angular_velocity
```

| Clean IMU (at rest) | Noisy IMU (at rest) |
|---------------------|---------------------|
| `z: 0` every message | `z: 0.0059`, `z: -0.0026`, `z: 0.0027`, … |

```bash
gz topic -e -t /gps/fix -n 3 | grep latitude
```

The latitude now jumps around the true value by ~1 m.

---

## 10. Final noise activity

Create **two** versions of the same sensor suite (IMU, camera, depth camera, LiDAR, GPS):

```text
sensor_suite_clean.sdf
sensor_suite_noisy.sdf
```

1. Validate both with `gz sdf -k` (no warnings!).
2. Record 10 s of IMU data from each: `gz topic -e -t /imu/data > imu_clean.txt` (Ctrl+C after 10 s).
3. With Python, compute the **standard deviation** of `angular_velocity.z` in both files. Does the noisy one match the `stddev` you configured?
4. Repeat for one LiDAR beam (always pointing at the same wall) and for the GPS latitude converted to meters (`Δlat × 111 320`).
5. Take screenshots of the clean and noisy camera images.

Deliver: the two `.sdf` files, the Python script and a table *configured stddev vs measured stddev* for each sensor.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Sensors](sensors_in_gazebo_sim) | [3 · Gazebo Sim](intro_gazebo_sim) | [GUI from Scratch](gui_from_scratch) |
