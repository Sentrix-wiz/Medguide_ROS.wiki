# Core Nodes (medguide\_robot)

The `medguide_robot` package contains the functional logic for the MedGuide-ROS system. It consists of six Python ROS2 nodes that manage everything from high-level mission orchestration and experiment automation to low-level LiDAR safety filtering and system health monitoring.

## Functional Overview

The nodes are organized into a three-layer hierarchy: the **Orchestration Layer** (FSM and mode management), the **Functional Layer** (navigation and safety), and the **Monitoring Layer** (logging and diagnostics).

### Node Inventory

| Node Name | File | Primary Responsibility |
| --- | --- | --- |
| `experiment_orchestrator` | `experiment_orchestrator_node.py` | Manages system lifecycle, subprocesses, and N-trial loops. |
| `mission_scheduler` | `mission_scheduler_node.py` | Nav2 ActionClient that sequences room-to-room deliveries. |
| `obstacle_detector` | `obstacle_detector_node.py` | LiDAR-based safety layer with parametric cone filtering. |
| `sensor_monitor` | `sensor_monitor_node.py` | Tracks statistics for `/scan` and `/odom` topics. |
| `mission_logger` | `mission_logger_node.py` | Records mission events and performance metrics to CSV/JSON. |
| `diagnostics` | `diagnostics_node.py` | Aggregates node health into a unified `/system_health` report. |

Sources: [README.md126-135](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L126-L135 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L126-L135") [src/medguide\_robot/config/robot\_params.yaml1-44](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/robot_params.yaml#L1-L44 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/robot_params.yaml#L1-L44")

## System Interaction Graph

The following diagram illustrates how the core nodes interact via ROS2 topics and services, bridging the natural language concepts of "Safety" and "Missions" to specific code entities.

### Core Logic & Data Flow

Sources: [README.md104-124](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L104-L124 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L104-L124") [src/medguide\_robot/config/robot\_params.yaml3-21](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/robot_params.yaml#L3-L21 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/robot_params.yaml#L3-L21")

## Functional Groups

### 1. Experiment Orchestrator

The `experiment_orchestrator` acts as the system's "brain." It maintains the global state machine (OFFLINE, IDLE, TELEOP, etc.) and is responsible for launching the navigation stack and Gazebo as subprocesses. It also handles the logic for running automated batches of missions for research data collection.

For details, see [Experiment Orchestrator](3.1-experiment-orchestrator.md "3.1-experiment-orchestrator.md").

### 2. Mission Scheduler

The `mission_scheduler` manages the delivery logic. It reads room coordinates from `robot_params.yaml`, sequences goals (e.g., `room_a` -> `room_b` -> `dock`), and communicates with the Nav2 `NavigateToPose` action server. It also monitors battery levels and distance traveled.

For details, see [Mission Scheduler](3.2-mission-scheduler.md "3.2-mission-scheduler.md").

### 3. Obstacle Detector & Safety Layer

The `obstacle_detector` provides a redundant safety mechanism independent of Nav2's costmaps. It processes raw LiDAR data through a parametric cone filter (defaulting to a 45° front-facing cone) and triggers an emergency stop if an object enters the `obstacle_threshold_m` (default 0.18m).

For details, see [Obstacle Detector & Safety Layer](3.3-obstacle-detector-and-safety-layer.md "3.3-obstacle-detector-and-safety-layer.md").

### 4. Diagnostics & Monitoring

This group includes three nodes that ensure system reliability and data integrity:

* **Sensor Monitor**: Validates that LiDAR and Odometry frequencies are within expected ranges.
* **Diagnostics**: Aggregates heartbeats and status from all nodes into a JSON-based health topic.
* **Mission Logger**: The primary data sink for experiments, writing mission results to the `logs/` directory.

For details, see [Diagnostics, Sensor Monitor & Mission Logger](3.4-diagnostics-sensor-monitor-and-mission-logger.md "3.4-diagnostics-sensor-monitor-and-mission-logger.md").

## Configuration Management

All core nodes ingest parameters from a centralized configuration file: `src/medguide_robot/config/robot_params.yaml`. This file defines critical thresholds such as:

* **Safety**: `obstacle_threshold_m` and `filter_angle_degrees`.
* **Navigation**: Room coordinates (x, y, yaw) for the hospital layout.
* **Telemetry**: Rates for logging and sensor monitoring.

Sources: [src/medguide\_robot/config/robot\_params.yaml10-42](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/robot_params.yaml#L10-L42 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/robot_params.yaml#L10-L42")
