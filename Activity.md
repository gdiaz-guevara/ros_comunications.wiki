# Activity: ROS 2 Basics Workshop

**Objective**  
Practice core ROS 2 commands and workflows: nodes, topics, services, parameters, and workspace.

---

## Steps

1. **Create a workspace**
```bash
mkdir -p ~/ras_ws/src
cd ~/ras_ws
colcon build
source install/setup.bash
```

2. **Run turtlesim**
```bash
ros2 run turtlesim turtlesim_node
```

3. **Control turtle**
```bash
ros2 run turtlesim turtle_teleop_key
```

4. **Inspect nodes & topics**
```bash
ros2 node list
ros2 topic list
```

5. **Echo topic**
```bash
ros2 topic echo /turtle1/pose
```

6. **Publish velocity**
```bash
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.0}}"
```

7. **Call services**
```bash
ros2 service call /reset std_srvs/srv/Empty "{}"
```

8. **Work with parameters**
```bash
ros2 param list /turtlesim
ros2 param set /turtlesim background_r 200
```

---

## Navigation

- [Back to ROS Environments](ROS-Environments.md)  
- [Next: References](References.md)
