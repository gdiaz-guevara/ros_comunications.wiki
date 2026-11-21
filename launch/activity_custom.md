🏠 [Home](Home) › [8 · Launch Files](launch) › **📝 Integration Activity**

# 📝 Activity 8 — Integration: a Sensor Alarm System

Combine **everything** from modules 3 to 8 — topics, services, timers, custom interfaces, parameters and launch files — in one small system:

```mermaid
flowchart LR
    S["sensor_node<br/>(timer)"] -- "/sensor_reading<br/>my_interfaces/msg/SensorReading" --> M["monitor_node<br/>param: current_threshold"]
    C["ros2 service call<br/>(or a client)"] -- "/set_threshold<br/>my_interfaces/srv/SetThreshold" --> M
    M -. "⚠️ ALERT log" .-> U["terminal"]
```

A **sensor** publishes readings; a **monitor** raises an alert when a reading is above a **threshold**. The threshold is a **parameter**, and it can also be changed with a **service**.

---

## Part 1 — Custom interface package

Create an `ament_cmake` package `my_interfaces` (follow [module 6](custom)) with:

**`msg/SensorReading.msg`**

```text
float32 value
string unit
```

**`srv/SetThreshold.srv`**

```text
float32 threshold
---
bool success
```

✅ `ros2 interface show my_interfaces/msg/SensorReading` and `ros2 interface show my_interfaces/srv/SetThreshold` show your fields.

---

## Part 2 — `sensor_node` (publisher + timer + parameters)

In a Python package (for example `alarm_system`, depending on `rclpy` and `my_interfaces`):

1. A **timer** publishes a `SensorReading` on `/sensor_reading` every `period` seconds.
2. The value simulates a sensor: for example a temperature that goes up and down (`20 + 10 * math.sin(t)`) or `random.uniform(...)`.
3. Parameters: `period` (default `1.0`) and `unit` (default `'C'`).

✅ `ros2 topic echo /sensor_reading` shows the readings; `ros2 topic hz /sensor_reading` matches `period`.

---

## Part 3 — `monitor_node` (subscriber + service server + parameter)

1. Declares the parameter `current_threshold` (default `25.0`).
2. **Subscribes** to `/sensor_reading`: when `value > current_threshold`, logs a warning:
   `⚠️ ALERT: 27.3 C > 25.0 C` (use `node.get_logger().warn(...)`).
3. Offers the **service** `/set_threshold` (`SetThreshold`): it stores the new threshold **in the parameter** and answers `success = True`. If the requested threshold is negative, it answers `success = False` and does not change it.

💡 Inside the service callback, update the parameter with `node.set_parameters([Parameter('current_threshold', Parameter.Type.DOUBLE, float(request.threshold))])` ([module 7 § 6](parameter#6-changing-parameters-from-the-code-rarely-needed)). This way `ros2 param get` also shows the new value.

---

## Part 4 — Launch file

Write `alarm.launch.py` that starts **both nodes** and:

1. Sets the initial `current_threshold` of the monitor.
2. Sets the `period` and `unit` of the sensor.
3. Loads the parameters of **one** of the nodes from a YAML file in `config/`.
4. Bonus: start **two sensors** in different namespaces (`/room1`, `/room2`), each with its own monitor and threshold.

---

## Part 5 — Test and demonstrate

```bash
ros2 launch alarm_system alarm.launch.py
ros2 topic echo /sensor_reading
ros2 param get /monitor_node current_threshold
ros2 service call /set_threshold my_interfaces/srv/SetThreshold "{threshold: 28.0}"
ros2 param get /monitor_node current_threshold          # → 28.0
ros2 param set /monitor_node current_threshold 22.0     # also works: why?
```

Show that the alerts start/stop when you change the threshold, both with the service and with `ros2 param set`.

---

## Deliverables

- The two packages (`my_interfaces` and `alarm_system`).
- A short video (≤ 3 min) or screenshots of Part 5, plus `rqt_graph`.
- Answer: *what is the difference between changing the threshold with the service and with `ros2 param set`? When would you prefer each one?*

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Launch Files](launch) | [8 · Launch Files](launch) | [Getting Started](platformio_intro) |
