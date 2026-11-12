🏠 [Home](Home) › [3 · Gazebo Sim](intro_gazebo_sim) › **Sensors**

# Sensors in Gazebo Sim (Harmonic)

This chapter is a practical reference for **every common sensor** in Gazebo Sim: the system it needs, a complete SDF block, the meaning of its parameters and how to check that it publishes data. Everything here runs **without ROS**; in the [bridge module](ros_gz_bridge) you will send these topics to ROS 2.

At the end you will have this world running, with all sensors publishing:

![Sensor world with camera image and LiDAR panel](images/gazebo/sensors_world_gui.png)

---

# 1. Sensor fundamentals

Every sensor:

- lives **inside a `<link>`** (it moves with the link); use `<pose>` to offset it
- publishes on a **gz‑transport topic** set with `<topic>`
- runs at `<update_rate>` Hz; add `<always_on>true</always_on>` so it publishes even if nobody is subscribed
- is updated by a **system plugin declared in the `<world>`** ← the step everyone forgets

```xml
<sensor name="sensor_name" type="sensor_type">
  <always_on>true</always_on>
  <update_rate>frequency_hz</update_rate>
  <topic>topic_name</topic>
  <!-- sensor-specific configuration -->
</sensor>
```

# 2. The systems you must declare

| Sensor `type` | Required world system (`filename`) |
|---------------|------------------------------------|
| `camera`, `depth_camera`, `rgbd_camera`, `gpu_lidar`, `thermal_camera`, `segmentation_camera` | `gz-sim-sensors-system` (with `<render_engine>ogre2</render_engine>`) |
| `imu` | `gz-sim-imu-system` |
| `magnetometer` | `gz-sim-magnetometer-system` |
| `navsat` (GPS) | `gz-sim-navsat-system` **+ `<spherical_coordinates>` in the world** |
| `contact` | `gz-sim-contact-system` |
| `altimeter` / `air_pressure` | `gz-sim-altimeter-system` / `gz-sim-air-pressure-system` |

> ⚠️ Declaring **any** plugin in a world disables Gazebo's default systems, so always include **Physics**, **UserCommands** and **SceneBroadcaster** too. Without a sensor's system the world runs normally but **the topic never appears** — there is no error message.

The systems block used in this chapter:

```xml
<!-- ===================== SYSTEMS ===================== -->
<!-- As soon as a world declares ANY plugin, Gazebo stops loading its
     defaults, so we must list Physics, UserCommands and SceneBroadcaster. -->
<plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
<plugin filename="gz-sim-user-commands-system" name="gz::sim::systems::UserCommands"/>
<plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>

<!-- Rendering sensors: camera, depth, rgbd, gpu_lidar, thermal -->
<plugin filename="gz-sim-sensors-system" name="gz::sim::systems::Sensors">
  <render_engine>ogre2</render_engine>
</plugin>
<!-- Non-rendering sensors: each one needs its own system -->
<plugin filename="gz-sim-imu-system" name="gz::sim::systems::Imu"/>
<plugin filename="gz-sim-magnetometer-system" name="gz::sim::systems::Magnetometer"/>
<plugin filename="gz-sim-navsat-system" name="gz::sim::systems::NavSat"/>
<plugin filename="gz-sim-contact-system" name="gz::sim::systems::Contact"/>

<!-- Needed by the NavSat (GPS) sensor: ties the world origin to Earth -->
<spherical_coordinates>
  <surface_model>EARTH_WGS84</surface_model>
  <world_frame_orientation>ENU</world_frame_orientation>
  <latitude_deg>4.6028</latitude_deg>
  <longitude_deg>-74.0653</longitude_deg>
  <elevation>2600</elevation>
  <heading_deg>0</heading_deg>
</spherical_coordinates>
```

---

# 3. IMU (Inertial Measurement Unit)

```xml
<sensor name="imu_sensor" type="imu">
  <always_on>true</always_on>
  <update_rate>100</update_rate>
  <topic>imu/data</topic>
</sensor>
```

| Parameter | Meaning |
|-----------|---------|
| `update_rate` | Measurements per second (real IMUs: 100–1000 Hz) |
| Output | Orientation (quaternion), angular velocity (rad/s), linear acceleration (m/s², **includes gravity**: z ≈ 9.8 at rest) |

Check: `gz topic -e -t /imu/data`. Noise is added in the [next chapter](sensors_noise_in_gazebo_sim).

---

# 4. Camera

