# Dashboard (PyQt5 GUI)

The **MedGuide Dashboard** is the primary human-machine interface (HMI) for the hospital delivery robot. Built using the **PyQt5** framework, it provides a unified command console to monitor system health, visualize mission telemetry, and issue high-level commands to the robotics stack.

The dashboard operates as a standalone Python script [scripts/dashboard.py1-20](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L1-L20 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L1-L20") that acts as a thin client. It does not perform heavy robotics computation; instead, it bridges user inputs to the ROS2 network and visualizes data published by the core nodes.

### Purpose and Scope

The dashboard serves three critical roles in the MedGuide ecosystem:

1. **System Orchestration:** Allows operators to transition the robot through its lifecycle (Launching, Teleop, Autonomous, Experiment) by calling services on the `ExperimentOrchestrator`.
2. **Telemetry Visualization:** Aggregates real-time data from `/system_state`, `/mission_status`, and `/goal_result` into a human-readable format.
3. **Direct Control:** Provides a safe environment for manual "Direct Override" teleoperation using a GUI D-pad or keyboard shortcuts (WASD).

### System Integration

The dashboard communicates with the rest of the ROS2 stack through a dedicated `RosBridge` class [scripts/dashboard.py46-48](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L46-L48 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L46-L48") This bridge runs in a separate thread to ensure that the GUI remains responsive even during heavy ROS2 traffic.

#### Dashboard-to-Stack Communication

The following diagram illustrates how the Dashboard entities (PyQt5) interface with the ROS2 entities.

**Dashboard ROS2 Interface Bridge**


### Key Components

| Component | Code Entity | Description |
| --- | --- | --- |
| **Main Window** | `Dashboard` class | Manages the primary UI lifecycle and widget initialization [scripts/dashboard.py321](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L321-L321 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L321-L321") |
| **ROS2 Bridge** | `RosBridge` class | Handles all ROS2 publishers, subscribers, and service clients in a background thread [scripts/dashboard.py46](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L46-L46 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L46-L46") |
| **Teleop Controller** | `keyPressEvent` | Maps keyboard inputs to `geometry_msgs/Twist` messages for manual driving [scripts/dashboard.py640-660](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L640-L660 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L640-L660") |
| **State Watchdog** | `update_ui` | A timer-based function that refreshes the UI based on the latest data received by the `RosBridge` [scripts/dashboard.py530-550](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L530-L550 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L530-L550") |

### Operational Flow

The dashboard logic is driven by the system's current mode. For example, the "START MISSION" button is programmatically disabled unless the `SystemState` message indicates the stack is `localized` and in `IDLE` mode [scripts/dashboard.py560-580](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L560-L580 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L560-L580")

**Control Logic Flow**


### Detailed Sub-Pages

For deeper technical implementation details, refer to the following child pages:

* **[UI Layout & Panels](4.1-ui-layout-and-panels.md "4.1-ui-layout-and-panels.md")**: A breakdown of the visual components including the Mission Telemetry, System Link State, and the Direct Override D-pad.
* **[ROS2 Bridge & Control Flow](4.2-ros2-bridge-and-control-flow.md "4.2-ros2-bridge-and-control-flow.md")**: Detailed explanation of the threading model, signal/slot mechanism, and how ROS2 messages are converted into GUI updates.


* Dashboard Main Logic: [scripts/dashboard.py1-738](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L1-L738 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/scripts/dashboard.py#L1-L738")
* Image Assets: [docs/images/dashboard\_main.png](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/images/dashboard_main.png "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/images/dashboard_main.png") [docs/images/dashboard\_teleop.png](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/images/dashboard_teleop.png "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/images/dashboard_teleop.png") [docs/images/dashboard\_offline.png](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/images/dashboard_offline.png "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/images/dashboard_offline.png")
