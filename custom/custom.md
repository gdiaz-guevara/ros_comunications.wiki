## Custom Messages and Services (Interfaces)

### 🧩 What Are Interfaces in ROS 2?
Interfaces are the communication **contracts** between ROS 2 nodes — they define the **data structures and types** that flow through your robot system.

ROS 2 defines **three kinds** of interfaces:
- **Messages (.msg)** — one-way communication via topics.  
- **Services (.srv)** — request/response interactions.  
- **Actions (.action)** — long-running, feedback-enabled tasks.

---

### ⚙️ Why Create Custom Interfaces?
Standard messages (like `std_msgs/String`) don’t always cover complex, domain-specific data.  
Custom interfaces let you:
- Model exactly what your system needs.  
- Reduce bandwidth by sending only relevant data.  
- Keep your system modular and maintainable.  

---

### 🧱 Creating a Custom Interface Package
```bash
ros2 pkg create --build-type ament_cmake --license Apache-2.0 ras_custom_interface
cd ~/ros2_ws/src/ras_custom_interface
mkdir msg srv

**Message:** `msg/RobotStatus.msg`
```text
string name
float32 battery_level
bool is_active
```

**Service:** `srv/AddThreeInts.srv`
```text
int64 a
int64 b
int64 c
---
int64 sum
```

---

### 🧩 Configuring Files
**CMakeLists.txt**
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

**package.xml**
```xml
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
<name>ras_custom_interface</name>
<version>0.0.0</version>
<description>TODO: Package description</description>
<maintainer email="gabrieldiaz85@hotmail.com">gabriel</maintainer>
<license>TODO: License declaration</license>
<buildtool_depend>ament_cmake</buildtool_depend>
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
<export>
<build_type>ament_cmake</build_type>
</export>
</package>
```

---

### 🧩 Build and Verify
```bash
colcon build --packages-select ras_custom_interface
source install/setup.bash
ros2 interface show ras_custom_interface/msg/Sphere
ros2 interface show ras_custom_interface/srv/AddThreeInts
```

---

### Test on a package
The package.xml of the ras_topics package would be:
```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>ras_topics</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="gabrieldiaz85@hotmail.com">gabriel</maintainer>
  <license>TODO: License declaration</license>

  <depend>rclpy</depend>
  <depend>std_msgs</depend>
  <depend>geometry_msgs</depend>
  <depend>turtlesim</depend>
  <depend>ras_custom_interface</depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>
```
Change the publisher file that is on the path ras_topics/ras_topics/publisher.py, and include a the custom msg
```python
import rclpy
from std_msgs.msg import String
from ras_custom_interface.msg import RobotStatus

def main():
    rclpy.init()
    node = rclpy.create_node('ras_publisher')
    pub = node.create_publisher(RobotStatus, 'ras_msg_custom', 10)
    node.create_timer(0.5, callback_timer)
    while rclpy.ok():
        msg = RobotStatus()
        msg.name = "baxter"
        msg.battery_level=50.5
        msg.is_active=False
        pub.publish(msg)
    node.destroy_node()
    rclpy.shutdown()
```

---
### Build and launch file
```bash
cd ~/ras_ws
colcon build
source install/setup.bash
```

```bash
ros2 run ras_topics ras_publisher
```

---
## Navigation

- [Back to Home](Home)
- [Next: Timer](timer)
