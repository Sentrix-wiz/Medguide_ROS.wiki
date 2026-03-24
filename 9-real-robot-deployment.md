# Real Robot Deployment

The MedGuide-ROS system is designed with a **Sim-to-Real** methodology, ensuring that the autonomous navigation stack, safety layers, and dashboard interface developed in Gazebo can be transitioned to physical hardware with minimal structural changes [README.md174-176](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L174-L176 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L174-L176") This page provides a high-level overview of the requirements and procedures for deploying the stack onto a physical **TurtleBot3 Burger** platform.

### Deployment Methodology

The transition from simulation to reality involves shifting from the Gazebo clock to the system wall clock and replacing simulated sensor plugins with real hardware drivers [docs/real\_robot\_deployment.md180-188](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L180-L188 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L180-L188") While the core logic nodes (e.g., `mission_scheduler`, `obstacle_detector`) remain identical, the environment configuration and navigation tolerances are tuned to account for real-world sensor noise and physical safety constraints.

### System Topology: Remote PC & Robot

The deployment utilizes a distributed ROS2 architecture where heavy computation (Navigation, UI, Logging) occurs on a Remote PC, while low-level sensing and actuation occur on the robot's onboard Raspberry Pi [docs/real\_robot\_deployment.md29-39](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L29-L39 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L29-L39")

**Hardware to Code Entity Mapping**
The following diagram illustrates how physical hardware components relate to the ROS2 nodes and topics defined in the `medguide_robot` package.

**Hardware-Software Bridge**

Sources: [docs/real\_robot\_deployment.md10-39](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L10-L39 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L10-L39") [README.md106-124](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L106-L124 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L106-L124")

### Hardware Requirements

Deployment requires a specific hardware set to match the simulated TurtleBot3 Burger model used during development [README.md47-50](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L47-L50 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L47-L50")

| Component | Specification | Role in MedGuide-ROS |
| --- | --- | --- |
| **Mobile Base** | TurtleBot3 Burger | Differential drive platform for delivery |
| **Sensing** | LDS-01 LiDAR | Feeds `/scan` for `obstacle_detector` and `AMCL` |
| **Compute** | Raspberry Pi 4 | Runs `turtlebot3_bringup` and network bridge |
| **Controller** | OpenCR Board | Manages motors and IMU data for `/odom` |
| **Network** | 5GHz WiFi | High-bandwidth link for Nav2 and Dashboard data |

Sources: [docs/real\_robot\_deployment.md10-17](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L10-L17 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L10-L17")

### Deployment Workflow

The deployment process is divided into three primary phases:

1. **Hardware Provisioning**: Flashing the Raspberry Pi with Ubuntu 22.04 and ROS2 Humble, and updating the OpenCR firmware [docs/real\_robot\_deployment.md43-72](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L43-L72 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L43-L72")
2. **Environment Mapping**: Using `slam_toolbox` to create a physical occupancy grid of the hospital or office space [docs/real\_robot\_deployment.md118-154](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L118-L154 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L118-L154")
3. **Coordinate Calibration**: Updating `robot_params.yaml` with real-world (x, y) coordinates for the dock and delivery rooms [docs/real\_robot\_deployment.md156-172](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L156-L172 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L156-L172")

**Sim-to-Real Configuration Flow**

Sources: [docs/real\_robot\_deployment.md176-241](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L176-L241 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L176-L241")

### Child Pages

For detailed instructions on setting up the physical robot and managing the parameter gap between simulation and reality, refer to the following sub-pages:

* **[9.1 Hardware Setup & Network Configuration](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/9.1 Hardware Setup & Network Configuration "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/9.1 Hardware Setup & Network Configuration")**
  Detailed guide on flashing firmware, setting `ROS_DOMAIN_ID` for multi-machine communication, and configuring the TurtleBot3 hardware [docs/real\_robot\_deployment.md43-86](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L43-L86 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L43-L86")
* **[9.2 Sim-to-Real Parameter Differences](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/9.2 Sim-to-Real Parameter Differences "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/9.2 Sim-to-Real Parameter Differences")**
  Comprehensive breakdown of the `nav2_params.yaml` modifications required for real sensors, including velocity limits, inflation radii, and AMCL particle counts [docs/real\_robot\_deployment.md176-241](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L176-L241 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/docs/real_robot_deployment.md#L176-L241")
