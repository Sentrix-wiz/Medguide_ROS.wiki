# Custom ROS2 Interfaces (medguide\_msgs)

The `medguide_msgs` package serves as the communication backbone for the MedGuide-ROS system. It defines the custom language—comprising specialized messages and services—that allows the high-level Dashboard, the FSM-based Experiment Orchestrator, and the functional robotics nodes (Navigation, Safety, and Mission Scheduling) to synchronize their states and execute complex hospital delivery tasks.

By centralizing these definitions, the system ensures type safety and consistent data structures across the entire ROS2 computational graph.

## Package Role and Integration

The `medguide_msgs` package is a pure interface package. It contains no executable logic but defines the data structures used by the `medguide_robot` package. These interfaces bridge the "Natural Language Space" of mission requirements (e.g., "Start a 10-trial experiment" or "Go to Room A") into the "Code Entity Space" of ROS2 topics and service calls.

### Interface Communication Flow

The diagram below illustrates how the custom interfaces facilitate communication between the core system components.

**MedGuide-ROS Interface Topology**


## Custom Messages

Messages in MedGuide-ROS are used for continuous telemetry and event reporting. They allow the Dashboard to provide real-time visual feedback to the operator and enable the Mission Logger to record high-fidelity data for statistical analysis.

The system utilizes three primary custom message types:

| Message Type | Primary Publisher | Purpose |
| --- | --- | --- |
| `SystemState` | `experiment_orchestrator` | High-level system health, current mode, and E-Stop status. |
| `MissionStatus` | `mission_scheduler` | Real-time mission progress, including distance traveled and goal counters. |
| `GoalResult` | `mission_scheduler` | Per-waypoint performance data (success, duration, path efficiency). |

For a detailed breakdown of fields, data types, and publishing logic, see **[Message Definitions](2.1-message-definitions.md "2.1-message-definitions.md")**.


## Custom Services

Services are used for discrete, state-changing commands where a confirmation (response) is required. In MedGuide-ROS, services are the primary mechanism for the Dashboard to request transitions between system lifecycle states.

The system implements two critical service interfaces:

1. **`SetMode.srv`**: Used to transition the robot between states such as `IDLE`, `TELEOP`, and `AUTONOMOUS`.
2. **`RunExperiment.srv`**: Used to trigger the automated N-trial experimentation loop, passing the desired number of trials as a parameter.

For detailed information on service request/response structures and error handling, see **[Service Definitions](2.2-service-definitions.md "2.2-service-definitions.md")**.


## Interface Mapping: Concept to Code

This diagram maps high-level system concepts to the specific code entities defined within `medguide_msgs`.

**Concept to Code Entity Mapping**

