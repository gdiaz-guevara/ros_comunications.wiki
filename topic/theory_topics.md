🏠 [Home](Home) › [3 · Topics](ROS-Topics) › **Topics Theory**

# 3 · Topics — Theory

## 1. What is a topic?

A **topic** is a named channel that carries messages of **one type** between nodes.

```mermaid
flowchart LR
    P1["camera node<br/>(publisher)"] -- "/image" --> T(("topic<br/>/image"))
    T --> S1["face detector<br/>(subscriber)"]
    T --> S2["recorder<br/>(subscriber)"]
    P2["second camera<br/>(publisher)"] -- "/image" --> T
```

| Property | Meaning |
|----------|---------|
| **Anonymous** | The publisher does not know who listens and the subscriber does not know who publishes. They only agree on the **topic name** and the **message type** |
| **Many‑to‑many** | One topic can have several publishers and several subscribers |
| **Typed** | All the messages of a topic have the same type. A publisher of `String` and a subscriber of `Int32` on the same topic will **not** connect |
| **Asynchronous** | The publisher sends and continues; it does not wait for an answer. Each subscriber processes the message when it arrives |

> 💡 Analogy: a **radio station**. The station (publisher) broadcasts on a frequency (topic name). Anyone who tunes in (subscriber) hears it. Nobody answers back.

**Why is this useful?** Instead of one giant program, the robot is made of small nodes that you can test, replace and reuse. The face detector does not care whether the images come from a real camera, a simulator or a recording.

---

## 2. Messages

A **message** is the data that travels on a topic. Its type is written `package/msg/Name`, and its fields are defined in a `.msg` file:

| Type | Fields (`ros2 interface show <type>`) | Typical use |
|------|----------------------------------------|-------------|
| `std_msgs/msg/String` | `string data` | Text |
| `std_msgs/msg/Int32` | `int32 data` | An integer |
| `std_msgs/msg/Float32` | `float32 data` | A decimal number |
| `std_msgs/msg/Bool` | `bool data` | True / false |
| `geometry_msgs/msg/Vector3` | `float64 x`, `float64 y`, `float64 z` | A 3D vector |
| `geometry_msgs/msg/Twist` | `Vector3 linear`, `Vector3 angular` | Velocity command of a robot |
| `turtlesim/msg/Pose` | `float32 x`, `y`, `theta`, `linear_velocity`, `angular_velocity` | Position of the turtle |

Messages can contain other messages: `Twist` contains two `Vector3`, so in Python you write `msg.linear.x`.

| Package | Contents |
|---------|----------|
| `std_msgs` | Simple types (string, int, float, bool) |
| `geometry_msgs` | Geometry: vectors, points, poses, velocities |
| `sensor_msgs` | Sensors: laser scans, images, IMU, GPS |
| `nav_msgs` | Navigation: odometry, paths, maps |

If none fits your data, you can create your own message — that is [module 6](custom).

---

## 3. The queue size (QoS depth)

When you create a publisher or a subscriber you give a number, usually `10`:

```python
node.create_publisher(String, 'chatter', 10)
```

It is the size of the **queue**: if messages arrive faster than they are processed, up to 10 are kept and the oldest are dropped. For this course, `10` is always fine.

---

## 4. The life of a ROS 2 node in Python

Every node of the course follows the same steps:

```mermaid
flowchart LR
    A["rclpy.init()<br/>start ROS 2"] --> B["rclpy.create_node('name')<br/>create the node"]
    B --> C["create publishers,<br/>subscribers, timers…"]
    C --> D["rclpy.spin(node)<br/>or a while loop"]
    D --> E["node.destroy_node()<br/>rclpy.try_shutdown()"]
```

You will see these steps in every file of the next pages.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Topics Overview](ROS-Topics) | [3 · Topics](ROS-Topics) | [Publisher](publisher) |
