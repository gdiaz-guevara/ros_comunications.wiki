## Writing a Subscriber (Python)

Now we create a subscriber in `ras_topics/subscriber.py`.

## Folder structure (where to put files)

```
ras_ws/
└── src/
    └── ras_topics/
        ├── package.xml
        ├── setup.py
        └── ras_topics/
            ├── __init__.py
            ├── publisher_py.py
            └── subscriber.py
```

- All Python scripts go in the `ras_topics/ras_topics/` folder.
- `__init__.py` must exist (can be empty).

---

### Step 1 – Imports
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
```

### Step 2 – Callback Function
A **callback** is a function executed each time a message arrives.
```python
def callback(msg):
    print(f'I heard: {msg.data}')
```

### Step 3 – Create Subscriber
```python
sub = node.create_subscription(String, 'chatter', callback, 10)
```

### Step 4 – Spin
```python
rclpy.spin(node)
```
This keeps the node alive and listening.

### Full Code
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

def callback(msg):
    print(f'I heard: {msg.data}')

def main():
    rclpy.init()
    node: Node = rclpy.create_node('simple_string_subscriber')
    sub = node.create_subscription(String, 'chatter', callback, 10)
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        node.get_logger().info('Stopped by user')
    finally:
        node.destroy_node()
        rclpy.shutdown()
```

## Navigation

- [Back to Home](Home)  
- [Back to Topics](ROS-Topics)  
- [Next: Build & Run](integrate_topic)