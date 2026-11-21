🏠 [Home](Home) › **7 · Parameters**

# 7 · Parameters

## 1. What is a parameter?

A **parameter** is a **setting of a node** that can be changed **from outside**, without editing the code: the robot name, a speed limit, the serial port of an Arduino…

Each parameter has a **name**, a **type** and a **value**:

| Name | Type | Value |
|------|------|-------|
| `robot_name` | string | `'baxter'` |
| `battery_level` | double | `100.0` |
| `is_active` | bool | `True` |
| `period` | double | `1.0` |

**Why?** With hard‑coded values, every robot needs its own copy of the code. With parameters, the **same program** runs on every robot and you only change the settings — at start‑up or even while it runs.

---

## 2. The three moves: declare, read, change

```mermaid
flowchart LR
    D["1. declare<br/>node.declare_parameter('robot_name', 'baxter')"] --> R["2. read<br/>node.get_parameter('robot_name').value"]
    C["3. change from outside<br/>-p robot_name:=wall-e<br/>ros2 param set …<br/>YAML file / launch file"] --> R
```

### 2.1 Declare

```python
node.declare_parameter('robot_name', 'baxter')
node.declare_parameter('battery_level', 100.0)
node.declare_parameter('is_active', True)
```

The **default value also fixes the type**: `100.0` makes `battery_level` a `double`, so `ros2 param set … battery_level 20` (an integer) is rejected. Write `20.0`.

> ⚠️ Always **declare before reading**. Reading or setting a parameter that was never declared raises `ParameterNotDeclaredException`.

### 2.2 Read

```python
name = node.get_parameter('robot_name').value
```

Read it **once in `main()`** for settings that never change (like the timer period), or **inside the callback** every time, so a change made while the node runs is used immediately.

---

## 3. Example: a configurable `RobotStatus` publisher

The publisher of [module 6](custom) had the values written in the code. Now they are parameters. Create `ras_topics/ras_topics/robot_status_params.py`:

<!-- code: ras_topics/ras_topics/robot_status_params.py -->
```python
import rclpy
from rclpy.executors import ExternalShutdownException
from ras_custom_interface.msg import RobotStatus

node = None
pub = None


def timer_callback():
    global node, pub
    msg = RobotStatus()
    # Read the parameters EVERY time: if someone changes them, the next message changes too
    msg.name = node.get_parameter('robot_name').value
    msg.battery_level = node.get_parameter('battery_level').value
    msg.is_active = node.get_parameter('is_active').value
    pub.publish(msg)
    node.get_logger().info(
        f'{msg.name}: battery {msg.battery_level:.1f} %, active = {msg.is_active}')


def main():
    global node, pub
    rclpy.init()
    node = rclpy.create_node('robot_status_params')

    # 1. Declare every parameter with its default value (and therefore its type)
    node.declare_parameter('robot_name', 'baxter')
    node.declare_parameter('battery_level', 100.0)
    node.declare_parameter('is_active', True)
    node.declare_parameter('period', 1.0)

    pub = node.create_publisher(RobotStatus, 'robot_status', 10)

    # 2. Read a parameter once, at start-up
    period = node.get_parameter('period').value
    node.create_timer(period, timer_callback)

    try:
        rclpy.spin(node)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass

    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

Register it in `ras_topics/setup.py`:

```python
            'robot_status_params = ras_topics.robot_status_params:main',
```

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select ras_topics
source install/setup.bash
```

---

## 4. Change parameters from outside

### 4.1 When starting the node: `-p`

```bash
ros2 run ras_topics robot_status_params --ros-args -p robot_name:=wall-e -p period:=0.5
```

```text
[INFO] [...] [robot_status_params]: wall-e: battery 100.0 %, active = True
```

### 4.2 While the node runs: `ros2 param`

In another terminal:

```bash
ros2 param list /robot_status_params
ros2 param get /robot_status_params robot_name
ros2 param set /robot_status_params battery_level 12.5
```

```text
String value is: wall-e
Set parameter successful
```

The publisher immediately prints `wall-e: battery 12.5 %` because the callback reads the parameters every time.

> 💡 `period` is read only once (in `main()`), so changing it while the node runs has **no effect**. Try it and explain why.

### 4.3 From a YAML file

Save all the current values:

```bash
ros2 param dump /robot_status_params > my_robot.yaml
```

Or write the file yourself (`my_robot.yaml`):

```yaml
robot_status_params:          # node name
  ros__parameters:            # always this line (two underscores)
    robot_name: "r2d2"
    battery_level: 75.0
```

and start the node with it:

```bash
ros2 run ras_topics robot_status_params --ros-args --params-file my_robot.yaml
```

```text
[INFO] [...] [robot_status_params]: r2d2: battery 75.0 %, active = True
```

### 4.4 From a launch file

Launch files ([next module](launch)) can set parameters for many nodes at once — the most common way in real robots.

---

## 5. Optional: limits and description

A **descriptor** documents a parameter and can restrict its values:

```python
from rcl_interfaces.msg import ParameterDescriptor, FloatingPointRange

desc = ParameterDescriptor(
    description='Battery level in percent',
    floating_point_range=[FloatingPointRange(from_value=0.0, to_value=100.0, step=0.0)])
node.declare_parameter('battery_level', 100.0, desc)
```

```bash
ros2 param set /robot_status_params battery_level 150.0
# Setting parameter failed: Parameter battery_level out of range Min: 0.0, Max: 100.0, value: 150.0
ros2 param describe /robot_status_params battery_level
```

(For integer parameters use `IntegerRange`.)

---

## 6. Changing parameters from the code (rarely needed)

```python
from rclpy.parameter import Parameter

node.set_parameters([Parameter('battery_level', Parameter.Type.DOUBLE, 50.0)])
```

Usually you do **not** need this: parameters exist precisely so that **someone outside** can change them. If the code itself overwrites a parameter in every callback, `ros2 param set` stops working.

---

## 7. Common problems

| Problem | Cause → fix |
|---------|-------------|
| `ParameterNotDeclaredException` | You read or set a parameter before `declare_parameter` (or with a typo in the name) |
| `Setting parameter failed: Wrong parameter type` | The new value has another type than the default: write `20.0` for a double, `true`/`false` for a bool |
| `ros2 param set` works but nothing changes | The code reads the parameter only once at start‑up, or overwrites it with `set_parameters` |
| The YAML file is ignored | The first line must be the **node name** (`ros2 node list`, without `/`), the second `ros__parameters:` |

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Custom Interfaces](custom) | [7 · Parameters](parameter) | [Launch Files](launch) |
