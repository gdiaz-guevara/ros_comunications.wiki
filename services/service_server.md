# Writing a Service Server in Python

We will create a simple service server with Python.

## Folder Structure

Remember to work on your workspace, if you do not have it, create it:

~~~bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
~~~

Also, ensure you have a package to work with, you can use the package created in the topics module or create your own.

~~~bash
ros2 pkg create ras_services --build-type ament_python  --dependencies rclpy turtlesim example_interfaces
~~~

Ensure having this structure:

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

Make sure all Python nodes go inside the folder with the **same name as the package**.

Also, if you are working with an already created package, ensure you add the **turtlesim** and **example_interfaces** dependencies.

---

## Steps to Create a Service Server

Let's implement a minimal sum calculator service called **AddTwoInts service**.

1. **Imports**

   ~~~python
   import rclpy
   from rclpy.node import Node
   from example_interfaces.srv import AddTwoInts
   ~~~

2. **Callback function** (handles client requests)

   ~~~python
   def add_two_ints_callback(request, response):
       response.sum = request.a + request.b
       return response
   ~~~

3. **Initialize ROS 2 and create a node**

   ~~~python
   rclpy.init()
   node = Node("add_two_ints_server")
   ~~~

4. **Create the service instance**

   ~~~python
   srv = node.create_service(AddTwoInts, "add_two_ints", add_two_ints_callback)
   ~~~

   `AddTwoInts` --> Service type
   `"add_two_ints"` --> Service name
   `add_two_ints_callback` --> Callback

5. **Keep the node alive (spin)**

   ~~~python
   rclpy.spin(node)
   ~~~

6. **Shutdown when finished**

   ~~~python
   rclpy.shutdown()
   ~~~

    Keep the node alive and waiting for requests

## Full Code

~~~python
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

def add_two_ints_callback(request, response):
    response.sum = request.a + request.b
    print(f"Received request: {request.a} + {request.b} = {response.sum}")
    return response

def main():
    rclpy.init()
    node = Node("add_two_ints_server")
    srv = node.create_service(AddTwoInts, "add_two_ints", add_two_ints_callback)
    print("Service server ready: add_two_ints")
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == "__main__":
    main()
~~~

---

Navigation
- [Go to: Home](Home)
- [⬅️ Back to Theory](service_theory)
- [➡️ Next: Service Client](service_client)
