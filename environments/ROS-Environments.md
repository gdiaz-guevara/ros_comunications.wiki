🏠 [Home](Home) › **1 · ROS 2 Basics**

# 1 · ROS 2 Basics — Nodes, Topics, Services and Parameters

**ROS 2** (Robot Operating System) is not an operating system: it is a set of tools and libraries that lets **many small programs** of a robot **talk to each other**. One program reads the camera, another plans the path, another moves the motors… and ROS 2 carries the messages between them.

In this module you will **not write code**. You will use the terminal and the simulator **turtlesim** to see every ROS 2 concept working.

---

## 1. The vocabulary of ROS 2

```mermaid
flowchart LR
    T["⌨️ teleop node<br/>(/teleop_turtle)"] -- "topic /turtle1/cmd_vel<br/>(geometry_msgs/msg/Twist)" --> S["🐢 turtlesim node<br/>(/turtlesim)"]
    S -- "topic /turtle1/pose<br/>(turtlesim/msg/Pose)" --> E["🖥️ ros2 topic echo"]
    C["🖥️ ros2 service call"] -- "service /spawn<br/>request → response" --> S
    P["🖥️ ros2 param set"] -. "parameter background_r" .-> S
```

| Term | What it is | Example in turtlesim |
|------|------------|----------------------|
| **Node** | One running program with one job | `/turtlesim` (draws the turtle), `/teleop_turtle` (reads the keyboard) |
| **Topic** | A named channel. Some nodes **publish** messages, others **subscribe** to them | `/turtle1/cmd_vel` (velocity commands) |
| **Message** | The data sent on a topic. Its **type** says which fields it has | `geometry_msgs/msg/Twist` (linear + angular velocity) |
| **Publisher / Subscriber** | The node that sends / receives on a topic | teleop publishes, turtlesim subscribes |
| **Service** | A question → answer between two nodes (**request / response**) | `/spawn` creates a new turtle and answers its name |
| **Parameter** | A setting of a node that can be changed from outside | `background_r` (red part of the background color) |
| **Action** | A long task with progress feedback (not covered in this course) | `/turtle1/rotate_absolute` |
| **Package** | A folder that groups nodes, launch files and configuration | `turtlesim` |
| **colcon** | The tool that **builds** your packages | `colcon build` |

> 💡 **Topic vs service in one sentence:** a topic is a **radio station** (it keeps broadcasting, whoever wants listens); a service is a **phone call** (you ask, you wait, you get one answer).

---

## 2. Run your first nodes

**Terminal 1** — the simulator:

```bash
ros2 run turtlesim turtlesim_node
```

**Terminal 2** — the keyboard controller:

```bash
ros2 run turtlesim turtle_teleop_key
```

The command structure is always `ros2 run <package> <executable>`.

Click on **terminal 2** (it must have the focus) and use the **arrow keys**: the turtle moves and draws its path.

<p align="center"><img src="images/turtlesim/turtlesim_start.png" alt="turtlesim window" width="300"/></p>

✅ **Checkpoint:** the turtle moves when you press the arrows in terminal 2. If it does not, click on terminal 2 first.

---

## 3. Inspect the system from the terminal

Open a **third terminal** and leave the other two running.

### 3.1 Nodes

```bash
ros2 node list
ros2 node info /turtlesim
```

```text
/teleop_turtle
/turtlesim
```

`ros2 node info /turtlesim` lists everything that node does: which topics it **subscribes** to (`/turtle1/cmd_vel`), which it **publishes** (`/turtle1/pose`), and which **services** it offers (`/spawn`, `/reset`, `/turtle1/set_pen`…).

### 3.2 Topics

```bash
ros2 topic list -t                    # -t also shows the message type
ros2 topic info /turtle1/cmd_vel
ros2 topic echo /turtle1/pose         # live messages; Ctrl+C to stop
ros2 topic hz /turtle1/pose           # how many messages per second
```

```text
/turtle1/cmd_vel [geometry_msgs/msg/Twist]
/turtle1/pose [turtlesim/msg/Pose]
...
Type: geometry_msgs/msg/Twist
Publisher count: 1
Subscription count: 1
```

To know which fields a message has, ask for its **interface**:

```bash
ros2 interface show geometry_msgs/msg/Twist
```

```text
Vector3  linear
	float64 x
	float64 y
	float64 z
Vector3  angular
	float64 x
	float64 y
	float64 z
```

Now **you** publish instead of the keyboard:

```bash
ros2 topic pub --rate 1 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.8}}"
```

The turtle drives in a circle: `linear.x` is the forward speed and `angular.z` the turning speed. `--rate 1` repeats the message once per second; use `--once` to send it only once. Stop it with Ctrl+C.

