## Timers

### 🕒 What Are Timers?
A **Timer** executes a callback periodically and allows repetitive actions such as publishing sensor data.

**Example:**
```python
import rclpy
from rclpy.node import Node

def timer_callback():
    print("Timer fired!")

def main():
    rclpy.init()
    node = Node('timer_example')
    node.create_timer(1.0, timer_callback)
    rclpy.spin(node)
    rclpy.shutdown()
```

---

Change the publisher file that is on the path ras_topics/ras_topics/publisher.py, and include a timer

``` python
import rclpy
from std_msgs.msg import String
from ras_custom_interface.msg import RobotStatus

global node, pub
def callback_timer():
    global node, pub
    msg = RobotStatus()
    node.set_parameters([
        rclpy.Parameter('example',rclpy.Parameter.Type.INTEGER, 100),
        rclpy.Parameter('robot_name',rclpy.Parameter.Type.STRING, 'baxter')
    ])
    msg.name = "baxter"
    msg.battery_level=50.5
    msg.is_active=False
    pub.publish(msg)

def main():
    global node, pub
    rclpy.init()
    node = rclpy.create_node('ras_publisher')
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
---

## Navigation

- [Back to Home](Home)
- [Back: Custom Msg and Srv](custom)
- [Next: Parameter](parameter)