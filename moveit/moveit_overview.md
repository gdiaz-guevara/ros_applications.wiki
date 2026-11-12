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

### 4.1 Plan your first motion (step by step)

1. In the **MotionPlanning** panel (left), tab **Planning**: check that *Planning Group* is `panda_arm`.
2. In the 3D view, the hand has an **interactive marker** (colored arrows and rings). **Drag** an arrow or ring: an **orange** "ghost" arm shows the **goal** state. If it turns **red**, that pose is in collision or unreachable.
3. Click **Plan**. A translucent arm animates the **planned path**.
4. Click **Execute**. The real (simulated) arm follows the path.
5. Or click **Plan & Execute** to do both at once.

### 4.2 Things to try

| Try | Where |
|-----|-------|
| Go to a named pose: *Goal State* → `ready` or `extended` → Plan & Execute | Planning tab |
| Move single joints with sliders | **Joints** tab |
| Make it slower/faster | *Velocity Scaling* / *Accel. Scaling* (0.1 = 10 % of max) |
| Add an obstacle: **Scene Objects** tab → add a **Box** → move it between the arm and the goal → Publish → Plan | Scene Objects tab |
| Plan a straight line for the hand | check **Use Cartesian Path** |

> 💡 With the box in the way, the planner finds a path **around** it. That is what motion planning means: not just "reach the goal" but "reach it without collisions".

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
