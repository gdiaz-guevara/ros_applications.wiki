🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **Collision Geometry**

# Collision Geometry

Collision geometry defines the shapes used by planners, controllers, and simulators to detect collisions.  
Unlike visual geometry, collision geometry is **not rendered** in RViz unless explicitly enabled.

Collision geometry should be:

- simple  
- lightweight  
- conservative (slightly larger than the real robot)  
- fast to compute  

This section explains how to define collision shapes and how they differ from visual geometry.

---

# 1. Collision vs Visual Geometry

A link can have:

- one or more `<visual>` elements  
- one or more `<collision>` elements  

They are independent.

Example:

```
<link name="base_link">

  <visual>
    <geometry>
      <mesh filename="package://rasbot_description/meshes/base.stl"/>
    </geometry>
  </visual>

  <collision>
    <geometry>
      <box size="1 0.5 0.2"/>
    </geometry>
  </collision>

</link>
```

Here:

- The **visual** uses a detailed mesh  
- The **collision** uses a simple box  

This is the recommended pattern.

---

# 2. Supported Collision Shapes

URDF supports the same shapes for collision as for visual:

- box  
- cylinder  
- sphere  
- mesh  

Example:

```
<collision>
  <geometry>
    <cylinder radius="0.1" length="0.5"/>
  </geometry>
</collision>
```

---

# 3. Using Origins in Collision Geometry

Collision geometry can have its own origin:

```
<collision>
  <origin xyz="0 0 0.3"/>
  <geometry>
    <sphere radius="0.2"/>
  </geometry>
</collision>
```

This moves the collision sphere relative to the link frame.

---

# 4. Multiple Collision Elements

You can combine several collision shapes to approximate complex geometry.

Example:

```
<link name="base_link">

  <collision>
    <geometry>
      <box size="1 0.5 0.2"/>
    </geometry>
  </collision>

  <collision>
    <origin xyz="0 0 0.4"/>
    <geometry>
      <cylinder radius="0.1" length="0.8"/>
    </geometry>
  </collision>

</link>
```

This creates a composite collision model.

---

# 5. Collision Meshes

You can use meshes for collision, but they should be:

- low‑poly  
- simplified  
- watertight  

Example:

```
<collision>
  <geometry>
    <mesh filename="package://rasbot_description/meshes/base_collision.stl"/>
  </geometry>
</collision>
```

Avoid using high‑resolution meshes for collision.

---

# 6. Example: Visual Mesh + Collision Box

```
<link name="sensor_link">

  <visual>
    <geometry>
      <mesh filename="package://rasbot_description/meshes/sensor.stl"/>
    </geometry>
  </visual>

  <collision>
    <geometry>
      <box size="0.1 0.1 0.05"/>
    </geometry>
  </collision>

</link>
```

This is a common pattern for sensors.

---

# 7. Complete Example

```
<?xml version="1.0"?>
<robot name="collision_demo">

  <link name="base_link">

    <visual>
      <geometry>
        <box size="1 0.5 0.2"/>
      </geometry>
    </visual>

    <collision>
      <geometry>
        <box size="1 0.5 0.2"/>
      </geometry>
    </collision>

    <collision>
      <origin xyz="0 0 0.4"/>
      <geometry>
        <cylinder radius="0.1" length="0.8"/>
      </geometry>
    </collision>

  </link>

</robot>
```

Save it as `rasbot_description/urdf/collision_demo.urdf`, rebuild and launch:

```bash
colcon build --symlink-install --packages-select rasbot_description
ros2 launch rasbot_description display.launch.py model:=urdf/collision_demo.urdf
```

✅ **Checkpoint** — you only see the box. In the **Displays** panel expand **RobotModel** and tick **Collision Enabled** (untick *Visual Enabled*): now the extra collision cylinder appears. Collision shapes are invisible unless you ask for them.

---

# 8. Best Practices

- Use simple shapes for collision  
- Avoid high‑resolution meshes  
- Keep collision geometry slightly larger than visual geometry  
- Use multiple primitives to approximate complex shapes  
- Always test collision models in RViz and your simulator

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Materials](Materials) | [2 · URDF & Xacro](Introduction_to_URDF) | [Inertial Models](Inertial-Models) |