```xml
<sensor name="camera_sensor" type="camera">
  <pose>0.25 0 0 0 0 0</pose>
  <always_on>true</always_on>
  <update_rate>30</update_rate>
  <topic>camera/image</topic>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image><width>640</width><height>480</height><format>R8G8B8</format></image>
    <clip><near>0.1</near><far>100</far></clip>
  </camera>
</sensor>
```

| Parameter | Meaning |
|-----------|---------|
| `pose` | 0.25 m forward so the camera is not inside the box |
| `horizontal_fov` | Horizontal field of view in **radians** (1.047 = 60°) |
| `image/width`, `height` | Resolution in pixels |
| `image/format` | `R8G8B8` (color), `L8` (gray), … |
| `clip/near`, `far` | Objects closer/farther than this are not rendered |

Check: `gz topic -e -t /camera/image -n 1 | head`, or in the GUI ⋮ → **Image Display** → select `/camera/image`.

> 💡 Cameras look along the **+x axis** of their pose.

---

# 5. Depth camera

```xml
<sensor name="depth_camera" type="depth_camera">
  <pose>0.25 0 0 0 0 0</pose>
  <always_on>true</always_on>
  <update_rate>20</update_rate>
  <topic>camera/depth</topic>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image><width>320</width><height>240</height><format>R_FLOAT32</format></image>
    <clip><near>0.1</near><far>20</far></clip>
  </camera>
</sensor>
```

Each pixel is a **distance in meters** (`R_FLOAT32`). Topics: `/camera/depth` (image) and `/camera/depth/points` (point cloud).

---

# 6. RGB‑D camera

```xml
<sensor name="rgbd" type="rgbd_camera">
  <pose>0.25 0 0 0 0 0</pose>
  <always_on>true</always_on>
  <update_rate>20</update_rate>
  <topic>rgbd</topic>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image><width>320</width><height>240</height></image>
    <clip><near>0.1</near><far>20</far></clip>
  </camera>
</sensor>
```

One sensor, several topics: `/rgbd/image` (color), `/rgbd/depth_image`, `/rgbd/points`, `/rgbd/camera_info`.

---

# 7. GPU LiDAR

```xml
<sensor name="gpu_lidar" type="gpu_lidar">
  <pose>0 0 0.25 0 0 0</pose>
  <always_on>true</always_on>
  <visualize>true</visualize>
  <update_rate>10</update_rate>
  <topic>lidar/scan</topic>
  <lidar>
    <scan>
      <horizontal>
        <samples>360</samples>
        <resolution>1</resolution>
        <min_angle>-3.14159</min_angle>
        <max_angle>3.14159</max_angle>
      </horizontal>
      <vertical>
        <samples>1</samples>
        <resolution>1</resolution>
        <min_angle>0</min_angle>
        <max_angle>0</max_angle>
      </vertical>
    </scan>
    <range><min>0.1</min><max>20.0</max><resolution>0.01</resolution></range>
  </lidar>
</sensor>
```

| Parameter | Meaning |
|-----------|---------|
| `horizontal/samples` | Rays per revolution (360 → one per degree) |
| `min_angle` / `max_angle` | Angular range in radians (−π…π = 360°) |
| `vertical/samples` | 1 = 2D LiDAR. Use 16, 32… for a 3D LiDAR |
| `range/min`, `max` | Valid distances; outside → `inf` |
| `visualize` | Lets the GUI draw the rays (⋮ → **Visualize Lidar**) |

Topics: `/lidar/scan` (LaserScan) and `/lidar/scan/points` (point cloud).

---

# 8. Contact sensor

A contact sensor reports when one of its link's **collisions** touches something. In the example world it belongs to a green box that falls on the ground:

```xml
<sensor name="contact_sensor" type="contact">
  <always_on>true</always_on>
  <update_rate>50</update_rate>
  <contact>
    <!-- must be the NAME of a <collision> in this same link -->
    <collision>contact_collision</collision>
    <!-- for contact sensors the topic goes INSIDE <contact> -->
    <topic>contact/data</topic>
  </contact>
</sensor>
```

> ⚠️ Two details that make this sensor fail silently: `<collision>` must contain the **name** of a `<collision>` element of the same link, and the topic goes **inside `<contact>`** (a `<topic>` directly under `<sensor>` is ignored for this sensor type).

---

# 9. Magnetometer

```xml
<sensor name="magnetometer" type="magnetometer">
  <always_on>true</always_on>
  <update_rate>50</update_rate>
  <topic>mag/data</topic>
</sensor>
```

Measures the Earth's magnetic field (Tesla) in the sensor frame → used as a compass.

---

# 10. GPS (NavSat)

```xml
<sensor name="gps" type="navsat">
  <always_on>true</always_on>
  <update_rate>10</update_rate>
  <topic>gps/fix</topic>
</sensor>
```

