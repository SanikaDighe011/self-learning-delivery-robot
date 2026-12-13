# Self-Learning Delivery Robot 🤖

A warehouse delivery robot that learns to navigate a grid-based warehouse, avoid obstacles, and deliver packages autonomously using Reinforcement Learning.

## Project Overview

This project implements an intelligent delivery robot using two Reinforcement Learning algorithms:

- Q-Learning
- Deep Q-Network (DQN)

The robot learns navigation through interaction with a warehouse environment.

## Features

- Interactive warehouse simulation
- Q-Learning agent
- Deep Q-Network agent using PyTorch
- Obstacle avoidance
- Multiple warehouse layouts
- Training and evaluation dashboard
- Reward and success-rate visualizations
- Model saving and loading
- Q-Learning vs DQN comparison

## Technologies Used

- Python
- PyTorch
- Pygame
- NumPy
- Matplotlib
- Reinforcement Learning

## Warehouse Environments

The project supports three warehouse layouts:

1. Standard Warehouse
2. Tight Aisles
3. Open Floor

## Evaluation Results

The project evaluates both learning algorithms against a random baseline.

Add your verified results for each layout here.

| Algorithm | Layout | Success Rate | Average Steps | Collisions |
|---|---|---:|---:|---:|
| Q-Learning | Standard Warehouse |  |  |  |
| Q-Learning | Tight Aisles |  |  |  |
| Q-Learning | Open Floor |  |  |  |
| DQN | Standard Warehouse |  |  |  |
| DQN | Tight Aisles |  |  |  |
| DQN | Open Floor |  |  |  |

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/self-learning-delivery-robot.git
cd self-learning-delivery-robot
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Project

```bash
python main.py
```

## Run Automated Tests

```bash
python -m unittest discover -s tests -v
```

## Project Structure

Update this section to match the actual repository structure.

## Author

Add your name and GitHub profile here.

## License

Add a license if you intend to make the project open source.
