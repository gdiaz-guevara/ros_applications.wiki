# Adding a Static Frame (camera_link)

In this tutorial, we add a **static frame** called `camera_link` to Turtle1.  
This simulates a camera rigidly mounted on the robot.

The resulting TF tree:

```
world → turtle1 → camera_link
```

---

# 1. Definition

A **static frame** is a coordinate frame that never changes relative to its parent.  
It is published once, and TF2 keeps it available permanently.

In this example:

- `turtle1` moves  
- `camera_link` stays fixed relative to `turtle1`  

---

# 2. Why Is This Important?

Static frames are essential for:

- Mounting sensors (camera, LiDAR, IMU)  
- Robot description (URDF)  
- Calibration offsets  
- Visualization in RViz2  

This tutorial teaches how to extend the TF tree with a realistic robot frame.

---

# 3. Creating the Static Frame File

Add the file:

```
learning_tf2_py/learning_tf2_py/camera_link_broadcaster.py
```

---

# 4. Static Frame Code (No OOP)

```py
import math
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


def main(args=None):
    rclpy.init(args=args)
    node = Node('camera_link_broadcaster')

    broadcaster = StaticTransformBroadcaster(node)

    t = TransformStamped()
    t.header.stamp = node.get_clock().now().to_msg()
    t.header.frame_id = 'turtle1'
    t.child_frame_id = 'camera_link'

    # Camera is mounted 0.3 units in front of the robot
    t.transform.translation.x = 0.3
    t.transform.translation.y = 0.0
    t.transform.translation.z = 0.0

    q = quaternion_from_euler(0.0, 0.0, 0.0)
    t.transform.rotation.x = q[0]
    t.transform.rotation.y = q[1]
    t.transform.rotation.z = q[2]
    t.transform.rotation.w = q[3]

    broadcaster.sendTransform(t)

    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

---

# 5. Launch File

Create:

```
learning_tf2_py/launch/camera_link.launch.py
```

```py
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        Node(
            package='turtlesim',
            executable='turtlesim_node',
            name='sim'
        ),
        Node(
            package='learning_tf2_py',
            executable='turtle_tf2_broadcaster',
            name='turtle1_broadcaster',
            parameters=[{'turtlename': 'turtle1'}]
        ),
        Node(
            package='learning_tf2_py',
            executable='camera_link_broadcaster',
            name='camera_link_broadcaster'
        ),
    ])
```

---

# 6. Updating setup.py

Add:

```py
'camera_link_broadcaster = learning_tf2_py.camera_link_broadcaster:main',
```

And include the launch file:

```py
'launch/camera_link.launch.py',
```

---

# 7. Running the Static Frame

```
colcon build
source install/setup.bash
ros2 launch learning_tf2_py camera_link.launch.py
```

Open RViz2:

```
rviz2
```

Enable **TF** display.

You will see:

```
world → turtle1 → camera_link
```

## Navigation

- [Back to Home](Home)  
- [Before: TF2 Listener](TF2-Listener)
- [Next: Dynamic Frame](Dynamic-Frame)