# Dynamic Transform Broadcaster

A **dynamic transform** represents a relationship between two frames that changes over time.  
Unlike static transforms, dynamic transforms must be published continuously, usually at a fixed rate or whenever new sensor data arrives.

Dynamic transforms are essential for representing motion, joint rotation, mobile sensors, and any frame whose pose changes over time.

---

# 1. Explanation

TF2 allows ROS 2 nodes to publish transformations between coordinate frames.  
A **dynamic transform broadcaster** publishes transforms that change over time, typically based on sensor readings or robot motion.

In this tutorial, we use **turtlesim** as a visual example:

- Each turtle publishes its pose (`/turtleX/pose`)
- The dynamic broadcaster converts that pose into a TF2 transform
- TF2 then maintains a time‑varying transform tree

This is the foundation for:

- Robot localization  
- Motion visualization  
- Kinematics  
- Sensor fusion  

---

# 2. What Is a Dynamic Transform?

A dynamic transform defines a **time‑varying spatial relationship**:

```
parent_frame → child_frame
```

Examples:

- `world → turtle1`  
- `odom → base_link`  
- `base_link → camera_pan`  
- `arm_link_1 → arm_link_2`  

These transforms must be updated continuously so TF2 can maintain an accurate history.

---

# 3. Why Use Dynamic Transforms?

Dynamic transforms are required when:

- A robot is moving  
- A joint rotates or translates  
- A sensor changes orientation  
- A frame depends on time  

Dynamic transforms enable:

- Real‑time visualization in RViz2  
- Motion tracking  
- Kinematic chains  
- Sensor alignment  
- Navigation and SLAM  

---

# 4. Creating the Dynamic Broadcaster File

Since the package **was already created in the previous module**, here we only add a new Python file.

Create:

```
learning_tf2_py/learning_tf2_py/turtle_tf2_broadcaster.py
```

(ROS 2 does **not** require making Python files executable.)

---

# 5. Include the Dynamic Broadcaster Code

```py
import math
import numpy as np

import rclpy
from rclpy.node import Node

from geometry_msgs.msg import TransformStamped
from turtlesim.msg import Pose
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


def handle_pose(msg, node, broadcaster, turtlename):
    t = TransformStamped()

    t.header.stamp = node.get_clock().now().to_msg()
    t.header.frame_id = 'world'
    t.child_frame_id = turtlename

    # Translation
    t.transform.translation.x = msg.x
    t.transform.translation.y = msg.y
    t.transform.translation.z = 0.0

    # Rotation (only yaw)
    q = quaternion_from_euler(0.0, 0.0, msg.theta)
    t.transform.rotation.x = q[0]
    t.transform.rotation.y = q[1]
    t.transform.rotation.z = q[2]
    t.transform.rotation.w = q[3]

    broadcaster.sendTransform(t)


def main(args=None):
    rclpy.init(args=args)

    node = Node('turtle_tf2_frame_publisher')

    turtlename = node.declare_parameter(
        'turtlename', 'turtle').get_parameter_value().string_value

    broadcaster = TransformBroadcaster(node)

    node.create_subscription(
        Pose,
        f'/{turtlename}/pose',
        lambda msg: handle_pose(msg, node, broadcaster, turtlename),
        1
    )

    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

---

# 6. Adding the Launch File

Create:

```
learning_tf2_py/launch/dynamic_broadcaster.launch.py
```

```py
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='learning_tf2_py',
            executable='turtle_tf2_broadcaster',
            name='dynamic_broadcaster',
            parameters=[{'turtlename': 'turtle1'}]
        )
    ])
```

---

# 7. Updating setup.py

Since the package already exists, we only **add the new executable and launch file**.

Your `setup.py` should now include:

```py
entry_points={
    'console_scripts': [
        'static_turtle_tf2_broadcaster = learning_tf2_py.static_turtle_tf2_broadcaster:main',
        'turtle_tf2_broadcaster = learning_tf2_py.turtle_tf2_broadcaster:main',
    ],
},
```

And add the launch file:

```py
('share/' + package_name + '/launch', [
    'launch/static_broadcaster.launch.py',
    'launch/dynamic_broadcaster.launch.py',
]),
```

---

# 8. Testing the Dynamic Broadcaster

## 8.1 Build the workspace

```
colcon build
source install/setup.bash
```

---

## 8.2 Run using ros2 run

```
ros2 run learning_tf2_py turtle_tf2_broadcaster --ros-args -p turtlename:=turtle1
```

---

## 8.3 Run using the launch file

```
ros2 launch learning_tf2_py dynamic_broadcaster.launch.py
```

---

## 8.4 Visualize in RViz2

```
rviz2
```

Set:

- **Fixed Frame:** `world`  
- Add **TF** display  

You should now see:

```
world → turtle1
```

moving in real time as the turtle moves.

---

## Navigation

- [Back to Home](Home)  
- [Before: Static Transform Broadcaster](Static-Transform-Broadcaster)  
- [Next: TF2 Listener](TF2-Listener)
