# Contribution Guide

We actively welcome Pull Requests (PRs), Issue submissions, and feature roadmap expansions for the **MedGuide-ROS** core module.

Whether you're looking to optimize DWB planners, expand our PyQt5 UI telemetry, or adapt the codebase for specialized physical hardware (like mecanum drives), this guide outlines exactly how a developer can extend the project.

---

## 🛠️ How Developers Can Extend the Project

MedGuide-ROS was specifically architected with a decoupled Finite State Machine (FSM). Adding new behaviors requires zero invasive rewrites.

### Adding New Functional Modes (FSM Extension)

If you wish to allow the robot to transition into a new state (e.g., `MAPPING_MODE` to build a grid using SLAM natively instead of a predefined Gazebo file):

1. **Update Interfaces**: Add `"MAPPING_MODE"` to the valid list of targets in `medguide_msgs/srv/SetMode.srv`.
2. **Update Orchestrator**: In `experiment_orchestrator_node.py`, locate the `change_mode` handler. Add the appropriate transition checks (e.g., *Can only transition to MAPPING from IDLE*).
3. **Trigger Implementation**: In `dashboard.py`, bind a new UI Stage Button to `/set_mode` with the payload `"target_mode": "MAPPING"`. 

The core Nav2 Action node and Obstacle Detectors will implicitly obey this new master mode.

### Expanding Telemetry Logging

The `MissionLogger` natively parses `GoalResult.msg` and outputs to CSV. 
If you want to log new variables (e.g., *Average LiDAR proximity to wall*), you must:
1. Append `float32 average_wall_dist` to `GoalResult.msg`.
2. Recompile: `colcon build --packages-select medguide_msgs`.
3. Capture the data natively inside the `mission_scheduler_node.py` while it tracks odometry, and populate the new variable inside the Action Feedback loop before dispatch.

---

## 🛤️ Future Improvements / Roadmap

This section highlights features the core development team is actively researching. Community contributions tackling these areas will easily secure PR approvals.

- **Dynamic Fleet Integration (Multi-Robot Pathing):** Extending MedGuide-ROS to natively support fleet operations (e.g., Robot A and Robot B acting synergistically). Will require injecting namespace (`/tb3_1/cmd_vel`) abstractions dynamically.
- **Computer Vision Enhancements:** Integrating an RGB-D camera (like Intel RealSense) to utilize VSLAM (Visual SLAM) algorithms instead of pure 2D LiDAR LiDAR mappings.
- **Web-Based Dashboard Migration:** Using `rosbridge_suite` and `React` to port the desktop `PyQt5` Command Console into a scalable, server-hosted web application for any internet-enabled device.
- **Behavior-Tree Fine Tuning:** Currently, if a hallway is totally blocked, the robot spins endlessly in a recovery mode. The BT XML needs refactoring to support "Soft Failure" and return to dock logic instead of spinning.

---

## ✅ Pull Request Lifecycle

1. Fork the MedGuide-ROS repository to your personal space.
2. Branch off `master` using descriptive prefixes (`feature/add-rviz2-plugin` or `fix/amcl-crash`).
3. Develop your integration. Ensure you add robust `pytest` logic mapping into the `8-testing.md` specifications.
4. Execute full stack validation in the `Gazebo` simulator. Run the **BATCH_RUN** command to prove your logic survives a 40-trial simulation unassisted.
5. Create a clean Pull Request ensuring it references exactly what issue or roadmap bullet it resolves.
