🏠 [Home](Home) › [1 · TF2](Introduction-to-TF2) › **TF2 Summary**

# TF2 Summary

You have completed the TF2 module. 🎉

> Robots are not described by a single coordinate system.
> They are described by a **tree of frames** that tells how every part relates to every other part.

---

## 1. What you built

```mermaid
flowchart TD
    world -- "dynamic: turtle_tf2_broadcaster" --> turtle1
    world -- "dynamic: turtle_tf2_broadcaster" --> turtle2
    world -- "static: static_turtle_tf2_broadcaster" --> mystaticturtle
    turtle1 -- "static: camera_link_broadcaster" --> camera_link
    camera_link -- "dynamic (timer): camera_optical_broadcaster" --> camera_optical_frame
```

| Node | Type | Lesson |
|------|------|--------|
| `static_turtle_tf2_broadcaster` | Static | Publish once on `/tf_static`; arguments from the command line |
| `turtle_tf2_broadcaster` | Dynamic (event‑driven) | Re‑publish on every incoming message |
| `turtle_tf2_listener` | Listener | `Buffer` + `TransformListener` + `lookup_transform` → control |
| `camera_link_broadcaster` | Static | A static frame moves in the world if its parent moves |
| `camera_optical_broadcaster` | Dynamic (timer‑driven) | Use `create_timer` + `spin`, never `rate.sleep()` loops |

---

## 2. Cheat sheet

```python
# --- Broadcasting -------------------------------------------------
from tf2_ros import TransformBroadcaster                                   # dynamic → /tf
from tf2_ros.static_transform_broadcaster import StaticTransformBroadcaster # static  → /tf_static
t = TransformStamped()
t.header.stamp = node.get_clock().now().to_msg()
t.header.frame_id = 'parent'
t.child_frame_id = 'child'
broadcaster.sendTransform(t)

# --- Listening ----------------------------------------------------
from tf2_ros.buffer import Buffer
from tf2_ros.transform_listener import TransformListener
tf_buffer = Buffer()
TransformListener(tf_buffer, node)
t = tf_buffer.lookup_transform('target', 'source', rclpy.time.Time())  # latest
```

```bash
ros2 run tf2_ros tf2_echo <parent> <child>   # print one transform
ros2 run tf2_tools view_frames               # PDF of the whole tree
ros2 run tf2_ros tf2_monitor                 # rates and delays
ros2 topic echo /tf_static                   # raw static transforms
```

---

## 3. Common mistakes

| Symptom | Cause | Fix |
|---------|-------|-----|
| `"world" passed to lookupTransform argument target_frame does not exist` | Nobody publishes that frame yet | Start the broadcaster; check names with `view_frames` |
| Frame appears and disappears in RViz | Dynamic transform published too slowly / stopped | Check the rate with `tf2_monitor` |
| Node publishes once and then freezes | `while … rate.sleep()` without spinning | Use `create_timer` + `rclpy.spin` |
| `TF_REPEATED_DATA` / two parents | Two nodes publish the same child frame | A frame must have exactly **one** parent |
| Static node dies when started from a launch file | Arguments missing, or `--ros-args` counted as arguments | Pass `arguments=[...]` and use `remove_ros_args` |

---

## 4. Why it matters for the rest of the course

| Next module | How TF2 is used |
|-------------|-----------------|
| URDF | `robot_state_publisher` publishes the TF of every robot joint for you |
| Gazebo + bridge | The simulator publishes `odom → base_link` |
| SLAM | SLAM Toolbox publishes `map → odom` |
| Nav2 | Planners and costmaps transform sensor data between `map`, `odom` and `base_link` |
| Outdoor navigation | Two EKFs publish `odom → base_link` and `map → odom` from GPS + IMU |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Adding a Dynamic Frame](Dynamic-Frame) | [1 · TF2](Introduction-to-TF2) | [📝 TF2 Activity](TF2-Activity) |
