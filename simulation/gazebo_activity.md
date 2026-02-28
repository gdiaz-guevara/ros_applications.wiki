# Activity: Building a Custom Sensor World and Full Visualization GUI in Gazebo Sim (Harmonic)

This activity challenges students to design a complete simulation world from scratch, including a fully customized GUI and a set of sensor-equipped objects. The goal is to understand how sensors, topics, and GUI plugins interact inside Gazebo Sim.

Students will create a world containing **six boxes**, each equipped with a different sensor, and configure the GUI so that **all sensor data is visible through GUI visualization plugins**.

---

# 1. Objectives

By completing this activity, students will:

- create a custom world file in SDF  
- build a complete GUI layout inside `<gui>`  
- spawn multiple models with different sensors  
- configure each sensor to publish data  
- use GUI plugins to visualize all sensor outputs  
- understand how sensors, topics, and GUI tools integrate  
- validate the simulation visually and functionally  

---

# 2. Requirements

Your world must contain:

- **6 boxes**, each with a different sensor:
  1. IMU  
  2. 2D LiDAR  
  3. RGB camera  
  4. Depth camera  
  5. RGB‑D camera  
  6. GPS  

- A **custom GUI** that includes:
  - 3D View  
  - World Control  
  - World Stats  
  - Image Display  
  - Visualization Capabilities  
  - Marker Manager  
  - Camera Tracking  
  - Select Entities  
  - Entity Tree  
  - Component Inspector  

- All sensor topics must be visible through GUI plugins.

---

# 3. Part A — Create the world structure

Create a new file:

```
sensor_world.sdf
```

Inside it, define:

- physics  
- scene configuration  
- lighting  
- ground plane  

This forms the base of your simulation.

---

# 4. Part B — Add six sensor boxes

Create **six models**, each a simple box with one sensor:

### Box 1 — IMU  
Publishes orientation and acceleration.

### Box 2 — 2D LiDAR  
Publishes laser scans.

### Box 3 — RGB Camera  
Publishes color images.

### Box 4 — Depth Camera  
Publishes depth images.

### Box 5 — RGB‑D Camera  
Publishes both RGB and depth.

### Box 6 — GPS  
Publishes latitude, longitude, altitude.

Each sensor must:

- have a unique name  
- publish to a unique topic  
- be placed at a visible height (e.g., z = 1.0)  

---

# 5. Part C — Build a complete custom GUI

Inside `<gui>`, include at minimum:

- `MinimalScene` (3D view)  
- `WorldControl`  
- `WorldStats`  
- `ImageDisplay`  
- `VisualizationCapabilities`  
- `MarkerManager`  
- `CameraTracking`  
- `SelectEntities`  
- `EntityTree`  
- `ComponentInspector`  

Your GUI must:

- start with the 3D view docked  
- show all visualization tools floating or docked  
- allow the user to inspect entities  
- allow the user to view camera and depth topics  
- allow LiDAR visualization through visualization tools  

---

# 6. Part D — Configure sensor visualization

Students must verify that:

- **ImageDisplay** shows:
  - RGB camera feed  
  - RGB‑D camera RGB feed  
  - Depth camera feed (if supported)  

- **VisualizationCapabilities** shows:
  - LiDAR scan  
  - RGB‑D depth overlay  
  - markers and bounding boxes  

- **MarkerManager** can display markers from sensors (if any)  

- **WorldStats** updates correctly  
- **CameraTracking** can follow any of the six boxes  

---

# 7. Part E — Simulation validation

Run the world and confirm:

- all six boxes appear in the scene  
- all sensors publish data  
- all GUI plugins load without errors  
- all sensor topics are visible in the GUI  
- the world runs at real‑time factor close to 1.0  
- the GUI layout is clean and usable  
---

# Navigation

- [Back to Home](Home)
- [Before: Plugins In Gazebo](plugins_in_gazebo_sim)