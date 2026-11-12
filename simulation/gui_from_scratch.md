🏠 [Home](Home) › [3 · Gazebo Sim](intro_gazebo_sim) › **GUI from Scratch**

# Creating a Custom GUI World in Gazebo Sim (Harmonic)

This chapter explains step by step how to build a complete custom GUI inside a single SDF world file.  
The goal is to understand how the GUI is structured, what each plugin does, and how to extend the interface with tools.

Everything lives in one file:

```
custom_gui_world.sdf
```

This is the result you will get:

![Custom GUI world](images/gazebo/custom_gui_world.png)

> 💡 If a world has **no** `<gui>` block, Gazebo uses your default layout (`~/.gz/sim/8/gui.config`). Writing the `<gui>` inside the world makes the layout **part of the project**: everyone who opens the world sees the same tools.

---

# 1. World systems required for GUI functionality

Gazebo’s GUI depends on several simulation systems. These must be loaded before the `<gui>` block or many plugins will not work.

```xml
<physics name="fast" type="ignored">
  <max_step_size>0.001</max_step_size>
  <real_time_factor>1.0</real_time_factor>
</physics>

<plugin name="gz::sim::systems::Sensors" filename="gz-sim-sensors-system">
  <render_engine>ogre2</render_engine>
</plugin>

<plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
<plugin filename="gz-sim-user-commands-system" name="gz::sim::systems::UserCommands"/>
<plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>
<plugin filename="gz-sim-contact-system" name="gz::sim::systems::Contact"/>
<plugin name="gz::sim::systems::Imu" filename="gz-sim-imu-system"/>
```

**Explanation:**

- **physics** block: step size 1 ms, real‑time factor 1.0 (`type="ignored"` means "use the engine of the Physics system", DART by default).
- **Physics**: runs the simulation engine.
- **Sensors**: updates rendering sensors (cameras, LiDAR, depth…).  
- **SceneBroadcaster**: sends world updates to the GUI.  
- **UserCommands**: enables GUI actions like spawn/delete.  
- **Contact**: computes collisions.  
- **IMU**: processes IMU sensor data.

---

# 2. Scene configuration

Defines global rendering settings for the world.

```xml
<scene>
  <ambient>1 1 1 1</ambient>
  <background>0.3 0.7 0.9 1</background>
  <shadows>1</shadows>
  <grid>0</grid>
</scene>
```

**Explanation:**

- **ambient**: global ambient light.  
- **background**: background color of the 3D view.  
- **shadows**: enable/disable shadows.  
- **grid**: show/hide the ground grid.

---

# 3. GUI root block

All GUI plugins must be inside `<gui>`.

```xml
<gui fullscreen="0">
  <!-- GUI plugins -->
  ...
</gui>
```

**Explanation:**

- `fullscreen="0"`: GUI starts windowed.  
- Everything related to the GUI (plugins, layout) goes inside this block.

---

# 4. Main 3D view plugin

This is the main viewport where the simulation is rendered.

```xml
<plugin filename="MinimalScene" name="3D View">
  <gz-gui>
    <title>3D View</title>
    <property type="bool" key="showTitleBar">false</property>
    <property type="string" key="state">docked</property>
  </gz-gui>

  <engine>ogre2</engine>
  <scene>scene</scene>
  <ambient_light>0.4 0.4 0.4</ambient_light>
  <background_color>0.8 0.8 0.8</background_color>
  <camera_pose>-2 0 3 0 0.6 0</camera_pose>
  <horizontal_fov>80</horizontal_fov>
  <view_controller>orbit</view_controller>
</plugin>
```

**Explanation:**

- **MinimalScene**: renders the 3D world.  
- **showTitleBar=false**: hides the window frame.  
- **state=docked**: attaches it to the main layout.  
- **camera_pose**: initial camera position.  
- **view_controller=orbit**: orbit-style navigation.

---

# 5. Scene interaction plugins

These plugins add interaction capabilities to the 3D view: context menus, scene management, camera tools, markers, and selection.

