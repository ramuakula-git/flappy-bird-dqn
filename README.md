# 🐦 Flappy Bird AI with Deep Q-Network

**A reinforcement learning agent, built in PyTorch, that taught itself to play Flappy Bird through trial and error.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Gymnasium](https://img.shields.io/badge/Gymnasium-RL-black)

## 🎮 Demo

![DQN agent playing Flappy Bird](demo.png)

## ✨ Highlights

- 📈 Best episode reward grew from **-7.5 to 105.1** during training
- 🧠 DQN training loop written in PyTorch
- 🔁 Experience replay and a target network for more stable learning
- 🎯 Epsilon-greedy strategy to balance exploration and exploitation
- ⚙️ Hyperparameters kept in a separate YAML file
- 💾 Best model saved automatically

## ⚙️ How It Works

```text
Game State → Q-Network → Flap / No Flap → Reward
                 ↑                          ↓
              Training  ←  Replay Memory  ←─┘
```

## 🚀 Quick Start

```bash
git clone https://github.com/ramuakula-git/flappy-bird-dqn.git
cd flappy-bird-dqn
pip install -r requirements.txt
python agent.py flappybirdv0            # watch the trained agent
python agent.py flappybirdv0 --train    # train (overwrites saved model)
```

## 📂 Project Structure

```text
├── agent.py                 # Training and testing loop
├── dqn.py                   # Neural network
├── experience_replay.py     # Replay memory
├── parameters.yaml          # Hyperparameters
├── Flappy-bird-gymnasium.py # Manual play
├── demo.png                 # Gameplay screenshot
├── requirements.txt
└── run/                     # Saved model and log
```

## 👨‍💻 Author

**Ramu Akula** · B.Tech, AI & ML  
[GitHub](https://github.com/ramuakula-git)