In Gazebo Harmonic the GPS sensor type is **`navsat`** (the old `gps` type is not implemented). It needs:

1. the `gz-sim-navsat-system`, and
2. a `<spherical_coordinates>` block in the world that ties the world origin to a real latitude/longitude:

```xml
<spherical_coordinates>
  <surface_model>EARTH_WGS84</surface_model>
  <world_frame_orientation>ENU</world_frame_orientation>
  <latitude_deg>4.6028</latitude_deg>
  <longitude_deg>-74.0653</longitude_deg>
  <elevation>2600</elevation>
  <heading_deg>0</heading_deg>
</spherical_coordinates>
```

`ENU` means world **x = East, y = North, z = Up**. Check: `gz topic -e -t /gps/fix -n 1` → `latitude_deg: 4.6028…`.

---

# 11. Thermal camera

```xml
<sensor name="thermal" type="thermal_camera">
  <pose>0.25 0 0 0 0 0</pose>
  <always_on>true</always_on>
  <update_rate>10</update_rate>
  <topic>thermal/image</topic>
  <camera>
    <horizontal_fov>1.047</horizontal_fov>
    <image><width>320</width><height>240</height><format>L16</format></image>
    <clip><near>0.1</near><far>100</far></clip>
  </camera>
</sensor>
```

Each pixel is a temperature (`L16` = 16‑bit, Kelvin × 100 by default). Objects get a temperature with a `<plugin filename="gz-sim-thermal-system" name="gz::sim::systems::Thermal"><temperature>310</temperature></plugin>` inside a `<visual>`; everything else has the ambient temperature.

---

# 12. The complete, tested world

Save as `sensors_world.sdf` and run it:

```bash
gz sim -r sensors_world.sdf
```

