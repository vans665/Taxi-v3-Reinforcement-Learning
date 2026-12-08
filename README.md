# Analysis of Reinforcement Learning Algorithms in Taxi-v3

**Author:** Vanshika Bansal  
**Report date:** January 16, 2025

## Overview

This project studies and compares reinforcement learning methods in the [Taxi-v3](https://gymnasium.farama.org/environments/toy_text/taxi/) environment. The task is to train a taxi agent to navigate the grid, pick up a passenger, and drop the passenger at the requested destination.

The accompanying notebook contains implementations and experiments involving:

- **Monte Carlo:** updates state-action values using returns collected from complete episodes.
- **Temporal Difference (SARSA):** an on-policy TD control implementation that updates using the next action selected by the current policy.
- **Q-Learning:** an off-policy TD control algorithm using the maximum estimated next-state action value.
- **Parameter sensitivity experiments:** experiments varying learning-related parameters and examining reward behaviour.

## Repository contents

```text
Taxi-v3-Reinforcement-Learning/
├── project.ipynb
├── report_project.pdf
├── README.md
└── requirements.txt
```

- `project.ipynb` — original Jupyter Notebook containing the project code and plots.
- `report_project.pdf` — project report describing the methods, results, and conclusions.
- `requirements.txt` — Python dependencies.

## Environment and libraries

The notebook uses:

- Python
- OpenAI Gym (`Taxi-v3`)
- NumPy
- Matplotlib
- Jupyter Notebook

The code uses the Gym API in which `reset()` returns the initial observation and info, and `step()` returns observation, reward, terminated, truncated, and info. The requirements file therefore pins Gym to a compatible 0.26 release.

## Setup

It is recommended to create a virtual environment.

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Install Jupyter if it is not already available:

```bash
pip install notebook
```

## Running the notebook

Start Jupyter:

```bash
jupyter notebook
```

Open `project.ipynb` and run the cells in order.

> **Note:** This repository preserves the original submitted notebook and report. The notebook has not been modified as part of preparing this repository, and a clean end-to-end execution has not been verified. Some cells may need debugging or adjustment in the local environment before all experiments run successfully.

## Results and discussion

The report includes reward plots for the Monte Carlo, Temporal Difference, and Q-Learning experiments, along with a discussion of convergence behaviour and parameter sensitivity.

The report's conclusion states that Q-Learning converges faster in the reported Taxi-v3 experiments, while the TD method is more sample-efficient than Monte Carlo because it updates incrementally. Refer to `report_project.pdf` and the notebook plots for the reported experimental details.

## Report

See [`report_project.pdf`](report_project.pdf) for the written project report.

## License

No license has been specified. Unless a license is added, the repository should be treated as having all rights reserved by its author.
