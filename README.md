# REMA:  Proactive Multi-Agent Framework with Continuous Semantic Validation for Robust Long-Horizon Robotic Manipulation

REMA  is a multi-agent framework designed for long-horizon robotic manipulation under dynamic and uncertain environments. The framework focuses on improving execution reliability through continuous semantic validation and corrective feedback during task execution.

Unlike conventional robotic manipulation systems that validate progress only at sub-task boundaries, REMA performs proactive waypoint-level monitoring using specialized large language model (LLM) agents. This design helps reduce accumulated execution errors and improves robustness in complex manipulation scenarios such as agricultural fruit picking and long-horizon household tasks.

The framework consists of four collaborative agents:

* **Strategist Agent**: Generates high-level task objectives and planning strategies.
* **Task Designer Agent**: Converts plans into structured executable sub-tasks.
* **Execution Coordinator Agent**: Controls robotic execution and waypoint progression.
* **Progress Monitor Agent**: Continuously validates execution and provides corrective feedback.

## Features

* Multi-agent robotic manipulation framework
* Continuous semantic waypoint validation
* Long-horizon task execution
* Zero-shot generalization capability
* RLBench and CoppeliaSim integration
* Support for agricultural robotic manipulation tasks

## Experimental Overview

REMA was evaluated on:

* Standard long-horizon robotic manipulation benchmarks
* Custom agricultural fruit-picking tasks

The framework demonstrated strong zero-shot performance and significant improvements over monolithic single-agent baselines through:

* Specialized multi-agent collaboration
* Continuous execution monitoring
* Adaptive corrective feedback mechanisms

## Code Availability

The source code, training scripts, evaluation framework, and experimental configurations will be made publicly available after the paper is accepted.

## Repository Status

This repository is currently under preparation and will be updated soon.

## Citation

If you find this work useful in your research, please consider citing our paper once it becomes available.
