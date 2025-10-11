## Parameters

### ⚙️ What Are Parameters?
Parameters are **key-value pairs** that configure a node’s behavior dynamically.

**Declaring Parameters:**
```python
node.declare_parameter('robot_name', 'NAO')
name = node.get_parameter('robot_name').value
```

**Setting Parameters:**
```python
from rclpy.parameter import Parameter
node.set_parameters([Parameter('speed', Parameter.Type.DOUBLE, 2.5)])
```

**Descriptor Example:**
```python
from rcl_interfaces.msg import ParameterDescriptor, IntegerRange

desc = ParameterDescriptor(
    description='Maximum speed (m/s)',
    integer_range=[IntegerRange(from_value=0, to_value=10, step=1)]
)
node.declare_parameter('max_speed', 5, desc)
```

---

Integration example using the publisher.py of ras_topics:
```python
import rclpy
from std_msgs.msg import String
from ras_custom_interface.msg import RobotStatus

global node, pub, robot_name_param, battery_level_param, is_active_param, example
def callback_timer():
    global node, pub, robot_name_param, battery_level_param, is_active_param, example
    msg = RobotStatus()
    node.set_parameters([
        rclpy.Parameter('example',rclpy.Parameter.Type.INTEGER, 100),
        rclpy.Parameter('robot_name',rclpy.Parameter.Type.STRING, 'baxter')
    ])
    msg.name = node.get_parameter('robot_name').value
    msg.battery_level=node.get_parameter('battery_level').value
    msg.is_active=node.get_parameter('is_active').value
    pub.publish(msg)

def main():
    global node, pub, robot_name_param, battery_level_param, is_active_param, example
    rclpy.init()
    node = rclpy.create_node('ras_publisher')
    robot_name_param = node.declare_parameter('robot_name','davinci')
    battery_level_param = node.declare_parameter('battery_level',53.6)
    is_active_param = node.declare_parameter('is_active',True)
    example = node.declare_parameter('example', 1)
    pub = node.create_publisher(RobotStatus, 'ras_msg_custom', 10)
    node.create_timer(0.5, callback_timer)
    rclpy.spin(node)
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

## Navigation

- [Back to Home](Home)
- [Back: Timer](timer)
- [Next: Launch](launch)