🏠 [Home](Home) › [1 · TF2](Introduction-to-TF2) › **Dynamic Broadcaster**

# Dynamic Transform Broadcaster

A **dynamic transform** changes over time, so it must be **re‑published continuously** (every time new data arrives or at a fixed rate). TF2 stores a short history of these transforms so other nodes can ask *"where was it at time t?"*.

**Goal of this page:** convert the pose of a **turtlesim** turtle into a TF frame `world → turtle1` that moves in real time.

```mermaid
flowchart LR
    T["turtlesim_node"] -- "/turtle1/pose<br/>(turtlesim/Pose)" --> B["turtle_tf2_broadcaster"]
    B -- "/tf<br/>world → turtle1" --> R["RViz2 / any listener"]
```

---

## 1. When to use a dynamic transform

- The robot **moves** (`odom → base_link`)
- A **joint** rotates or slides (wheels, arms, pan‑tilt units)
- A sensor changes orientation (gimbal)

These transforms feed real‑time visualization, kinematics, navigation and SLAM.

---

## 2. The broadcaster code

The package already exists (previous page). Create `learning_tf2_py/learning_tf2_py/turtle_tf2_broadcaster.py`:

```python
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
    """Called every time turtlesim publishes a new pose."""
    t = TransformStamped()

    t.header.stamp = node.get_clock().now().to_msg()
    t.header.frame_id = 'world'          # parent
    t.child_frame_id = turtlename        # child

    # Turtlesim lives in 2D: copy x, y and use z = 0
    t.transform.translation.x = msg.x
    t.transform.translation.y = msg.y
    t.transform.translation.z = 0.0

    # Only rotation around z (yaw = theta)
    q = quaternion_from_euler(0.0, 0.0, msg.theta)
    t.transform.rotation.x = q[0]
    t.transform.rotation.y = q[1]
    t.transform.rotation.z = q[2]
    t.transform.rotation.w = q[3]

    broadcaster.sendTransform(t)


def main(args=None):
    rclpy.init(args=args)
    node = Node('turtle_tf2_frame_publisher')

    # Parameter: which turtle to follow (default: "turtle")
    turtlename = node.declare_parameter(
        'turtlename', 'turtle').get_parameter_value().string_value

    broadcaster = TransformBroadcaster(node)

    node.create_subscription(
        Pose,
        f'/{turtlename}/pose',
        lambda msg: handle_pose(msg, node, broadcaster, turtlename),
        1
    )

    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
```

### How it works

1. The node reads the parameter **`turtlename`** (e.g., `turtle1`).
2. It subscribes to `/<turtlename>/pose`; turtlesim publishes it ~60 times per second.
3. Every pose message is converted to a `TransformStamped` and sent with a **`TransformBroadcaster`** (topic `/tf`).

> 💡 Compare with the static broadcaster: same message, different broadcaster class, and it is called **every time new data arrives** instead of only once.

---

## 3. Launch file

Create `learning_tf2_py/launch/dynamic_broadcaster.launch.py`. It starts **turtlesim** and the broadcaster together:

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
            name='dynamic_broadcaster',
            parameters=[{'turtlename': 'turtle1'}]
        ),
    ])
```

---

## 4. Update `setup.py`

Add the new executable to `entry_points`:

```python
entry_points={
    'console_scripts': [
        'static_turtle_tf2_broadcaster = learning_tf2_py.static_turtle_tf2_broadcaster:main',
        'turtle_tf2_broadcaster = learning_tf2_py.turtle_tf2_broadcaster:main',
    ],
},
```

…and the new launch file to `data_files`:

```python
('share/' + package_name + '/launch', [
    'launch/static_broadcaster.launch.py',
    'launch/dynamic_broadcaster.launch.py',
]),
```

---

## 5. Build and test

```bash
cd ~/ras_ws
colcon build --packages-select learning_tf2_py
source install/setup.bash
```

**Terminal 1 — turtlesim + broadcaster**

```bash
ros2 launch learning_tf2_py dynamic_broadcaster.launch.py
```

*(Equivalent without launch file: `ros2 run turtlesim turtlesim_node` in one terminal and `ros2 run learning_tf2_py turtle_tf2_broadcaster --ros-args -p turtlename:=turtle1` in another.)*

**Terminal 2 — drive the turtle with the arrow keys**

```bash
ros2 run turtlesim turtle_teleop_key
```

> ⚠️ The teleop terminal must have the **keyboard focus** for the arrows to work.

**Terminal 3 — watch the transform change**

```bash
ros2 run tf2_ros tf2_echo world turtle1
```

✅ **Checkpoint** — the translation changes while you drive the turtle. In RViz2 (**Fixed Frame** = `world`, add **TF**) the `turtle1` frame moves with the turtle.

> 💡 Turtlesim's window goes from (0, 0) to (11, 11). The turtle starts at (5.54, 5.54), so in RViz the frame appears ~5.5 m away from `world`: zoom out if you don't see it.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Static Broadcaster](Static-Transform-Broadcaster) | [1 · TF2](Introduction-to-TF2) | [TF2 Listener](TF2-Listener) |
