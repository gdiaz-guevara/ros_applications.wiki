🏠 [Home](Home) › [1 · TF2](Introduction-to-TF2) › **TF2 Listener**

# TF2 Listener — a turtle that chases another turtle

Broadcasters **publish** transforms; listeners **consume** them. In this page you will write a node that asks TF2 *"where is `turtle1` as seen from `turtle2`?"* and uses the answer to drive `turtle2` toward `turtle1`.

```mermaid
flowchart LR
    S["turtlesim"] -- "/turtle1/pose" --> B1["broadcaster1"]
    S -- "/turtle2/pose" --> B2["broadcaster2"]
    B1 -- "/tf: world→turtle1" --> L["turtle_tf2_listener"]
    B2 -- "/tf: world→turtle2" --> L
    L -- "/turtle2/cmd_vel" --> S
    L -. "service /spawn" .-> S
```

---

## 1. Buffer and TransformListener

```python
tf_buffer = Buffer()                   # stores ~10 s of transform history
TransformListener(tf_buffer, node)     # subscribes to /tf and /tf_static and fills the buffer
```

Then, anywhere in your code:

```python
t = tf_buffer.lookup_transform(target_frame, source_frame, rclpy.time.Time())
```

returns the pose of **`source_frame` expressed in `target_frame`**. `rclpy.time.Time()` (time = 0) means *"the latest available transform"*.

> ⚠️ `lookup_transform` raises a `TransformException` if a frame does not exist (yet). Always wrap it in `try / except` — at start‑up the transforms take a moment to arrive.

---

## 2. The math behind the chase

We call:

```python
t = tf_buffer.lookup_transform('turtle2', 'turtle1', rclpy.time.Time())
```

The translation `(x, y)` in `t` is **the position of turtle1 seen from turtle2's own frame** (x = forward of turtle2, y = to its left). This is what makes the control so simple:

```text
            y (left of turtle2)
            ▲
            │        ● turtle1  (x, y)
            │      ╱
            │    ╱  angle = atan2(y, x)
            │  ╱
 turtle2 ►──┼──────────▶ x (forward of turtle2)
```

| Purpose | Formula | Meaning |
|---------|---------|---------|
| Angle to the target | `atan2(y, x)` | `> 0` → target on the left, `< 0` → on the right, `≈ 0` → straight ahead |
| Distance to the target | `sqrt(x² + y²)` | How far it is |
| Angular velocity | `1.0 · atan2(y, x)` | Turn toward the target |
| Linear velocity | `0.5 · sqrt(x² + y²)` | Go fast when far, slow down when close |

This is a **proportional (P) controller**: the command is proportional to the error. `1.0` and `0.5` are the gains — try changing them!

> 💡 `atan2(y, x)` is used instead of `atan(y/x)` because it handles all four quadrants and never divides by zero.

---

## 3. The listener code

Create `learning_tf2_py/learning_tf2_py/turtle_tf2_listener.py`:

