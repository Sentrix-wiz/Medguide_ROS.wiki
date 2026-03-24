# MedGuide-ROS: Autonomous Hospital Delivery System

<div align="center">
  <img src="images/hero_robot.png" alt="MedGuide-ROS Hero" width="80%">
  <br>
  <p><b>A highly reliable, multi-room autonomous mobile robot (AMR) platform built on ROS2.</b></p>
  
  [![ROS2](https://img.shields.io/badge/ROS2-Humble-22314E?logo=ros&logoColor=white)](https://docs.ros.org/en/humble/)
  [![Nav2](https://img.shields.io/badge/Nav2-Stack-green?logo=robotics)](https://navigation.ros.org/)
  [![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)](https://python.org)
</div>

---

## 📖 Project Overview

**MedGuide-ROS** is an advanced autonomous robotics framework meticulously engineered for repeatable, collision-free supply delivery within constrained hospital environments. Leveraging the modern ROS2 Humble middleware and the Navigation2 (Nav2) stack, the system orchestrates complex multi-room dispatch missions with a strong emphasis on reliability, observability, and safety.

This project was developed both as a functional delivery prototype and a **statistical research framework** to evaluate how local planner parameters (like Dynamic Window Approach limits) and costmap inflations influence mission success rates in dynamically changing indoor spaces.

### Real-World Use Case

In crowded medical facilities, nursing staff spend significant hours transporting medications, lab samples, and sterile supplies between pharmacies and patient rooms. MedGuide-ROS abstracts this logistical friction. Through its intuitive PyQt5 Dashboard, a hospital operator can dispatch the robot to sequential target rooms (e.g., Dock → Room A → Room B → Room C), allowing the robot to navigate narrow corridors avoiding moving personnel and medical equipment entirely autonomously.

### ✨ Key Features

- **Multi-Room Mission Sequencing**: High-level Finite State Machine (HFSM) allowing the robot to accept a queue of waypoints and execute them sequentially.
- **Parametric Cone LiDAR Safety**: A dedicated, ultra-low latency safety node that directly filters raw `LaserScan` data to execute immediate E-Stops, bypassing the navigation stack completely.
- **Automated Experimentation Framework**: Built-in 40-trial batch runner with CSV telemetry logging, enabling statistical analysis of path efficiency and completion rates.
- **Sci-Fi Command Dashboard**: An asynchronous PyQt5 UI providing live telemetry, system health diagnostics, and direct teleoperation override.
- **Sim-to-Real Ready**: Seamless zero-code transition from Gazebo simulation to physical TurtleBot3 hardware using dynamic parameter loading.

### Target Users

- **Robotics Researchers** analyzing the statistical impact of `nav2_params` on dynamic obstacle avoidance.
- **Hospital Logistics Teams** looking for a highly decoupled, extensible AMR delivery baseline.
- **ROS2 Developers** seeking a production-grade template demonstrating strict separation of UI, Orchestration, and Functional Robotics logic.

---

## 🗺️ Documentation Directory

Welcome to the MedGuide-ROS Wiki. Navigate to the pages below for deep-dive technical documentation:

| Section | Description |
| :--- | :--- |
| **[Installation](Installation.md)** | Step-by-step guide to cloning, building, and sourcing the workspace on Ubuntu 22.04. |
| **[Architecture](Architecture.md)** | Deep dive into the 3-layer system design, FSM orchestrator, and ROS2 node graphs. |
| **[Usage](Usage.md)** | How to launch the stack, operate the Sci-Fi Dashboard, and trigger automated missions. |
| **[Modules & Interfaces](Modules.md)** | Explanation of folder structure, core nodes (`medguide_robot`), and custom messages (`medguide_msgs`). |
| **[Hardware Integration](Hardware.md)** | Sim-to-Real transfer methodology, network requirements, and TurtleBot3 Burger setup. |
| **[Troubleshooting](Troubleshooting.md)** | Solutions to common ROS2 Domain ID conflicts, Nav2 timeouts, and GUI threading issues. |
| **[Contributing](Contributing.md)** | Guidelines for extending the state machine or adding new UI panels. |

---

*For historical context and original deep-dive component logs, visit the [DeepWiki Reference Reference](https://deepwiki.com/Sentrix-wiz/Medguide_ROS/).*