<details>
<summary><b>📄 sensors_world.sdf (click to expand)</b></summary>

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="sensors_world">

    <!-- ===================== SYSTEMS ===================== -->
    <!-- As soon as a world declares ANY plugin, Gazebo stops loading its
         defaults, so we must list Physics, UserCommands and SceneBroadcaster. -->
    <plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
    <plugin filename="gz-sim-user-commands-system" name="gz::sim::systems::UserCommands"/>
    <plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>

    <!-- Rendering sensors: camera, depth, rgbd, gpu_lidar, thermal -->
    <plugin filename="gz-sim-sensors-system" name="gz::sim::systems::Sensors">
      <render_engine>ogre2</render_engine>
    </plugin>
    <!-- Non-rendering sensors: each one needs its own system -->
    <plugin filename="gz-sim-imu-system" name="gz::sim::systems::Imu"/>
    <plugin filename="gz-sim-magnetometer-system" name="gz::sim::systems::Magnetometer"/>
    <plugin filename="gz-sim-navsat-system" name="gz::sim::systems::NavSat"/>
    <plugin filename="gz-sim-contact-system" name="gz::sim::systems::Contact"/>

    <!-- Needed by the NavSat (GPS) sensor: ties the world origin to Earth -->
    <spherical_coordinates>
      <surface_model>EARTH_WGS84</surface_model>
      <world_frame_orientation>ENU</world_frame_orientation>
      <latitude_deg>4.6028</latitude_deg>
      <longitude_deg>-74.0653</longitude_deg>
      <elevation>2600</elevation>
      <heading_deg>0</heading_deg>
    </spherical_coordinates>

    <light type="directional" name="sun">
      <cast_shadows>true</cast_shadows>
      <pose>0 0 10 0 0 0</pose>
      <diffuse>1 1 1 1</diffuse>
      <specular>0.2 0.2 0.2 1</specular>
      <direction>-0.5 0.5 -1</direction>
    </light>

    <model name="ground_plane">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry><plane><normal>0 0 1</normal><size>100 100</size></plane></geometry>
        </collision>
        <visual name="visual">
          <geometry><plane><normal>0 0 1</normal><size>100 100</size></plane></geometry>
          <material>
            <ambient>0.8 0.8 0.8 1</ambient>
            <diffuse>0.8 0.8 0.8 1</diffuse>
          </material>
        </visual>
      </link>
    </model>

    <!-- Something for the cameras and the LiDAR to look at -->
    <model name="target_box">
      <static>true</static>
      <pose>3 0 0.5 0 0 0</pose>
      <link name="link">
        <collision name="collision"><geometry><box><size>1 1 1</size></box></geometry></collision>
        <visual name="visual">
          <geometry><box><size>1 1 1</size></box></geometry>
          <material><ambient>0.8 0.1 0.1 1</ambient><diffuse>0.8 0.1 0.1 1</diffuse></material>
        </visual>
      </link>
    </model>

    <!-- ===================== SENSOR MODEL ===================== -->
    <model name="sensor_box">
      <static>true</static>
      <pose>0 0 0.5 0 0 0</pose>
      <link name="link">
        <collision name="collision"><geometry><box><size>0.4 0.4 0.4</size></box></geometry></collision>
        <visual name="visual">
          <geometry><box><size>0.4 0.4 0.4</size></box></geometry>
          <material><ambient>0.2 0.2 0.8 1</ambient><diffuse>0.2 0.2 0.8 1</diffuse></material>
        </visual>

        <sensor name="imu_sensor" type="imu">
          <always_on>true</always_on>
          <update_rate>100</update_rate>
          <topic>imu/data</topic>
        </sensor>

        <sensor name="camera_sensor" type="camera">
          <pose>0.25 0 0 0 0 0</pose>
          <always_on>true</always_on>
          <update_rate>30</update_rate>
          <topic>camera/image</topic>
          <camera>
            <horizontal_fov>1.047</horizontal_fov>
            <image><width>640</width><height>480</height><format>R8G8B8</format></image>
            <clip><near>0.1</near><far>100</far></clip>
          </camera>
        </sensor>

        <sensor name="depth_camera" type="depth_camera">
          <pose>0.25 0 0 0 0 0</pose>
          <always_on>true</always_on>
          <update_rate>20</update_rate>
          <topic>camera/depth</topic>
          <camera>
            <horizontal_fov>1.047</horizontal_fov>
            <image><width>320</width><height>240</height><format>R_FLOAT32</format></image>
            <clip><near>0.1</near><far>20</far></clip>
          </camera>
        </sensor>

        <sensor name="rgbd" type="rgbd_camera">
          <pose>0.25 0 0 0 0 0</pose>
          <always_on>true</always_on>
          <update_rate>20</update_rate>
          <topic>rgbd</topic>
          <camera>
            <horizontal_fov>1.047</horizontal_fov>
            <image><width>320</width><height>240</height></image>
            <clip><near>0.1</near><far>20</far></clip>
          </camera>
        </sensor>

        <sensor name="gpu_lidar" type="gpu_lidar">
          <pose>0 0 0.25 0 0 0</pose>
          <always_on>true</always_on>
          <visualize>true</visualize>
          <update_rate>10</update_rate>
          <topic>lidar/scan</topic>
          <lidar>
            <scan>
              <horizontal>
                <samples>360</samples>
                <resolution>1</resolution>
                <min_angle>-3.14159</min_angle>
                <max_angle>3.14159</max_angle>
              </horizontal>
              <vertical>
                <samples>1</samples>
                <resolution>1</resolution>
                <min_angle>0</min_angle>
                <max_angle>0</max_angle>
              </vertical>
            </scan>
            <range><min>0.1</min><max>20.0</max><resolution>0.01</resolution></range>
          </lidar>
        </sensor>

        <sensor name="magnetometer" type="magnetometer">
          <always_on>true</always_on>
          <update_rate>50</update_rate>
          <topic>mag/data</topic>
        </sensor>

        <sensor name="gps" type="navsat">
          <always_on>true</always_on>
          <update_rate>10</update_rate>
          <topic>gps/fix</topic>
        </sensor>

        <sensor name="thermal" type="thermal_camera">
          <pose>0.25 0 0 0 0 0</pose>
          <always_on>true</always_on>
          <update_rate>10</update_rate>
          <topic>thermal/image</topic>
          <camera>
            <horizontal_fov>1.047</horizontal_fov>
            <image><width>320</width><height>240</height><format>L16</format></image>
            <clip><near>0.1</near><far>100</far></clip>
          </camera>
        </sensor>
      </link>
    </model>

    <!-- Contact sensor: a box that falls on the ground -->
    <model name="contact_box">
      <pose>-2 0 1.5 0 0 0</pose>
      <link name="link">
        <inertial>
          <mass>1.0</mass>
          <inertia><ixx>0.167</ixx><iyy>0.167</iyy><izz>0.167</izz></inertia>
        </inertial>
        <collision name="contact_collision">
          <geometry><box><size>1 1 1</size></box></geometry>
        </collision>
        <visual name="visual">
          <geometry><box><size>1 1 1</size></box></geometry>
          <material><ambient>0.1 0.8 0.1 1</ambient><diffuse>0.1 0.8 0.1 1</diffuse></material>
        </visual>
        <sensor name="contact_sensor" type="contact">
          <always_on>true</always_on>
          <update_rate>50</update_rate>
          <contact>
            <!-- must be the NAME of a <collision> in this same link -->
            <collision>contact_collision</collision>
            <!-- for contact sensors the topic goes INSIDE <contact> -->
            <topic>contact/data</topic>
          </contact>
        </sensor>
      </link>
    </model>

  </world>
