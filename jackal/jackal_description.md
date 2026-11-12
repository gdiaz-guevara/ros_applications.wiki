🏠 [Home](Home) › **8 · Jackal + EasyNav**

# The Jackal: a Modular Robot Description

This semester's second robot is the **Clearpath Jackal**, a 4‑wheel skid‑steer UGV used in research for both indoor and outdoor work. Its description is a great example of how **professional robot descriptions are organized**: properties at the top, one macro per component, and an *accessories* layer that plugs sensors onto standard mounting points.

![Jackal in RViz2](images/jackal/jackal_rviz.png)

**You will learn:**

- how a real robot description is split into reusable macros
- default macro parameters (`min_angle:=-2.2689`) and block parameters (`*origin`)
- the *mount point* pattern used to attach payloads
- how the Jackal differs from the P3DX (and why it matters for navigation)

**Prerequisites:** the whole [URDF & Xacro module](Introduction_to_URDF).

---

## 1. Package structure

```text
jackal_description/
├── CMakeLists.txt                 # installs launch/, urdf/, meshes/
├── package.xml
├── launch/display.launch.py       # same urdf_launch pattern as rasbot_description
├── meshes/                        # jackal-base.stl, jackal-wheel.stl, hokuyo_utm30.stl, ...
└── urdf/
    ├── jackal.urdf.xacro          # MAIN FILE: properties + calls the macros
    ├── jackal_material.xacro      # colors
    ├── base.urdf.xacro            # macro jackal_base: chassis, fenders, IMU, GPS, mounts
    ├── wheel.urdf.xacro           # macro wheel (used 4 times)
    ├── accessories.urdf.xacro     # which sensors are mounted where
    └── accessories/
        ├── hokuyo_utm30.urdf.xacro
        ├── novatel_smart7.urdf.xacro
        ├── bridge_plate.urdf.xacro
        ├── standoffs.urdf.xacro
        ├── camera_mount.urdf.xacro
        ├── pointgrey_flea3.urdf.xacro
        └── stereo_camera_mount.urdf.xacro
```

Get it from the course repository (`jackal_description/`) into `~/ras_ws/src` and visualize it:

```bash
cd ~/ras_ws && colcon build --symlink-install --packages-select jackal_description
source install/setup.bash
ros2 launch jackal_description display.launch.py
```

```mermaid
flowchart TD
    J["jackal.urdf.xacro<br/>(properties)"] --> B["base.urdf.xacro<br/>jackal_base macro"]
    J --> W["wheel.urdf.xacro<br/>wheel macro × 4"]
    J --> A["accessories.urdf.xacro"]
    A --> H["hokuyo_utm30 × 2<br/>(front + rear)"]
    A --> N["novatel_smart7 + bridge_plate"]
    A --> C["camera_mount + pointgrey_flea3"]
    A --> S["standoffs"]
```

---

## 2. The main file: properties first

`jackal.urdf.xacro` contains **no geometry**. It only defines the robot's dimensions and calls the macros:

```xml
<xacro:property name="PI" value="3.1415926535897931" />
<xacro:property name="footprint_vertical_offset" value="-0.0655" />
<xacro:property name="chassis_length" value="0.420" />
<xacro:property name="chassis_width" value="0.310" />
<xacro:property name="chassis_height" value="0.184" />

<xacro:property name="wheel_radius" value="0.098" />
<xacro:property name="wheel_width" value="0.040" />
<xacro:property name="wheelbase" value="0.262" />
<xacro:property name="track" value="0.37559" />
<xacro:property name="wheel_vertical_offset" value="0.0345" />
<xacro:property name="mount_spacing" value="0.120" />
```

and then places the four wheels with **one macro**, computing each position from the properties:

```xml
<xacro:wheel prefix="front_left" PI="${PI}" wheel_radius="${wheel_radius}" wheel_width="${wheel_width}">
  <origin xyz="${wheelbase/2} ${track/2} ${wheel_vertical_offset}" rpy="0 0 0" />
</xacro:wheel>
<xacro:wheel prefix="rear_right" PI="${PI}" wheel_radius="${wheel_radius}" wheel_width="${wheel_width}">
  <origin xyz="${-wheelbase/2} ${-track/2} ${wheel_vertical_offset}" rpy="0 0 0" />
</xacro:wheel>
```

> 💡 Change `track` once and all four wheels — and later the Gazebo `wheel_separation` — stay consistent. Compare with the P3DX, where `0.158` was repeated by hand.

---

## 3. The wheel macro: block parameters

```xml
<xacro:macro name="wheel" params="prefix PI wheel_radius wheel_width *joint_pose">
  <link name="${prefix}_wheel_link">
    <visual>
      <origin xyz="0 0 0" rpy="${PI/2} 0 0"/>
      <geometry><mesh filename="package://jackal_description/meshes/jackal-wheel.stl"/></geometry>
    </visual>
    <collision>
      <origin xyz="0 0 0" rpy="${PI/2} 0 0"/>
      <geometry><cylinder radius="${wheel_radius}" length="${wheel_width}"/></geometry>
    </collision>
    <inertial> ... </inertial>
  </link>

  <joint name="${prefix}_wheel" type="continuous">
    <parent link="chassis_link"/>
    <child link="${prefix}_wheel_link" />
    <xacro:insert_block name="joint_pose" />
    <axis xyz="0 1 0" />
  </joint>
</xacro:macro>
```

