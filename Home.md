<div align="center">
  <img src="https://github.com/Sentrix-wiz/Medguide_ROS/raw/ac05bb27/docs/images/gazebo_hospital.png" alt="MedGuide-ROS" width="100%">

  # 🤖 MedGuide-ROS

  **Autonomous Multi-Room Hospital Delivery System via ROS2 & Nav2**

  [![ROS2](https://img.shields.io/badge/ROS2-Humble-22314E?logo=ros&logoColor=white)](https://docs.ros.org/en/humble/)
  [![Nav2](https://img.shields.io/badge/Nav2-Stack-green?logo=robotics)](https://navigation.ros.org/)
  [![Python 3.10](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)](https://python.org)
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

  <p align="center">
    <a href="1.1-getting-started-and-repository-layout.md"><b>Get Started</b></a> •
    <a href="1.2-system-architecture-and-node-graph.md"><b>Architecture</b></a> •
    <a href="4-dashboard-(pyqt5-gui).md"><b>UI Dashboard</b></a> •
    <a href="#-core-subsystems"><b>Subsystems</b></a>
  </p>
</div>

---

## 🚀 System Overview

**MedGuide-ROS** is a robust, autonomous mobile robot (AMR) system engineered for highly repeatable supply delivery operations within constrained hospital environments. Built on an advanced robotics stack comprising **ROS2 Humble**, **Nav2**, and **Gazebo**, this platform provides a complete end-to-end solution: from simulated hospital environments to a multi-layer autonomy orchestrator and statistical research framework.

> **💡 Mission Statement:** To eliminate the friction of intra-facility medical supply transport by providing a completely autonomous, collision-free, and highly observable robotics platform capable of complex multi-room dispatch.

---

## ✨ Key Features

- **🎯 Precision Navigation:** Advanced DWB (Dynamic Window Approach) local planning optimized for narrow hospital corridors, powered by the Nav2 stack.
- **🛡️ Multi-Layer Safety Engineering:** Independent LiDAR-based cone-filtering obstacle detection that bypasses the navigation stack for instantaneous E-Stops.
- **🕹️ Sci-Fi Command Console:** A visually stunning PyQt5 dashboard providing real-time telemetry, mode switching, and direct teleoperation override.
- **📊 Automated Analytics:** Built-in N-trial experimentation run-loops with comprehensive CSV telemetry logging and Python-based statistical analysis tools.
- **🔄 Decoupled Architecture:** Clean separation of concerns across a 3-layer architecture (UI, Orchestration, Functional Robotics) interconnected via custom ROS2 interfaces.

---

## 🏗️ High-Level Architecture

MedGuide-ROS achieves flexibility and resilience through a strict, three-layer decoupling of logic:

1. **Dashboard Control Layer:** Provides human operators with a tactical view of the robot’s health and mission progress, completely abstracted from the underlying nodes.
2. **Orchestration Layer:** A robust Finite State Machine (`experiment_orchestrator`) that owns the system lifecycle (`LAUNCHING` → `IDLE` → `AUTONOMOUS`).
3. **Functional Robotics Layer:** The execution backbone consisting of specialized ROS2 nodes for path scheduling, local planning, and collision mitigation.

```mermaid
graph TD
    A[PyQt5 Dashboard] <-->|SetMode.srv / Telemetry| B(Experiment Orchestrator FSM)
    B <-->|Lifecycle Mgmt| C{Nav2 Stack}
    C <-->|Sensors / Odometry| D[TurtleBot3 Hardware / Gazebo]
    E[LiDAR Safety Layer] -->|/emergency_stop| F[Mission Scheduler]
    F -->|NavigateToPose| C
    style A fill:#2d3436,stroke:#0984e3,stroke-width:2px,color:#fff
    style B fill:#0984e3,stroke:#74b9ff,stroke-width:2px,color:#fff
    style C fill:#00b894,stroke:#55efc4,stroke-width:2px,color:#fff
    style E fill:#d63031,stroke:#ff7675,stroke-width:2px,color:#fff
```

---

## 🧩 Core Subsystems

Dive deeper into the modular components that power MedGuide-ROS. Each subsystem is thoroughly documented in its respective section:

| Subsystem | Description | Documentation |
| :--- | :--- | :--- |
| **Command & Control** | PyQt5 asynchronous GUI bridging user commands to ROS2 topics. | [Dashboard GUI](4-dashboard-(pyqt5-gui).md) |
| **Mission Orchestration** | The central state-machine and multi-room sequential dispatcher. | [Core Nodes](3-core-nodes-(medguide_robot).md) |
| **Safety Layer** | Raw `LaserScan` filtering for 360-degree environmental awareness and E-Stops. | [Obstacle Detector](3.3-obstacle-detector-and-safety-layer.md) |
| **Navigation & Mapping** | AMCL localization and DWB parameters configured for the `hospital_map.yaml`. | [Nav2 Config](5-navigation-stack-and-configuration.md) |
| **Custom Middleware** | Strongly-typed `.msg` and `.srv` definitions forming the network contract. | [ROS2 Interfaces](2-custom-ros2-interfaces-(medguide_msgs).md) |
| **Research Validation** | Automated 40-trial runs evaluating trajectory influence on mission success. | [Experimentation](7-experimentation-framework.md) |

---

## 🏁 Getting Started

Ready to deploy MedGuide-ROS in simulation or on physical hardware? Check out the initial setup guide to get your workspace built and running within minutes:

👉 **[Read the Quick Start & Installation Guide](1.1-getting-started-and-repository-layout.md)**

---
<p align="center"><i>Engineered for the future of healthcare robotics.</i></p>
