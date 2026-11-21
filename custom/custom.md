🏠 [Home](Home) › **6 · Custom Interfaces**

# 6 · Custom Messages and Services

## 1. What are interfaces?

An **interface** is the *contract* that says which fields travel between two nodes. There are three kinds:

| Kind | File | Used by | Example |
|------|------|---------|---------|
| **Message** | `.msg` | Topics | `std_msgs/msg/String` |
| **Service** | `.srv` | Services | `example_interfaces/srv/AddTwoInts` |
| **Action** | `.action` | Actions (not in this course) | `turtlesim/action/RotateAbsolute` |

### Why create your own?

The standard types do not always fit. To send the state of a robot (name + battery + active) you could use three topics… or **one message with three fields**:

```text
# RobotStatus.msg
string name
float32 battery_level
bool is_active
```

Your own interfaces describe exactly what your system needs and keep related data together.

### Field types you can use

| Type | Python value | Example |
|------|--------------|---------|
| `bool` | `True` / `False` | `bool is_active` |
| `int32`, `int64`, `uint8`… | `int` | `int64 a` |
| `float32`, `float64` | `float` (always write `1.0`, not `1`) | `float32 battery_level` |
| `string` | `str` | `string name` |
| Another message | that message | `geometry_msgs/Vector3 velocity` |
| Arrays | `list` | `float32[] readings`, `int32[3] rgb` |

> ⚠️ **Names:** the file name must be **CamelCase** (`RobotStatus.msg`, `AddThreeInts.srv`) and the field names **lowercase_with_underscores** (`battery_level`). Other names fail when building.

---

## 2. Create the interface package

Interfaces are built with **CMake**, so they need their own `ament_cmake` package:

```bash
cd ~/ras_ws/src
ros2 pkg create ras_custom_interface --build-type ament_cmake --license Apache-2.0
cd ras_custom_interface
mkdir msg srv
rm -rf include src           # an interface package has no C++ code
```

Create the two files:

**`msg/RobotStatus.msg`**

<!-- code: ras_custom_interface/msg/RobotStatus.msg -->
```text
string name
float32 battery_level
bool is_active
```

**`srv/AddThreeInts.srv`**

<!-- code: ras_custom_interface/srv/AddThreeInts.srv -->
```text
int64 a
int64 b
int64 c 
---
int64 sum
```

```text
ras_ws/src/ras_custom_interface/
├── CMakeLists.txt
├── package.xml
├── msg/
│   └── RobotStatus.msg
└── srv/
    └── AddThreeInts.srv
```

---

## 3. Configure `CMakeLists.txt` and `package.xml`

Replace the content of **`CMakeLists.txt`** with:

<!-- code: ras_custom_interface/CMakeLists.txt -->
```cmake
cmake_minimum_required(VERSION 3.8)
project(ras_custom_interface)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/RobotStatus.msg"
  "srv/AddThreeInts.srv"
)

ament_package()
```

`rosidl_generate_interfaces` is the line that turns your `.msg` and `.srv` files into Python (and C++) code. **Every new interface file must be added to that list.**

In **`package.xml`**, add these lines after `<buildtool_depend>ament_cmake</buildtool_depend>`:

```xml
  <buildtool_depend>rosidl_default_generators</buildtool_depend>
  <exec_depend>rosidl_default_runtime</exec_depend>
  <member_of_group>rosidl_interface_packages</member_of_group>
```

<details>
<summary>Full <code>package.xml</code></summary>

<!-- code: ras_custom_interface/package.xml -->
```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>ras_custom_interface</name>
  <version>0.0.0</version>
  <description>Custom messages and services of the ROS 2 Communications course</description>
  <maintainer email="gabrieldiaz85@hotmail.com">gabriel</maintainer>
  <license>Apache-2.0</license>

  <buildtool_depend>ament_cmake</buildtool_depend>
  <buildtool_depend>rosidl_default_generators</buildtool_depend>

  <exec_depend>rosidl_default_runtime</exec_depend>

  <member_of_group>rosidl_interface_packages</member_of_group>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

</details>

---

## 4. Build and check

```bash
cd ~/ras_ws
colcon build --packages-select ras_custom_interface
source install/setup.bash
ros2 interface show ras_custom_interface/msg/RobotStatus
ros2 interface show ras_custom_interface/srv/AddThreeInts
```

✅ **Checkpoint**

```text
string name
float32 battery_level
bool is_active
int64 a
int64 b
int64 c
---
int64 sum
```

---

## 5. Use the message in a topic

### 5.1 Add the dependency

`ras_topics` now uses a type from `ras_custom_interface`. Add it to **`ras_topics/package.xml`**:

```xml
  <depend>ras_custom_interface</depend>
```

### 5.2 Publisher — `ras_topics/ras_topics/robot_status_publisher.py`

<!-- code: ras_topics/ras_topics/robot_status_publisher.py -->
```python
import rclpy
from rclpy.executors import ExternalShutdownException
from ras_custom_interface.msg import RobotStatus    # our own message

node = None
pub = None


def timer_callback():
    global node, pub
    msg = RobotStatus()
    msg.name = 'baxter'
    msg.battery_level = 50.5
    msg.is_active = True
    pub.publish(msg)
    node.get_logger().info(f'Published status of {msg.name}')