```python
import math

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

from tf2_ros import TransformException
from tf2_ros.buffer import Buffer
from tf2_ros.transform_listener import TransformListener

from turtlesim.srv import Spawn


# -----------------------------
# GLOBAL VARIABLES
# -----------------------------
node = None
tf_buffer = None
publisher = None
spawner = None

turtle_spawning_service_ready = False
turtle_spawned = False
spawn_future = None

target_frame = None


# -----------------------------
# TIMER CALLBACK (runs every second)
# -----------------------------
def on_timer():
    global turtle_spawning_service_ready
    global turtle_spawned
    global spawn_future

    from_frame = target_frame      # the frame we chase (turtle1)
    to_frame = 'turtle2'           # the frame we control

    # 1. Wait for the /spawn service and ask for turtle2 at (4, 2)
    if not turtle_spawning_service_ready:
        if spawner.service_is_ready():
            request = Spawn.Request()
            request.name = 'turtle2'
            request.x = float(4)
            request.y = float(2)
            request.theta = float(0)

            spawn_future = spawner.call_async(request)
            turtle_spawning_service_ready = True
            node.get_logger().info('Spawn request sent')
        else:
            node.get_logger().info('Spawn service not ready')
        return

    # 2. Wait until turtle2 exists
    if not turtle_spawned:
        if spawn_future.done():
            result = spawn_future.result()
            node.get_logger().info(f'Successfully spawned {result.name}')
            turtle_spawned = True
        else:
            node.get_logger().info('Spawn in progress...')
        return

    # 3. turtle2 exists -> where is the target, seen from turtle2?
    try:
        t = tf_buffer.lookup_transform(
            to_frame,
            from_frame,
            rclpy.time.Time()
        )
    except TransformException as ex:
        node.get_logger().info(
            f'Could not transform {to_frame} to {from_frame}: {ex}'
        )
        return

    # 4. Proportional controller -> velocity command
    msg = Twist()

    msg.angular.z = 1.0 * math.atan2(
        t.transform.translation.y,
        t.transform.translation.x
    )

    msg.linear.x = 0.5 * math.sqrt(
        t.transform.translation.x ** 2 +
        t.transform.translation.y ** 2
    )

    publisher.publish(msg)


# -----------------------------
# MAIN
# -----------------------------
def main(args=None):
    global node
    global tf_buffer
    global publisher
    global spawner
    global target_frame

    rclpy.init(args=args)

    node = Node('turtle_tf2_frame_listener')

    # Parameter: which frame to follow
    target_frame = node.declare_parameter(
        'target_frame', 'turtle1'
    ).get_parameter_value().string_value

    # TF2
    tf_buffer = Buffer()
    TransformListener(tf_buffer, node)

    # Publisher for turtle2's velocity
    publisher = node.create_publisher(Twist, 'turtle2/cmd_vel', 1)

    # Client of turtlesim's /spawn service
    spawner = node.create_client(Spawn, 'spawn')

    # Control loop: once per second
    node.create_timer(1.0, on_timer)

    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

### Program flow

```mermaid
stateDiagram-v2
    [*] --> WaitService
    WaitService --> WaitSpawn: /spawn ready → request turtle2
    WaitSpawn --> Chase: turtle2 created
    Chase --> Chase: every 1 s: lookup_transform → publish Twist
```

> 💡 The timer runs at **1 Hz** and turtlesim applies each `cmd_vel` for 1 s, so the chase looks "jumpy". Change `create_timer(1.0, …)` to `create_timer(0.1, …)` and compare.

---

## 4. Launch file

Create `learning_tf2_py/launch/turtle_listener.launch.py`. It starts the simulator, **one broadcaster per turtle** and the listener:

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        DeclareLaunchArgument(
            'target_frame',
            default_value='turtle1',
            description='Frame that turtle2 will chase'
        ),
        Node(
            package='turtlesim',
            executable='turtlesim_node',
            name='sim'
        ),
        Node(
            package='learning_tf2_py',
            executable='turtle_tf2_broadcaster',
            name='broadcaster1',
            parameters=[{'turtlename': 'turtle1'}]
        ),
        Node(
            package='learning_tf2_py',
            executable='turtle_tf2_broadcaster',
            name='broadcaster2',
            parameters=[{'turtlename': 'turtle2'}]
        ),
        Node(
            package='learning_tf2_py',
            executable='turtle_tf2_listener',
            name='listener',
            parameters=[{'target_frame': LaunchConfiguration('target_frame')}]
        ),
    ])
```

---

## 5. Update `setup.py`

```python
'turtle_tf2_listener = learning_tf2_py.turtle_tf2_listener:main',
```

```python
('share/' + package_name + '/launch', [
    'launch/static_broadcaster.launch.py',
    'launch/dynamic_broadcaster.launch.py',
    'launch/turtle_listener.launch.py',
]),
```

---

## 6. Build and run

```bash
cd ~/ras_ws
colcon build --packages-select learning_tf2_py
source install/setup.bash
```

**Terminal 1**

```bash
ros2 launch learning_tf2_py turtle_listener.launch.py
```

**Terminal 2** — drive `turtle1` and watch `turtle2` follow it:

```bash
ros2 run turtlesim turtle_teleop_key
```

✅ **Checkpoint**

- After ~2 s the log shows `Successfully spawned turtle2` and a second turtle appears at (4, 2).
- `turtle2` moves toward `turtle1` and stops on top of it.
- `ros2 run tf2_ros tf2_echo turtle2 turtle1` shows a translation close to `[0, 0, 0]` once it arrives.

> ⚠️ Running the listener alone with `ros2 run learning_tf2_py turtle_tf2_listener` only works if **turtlesim and both broadcasters are already running** — otherwise it waits forever for `/spawn` or prints `Could not transform …`.

### Visualize

In RViz2 (Fixed Frame = `world`, add **TF**) you will see `world → turtle1` and `world → turtle2`, with `turtle2` converging on `turtle1`.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Dynamic Broadcaster](Dynamic-Transform-Broadcaster) | [1 · TF2](Introduction-to-TF2) | [Adding a Static Frame](Static-Frame) |