```xml
<plugin filename="EntityContextMenuPlugin" name="Entity context menu">
  <gz-gui>
    <property key="state" type="string">floating</property>
    <property key="width" type="double">5</property>
    <property key="height" type="double">5</property>
    <property key="showTitleBar" type="bool">false</property>
  </gz-gui>
</plugin>

<plugin filename="GzSceneManager" name="Scene Manager">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="width" type="double">5</property>
    <property key="height" type="double">5</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
  </gz-gui>
</plugin>

<plugin filename="InteractiveViewControl" name="Interactive view control">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="width" type="double">5</property>
    <property key="height" type="double">5</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
  </gz-gui>
</plugin>

<plugin filename="CameraTracking" name="Camera Tracking">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="width" type="double">5</property>
    <property key="height" type="double">5</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
  </gz-gui>
</plugin>

<plugin filename="MarkerManager" name="Marker manager">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="width" type="double">5</property>
    <property key="height" type="double">5</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
  </gz-gui>
</plugin>

<plugin filename="SelectEntities" name="Select Entities">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="width" type="double">5</property>
    <property key="height" type="double">5</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
  </gz-gui>
</plugin>
```

**Explanation:**

- **EntityContextMenu**: right‑click menus on entities.  
- **GzSceneManager**: scene-level operations (remove, view, etc.).  
- **InteractiveViewControl**: mouse controls for the 3D view.  
- **CameraTracking**: follow and move camera to entities.  
- **MarkerManager**: manage visualization markers.  
- **SelectEntities**: click to select entities in the scene.

---

# 6. Spawning and visualization tools

These plugins add spawning and visualization capabilities.

```xml
<plugin filename="Spawn" name="Spawn Entities">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="width" type="double">5</property>
    <property key="height" type="double">5</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
  </gz-gui>
</plugin>

<plugin filename="VisualizationCapabilities" name="Visualization Capabilities">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="width" type="double">5</property>
    <property key="height" type="double">5</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
  </gz-gui>
</plugin>
```

**Explanation:**

- **Spawn**: spawn entities via GUI, drag and drop.  
- **VisualizationCapabilities**: toggle visualization options (transparent, joints, CoM, etc.).

---

# 7. World control and statistics

These panels control the simulation and show performance and time information.

```xml
<plugin filename="WorldControl" name="World control">
  <gz-gui>
    <title>World control</title>
    <property type="bool" key="showTitleBar">false</property>
    <property type="bool" key="resizable">false</property>
    <property type="double" key="height">72</property>
    <property type="double" key="z">1</property>

    <property type="string" key="state">floating</property>
    <anchors target="3D View">
      <line own="left" target="left"/>
      <line own="bottom" target="bottom"/>
    </anchors>
  </gz-gui>

  <play_pause>true</play_pause>
  <step>true</step>
  <start_paused>true</start_paused>
  <use_event>true</use_event>

</plugin>

<plugin filename="WorldStats" name="World stats">
  <gz-gui>
    <title>World stats</title>
    <property type="bool" key="showTitleBar">false</property>
    <property type="bool" key="resizable">false</property>
    <property type="double" key="height">110</property>
    <property type="double" key="width">290</property>
    <property type="double" key="z">1</property>

    <property type="string" key="state">floating</property>
    <anchors target="3D View">
      <line own="right" target="right"/>
      <line own="bottom" target="bottom"/>
    </anchors>
  </gz-gui>

  <sim_time>true</sim_time>
  <real_time>true</real_time>
  <real_time_factor>true</real_time_factor>
  <iterations>true</iterations>
</plugin>
```

**Explanation:**

- **WorldControl**: play/pause, step, start paused, event-based control.  
- **WorldStats**: simulation time, real time, real-time factor, iterations.  
- **anchors**: position these panels relative to the 3D view.

---

# 8. Shape, light, transform, screenshot, copy/paste tools

These plugins provide quick access to editing tools.

