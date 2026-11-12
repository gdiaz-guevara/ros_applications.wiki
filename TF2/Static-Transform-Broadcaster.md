🏠 [Home](Home) › [1 · TF2](Introduction-to-TF2) › **Static Broadcaster**

# Static Transform Broadcaster

A **static transform** describes a relationship between two frames that **never changes** — for example a LiDAR screwed to the robot chassis. It is published **once** on the latched topic `/tf_static`, and every node that starts later still receives it.

**Goal of this page:** create the `learning_tf2_py` package and a node that publishes `world → <any frame>` with a position and orientation given on the command line.

```mermaid
flowchart LR
    world -- "static: (x, y, z, roll, pitch, yaw)" --> mystaticturtle
```

---

## 1. When to use a static transform

- A sensor or component is **rigidly attached** (camera, LiDAR, IMU, GPS antenna)
- The offset is **known beforehand** (CAD, measurement, calibration)
- It does **not depend on time**

Advantages: published once (no CPU cost), always available to late subscribers.

---

## 2. Create the package

```bash
cd ~/ras_ws/src
ros2 pkg create learning_tf2_py --build-type ament_python \
  --dependencies rclpy geometry_msgs tf2_ros turtlesim
mkdir -p learning_tf2_py/launch
```

`--dependencies` writes the required `<depend>` tags in `package.xml` for you. The result:

```text
learning_tf2_py/
├── package.xml
├── setup.py
├── setup.cfg
├── resource/learning_tf2_py
├── launch/                         ← created by mkdir
└── learning_tf2_py/
    └── __init__.py                 ← your Python nodes go in THIS folder
```

> ⚠️ There are **two** folders called `learning_tf2_py`. Python nodes go in the **inner** one (`learning_tf2_py/learning_tf2_py/`), next to `__init__.py`.

---

## 3. The broadcaster code

Create `learning_tf2_py/learning_tf2_py/static_turtle_tf2_broadcaster.py`:

```python
import math
import sys

import numpy as np

import rclpy
from rclpy.node import Node
from rclpy.utilities import remove_ros_args
from geometry_msgs.msg import TransformStamped
from tf2_ros.static_transform_broadcaster import StaticTransformBroadcaster


def quaternion_from_euler(ai, aj, ak):
    """Convert roll (ai), pitch (aj), yaw (ak) in radians to a quaternion [x, y, z, w]."""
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


def publish_static_transform(node, broadcaster, args):
    t = TransformStamped()

    # Header: when, and in which PARENT frame the transform is expressed
    t.header.stamp = node.get_clock().now().to_msg()
    t.header.frame_id = 'world'
    t.child_frame_id = args[1]

    # Translation (meters)
    t.transform.translation.x = float(args[2])
    t.transform.translation.y = float(args[3])
    t.transform.translation.z = float(args[4])

    # Rotation: roll, pitch, yaw (radians) -> quaternion
    q = quaternion_from_euler(
        float(args[5]), float(args[6]), float(args[7])
    )
    t.transform.rotation.x = q[0]
    t.transform.rotation.y = q[1]
    t.transform.rotation.z = q[2]
    t.transform.rotation.w = q[3]

    broadcaster.sendTransform(t)


def main():
    # When the node is started from a launch file, ROS appends extra
    # arguments (--ros-args -r __node:=...). Remove them before counting.
    args = remove_ros_args(sys.argv)

    if len(args) != 8:
        print('Usage: static_turtle_tf2_broadcaster child x y z roll pitch yaw')
        sys.exit(1)

    if args[1] == 'world':
        print('Child frame cannot be "world"')
        sys.exit(2)

    rclpy.init()
    node = Node('static_turtle_tf2_broadcaster')

    # Keep a reference to the broadcaster for the whole life of the node
    broadcaster = StaticTransformBroadcaster(node)
    publish_static_transform(node, broadcaster, args)
    node.get_logger().info(f'Publishing static transform world -> {args[1]}')

    try:
        rclpy.spin(node)          # keep the node alive
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
```

### How it works

| Part | Explanation |
|------|-------------|
| `quaternion_from_euler()` | Converts the human‑friendly roll/pitch/yaw into the quaternion that `TransformStamped` needs. You will reuse this helper in every TF2 node. |
| `TransformStamped` | The message that carries one transform: `header.frame_id` (**parent**), `child_frame_id` (**child**), translation and rotation. |
| `StaticTransformBroadcaster` | Publishes on `/tf_static` with *transient local* durability, so nodes started later still receive it. |
| `remove_ros_args()` | Removes the `--ros-args ...` that `ros2 launch` adds, so the argument count check works both with `ros2 run` and with a launch file. |
| `rclpy.spin(node)` | Keeps the process alive. If the node exits, the transform disappears for new listeners. |

---

## 4. Launch file

Create `learning_tf2_py/launch/static_broadcaster.launch.py`:

```python
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        Node(
            package='learning_tf2_py',
            executable='static_turtle_tf2_broadcaster',
            name='static_broadcaster',
            # child_frame       x    y    z   roll pitch yaw
            arguments=['mystaticturtle', '0', '0', '1', '0', '0', '0'],
        )
    ])
```

> ⚠️ The node **requires 7 arguments**. A launch file without `arguments=[...]` makes the node exit immediately with `process has died ... exit code 1`.

---

## 5. Register the node and the launch file in `setup.py`

Replace `learning_tf2_py/setup.py` with:

```python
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
            # <executable name> = <python module>:<function>
            'static_turtle_tf2_broadcaster = learning_tf2_py.static_turtle_tf2_broadcaster:main',
        ],
    },
)
```

- `data_files` → copies the launch file to `install/` so `ros2 launch` can find it.
- `entry_points` → creates the executable used by `ros2 run`.

> 💡 In the next pages you will **add lines** to these two lists every time you create a node or a launch file.

---

## 6. Build and test

```bash
cd ~/ras_ws
colcon build --packages-select learning_tf2_py
source install/setup.bash
```

### 6.1 With `ros2 run`

```bash
ros2 run learning_tf2_py static_turtle_tf2_broadcaster mystaticturtle 0 0 1 0 0 0
```

Arguments: `child_frame x y z roll pitch yaw` (meters and radians).

### 6.2 With the launch file

```bash
ros2 launch learning_tf2_py static_broadcaster.launch.py
```

### 6.3 Verify

In a **second terminal**:

```bash
ros2 run tf2_ros tf2_echo world mystaticturtle
```

✅ **Checkpoint** — you should see:

```text
- Translation: [0.000, 0.000, 1.000]
- Rotation: in Quaternion [0.000, 0.000, 0.000, 1.000]
```

You can also inspect the raw message: `ros2 topic echo /tf_static`.

### 6.4 Visualize in RViz2

```bash
rviz2
```

Set **Fixed Frame** = `world`, add a **TF** display: `mystaticturtle` appears 1 m above `world`.

> 💡 Try it: run the node with `mystaticturtle 2 3 0 0 0 1.57` — the frame moves to (2, 3) and rotates 90° (1.57 rad) around z.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Introduction to TF2](Introduction-to-TF2) | [1 · TF2](Introduction-to-TF2) | [Dynamic Broadcaster](Dynamic-Transform-Broadcaster) |
