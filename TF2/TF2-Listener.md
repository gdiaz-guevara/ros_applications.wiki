# TF2 Listener

A TF2 listener allows a node to query the transformation between two frames at any point in time.  
While broadcasters publish transforms, listeners **consume** them and use the information to compute motion, control, or coordinate conversions.

In this tutorial, the listener reads the transform between `turtle2` and a target turtle (usually `turtle1`) and computes the velocity commands needed for Turtle2 to chase Turtle1.

---

# 1. Definition

A **TF2 listener** is a node that:

- Subscribes to the TF2 transform tree  
- Requests transforms between frames  
- Uses those transforms to compute actions or convert coordinates  

In ROS 2, listeners use:

- `tf2_ros.Buffer` → stores transform history  
- `tf2_ros.TransformListener` → fills the buffer with incoming transforms  

The listener does **not** publish transforms; it only reads them.

---

# 2. Why Is a Listener Important?

Listeners are essential because most robotics tasks require knowing:

- Where am I relative to something else?  
- Where is the target?  
- How far is it?  
- In what direction should I move?  

Listeners enable:

- Navigation  
- Target following  
- Manipulation  
- Sensor fusion  
- Coordinate conversions  
- Motion planning  

In this tutorial, the listener computes the velocity commands for Turtle2 to follow Turtle1.

---

# 3. Math Behind the Listener

The listener receives a transform:

```
turtle2 → target_frame
```

This transform contains:

```
dx = x_target - x_turtle2
dy = y_target - y_turtle2
```

These two values allow us to compute:

---

## 3.1 Angle to the Target

We want Turtle2 to rotate toward the target.

The angle between Turtle2’s forward direction and the target is:

```
angle = atan2(dy, dx)
```

Why `atan2`?

- Handles all quadrants  
- Avoids division by zero  
- Gives the exact direction to turn  

Angular velocity:

```
angular_z = k_rot * atan2(dy, dx)
```

Meaning:

- If the target is left → turn left  
- If the target is right → turn right  
- If the target is ahead → angle ≈ 0  

---

## 3.2 Distance to the Target

We want Turtle2 to move forward toward the target.

Distance:

```
distance = sqrt(dx² + dy²)
```

Linear velocity:

```
linear_x = k_lin * distance
```

Meaning:

- Far → move fast  
- Close → slow down  
- On top → stop  

This is classic **proportional control**.

---

## 3.3 Summary of the Math

| Purpose | Formula | Meaning |
|--------|---------|---------|
| Angle to target | `atan2(dy, dx)` | Direction to rotate |
| Distance to target | `sqrt(dx² + dy²)` | How far to move |
| Angular velocity | `k_rot * atan2(dy, dx)` | Turn toward target |
| Linear velocity | `k_lin * sqrt(dx² + dy²)` | Move toward target |

This produces smooth, natural chasing behavior.

---

# 4. Creating the Listener File

Since the package was already created in previous modules, here we only add a new Python file.

Create:

```
learning_tf2_py/learning_tf2_py/turtle_tf2_listener.py
```

(ROS 2 does **not** require making Python files executable.)

---

# 5. Include the Listener Code

```py
import math

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist
from tf2_ros import Buffer, TransformListener


def main(args=None):
    rclpy.init(args=args)

    node = Node('turtle_tf2_listener')

    target_frame = node.declare_parameter(
        'target_frame', 'turtle1').get_parameter_value().string_value

    buffer = Buffer()
    listener = TransformListener(buffer, node)

    publisher = node.create_publisher(Twist, '/turtle2/cmd_vel', 10)
    rate = node.create_rate(10)

    while rclpy.ok():
        try:
            t = buffer.lookup_transform(
                'turtle2',
                target_frame,
                rclpy.time.Time()
            )

            dx = t.transform.translation.x
            dy = t.transform.translation.y

            msg = Twist()
            msg.angular.z = 4.0 * math.atan2(dy, dx)
            msg.linear.x = 2.0 * math.sqrt(dx*dx + dy*dy)

            publisher.publish(msg)

        except Exception:
            pass

        rate.sleep()

    node.destroy_node()
    rclpy.shutdown()
```

---

# 6. Adding the Launch File

Create:

```
learning_tf2_py/launch/turtle_listener.launch.py
```

```py
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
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
            name='broadcaster1',
            parameters=[{'turtlename': 'turtle1'}]
        ),
        Node(
            package='learning_tf2_py',
            executable='turtle_tf2_broadcaster',
            name='broadcaster2',
            parameters=[{'turtlename': 'turtle2'}]
        ),
        DeclareLaunchArgument(
            'target_frame',
            default_value='turtle1'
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

# 7. Updating setup.py

Add the listener entry point:

```py
'turtle_tf2_listener = learning_tf2_py.turtle_tf2_listener:main',
```

And include the launch file:

```py
('share/' + package_name + '/launch', [
    'launch/static_broadcaster.launch.py',
    'launch/dynamic_broadcaster.launch.py',
    'launch/turtle_listener.launch.py',
]),
```

---

# 8. Running the Listener

## 8.1 Build the workspace

```
colcon build
source install/setup.bash
```

---

## 8.2 Run using ros2 run

```
ros2 run learning_tf2_py turtle_tf2_listener --ros-args -p target_frame:=turtle1
```

---

## 8.3 Run using the launch file

```
ros2 launch learning_tf2_py turtle_listener.launch.py
```

---

## 8.4 Visualize in RViz2

```
rviz2
```

Set:

- **Fixed Frame:** `world`  
- Add **TF** display  

You will see:

- `world → turtle1`  
- `world → turtle2`  
- Turtle2 moving to chase Turtle1  

---

## Navigation

- [Back to Home](Home)  
- [Before: Dynamic Transform Broadcaster](Dynamic-Transform-Broadcaster)  
- [Next: Static Frame](Static-Frame)
