🏠 [Home](Home) › **9 · ros2_control**

# ros2_control — Controlling Robot Hardware the Standard Way

Until now our robots moved thanks to **Gazebo plugins** (`DiffDrive`, `JointPositionController`…). They are convenient, but they only exist inside the simulator: on the real robot you would have to rewrite everything.

**ros2_control** is the ROS 2 framework that solves this. It puts a **standard layer between your control algorithms and the hardware**, so the *same controllers, the same YAML and the same launch files* work with Gazebo, with a fake (mock) robot, or with the real motors — changing a single line of the URDF. It is how industrial arms (UR, KUKA, ABB, Franka), mobile bases and humanoids are controlled in ROS 2.

**In this module you will:**

- understand the architecture: controller manager, hardware components, command/state interfaces, controllers
- control the **NAO humanoid** (24 joints) with joint trajectory controllers
- drive the **P3DX** with `diff_drive_controller` in Gazebo **and** without simulator (mock hardware)
- see how a **hardware interface** for a real robot is written in C++
- port everything to the **Jackal** in the activity

**Install** (already included in [Environment Setup](Environment-Setup) if you installed everything):

```bash
sudo apt install ros-jazzy-ros2-control ros-jazzy-ros2-controllers ros-jazzy-gz-ros2-control
```

---

## 1. The big picture

```mermaid
flowchart TB
    subgraph USER["Your code / other ROS 2 nodes"]
      A1["/cmd_vel (TwistStamped)"]
      A2["FollowJointTrajectory action"]
      A3["MoveIt 2, Nav2, teleop..."]
    end
    subgraph CM["controller_manager"]
      direction TB
      C1["diff_drive_controller"]
      C2["joint_trajectory_controller"]
      C3["joint_state_broadcaster"]
      RM["Resource Manager<br/>(owns all interfaces)"]
      C1 & C2 -- "write command interfaces" --> RM
      RM -- "read state interfaces" --> C1 & C2 & C3
    end
    subgraph HW["Hardware components (plugins)"]
      H1["gz_ros2_control/GazeboSimSystem<br/>(simulation)"]
      H2["mock_components/GenericSystem<br/>(fake robot)"]
      H3["my_robot_hardware/DiffBotSystem<br/>(real motors)"]
    end
    A1 --> C1
    A2 --> C2
    A3 --> A1 & A2
    C3 -- "/joint_states" --> RSP["robot_state_publisher → TF"]
    RM <-- "read() / write()" --> HW
```

Every control cycle (e.g. 100 Hz or 1 kHz) the **controller_manager** runs:

```text
read()   → hardware components copy sensor values into the STATE interfaces
update() → every active controller reads states and writes COMMAND interfaces
write()  → hardware components send the command values to the motors
```

That loop is deterministic and real‑time capable — the reason ros2_control is used on industrial robots.

---

## 2. The building blocks

### 2.1 Interfaces: command vs state

| | CommandInterface | StateInterface |
|---|---|---|
| Access | **Read‑write** | **Read‑only** |
| Used for | Setting actuator goals | Reading sensor feedback |
| Examples | `left_wheel/velocity`, `HeadYaw/position`, `elbow/effort` | `left_wheel/position`, `left_wheel/velocity`, `imu/orientation.x` |
| Owned by | one controller at a time (**claimed**) | any number of controllers |

An interface name is always `<joint or sensor>/<type>`. Standard types: `position`, `velocity`, `effort` (plus `acceleration` and custom ones).

> 💡 **Exclusive ownership** is the key safety rule: two controllers can never write the same command interface at the same time. If you try to activate a second one, the controller manager refuses — you must **switch** them.

### 2.2 Hardware components

| Type | Represents | Interfaces | Example |
|------|------------|-----------|---------|
| **Actuator** | One motor/servo | command + state | A single Dynamixel |
| **Sensor** | A sensing device | state only | IMU, force‑torque sensor, encoder |
| **System** | A complete robot with several actuators and sensors | command + state | A mobile base board, a whole arm, the NAO, Gazebo |

A hardware component is a **plugin** (a C++ class loaded with pluginlib). Swapping the plugin is how you move from simulation to the real robot.

### 2.3 Describing the hardware in the URDF: the `<ros2_control>` tag

```xml
<ros2_control name="P3DXSystem" type="system">
  <hardware>
    <plugin>gz_ros2_control/GazeboSimSystem</plugin>   <!-- which hardware plugin -->
  </hardware>

  <joint name="p3dx_left_wheel_joint">                  <!-- must be a URDF joint -->
    <command_interface name="velocity">
      <param name="min">-10</param>
      <param name="max">10</param>
    </command_interface>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
  </joint>

  <sensor name="imu">                                   <!-- read-only device -->
    <state_interface name="orientation.x"/>
    ...
  </sensor>

  <gpio name="lights">                                  <!-- anything that is not a joint/sensor -->
    <command_interface name="on"/>
  </gpio>
</ros2_control>
```

| Tag | Purpose |
|-----|---------|
| `<joint>` | Interfaces of a joint/actuator (revolute, prismatic, continuous) |
| `<sensor>` | Read‑only interfaces (IMU, F/T sensor…) |
| `<gpio>` | Auxiliary I/O that is not a joint or sensor: lights, valves, digital/analog pins. Needs at least one `<command_interface>` or `<state_interface>` |
| `<param>` | Parameters passed to the hardware plugin (limits, initial values, serial port…) |

### 2.4 Controllers

A controller is also a plugin. It **claims** some command interfaces, **reads** some state interfaces and exposes a ROS 2 API (topics, actions, services). The standard ones (package `ros2_controllers`):