### 3.3 See the graph

```bash
rqt_graph
```

`rqt_graph` draws the nodes (ellipses) and the topics that connect them (arrows). It is the best tool to answer *"who is talking to whom?"*. Click the 🔄 button (top left) if you start new nodes.

![rqt_graph: turtle_driver publishes cmd_vel, turtlesim publishes pose](images/topics/rqt_turtle.png)

*(This graph is from [module 3](publisher), where you write your own node that drives the turtle.)*

### 3.4 Services

```bash
ros2 service list
ros2 service type /spawn
ros2 interface show turtlesim/srv/Spawn
```

```text
float32 x
float32 y
float32 theta
string name # Optional.  A unique name will be created and returned if this is empty
---
string name
```

The part **above `---` is the request** (what you send), the part **below is the response** (what you get back). Call some services:

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.0, name: 'turtle2'}"
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 255, g: 0, b: 0, width: 4, 'off': 0}"
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 8.0, y: 5.5, theta: 1.57}"
ros2 service call /reset std_srvs/srv/Empty "{}"
```

> ⚠️ In `SetPen`, the field `off` must be written with quotes (`'off': 0`): without them YAML reads `off` as the boolean `false`.

### 3.5 Parameters

```bash
ros2 param list /turtlesim
ros2 param get /turtlesim background_r
ros2 param set /turtlesim background_r 200
ros2 param set /turtlesim background_g 200
ros2 param set /turtlesim background_b 200
ros2 service call /clear std_srvs/srv/Empty "{}"     # repaint the background
```

<p align="center"><img src="images/turtlesim/turtlesim_cli.png" alt="turtlesim after changing parameters and calling services" width="300"/></p>

*Gray background (parameters), red pen and teleport (services) and a second turtle (`/spawn`).*

Save all the parameters of a node to a file, and load them back later:

```bash
ros2 param dump /turtlesim > turtle_params.yaml
ros2 param load /turtlesim turtle_params.yaml
```

> 💡 `param load` prints some `... cannot be set because it is read-only` lines (`qos_overrides…`, `start_type_description_service`). That is normal: those can only be set when the node starts. The lines that matter say `Set parameter background_r successful`.

---

## 4. Command cheat sheet

### Execution

| Command | Importance | Description |
|---------|:----------:|-------------|
| `ros2 run <pkg> <exe>` | ★★★ | Run one node |
| `ros2 launch <pkg> <file>` | ★★★ | Run several nodes at once ([module 8](launch)) |
| `ros2 pkg list` / `ros2 pkg executables <pkg>` | ★★☆ | Which packages / executables exist |
| `ros2 doctor` (alias `ros2 wtf`) | ★☆☆ | Checks your ROS 2 installation and network |

### Inspection

| Command | Importance | Description |
|---------|:----------:|-------------|
| `ros2 node list` / `info` | ★★★ | Running nodes and what they publish, subscribe and offer |
| `ros2 topic list -t` / `info` / `echo` / `hz` / `pub` | ★★★ | Inspect and use topics |
| `ros2 service list` / `type` / `call` | ★★★ | Inspect and call services |
| `ros2 param list` / `get` / `set` / `dump` / `load` | ★★★ | Read and change parameters |
| `ros2 interface show <type>` | ★★★ | Fields of a message or service |
| `rqt_graph` | ★★★ | Picture of nodes and topics |
| `ros2 bag record` / `play` | ★★☆ | Record topics to a file and replay them |

### Building (module 2)

| Command | Importance | Description |
|---------|:----------:|-------------|
| `colcon build` | ★★★ | Build all the packages of the workspace |
| `colcon build --packages-select <pkg>` | ★★★ | Build only one package (faster) |
| `colcon list` | ★★☆ | Packages colcon found in the workspace |
| `colcon test` / `colcon test-result` | ★☆☆ | Run the tests of the packages |

---

## 5. Why `source`?

ROS 2 is installed in `/opt/ros/jazzy`. A terminal only finds the `ros2` command and the packages after running

```bash
source /opt/ros/jazzy/setup.bash          # ROS 2 itself
source ~/ras_ws/install/setup.bash        # YOUR packages (after colcon build)
```

`~/.bashrc` is a script that runs every time you open a terminal: adding those lines there (as in [Setup](Environment-Setup)) saves you from typing them.

---

## References

- [ROS 2 Jazzy documentation](https://docs.ros.org/en/jazzy/)
- [Introducing turtlesim and rqt](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim/Introducing-Turtlesim.html)
- [Understanding nodes](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) · [topics](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) · [services](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html) · [parameters](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html)

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Environment Setup](Environment-Setup) | [1 · ROS 2 Basics](ROS-Environments) | [📝 CLI Activity](Activity) |
