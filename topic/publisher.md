## Writing a Publisher (Python)

We will create a simple publisher in the `ras_topics` package.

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

### Step 1 – Create the file
Go to `ras_topics/` folder and create `publisher_py.py`.

### Step 2 – Imports
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
import time
```

### Step 3 – Node Lifecycle
- `rclpy.init()` → start ROS 2.  
- `create_node()` → create a node.  
- `destroy_node()` → cleanup.  
- `rclpy.shutdown()` → stop ROS 2.  

### Step 4 – Create the Publisher
```python
pub = node.create_publisher(String, 'chatter', 10)
```
- `String` → message type.  
- `'chatter'` → topic name.  
- `10` → queue size.  

### Step 5 – Loop and Publish
```python
i = 0
while rclpy.ok():
    msg = String()
    msg.data = f'Hello ROS 2 Jazzy! Count: {i}'
    pub.publish(msg)
    node.get_logger().info(f'Published: "{msg.data}"')
    time.sleep(0.5)
    i += 1
```

### Full Code
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
import time

def main():
    rclpy.init()
    node: Node = rclpy.create_node('simple_string_publisher')
    pub = node.create_publisher(String, 'chatter', 10)
    i = 0
    try:
        while rclpy.ok():
            msg = String()
            msg.data = f'Hello ROS 2 Jazzy! Count: {i}'
            pub.publish(msg)
            node.get_logger().info(f'Published: "{msg.data}"')
            time.sleep(0.5)
            i += 1
    except KeyboardInterrupt:
        node.get_logger().info('Stopped by user')
    finally:
        node.destroy_node()
        rclpy.shutdown()
```


## Navigation

- [Back to Home](Home)  
- [Back to Topics](ROS-Topics)  
- [Next: Subscriber](subscriber)