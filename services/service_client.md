# Writing a Service Client in Python

## Folder Structure

We use the same structure shown in the previous lesson:

~~~bash
ros2_ws/
└── src/
    └── ras_services/
        ├── package.xml
        ├── setup.py
        ├── resource/
        │   └── ras_services
        └── ras_services/
            ├── __init__.py
            ├── sum_server.py
            └── sum_client.py
~~~

---

## Steps to Create a Service Client

Let's consider the next info:

1. **Imports**

    ~~~python
    import sys
    import rclpy
    from rclpy.node import Node
    from example_interfaces.srv import AddTwoInts
    ~~~

2. **Initialize ROS 2 and create a node**

    ~~~python
    rclpy.init()
    node = Node("add_two_ints_client")
    ~~~

3. **Create the client**

    ~~~python
    client = node.create_client(AddTwoInts, "add_two_ints")
    ~~~

    `AddTwoInts` --> Service Type
    `"add_two_ints"` --> Service names

4. **Wait for the service to be available**

    ~~~python
    if not client.wait_for_service(timeout_sec=5.0):
        node.get_logger().error("Service not available, exiting...")
        rclpy.shutdown()
        sys.exit(1)
    ~~~

5. **Prepare the request**

    ~~~python
    if len(sys.argv) != 3:
        node.get_logger().error("Usage: ros2 run my_service_pkg add_two_ints_client X Y")
        rclpy.shutdown()
        sys.exit(1)

    request = AddTwoInts.Request()
    request.a = int(sys.argv[1])
    request.b = int(sys.argv[2])
    ~~~

6. **Send the request and wait for response**

    ~~~python
    future = client.call_async(request)
    rclpy.spin_until_future_complete(node, future)
    if future.result() is not None:
        node.get_logger().info(f"Result: {request.a} + {request.b} = {future.result().sum}")
    else:
        node.get_logger().error("Service call failed")
    ~~~

7. **Shutdown**

   ~~~python
   rclpy.shutdown()
   ~~~

## Full Code

~~~python
import sys
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

def main():
    rclpy.init()
    node = Node("add_two_ints_client")
    client = node.create_client(AddTwoInts, "add_two_ints")

    if not client.wait_for_service(timeout_sec=5.0):
        node.get_logger().error("Service not available, exiting...")
        rclpy.shutdown()
        sys.exit(1)

    if len(sys.argv) != 3:
        node.get_logger().error("Usage: ros2 run my_service_pkg add_two_ints_client X Y")
        rclpy.shutdown()
        sys.exit(1)

    request = AddTwoInts.Request()
    request.a = int(sys.argv[1])
    request.b = int(sys.argv[2])

    future = client.call_async(request)
    rclpy.spin_until_future_complete(node, future)

    if future.result() is not None:
        node.get_logger().info(f"Result: {request.a} + {request.b} = {future.result().sum}")
    else:
        node.get_logger().error("Service call failed")

    rclpy.shutdown()

if __name__ == "__main__":
    main()
~~~

## Navigation

* [⬅️ Back to Server](server.md)
* [➡️ Next: Service Integration](service_integration.md)
