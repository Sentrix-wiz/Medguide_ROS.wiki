# Experimentation Framework

The MedGuide-ROS Experimentation Framework is a systematic research pipeline designed to validate autonomous navigation reliability in constrained hospital environments. It enables the execution of repeatable, multi-trial experiments where navigation parameters (such as inflation radius or planner frequency) are varied to observe their impact on mission success and efficiency.

The framework automates the entire research lifecycle: from system orchestration and automated trial execution to data logging and rigorous statistical analysis using non-parametric tests.

## Experiment Orchestration Flow

The experimentation process is managed by the `ExperimentOrchestrator` [src/medguide\_robot/medguide\_robot/experiment\_orchestrator\_node.py17-19](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L17-L19 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L17-L19") which acts as the system's high-level finite state machine (FSM). When a user triggers an experiment via the Dashboard, the orchestrator manages the lifecycle of the entire ROS2 stack and iterates through the requested number of trials.

### Orchestration Sequence

1. **Stack Initialization**: The orchestrator uses `subprocess` to launch `medguide_full.launch.py` [src/medguide\_robot/medguide\_robot/experiment\_orchestrator\_node.py126-148](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L126-L148 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L126-L148")
2. **Localization Convergence**: The system waits for AMCL particles to converge before allowing mission start [src/medguide\_robot/medguide\_robot/experiment\_orchestrator\_node.py202-221](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L202-L221 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L202-L221")
3. **N-Trial Loop**: A background thread iterates through $N$ trials, signaling the `MissionScheduler` to begin a 4-room delivery circuit for each trial [src/medguide\_robot/medguide\_robot/experiment\_orchestrator\_node.py255-300](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L255-L300 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L255-L300")
4. **Data Persistence**: For every completed goal, the `MissionLogger` writes telemetry to a named CSV file in the `logs/` directory.

### Code-to-System Mapping: Orchestration

The following diagram illustrates how the logical experimentation phases map to specific code entities and ROS2 interfaces.

**Experiment Control Flow**

Sources: [src/medguide\_robot/medguide\_robot/experiment\_orchestrator\_node.py57-60](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L57-L60 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/experiment_orchestrator_node.py#L57-L60") [src/medguide\_robot/medguide\_robot/mission\_scheduler\_node.py15-18](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/mission_scheduler_node.py#L15-L18 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/mission_scheduler_node.py#L15-L18") [src/medguide\_robot/medguide\_robot/mission\_logger\_node.py12-15](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/mission_logger_node.py#L12-L15 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/medguide_robot/mission_logger_node.py#L12-L15")

## Data Collection & Metrics

During an experiment, the system collects a variety of performance metrics to quantify navigation quality. These metrics are captured by the `MissionLogger` node and stored in CSV format for post-processing.

| Metric | Code Source | Description |
| --- | --- | --- |
| **Success Rate** | `GoalResult.success` | Boolean indicating if the robot reached the room within tolerances. |
| **Mission Duration** | `GoalResult.duration_sec` | Time elapsed from goal dispatch to arrival. |
| **Distance Traveled** | `GoalResult.distance_m` | Integrated Euclidean distance from `/odom`. |
| **Path Efficiency** | Calculated | Ratio of `straight_line_m` to actual `distance_m`. |

For a detailed breakdown of the CSV schema and logging directory structure, see [Data Collection & CSV Logs](7.1-data-collection-and-csv-logs.md "7.1-data-collection-and-csv-logs.md").

Sources: [README.md86-91](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L86-L91 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L86-L91") [explain\_to\_professor.md59-66](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L59-L66 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L59-L66")

## Statistical Analysis Pipeline

Once data collection is complete, the `analyze_results.py` script [experiments/analyze\_results.py1-10](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/experiments/analyze_results.py#L1-L10 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/experiments/analyze_results.py#L1-L10") is used to perform comparative analysis between different configurations (e.g., `baseline` vs `inflation_040`).

### Analysis Methodology

* **Grouping**: Data is grouped by trial and configuration to calculate mean performance and variance [experiments/analyze\_results.py45-60](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/experiments/analyze_results.py#L45-L60 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/experiments/analyze_results.py#L45-L60")
* **Significance Testing**: The framework uses the **Mann-Whitney U test** [explain\_to\_professor.md70-73](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L70-L73 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L70-L73") to determine if differences between configurations are statistically significant ($p < 0.05$).
* **Effect Size**: **Cohen's d** is calculated to measure the magnitude of the experimental impact [explain\_to\_professor.md71](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L71-L71 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L71-L71")
* **Visualization**: The pipeline generates four primary plots: Success Rate Comparison, Duration Boxplots, Distance Line Charts, and Efficiency Histograms.

### Code-to-System Mapping: Analysis

The following diagram maps the mathematical analysis concepts to the script functions and output files.

**Analysis Pipeline Mapping**

Sources: [experiments/analyze\_results.py12-15](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/experiments/analyze_results.py#L12-L15 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/experiments/analyze_results.py#L12-L15") [explain\_to\_professor.md68-74](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L68-L74 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L68-L74")

## Research Summary & Findings

The framework has been used to identify that mission failures in hospital environments are primarily governed by **DWB kinematic feasibility** in narrow corridors rather than sensor sensitivity.

Key findings derived from this framework include:

* **Corridor Passability**: Defined by the formula $W\_{min} = 2 \times (robot\_radius + inflation\_radius)$ [explain\_to\_professor.md30](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L30-L30 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L30-L30")
* **Configuration Impact**: Reducing inflation radius from 0.55m to 0.40m increased success rates from 68% to 79% by improving path feasibility in tight doorways [README.md88-90](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L88-L90 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L88-L90")

For a deep dive into the statistical tools and results interpretation, see [Statistical Analysis (analyze\_results.py)](7.2-statistical-analysis-(analyze_results.py).md "7.2-statistical-analysis-(analyze_results.py).md").

Sources: [README.md93-95](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L93-L95 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L93-L95") [explain\_to\_professor.md77-84](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L77-L84 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/explain_to_professor.md#L77-L84")
