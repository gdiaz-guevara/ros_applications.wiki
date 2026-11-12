🏠 [Home](Home) › [3 · Gazebo Sim](intro_gazebo_sim) › **Fuel Models**

# Using Gazebo Fuel Models (Hands‑On)

**Gazebo Fuel** (https://app.gazebosim.org/fuel) is the official online library of models and worlds: furniture, robots, buildings, terrains, people… In this chapter you will:

- browse Fuel and copy a model URL
- include models in your `.sdf` worlds **directly from the URL**
- download models for offline use and load them with `model://`
- insert models from the GUI

---

## 1. Two ways to reference a model

| Method | `<uri>` example | When to use |
|--------|-----------------|-------------|
| **Fuel URL** | `https://fuel.gazebosim.org/1.0/OpenRobotics/models/Table` | Easiest. Downloaded automatically the first time (needs internet once), then cached in `~/.gz/fuel/` |
| **`model://` + local folder** | `model://turtlebot3_world` | Your own models, or Fuel models you copied into your project. The folder must be in `GZ_SIM_RESOURCE_PATH` |

> ⚠️ `model://table` does **not** search Fuel. It only searches local folders listed in `GZ_SIM_RESOURCE_PATH`. If the model is not there you get *"Unable to find uri[model://table]"* and the world loads without it.

---

## 2. Find a model and copy its URL

1. Open https://app.gazebosim.org/fuel/models
2. Search, e.g., **"Table"** (owner *OpenRobotics*)
3. Open it and copy the URL shown in the **SDF snippet** (`<include><uri>…</uri></include>`)

The URL always has the form:

```text
https://fuel.gazebosim.org/1.0/<Owner>/models/<Model Name>
```

Spaces in the name are allowed (e.g., `.../models/Office Chair`).

---

## 3. A world with a Fuel model

Create `01_fuel_table.sdf`:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="fuel_example">

    <light type="directional" name="sun">
      <cast_shadows>true</cast_shadows>
      <pose>0 0 10 0 0 0</pose>
      <diffuse>1 1 1 1</diffuse>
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
          <material>
            <ambient>0.8 0.8 0.8 1</ambient>
            <diffuse>0.8 0.8 0.8 1</diffuse>
          </material>
        </visual>
      </link>
    </model>

    <include>
      <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Table</uri>
      <pose>0 0 0 0 0 0</pose>
    </include>

  </world>
</sdf>
```

```bash
gz sim -r 01_fuel_table.sdf
```

✅ **Checkpoint** — the first launch takes a few seconds (download), then a table appears. Close and reopen: now it loads instantly from `~/.gz/fuel/`.

> 💡 Fuel models have their origin **on the floor**, so `z = 0` places them standing on the ground.

---

## 4. Custom names and several copies

Each `<include>` creates a model. If you include the same model twice you **must** give them different names:

```xml
<include>
  <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Table</uri>
  <name>table_1</name>
  <pose>0 0 0 0 0 0</pose>
</include>

<include>
  <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Table</uri>
  <name>table_2</name>
  <pose>2 0 0 0 0 1.57</pose>
</include>
```

---

## 5. Several Fuel models

Create `02_fuel_furniture.sdf` (same light and ground as above) with:

```xml
    <include>
      <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Table</uri>
      <pose>0 0 0 0 0 0</pose>
    </include>

    <include>
      <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Office Chair</uri>
      <pose>-0.9 0 0 0 0 0</pose>
    </include>

    <include>
      <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Coke</uri>
      <pose>0 0 1.02 0 0 0</pose>
    </include>

    <include>
      <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Construction Cone</uri>
      <pose>1.5 1.5 0 0 0 0</pose>
    </include>
```

The Coke can is placed on top of the table (≈ 1 m high) — press ▶ and check that it stays there.

---

## 6. Offline use: download + `model://`

For the classroom (or any computer without internet) download the models once:

```bash
gz fuel download -u "https://fuel.gazebosim.org/1.0/OpenRobotics/models/Table"
```

To keep models **inside your project**, copy the cached folder and tell Gazebo where to look:

```bash
mkdir -p ~/gz_ws/models
cp -r ~/.gz/fuel/fuel.gazebosim.org/openrobotics/models/table/1 ~/gz_ws/models/table
export GZ_SIM_RESOURCE_PATH=$GZ_SIM_RESOURCE_PATH:~/gz_ws/models
```

Now `<uri>model://table</uri>` works. A local model folder always contains:

```text
table/
├── model.config     ← name, author, description
├── model.sdf        ← the model itself
└── meshes/, materials/ …
```

> 💡 In the [ROS 2 ↔ Gazebo](ros_gz_bridge) module the launch file sets `GZ_SIM_RESOURCE_PATH` automatically to `p3dx_gazebo/models`, which is how `model://turtlebot3_world` is found.

---

## 7. Inserting models from the GUI

1. Open any world, click the **⋮** menu (top right) → **Resource Spawner**.
2. In *Fuel resources*, choose an owner (e.g., *openrobotics*) and search.
3. Click the model and then click in the 3D view to place it.

This is great for exploring, but the model is **not saved** in your `.sdf` — write the `<include>` by hand for permanent worlds.

---

## 8. Troubleshooting

| Problem | Cause / fix |
|---------|-------------|
| `Unable to find uri[model://...]` | The folder is not in `GZ_SIM_RESOURCE_PATH`, or the name differs from the folder name |
| Long freeze at startup | First download of a big model (e.g., *Sonoma Raceway* ~100 MB). Be patient or pre‑download with `gz fuel download` |
| `Fuel: ... failed` | No internet / proxy. Use the offline method |
| Two models with the same name | Add `<name>` to each `<include>` |

---

## 9. Final exercise

Create `03_fuel_scene.sdf` with a **meaningful scene** (e.g., an office, a parking lot, a kitchen) containing:

- a ground plane and a directional light
- at least **four** Fuel models, **two of them repeated** with different names
- custom poses so that nothing intersects

Then make the scene **offline**: download its models, copy them to `~/gz_ws/models` and replace the URLs by `model://` URIs. Verify it loads with the network disconnected.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [SDFormat](sdformat_in_depth) | [3 · Gazebo Sim](intro_gazebo_sim) | [Worlds & Terrain](create_world_and_terrain) |
