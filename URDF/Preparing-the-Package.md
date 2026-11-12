🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **Preparing the Package**

# Preparing the Package

Before learning URDF we need a package where all robot description files will live, plus a launch file that can display **any** URDF/Xacro file in RViz2 with a single command.

---

# 1. Create the package

```bash
cd ~/ras_ws/src
ros2 pkg create rasbot_description --build-type ament_python
cd rasbot_description
mkdir -p urdf launch meshes rviz
```

Your package now looks like this:

```text
rasbot_description/
├── package.xml
├── setup.py
├── setup.cfg
├── resource/rasbot_description
├── rasbot_description/__init__.py
├── urdf/        ← URDF and Xacro files
├── launch/      ← launch files
├── meshes/      ← STL / DAE models (added later)
└── rviz/        ← RViz configurations (optional)
```

---

# 2. Install `urdf_launch`

`urdf_launch` provides a ready‑made launch file that:

- runs **xacro** on your file and loads it into `robot_state_publisher`
- starts **joint_state_publisher** (or its **GUI** with sliders for every movable joint)
- opens **RViz2** with a RobotModel + TF configuration

```bash
sudo apt install ros-jazzy-urdf-launch ros-jazzy-joint-state-publisher-gui
```

How the pieces fit together:

```mermaid
flowchart LR
    X["your .urdf / .xacro"] -->|xacro| RSP["robot_state_publisher"]
    JSP["joint_state_publisher_gui<br/>(sliders)"] -- "/joint_states" --> RSP
    RSP -- "/robot_description" --> RV["RViz2<br/>RobotModel"]
    RSP -- "/tf, /tf_static" --> RV
```

`robot_state_publisher` is the node that turns your URDF into **TF**: fixed joints go to `/tf_static`, movable joints are published on `/tf` using the angles received on `/joint_states`. (Exactly what you did by hand in the TF2 module!)

---

# 3. The display launch file

Create `rasbot_description/launch/display.launch.py`:

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, IncludeLaunchDescription
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.substitutions import FindPackageShare

ARGUMENTS = [
    DeclareLaunchArgument(
        name='gui',
        default_value='true',
        choices=['true', 'false'],
        description='Use joint_state_publisher_gui (sliders) to move the joints'
    ),
    DeclareLaunchArgument(
        name='model',
        default_value='urdf/p3dx.urdf.xacro',
        description='Path to the URDF/Xacro file, RELATIVE to the package'
    ),
]


def generate_launch_description():
    ld = LaunchDescription(ARGUMENTS)

    ld.add_action(
        IncludeLaunchDescription(
            PathJoinSubstitution([
                FindPackageShare('urdf_launch'),
                'launch',
                'display.launch.py'
            ]),
            launch_arguments={
                'urdf_package': 'rasbot_description',
                'urdf_package_path': LaunchConfiguration('model'),
                'jsp_gui': LaunchConfiguration('gui')
            }.items()
        )
    )

    return ld
```

The `model` argument is a path **relative to the installed package**, so you will always call it like this:

```bash
ros2 launch rasbot_description display.launch.py model:=urdf/<file>
```

> 💡 The default (`urdf/p3dx.urdf.xacro`) is the robot you will build at the end of the module. Until then, always pass `model:=…`.

---

# 4. `setup.py` — install every file automatically

Replace `rasbot_description/setup.py` with:

```python
from setuptools import find_packages, setup
import os

package_name = 'rasbot_description'


def package_files(directory_list):
    """Install every file inside the given folders, keeping sub-folders."""
    paths = []
    for directory in directory_list:
        for path, _, filenames in os.walk(directory):
            for filename in filenames:
                file_path = os.path.join(path, filename)
                install_path = os.path.join('share', package_name, path)
                paths.append((install_path, [file_path]))
    return paths


data_files = [
    ('share/ament_index/resource_index/packages', ['resource/' + package_name]),
    ('share/' + package_name, ['package.xml']),
]

data_files.extend(package_files(['launch', 'urdf', 'meshes', 'rviz']))

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=data_files,
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='YOUR_NAME',
    maintainer_email='YOUR_EMAIL',
    description='Robot description package for URDF and xacro examples.',
    license='Apache License 2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
        ],
    },
)
```

This installs **every** file in `launch/`, `urdf/`, `meshes/` and `rviz/` (recursively). You never need to edit `setup.py` again when you add a URDF or a mesh — but you **do** need to rebuild.

> ⚠️ Files are copied to `install/` at build time. **After editing or adding a URDF, run `colcon build` again** (or build once with `--symlink-install` so `install/` points to your source files).

---

# 5. Declare the dependencies in `package.xml`

Add these lines before `<export>`:

```xml
<exec_depend>urdf_launch</exec_depend>
<exec_depend>xacro</exec_depend>
<exec_depend>robot_state_publisher</exec_depend>
<exec_depend>joint_state_publisher_gui</exec_depend>
<exec_depend>rviz2</exec_depend>
```

---

# 6. First test

Create a tiny robot `rasbot_description/urdf/first_robot.urdf`:

```xml
<?xml version="1.0"?>
<robot name="first_robot">
  <link name="base_link">
    <visual>
      <geometry>
        <sphere radius="0.2"/>
      </geometry>
    </visual>
  </link>
</robot>
```

Build and launch:

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select rasbot_description
source install/setup.bash
ros2 launch rasbot_description display.launch.py model:=urdf/first_robot.urdf
```

✅ **Checkpoint** — RViz2 opens and shows a sphere at the origin. The *Joint State Publisher* window is empty because this robot has no movable joints.

> ⚠️ `file not found` → check the path is relative (`urdf/first_robot.urdf`, not `/home/...`) and that you rebuilt after creating the file.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Introduction to URDF](Introduction_to_URDF) | [2 · URDF & Xacro](Introduction_to_URDF) | [Core Concepts](Core-Concepts) |
