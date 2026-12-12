# Flappy Bird Using Reinforcement Learning

## Overview
This project implements an AI agent that learns to play the Flappy Bird game using Reinforcement Learning. Instead of manually programming the bird's movements, the agent learns through repeated interactions with the game environment.

The agent observes the game state, takes actions, receives rewards or penalties, and gradually improves its performance through learning.

## Problem Statement
Playing Flappy Bird requires making decisions at the right time to avoid obstacles and survive for as long as possible.

Traditional approaches rely on predefined rules or manual control. These approaches do not allow the agent to learn and adapt its decisions based on previous experiences.

**The objective of this project is to develop an intelligent agent that can independently learn how to play Flappy Bird using Reinforcement Learning.**

## Solution
To solve this problem, Reinforcement Learning is used to train an autonomous agent.

The agent interacts with the Flappy Bird environment using the following process:

1. **State:** Observes the current game situation.
2. **Action:** Decides whether to flap or do nothing.
3. **Reward:** Receives rewards for positive actions and penalties for undesirable outcomes.
4. **Learning:** Updates its knowledge based on previous experiences.
5. **Improvement:** Repeats the process to learn a better strategy over time.

## Algorithms Used
- Q-Learning
- SARSA
- Deep Q-Network (DQN), if implemented

## Technologies Used
- Python
- Reinforcement Learning
- NumPy
- PyTorch / TensorFlow (as applicable)
- Flappy Bird Environment
- YAML for configuration management

## Project Structure
```text

DQN_flappy/
│
├── .gitignore
├── README.md
├── requirements.txt
│
├── agent.py
├── dqn.py
├── experience_replay.py
├── game_flappy_bird.py
│
├── config/
│   └── parameters.yaml
│
├── models/
│   └── flappybirdv0.pt
│
├── logs/
│   └── flappybirdv0.log
│
└── .venv312/              # Local environment (not uploaded)

```

*Update this structure according to your actual project files.*

## Installation and Setup

**1. Clone the repository**
```bash
git clone https://github.com/KunalAggarwal18/FlappyBird-Reinforcement-Learning.git
cd FlappyBird-Reinforcement-Learning
```

**2. Create a virtual environment**
```bash
python -m venv venv
```

**3. Activate the environment (Windows)**
```bash
venv\Scripts\activate
```

**4. Install dependencies**
```bash
pip install -r requirements.txt
```

## How to Run

Start the training process:
```bash
python train.py
```

Run the trained agent:
```bash
python play.py
```

*Adjust the commands according to your actual Python files.*

## Results
The agent improves its gameplay through repeated training episodes.

Training performance can be evaluated using:
- Average reward per episode.
- Maximum score achieved.
- Number of game steps survived.
- Learning progress over time.

## Future Improvements
- Experiment with different reinforcement learning algorithms.
- Optimize hyperparameters to improve learning.
- Compare Q-Learning and SARSA performance.
- Implement Deep Q-Networks for more complex state representations.
- Improve training efficiency and agent performance.

## Author
**Kunal Aggarwal**

B.Tech – Computer Science with Artificial Intelligence

