# Adding a Dynamic Frame (camera_optical_frame)

In this tutorial, we add a **dynamic frame** called `camera_optical_frame` that rotates relative to `camera_link`.

This simulates:

- A gimbal  
- A rotating sensor  
- A camera optical frame (standard in ROS)  

The resulting TF tree:

```
world → turtle1 → camera_link → camera_optical_frame
```

---

# 1. Definition

A **dynamic frame** is a frame whose pose changes over time relative to its parent.

In this example:

- `camera_link` is static  
- `camera_optical_frame` rotates continuously  

---

# 2. Why Is This Important?

Dynamic frames are used for:

- Moving sensors  
- Gimbals  
- Optical frames  
- Debugging TF2 motion  
- Understanding time‑varying transforms  

---

# 3. Creating the Dynamic Frame File

Add:

```
learning_tf2_py/learning_tf2_py/camera_optical_broadcaster.py
```

---

# 4. Dynamic Frame Code (No OOP)

```py
import math
import numpy as np

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import TransformStamped
from tf2_ros import TransformBroadcaster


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
    node = Node('camera_optical_broadcaster')

    broadcaster = TransformBroadcaster(node)
    rate = node.create_rate(30)

    angle = 0.0

    while rclpy.ok():
        t = TransformStamped()
        t.header.stamp = node.get_clock().now().to_msg()
        t.header.frame_id = 'camera_link'
        t.child_frame_id = 'camera_optical_frame'

        t.transform.translation.x = 0.0
        t.transform.translation.y = 0.0
        t.transform.translation.z = 0.0

        q = quaternion_from_euler(0.0, 0.0, angle)
        t.transform.rotation.x = q[0]
        t.transform.rotation.y = q[1]
        t.transform.rotation.z = q[2]
        t.transform.rotation.w = q[3]

        broadcaster.sendTransform(t)

        angle += 0.05
        rate.sleep()

    node.destroy_node()
    rclpy.shutdown()
```

---

# 5. Launch File

Create:

```
learning_tf2_py/launch/camera_optical.launch.py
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
        Node(
            package='learning_tf2_py',
            executable='camera_optical_broadcaster',
            name='camera_optical_broadcaster'
        ),
    ])
```

---

# 6. Updating setup.py

Add:

```py
'camera_optical_broadcaster = learning_tf2_py.camera_optical_broadcaster:main',
```

And include the launch file:

```py
'launch/camera_optical.launch.py',
```

---

# 7. Running the Dynamic Frame

```
colcon build
source install/setup.bash
ros2 launch learning_tf2_py camera_optical.launch.py
```

Open RViz2:

```
rviz2
```

Enable **TF** display.

You will see:

```
world → turtle1 → camera_link → camera_optical_frame
```

with `camera_optical_frame` rotating smoothly.

## Navigation

- [Back to Home](Home)  
- [Before: Static Frame](Static-Frame)
- [Next: TF2 Summary](TF2-Summary)