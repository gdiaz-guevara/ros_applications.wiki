🏠 [Home](Home) › **1 · TF2**

# Introduction to TF2

**TF2** is the ROS 2 library that keeps track of **coordinate frames over time**. It lets every node answer questions like *"where is the camera with respect to the wheels?"* or *"where was the robot in the map 0.5 s ago?"*.

**In this module you will:**

- Understand frames, transforms and the TF tree
- Publish **static** and **dynamic** transforms from Python
- **Listen** to transforms to make one turtle chase another
- Extend the tree with realistic sensor frames (`camera_link`, `camera_optical_frame`)

**Prerequisites:** [Environment Setup](Environment-Setup) and basic ROS 2 (nodes, topics, launch files).

---

## 1. What is a frame?

A **frame** is a coordinate system attached to something: the world, the robot body, a wheel, a sensor. It has:

- an **origin** — position `(x, y, z)` in meters
- an **orientation** — rotation, written as **roll, pitch, yaw** (radians) or as a **quaternion** `(x, y, z, w)`

ROS uses the right‑hand rule ([REP‑103](https://www.ros.org/reps/rep-0103.html)): **x forward, y left, z up**. In RViz the axes are drawn **x = red, y = green, z = blue** (memory trick: **RGB = XYZ**).

```mermaid
flowchart LR
    subgraph robot["Robot frames"]
      B["base_link<br/>(robot body)"] --> L["laser_link"]
      B --> C["camera_link"]
    end
    W["world / map"] --> O["odom"] --> B
```

## 2. What is a transform?

A **transform** describes how to go from a **parent** frame to a **child** frame: a translation plus a rotation.

```text
parent_frame ──(x, y, z, roll, pitch, yaw)──▶ child_frame
```

Example: a camera mounted 0.3 m in front of the robot and 0.2 m above it:

```text
base_link ──(0.3, 0.0, 0.2,  0, 0, 0)──▶ camera_link
```

> 💡 **Why quaternions?** ROS messages store rotations as quaternions because they have no singularities (no *gimbal lock*) and are cheap to combine. You will usually *think* in roll/pitch/yaw and convert with a helper function — we provide one in the code of the next pages.

## 3. The TF tree

TF2 organizes all frames as a **tree**:

- Each frame has **exactly one parent** (except the root)
- **No cycles** are allowed
- The root is usually `world` or `map`

A typical mobile robot:

```mermaid
flowchart TD
    map --> odom --> base_link
    base_link --> left_wheel
    base_link --> right_wheel
    base_link --> laser_link
    base_link --> camera_link --> camera_optical_frame
```

Because it is a tree, TF2 can compute the transform between **any two frames** (e.g., `laser_link → map`) by chaining the transforms along the path.

## 4. Static vs dynamic transforms

| | Static transform | Dynamic transform |
|---|---|---|
| Changes over time? | ❌ Never | ✅ Yes |
| Published | Once (latched on `/tf_static`) | Continuously on `/tf` (e.g., 10–100 Hz) |
| Examples | `base_link → laser_link`, sensor mounts, calibration | `odom → base_link`, wheel rotation, a gimbal |
| Python class | `StaticTransformBroadcaster` | `TransformBroadcaster` |

## 5. Listening to transforms

A **listener** fills a **buffer** with every transform it hears (a short history, ~10 s by default). Any node can then ask:

```python
tf_buffer.lookup_transform('target_frame', 'source_frame', rclpy.time.Time())
```

Use cases: converting a sensor point to the map frame, computing the distance to a target, following another robot…

## 6. Your TF2 toolbox (use it all the time!)

| Command | What it does |
|---------|--------------|
| `ros2 run tf2_ros tf2_echo <parent> <child>` | Prints the transform between two frames, live |
| `ros2 run tf2_tools view_frames` | Records 5 s of TF and saves the tree as a **PDF** in the current folder |
| `ros2 run tf2_ros tf2_monitor` | Shows publishing rates and delays of every frame |
| `rviz2` → *Add* → **TF** | Draws every frame as RGB axes in 3D |
| `ros2 run tf2_ros static_transform_publisher --x 1 --frame-id world --child-frame-id test` | Publishes a static transform from the command line (no code) |

Example output of `view_frames` for the tree you will build in this module:

![TF tree generated with view_frames](images/tf2/tf_tree_camera.png)

## 7. Visualizing TF in RViz2

```bash
rviz2
```

1. In **Global Options → Fixed Frame**, type the root frame (`world` in this module).
2. Click **Add** → **TF** → **OK**.
3. Expand the TF display and enable **Show Names** to see each frame label.

> ⚠️ If RViz shows *"Frame [world] does not exist"*, nobody is publishing that frame yet. Start your broadcaster first.

---

## What's next

| Page | You will build |
|------|----------------|
| [Static Broadcaster](Static-Transform-Broadcaster) | A node that publishes a fixed frame |
| [Dynamic Broadcaster](Dynamic-Transform-Broadcaster) | A frame that follows a moving turtle |
| [TF2 Listener](TF2-Listener) | A turtle that chases another one using TF |
| [Static Frame](Static-Frame) / [Dynamic Frame](Dynamic-Frame) | Camera frames attached to the turtle |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Environment Setup](Environment-Setup) | [1 · TF2](Introduction-to-TF2) | [Static Broadcaster](Static-Transform-Broadcaster) |
