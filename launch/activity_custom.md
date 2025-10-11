## Activity

1. Create Custom Interface Package:

    * Define a custom message type (e.g., `SensorReading` with `float` data and `string` unit).
        ```text
        SensorReading.msg
        float32 value
        string unit
        ```
    * Define a custom service type (e.g., `SetThreshold` with `float` request for a threshold and `bool` response for success).
        ```text
        SetThreshold.srv
        float32 threshold
        ---
        bool success
        ```

    * Build the package to ensure interfaces are generated correctly.

2. Implement a Custom Publisher Node:

    * Develop a ROS 2 node that uses a timer to publish instances of your `SensorReading` message periodically (e.g., every 1-2 seconds).

    * The published data should simulate sensor readings (e.g., incrementing or random numbers).

3. Develop a Service Server with Parameters:

    * Create a ROS 2 node that acts as a service server for your `SetThreshold` service.

    * This node should have a declarable parameter (e.g., `current_threshold` of type `float`).

    * The service callback should update `current_threshold` based on the request and return success.

    * The node should also continuously monitor the `SensorReading` messages from the publisher node and print an alert if a reading exceeds the `current_threshold`.

4. Design a Comprehensive Launch File:

    *  Write a ROS 2 launch file that starts both your custom publisher node and your service server node.

    * Configure the launch file to set initial values for the `current_threshold` parameter for the service server.

    * Demonstrate overriding the default parameter values directly within the launch file for different scenarios.

5. Test and Verify System Integration:

    * Launch your entire system using the developed launch file.

    * Use `ros2 topic echo` to verify `SensorReading` messages are being published correctly.

    * Use `ros2 service call` to interact with your `SetThreshold` service, changing the threshold parameter.

    * Observe the service server node's output to confirm threshold updates and alert messages when sensor readings exceed the set threshold.

## Navigation
- [Back to Home](Home)