```xml
<plugin filename="Shapes" name="Shapes">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="x" type="double">0</property>
    <property key="y" type="double">0</property>
    <property key="width" type="double">250</property>
    <property key="height" type="double">50</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
    <property key="cardBackground" type="string">#666666</property>
  </gz-gui>
</plugin>

<plugin filename="Lights" name="Lights">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="x" type="double">250</property>
    <property key="y" type="double">0</property>
    <property key="width" type="double">150</property>
    <property key="height" type="double">50</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
    <property key="cardBackground" type="string">#666666</property>
  </gz-gui>
</plugin>

<plugin filename="TransformControl" name="Transform control">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="x" type="double">0</property>
    <property key="y" type="double">50</property>
    <property key="width" type="double">250</property>
    <property key="height" type="double">50</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
    <property key="cardBackground" type="string">#777777</property>
  </gz-gui>
</plugin>

<plugin filename="Screenshot" name="Screenshot">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="x" type="double">250</property>
    <property key="y" type="double">50</property>
    <property key="width" type="double">50</property>
    <property key="height" type="double">50</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
    <property key="cardBackground" type="string">#777777</property>
  </gz-gui>
</plugin>

<plugin filename="CopyPaste" name="CopyPaste">
  <gz-gui>
    <property key="resizable" type="bool">false</property>
    <property key="x" type="double">300</property>
    <property key="y" type="double">50</property>
    <property key="width" type="double">100</property>
    <property key="height" type="double">50</property>
    <property key="state" type="string">floating</property>
    <property key="showTitleBar" type="bool">false</property>
    <property key="cardBackground" type="string">#777777</property>
  </gz-gui>
</plugin>
```

**Explanation:**

- **Shapes**: insert primitive shapes.  
- **Lights**: insert light sources.  
- **TransformControl**: move/rotate entities.  
- **Screenshot**: capture images.  
- **CopyPaste**: duplicate entities.  
- **x, y, width, height, cardBackground**: define position, size, and style of each panel.

---

# 9. Entity tree and inspector

These plugins help inspect and navigate the world’s entities.

```xml
<plugin filename="EntityTree" name="Entity tree">
  <gz-gui>
    <property type="string" key="state">docked_collapsed</property>
  </gz-gui>
</plugin>

<plugin filename="ComponentInspector" name="Component inspector">
  <gz-gui>
    <property type="string" key="state">docked_collapsed</property>
  </gz-gui>
</plugin>
```

**Explanation:**

- **EntityTree**: hierarchical list of entities.  
- **ComponentInspector**: shows components of the selected entity.  
- Both start **collapsed** to reduce clutter.

---

# 10. Teleoperation and image display

These plugins support robot teleoperation and camera visualization.

```xml
<plugin filename="Teleop" name="Teleop">
  <gz-gui>
    <property type="string" key="state">docked_collapsed</property>
  </gz-gui>
  <topic>/model/andino/cmd_vel</topic>
</plugin>

<plugin filename="ImageDisplay" name="Image Display">
  <gz-gui>
    <property key="state" type="string">docked_collapsed</property>
  </gz-gui>
</plugin>
```

**Explanation:**

- **Teleop**: publishes `gz.msgs.Twist` velocity commands to the configured topic. `/model/andino/cmd_vel` is just an example (the Andino robot); for the P3DX of the next module you will use `/cmd_vel`. You can also change the topic from the panel.
- **ImageDisplay**: displays camera topics; starts collapsed.

Other useful GUI plugins you can add the same way (⋮ menu lists all of them):

| Plugin `filename` | Use |
|-------------------|-----|
| `VisualizeLidar` | Draws LiDAR rays/points in the 3D view |
| `TopicViewer` / `TopicEcho` | Browse topics and print messages |
| `ResourceSpawner` | Insert models from Fuel or local folders |
| `ApplyForceTorque` | Push models and apply torques with the mouse |
| `JointPositionController` | Sliders to move the joints of a selected model |
| `Plotting` | Plot any numeric field of a topic over time |

---

# 11. Lighting and ground plane (final world)

At the end of the world, a directional light and a ground plane are defined.

```xml
<light type="directional" name="sun">
  <cast_shadows>true</cast_shadows>
  <pose>0 0 10 0 0 0</pose>
  <diffuse>0.8 0.8 0.8 1</diffuse>
  <specular>0.2 0.2 0.2 1</specular>
  <attenuation>
    <range>1000</range>
    <constant>0.9</constant>
    <linear>0.01</linear>
    <quadratic>0.001</quadratic>
  </attenuation>
  <direction>-0.5 0.1 -0.9</direction>
</light>

<model name="ground_plane">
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
        <ambient>0.8 0.8 0.8 1</ambient>
        <diffuse>0.8 0.8 0.8 1</diffuse>
        <specular>0.8 0.8 0.8 1</specular>
      </material>
    </visual>
  </link>
</model>
```

