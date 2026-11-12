🏠 [Home](Home) › [9 · ros2_control](ros2_control_overview) › **Writing a Hardware Interface**

# Writing a Hardware Interface (the Real Robot Side)

In simulation, `gz_ros2_control/GazeboSimSystem` plays the role of the hardware. On a **real** robot somebody has to write the plugin that talks to the motor board (serial, CAN, EtherCAT, a vendor SDK…). This page shows how — and the good news is that it is the **only** robot‑specific code: all the controllers stay the same.

```mermaid
flowchart LR
    CM["controller_manager<br/>(every cycle)"] -- "read()" --> HWI["YOUR hardware plugin"]
    CM -- "write()" --> HWI
    HWI <-- "serial / CAN / USB" --> MB["motor board,<br/>encoders, sensors"]
    CTRL["diff_drive_controller,<br/>JTC, ..."] <-- "command / state<br/>interfaces" --> CM
```

---

## 1. The steps

| # | Step |
|---|------|
| 1 | Create a C++ package depending on `hardware_interface`, `pluginlib`, `rclcpp`, `rclcpp_lifecycle` |
| 2 | Write a class that inherits from `hardware_interface::SystemInterface` (or `ActuatorInterface` / `SensorInterface`) |
| 3 | Implement the lifecycle methods + `export_*_interfaces()` + `read()` / `write()` |
| 4 | Register it as a plugin (`PLUGINLIB_EXPORT_CLASS` + plugin XML + CMake) |
| 5 | Name it in the `<plugin>` tag of the `<ros2_control>` block and start `ros2_control_node` |

---

## 2. The methods you implement

| Method | When it runs | What to do |
|--------|--------------|-----------|
| `on_init(info)` | Once, when loaded | Read the `<ros2_control>` block (`info_.joints`, `info_.hardware_parameters`), allocate memory, validate. Return `SUCCESS` or `ERROR` |
| `on_configure()` | Unconfigured → Inactive | **Open the communication** (serial port, CAN…), check the device answers, load calibration |
| `on_cleanup()` | Inactive → Unconfigured | Close what `on_configure()` opened |
| `on_activate()` | Inactive → Active | **Enable power** to the motors, start from a safe command (zero velocity / current position) |
| `on_deactivate()` | Active → Inactive | Stop sending commands, bring actuators to a safe state, disable motors (keep communication for monitoring). Critical for emergency stops |
| `export_state_interfaces()` | After init | Return a `StateInterface` per `<state_interface>` of the URDF, pointing to your variables |
| `export_command_interfaces()` | After init | Same for `<command_interface>` |
| `read(time, period)` | **Every cycle** | Get the current state from the hardware (encoders…) and store it in the state variables |
| `write(time, period)` | **Every cycle** | Send the command variables to the hardware (after safety limits / scaling) |

> ⚠️ `read()` and `write()` run inside the real‑time loop (e.g. 100–1000 Hz): **no blocking calls, no memory allocation, no heavy computations**. Do the slow work in a separate thread if needed.

An interface name is `<joint>/<type>`, e.g. `p3dx_left_wheel_joint/velocity` — exactly what `ros2 control list_hardware_interfaces` prints.

---

## 3. A complete minimal example: `my_robot_hardware`

A differential‑drive "robot" whose wheels follow the command perfectly (replace the two marked spots with your real I/O). It **compiles and runs** with the P3DX controllers.

```text
my_robot_hardware/
├── CMakeLists.txt
├── package.xml
├── my_robot_hardware.xml                      ← plugin description
├── include/my_robot_hardware/diffbot_system.hpp
└── src/diffbot_system.cpp
```

### Header — `include/my_robot_hardware/diffbot_system.hpp`

```cpp
#pragma once

#include <vector>

#include "hardware_interface/system_interface.hpp"
#include "hardware_interface/types/hardware_interface_type_values.hpp"
#include "rclcpp_lifecycle/state.hpp"

namespace my_robot_hardware
{

class DiffBotSystem : public hardware_interface::SystemInterface
{
public:
  // 1. Read the <ros2_control> block of the URDF (joints, interfaces, params)
  hardware_interface::CallbackReturn on_init(
    const hardware_interface::HardwareInfo & info) override;

  // 2. Lifecycle: open / close the connection, enable / disable motors
  hardware_interface::CallbackReturn on_configure(const rclcpp_lifecycle::State &) override;
  hardware_interface::CallbackReturn on_cleanup(const rclcpp_lifecycle::State &) override;
  hardware_interface::CallbackReturn on_activate(const rclcpp_lifecycle::State &) override;
  hardware_interface::CallbackReturn on_deactivate(const rclcpp_lifecycle::State &) override;

  // 3. Interfaces that controllers can claim
  std::vector<hardware_interface::StateInterface> export_state_interfaces() override;
  std::vector<hardware_interface::CommandInterface> export_command_interfaces() override;

  // 4. Called every control cycle by the controller_manager
  hardware_interface::return_type read(const rclcpp::Time & time, const rclcpp::Duration & period) override;
  hardware_interface::return_type write(const rclcpp::Time & time, const rclcpp::Duration & period) override;

private:
  std::vector<double> cmd_velocity_;   // written by controllers
  std::vector<double> state_position_; // read by controllers
  std::vector<double> state_velocity_;
};

}  // namespace my_robot_hardware
```