def main():
    global node, pub
    rclpy.init()
    node = rclpy.create_node('robot_status_publisher')
    pub = node.create_publisher(RobotStatus, 'robot_status', 10)
    node.create_timer(1.0, timer_callback)

    try:
        rclpy.spin(node)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass

    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

The import follows the same pattern as always: `from <package>.msg import <Type>`.

### 5.3 Subscriber — `ras_topics/ras_topics/robot_status_subscriber.py`

<!-- code: ras_topics/ras_topics/robot_status_subscriber.py -->
```python
import rclpy
from rclpy.executors import ExternalShutdownException
from ras_custom_interface.msg import RobotStatus

node = None


def status_callback(msg):
    global node
    state = 'ACTIVE' if msg.is_active else 'inactive'
    node.get_logger().info(
        f'{msg.name}: battery {msg.battery_level:.1f} %, {state}')


def main():
    global node
    rclpy.init()
    node = rclpy.create_node('robot_status_subscriber')
    node.create_subscription(RobotStatus, 'robot_status', status_callback, 10)

    try:
        rclpy.spin(node)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass

    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

### 5.4 Register, build, run

Add to `console_scripts` in `ras_topics/setup.py`:

```python
            'robot_status_publisher = ras_topics.robot_status_publisher:main',
            'robot_status_subscriber = ras_topics.robot_status_subscriber:main',
```

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select ras_custom_interface ras_topics
source install/setup.bash
ros2 run ras_topics robot_status_publisher       # terminal 1
ros2 run ras_topics robot_status_subscriber      # terminal 2
```

```text
[INFO] [...] [robot_status_subscriber]: baxter: battery 50.5 %, ACTIVE
```

```bash
ros2 topic echo /robot_status                    # terminal 3
```

```text
name: baxter
battery_level: 50.5
is_active: true
---
```

---

## 6. Use the service in a server and a client

Add `<depend>ras_custom_interface</depend>` to **`ras_services/package.xml`** too.

**Server** — `ras_services/ras_services/add_three_server.py`:

<!-- code: ras_services/ras_services/add_three_server.py -->
```python
import rclpy
from rclpy.executors import ExternalShutdownException
from ras_custom_interface.srv import AddThreeInts    # our own service

node = None


def add_three_ints_callback(request, response):
    global node
    response.sum = request.a + request.b + request.c
    node.get_logger().info(
        f'Request: {request.a} + {request.b} + {request.c} = {response.sum}')
    return response


def main():
    global node
    rclpy.init()
    node = rclpy.create_node('add_three_ints_server')
    node.create_service(AddThreeInts, 'add_three_ints', add_three_ints_callback)
    node.get_logger().info('Service server ready: /add_three_ints')

    try:
        rclpy.spin(node)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass

    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

**Client** — `ras_services/ras_services/add_three_client.py`:

<!-- code: ras_services/ras_services/add_three_client.py -->
```python
import sys

import rclpy
from ras_custom_interface.srv import AddThreeInts


def main():
    if len(sys.argv) != 4:
        print('Usage: ros2 run ras_services add_three_client A B C')
        return

    rclpy.init()
    node = rclpy.create_node('add_three_ints_client')
    client = node.create_client(AddThreeInts, 'add_three_ints')

    if not client.wait_for_service(timeout_sec=5.0):
        node.get_logger().error(
            'Service /add_three_ints not available. Is add_three_server running?')
        node.destroy_node()
        rclpy.try_shutdown()
        return

    request = AddThreeInts.Request()
    request.a = int(sys.argv[1])
    request.b = int(sys.argv[2])
    request.c = int(sys.argv[3])

    future = client.call_async(request)
    rclpy.spin_until_future_complete(node, future)

    response = future.result()
    if response is not None:
        node.get_logger().info(
            f'Result: {request.a} + {request.b} + {request.c} = {response.sum}')
    else:
        node.get_logger().error('Service call failed')

    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

Register them in `ras_services/setup.py`:

```python
            'add_three_server = ras_services.add_three_server:main',
            'add_three_client = ras_services.add_three_client:main',
```

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select ras_custom_interface ras_services
source install/setup.bash
ros2 run ras_services add_three_server            # terminal 1
ros2 run ras_services add_three_client 1 2 3      # terminal 2 → Result: 1 + 2 + 3 = 6
```

---

## 7. Common problems

| Problem | Cause → fix |
|---------|-------------|
| `ModuleNotFoundError: No module named 'ras_custom_interface'` | Build the interface package and **source** again. Also add `<depend>ras_custom_interface</depend>` to the package that imports it |
| `Unknown type` / `interface show` fails | The file is not listed in `rosidl_generate_interfaces`, or the package was not rebuilt |
| Build error about the name | File names must be CamelCase; field names lowercase_with_underscores |
| The node dies when publishing with `...convert_from_py: Assertion 'PyUnicode_Check(field)' failed` | A field has a value of the wrong type (for example a number in a `string` field: `msg.name = 5`). Use `str(...)`, `float(...)`, `int(...)` |
| You changed the `.msg` but nothing changed | Rebuild the interface package **and** the packages that use it |

Next: make the values of `RobotStatus` configurable with **[Parameters](parameter)**.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Timers](timer) | [6 · Custom Interfaces](custom) | [Parameters](parameter) |
