🏠 [Home](Home) › **10 · MoveIt 2**

# MoveIt 2 — Motion Planning Made Simple

**MoveIt** is the most widely used open‑source software for **robot manipulation**. You tell it *"put the hand there"* and it figures out **how** to move every joint to get there **without hitting anything** — and then makes the robot do it.

**In this module you will:**

1. install MoveIt 2 (5 minutes, no compiling)
2. play with the official demo robot (Panda arm) in RViz
3. connect MoveIt to **our own robot** (the NAO) step by step — **without the Setup Assistant**
4. move the arm from **RViz** and from **Python**

**Prerequisites:** the [ros2_control module](ros2_control_overview), especially the [NAO example](ros2_control_nao): MoveIt *plans*, but ros2_control *moves* the joints.

---

## 1. What does MoveIt do? (the short version)

Imagine you want the robot's hand at a point in space. Four problems have to be solved:

| Problem | Question | MoveIt piece |
|---------|----------|--------------|
| **Inverse kinematics (IK)** | Which joint angles put the hand *there*? | Kinematics plugin (KDL, TRAC‑IK…) |
| **Collision checking** | Would the arm hit the body, a table, itself? | Planning scene + FCL |
| **Motion planning** | Which path of joint angles goes from *here* to *there* without collisions? | Planners (OMPL, Pilz, CHOMP, STOMP) |
| **Execution** | Send that path to the motors with the right timing | Trajectory execution → ros2_control |

MoveIt solves all four for **any** robot, given a description of it.

| Capability | Example |
|-----------|---------|
| Motion planning | Move around obstacles in a cluttered cell |
| Manipulation | Pick and place with grasp planning |
| 3D perception | Use a depth camera to add obstacles automatically |
| Kinematics | Fast forward/inverse kinematics |

Where it is used: manufacturing and assembly, warehouse picking and packing, laboratory and medical automation, research and education. It supports **100+ robot models** (UR, Franka, KUKA, ABB, Kinova…).

---

## 2. How MoveIt is organized

```mermaid
flowchart LR
    U["You:<br/>RViz MotionPlanning panel<br/>or Python (moveit_py)"] -- "goal: pose or<br/>joint values" --> MG["move_group<br/>(MoveIt's brain)"]
    subgraph MG_IN["inside move_group"]
      direction TB
      PS["Planning Scene<br/>robot + obstacles"]
      IK["IK solver"]
      PL["Planner (OMPL)"]
      TP["Time parameterization<br/>(joint_limits)"]
    end
    MG --- MG_IN
    MG -- "FollowJointTrajectory<br/>action" --> JTC["joint_trajectory_controller<br/>(ros2_control)"]
    JTC --> ROBOT["Robot<br/>(Gazebo or real)"]
    ROBOT -- "/joint_states" --> MG
```

| Component | What it is |
|-----------|------------|
| **`move_group`** | The main node. Receives goals, plans, checks collisions and sends trajectories |
| **URDF** | The robot (links, joints) — you already have it |
| **SRDF** | *Semantic* description: which joints form an "arm" (**planning group**), named poses, which link pairs never collide |
| **Config YAMLs** | IK solver, joint velocity/acceleration limits, which controllers execute the trajectories |
| **RViz MotionPlanning** | Drag the arm, click Plan, click Execute |
| **moveit_py** | The same from Python |

> 💡 **MoveIt does not move motors.** It computes a trajectory and sends it to a `joint_trajectory_controller` (the one you configured in ros2_control). No controller → MoveIt can plan but not execute.

---

## 3. Install

```bash
# 1. Make sure ROS 2 is fully up to date (IMPORTANT, see the warning below)
sudo apt update
sudo apt upgrade

# 2. MoveIt 2 + the demo robot + the Python API
sudo apt install ros-jazzy-moveit ros-jazzy-moveit-resources-panda-moveit-config ros-jazzy-moveit-py
```

✅ **Checkpoint**

```bash
ros2 pkg prefix moveit_ros_move_group moveit_configs_utils moveit_py
# → /opt/ros/jazzy (three times)
```

> ⚠️ **Do the `apt upgrade`.** `apt install` installs the newest MoveIt, but does not update ROS libraries you already have. If your ROS 2 was installed months ago, `move_group` and RViz crash at start with
> `symbol lookup error: ... libfastcdr ... undefined symbol`.
> `sudo apt upgrade` fixes it. If the upgrade is interrupted, finish it with `sudo dpkg --configure -a`.

> 💡 You do **not** need to compile MoveIt from source. That takes hours and can freeze your computer; the apt packages are all we need.

---

## 4. Your first MoveIt: the Panda demo

```bash
ros2 launch moveit_resources_panda_moveit_config demo.launch.py
```

Wait for this message in the terminal:

```text
You can start planning now!
```

RViz opens with the Panda arm (fake hardware, no Gazebo):

![MoveIt demo with the Panda arm](images/moveit/panda_rviz.png)

### 4.0 Where is everything? (the MotionPlanning panel)

Everything you need is in the **MotionPlanning** panel, on the **upper left** of RViz. It has several **tabs** in a row; we only use three: **Planning**, **Joints** and **Scene Objects**. The screenshots are from our NAO (next page), but the panel is **identical** for the Panda or any other robot — only the group and pose names change.

