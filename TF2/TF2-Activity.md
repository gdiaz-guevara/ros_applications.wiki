# TF2 Activities

This page contains a set of hands‑on activities designed to reinforce everything you learned in the TF2 module.  
These exercises help you build intuition, confidence, and fluency with frames, broadcasters, and listeners.

The goal is simple:  
**practice creating, extending, and understanding TF trees in realistic robotics scenarios.**

---

# 1. What You Will Practice

By completing these activities, you will:

- Create new frames (static and dynamic)
- Extend the TF tree with realistic sensor frames
- Visualize transforms in RViz2
- Debug missing or incorrect transforms
- Modify listeners to follow different frames
- Build multi‑frame setups similar to real robots

These skills are essential for any robotics system that uses multiple sensors, moving parts, or coordinate conversions.

---

# 2. Helpful Hints: What Counts as a Sensor Frame?

A *sensor frame* is simply a TF frame that represents the position and orientation of a sensor mounted on the robot.

It is **not** a special type of frame — it is just a transform with a meaningful name and purpose.

Here are examples you can use as inspiration:

## Common Sensor Frames in Real Robots

### Camera
```
base_link → camera_link
camera_link → camera_optical_frame
```

### LiDAR
```
base_link → lidar_link
```

### IMU
```
base_link → imu_link
```

### GPS
```
base_link → gps_link
```

### Radar
```
base_link → radar_link
```

### Microphone Array
```
base_link → mic_array_link
```

These are standard in mobile robots, drones, industrial arms, AGVs, and autonomous vehicles.

---

# 3. Sensor Frames in Turtlesim

Turtlesim has no sensors, but you can *simulate* them by adding frames such as:

```
turtle1 → camera_link
turtle1 → lidar_link
turtle1 → imu_link
camera_link → camera_optical_frame
lidar_link → lidar_beam
```

This is a great way to practice building realistic TF trees.

---

# 4. Activities

## Activity 1 — Add a New Static Frame

Create a new static frame attached to `turtle1`, for example:

```
turtle1 → lidar_link
```

Choose any translation and rotation you want.  
Visualize it in RViz2 and confirm it appears correctly in the TF tree.

---

## Activity 2 — Add a Dynamic Frame

Create a dynamic frame that rotates or oscillates relative to `lidar_link`, such as:

```
lidar_link → lidar_beam
```

Try different motion patterns:

- rotation  
- sinusoidal movement  
- oscillation  

Observe the motion in RViz2.

---

## Activity 3 — Make Turtle2 Follow a Different Frame

Modify the listener so that Turtle2 follows:

- `camera_link`
- `lidar_link`
- `camera_optical_frame`

Compare how the motion changes depending on the target frame.

---

## Activity 4 — Build a Custom TF Tree

Design your own TF tree with at least **five frames**, mixing:

- static frames  
- dynamic frames  
- sensor frames  

Example:

```
turtle1 → base_link → imu_link → imu_rotating_frame → sensor_frame
```

Visualize it in RViz2 and generate a TF tree diagram using:

```
ros2 run tf2_tools view_frames
```

---

## Activity 5 — Debug a Missing Frame

Intentionally break a frame name in a broadcaster or listener.  
Use:

```
ros2 run tf2_ros tf2_echo
ros2 run tf2_ros tf2_monitor
```

to diagnose the issue.

This helps you understand how TF2 behaves when transforms are missing or delayed.

---

## Activity 6 — Create a Multi‑Robot TF Setup

Launch two turtles and give each one:

- a static frame  
- a dynamic frame  

Example:

```
turtle1 → camera_link → camera_optical_frame
turtle2 → lidar_link → lidar_beam
```

Visualize the full TF tree in RViz2.

---

# 5. Tips for Success

- Use meaningful names (`camera_link`, not `frame123`)
- Keep offsets small and realistic
- Visualize often in RViz2
- Use `tf2_echo` to inspect transforms
- Use `view_frames` to generate a TF tree diagram
- Think like a robot: every sensor has a frame

---

# 6. Summary

These activities help you:

- Build TF trees  
- Understand spatial relationships  
- Work with static and dynamic transforms  
- Simulate real robot sensor setups  
- Debug TF2 issues  
- Prepare for more advanced robotics modules  

TF2 is the foundation for everything that comes next in robotics.

Practice these activities until TF2 feels natural — like a language you can speak fluently.

## Navigation

- [Back to Home](Home)  
- [Before: TF2 Summary](TF2-Summary)