**Explanation:**

- **sun**: directional light with shadows and attenuation.  
- **ground_plane**: large plane with material properties.

---

# 12. Full SDF file

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="custom_gui_world">

    <physics name="fast" type="ignored">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1.0</real_time_factor>
    </physics>

    <plugin name="gz::sim::systems::Sensors" filename="gz-sim-sensors-system">
      <render_engine>ogre2</render_engine>
    </plugin>

    <plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
    <plugin filename="gz-sim-user-commands-system" name="gz::sim::systems::UserCommands"/>
    <plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>
    <plugin filename="gz-sim-contact-system" name="gz::sim::systems::Contact"/>
    <plugin name="gz::sim::systems::Imu" filename="gz-sim-imu-system"/>

    <scene>
      <ambient>1 1 1 1</ambient>
      <background>0.3 0.7 0.9 1</background>
      <shadows>1</shadows>
      <grid>0</grid>
    </scene>

    <gui fullscreen="0">
      <!-- GUI plugins -->

      <!-- 3D scene -->
      <plugin filename="MinimalScene" name="3D View">
        <gz-gui>
          <title>3D View</title>
          <property type="bool" key="showTitleBar">false</property>
          <property type="string" key="state">docked</property>
        </gz-gui>

        <engine>ogre2</engine>
        <scene>scene</scene>
        <ambient_light>0.4 0.4 0.4</ambient_light>
        <background_color>0.8 0.8 0.8</background_color>
        <camera_pose>-2 0 3 0 0.6 0</camera_pose>
        <horizontal_fov>80</horizontal_fov>
        <view_controller>orbit</view_controller>
      </plugin>

      <!-- Plugins that add functionality to the scene -->
      <plugin filename="EntityContextMenuPlugin" name="Entity context menu">
        <gz-gui>
          <property key="state" type="string">floating</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>
      <plugin filename="GzSceneManager" name="Scene Manager">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>
      <plugin filename="InteractiveViewControl" name="Interactive view control">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>
      <plugin filename="CameraTracking" name="Camera Tracking">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>
      <plugin filename="MarkerManager" name="Marker manager">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>
      <plugin filename="SelectEntities" name="Select Entities">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>

      <plugin filename="Spawn" name="Spawn Entities">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>

      <plugin filename="VisualizationCapabilities" name="Visualization Capabilities">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="width" type="double">5</property>
          <property key="height" type="double">5</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
        </gz-gui>
      </plugin>

      <!-- World control -->
      <plugin filename="WorldControl" name="World control">
        <gz-gui>
          <title>World control</title>
          <property type="bool" key="showTitleBar">false</property>
          <property type="bool" key="resizable">false</property>
          <property type="double" key="height">72</property>
          <property type="double" key="z">1</property>

          <property type="string" key="state">floating</property>
          <anchors target="3D View">
            <line own="left" target="left"/>
            <line own="bottom" target="bottom"/>
          </anchors>
        </gz-gui>

        <play_pause>true</play_pause>
        <step>true</step>
        <start_paused>true</start_paused>
        <use_event>true</use_event>

      </plugin>

      <!-- World statistics -->
      <plugin filename="WorldStats" name="World stats">
        <gz-gui>
          <title>World stats</title>
          <property type="bool" key="showTitleBar">false</property>
          <property type="bool" key="resizable">false</property>
          <property type="double" key="height">110</property>
          <property type="double" key="width">290</property>
          <property type="double" key="z">1</property>

          <property type="string" key="state">floating</property>
          <anchors target="3D View">
            <line own="right" target="right"/>
            <line own="bottom" target="bottom"/>
          </anchors>
        </gz-gui>

        <sim_time>true</sim_time>
        <real_time>true</real_time>
        <real_time_factor>true</real_time_factor>
        <iterations>true</iterations>
      </plugin>

      <!-- Insert simple shapes -->
      <plugin filename="Shapes" name="Shapes">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="x" type="double">0</property>
          <property key="y" type="double">0</property>
          <property key="width" type="double">250</property>
          <property key="height" type="double">50</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
          <property key="cardBackground" type="string">#666666</property>
        </gz-gui>
      </plugin>

      <!-- Insert lights -->
      <plugin filename="Lights" name="Lights">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="x" type="double">250</property>
          <property key="y" type="double">0</property>
          <property key="width" type="double">150</property>
          <property key="height" type="double">50</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
          <property key="cardBackground" type="string">#666666</property>
        </gz-gui>
      </plugin>

      <!-- Translate / rotate -->
      <plugin filename="TransformControl" name="Transform control">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="x" type="double">0</property>
          <property key="y" type="double">50</property>
          <property key="width" type="double">250</property>
          <property key="height" type="double">50</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
          <property key="cardBackground" type="string">#777777</property>
        </gz-gui>
      </plugin>

      <!-- Screenshot -->
      <plugin filename="Screenshot" name="Screenshot">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="x" type="double">250</property>
          <property key="y" type="double">50</property>
          <property key="width" type="double">50</property>
          <property key="height" type="double">50</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
          <property key="cardBackground" type="string">#777777</property>
        </gz-gui>
      </plugin>

      <!-- Copy/Paste -->
      <plugin filename="CopyPaste" name="CopyPaste">
        <gz-gui>
          <property key="resizable" type="bool">false</property>
          <property key="x" type="double">300</property>
          <property key="y" type="double">50</property>
          <property key="width" type="double">100</property>
          <property key="height" type="double">50</property>
          <property key="state" type="string">floating</property>
          <property key="showTitleBar" type="bool">false</property>
          <property key="cardBackground" type="string">#777777</property>
        </gz-gui>
      </plugin>

      <!-- Entity tree -->
      <plugin filename="EntityTree" name="Entity tree">
        <gz-gui>
          <property type="string" key="state">docked_collapsed</property>
        </gz-gui>
      </plugin>

      <!-- Inspector -->
      <plugin filename="ComponentInspector" name="Component inspector">
        <gz-gui>
          <property type="string" key="state">docked_collapsed</property>
        </gz-gui>
      </plugin>

      <!-- Teleop -->
      <plugin filename="Teleop" name="Teleop">
          <gz-gui>
              <property type="string" key="state">docked_collapsed</property>
          </gz-gui>
          <topic>/model/andino/cmd_vel</topic>
      </plugin>

      <!-- Image of the Camera display -->
      <plugin filename="ImageDisplay" name="Image Display">
          <gz-gui>
              <property key="state" type="string">docked_collapsed</property>
          </gz-gui>
      </plugin>
    </gui>

    <light type="directional" name="sun">
            <cast_shadows>true</cast_shadows>
            <pose>0 0 10 0 0 0</pose>
            <diffuse>0.8 0.8 0.8 1</diffuse>
            <specular>0.2 0.2 0.2 1</specular>
            <attenuation>
                <range>1000</range>
                <constant>0.9</constant>
                <linear>0.01</linear>
                <quadratic>0.001</quadratic>
            </attenuation>
            <direction>-0.5 0.1 -0.9</direction>
        </light>

        <model name="ground_plane">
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
                    <ambient>0.8 0.8 0.8 1</ambient>
                    <diffuse>0.8 0.8 0.8 1</diffuse>
                    <specular>0.8 0.8 0.8 1</specular>
                </material>
                </visual>
            </link>
        </model>
  </world>
</sdf>
```

Run it:

```bash
gz sim custom_gui_world.sdf
```

✅ **Checkpoint** — the world starts **paused** (`start_paused`), with the shapes/lights toolbar at the top left, play controls at the bottom left, the RTF at the bottom right and four collapsed panels on the right (Entity tree, Component inspector, Teleop, Image display).

> 💡 Experiment: change `<background_color>`, set `<start_paused>false</start_paused>`, remove the `Shapes` plugin and reload. Each plugin is independent.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Sensor Noise](sensors_noise_in_gazebo_sim) | [3 · Gazebo Sim](intro_gazebo_sim) | [Plugins & Summary](plugins_in_gazebo_sim) |