</sdf>
```

</details>

### Verify every sensor

```bash
gz topic -l      # all topics
for t in /imu/data /camera/image /camera/depth /rgbd/image /lidar/scan \
         /mag/data /gps/fix /thermal/image /contact/data; do
  echo "== $t"; gz topic -e -t $t -n 1 | head -3
done
```

✅ **Checkpoint** — every topic prints a message header. If one prints nothing, check the system table of section 2.

### Optional: see the sensors in the GUI

Paste this `<gui>` block inside `<world>` (e.g., right before the `<light>`) to get the layout of the screenshot at the top: 3D view, **Image Display** (select a camera topic) and **Visualize Lidar** (press the refresh button, then pick `/lidar/scan`).

<details>
<summary><b>📄 GUI block (click to expand)</b></summary>

```xml
    <gui fullscreen="0">
      <plugin filename="MinimalScene" name="3D View">
        <gz-gui>
          <title>3D View</title>
          <property type="bool" key="showTitleBar">false</property>
          <property type="string" key="state">docked</property>
        </gz-gui>
        <engine>ogre2</engine>
        <scene>scene</scene>
        <ambient_light>0.4 0.4 0.4</ambient_light>
        <background_color>0.8 0.8 0.8</background_color>
        <camera_pose>-3.5 -3.5 3.5 0 0.55 0.785</camera_pose>
      </plugin>
      <plugin filename="GzSceneManager" name="Scene Manager">
        <gz-gui><property key="state" type="string">floating</property><property key="width" type="double">5</property><property key="height" type="double">5</property><property key="showTitleBar" type="bool">false</property></gz-gui>
      </plugin>
      <plugin filename="InteractiveViewControl" name="Interactive view control">
        <gz-gui><property key="state" type="string">floating</property><property key="width" type="double">5</property><property key="height" type="double">5</property><property key="showTitleBar" type="bool">false</property></gz-gui>
      </plugin>
      <plugin filename="WorldControl" name="World control">
        <gz-gui>
          <property type="bool" key="showTitleBar">false</property>
          <property type="double" key="height">72</property>
          <property type="string" key="state">floating</property>
          <anchors target="3D View"><line own="left" target="left"/><line own="bottom" target="bottom"/></anchors>
        </gz-gui>
        <play_pause>true</play_pause>
        <step>true</step>
        <start_paused>false</start_paused>
      </plugin>
      <!-- Shows any image topic (camera, depth, thermal...) -->
      <plugin filename="ImageDisplay" name="Image Display">
        <gz-gui><property key="state" type="string">docked</property></gz-gui>
        <topic>camera/image</topic>
        <topic_picker>true</topic_picker>
      </plugin>
      <!-- Draws the LiDAR rays in the 3D view -->
      <plugin filename="VisualizeLidar" name="Visualize Lidar">
        <gz-gui><property key="state" type="string">docked</property></gz-gui>
      </plugin>
      <plugin filename="EntityTree" name="Entity tree">
        <gz-gui><property type="string" key="state">docked_collapsed</property></gz-gui>
      </plugin>
    </gui>
```

</details>

You will learn what each GUI plugin does in [GUI from Scratch](gui_from_scratch).

---

# 13. Final activity set

Starting from `sensors_world.sdf`, create:

### Activity 1 — `sensor_suite_1.sdf`
A **mobile‑robot‑like** model (box body + 4 cylinder "wheels", static) with an IMU, a front camera and a 360° GPU LiDAR on top.

### Activity 2 — `sensor_suite_2.sdf`
A model with an RGB‑D camera, a contact sensor on its bumper and a magnetometer. Make something fall on the bumper and show the contact messages.

### Activity 3 — `sensor_suite_3.sdf`
A complete sensor suite: IMU, camera, depth camera, **3D** LiDAR (16 vertical samples, ±15°), GPS located at your university's coordinates, thermal camera and one "hot" object (310 K).

Each activity must:

- include terrain (ground plane) and light
- use custom update rates and custom topic names
- use meaningful poses (sensors outside the body, cameras looking at something)
- be verified with `gz topic -e` (include the output in your report)

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Worlds & Terrain](create_world_and_terrain) | [3 · Gazebo Sim](intro_gazebo_sim) | [Sensor Noise](sensors_noise_in_gazebo_sim) |
