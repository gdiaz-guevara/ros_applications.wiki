# Introduction to Gazebo Sim (Harmonic)

Gazebo Sim (Harmonic) is a modern, modular, high‑fidelity robotics simulator used in research, industry, and education. It provides realistic physics, GPU‑accelerated rendering, advanced sensors, and a flexible architecture that allows developers to build complex robotic environments and test algorithms safely and efficiently.

This chapter introduces the core concepts of Gazebo Sim and prepares students to build worlds, models, and simulations in later chapters.

---

## 1. What is Gazebo Sim?

Gazebo Sim is a physics‑based simulator designed for:

- testing robot designs  
- validating control algorithms  
- simulating sensors  
- building realistic environments  
- integrating with ROS 2  

It is the successor to Gazebo Classic and is built on a modern, modular architecture that separates rendering, physics, sensors, and communication layers.

---

## 2. Installing Gazebo Sim and the ROS 2 Bridge

Gazebo Sim (Harmonic) is installed **through ROS 2 packages**, using the `ros-gz` integration layer.  
Students must install **both** packages explicitly:

### Install Gazebo Sim + ros_gz + ros_gz_bridge

```bash
sudo apt update
sudo apt install ros-${ROS_DISTRO}-ros-gz
sudo apt install ros-${ROS_DISTRO}-ros-gz-bridge
```

### Verify Gazebo Sim installation

```bash
gz sim --help
```

### Verify the ROS 2 ↔ Gazebo bridge

```bash
ros2 run ros_gz_bridge parameter_bridge --help
```

If both commands show help menus, the installation is correct.

---

## 3. Internal Architecture Overview

Gazebo Sim is composed of several independent subsystems:

- **Rendering** — GPU‑accelerated visualization  
- **Physics** — collisions, dynamics, solvers  
- **Sensors** — cameras, LiDAR, IMU, depth  
- **Transport** — asynchronous messaging  
- **GUI** — modular visualization tools  
- **Systems (plugins)** — extend simulation behavior  
- **SDFormat** — describes models and worlds  

---

## 4. Rendering Engines

Gazebo Sim supports:

- **OGRE 2** (default)  
- **OptiX** (GPU ray tracing for LiDAR)  

Rendering engines handle lighting, shadows, materials, shaders, and camera pipelines.

---

## 5. Physics Engines

Gazebo Sim supports:

- **DART** (default, accurate)  
- **TPE** (simple, fast)  
- **Bullet** (experimental)  

Physics engines compute collisions, dynamics, friction, and stability.

---

## 6. Supported Sensors

Gazebo Sim includes:

- GPU LiDAR  
- CPU LiDAR  
- RGB camera  
- Depth camera  
- RGBD camera  
- IMU  
- GPS  
- Magnetometer  
- Contact sensors  
- Thermal camera  
- Segmentation camera  

All sensors publish through Gazebo Transport.

---

## 7. Launching Your First World

### Minimal world (NO includes, NO external models)

```xml
<sdf version="1.9">
  <world name="minimal_world">
    <light type="directional" name="sun">
      <direction>-0.5 0.5 -1</direction>
      <diffuse>1 1 1 1</diffuse>
      <specular>0.1 0.1 0.1 1</specular>
    </light>

    <model name="ground">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
          <material>
            <ambient>0.3 0.3 0.3 1</ambient>
          </material>
        </visual>
      </link>
    </model>
  </world>
</sdf>
```

Launch:

```bash
gz sim minimal_world.sdf
```

This world **always works**, because it uses **zero external models**.

---

## 8. Gazebo Sim GUI Overview

The GUI includes:

- Entity Tree  
- Component Inspector  
- Transform Controls  
- Physics Panel  
- Rendering Panel  
- Topic Viewer  
- Lidar Visualizer  
- Camera Viewer  
- GUI Plugins  

---

## 9. Transport Layer

Gazebo Transport provides:

- topics  
- services  
- publishers/subscribers  
- logging  

It is not ROS, but can connect to ROS 2 using ros_gz.

---

## 10. What is SDFormat?

SDFormat (`.sdf`) describes:

- models  
- worlds  
- sensors  
- lights  
- physics  
- plugins  
- materials  

It is more expressive than URDF and supports full world descriptions.

---

## 11. File Locations

Gazebo Sim does **not** ship with default models.  
Fuel is the primary source of assets.

Local paths:

- `~/.gz/models` — user models  
- `~/.gz/fuel` — Fuel downloads  

---

## 12. Next Steps

The next chapters will cover:

- SDFormat in depth (hands‑on)  
- Fuel and real models  
- Creating worlds and terrain  
- Sensors with and without noise  
- Building a custom GUI  
- Understanding plugins in Gazebo Sim  

Each chapter includes practical exercises and complete `.sdf` files.

---

# Navigation

- [Back to Home](Home)
- [Next: SdFormat](sdformat_in_depth)