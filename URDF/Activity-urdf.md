# Activity: Build Your Own Robot Variant

In this activity, you will apply everything learned in this module to create a **custom variant** of the robot.  
The goal is to reinforce:

- link creation  
- joint placement  
- origins  
- xacro macros  
- modular design  
- visualization in RViz2  

---

# 1. Task Overview

Create a new robot called:

```
my_custom_bot
```

Your robot must include:

- a base link (any shape you want)  
- two wheels using continuous joints  
- one caster  
- one sensor (box or mesh)  
- at least one mesh replacing a primitive  
- at least one macro you created yourself  
- at least three xacro properties  
- correct origins for all components  

---

# 2. Requirements

## A. Base Link  
Choose one:

- box  
- cylinder  
- mesh  

## B. Wheels  
Use the wheel macro from the module or create your own.

## C. Caster  
Sphere or mesh.

## D. Sensor  
Box or mesh.

## E. Joints  
Use:

- continuous for wheels  
- continuous or fixed for caster  
- fixed for sensor  

## F. Xacro  
Your file must include:

- at least 3 properties  
- at least 1 macro  
- at least 1 include (optional but recommended)  

---

# 3. File Structure

Place your files here:

```
rasbot_description/
├── urdf/
│   ├── my_custom_bot.urdf.xacro
│   ├── wheels.xacro
│   ├── sensors.xacro
│   ├── base.xacro
│   └── macros.xacro
└── meshes/
```

---

# 4. Launching Your Robot

Run:

```
ros2 launch rasbot_description display.launch.py model:=urdf/my_custom_bot.urdf.xacro
```

Verify:

- wheels rotate around the correct axis  
- caster is at the correct height  
- sensor is positioned correctly  
- mesh scales are correct  
- TF frames look clean  

---

# 5. Deliverables

Submit:

- your `.urdf.xacro` file  
- a screenshot of your robot in RViz2  
- a short explanation (3–5 sentences) of your design choices  

---

# 6. Evaluation Criteria

You will be evaluated on:

- correctness of URDF/Xacro  
- proper use of origins  
- correct joint types  
- clean structure and readability  
- correct visualization in RViz2  
- creativity in robot design  

---

# Navigation

- [Back to Home](Home)  
- [Before: Summary](Summary)
