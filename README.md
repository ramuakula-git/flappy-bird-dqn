
# 🐦 Flappy Bird AI using Deep Q-Learning (DQN)

An AI agent that learns to play Flappy Bird using Python, PyTorch, and Reinforcement Learning. The agent learns through trial and error without manually programmed gameplay strategies.

## About the Project

This project uses a Deep Q-Network (DQN) to teach an AI agent how to play Flappy Bird. It observes the game state, chooses between flapping and not flapping, and learns from the rewards it receives.

## Training Results

- Initial best episode reward: **-7.5**
- Final best episode reward: **105.1**

## Key Features

- Deep Q-Network implemented using PyTorch.
- Experience Replay for learning from past experiences.
- Target Network for stable training.
- Epsilon-Greedy strategy for action selection.
- Automatic model saving.
- Configurable hyperparameters using YAML.

## Technologies Used

- Python
- PyTorch
- Gymnasium
- NumPy
- YAML

## Project Structure

```text
flappy-bird-dqn/
│
├── agent.py
├── dqn.py
├── experience_replay.py
├── parameters.yaml
├── Flappy-bird-gymnasium.py
├── requirements.txt
├── demo.png
│
└── run/
    └── Saved models and training logs
```

## Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/ramuakula-git/flappy-bird-dqn.git
cd flappy-bird-dqn
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Watch the Trained Agent

```bash
python agent.py flappybirdv0
```

### 4. Train the Agent

```bash
python agent.py flappybirdv0 --train
```

## What I Learned

- Reinforcement Learning fundamentals.
- Deep Q-Learning with PyTorch.
- Experience Replay and Target Networks.
- Exploration and Exploitation.
- Training and evaluating AI models.

## Project Status

**Completed** – The agent has been implemented and trained to play Flappy Bird autonomously.

## Author

**Ramu Akula**

B.Tech – Artificial Intelligence & Machine Learning

- **GitHub:** [ramuakula-git](https://github.com/ramuakula-git)
- **LinkedIn:** [Ramu Akula](https://www.linkedin.com/in/ramu-akula-5b8526350/)

---

*Built as a hands-on project to explore Deep Reinforcement Learning using Python and PyTorch.*
