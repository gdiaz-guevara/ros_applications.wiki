🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **P3DX: Robot Base**

# Pioneer 3‑DX: Materials and Robot Base

From now on we build a real robot: the **Adept MobileRobots Pioneer 3‑DX (P3DX)**, a classic differential‑drive research platform. We split it into small Xacro files, one per component:

```text
rasbot_description/urdf/
├── p3dx_materials.urdf.xacro   ← colors          (this page)
├── p3dx_base.urdf.xacro        ← chassis + top   (this page)
├── p3dx_wheels.urdf.xacro      ← drive wheels    (Adding Wheels)
├── p3dx_caster.urdf.xacro      ← rear caster     (Adding Casters)
├── p3dx_sonars.urdf.xacro      ← sonar rings     (Adding Sensors)
└── p3dx.urdf.xacro             ← main file that assembles everything
```

```mermaid
flowchart TD
    M["p3dx.urdf.xacro"] --> A["p3dx_materials"]
    M --> B["p3dx_base"]
    M --> C["p3dx_wheels"]
    M --> D["p3dx_caster"]
    M --> E["p3dx_sonars"]
```

---

# 0. Get the meshes

The P3DX parts are real CAD meshes (STL). Copy them from the course repository (see [Environment Setup § 4](Environment-Setup)):

```bash
mkdir -p ~/ras_ws/src/rasbot_description/meshes/p3dx
cp ~/ros_applications/rasbot_description/meshes/p3dx/* \
   ~/ras_ws/src/rasbot_description/meshes/p3dx/
ls ~/ras_ws/src/rasbot_description/meshes/p3dx
# chassis.stl top.stl left_wheel.stl right_wheel.stl left_hubcap.stl right_hubcap.stl
# caster_swivel.stl caster_wheel.stl caster_hubcap.stl front_sonar.stl back_sonar.stl rplidar.dae ...
```

---

# 1. The material library

Create `rasbot_description/urdf/p3dx_materials.urdf.xacro`. It defines all P3DX colors inside a macro:

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:macro name="p3dx_materials" params="">

    <material name="ChassisRed">
      <color rgba="0.851 0.000 0.000 1.0"/>
    </material>

    <material name="TopBlack">
      <color rgba="0.038 0.038 0.038 1.0"/>
    </material>

    <material name="WheelBlack">
      <color rgba="0.117 0.117 0.117 1.0"/>
    </material>

    <material name="CasterGrey">
      <color rgba="0.500 0.500 0.500 1.0"/>
    </material>

    <material name="HubcapYellow">
      <color rgba="1.000 0.811 0.151 1.0"/>
    </material>

    <material name="SonarYellow">
      <color rgba="0.715 0.583 0.210 1.0"/>
    </material>

  </xacro:macro>

</robot>
```

> 💡 A file that only contains macros does nothing by itself: the materials exist only after someone **calls** `<xacro:p3dx_materials/>`.

---

# 2. The base (chassis + top plate)

Create `rasbot_description/urdf/p3dx_base.urdf.xacro`:

```xml
<?xml version="1.0"?>
<robot name="p3dx_base" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <!-- Load the colors and instantiate them once -->
  <xacro:include filename="$(find rasbot_description)/urdf/p3dx_materials.urdf.xacro"/>
  <xacro:p3dx_materials/>

  <!-- ========================================================= -->
  <!-- MACRO: ONLY THE BASE OF THE PIONEER 3-DX                  -->
  <!-- ========================================================= -->
  <xacro:macro name="p3dx_base" params="name">

    <!-- ========================= -->
    <!-- BASE LINK (CHASSIS)       -->
    <!-- ========================= -->
    <!-- base_link is on the ground, below the center of the wheels -->
    <link name="base_link">
      <inertial>
        <mass value="3.5"/>
        <origin xyz="0 0 0.148"/>
        <!-- box 0.43 x 0.28 x 0.17 m, 3.5 kg -->
        <inertia ixx="0.0313" ixy="0" ixz="0"
                 iyy="0.0624" iyz="0"
                 izz="0.0768"/>
      </inertial>

      <visual>
        <origin xyz="-0.045 0 0.148" rpy="0 0 0"/>
        <geometry>
          <mesh filename="package://rasbot_description/meshes/p3dx/chassis.stl"/>
        </geometry>
        <material name="ChassisRed"/>
      </visual>

      <collision>
        <origin xyz="-0.045 0 0.148" rpy="0 0 0"/>
        <geometry>
          <box size="0.43 0.28 0.17"/>
        </geometry>
      </collision>
    </link>

    <!-- ========================= -->
    <!-- TOP PLATE                 -->
    <!-- ========================= -->
    <link name="top_plate">
      <inertial>
        <mass value="0.01"/>
        <origin xyz="0 0 0"/>
        <inertia ixx="1e-5" ixy="0" ixz="0"
                 iyy="1e-5" iyz="0"
                 izz="1e-5"/>
      </inertial>

      <visual>
        <origin xyz="0 0 0"/>
        <geometry>
          <mesh filename="package://rasbot_description/meshes/p3dx/top.stl"/>
        </geometry>
        <material name="TopBlack"/>
      </visual>
    </link>

    <joint name="base_top_joint" type="fixed">
      <origin xyz="-0.045 0 0.234" rpy="0 0 0"/>
      <parent link="base_link"/>
      <child link="top_plate"/>
    </joint>

  </xacro:macro>

</robot>
```

### Understanding the numbers

| Value | Meaning |
|-------|---------|
| `base_link` at z = 0 | The frame is on the **floor**. Everything else is placed above it. |
| Chassis visual at `(-0.045, 0, 0.148)` | The mesh is centered on its own origin, so we lift it 14.8 cm and shift it 4.5 cm back. |
| Collision `box 0.43 × 0.28 × 0.17` | A simple box with the same size as the chassis mesh (measured from the STL). |
| `top_plate` at z = 0.234 | Top of the chassis. Sensors will be mounted on this link. |
| Inertia | Box formula of [Inertial Models](Inertial-Models) with m = 3.5 kg. Tiny parts get tiny inertias. |

---

# 3. Assemble the robot (base only)

Create the main file `rasbot_description/urdf/p3dx.urdf.xacro`:

```xml
<?xml version="1.0"?>
<robot name="p3dx" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:include filename="$(find rasbot_description)/urdf/p3dx_materials.urdf.xacro"/>
  <xacro:include filename="$(find rasbot_description)/urdf/p3dx_base.urdf.xacro"/>

  <xacro:p3dx_base name="p3dx"/>

</robot>
```

---

# 4. Launch the robot

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select rasbot_description
source install/setup.bash
ros2 launch rasbot_description display.launch.py model:=urdf/p3dx.urdf.xacro
```

✅ **Checkpoint** — a red chassis with the black top plate on it. Because `p3dx.urdf.xacro` is the default model, from now on `ros2 launch rasbot_description display.launch.py` alone also works.

> ⚠️ **The robot is invisible / "Could not load resource"** → the meshes are missing in `meshes/p3dx/` or you did not rebuild after copying them.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Xacro](Xacro) | [2 · URDF & Xacro](Introduction_to_URDF) | [Joint Types](Joint-Types-Movement) |
