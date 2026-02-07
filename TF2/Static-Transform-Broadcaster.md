# Static Transform Broadcaster

A **static transform** represents a fixed relationship between two coordinate frames.  
Unlike dynamic transforms, static transforms never change over time and only need to be published once.

Static transforms are essential for describing rigid relationships in a robot, such as sensors mounted on a frame, fixed links, or world-to-map alignment.

---

# 1. Explanation

TF2 allows ROS 2 nodes to publish transformations between frames.  
A **static transform broadcaster** publishes a transform that does not change over time.  
Because the transform is constant, TF2 stores it permanently and does not require continuous updates.

This makes static transforms ideal for:

- Robot description  
- Sensor mounting  
- Fixed coordinate frames  
- Calibration offsets  

---

# 2. What Is a Static Transform?

A static transform defines a **permanent spatial relationship** between two frames:

```
parent_frame → child_frame
```

Examples:

- `world → camera_link`  
- `base_link → imu`  
- `map → world`  

A static transform includes:

- Translation (x, y, z)  
- Rotation (roll, pitch, yaw → quaternion)  

Once published, TF2 keeps the transform available for all nodes.

---

# 3. Why Use Static Transforms?

Static transforms are used when:

- A sensor or component is rigidly attached  
- The transform is known beforehand  
- The transform does not depend on time  

Advantages:

- Published once → no CPU usage  
- Latched → always available  
- Perfect for robot URDF, sensors, and calibration  

---

# 4. Creating the Package

Inside your workspace (`ras_ws/src`):

```
ros2 pkg create learning_tf2_py --build-type ament_python
```

This creates:

```
learning_tf2_py/
├── package.xml
├── setup.py
├── resource/
│   └── learning_tf2_py
└── learning_tf2_py/
    └── __init__.py
```

---

# 5. Creating the Static Broadcaster File

Create the file:

```
learning_tf2_py/learning_tf2_py/static_turtle_tf2_broadcaster.py
```

Make it executable:

```
chmod +x learning_tf2_py/learning_tf2_py/static_turtle_tf2_broadcaster.py
```

---

# 6. Include the Static Broadcaster Code

```py
import math
import sys
import numpy as np

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import TransformStamped
from tf2_ros.static_transform_broadcaster import StaticTransformBroadcaster


def quaternion_from_euler(ai, aj, ak):
    ai /= 2.0
    aj /= 2.0
    ak /= 2.0

    ci = math.cos(ai)
    si = math.sin(ai)
    cj = math.cos(aj)
    sj = math.sin(aj)
    ck = math.cos(ak)
    sk = math.sin(ak)

    cc = ci * ck
    cs = ci * sk
    sc = si * ck
    ss = si * sk

    q = np.empty((4,))
    q[0] = cj * sc - sj * cs
    q[1] = cj * ss + sj * cc
    q[2] = cj * cs - sj * sc
    q[3] = cj * cc + sj * ss

    return q


def publish_static_transform(node, args):
    t = TransformStamped()

    t.header.stamp = node.get_clock().now().to_msg()
    t.header.frame_id = 'world'
    t.child_frame_id = args[1]

    t.transform.translation.x = float(args[2])
    t.transform.translation.y = float(args[3])
    t.transform.translation.z = float(args[4])

    q = quaternion_from_euler(
        float(args[5]), float(args[6]), float(args[7])
    )

    t.transform.rotation.x = q[0]
    t.transform.rotation.y = q[1]
    t.transform.rotation.z = q[2]
    t.transform.rotation.w = q[3]

    broadcaster = StaticTransformBroadcaster(node)
    broadcaster.sendTransform(t)


def main():
    if len(sys.argv) != 8:
        print("Usage: static_turtle_tf2_broadcaster child x y z roll pitch yaw")
        sys.exit(1)

    if sys.argv[1] == 'world':
        print('Child frame cannot be "world"')
        sys.exit(2)

    rclpy.init()
    node = Node('static_turtle_tf2_broadcaster')

    publish_static_transform(node, sys.argv)

    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

---

# 7. Adding the Launch File (Optional)

Static transforms are often launched manually, but you may include a launch file.

Create:

```
learning_tf2_py/launch/static_broadcaster.launch.py
```

```py
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='learning_tf2_py',
            executable='static_turtle_tf2_broadcaster',
            name='static_broadcaster'
        )
    ])
```

---

# 8. Updating setup.py

Replace your `setup.py` with this complete version:

```py
from setuptools import setup

package_name = 'learning_tf2_py'

setup(
    name=package_name,
    version='0.0.0',
    packages=[package_name],
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        ('share/' + package_name + '/launch', [
            'launch/static_broadcaster.launch.py',
        ]),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='YOUR_NAME',
    maintainer_email='YOUR_EMAIL',
    description='TF2 tutorials implemented in Python without OOP.',
    license='Apache License 2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'static_turtle_tf2_broadcaster = learning_tf2_py.static_turtle_tf2_broadcaster:main',
        ],
    },
)
```

This:

- Registers the launch file  
- Registers the Python executable  
- Makes the node runnable with `ros2 run`  

---

# 9. Testing the Static Broadcaster

## 9.1 Build the workspace

```
colcon build
source install/setup.bash
```

---

## 9.2 Run using ros2 run

```
ros2 run learning_tf2_py static_turtle_tf2_broadcaster \
  turtle1 2 3 0 0 0 1.57
```

Meaning:

```
child_frame x y z roll pitch yaw
```

---

## 9.3 Run using the launch file

```
ros2 launch learning_tf2_py static_broadcaster.launch.py
```

---

## 9.4 Visualize in RViz2

```
rviz2
```

Set:

- **Fixed Frame:** `world`  
- Add **TF** display  

You should now see your static frame appear under `world`.

---

# Navigation

- [Back to Home](Home)  
- [Before: Introduction](Introduction-to-TF2)  
- [Next: Dynamic Transform Broadcaster](Dynamic-Transform-Broadcaster)
