🏠 [Home](Home) › [2 · URDF & Xacro](Introduction_to_URDF) › **URDF Summary**

# Summary

You did it.  
In this module you learned how to build a complete robot base using URDF and Xacro, step by step, from simple shapes to a fully structured robot with wheels, caster, sensors, and even real CAD parts.

You now understand:

- how links and joints work  
- how to position everything with origins  
- how to use Xacro to keep your robot clean and modular  
- how to replace primitives with real meshes  
- how to prepare your robot for RViz2 and simulation  

And now you also know the modern tools that the robotics world actually uses today — Blender, FreeCAD, SolidWorks, Onshape, Fusion 360, URDF Kitchen — and how each one connects to URDF.

---

## Checklist

Before moving on, make sure you can answer **yes** to all of these:

- [ ] `ros2 launch rasbot_description display.launch.py` shows the complete P3DX
- [ ] The left wheel is at **+y** and both wheels spin **forward** with a positive slider value
- [ ] `check_urdf` reports `Successfully Parsed XML`
- [ ] You can explain the difference between a **link origin** and a **joint origin**
- [ ] You know why collision geometry is simpler than visual geometry
- [ ] You can compute the inertia of a box and a cylinder (or use the Xacro macros)

## Key numbers of the P3DX (you will need them in Gazebo)

| Parameter | Value |
|-----------|-------|
| Wheel radius | 0.09 m |
| Wheel separation | 0.316 m (2 × 0.158) |
| Wheel joint names | `p3dx_left_wheel_joint`, `p3dx_right_wheel_joint` |
| Base frame | `base_link` (on the ground) |
| Sensor mounting link | `top_plate` (z = 0.234 m) |

You’re ready for the next module.
And your robot is ready too. 🤖

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Tools & Plugins](Tools-Plugins-for-URDF-2026) | [2 · URDF & Xacro](Introduction_to_URDF) | [📝 URDF Activity](Activity-urdf) |
