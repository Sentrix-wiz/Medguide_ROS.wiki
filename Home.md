# MedGuide-ROS: Autonomous Multi-Room Hospital Delivery System

## System Overview

MedGuide-ROS is an autonomous mobile robot (AMR) system engineered for highly repeatable supply delivery operations within constrained hospital environments. Built upon ROS2 Humble, the Navigation2 (Nav2) stack, and Gazebo, this platform provides a comprehensive end-to-end solution. It encompasses a simulated hospital environment, a multi-layer autonomy orchestrator, and a statistical research framework.

The primary objective of this project is to eliminate the friction of intra-facility medical supply transport by providing a completely autonomous, collision-free, and highly observable robotics platform capable of complex multi-room dispatch.

## Key Subsystems

- **Precision Navigation**: Advanced Dynamic Window Approach (DWB) local planning optimized for narrow hospital corridors, powered by the Nav2 stack.
- **Multi-Layer Safety Engineering**: Independent LiDAR-based cone-filtering obstacle detection that bypasses the navigation stack for instantaneous emergency stops.
- **Command Console**: A PyQt5 dashboard providing real-time telemetry, mode switching, and direct teleoperation override.
- **Automated Analytics**: Built-in N-trial experimentation run-loops with comprehensive CSV telemetry logging and Python-based statistical analysis tools.
- **Decoupled Architecture**: Clean separation of concerns across a 3-layer architecture (UI, Orchestration, Functional Robotics) interconnected via custom ROS2 interfaces.

## High-Level Architecture

MedGuide-ROS utilizes a strict, three-layer decoupling of logic to ensure flexibility and system resilience:

1. **Dashboard Control Layer**: Provides human operators with a tactical view of the robot’s health and mission progress, fully abstracted from the underlying ROS2 nodes.
2. **Orchestration Layer**: A robust Finite State Machine (`experiment_orchestrator`) that manages the system lifecycle.
3. **Functional Robotics Layer**: The execution backbone consisting of specialized ROS2 nodes for path scheduling, local planning, and collision mitigation.

```mermaid
graph TD
    A[PyQt5 Dashboard] <-->|SetMode.srv / Telemetry| B(Experiment Orchestrator FSM)
    B <-->|Lifecycle Mgmt| C{Nav2 Stack}
    C <-->|Sensors / Odometry| D[TurtleBot3 Hardware / Gazebo]
    E[LiDAR Safety Layer] -->|/emergency_stop| F[Mission Scheduler]
    F -->|NavigateToPose| C
```

## Documentation Directory

The documentation is divided into the following key sections for deep-dive technical coverage:

- **[Getting Started & Repository Layout](1.1-getting-started-and-repository-layout.md)**: Installation, building with the `colcon` build system, and running the initialization scripts.
- **[System Architecture & Node Graph](1.2-system-architecture-and-node-graph.md)**: Detailed analysis of the Finite State Machine and communication middleware.
- **[Custom ROS2 Interfaces](2-custom-ros2-interfaces-(medguide_msgs).md)**: Technical reference for system state messages and orchestration services.
- **[Core Nodes](3-core-nodes-(medguide_robot).md)**: Implementation details for the orchestrator, scheduler, and safety nodes.
- **[Dashboard GUI](4-dashboard-(pyqt5-gui).md)**: Architecture of the PyQt5 asynchronous GUI bridging user commands to ROS2 topics.
- **[Navigation Stack & Configuration](5-navigation-stack-and-configuration.md)**: Tuning parameters for AMCL, DWB, and costmaps.
- **[Experimentation Framework](7-experimentation-framework.md)**: Methodology for running batch trials and analyzing the resulting experimental data.
- **[Real Robot Deployment](9-real-robot-deployment.md)**: Guidelines and parameter differences for Sim-to-Real transfer using physical TurtleBot3 hardware.

## Additional Resources

For more detailed historical context, original specifications, and comprehensive deep dives, please refer to the extensive auto-generated documentation via DeepWiki:

[DeepWiki Documentation: Medguide_ROS](https://deepwiki.com/Sentrix-wiz/Medguide_ROS/1-medguide-ros)
