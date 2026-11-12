🏠 [Home](Home) › [1 · TF2](Introduction-to-TF2) › **Adding a Static Frame**

# Adding a Static Frame (`camera_link`)

Real robots carry sensors, and every sensor has its own frame. Here we simulate a **camera rigidly mounted 0.3 m in front of `turtle1`**: when the turtle moves, the camera moves with it, but the offset between them never changes.

```mermaid
flowchart LR
    world -- "dynamic (turtle pose)" --> turtle1 -- "static (0.3, 0, 0)" --> camera_link
```

---

## 1. Key idea

A static transform is expressed **relative to its parent**. Because the parent (`turtle1`) moves, `camera_link` also moves *in the world* — but the transform `turtle1 → camera_link` itself is constant, so a **static** broadcaster is the right tool.

This is exactly how sensors are described in a robot (and what URDF does automatically with *fixed joints*, as you will see in the next module).

---

## 2. The code

Create `learning_tf2_py/learning_tf2_py/camera_link_broadcaster.py`:

```python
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
    t.header.frame_id = 'turtle1'        # parent: the (moving) turtle
    t.child_frame_id = 'camera_link'     # child: the camera

    # Camera is mounted 0.3 units in front of the turtle
    t.transform.translation.x = 0.3
    t.transform.translation.y = 0.0
    t.transform.translation.z = 0.0

    q = quaternion_from_euler(0.0, 0.0, 0.0)
    t.transform.rotation.x = q[0]
    t.transform.rotation.y = q[1]
    t.transform.rotation.z = q[2]
    t.transform.rotation.w = q[3]

    broadcaster.sendTransform(t)

    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
```

---

## 3. Launch file

Create `learning_tf2_py/launch/camera_link.launch.py`:

```python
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

## 4. Update `setup.py`

```python
'camera_link_broadcaster = learning_tf2_py.camera_link_broadcaster:main',
```

```python
'launch/camera_link.launch.py',
```

---

## 5. Run

```bash
cd ~/ras_ws
colcon build --packages-select learning_tf2_py
source install/setup.bash
ros2 launch learning_tf2_py camera_link.launch.py
```

In another terminal, drive the turtle (`ros2 run turtlesim turtle_teleop_key`) and open `rviz2` (Fixed Frame = `world`, add **TF**, enable *Show Names*).

✅ **Checkpoint**

```bash
ros2 run tf2_ros tf2_echo turtle1 camera_link   # always [0.3, 0, 0] — never changes
ros2 run tf2_ros tf2_echo world camera_link     # changes as the turtle moves
```

That is the key lesson: **a static transform can still move in the world** if its parent moves.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [TF2 Listener](TF2-Listener) | [1 · TF2](Introduction-to-TF2) | [Adding a Dynamic Frame](Dynamic-Frame) |
