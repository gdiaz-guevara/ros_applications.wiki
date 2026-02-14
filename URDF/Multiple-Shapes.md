# Multiple Shapes

A single link in URDF can contain multiple visual and collision elements.  
This is useful for building composite shapes such as:

- bases made of several boxes  
- sensors with multiple components  
- wheels with hubs and rims  
- simplified collision models  

In this section, you will learn how to combine multiple shapes inside a single link, how origins affect each shape, and why URDF requires joints when adding additional links.

---

# 1. Multiple Visual Elements in One Link

A link can contain more than one `<visual>` tag.

Example:

```
<link name="base_link">

  <visual>
    <geometry>
      <box size="1 0.5 0.2"/>
    </geometry>
  </visual>

  <visual>
    <origin xyz="0 0 0.3"/>
    <geometry>
      <cylinder radius="0.1" length="0.6"/>
    </geometry>
  </visual>

</link>
```

This produces:

- A box centered at the link frame  
- A cylinder placed 0.3 m above it  

Each visual element has its own origin.

---

# 2. Multiple Collision Elements

Collision elements work the same way:

```
<collision>
  <geometry>
    <box size="1 0.5 0.2"/>
  </geometry>
</collision>

<collision>
  <origin xyz="0 0 0.3"/>
  <geometry>
    <cylinder radius="0.1" length="0.6"/>
  </geometry>
</collision>
```

Best practice:

- Use simple shapes for collision  
- Use detailed shapes for visual  

---

# 3. Forcing the Classic URDF Error

If you try to add a second link **without a joint**, URDF will throw an error.

Example of an invalid URDF:

```
<robot name="bad_robot">

  <link name="base_link"/>

  <link name="link1">
    <visual>
      <geometry>
        <box size="1 1 1"/>
      </geometry>
    </visual>
  </link>

</robot>
```

When you launch this, you get:

```
[ERROR] No valid root link found. Tree must have exactly one root.
```

Why?

Because URDF requires:

- exactly **one root link**  
- every other link must be connected by a **joint**  

---

# 4. Fixing the Error with a Joint

To fix the error, you must connect the second link to the first using a joint.

Correct version:

```
<robot name="good_robot">

  <link name="base_link"/>

  <link name="link1">
    <visual>
      <geometry>
        <box size="1 1 1"/>
      </geometry>
    </visual>
  </link>

  <joint name="joint1" type="fixed">
    <parent link="base_link"/>
    <child link="link1"/>
  </joint>

</robot>
```

Now the robot has:

- one root link (`base_link`)  
- one child link (`link1`)  
- a valid kinematic tree  

---

# 5. Why the Joint Must Come Before the Child Origin

A joint defines:

- where the **child link frame** is placed  
- how it is rotated  
- how it attaches to the parent  

The **origin inside the joint** is applied BEFORE any origins inside the child link.

Order of transformations:

```
parent_link_frame
    ↓ joint origin
child_link_frame
    ↓ link visual/collision origins
geometry
```

This is why the joint origin determines the **position of the entire child link**, while link origins only move geometry inside the link.

---

# 6. Example: Multiple Shapes + Joint

```
<?xml version="1.0"?>
<robot name="multi_shapes">

  <link name="base_link"/>

  <link name="link1">

    <visual>
      <geometry>
        <box size="1 0.5 0.2"/>
      </geometry>
    </visual>

    <visual>
      <origin xyz="0 0 0.4"/>
      <geometry>
        <cylinder radius="0.1" length="0.8"/>
      </geometry>
    </visual>

  </link>

  <joint name="joint1" type="fixed">
    <parent link="base_link"/>
    <child link="link1"/>
    <origin xyz="0 0 1"/>
  </joint>

</robot>
```

Result:

- `link1` is placed 1 meter above `base_link`  
- The box is centered at link1  
- The cylinder is 0.4 m above link1  

---

# 7. Launching the Example

Save as:

```
rasbot_description/urdf/multiple_shapes.urdf
```

Launch:

```
ros2 launch rasbot_description display.launch.py model:=urdf/multiple_shapes.urdf
```

---

# Navigation

- [Back to Home](Home)  
- [Before: Creating Basic Objects](Creating-Basic-Objects)  
- [Next: Origins](Origins)
