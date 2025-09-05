# ROS 2 Topics – Extended Activity

This activity is designed to practice **topics in ROS 2 Jazzy** step by step. You will use `std_msgs`, `geometry_msgs`, and the `turtlesim` simulator.
---

## Part 1 – Using `std_msgs`

### Activity 1.1 – Publisher of Numbers
- Create a publisher node that sends integers (`std_msgs/Int32`) from 1 to 100.  
- The subscriber should print whether the number is **even** or **odd**.

### Activity 1.2 – Publisher of Strings
- Create a publisher that sends strings (`std_msgs/String`) with a custom message like `"Hello from ROS 2 Jazzy!"` every second.  
- The subscriber should print the message in uppercase.

---

## Part 2 – Using `geometry_msgs`

### Activity 2.1 – Publish `geometry_msgs/Vector3`
- Publisher: Send random 3D vectors (`x, y, z`) using `geometry_msgs/Vector3`.  
- Subscriber: Calculate and print the **vector magnitude**.

### Activity 2.2 – Publish `geometry_msgs/Twist`
- Publisher: Publish velocity commands (`geometry_msgs/Twist`) with fixed linear speed and alternating angular speed.  
- Subscriber: Print `"Moving forward"` when `linear.x > 0`, otherwise `"Turning"`.

---

## Part 3 – Using `turtlesim`

> Ensure that `turtlesim` is installed:  
> ```bash
> sudo apt install ros-jazzy-turtlesim
> ```

### Activity 3.1 – Control the Turtle
- Publisher: Create a node that publishes `geometry_msgs/Twist` to `/turtle1/cmd_vel`.  
- Make the turtle move in a **square path** (forward → turn left → repeat).  

### Activity 3.2 – Listen to the Turtle
- Subscriber: Subscribe to `/turtle1/pose` (`turtlesim/msg/Pose`).  
- Print the turtle’s **x, y position** and heading angle in the console.  

---

## Extra Challenge
- Combine the above: Create a node that makes the turtle **follow a circle path** using velocities, while another subscriber node logs its pose in real time.  


## Navigation

- [Back to Home](Home)  
- [Back to Topics](ROS-Topics)  