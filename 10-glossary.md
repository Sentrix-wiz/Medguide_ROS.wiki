# Glossary

This glossary defines the technical terms, ROS2 concepts, and domain-specific abbreviations used within the MedGuide-ROS codebase. It serves as a reference for onboarding engineers to understand the implementation details and the relationship between physical concepts and code entities.

## Core System Terms

| Term | Definition | Code Reference |
| --- | --- | --- |
| **Experiment Orchestrator** | The central lifecycle manager that handles system modes and subprocess management for the ROS2 stack. | `experiment_orchestrator_node.py` |
| **Mission Scheduler** | The high-level FSM that manages the sequence of delivery goals and communicates with Nav2. | `mission_scheduler_node.py` |
| **Obstacle Detector** | A safety-critical node that implements a parametric cone filter on LiDAR data to trigger emergency stops. | `obstacle_detector_node.py` |
| **Dashboard** | The PyQt5-based Graphical User Interface (GUI) used to command the robot and monitor telemetry. | `scripts/dashboard.py` |
| **medguide\_msgs** | The custom ROS2 interface package containing message and service definitions for the system. | `src/medguide_msgs/` |


## Navigation & Robotics Jargon

### AMCL (Adaptive Monte Carlo Localization)

A probabilistic localization system which uses a particle filter to track the pose of a robot against a known map.

* **Implementation:** Configured in `nav2_params.yaml` with particle counts and initial pose [src/medguide\_robot/config/nav2\_params.yaml5-50](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L5-L50 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L5-L50")
* **Convergence:** The `ExperimentOrchestrator` monitors `/amcl_pose` to determine if the robot is "localized" before allowing missions to start [src/medguide\_robot/medguide\_robot/experiment\_orchestrator\_node.py180-200](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L180-L200 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L180-L200")

### DWB (Dynamic Window Approach) Controller

The local planner used by Nav2 to generate velocity commands (`cmd_vel`) while avoiding obstacles and following the global path.

* **Critics:** DWB uses "critics" (e.g., `BaseObstacle`, `PathAlign`) to score trajectory candidates [src/medguide\_robot/config/nav2\_params.yaml117-127](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L117-L127 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L117-L127")
* **Kinematic Feasibility:** A core research focus of MedGuide-ROS, referring to whether the DWB can find a valid velocity command within the constraints of narrow corridors [explain\_to\_professor.md84-85](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L84-L85 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L84-L85")

### Inflation Radius

A buffer added around obstacles in the costmap to prevent the robot from getting too close to walls or furniture.

* **Parameter:** `inflation_radius` in `nav2_params.yaml` [src/medguide\_robot/config/nav2\_params.yaml165-166](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L165-L166 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L165-L166")
* **Formula:** The system defines a "Passability Threshold" where $W\_{min} = 2 \times (robot\_radius + inflation\_radius)$ [explain\_to\_professor.md30](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L30-L30 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L30-L30")

### Hysteresis (Safety)

A logic pattern used in the `ObstacleDetector` to prevent "chattering" (rapidly toggling the E-Stop).

* **Logic:** The E-Stop triggers at `obstacle_threshold_m` (0.18m) but only clears when the path is open up to `clear_threshold_m` (0.25m) [src/medguide\_robot/config/robot\_params.yaml12-13](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/robot_params.yaml#L12-L13 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/robot_params.yaml#L12-L13")


## Code Entity Mapping Diagrams

### Natural Language to Code: Navigation Flow

The following diagram maps high-level navigation concepts to specific classes and parameters in the codebase.


### Natural Language to Code: System Control

This diagram bridges user-facing dashboard actions to the underlying ROS2 service and state logic.


## Domain Abbreviations

| Abbreviation | Meaning | Context |
| --- | --- | --- |
| **BT** | Behavior Tree | Used by `bt_navigator` to orchestrate navigation recovery behaviors [src/medguide\_robot/config/nav2\_params.yaml52-67](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L52-L67 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L52-L67") |
| **E-Stop** | Emergency Stop | Triggered by `obstacle_detector` when `obstacle_dist < threshold` [src/medguide\_robot/config/robot\_params.yaml12-16](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/robot_params.yaml#L12-L16 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/robot_params.yaml#L12-L16") |
| **FSM** | Finite State Machine | The logic structure for `MissionState` (IDLE, NAVIGATING, etc.) [src/medguide\_robot/medguide\_robot/mission\_scheduler\_node.py40-60](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/mission_scheduler_node.py#L40-L60 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/mission_scheduler_node.py#L40-L60") |
| **SDF** | Simulation Description Format | The format used for the `hospital_floor.world` Gazebo environment [README.md27-28](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L27-L28 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L27-L28") |
| **SR** | Success Rate | The primary metric calculated in `analyze_results.py` for experiments [explain\_to\_professor.md61](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L61-L61 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L61-L61") |

