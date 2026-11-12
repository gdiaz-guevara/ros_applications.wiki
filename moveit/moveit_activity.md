🏠 [Home](Home) › [10 · MoveIt 2](moveit_overview) › **MoveIt Activity**

# 📝 MoveIt Activities

Four parts: from using the NAO configuration to connecting MoveIt to **your own arm**. Parts 1–4 are **required**; ⭐ parts are bonus.

**Before you start**

- Read the module: [Overview](moveit_overview), [Connect your robot](moveit_own_robot), [Python](moveit_python).
- Check that the examples run: the Panda demo plans and executes, `nao_moveit.launch.py` prints `You can start planning now!`, and `nao_moveit_py.launch.py` ends with `Done`.
- Keep **one** simulation open at a time and close it (Ctrl+C) before starting the next one.

---

# Part 1 — Explore MoveIt in RViz (warm‑up)

With `nao_moveit.launch.py` running. The numbers ①②③… refer to the pictures below (the full explanation of each element is in [the overview § 4.0](moveit_overview#40-where-is-everything-the-motionplanning-panel)).

![Planning tab, numbered](images/moveit/rviz_planning_tab.png)

1. Planning tab (①): *Planning Group* (②) = `right_arm`, *Goal State* (③) = `hand_up` → **Plan & Execute** (④). Then *Goal State* = `home` → **Plan & Execute**. Now change *Velocity Scaling* (⑥) to `1.0` and then to `0.1` and repeat: what changes?
2. *Planning Group* (②) = `head`, *Goal State* (③) = `look_left` → **Plan & Execute**.
3. Obstacle — use the **Scene Objects** tab:

   ![Scene Objects tab, numbered](images/moveit/rviz_scene_add.png)

   1. Click the **Scene Objects** tab (①).
   2. Size fields (②): `0.05`, `0.05`, `0.05`. Shape (③): **Box**. Click the green **+** (④). `Box_0` appears in the list (⑤) and the robot turns **red** (⑧): the box was created inside the torso.
   3. *Position* (⑥): type x, y, z so the box is **in front of the right hand** but not touching it (e.g. `0.10`, `-0.25`, `-0.05`), or drag the box's arrows (⑨). Click **Publish** (⑦).
   4. Back to the **Planning** tab: *Planning Group* `right_arm`, *Goal State* `arm_forward` → **Plan**. Does the planned path go around the box?
   5. Now move the box (Scene Objects → *Position* → **Publish**) so it touches the hand or the goal. Plan again: the result under the buttons says **Failed** (picture in [overview § 4.2](moveit_overview#42-things-to-try)). What does the terminal say?
4. Planning tab: check **Use Cartesian Path** (⑦), drag the marker (⑨) a few centimeters → **Plan**. Uncheck it and plan to the same place: compare both paths.

**Deliver:** screenshots of 3 (path around the box, and goal in collision) with a one‑line explanation each.

---

# Part 2 — The left arm from Python

Copy `nao_moveit_py.py` to your own package as `nao_left_arm.py` (and copy its launch file, changing the script name).

1. Use the planning component `left_arm`.
2. Add **two new named poses** for the left arm to `nao.srdf` (e.g. `wave_up` and `point_side`). Read the joint limits in the `<ros2_control>` block of `nao_gazebo.urdf.xacro`. Rebuild.
3. The script must: go to `wave_up` → do a **joint goal** of your choice → reach a **Cartesian point** on the **left** side of the chest (y > 0) → return to `home`.
4. Print, for every step, whether planning and execution succeeded.

💡 The left arm is a mirror of the right one: positive `y`, and the signs of `ShoulderRoll`, `ElbowYaw` and `ElbowRoll` are inverted.

---

# Part 3 — Obstacles from code + both arms

## 3.1 Add an obstacle from Python

Before planning, add a box to the planning scene so the arm must avoid it:

```python
from geometry_msgs.msg import Pose
from moveit_msgs.msg import CollisionObject
from shape_msgs.msg import SolidPrimitive

scene_monitor = nao.get_planning_scene_monitor()
with scene_monitor.read_write() as scene:
    box = CollisionObject()
    box.header.frame_id = 'Torso'
    box.id = 'obstacle'
    shape = SolidPrimitive(type=SolidPrimitive.BOX, dimensions=[0.04, 0.04, 0.04])
    pose = Pose()
    pose.position.x, pose.position.y, pose.position.z = 0.15, -0.10, 0.05
    pose.orientation.w = 1.0
    box.primitives.append(shape)
    box.primitive_poses.append(pose)
    box.operation = CollisionObject.ADD
    scene.apply_collision_object(box)
    scene.current_state.update()
```

Show (screenshot or video) that the planned path changes when the box is present, and that a goal **inside** the box fails.

## 3.2 Both arms at once

1. Add to the SRDF a `<group_state>` for the group `both_arms` (all 10 arm joints), e.g. `arms_open` (both arms to the sides).
2. Plan and execute it with `get_planning_component('both_arms')`. MoveIt sends one trajectory to **two** controllers at the same time — check it in Gazebo.

**Question:** why does the plan for `both_arms` need both controllers listed in `moveit_controllers.yaml`?

---

# Part 4 — MoveIt for your own arm (the real goal)

Take the **6‑DOF arm** you modeled in [URDF Activity 4](Activity-urdf) (and put in Gazebo in the [Bridge Activity](gz-activity)). Create `<my_arm>_moveit_config` following the 7‑step recipe of [Connect MoveIt to your robot § 9](moveit_own_robot):

| Step | Deliverable |
|------|-------------|
| 1 | `<ros2_control>` block + `JointTrajectoryController` for the arm; it moves with `ros2 action send_goal` |
| 2 | SRDF with the group `arm` (chain base → tool link), at least 3 named poses, end effector |
| 3 | `collisions_updater` run on your robot |
| 4 | `kinematics.yaml` (6 joints → **no** `position_only_ik` needed) |
| 5 | `joint_limits.yaml` with accelerations |
| 6 | `moveit_controllers.yaml` |
| 7 | `my_arm_moveit.launch.py` with Gazebo + `move_group` + RViz |

✅ Success = you drag the marker in RViz to a **position and orientation**, click Plan & Execute, and the arm moves in Gazebo.

💡 Fix the arm base to the world (or mount it on the P3DX top plate, static model) so it does not fall while moving.

---

# ⭐ Bonus

| Challenge | Hint |
|-----------|------|
| **Straight lines with Pilz** | Add the `pilz_industrial_motion_planner` pipeline (`.planning_pipelines(pipelines=['ompl', 'pilz_industrial_motion_planner'])` + `config/pilz_cartesian_limits.yaml`) and plan a `LIN` motion |
| **Compare planners** | In `moveit_py.yaml` change `planner_id` (`RRTConnectkConfigDefault`, `RRTstarkConfigDefault`, `PRMkConfigDefault`) and compare planning time and path length over 10 runs |
| **Mobile manipulation** | Arm on the P3DX or the Jackal: drive with `diff_drive_controller`, then plan with MoveIt |
| **Pick and place** | Attach the box to the hand (`AttachedCollisionObject`), move it and detach it |

---

# Deliverables

- Your packages: `nao_left_arm.py` + launch, the updated `nao.srdf`, `<my_arm>_moveit_config`
- Video (2–3 min): Part 2 script, Part 3 obstacle avoidance and both arms, Part 4 your own arm moving with MoveIt
- PDF report: screenshots and answers of Parts 1 and 3

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [MoveIt from Python](moveit_python) | [10 · MoveIt 2](moveit_overview) | [🏠 Home](Home) |
