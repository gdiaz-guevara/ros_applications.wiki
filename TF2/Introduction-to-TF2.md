# Introduction to TF2

TF2 is the ROS 2 library responsible for managing coordinate frame transformations over time.  
It allows robots to understand how different parts of their body, sensors, and the world relate to each other.

This module introduces the core concepts of TF2 and prepares you for the practical broadcasters and listeners used throughout the course.

---

# 1. What is TF2?

TF2 maintains a time-stamped buffer of transformations between coordinate frames.  
It allows you to:

- Publish transformations (static or dynamic)
- Query transformations at any point in time
- Maintain a consistent tree of frames
- Visualize the robot’s structure in RViz2

A typical TF tree looks like this:

```
map → odom → base_link → laser
```

Each arrow represents a transformation between frames.

---

# 2. What is a Frame?

A **frame** is a coordinate system with:

- An origin (x, y, z)
- An orientation (roll, pitch, yaw or quaternion)

TF2 describes how one frame is positioned relative to another.

Example:

```
base_link
└── camera_link
```

---

# 3. The TF Tree

TF2 organizes frames as a **tree**, not a general graph.

Rules:

- Each frame has **exactly one parent**
- No cycles are allowed
- The root is usually `map` or `world`

Example:

```
world
└── base_link
    └── camera_link
```

This structure ensures consistency and prevents ambiguity.

---

# 4. Visualizing TF2 in RViz2

TF2 becomes much easier to understand when visualized.

### Steps:

1. Source your workspace:

```
source install/setup.bash
```

2. Launch RViz2:

```
rviz2
```

3. Configure:

- **Fixed Frame:** `world` (or your root frame)
- Add the **TF** display

You will now see all published frames and their relationships.

---

# 5. Publishing Transformations

TF2 provides two types of broadcasters:

---

## 5.1 Static Transform Broadcaster

Used for transformations that **never change**.

Examples:

- `base_link` → `laser`
- `world` → `map`
- Rigid sensors mounted on the robot

Static transforms are published once and stored permanently.

---

## 5.2 Dynamic Transform Broadcaster

Used for transformations that **change over time**.

Examples:

- `odom` → `base_link` (robot movement)
- Joint motion
- Gimbal-mounted cameras

Dynamic transforms must be published continuously.

---

# 6. Querying Transformations (Listener)

A TF2 listener allows you to retrieve the transformation between two frames at any moment.

Use cases:

- Converting points between frames
- Getting the robot’s pose relative to a map
- Transforming sensor data (e.g., point clouds)

Listeners are essential for perception, navigation, and manipulation.

---

# 7. What’s Next?

This introduction prepares you for the practical modules that follow:

- Static Transform Broadcaster  
- Dynamic Transform Broadcaster  
- TF2 Listener  
- lookupTransform  
- TF2 Math  
- RViz2 Visualization  

Each module includes code, launch files, diagrams, and exercises.

## Navigation

- [Back to Home](Home) 
- [Next: Static Transform Broadcaster](Static-Transform-Broadcaster)