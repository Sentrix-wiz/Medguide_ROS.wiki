# Navigation Stack & Configuration

The MedGuide-ROS navigation stack is built upon **Nav2 (Navigation 2)**, providing the robot with autonomous path planning, obstacle avoidance, and localization capabilities within a hospital environment. This configuration is specifically tuned for the narrow corridors and static/dynamic obstacles typical of medical facilities.

### Navigation Overview

The navigation system integrates multiple ROS2 nodes and plugins to handle different aspects of the robot's movement. The `mission_scheduler_node.py` acts as a high-level `ActionClient`, dispatching goals to the Nav2 stack [src/medguide\_robot/medguide\_robot/mission\_scheduler\_node.py1-20](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/mission_scheduler_node.py#L1-L20 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/mission_scheduler_node.py#L1-L20") The stack relies on a pre-generated occupancy grid map of the hospital to calculate global paths while using real-time LiDAR data for local adjustments.

#### System Data Flow

The following diagram illustrates how navigation data flows from sensors through the Nav2 servers to the robot actuators.

**Navigation Data Flow Diagram**

Sources: [src/medguide\_robot/config/nav2\_params.yaml5-220](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L5-L220 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L5-L220") [src/medguide\_robot/medguide\_robot/mission\_scheduler\_node.py65-80](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/mission_scheduler_node.py#L65-L80 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/mission_scheduler_node.py#L65-L80")

### Core Components

The MedGuide navigation implementation is divided into several functional servers defined in the configuration files:

| Component | Code Entity / Plugin | Responsibility |
| --- | --- | --- |
| **Localization** | `amcl` | Estimates robot pose using Particle Filter [src/medguide\_robot/config/nav2\_params.yaml5-50](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L5-L50 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L5-L50") |
| **Global Planner** | `nav2_navfn_planner/NavfnPlanner` | Computes an A\* or Dijkstra path from start to goal [src/medguide\_robot/config/nav2\_params.yaml210-220](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L210-L220 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L210-L220") |
| **Local Controller** | `dwb_core::DWBLocalPlanner` | Follows the global path while avoiding local obstacles [src/medguide\_robot/config/nav2\_params.yaml89-127](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L89-L127 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L89-L127") |
| **Behavior Tree** | `bt_navigator` | Orchestrates planning, control, and recovery behaviors [src/medguide\_robot/config/nav2\_params.yaml52-67](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L52-L67 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L52-L67") |

### Configuration Mapping

The system bridges high-level hospital requirements (e.g., "don't hit gurneys") to low-level ROS2 parameters. For instance, the `inflation_radius` is set to `0.25m` to ensure the robot maintains a safe distance from walls and equipment [src/medguide\_robot/config/nav2\_params.yaml165](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L165-L165 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L165-L165")

**Parameter to Code Mapping**

Sources: [src/medguide\_robot/config/nav2\_params.yaml87-94](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L87-L94 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L87-L94") [src/medguide\_robot/config/nav2\_params.yaml165](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L165-L165 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L165-L165")

### Child Pages

For detailed technical specifications and implementation details, refer to the following sub-pages:

* **[Nav2 Parameters (nav2\_params.yaml)](5.1-nav2-parameters-(nav2_params.yaml).md "5.1-nav2-parameters-(nav2_params.yaml).md")**
  A deep dive into the specific tuning of the AMCL localization, DWB controller weights, and costmap layers. It includes the logic behind the corridor passability thresholds.
* **[Hospital Map & Simulation World](5.2-hospital-map-and-simulation-world.md "5.2-hospital-map-and-simulation-world.md")**
  Details regarding the `hospital_map.yaml` occupancy grid, the Gazebo `.world` file used for testing, and the specific room coordinates (Dock, Room A, Room B, Room C) used by the mission scheduler.

Sources: [src/medguide\_robot/config/nav2\_params.yaml1-235](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L1-L235 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/config/nav2_params.yaml#L1-L235")
