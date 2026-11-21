🏠 [Home](Home) › **3 · Topics**

# 3 · Topics

Topics are **the most used communication in ROS 2**: sensors publish their readings, controllers publish motor commands, and any node that needs that data subscribes.

**In this module you will write, in the package `ras_topics`:**

| File | Executable | What it does |
|------|------------|--------------|
| `publisher.py` | `publisher` | Publishes `"Hello ROS 2! Count: N"` on `/chatter` twice per second |
| `subscriber.py` | `subscriber` | Prints every message it receives on `/chatter` |
| `turtle_driver.py` | `turtle_driver` | Publishes velocities on `/turtle1/cmd_vel`: the turtle draws a circle |
| `pose_listener.py` | `pose_listener` | Subscribes to `/turtle1/pose` and prints the turtle position |

```mermaid
flowchart LR
    P["publisher"] -- "/chatter<br/>std_msgs/msg/String" --> S["subscriber"]
    D["turtle_driver"] -- "/turtle1/cmd_vel<br/>geometry_msgs/msg/Twist" --> T["turtlesim"]
    T -- "/turtle1/pose<br/>turtlesim/msg/Pose" --> L["pose_listener"]
```

**Before you start:** you have the workspace `~/ras_ws` and the package `ras_topics` from [module 2](package).

## Pages

1. [Theory: topics and messages](theory_topics)
2. [Writing a publisher](publisher)
3. [Writing a subscriber](subscriber)
4. [Register, build and run](integrate_topic)
5. 📝 [Topics activity](activity_topic)

> 💡 **About the code style.** All the nodes of this course are written with **plain functions** and **global variables** — no classes. A *global variable* is created outside every function, so all the functions of the file (for example `main()` and a callback) can use the same `node` or publisher. Inside a function, `global node, pub` tells Python *"I mean the shared variables, not new local ones"*.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Creating a Package](package) | [3 · Topics](ROS-Topics) | [Topics Theory](theory_topics) |
