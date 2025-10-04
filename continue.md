# 🧠 ROS 2 Jazzy – Communication Extensions

## 1. Custom Messages and Services (Interfaces)

### 🧩 What Are Interfaces in ROS 2?
Interfaces define how data is structured and exchanged between nodes.  
They ensure that communication between nodes is **consistent** and **well-defined**.

ROS 2 provides three types of interfaces:
- **Messages (.msg)** – used for Topics (Publishers/Subscribers)  
- **Services (.srv)** – used for Request/Response communications  
- **Actions (.action)** – used for long-running tasks (not covered here)

### 📦 What Is a Message (.msg)?
A `.msg` file defines a **data structure** used to send information via topics.

Example (`example_interfaces/msg/String.msg`):
```text
string data
```

Each line defines a variable type and name.  
Messages allow data exchange between nodes in a standardized format.

### 🔁 What Is a Service (.srv)?
A `.srv` file defines a **request/response** pattern between nodes.

Example:
```text
int64 a
int64 b
---
int64 sum
```

### 🎯 Why Create Custom Interfaces?
You create custom messages and services when standard ones are not enough.

### 🧱 Creating a Custom Message
```bash
mkdir msg
echo "string name
float32 battery_level
bool is_active" > msg/RobotStatus.msg
```

Edit `CMakeLists.txt` and rebuild your workspace.

### 🧮 Example: Using a Custom Service in Python
```python
import rclpy
from rclpy.node import Node
from my_package.srv import AddTwoFloats

def handle_add(req, res):
    res.result = req.a + req.b
    return res
```

---

## 2. Timers

### 🕒 What Are Timers?
A **Timer** executes a callback periodically.

### 🧩 Example: Periodic Publisher
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

def main():
    rclpy.init()
    node = Node('timer_publisher')
    pub = node.create_publisher(String, 'chatter', 10)
    node.create_timer(1.0, lambda: pub.publish(String(data='Hi')))
    rclpy.spin(node)
    rclpy.shutdown()
```

---

## 3. Parameters

### ⚙️ What Are Parameters?
Parameters are **key-value pairs** that configure a node’s behavior dynamically.

### 🧱 Declaring Parameters
```python
node.declare_parameter('robot_name', 'NAO')
node.declare_parameter('speed', 1.5)
```

### 📖 Getting and Setting Parameters
```python
param = node.get_parameter('robot_name').value
node.set_parameters([rclpy.parameter.Parameter('speed', rclpy.Parameter.Type.DOUBLE, 2.0)])
```

---

## 4. Launch Files

### 🚀 What Are Launch Files?
A **launch file** lets you start multiple nodes with parameters and settings from one command.

### 🧱 Basic Launch File Example
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(package='my_package', executable='publisher_py', output='screen'),
        Node(package='my_package', executable='subscriber_py', output='screen')
    ])
```