### Source — `src/diffbot_system.cpp`

```cpp
#include "my_robot_hardware/diffbot_system.hpp"

#include "pluginlib/class_list_macros.hpp"
#include "rclcpp/rclcpp.hpp"

namespace my_robot_hardware
{
using hardware_interface::CallbackReturn;
using hardware_interface::return_type;

CallbackReturn DiffBotSystem::on_init(const hardware_interface::HardwareInfo & info)
{
  if (SystemInterface::on_init(info) != CallbackReturn::SUCCESS) {
    return CallbackReturn::ERROR;
  }
  // info_.joints holds every <joint> of the <ros2_control> block
  const auto n = info_.joints.size();
  cmd_velocity_.assign(n, 0.0);
  state_position_.assign(n, 0.0);
  state_velocity_.assign(n, 0.0);
  // Example of a custom <param name="port">/dev/ttyUSB0</param> in the URDF:
  // const std::string port = info_.hardware_parameters.at("port");
  return CallbackReturn::SUCCESS;
}

CallbackReturn DiffBotSystem::on_configure(const rclcpp_lifecycle::State &)
{
  // Open the serial port / CAN bus / socket here and check the board answers
  RCLCPP_INFO(rclcpp::get_logger("DiffBotSystem"), "Connected to the motor board");
  return CallbackReturn::SUCCESS;
}

CallbackReturn DiffBotSystem::on_cleanup(const rclcpp_lifecycle::State &)
{
  // Close the connection opened in on_configure()
  return CallbackReturn::SUCCESS;
}

CallbackReturn DiffBotSystem::on_activate(const rclcpp_lifecycle::State &)
{
  // Enable the motor drivers. Start from zero velocity.
  std::fill(cmd_velocity_.begin(), cmd_velocity_.end(), 0.0);
  return CallbackReturn::SUCCESS;
}

CallbackReturn DiffBotSystem::on_deactivate(const rclcpp_lifecycle::State &)
{
  // Stop and disable the motors (safe state)
  return CallbackReturn::SUCCESS;
}

std::vector<hardware_interface::StateInterface> DiffBotSystem::export_state_interfaces()
{
  std::vector<hardware_interface::StateInterface> states;
  for (size_t i = 0; i < info_.joints.size(); ++i) {
    // name = "<joint>/position": the same strings you see in list_hardware_interfaces
    states.emplace_back(info_.joints[i].name, hardware_interface::HW_IF_POSITION, &state_position_[i]);
    states.emplace_back(info_.joints[i].name, hardware_interface::HW_IF_VELOCITY, &state_velocity_[i]);
  }
  return states;
}

std::vector<hardware_interface::CommandInterface> DiffBotSystem::export_command_interfaces()
{
  std::vector<hardware_interface::CommandInterface> commands;
  for (size_t i = 0; i < info_.joints.size(); ++i) {
    commands.emplace_back(info_.joints[i].name, hardware_interface::HW_IF_VELOCITY, &cmd_velocity_[i]);
  }
  return commands;
}

return_type DiffBotSystem::read(const rclcpp::Time &, const rclcpp::Duration & period)
{
  // REAL ROBOT: read the encoders here. This demo pretends the wheels follow
  // the command perfectly and integrates the position.
  for (size_t i = 0; i < state_velocity_.size(); ++i) {
    state_velocity_[i] = cmd_velocity_[i];
    state_position_[i] += state_velocity_[i] * period.seconds();
  }
  return return_type::OK;
}

return_type DiffBotSystem::write(const rclcpp::Time &, const rclcpp::Duration &)
{
  // REAL ROBOT: send cmd_velocity_ (rad/s) to the motor board here. Keep it fast:
  // no blocking calls, no memory allocation.
  return return_type::OK;
}

}  // namespace my_robot_hardware

PLUGINLIB_EXPORT_CLASS(my_robot_hardware::DiffBotSystem, hardware_interface::SystemInterface)
```

The `PLUGINLIB_EXPORT_CLASS` macro at the end (after the namespace) **registers the class** so the controller manager can load it by name.

> 💡 Recent Jazzy releases add a new `on_init(const HardwareComponentInterfaceParams &)` signature and mark the one used here as *deprecated* (you will see a compiler warning). The classic signature works in every Jazzy version, so we keep it for compatibility.

