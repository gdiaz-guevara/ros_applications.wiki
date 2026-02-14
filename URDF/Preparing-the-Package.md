# Preparing the Package

Before we start learning URDF concepts, we need a clean ROS 2 package where all our robot description files will live.  
This section prepares the environment so that every example in this module can be tested immediately in RViz2.

---

# 1. Creating the Package

Inside your workspace:

```bash
ros2 pkg create rasbot_description --build-type ament_python
```

Create the folders we will use throughout the module:

```bash
mkdir -p rasbot_description/urdf
mkdir -p rasbot_description/launch
mkdir -p rasbot_description/rviz
mkdir -p rasbot_description/meshes
```

Your package should now look like this:

```text
rasbot_description/
├── package.xml
├── setup.py
├── resource/
├── rasbot_description/
├── urdf/
├── launch/
├── meshes/
└── rviz/
```

---

# 2. Installing urdf_launch

We will use the `urdf_launch` package to visualize our URDF and xacro files in RViz2.

Install it with:

```
sudo apt install ros-${ROS_DISTRO}-urdf-launch
```

This package provides a convenient launch file that:

- loads your URDF/xacro  
- starts robot_state_publisher  
- starts joint_state_publisher or its GUI  
- opens RViz2 with a default configuration  

---

# 3. Creating the Base Launch File

Create the file:

```bash
rasbot_description/launch/display.launch.py
```

Paste the following content:

```python
from ament_index_python.packages import get_package_share_directory

from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, IncludeLaunchDescription
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.substitutions import FindPackageShare

ARGUMENTS = [
    DeclareLaunchArgument(
        name='gui',
        default_value='true',
        choices=['true', 'false'],
        description='Flag to enable joint_state_publisher_gui'
    ),
    DeclareLaunchArgument(
        name='model',
        default_value=PathJoinSubstitution([
            get_package_share_directory('rasbot_description'),
            'urdf',
            'rasbot.urdf.xacro'
        ]),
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

---

# 4. Updating setup.py

Replace your `setup.py` with this complete version:

```python
from setuptools import find_packages, setup
import os

package_name = 'rasbot_description'

def package_files(directory_list):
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

data_files.extend(package_files(['launch', 'urdf', 'meshes']))

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=data_files,
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='gabriel',
    maintainer_email='gabrieldiaz@hotmail.com',
    description='Robot description package for URDF and xacro examples.',
    license='Apache License 2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
        ],
    },
)
```

This setup file:

- Installs all launch files  
- Installs all URDF and xacro files  
- Installs all meshes  
- Works recursively  
- Matches ROS 2 best practices  

---

# 5. Testing the Setup

Even without a URDF file, you can test that the launch system works:

```
ros2 launch rasbot_description display.launch.py
```

You should see RViz2 open with an empty scene.  
This confirms that your package is ready for the rest of the module.

---

# Navigation

- [Back to Home](Home)  
- [Before: Introduction to URDF](Introduction-to-URDF)  
- [Next: Core Concepts](Core-Concepts)