| Controller | Commands | ROS 2 input | Typical use |
|-----------|----------|-------------|-------------|
| `joint_state_broadcaster/JointStateBroadcaster` | nothing (reads all states) | — → publishes `/joint_states` | **Always** loaded: feeds `robot_state_publisher` |
| `joint_trajectory_controller/JointTrajectoryController` | position/velocity/effort of N joints | action `follow_joint_trajectory`, topic `joint_trajectory` | Arms, humanoids, MoveIt 2 |
| `position_controllers/JointGroupPositionController` | position of N joints | topic `commands` (Float64MultiArray) | Direct position commands |
| `velocity_controllers/JointGroupVelocityController` | velocity of N joints | topic `commands` | Direct velocity commands |
| `effort_controllers/JointGroupEffortController` | effort of N joints | topic `commands` | Torque control |
| `diff_drive_controller/DiffDriveController` | wheel velocities | topic `cmd_vel` (TwistStamped) → publishes `odom` + TF | Differential / skid‑steer bases |
| `mecanum_drive_controller`, `tricycle_controller`, `ackermann_steering_controller` | wheel/steer joints | `cmd_vel` | Other mobile bases |
| `parallel_gripper_action_controller/GripperActionController` | gripper joint | action `gripper_cmd` | Grippers |
| `pid_controller/PidController` | any | reference topic | Generic PID, chainable |
| `admittance_controller`, `force_torque_sensor_broadcaster`, `imu_sensor_broadcaster` | — | — | Force control, sensor publishing |

### 2.5 Lifecycle of controllers and hardware

Both controllers and hardware components are **lifecycle** objects:

```mermaid
stateDiagram-v2
    [*] --> Unconfigured: load / on_init()
    Unconfigured --> Inactive: configure / on_configure()
    Inactive --> Active: activate / on_activate()
    Active --> Inactive: deactivate / on_deactivate()
    Inactive --> Unconfigured: cleanup / on_cleanup()
    Active --> Finalized: shutdown
    Inactive --> Finalized: shutdown
```

- **Unconfigured** — loaded, parameters read
- **Inactive** — configured (connection open) but not commanding: it does not own interfaces
- **Active** — running every cycle and owning its command interfaces

This is what the `spawner` does for you: *load → configure → activate*.

---

## 3. Controller chaining (advanced idea)

Controllers can be **chained**: a controller can expose *reference interfaces* that look like command interfaces to a higher‑level controller. A complete mobile‑robot chain could look like this:

```mermaid
flowchart LR
    POS["position tracking<br/>controller"] -- "linear/angular velocity<br/>(reference interfaces)" --> DD["diff_drive_controller"]
    DD -- "wheel velocity refs" --> PID["PID controllers<br/>(one per wheel)"]
    PID -- "wheel effort" --> HWI["hardware"]
    HWI -- "encoders" --> PID
    DD -. "odom state interfaces" .-> SF["sensor fusion<br/>(odom + IMU)"] -.-> LOC["localization (EKF)"] -. "actual_pose" .-> POS
```

They are activated **bottom‑up**, testing each layer before adding the next:

| Stage | Activate | What you verify |
|-------|----------|-----------------|
| 1 | PID controllers | Each motor follows a velocity command (you can still command them by topic) |
| 2 | `diff_drive_controller` | Kinematics: the PIDs switch to *chained mode* and stop listening to topics |
| 3 | odometry publisher | Odometry from the diff drive state interfaces |
| 4 | sensor fusion | Wheel odometry + IMU → better odometry |
| 5 | localization | EKF → `actual_pose` |
| 6 | position tracking | Goal → velocity commands to the diff drive |

> 💡 You already saw this in action without knowing it: `ros2 control list_hardware_interfaces` on the P3DX shows `diff_drive_controller/linear/velocity` — those are the **reference interfaces** the diff drive controller exposes for chaining.

---

## 4. Three ways to run the same controllers

| Hardware plugin | Where the controller_manager runs | Used for |
|-----------------|-----------------------------------|----------|
| `gz_ros2_control/GazeboSimSystem` | **inside Gazebo**, created by the `gz_ros2_control-system` plugin | Simulation with physics |
| `mock_components/GenericSystem` | `ros2_control_node` | Testing controllers/launch files without simulator: commands are mirrored to states |
| Your plugin (e.g. `my_robot_hardware/DiffBotSystem`) | `ros2_control_node` (on the robot's computer) | The real robot |

### Gazebo plugins vs ros2_control

| | Gazebo plugins (modules 4–7) | ros2_control (this module) |
|---|---|---|
| Example | `gz-sim-diff-drive-system` | `diff_drive_controller` + `gz_ros2_control` |
| Talks | gz‑transport → needs `ros_gz_bridge` | ROS 2 directly |
| Real robot | ❌ simulation only | ✅ same controller, change the hardware plugin |
| Switch controllers at runtime | ❌ | ✅ `switch_controllers` |
| Standard tools | `gz topic` | `ros2 control ...` CLI, MoveIt 2, Nav2 |

---

## Module roadmap

| Page | Content |
|------|---------|
| [CLI & Tools](ros2_control_cli) | `ros2 control` commands, spawner, switching controllers |
| [Example 1: NAO humanoid](ros2_control_nao) | 24 joints, 5 trajectory controllers, actions, switching to a position controller |
| [Example 2: P3DX diff drive](ros2_control_diff_drive) | `diff_drive_controller` in Gazebo and with mock hardware |
| [Writing a hardware interface](ros2_control_hardware) | The C++ plugin for a real robot |
| [📝 Activity](ros2_control_activity) | Jackal with `diff_drive_controller`, NAO choreography and more |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 EasyNav Activity](easynav_activity) | [9 · ros2_control](ros2_control_overview) | [CLI & Tools](ros2_control_cli) |
