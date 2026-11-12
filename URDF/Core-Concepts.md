🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **Core Concepts**

# Core Concepts

URDF (Unified Robot Description Format) is the XML-based language used in ROS 2 to describe a robot’s physical structure.  
Before creating links, joints, or full robot models, it is important to understand the core building blocks that make up every URDF file.

This section introduces the essential concepts that will appear throughout the rest of the module.

---

# 1. What Is a URDF?

A URDF file describes:

- The robot’s links (rigid bodies)
- The joints connecting those links
- The geometry used for visualization
- The geometry used for collision checking
- The inertial properties of each link
- The coordinate frames that define the robot’s kinematic tree

A URDF is **not** a simulation file.  
It is a **description** of the robot’s structure.

Simulation engines (Gazebo, Isaac, Webots) use URDF as input, but add their own physics parameters.

---

# 2. Links

A **link** represents a rigid body in the robot.

Examples:

- `base_link`
- `camera_link`
- `wheel_left_link`

A link may contain:

- Visual geometry (what RViz shows)
- Collision geometry (what planners use)
- Inertial properties (mass, inertia matrix)

A link **does not move by itself**.  
Movement comes from joints.

---

# 3. Joints

A **joint** defines how two links are connected.

A joint specifies:

- Parent link
- Child link
- Joint type
- Origin (position + rotation)
- Axis of motion (if applicable)

Common joint types:

- `fixed`
- `revolute`
- `continuous`
- `prismatic`
- `floating`
- `planar`

Every joint creates a new coordinate frame.

---

# 4. Origins

Both links and joints can define an **origin**, which sets:

- Position (x, y, z)
- Rotation (roll, pitch, yaw)

Origins are essential for:

- Placing geometry correctly
- Aligning frames
- Building kinematic chains

A common source of confusion:

- **Link origin** affects geometry inside the link  
- **Joint origin** affects how the child link is positioned relative to the parent  

We will explore this in detail in the “Origins” section.

---

# 5. Visual Geometry

The `<visual>` tag defines how the robot looks in RViz.

Supported shapes:

- box
- cylinder
- sphere
- mesh (STL, DAE, OBJ)

Example:

```
<visual>
  <geometry>
    <box size="1 1 1"/>
  </geometry>
</visual>
```

---

# 6. Collision Geometry

The `<collision>` tag defines the geometry used for collision detection.

It is common to use:

- Simple shapes for collision  
- Detailed meshes for visualization  

Example:

```
<collision>
  <geometry>
    <cylinder radius="0.1" length="0.5"/>
  </geometry>
</collision>
```

---

# 7. Inertial Properties

The `<inertial>` tag defines:

- Mass
- Center of mass
- Inertia matrix

These values are required for simulation and motion planning.

Example:

```
<inertial>
  <mass value="1.0"/>
  <origin xyz="0 0 0"/>
  <inertia ixx="0.1" iyy="0.1" izz="0.1" ixy="0" ixz="0" iyz="0"/>
</inertial>
```

We will compute inertial values in a later section.

---

# 8. Xacro

Xacro is an XML macro language that makes URDF modular and reusable.

Xacro allows:

- Variables
- Math expressions
- Macros
- Includes
- Conditional logic

Example:

```
<xacro:property name="wheel_radius" value="0.05"/>
```

All modern URDFs use xacro.

---

# 9. The Kinematic Tree

URDF describes robots as **trees**, not graphs.

Rules:

- One root link
- Every other link has exactly one parent joint
- No loops
- No closed chains

Examples of valid trees:

```
base_link → link1 → link2
```

Examples of invalid structures:

- Parallel joints connecting the same two links
- Closed kinematic loops

Closed-chain robots require additional frameworks (e.g., SRDF + MoveIt).

---

# 10. Putting It All Together

A minimal URDF contains:

- One root link
- One or more child links
- Joints connecting them
- Visual and collision geometry
- Optional inertial properties

Example structure:

```
robot
├── base_link
│   ├── visual
│   └── collision
└── joint1 (parent: base_link, child: link1)
    └── link1
        ├── visual
        └── collision
```

This is the foundation for everything else in the module.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Preparing the Package](Preparing-the-Package) | [2 · URDF & Xacro](Introduction_to_URDF) | [Creating Basic Objects](Creating-Basic-Objects) |
