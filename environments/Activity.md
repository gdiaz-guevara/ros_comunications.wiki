# Activity: ROS 2 Basics Workshop

# Objective

Students will practice the core ROS 2 commands and workfows covered in class (nodes, topics, services,parameters, workspace). The activity is intentionally limited to these topics — no new concepts required.

# Prerequisites

• A machine with ROS 2 Jazzy installed (or the course Docker image running).

• turtlesim package available (package name: turtlesim ).

• colcon installed.

• Basic familiarity with opening multiple terminals and sourcing ROS environment:


```bash
source /opt/ros/jazzy/setup.bash
```


If using the workshop Docker image, ensure you have GUI access (or use headless alternatives for commands that require GUI). If students use a VM, remind them to forward X or use the Docker image provided.

# Activity Steps (step-by-step)

Each numbered step should be executed and documented in your report. Use separate terminals for running nodes and for inspection commands.

## 1) Create the workspace


```bash
mkdir -p ~/ras_ws/src
cd ~/ras_ws
colcon build
source install/setup.bash
```


• Note in your report: confrm install/setup.bash exists after build. If empty src/ , build will still create install/ and build/ directories.

<!-- 1 -->

## 2) Start turtlesim (Terminal A)


```bash
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtlesim_node
```

• Observe the GUI window (a turtle in a colored canvas). Keep this terminal running.

# 3) Start teleop to control the turtle (Terminal B)


```bash
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtle_teleop_key
```


• Use keyboard arrows (or the keys shown) to move the turtle. Record a short video or note actions in the report.

# 4) Inspect nodes (Terminal C)


```bash
source /opt/ros/jazzy/setup.bash
ros2 node list
ros2 node info /turtlesim
```


• Save the outputs in your report (copy-paste). Explain in one sentence what the output shows.

# 5) Inspect topics (Terminal C)


```bash
ros2 topic list
ros2 topic info /turtle1/pose
ros2 topic info /turtle1/cmd_vel
```


• In the report, note message types (e.g. turtlesim/msg/Pose or geometry_msgs/msg/Twist )and publisher/subscriber counts.

# 6) Echo messages live (Terminal D)


```bash 
ros2 topic echo /turtle1/pose
```


• While moving the turtle with Teleop, observe pose updates printed to the terminal. Add a short note in your report describing one example message feld (e.g. x, y, theta).

<!-- 2 -->

# 7) Manually publish a velocity (Terminal E)


```bash
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.0}}"
```

• Observe the turtle react. Document what happened and how the published message felds relate to the motion.

# 8) Call services (Terminal C)

• List services:


```bash
ros2 service list
```


• Reset the simulator:


```bash
ros2 service call /reset std_srvs/srv/Empty "{}"
```


• Teleport the turtle (example):

```bash
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 5.0, y: 5.0, theta: 1.57}"
```

• Explain in your report how the service call difers from publishing a topic (request/response vs streaming).

## 9) Parameters: get / set / dump / load (Terminal C)

• List parameters on turtlesim:


```bash
ros2 param list /turtlesim
```


• Get a parameter:

```bash
ros2 param get /turtlesim background_r
```

• Change the background color (example):


```bash
ros2 param set /turtlesim background_r 200
ros2 param set /turtlesim background_g 200 
```


<!-- 3 -->

```bash
ros2 param set /turtlesim background_b 200
```

```bash
ros2 service call /clear std_srvs/srv/Empty "{}"
```
• Dump parameters to a YAML fle:


```bash
ros2 param dump /turtlesim &gt; turtle_params.yaml
```


• (Optional) Load parameters back:


```bash
ros2 param load /turtlesim turtle_params.yaml 
```


• Add the turtle_params.yaml fle to your submission.

# Troubleshooting tips

• If ros2 command not found: check you ran source /opt/ros/jazzy/setup.bash 

• If parameters don’t change visually: call the /clear service to refresh the turtlesim window.

# References

- [ROS 2 Jazzy Documentation](https://docs.ros.org/en/jazzy/)
- [Colcon Build Tool](https://colcon.readthedocs.io)
- [Turtlesim Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Introducing-Turtlesim/Introducing-Turtlesim.html)

---

## Navigation

- [Back to Home](Home)  
- [Back to ROS Environments](ROS-Environments)