`*joint_pose` is a **block parameter**: whatever XML you write between the macro tags (the `<origin>`) is inserted with `xacro:insert_block`. It is the cleanest way to pass a pose.

Resulting joint names: `front_left_wheel`, `front_right_wheel`, `rear_left_wheel`, `rear_right_wheel` — you will need them for the DiffDrive plugin.

---

## 4. The base: frames for everything

`base.urdf.xacro` creates the chassis and a set of **frames with no geometry** that other components attach to:

```mermaid
flowchart TD
    base_link --> chassis_link
    base_link --> base_footprint
    chassis_link --> imu_link
    chassis_link --> navsat_link
    chassis_link --> mid_mount
    mid_mount --> front_mount
    mid_mount --> rear_mount
    chassis_link --> wheels["4 × *_wheel_link"]
    front_mount --> front_laser_mount --> front_laser
    rear_mount --> rear_laser_mount --> rear_laser
    rear_mount --> rear_bridge["rear_bridge (GPS plate)"] --> rear_navsat
    front_mount --> front_camera_mount --> front_camera_beam --> front_camera --> front_camera_optical
```

| Frame | Purpose |
|-------|---------|
| `base_link` | Robot reference frame (empty link, root of the tree) |
| `chassis_link` | The body: mesh, collision box, real mass (16.5 kg) and full inertia tensor |
| `imu_link`, `navsat_link` | Built‑in IMU and GPS |
| `front_mount`, `mid_mount`, `rear_mount` | **Mounting points** on the top plate, 0.12 m apart |

This is the **mount point pattern**: sensors are never attached to the chassis directly but to a named mount. Moving the LiDAR from the front to the rear means changing one word.

---

## 5. Accessories: sensors as plug‑ins

`accessories.urdf.xacro` decides what is mounted:

```xml
<!-- Primary 2D Lidar -->
<xacro:hokuyo_utm30_mount prefix="front" parent_link="front_mount">
  <origin xyz="0 0 0" rpy="0 0 0" />
</xacro:hokuyo_utm30_mount>

<!-- Secondary 2D Lidar, looking backwards -->
<xacro:hokuyo_utm30_mount prefix="rear" parent_link="rear_mount">
  <origin xyz="0 0 0" rpy="0 0 3.14159" />
</xacro:hokuyo_utm30_mount>
```

The Hokuyo macro shows two more Xacro features:

```xml
<xacro:macro name="hokuyo_utm30_mount" params="prefix parent_link min_angle:=-2.2689 max_angle:=2.2689 *origin">
  <!-- a macro defined INSIDE another macro -->
  <xacro:macro name="hokuyo_utm30" params="frame:=laser">
    <xacro:property name="mass" value="0.370"/>
    ...
      <inertia ixx="${mass/12 * (base*base + height*height)}" .../>
  </xacro:macro>
  ...
```

| Feature | Example | Meaning |
|---------|---------|---------|
| Default parameter | `min_angle:=-2.2689` | Optional argument; used if the caller does not pass it |
| Nested macro / local property | `hokuyo_utm30` inside `hokuyo_utm30_mount` | Helpers that only exist inside the outer macro |
| Inertia from formulas | `${mass/12 * (...)}` | Box inertia computed by Xacro |
| Mesh origin ≠ sensor origin | `<origin xyz="0 0 0.055"/>` in `*_laser_joint` | The mesh starts at the bracket base; the laser frame is at the optical center |

---

## 6. P3DX vs Jackal

| | Pioneer 3‑DX | Jackal |
|---|---|---|
| Drive | Differential, 2 wheels + caster | Skid‑steer, 4 wheels |
| Root frame | `base_link` (on the ground) | `base_link` (empty) → `chassis_link` |
| Sensors | RPLIDAR on top plate | 2 × Hokuyo UTM‑30 (front/rear), IMU, 2 GPS, Flea3 camera |
| LiDAR topic in this course | `/scan` | `/front/scan` (+ `/front/scan/points`) |
| Design | One file per part | Properties + macros + accessories |
| Navigation module | [Nav2](nav_overview) | [EasyNav](easynav_overview) |

> ⚠️ **Frames and navigation:** EasyNav (and many navigation configs) expect a `base_footprint` frame. The original Clearpath description did not have it, so we added it to `base.urdf.xacro`:
>
> ```xml
> <link name="base_footprint"/>
> <joint name="base_footprint_joint" type="fixed">
>   <origin xyz="0 0 0" rpy="0 0 0"/>
>   <parent link="base_link"/>
>   <child link="base_footprint"/>
> </joint>
> ```
>
> Always check that every frame you put in a YAML (`base_frame`, `robot_frame`…) exists in **this** robot's TF tree: `ros2 run tf2_tools view_frames`.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 Outdoor Activity](nav_sat_activity) | [8 · Jackal + EasyNav](jackal_description) | [Jackal in Gazebo](jackal_gazebo) |
