
# 🛠️ ROS 2 Services – Workshop

This activity is designed to practice **services in ROS 2 Jazzy**. Let's practice about **call services**, **write simple servers**, and **write simple clients**.

## Level 1 – The Switch

### Goal

Use the `std_srvs/SetBool` service to simulate turning **a robot operation ON/OFF**.

### Steps

1. Create a **server** (`operation_server`) that accepts a `SetBool` request.

   * If `True` → print: `"Operation started successfully!"`.
   * If `False` → print: `"Operation stopped safely."`.

2. Create a **client** (`operation_client`) to send either `True` or `False`.

3. Run the service with:

~~~bash
ros2 run ras_services operation_server
ros2 run ras_services operation_client true
~~~

### Considerations

* The service is already defined in the ROS 2 installation (`std_srvs/SetBool`).

## Level 2 – Turtle Reset

### Goal

Use an available service in turtlesim: `clear` or `reset`.

### Steps

1. Launch turtlesim:

   ~~~bash
   ros2 run turtlesim turtlesim_node
   ~~~

2. Move the turtle around

   ~~~bash
   ros2 run turtlesim turtle_teleop_key
   ~~~

3. Explore available services:

   ~~~bash
   ros2 service list
   ~~~

4. Write a **client node** (`reset_client`) to call `/reset` (returns the turtle to the center) or clear the board with `/clear`

5. **Bonus**: Instead of calling once, make tit multiple times on the same node.

### Considerations

* Do not forget to check the type of the services with **ros2 service info** and **ros2 interface show**

## Level 3 – Turtle Moving Around

### Goal

Control the turtle using **multiple services** in sequence, like a choreography.

### Steps

1. Services to use:

   * `/spawn` → create extra turtles.
   * `/set_pen` → change pen color.
   * `/teleport_absolute` → teleport a turtle.

2. Activity idea:

   * Spawn 3 turtles at different positions.
   * Give each one a different pen color.
   * Teleport them in sequence to “draw” a simple figure (like a line, a triangle or a square).

3. Try connecting with other students and check what you can come up

### Considerations

* If doing the exercise with others, remember to have different names of turtles and to not spawn turtles with the same name.
* Do not forget to check the type of the services with **ros2 service info** and **ros2 interface show**

## Navigation

* [Go to: Home](Home)
* [Go to: Services](service_index)
