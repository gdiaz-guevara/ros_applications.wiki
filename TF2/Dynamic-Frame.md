🏠 [Home](Home) › [1 · TF2](Introduction-to-TF2) › **Adding a Dynamic Frame**

# Adding a Dynamic Frame (`camera_optical_frame`)

Now we add a frame that **rotates continuously** relative to `camera_link`, like a camera on a spinning gimbal.

```mermaid
flowchart LR
    world -- dynamic --> turtle1 -- static --> camera_link -- "dynamic (rotating)" --> camera_optical_frame
```

This simulates:

- a gimbal or pan‑tilt unit
- a spinning sensor
- any **time‑varying** transform that is not driven by an external topic

---

## 1. Publishing at a fixed rate: use a **timer**

Unlike the turtle broadcaster (which reacts to `/turtle1/pose` messages), this node has no input topic: it must generate a new transform **30 times per second** by itself. In ROS 2 the correct tool is a **timer**:

```python
node.create_timer(1.0 / 30.0, on_timer)   # call on_timer() at 30 Hz
rclpy.spin(node)                          # the timer only fires while the node spins
```

> ⚠️ **Do not use `while rclpy.ok(): … rate.sleep()`** in a single‑threaded rclpy node. `Rate.sleep()` waits for a timer that is only serviced while the node is *spinning*, so the loop publishes **once and freezes forever**. Timers + `spin()` is the idiomatic ROS 2 pattern.

---

## 2. The code

Create `learning_tf2_py/learning_tf2_py/camera_optical_broadcaster.py`:

```python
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

    # A mutable container so the timer callback can update the angle
    state = {'angle': 0.0}

    def on_timer():
        t = TransformStamped()
        t.header.stamp = node.get_clock().now().to_msg()
        t.header.frame_id = 'camera_link'
        t.child_frame_id = 'camera_optical_frame'

        t.transform.translation.x = 0.0
        t.transform.translation.y = 0.0
        t.transform.translation.z = 0.0

        # Rotate around z: +0.05 rad every tick (30 Hz -> 1.5 rad/s)
        q = quaternion_from_euler(0.0, 0.0, state['angle'])
        t.transform.rotation.x = q[0]
        t.transform.rotation.y = q[1]
        t.transform.rotation.z = q[2]
        t.transform.rotation.w = q[3]

        broadcaster.sendTransform(t)
        state['angle'] += 0.05

    # 30 Hz timer: the callback runs every 1/30 s while the node spins
    node.create_timer(1.0 / 30.0, on_timer)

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

Create `learning_tf2_py/launch/camera_optical.launch.py`:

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
        Node(
            package='learning_tf2_py',
            executable='camera_optical_broadcaster',
            name='camera_optical_broadcaster'
        ),
    ])
```

---

## 4. Update `setup.py`

```python
'camera_optical_broadcaster = learning_tf2_py.camera_optical_broadcaster:main',
```

```python
'launch/camera_optical.launch.py',
```

Your final `setup.py` lists should look like this:

```python
data_files=[
    ('share/ament_index/resource_index/packages', ['resource/' + package_name]),
    ('share/' + package_name, ['package.xml']),
    ('share/' + package_name + '/launch', [
        'launch/static_broadcaster.launch.py',
        'launch/dynamic_broadcaster.launch.py',
        'launch/turtle_listener.launch.py',
        'launch/camera_link.launch.py',
        'launch/camera_optical.launch.py',
    ]),
],
...
entry_points={
    'console_scripts': [
        'static_turtle_tf2_broadcaster = learning_tf2_py.static_turtle_tf2_broadcaster:main',
        'turtle_tf2_broadcaster = learning_tf2_py.turtle_tf2_broadcaster:main',
        'turtle_tf2_listener = learning_tf2_py.turtle_tf2_listener:main',
        'camera_link_broadcaster = learning_tf2_py.camera_link_broadcaster:main',
        'camera_optical_broadcaster = learning_tf2_py.camera_optical_broadcaster:main',
    ],
},
```

---

## 5. Run

```bash
cd ~/ras_ws
colcon build --packages-select learning_tf2_py
source install/setup.bash
ros2 launch learning_tf2_py camera_optical.launch.py
```

✅ **Checkpoint**

```bash
ros2 topic hz /tf                                         # ~90 Hz in total (turtle ~60 Hz + optical 30 Hz)
ros2 run tf2_ros tf2_echo camera_link camera_optical_frame   # the rotation keeps changing
ros2 run tf2_tools view_frames                            # generates frames_*.pdf with the full tree
```

The tree generated by `view_frames` should look like this:

![TF tree world → turtle1 → camera_link → camera_optical_frame](images/tf2/tf_tree_camera.png)

In RViz2 (Fixed Frame = `world`, **TF** display) the `camera_optical_frame` axes spin smoothly on top of the turtle.

> 💡 In real cameras the **optical frame** follows a different convention: **z forward, x right, y down**. It is usually a *static* rotation `(-π/2, 0, -π/2)` from `camera_link`. Here we make it spin only to practice dynamic transforms.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Adding a Static Frame](Static-Frame) | [1 · TF2](Introduction-to-TF2) | [TF2 Summary](TF2-Summary) |
