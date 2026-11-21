🏠 [Home](Home) › [1 · ROS 2 Basics](ROS-Environments) › **📝 CLI Activity**

﻿# 📝 Activity 1 — ROS 2 from the Terminal

**Goal:** practice the core ROS 2 commands of [module 1](ROS-Environments) — nodes, topics, services, parameters and the workspace — **without writing code**.

**You need:** ROS 2 Jazzy, `turtlesim` and `colcon` ([Setup](Environment-Setup)). Open **4 terminals**; the table says which one to use in each step.

| Terminal | Use |
|----------|-----|
| A | `turtlesim_node` (keep it running) |
| B | `turtle_teleop_key` (keep it running) |
| C | Inspection commands |
| D | `ros2 topic echo` / `ros2 topic pub` |

> 📄 **Report:** for every step, copy the command and its output into your report and answer the question in *italics*.

---

## Part 1 — Workspace

```bash
mkdir -p ~/ras_ws/src
cd ~/ras_ws
colcon build
source install/setup.bash
ls
```

*Which folders appeared next to `src/`? What is each one for?* (Hint: [module 2](workspace).)

> 💡 Even with an empty `src/`, `colcon build` creates `build/`, `install/` and `log/`.

---

## Part 2 — Nodes

1. **Terminal A:** `ros2 run turtlesim turtlesim_node`
2. **Terminal B:** `ros2 run turtlesim turtle_teleop_key` — click on it and move the turtle with the arrows.
3. **Terminal C:**

   ```bash
   ros2 node list
   ros2 node info /turtlesim
   ros2 node info /teleop_turtle
   ```

*In one sentence: what does `ros2 node info` show? Which topic does `/teleop_turtle` publish that `/turtlesim` subscribes to?*

---

## Part 3 — Topics

1. **Terminal C:**

   ```bash
   ros2 topic list -t
   ros2 topic info /turtle1/pose
   ros2 topic info /turtle1/cmd_vel
   ros2 interface show turtlesim/msg/Pose
   ```

   *Write the message type of each topic and how many publishers and subscribers it has.*

2. **Terminal D:** `ros2 topic echo /turtle1/pose` and move the turtle with terminal B.

   *Which fields change when the turtle moves forward? And when it only turns?*

3. **Terminal C:** `ros2 topic hz /turtle1/pose` — *how many times per second does turtlesim publish its pose?*

4. Stop the echo in terminal D (Ctrl+C) and publish a velocity yourself:

   ```bash
   ros2 topic pub --rate 1 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.0}}"
   ```

   *What happens if you change `angular.z` to `0.0`? And to `-1.0`? What is the difference between `--rate 1` and `--once`?*

5. **Terminal C:** `rqt_graph` — take a screenshot with turtlesim, teleop and your `topic pub` running.

---

## Part 4 — Services

**Terminal C** (stop the `topic pub` of terminal D first):

```bash
ros2 service list
ros2 service type /turtle1/teleport_absolute
ros2 interface show turtlesim/srv/TeleportAbsolute
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 5.0, y: 5.0, theta: 1.57}"
ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 8.0, theta: 0.0, name: 'turtle2'}"
ros2 service call /reset std_srvs/srv/Empty "{}"
```

*What did `/spawn` answer? What happened to `turtle2` after `/reset`? Explain with your own words how calling a service differs from publishing on a topic (request/response vs a continuous stream).*

---

## Part 5 — Parameters

**Terminal C:**

```bash
ros2 param list /turtlesim
ros2 param get /turtlesim background_r
ros2 param set /turtlesim background_r 200
ros2 param set /turtlesim background_g 200
ros2 param set /turtlesim background_b 200
ros2 service call /clear std_srvs/srv/Empty "{}"
ros2 param dump /turtlesim > turtle_params.yaml
```

*Why is the `/clear` call needed to see the new color?* Then close turtlesim, start it again, and load your file:

```bash
ros2 param load /turtlesim turtle_params.yaml
ros2 service call /clear std_srvs/srv/Empty "{}"
```

*Did the color come back?* (Ignore the `read-only` lines; see [module 1 § 3.5](ROS-Environments#35-parameters).)

---

## ⭐ Bonus — Draw with services only

Using only `ros2 service call` (`/turtle1/set_pen`, `/turtle1/teleport_absolute`), draw a **square** with a colored pen. Add the list of commands to your report.

---

## Deliverables

- Report (PDF) with the commands, outputs, screenshots (`rqt_graph`, the turtle with the new background, your bonus drawing) and answers.
- The file `turtle_params.yaml`.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `ros2: command not found` | Run `source /opt/ros/jazzy/setup.bash` (or add it to `~/.bashrc`, see [Setup](Environment-Setup)) |
| The turtle does not move with the arrows | Click on terminal B: it must have the keyboard focus |
| The background color did not change | Call `/clear` after setting the parameters |
| You see turtles or topics you did not create | A classmate uses your `ROS_DOMAIN_ID`. See [Setup § 4](Environment-Setup#4-use-your-own-ros_domain_id-important-in-class) |

## References

- [ROS 2 Jazzy documentation](https://docs.ros.org/en/jazzy/)
- [Introducing turtlesim and rqt](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim/Introducing-Turtlesim.html)

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [ROS 2 Basics](ROS-Environments) | [1 · ROS 2 Basics](ROS-Environments) | [Workspace](workspace) |
