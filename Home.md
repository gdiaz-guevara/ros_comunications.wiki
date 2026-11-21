# 🤖 ROS 2 Communications — Course Wiki

Welcome! This wiki teaches the **foundations of ROS 2**: how programs (nodes) talk to each other with **topics** and **services**, how to configure them with **parameters**, how to start many of them with **launch files** and, at the end, how to make ROS 2 talk to **real hardware** (Arduino and ESP32) programmed with **PlatformIO**.

Every example was written for and **tested on ROS 2 Jazzy (Ubuntu 24.04)**. All the code is written with **plain functions** (no classes), so you can focus on ROS and not on object‑oriented programming.

> 🚀 **New here? Start with [Environment Setup](Environment-Setup)** — it installs everything you need in one go.

---

## 🗺️ Learning path

Follow the modules **in order**: each one uses what you built in the previous one.

```mermaid
flowchart LR
    A["0. Setup"] --> B["1. ROS 2 basics<br/>(turtlesim)"]
    B --> C["2. Workspace<br/>& packages"]
    C --> D["3. Topics"]
    D --> E["4. Services"]
    E --> F["5. Timers"]
    F --> G["6. Custom<br/>interfaces"]
    G --> H["7. Parameters"]
    H --> I["8. Launch files"]
    I --> J["9. Arduino & ESP32<br/>(PlatformIO)"]
```

---

## 📚 Course modules

| # | Module | What you will build | Start here | Activity |
|---|--------|---------------------|------------|----------|
| 0 | **Environment Setup** | ROS 2 Jazzy, turtlesim, a workspace with the course code | [Setup](Environment-Setup) | — |
| 1 | **ROS 2 basics** | Drive turtlesim and inspect nodes, topics, services and parameters from the terminal | [ROS 2 Basics](ROS-Environments) | [CLI Activity](Activity) |
| 2 | **Workspace & packages** | Your own workspace and Python package | [Workspace](workspace) | — |
| 3 | **Topics** | A publisher, a subscriber, and a node that drives the turtle | [Topics](ROS-Topics) | [Topics Activity](activity_topic) |
| 4 | **Services** | A calculator server and its client | [Services](service_index) | [Services Activity](service_activity) |
| 5 | **Timers** | A publisher that runs at a fixed rate | [Timers](timer) | — |
| 6 | **Custom interfaces** | Your own message (`RobotStatus`) and service (`AddThreeInts`) | [Custom Interfaces](custom) | — |
| 7 | **Parameters** | A node you configure from the terminal without editing code | [Parameters](parameter) | — |
| 8 | **Launch files** | One command that starts several configured nodes | [Launch Files](launch) | [Integration Activity](activity_custom) |
| 9 | **Arduino & ESP32 (PlatformIO)** | ROS 2 turns on an LED, reads a sensor and moves a servo — by USB and by WiFi | [PlatformIO & Arduino](platformio_intro) | [Final Project](platformio_activity) |

> 🆘 Stuck? Check **[Troubleshooting & FAQ](Troubleshooting)** — it collects the most common errors of the course and how to fix them.

---

## 🧭 How to use this wiki

- Use the **sidebar** to jump to any page. Every page also has **⬅️ Previous / Next ➡️** links at the bottom.
- Code blocks are **complete and copy‑paste ready**. When a block is only a fragment, the text says exactly where it goes.
- Commands are run from the **root of your workspace** (`~/ras_ws`) unless stated otherwise.
- Boxes like these highlight important information:

> 💡 **Tip** — a shortcut or good practice.

> ⚠️ **Warning** — a common mistake that will break your build.

> ✅ **Checkpoint** — what you should see if everything works. If you don't, stop and fix it before continuing.

---

## 🧩 Course repository

All the reference code lives in **[gdiaz-guevara/ros_comunications](https://github.com/gdiaz-guevara/ros_comunications)**:

```text
ros_comunications/
├── ras_topics/            # Modules 3, 5, 6, 7, 8 — publishers, subscribers, timers, parameters, launch files
├── ras_services/          # Modules 4, 6 — service servers and clients
├── ras_custom_interface/  # Module 6 — RobotStatus.msg and AddThreeInts.srv
├── arduinobot_firmware/   # Module 9 — ROS 2 nodes that talk to the Arduino (serial) and the ESP32 (WiFi)
└── ras_firmware/          # Module 9 — PlatformIO projects (the code that runs on the boards)
```

| Package | Executables (`ros2 run <package> <executable>`) |
|---------|-----------------------------------------------|
| `ras_topics` | `publisher`, `subscriber`, `turtle_driver`, `pose_listener`, `timer_publisher`, `robot_status_publisher`, `robot_status_subscriber`, `robot_status_params` |
| `ras_services` | `sum_server`, `sum_client`, `add_three_server`, `add_three_client` |
| `arduinobot_firmware` | `transmitter`, `receiver`, `wifi_transmitter`, `wifi_receiver` |

> 💡 You will **write these packages yourself** in your workspace, following each page. Keep the repository cloned **outside** the workspace (`~/ros_comunications`) and use it to compare when something does not work ([Setup § 3](Environment-Setup#3-create-your-workspace-and-download-the-reference-code)).

---

## ➡️ What comes next?

After this wiki, continue with **[ROS 2 Applications](https://github.com/gdiaz-guevara/ros_applications/wiki)**: TF2, robot models (URDF), simulation with Gazebo, SLAM, autonomous navigation, ros2_control and MoveIt.
