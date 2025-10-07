# ROS 2 Topics – Extended Activity

## Main Activity

This activity is designed to practice **topics in ROS 2 Jazzy** step by step. You will use `std_msgs`, `geometry_msgs`, and the `turtlesim` simulator.

---

### Part 1 – Using `std_msgs`

#### Activity 1.1 – Publisher of Numbers

- Create a publisher node that sends integers (`std_msgs/Int32`) from 1 to 100.  
- The subscriber should print whether the number is **even** or **odd**.

#### Activity 1.2 – Publisher of Strings

- Create a publisher that sends strings (`std_msgs/String`) with a custom message like `"Hello from ROS 2 Jazzy!"` every second.  
- The subscriber should print the message in uppercase.

---

### Part 2 – Using `geometry_msgs`

#### Activity 2.1 – Publish `geometry_msgs/Vector3`

- Publisher: Send random 3D vectors (`x, y, z`) using `geometry_msgs/Vector3`.  
- Subscriber: Calculate and print the **vector magnitude**.

#### Activity 2.2 – Publish `geometry_msgs/Twist`

- Publisher: Publish velocity commands (`geometry_msgs/Twist`) with fixed linear speed and alternating angular speed.  
- Subscriber: Print `"Moving forward"` when `linear.x > 0`, otherwise `"Turning"`.

---

### Part 3 – Using `turtlesim`

> Ensure that `turtlesim` is installed:  

~~~bash
sudo apt install ros-jazzy-turtlesim
~~~

#### Activity 3.1 – Control the Turtle

- Publisher: Create a node that publishes `geometry_msgs/Twist` to `/turtle1/cmd_vel`.  
- Make the turtle move in a **square path** (forward → turn left → repeat).  

#### Activity 3.2 – Listen to the Turtle

- Subscriber: Subscribe to `/turtle1/pose` (`turtlesim/msg/Pose`).  
- Print the turtle’s **x, y position** and heading angle in the console.  

---

### Extra Challenge

- Combine the above: Create a node that makes the turtle **follow a circle path** using velocities, while another subscriber node logs its pose in real time.  

## Additional Activity

Let's practice more about topic on the next class.

### Part 1 – Radio Simulation (pub/sub)

In this activity, you will simulate a **radio system** using topics as radio frequencies.

#### Activity 1.1 – Radio Publisher

1. Create a publisher node that simulates a radio station:

   - Use `std_msgs/String`.
   - Publish on a topic named after the frequency, e.g. `/radio_1019` or `/radio_1044`.
   - The node should have a list (array) of **5 predefined phrases** (like “Song A is playing”, “Good morning listeners!”, etc.).
   - Publish one phrase every **10 seconds** in order.

2. **Considerations:**

   - The node should loop the 5 phrases, you can implement more if you prefer so.
   - Delay between messages = 10s, so the test will take about 50s.
   - Use at least **2 different publishers**, each on a different frequency.

---

#### Activity 2.2 – Radio Subscriber

1. Create a subscriber node that:

   . Listens to a specific radio frequency (topic).
   . Prints the message received with a prefix like:
     `Radio [101.9] - Song A is playing`

2. **Considerations:**

   - Do not forget to subscribe to other's student radio channels.
   - To demonstrate: run `rqt_graph` at the end and compare how all publishers and subscribers are connected, test it with alla the class.

---

### Part 2 – Drawing with `turtlesim`

In this activity, you will combine numeric subscriptions with movement in `turtlesim`.

#### Activity 2.1 – Number to Polygon

1. Create a subscriber node that:

   - Subscribes to a topic `/polygon_edges` (`std_msgs/Int32`).
   - Receives an integer `n` that represents the **number of edges** of a polygon.

2. Make the turtle draw the regular polygon:

   - Use `geometry_msgs/Twist` on the `/turtle1/cmd_vel` topic.
   - Each side should be a straight line followed by a turn.
   - Formula for turning: `angle = 360° / n`.

3. **Substeps:**

   - Move forward (fixed distance, a small amount to not hit the walls).
   - Rotate by the required angle.
   - Repeat for all edges.

4. **Considerations and Limits:**

    - Valid values of `n`: between **3 and 10** (triangle → decagon).
    - Ignore invalid values (e.g. `n < 3` or `n > 10`, then print a warning).

## Navigation

- [Back to Home](Home)  
- [Back to Topics](ROS-Topics)
