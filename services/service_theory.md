# ROS 2 Jazzy - Service Guide

## Introduction

This guide is oriented to cover about services in ROS 2 Jazzy, step-by-step.

Covering from theory, implementation of servers and clients, building the package and testing the learned with an activity.

## What are Services?

A **service** in ROS 2 connects two nodes in a **synchronous exchange**:

- A **client** sends a **request**.
- A **server** processes the request and sends back a **response**.

This makes services perfect for tasks like:

### Key Features

- **Synchronous communication:** Client waits for a response.
- **Two-way interaction:** Unlike topics that are one-way.
- **Strongly typed:** each service has a specific type that relates the *request* and *response*.

### Server–Client Model

- **Server**: Provides the service, defines how to handle incoming requests, and creates responses.
- **Client**: Sends the request, waits for the server’s response, and uses the returned data.

### Why are services important?

Services are essential when you need to manage requests for processes and the tasks are **event-driven**, for example, asking a calculation for a move based on the structure of the robot.

## Services and `.srv` Files

Every ROS 2 service is defined by a **`.srv` file**.

- These files describe the **request** and **response** data structures, separated by three dashes `---`
- Located in the `srv/` folder of a ROS 2 package.

Example:

```srv
# Example: AddTwoInts.srv
# Request
int64 a
int64 b
---
# Response
int64 sum
```

Some common examples are:

- `std_srvs` --> Standard services like empty, set boolean and trigger.
- Turtlesim services --> Oriented to spawn, set color, kill or teleport turtles.
- Services for specific packages like *navigation*, *moveit*, *geography*, among others.

Navigation
- [Go to: Home](Home)
- [⬅️ Back to Index](service_index)
- [➡️ Next: Service Server](service_server)
