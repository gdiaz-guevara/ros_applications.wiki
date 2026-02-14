# Xacro

Xacro (XML Macros) is an extension of URDF that allows you to write cleaner, modular, and reusable robot descriptions.  
Modern ROS robots use xacro instead of raw URDF because it supports:

- variables  
- math expressions  
- macros  
- includes  
- conditional logic  
- loops  

This makes robot models easier to maintain and scale.

---

# 1. Converting URDF to Xacro

A xacro file is just a URDF file with:

- the `.xacro` extension  
- the xacro XML namespace  

Start with:

```
<?xml version="1.0"?>
<robot name="my_robot" xmlns:xacro="http://www.ros.org/wiki/xacro">
</robot>
```

Save as:

```
rasbot_description/urdf/my_robot.urdf.xacro
```

---

# 2. Using Properties (Variables)

Xacro allows you to define variables:

```
<xacro:property name="length" value="1.0"/>
<xacro:property name="radius" value="0.1"/>
```

Use them:

```
<geometry>
  <cylinder radius="${radius}" length="${length}"/>
</geometry>
```

Variables make your URDF scalable and consistent.

---

# 3. Math Expressions

Xacro supports inline math:

```
<xacro:property name="half" value="${1.0 / 2.0}"/>
```

Use it:

```
<origin xyz="0 0 ${half}"/>
```

You can compute:

- offsets  
- sizes  
- inertias  
- joint limits  

---

# 4. Creating Macros

Macros allow you to define reusable components.

Example:

```
<xacro:macro name="simple_box" params="name size_x size_y size_z color">

  <link name="${name}">
    <visual>
      <geometry>
        <box size="${size_x} ${size_y} ${size_z}"/>
      </geometry>
      <material name="${color}"/>
    </visual>
  </link>

</xacro:macro>
```

Use it:

```
<xacro:simple_box name="box1" size_x="1" size_y="0.5" size_z="0.2" color="blue"/>
```

---

# 5. Including Other Xacro Files

You can split your robot into multiple files:

```
<xacro:include filename="$(find rasbot_description)/urdf/materials.xacro"/>
```

This keeps your project modular.

---

# 6. Example: Wheel Macro

```
<xacro:macro name="wheel" params="name radius width">

  <link name="${name}">
    <visual>
      <geometry>
        <cylinder radius="${radius}" length="${width}"/>
      </geometry>
      <material name="black"/>
    </visual>
  </link>

</xacro:macro>
```

Use it:

```
<xacro:wheel name="left_wheel" radius="0.05" width="0.02"/>
<xacro:wheel name="right_wheel" radius="0.05" width="0.02"/>
```

---

# 7. Example: Full Xacro File

```
<?xml version="1.0"?>
<robot name="xacro_demo" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:property name="body_length" value="1.0"/>
  <xacro:property name="body_width" value="0.5"/>
  <xacro:property name="body_height" value="0.2"/>

  <link name="base_link">
    <visual>
      <geometry>
        <box size="${body_length} ${body_width} ${body_height}"/>
      </geometry>
      <material name="gray"/>
    </visual>
  </link>

  <xacro:macro name="wheel" params="name radius width">
    <link name="${name}">
      <visual>
        <geometry>
          <cylinder radius="${radius}" length="${width}"/>
        </geometry>
        <material name="black"/>
      </visual>
    </link>
  </xacro:macro>

  <xacro:wheel name="left_wheel" radius="0.05" width="0.02"/>
  <xacro:wheel name="right_wheel" radius="0.05" width="0.02"/>

  <joint name="left_joint" type="continuous">
    <parent link="base_link"/>
    <child link="left_wheel"/>
    <origin xyz="0 ${body_width/2} 0"/>
  </joint>

  <joint name="right_joint" type="continuous">
    <parent link="base_link"/>
    <child link="right_wheel"/>
    <origin xyz="0 -${body_width/2} 0"/>
  </joint>

</robot>
```

Launch:

```
ros2 launch rasbot_description display.launch.py model:=urdf/xacro_demo.urdf.xacro
```

---

# 8. Best Practices

- Always use `.xacro` for real robots  
- Use variables for repeated values  
- Use macros for repeated structures  
- Use includes to split large robots  
- Keep math inside xacro, not by hand  
- Always test with `xacro` command-line tool  

---

# 9. Validating Xacro Files

Before launching, validate:

```
xacro urdf/my_robot.urdf.xacro > /dev/null
```

If there are errors, xacro will print them.

---

# Navigation

- [Back to Home](Home)  
- [Before: Inertial Models](Inertial-Models)  
- [Next: Building the Robot Base](Building-the-Robot-Base)