### Plugin description — `my_robot_hardware.xml`

```xml
<library path="my_robot_hardware">
  <class name="my_robot_hardware/DiffBotSystem"
         type="my_robot_hardware::DiffBotSystem"
         base_class_type="hardware_interface::SystemInterface">
    <description>Minimal differential-drive hardware interface (demo).</description>
  </class>
</library>
```

### `CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.16)
project(my_robot_hardware LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
find_package(ament_cmake REQUIRED)
find_package(hardware_interface REQUIRED)
find_package(pluginlib REQUIRED)
find_package(rclcpp REQUIRED)
find_package(rclcpp_lifecycle REQUIRED)

add_library(my_robot_hardware SHARED src/diffbot_system.cpp)
target_include_directories(my_robot_hardware PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>)
target_link_libraries(my_robot_hardware PUBLIC
  hardware_interface::hardware_interface pluginlib::pluginlib
  rclcpp::rclcpp rclcpp_lifecycle::rclcpp_lifecycle)

# Tell pluginlib that this library provides a hardware_interface plugin
pluginlib_export_plugin_description_file(hardware_interface my_robot_hardware.xml)

install(TARGETS my_robot_hardware LIBRARY DESTINATION lib)
install(DIRECTORY include/ DESTINATION include)
ament_package()
```

### `package.xml`

```xml
<?xml version="1.0"?>
<package format="3">
  <name>my_robot_hardware</name>
  <version>0.0.1</version>
  <description>Minimal ros2_control hardware interface</description>
  <maintainer email="student@example.com">student</maintainer>
  <license>Apache-2.0</license>
  <buildtool_depend>ament_cmake</buildtool_depend>
  <depend>hardware_interface</depend>
  <depend>pluginlib</depend>
  <depend>rclcpp</depend>
  <depend>rclcpp_lifecycle</depend>
  <export><build_type>ament_cmake</build_type></export>
</package>
```

---

## 4. Build and test it with the P3DX controllers

```bash
cd ~/ras_ws && colcon build --packages-select my_robot_hardware && source install/setup.bash
```

Use it in the P3DX description instead of the mock plugin:

```xml
<hardware>
  <plugin>my_robot_hardware/DiffBotSystem</plugin>
  <!-- <param name="port">/dev/ttyUSB0</param>  read it in on_init() -->
</hardware>
```

Quick test without editing files (generate the URDF with mock hardware and swap the plugin name):

```bash
xacro $(ros2 pkg prefix p3dx_ros2_control)/share/p3dx_ros2_control/urdf/p3dx_ros2_control.urdf.xacro \
  use_mock_hardware:=true \
  | sed 's#mock_components/GenericSystem#my_robot_hardware/DiffBotSystem#' > /tmp/p3dx_myhw.urdf

# Terminal 1 — robot_state_publisher with that URDF
ros2 run robot_state_publisher robot_state_publisher --ros-args \
  -p robot_description:="$(cat /tmp/p3dx_myhw.urdf)"

# Terminal 2 — the controller manager (no Gazebo)
ros2 run controller_manager ros2_control_node --ros-args \
  --params-file $(ros2 pkg prefix p3dx_ros2_control)/share/p3dx_ros2_control/config/p3dx_controllers.yaml \
  -r controller_manager/robot_description:=/robot_description

# Terminal 3 — controllers
ros2 run controller_manager spawner joint_state_broadcaster diff_drive_controller
ros2 control list_hardware_components
```

✅ **Checkpoint** — terminal 2 prints `[DiffBotSystem]: Connected to the motor board` (your `on_configure()`), and:

```text
Hardware Component 1
	name: P3DXSystem
	type: system
	plugin name: my_robot_hardware/DiffBotSystem
	state: id=3 label=active
```

Now `ros2 run p3dx_ros2_control square_drive.py` moves the odometry, driven by **your** plugin.

---

## 5. Testing strategy

| Level | What |
|-------|------|
| Unit tests | Each method in isolation (e.g. `on_init()` rejects a URDF with a missing interface) |
| Integration | With `ros2_control_node`: lifecycle transitions, controllers claim the interfaces (what we just did) |
| Hardware | Real device: does `read()` return sensible encoder values? Does `write()` move the wheel the right way? Start with the robot **on blocks** |
| Performance | Measure the time of `read()`/`write()`; the controller manager warns if the loop overruns |

**Best practices:** safety first (limits and a safe `on_deactivate()`), keep `read()`/`write()` fast, document every `<param>`, and test every lifecycle transition before touching real hardware.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Example: P3DX Diff Drive](ros2_control_diff_drive) | [9 · ros2_control](ros2_control_overview) | [📝 ros2_control Activity](ros2_control_activity) |
