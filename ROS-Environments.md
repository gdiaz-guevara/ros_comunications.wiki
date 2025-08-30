# ROS Environments

This section covers all basic concepts of ROS 2 environments, terminology, and essential commands.

---

## ROS Terminology

- **Node**: A process that performs computation. Nodes communicate using topics, services, and actions.  
- **Package**: A collection of nodes, libraries, and configuration files. The basic unit of organization in ROS 2.  
- **Message**: A data structure used by topics to communicate. Defined in `.msg` files.  
- **Topic**: A named bus over which nodes exchange messages.  
- **Publisher**: A node that sends messages on a topic.  
- **Subscriber**: A node that receives messages from a topic.  
- **Service**: A request/response communication between nodes.  
- **Action**: Like a service, but long-running with feedback (not covered here).  
- **Parameter**: Configurable values in a node, adjustable at runtime.  
- **colcon**: The build tool for ROS 2 workspaces.

---

## Key Files & Concepts

- **CMakeLists.txt**: Defines how the package is built.  
- **package.xml**: Metadata about the package (name, dependencies, maintainers).  
- **Launch files**: Start multiple nodes with configurations.  
- **Bag**: Record/playback of topics for later analysis.

---

## ROS Execution Commands

| Command        | Importance | Origin            | Description                     |
|----------------|------------|-------------------|---------------------------------|
| `ros2 run`     | ★★★        | ros + run         | Run a single node.              |
| `ros2 launch`  | ★★★        | ros + launch      | Launch multiple nodes.          |
| `ros2 doctor`  | ★★☆        | diagnostic tool   | Diagnose the ROS 2 environment. |
| `ros2 pkg`     | ★★☆        | ros + package     | Inspect and locate packages.    |

---

## ROS Information Commands

| Command        | Importance | Origin              | Description                                |
|----------------|------------|---------------------|--------------------------------------------|
| `ros2 topic`   | ★★★        | ros + topic         | Inspect and interact with topics.          |
| `ros2 service` | ★★★        | ros + service       | Inspect and call services.                 |
| `ros2 node`    | ★★★        | ros + node          | Inspect running nodes.                     |
| `ros2 param`   | ★★★        | ros + parameter     | Get/set parameters of nodes.               |
| `ros2 bag`     | ★★☆        | ros + bag (record)  | Record or replay messages.                 |
| `ros2 wtf`     | ★☆☆        | "what the fail"     | Debug environment issues.                  |

---

## Colcon Commands

| Command                   | Importance | Description                              |
|----------------------------|------------|------------------------------------------|
| `colcon build`            | ★★★        | Build all packages in the workspace.     |
| `colcon graph`            | ★★☆        | Visualize package dependencies.          |
| `colcon info`             | ★★☆        | Inspect package details.                 |
| `colcon test`             | ★★☆        | Run package tests.                       |
| `colcon test-result`      | ★★☆        | Show results of tests.                   |
| `colcon version-check`    | ★☆☆        | Check versions of dependencies.          |

---

## Source & .bashrc

- **source /opt/ros/jazzy/setup.bash** → sets up the global ROS environment.  
- **.bashrc** → personal shell configuration file. Add `source` command here to avoid typing it each time.  

Example: add this line to `~/.bashrc`:  
```bash
source /opt/ros/jazzy/setup.bash
```

---

## Running Your First Node

Command structure:  
```bash
ros2 run <package_name> <executable_name>
```

Example with `turtlesim`:  
```bash
ros2 run turtlesim turtlesim_node
```

This opens a small GUI with a turtle.

---

## Controlling the Turtle

Run teleop in another terminal:  
```bash
ros2 run turtlesim turtle_teleop_key
```

Use keyboard arrows to move the turtle.

---

## Node Commands

```bash
ros2 node list
ros2 node info /turtlesim
```

---

## Topic Commands

```bash
ros2 topic list
ros2 topic echo /turtle1/pose
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.0}}"
```

---

## Service Commands

```bash
ros2 service list
ros2 service call /reset std_srvs/srv/Empty "{}"
```

---

## Parameter Commands

```bash
ros2 param list /turtlesim
ros2 param get /turtlesim background_r
ros2 param set /turtlesim background_r 200
```

---

## Creating a Workspace

Minimum steps:  
```bash
mkdir -p ~/ras_ws/src
cd ~/ras_ws
colcon build
source install/setup.bash
```

After `colcon build`, folders `build/`, `install/`, and `log/` will appear.

---

## References

- [ROS 2 Jazzy Documentation](https://docs.ros.org/en/jazzy/)  
- [Colcon Build Tool](https://colcon.readthedocs.io)  
- [Turtlesim Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Introducing-Turtlesim/Introducing-Turtlesim.html)

---

## Navigation

- [Back to Home](Home.md)  
- [Next: Activity](Activity.md)
