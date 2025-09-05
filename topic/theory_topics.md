# ROS 2 Jazzy – Topics Guide

This guide explains **topics in ROS 2 Jazzy** in a step-by-step way.  
We will go from the theory to creating packages, writing publishers and subscribers, compiling the code, and finally testing everything with practice activities.

---

## 1. What are Topics?

A **topic** is a named communication channel that allows nodes to exchange messages in ROS 2.

### Key Features
- **Anonymous communication**: nodes don’t need to know each other.  
- **Many-to-many**: one publisher can send to multiple subscribers, and one subscriber can receive from multiple publishers.  
- **Strongly typed**: each topic has a message type.  
- **Asynchronous**: publishers and subscribers run independently.  

### Publisher–Subscriber Model
- **Publisher**: sends messages to a topic.  
- **Subscriber**: receives messages from a topic.  
- Both are **decoupled**, which makes the system modular.  

### Why Topics Are Important
Topics reduce complexity by allowing you to build modular nodes.  
Instead of one big program, you build smaller nodes that communicate over topics.  

---

## 2. Messages and `.msg` Files

A **message** is the data exchanged between nodes.  

- Defined in `.msg` files.  
- Each `.msg` file contains the fields of the message.  

Examples:
- `std_msgs/String`
  ```text
  string data
  ```
- `geometry_msgs/Twist`
  ```text
  geometry_msgs/Vector3 linear
  geometry_msgs/Vector3 angular
  ```

Common message packages:  
- `std_msgs` → simple types (string, int, float, bool).  
- `geometry_msgs` → geometry (vectors, poses, velocities).  
- `sensor_msgs` → sensors (laser, images).  
- `nav_msgs` → navigation (paths, odometry).  

---


## Navigation

- [Back to Home](Home)  
- [Back to Topics](ROS-Topics)  
- [Next: Package](package)
