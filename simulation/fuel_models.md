# Using Gazebo Fuel Models (Hands‑On)

Gazebo Fuel is the official online repository of models and worlds for Gazebo Sim (Harmonic).  
This chapter teaches how to:

- search for models  
- download them  
- insert them into your own `.sdf` files  
- verify that Gazebo Sim can load them  

This guide avoids internal paths and focuses only on practical usage.

---

## 1. What is Gazebo Fuel?

Fuel is a public library of:

- robots  
- buildings  
- props  
- environments  
- meshes  
- textures  

All models are downloaded on demand and can be used directly in Gazebo Sim.

Fuel website:

```
https://app.gazebosim.org/fuel
```

---

## 2. Downloading a Model from Fuel (GUI Method)

1. Launch Gazebo Sim:

```bash
gz sim
```

2. Open the **Fuel** panel in the GUI.  
3. Search for a model (e.g., “table”, “chair”, “warehouse”).  
4. Click **Download**.  
5. The model becomes available for insertion in the GUI and for use in `.sdf` files.

---

## 3. Downloading a Model from Fuel (Browser Method)

1. Go to:

```
https://app.gazebosim.org/fuel
```

2. Search for a model.  
3. Open it.  
4. Click **Download**.  
5. Extract the ZIP anywhere you prefer.  
6. The model is now available for use in your simulations.

(You will learn later how to register custom model folders in ROS launch files.)

---

## 4. Using a Fuel Model in an SDF File

Fuel models can be included using the `model://` URI:

```xml
<include>
  <uri>model://table</uri>
</include>
```

This works as long as the model has been downloaded.

Example world: `01_fuel_table.sdf`

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="fuel_example">

    <light type="directional" name="sun">
      <direction>-0.5 0.5 -1</direction>
    </light>

    <model name="ground_plane">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <plane><normal>0 0 1</normal><size>100 100</size></plane>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <plane><normal>0 0 1</normal><size>100 100</size></plane>
          </geometry>
        </visual>
      </link>
    </model>

    <include>
      <uri>model://table</uri>
      <pose>0 0 0.75 0 0 0</pose>
    </include>

  </world>
</sdf>
```

Run:

```bash
gz sim 01_fuel_table.sdf
```

---

## 5. Using a Custom Name for a Fuel Model

```xml
<include>
  <uri>model://table</uri>
  <name>my_table</name>
  <pose>1 0 0.75 0 0 0</pose>
</include>
```

---

## 6. Using Multiple Fuel Models

Example: `02_fuel_furniture.sdf`

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="furniture">

    <light type="directional" name="sun">
      <direction>-0.5 0.5 -1</direction>
    </light>

    <model name="ground_plane">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <plane><normal>0 0 1</normal><size>100 100</size></plane>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <plane><normal>0 0 1</normal><size>100 100</size></plane>
          </geometry>
        </visual>
      </link>
    </model>

    <include>
      <uri>model://table</uri>
      <pose>0 0 0.75 0 0 0</pose>
    </include>

    <include>
      <uri>model://chair</uri>
      <pose>1 0 0.5 0 0 0</pose>
    </include>

  </world>
</sdf>
```

Run:

```bash
gz sim 02_fuel_furniture.sdf
```

---

## 7. Troubleshooting Fuel Models

### Model does not appear  
Make sure the model has been downloaded from Fuel.

### Wrong URI  
Fuel model names are case‑sensitive:

```
model://Table   ❌
model://table   ✔️
```

### Missing assets  
Some Fuel models reference external meshes or textures.  
If they fail to load, Gazebo may show a placeholder cube.

---

## 8. Final Exercise

Download any model from Fuel and create a world that includes:

- a ground plane  
- a directional light  
- at least two Fuel models  
- custom poses  
- a meaningful arrangement  

Save it as:

```
03_fuel_scene.sdf
```

Launch it and verify that all models load correctly.
---

# Navigation

- [Back to Home](Home)
- [Before: SdFormat](sdformat_in_depth)
- [Next: Create a world terrain](create_world_and_terrain)