![Planning tab of the MotionPlanning panel, numbered](images/moveit/rviz_planning_tab.png)

| # | Element | What it does |
|---|---------|--------------|
| 1 | **Planning** tab | The main tab. Click it if you are on another tab |
| 2 | **Planning Group** | Which part of the robot moves (`panda_arm`, `right_arm`, `head`…) |
| 3 | **Goal State** | Pick a **named pose** from the list (`ready`, `hand_up`, `home`…). `<current>` = where the robot is now |
| 4 | **Plan / Execute / Plan & Execute** | Compute the path / run it / both at once |
| 5 | Result | `Time: 0.013` = the plan worked (seconds it took). `Failed` = no plan was found |
| 6 | **Velocity / Accel. Scaling** | Speed: `0.1` = 10 % of the maximum, `1.0` = full speed |
| 7 | **Use Cartesian Path** | The hand moves in a **straight line** |
| 8 | **Approx IK Solutions** | Accept "close enough" IK solutions (needed for arms with few joints, like the NAO) |
| 9 | **Interactive marker** (3D view) | Drag the **arrows** (move) or **rings** (rotate). The **orange** arm is the **goal**; the white one is the robot now |

> 💡 Can't see the panel? Menu **Panels → MotionPlanning**. Can't see the marker? In the **Displays** panel (lower left) expand **MotionPlanning → Planning Request** and check **Query Goal State**.

### 4.1 Plan your first motion (step by step)

1. Tab **Planning** (①): check that *Planning Group* (②) is `panda_arm`.
2. In the 3D view, the hand has an **interactive marker** (⑨). **Drag** an arrow or ring: an **orange** "ghost" arm shows the **goal** state. If it turns **red**, that pose is in collision or unreachable.
3. Click **Plan** (④). A translucent arm animates the **planned path**. Below the buttons (⑤) you see `Time: …` if it worked.
4. Click **Execute**. The real (simulated) arm follows the path.
5. Or click **Plan & Execute** to do both at once.

### 4.2 Things to try

| Try | Where |
|-----|-------|
| Go to a named pose: *Goal State* → `ready` or `extended` → Plan & Execute | Planning tab, ③ then ④ |
| Move single joints with sliders | **Joints** tab (picture below) |
| Make it slower/faster | Planning tab, ⑥ *Velocity Scaling* / *Accel. Scaling* (0.1 = 10 % of max) |
| Add an obstacle | **Scene Objects** tab (picture below) |
| Plan a straight line for the hand | Planning tab, ⑦ check **Use Cartesian Path** |

#### The Joints tab — move one joint at a time

![Joints tab, numbered](images/moveit/rviz_joints_tab.png)

| # | What it is |
|---|------------|
| 1 | **Joints** tab (next to Planning) |
| 2 | One **slider per joint** of the planning group. Drag a bar: the **orange goal arm** (3) moves. Then go back to the **Planning** tab → **Plan & Execute** |

#### The Scene Objects tab — add an obstacle

![Scene Objects tab, numbered](images/moveit/rviz_scene_add.png)

| Step | # | Do this |
|------|---|---------|
| 1 | 1 | Click the **Scene Objects** tab |
| 2 | 2 | Type the box **size** in meters (x, y, z), e.g. `0.05 0.05 0.05` |
| 3 | 3 | Keep the shape as **Box** (also Sphere, Cylinder…) |
| 4 | 4 | Click the green **+** button. The box appears as `Box_0` in the list (5), at the robot's origin |
| 5 | 8 | If the robot turns **red** it is because the box is **inside** it (collision). Normal — move it away |
| 6 | 6 or 9 | Move the box: type the **Position** (x, y, z in meters), or drag the arrows/rings that appear on the box (9) |
| 7 | 7 | Click **Publish**. ⚠️ **Until you Publish, the planner does not know the box exists** |
| 8 | — | Go back to the **Planning** tab and click **Plan** |

> 💡 With the box in the way, the planner finds a path **around** it. That is what motion planning means: not just "reach the goal" but "reach it without collisions".

If the box touches the arm **at the start** or along every possible path, planning fails and ⑤ shows **Failed** (the terminal says `Found a contact between 'Box_0' and 'RWrist'`):

![Plan failed because of the box](images/moveit/rviz_plan_failed.png)

| # | What it means |
|---|---------------|
| 1 | You clicked **Plan**… |
| 2 | …and it says **Failed**: no collision‑free path. *Execute* stays grayed out |
| 3 | The box is touching the hand. Move it (Scene Objects tab → Position → **Publish**) and plan again |

Close it with **Ctrl+C** in the terminal.

---

## 5. What's next

| Page | Content |
|------|---------|
| [Connect MoveIt to your robot](moveit_own_robot) | The `nao_moveit_config` package, file by file, without the Setup Assistant |
| [Python API (moveit_py)](moveit_python) | Named poses, joint goals and Cartesian goals from code |
| [📝 Activity](moveit_activity) | MoveIt for the other NAO arm, obstacles, your own arm |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 ros2_control Activity](ros2_control_activity) | [10 · MoveIt 2](moveit_overview) | [Connect MoveIt to Your Robot](moveit_own_robot) |
