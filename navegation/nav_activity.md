# NAV2 Activities — Robotics Platforms Level 2

This document describes the three graded activities for the NAV2 module.  
Each activity builds on the previous one and prepares you for full autonomous navigation in your final project robot.

============================================================
ACTIVITY 1 — TurtleBot Navigation & NAV2 Exploration
============================================================

OBJECTIVE  
Install and run NAV2 using TurtleBot3 or TurtleBot4, explore a map, and experiment with autonomous navigation behaviors.

------------------------------------------------------------
1.1. Install or clone TurtleBot3 / TurtleBot4
------------------------------------------------------------

OPTION A — TurtleBot3 (recommended)

Install via apt:
```bash
sudo apt install ros-jazzy-turtlebot3*
```

Or clone manually:
```bash
git clone https://github.com/ROBOTIS-GIT/turtlebot3.git -b jazzy-devel
git clone https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git -b jazzy-devel
```

OPTION B — TurtleBot4 (advanced)
```bash
git clone https://github.com/turtlebot/turtlebot4.git -b jazzy
git clone https://github.com/turtlebot/turtlebot4_simulator.git -b jazzy
```

Install dependencies:
```bash
rosdep install --from-paths src -y --ignore-src
```

Build:
```bash
colcon build
source install/setup.bash
```

------------------------------------------------------------
1.2. Launch the simulation
------------------------------------------------------------

TurtleBot3:
```bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

TurtleBot4:
```bash
ros2 launch turtlebot4_gazebo turtlebot4_world.launch.py
```

------------------------------------------------------------
1.3. Launch NAV2
------------------------------------------------------------

TurtleBot3:
```bash
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=true
```

TurtleBot4:
```bash
ros2 launch turtlebot4_navigation2 navigation2.launch.py use_sim_time:=true
```

------------------------------------------------------------
1.4. Activity Tasks
------------------------------------------------------------

TASK A — Move around the map  
Use RViz2 tools:
- 2D Pose Estimate  
- Nav2 Goal  

Manual teleoperation:
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

TASK B — Explore NAV2 behaviors  
Try:
- Sending multiple goals  
- Observing global vs local costmaps  
- Checking the TF tree  

TASK C — Document your findings  
Include:
- Screenshots of RViz  
- Explanation of planner vs controller behavior  
- What happens when obstacles appear  
- What happens when the robot gets stuck  

============================================================
ACTIVITY 2 — NAV2 Documentation + Dynamic Object Following
============================================================

OBJECTIVE  
Understand NAV2 deeply and implement a dynamic target-following behavior using the official NAV2 tutorial.

------------------------------------------------------------
2.1. Read the official NAV2 documentation
------------------------------------------------------------

Students must read:

NAV2 Overview  
https://docs.nav2.org/getting_started/index.html

Architecture  
https://docs.nav2.org/concepts/index.html

Behavior Trees  
https://docs.nav2.org/behavior_trees/index.html

Costmaps  
https://docs.nav2.org/configuration/packages/configuring-costmaps.html

Planner & Controller servers  
https://docs.nav2.org/configuration/packages/configuring-planner-server.html  
https://docs.nav2.org/configuration/packages/configuring-controller-server.html

------------------------------------------------------------
2.2. Implement Dynamic Point Following
------------------------------------------------------------

Follow the official tutorial:  
https://docs.nav2.org/tutorials/docs/navigation2_dynamic_point_following.html

GOAL  
Make the TurtleBot3 follow a moving target in simulation.

STUDENTS MUST:
- Launch the dynamic point follower node  
- Publish a moving target point  
- Observe how NAV2 replans continuously  
- Explain:
  - How often the planner updates  
  - How the controller reacts  
  - How costmaps update with moving obstacles  

DELIVERABLES:
- A short video (30–60 seconds) showing the robot following a moving target  
- A brief explanation of:
  - The BT used  
  - The planner behavior  
  - Limitations of dynamic following  

============================================================
ACTIVITY 3 — Integrate NAV2 into Your Final Project Robot
============================================================

OBJECTIVE  
Students must integrate NAV2 into the robot selected for their final project. This includes:

- Creating a navigation package  
- Adding AMCL or SLAM depending on the robot  
- Creating costmaps  
- Creating a BT-based navigation launch  
- Ensuring the robot can:
  - Localize  
  - Plan  
  - Avoid obstacles  
  - Navigate to goals  


============================================================
SUBMISSION REQUIREMENTS
============================================================

ACTIVITY 1  
- Screenshots + short explanation  
- RViz captures  
- Observations about NAV2 behavior  

ACTIVITY 2  
- Video of dynamic following  
- Explanation of planner/controller behavior  

ACTIVITY 3  
- Full navigation package  
- Working launch file  
- Video of robot navigating   

# Navigation
- [Back to Home](Home)
- [Before Nav2 Plugins](nav2_plugins)

