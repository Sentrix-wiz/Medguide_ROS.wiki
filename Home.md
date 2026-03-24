# MedGuide-ROS Overview

![Gazebo Hospital](https://github.com/Sentrix-wiz/Medguide_ROS/raw/ac05bb27/docs/images/gazebo_hospital.png)

MedGuide-ROS is an autonomous mobile robot system designed for repeatable supply delivery within hospital environments. Built on ROS2 Humble, Nav2, and Gazebo, the project provides a full-stack solution including a custom simulation environment, a multi-layer control architecture, and an automated experimentation framework for research validation.

The system was developed to investigate how navigation parameters—such as costmap inflation, trajectory rollout horizons, and goal tolerances—influence mission success rates in constrained indoor corridors.

## System Architecture Layers

MedGuide-ROS utilizes a three-layer decoupled architecture to separate high-level user interaction from low-level robotics primitives.

1. **Dashboard Control Layer**: A PyQt5-based graphical user interface (GUI) that acts as the primary command console. It handles mode switching, manual teleoperation, and experiment initiation.
2. **Orchestration Layer**: Managed by the `experiment_orchestrator`, this layer maintains the system lifecycle and handles the transition between states such as `LAUNCHING`, `IDLE`, and `AUTONOMOUS`.
3. **Functional Robotics Layer**: Comprises the core ROS2 nodes that handle sensing, navigation, safety, and logging.

### Key Subsystems

#### 1. Autonomous Navigation (Nav2)
The system uses the Nav2 stack with a DWB (Dynamic Window Approach) local planner. It is configured specifically for hospital corridors with a 0.05m/px resolution map. The navigation behavior is driven by the `mission_scheduler`, which dispatches goals to various rooms (e.g., `room_a`, `room_b`, `room_c`) defined in the system parameters.

#### 2. LiDAR Safety Layer
An independent `obstacle_detector` node implements a parametric cone filter. It processes raw `LaserScan` data to detect obstacles in the robot's immediate path and triggers an emergency stop (`/emergency_stop`) if a collision is imminent, bypassing the standard navigation planner for immediate safety.

#### 3. Experimentation & Logging
The framework includes an automated N-trial runner. The `mission_logger` captures telemetry into CSV files, recording success rates, mission durations, and path efficiency. These logs are used by the `analyze_results.py` script to perform statistical significance testing.

## Repository Structure

The repository is organized into a standard ROS2 workspace with additional directories for documentation and research data.

- `src/medguide_robot` - Core robotics nodes
- `src/medguide_msgs` - Custom message and service definitions
- `maps/` - YAML and PGM files for mapping
- `worlds/` - Gazebo simulations
- `experiments/` - Output logs and analysis tools
- `docs/` - Project documentation and media

## Further Documentation

This wiki is divided into the following sections for deep-dive technical coverage:

- **[Getting Started & Repository Layout](https://deepwiki.com/Sentrix-wiz/Medguide_ROS/1.1-getting-started-and-repository-layout)**: Installation, building with `colcon`, and running the `run_project.sh` script.
- **[System Architecture & Node Graph](https://deepwiki.com/Sentrix-wiz/Medguide_ROS/1.2-system-architecture-and-node-graph)**: Detailed analysis of the FSM (Finite State Machine) and communication middleware.
- **[Custom ROS2 Interfaces (medguide_msgs)](https://deepwiki.com/Sentrix-wiz/Medguide_ROS/2-custom-ros2-interfaces-(medguide_msgs))**: Reference for `SystemState.msg`, `MissionStatus.msg`, and the `SetMode.srv` service.
- **[Core Nodes (medguide_robot)](https://deepwiki.com/Sentrix-wiz/Medguide_ROS/3-core-nodes-(medguide_robot))**: Implementation details for the orchestrator, scheduler, and safety nodes.
- **[Dashboard (PyQt5 GUI)](https://deepwiki.com/Sentrix-wiz/Medguide_ROS/4-dashboard-(pyqt5-gui))**: Details on the RosBridge and UI event handling.
- **[Navigation Stack & Configuration](https://deepwiki.com/Sentrix-wiz/Medguide_ROS/5-navigation-stack-and-configuration)**: Tuning parameters for AMCL, DWB, and costmaps.
- **[Experimentation Framework](https://deepwiki.com/Sentrix-wiz/Medguide_ROS/7-experimentation-framework)**: How to run batch trials and analyze the resulting CSV data.
- **[Real Robot Deployment](https://deepwiki.com/Sentrix-wiz/Medguide_ROS/9-real-robot-deployment)**: Guidelines for Sim-to-Real transfer using physical TurtleBot3 hardware.
